---
title: "CareLink 实战 01：Terraform、私有网络与 IAM，怎样接手一套 AWS 环境"
description: "从目录、state、子网路由和权限分层开始，学习如何审查 CareLink 的基础设施、读懂 plan，以及为什么 Terraform 源码不等于一键恢复。"
date: 2026-11-12
slug: "carelink-01-terraform-network"
categories: [Documentation]
tags: [CareLink, AWS, Terraform, IAM, 项目复盘]
toc: true
---

CareLink 关闭收费资源后，一个很自然的问题是：既然有 Terraform，下次执行 `apply` 不就全回来了吗？实际没有这么简单。Terraform 能重建它管理的资源，但数据库内容、外部创建的权限边界、集群组件和发布凭据，需要各自的恢复路径。

我负责的是这套课程项目的云基础设施与交付集成。理解这个工作，可以从一次接手环境的过程开始：先判断每份配置管理什么，再判断自己要操作哪个账号和 state，最后才看将发生哪些资源变化。

<!-- SERIES_NAV -->

> 本系列以 2026-10-20 的代码快照 `24a9aa7` 和当月保存的验收记录为依据。主要收费运行资源已于 10 月 23 日关闭。本文命令是复习和恢复时的操作说明，本次写作没有调用 AWS 执行变更。源码中的配置能力、历史实测与今天的在线状态是三件事。

## 1. 先分清 Terraform 和应用发布的边界

Terraform 管理“应用住在哪里”：VPC、子网、EKS、RDS、Redis、SQS、IAM 等。Helm 管理“集群里运行什么”：Deployment、Service、探针、HPA 等。CI/CD 把通过验证的应用版本送到这些资源上。

因此，修改 Java 后合并 main，可以触发应用 CD，却不会自动执行 Terraform；反过来，只提交一份 Terraform 文档，也可能因为 main 的 CI/CD 触发规则而进入应用发布流程。**文件类型和工作流触发条件要分别检查。**

| 源码根目录 | 管理范围 | 接手时先确认什么 |
| --- | --- | --- |
| `infra/bootstrap` | state 存储的基础资源 | state bucket 是否已存在；最初的本地 state 在哪里 |
| `infra` | ECR、GitHub OIDC 等基础交付资源 | 是否仍由这份 state 管理，不能重复创建 |
| `infra/runtime` | VPC、EKS、节点、数据与运行依赖 | HA 输入、数据库保护、快照和资源身份 |
| `infra/public-site` | S3、CloudFront、WAF 等公网入口配置 | 已有 ALB 和响应头策略等前置依赖 |
| `infra/report-worker` | 后来加入的 Worker 队列、订阅及身份 | 独立 state key，避免连带修改 runtime |

这些是多个 Terraform root，并非同一个目录下自动串行执行的五个步骤。每个 root 的 `init`、输入和 state 都要独立确认。早期 IaC 交接文档只列四个 root，Worker 集成发生在后面，不能把旧文档里的“尚未安装 KEDA”当成最终状态。[源码交接说明][handoff]记录了当时的边界与欠缺。

## 2. 从浏览器请求画出真正的数据路径

![CareLink 的入口、计算与数据连接](assets/architecture.zh.svg)

[放大查看架构图](assets/architecture.zh.svg)

一次打开页面的请求是：浏览器通过 HTTPS 访问 CloudFront，CloudFront 从私有 S3 取得 React 静态资源。JavaScript 在浏览器运行，再请求同一域名下的 `/api/...`。API 路径通过 VPC origin 到私有 ALB，ALB 再把请求送到健康的后端 Pod。

这里有三个特别容易画错的地方：

1. **前端不需要一个常驻 React Pod。** 浏览器下载 JS 后自己执行，S3 保存的是静态制品。
2. **私有 ALB 不在公共子网。** 历史实际部署与 Proposal 的入口摆放有调整；应按实际的 internal ALB 和私有应用子网绘图。
3. **NAT 不是浏览器访问网站的入口。** 它处理私有应用主动访问外部服务时的出站连接。

浏览器到 CloudFront 使用 HTTPS，不代表每一跳都有 TLS。该版本私有 ALB listener 使用 HTTP；数据库与 Redis 的 TLS 设置要另查，不能用浏览器地址栏的小锁代替所有链路的验收。

### 2.1 三类子网怎样分工

`infra/runtime/network.tf` 中 VPC 是 `10.42.0.0/16`，两组 AZ 的地址划分如下。这是历史配置地址，不是账号凭据。

| 用途 | AZ A | AZ B | 默认出站路由 |
| --- | --- | --- | --- |
| 公共子网 | `10.42.0.0/24` | `10.42.1.0/24` | `0.0.0.0/0 → Internet Gateway` |
| 应用子网 | `10.42.10.0/24` | `10.42.11.0/24` | HA 模式分别指向本 AZ 的 NAT |
| 数据子网 | `10.42.20.0/24` | `10.42.21.0/24` | 没有 Internet/NAT 默认路由 |

“公共子网”指它有到 Internet Gateway 的路由，并不意味着所有资源自动拥有公网 IP。该配置的 `map_public_ip_on_launch` 仍为 false。

应用子网关联 S3 Gateway Endpoint 路由，用于 S3 访问，也与 ECR 镜像层下载有关。Endpoint 是否存在、私有 DNS 是否正确、策略是否允许访问，需要逐项核对；不要把图上的全部 AWS 图标都理解成已经创建了一个私有 Endpoint。[网络源码][network]可以直接对照路由关系。

### 2.2 控制台截图怎样证明连接关系

在 AWS 新加坡区域，依次打开：

1. **VPC → Your VPCs**：选项目 VPC，记录 VPC ID、CIDR。
2. **Subnets**：筛同一 VPC，显示每个子网的 AZ、CIDR、关联路由表。
3. **Route tables → Routes / Subnet associations**：证明应用子网 A/B 分别走哪个 NAT；仅截“两台 NAT Available”不能证明路由正确。
4. **EC2 → Load Balancers**：选项目 ALB，查看 Scheme 为 internal、所在子网和 listener。
5. **Target Groups → Targets**：查看 Pod IP、端口与健康状态。这里能证明流量目标健康，不能证明某个完整业务用例正确。
6. **CloudFront → Distribution → Origins / Behaviors**：检查 S3 与 API origin 的对应关系，保留路径匹配配置。

把截图连起来，才是“请求如何到达应用”的证据。架构图负责讲因果，截图负责支持特定配置事实。

## 3. 为什么管理员能看到 AWS，却未必能看到 Pod

我们曾在 EKS 页面遇到过三种看似相同的“没有资源”：缺 `eks:ListClusters`、缺 `eks:AccessKubernetesApi`，以及进入 Kubernetes 资源页后 Unauthorized。它们属于不同权限层。

| 层次 | 要解决的问题 | 不通过时的典型表现 |
| --- | --- | --- |
| AWS IAM | 能否调用 EKS、SQS 等 AWS API | 错误中明确写未获准执行某个 `eks:*` action |
| EKS 访问映射 / Kubernetes 授权 | 这个身份在集群内能否 get/list 某类对象 | Pod、Deployment 页面 Unauthorized/Forbidden |
| 网络可达性 | 客户端是否能到私有 EKS endpoint | 连接超时，未必有权限错误 |
| 工作负载身份 | Pod 能否调用 AWS SQS 等服务 | 应用日志出现 SQS AccessDenied |

先确认当前身份，再判断报错来自哪层。以下是已有授权环境下的只读检查：

```bash
aws sts get-caller-identity --profile carelink
aws eks describe-cluster --profile carelink --region ap-southeast-1 \
  --name carelink-runtime \
  --query 'cluster.{status:status,endpoint:endpoint,vpc:resourcesVpcConfig}'
kubectl config current-context
kubectl auth can-i list deployments -n staging
kubectl auth can-i list pods -n staging
```

第一条返回账号和调用身份，不返回访问密钥。`describe-cluster` 成功也只证明 AWS API 可读；`kubectl` 还依赖正确 context、集群授权和网络路径。本地不能直达私有 endpoint 时，应使用已有、经过批准的 VPC 内执行路径，不能为了截图临时把集群改成公网。

### 3.1 人、流水线、Worker 应当有不同身份

GitHub Actions 用 OIDC 获取短期 AWS 身份，CodeBuild 的服务角色执行私网发布，Worker 用 EKS Pod Identity 读取和确认 SQS 消息，KEDA 用另一个身份读队列属性。它们不应共享一把管理员密钥。

Worker root 里的两个角色权限差异很具体：

```text
report-worker:
  sqs:ReceiveMessage
  sqs:DeleteMessage
  sqs:ChangeMessageVisibility

keda-operator:
  sqs:GetQueueAttributes
```

两者都只针对专用 Worker 队列。角色信任约束集群、namespace 和 ServiceAccount，还受 permissions boundary 限制。Boundary 是权限上限，本身不授予权限；实际权限还取决于角色策略及相关显式拒绝。[Worker 身份源码][worker-infra]

## 4. 读 plan 之前，先确认读的是哪份 state

Terraform 配置声明期望状态，state 保存资源地址与真实资源的对应关系。少了正确 state，工具可能尝试创建“同名新资源”；错用了另一个 root 的 state，影响范围会更严重。state bucket、key、region、workspace 与真实输入都属于交接内容。

不要把以下东西提交到公开博客或 Git：真实 `*.tfvars`、backend 凭据、state、plan、kubeconfig、SQL 导出和运行 Secret。`sensitive = true` 主要控制输出展示，不能使保存的 state/plan 自动变成不含敏感信息的文件。[Terraform 敏感数据说明](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)

### 4.1 先做离线检查

在干净的项目 checkout 中阅读脚本后运行：

```bash
python3 scripts/validate-iac-offline.py
```

该项目脚本负责离线验证与 mock tests。它不是云端 drift 检查，成功也不等于现有数据库可以安全修改。不要随意给不支持参数的脚本加 `--help` 后假设它不会运行；应先阅读入口与参数定义。

对单个 root，可在临时副本内用 `terraform init -backend=false`、`terraform validate` 检查语法和依赖。即使不连接 backend，provider 下载也可能访问网络；这不是完全断网操作。

### 4.2 再做真实 plan，保留退出码含义

下面是恢复时的操作模板，不是本次已经执行的命令。私下核实 backend 和输入文件后，才能运行；不能照抄一个示例账号或默认 HA 开关。

```bash
umask 077
TASK_PRIVATE_DIR="$PWD/.local/review-runtime"
mkdir -p "$TASK_PRIVATE_DIR"

terraform -chdir=infra/runtime init \
  -backend-config="$TASK_PRIVATE_DIR/backend.hcl"

terraform -chdir=infra/runtime plan \
  -var-file="$TASK_PRIVATE_DIR/runtime.tfvars" \
  -detailed-exitcode -out="$TASK_PRIVATE_DIR/runtime.tfplan"
PLAN_STATUS=$?
printf 'plan exit code: %s\n' "$PLAN_STATUS"
```

这个目录中两个输入文件必须预先由授权交接提供。退出码 0 表示无差异，2 表示有变化，1 表示错误。如果外层脚本启用 `set -e`，要用条件分支专门处理 2，避免把正常的“有变化”误判为执行失败。

查看保存的 plan：

```bash
terraform -chdir=infra/runtime show -no-color \
  "$TASK_PRIVATE_DIR/runtime.tfplan"
```

逐项回答：

| plan 里看到什么 | 要追问什么 |
| --- | --- |
| `+ create` | 是新增需求，还是 state/输入弄错造成重复创建？ |
| `~ update in-place` | 是否可能重启、故障切换或改变入口行为？ |
| `-/+` 或 `+/-` | 为什么必须替换？涉及数据库、分发或存储吗？ |
| `- destroy` | 是明确退役，还是把 HA 开关误设成 false？ |
| 看似 0 changes | 是否用了正确账号、root、state、输入和 refresh？ |

保存 plan 后，后续应 apply 已审核的那个 plan，而不是重新生成一个未经审核的新结果。plan 文件可能包含明文敏感数据，只能在私有路径保管。[plan 命令说明](https://developer.hashicorp.com/terraform/cli/commands/plan)

## 5. 从零恢复的顺序，为什么不止 Terraform

本项目源码支持多个层面的恢复，但没有一份已通过完整演练的“空账号一键重建”证明。恢复应沿依赖关系进行：

1. 恢复账号访问、state 位置、镜像与备份清单，先核对成本预算。
2. 确认保留的 bootstrap、ECR 和 IAM 资源归属，避免重复创建。
3. 审查 runtime plan，恢复网络、EKS、数据服务；数据库要指定恢复来源，不能用空库冒充原数据。
4. 恢复控制器、metrics-server、KEDA 等组件及其身份；Terraform 资源存在不代表 Helm 组件已安装。
5. 核对四个 schema、服务账号、迁移版本、CA 信任和运行 Secret。
6. 部署固定 release，等 Service/Ingress 对应的 ALB 健康。
7. 对接保留的 CloudFront 分发、S3 和响应头配置，验证公网登录与角色读取。
8. 核验 CodeBuild、GitHub 变量与自动发布开关，再恢复自动 CD。

数据库快照恢复会产生新的实例，端点可能变化；Redis Session 通常不是持久业务数据的恢复来源，用户可能需要重新登录。保留 CloudFront 分发才能保留它原来的默认域名，重新创建一个分发并不会获得同一个域名。

## 6. 面试时怎样把这件事讲清楚

> 我负责 CareLink 的 AWS 基础设施和 IaC 交接。部署按基础交付、运行环境、公网入口和 Worker 集成拆成不同 Terraform root，避免一个变更影响所有资源。网络上使用双 AZ，公共子网放 NAT，应用和数据库使用私有子网，公网流量从 CloudFront 经 VPC origin 到 internal ALB。操作前会核对账号、state 和实际输入，重点检查数据库替换及删除，而不是只看 plan 有没有报错。

进一步问“可以完全重建吗”，我会回答：源码、镜像、数据备份和身份交接共同构成恢复材料；已有环境交付和故障恢复验证过，但空账号从零完整恢复没有验收，不能声称一条 Terraform 命令就能复原整个系统。

**练习标准**：不看图，能分别画出浏览器入站和应用出站的路径；能解释 `eks:ListClusters`、Kubernetes Forbidden 和私网超时的差异；能指出 plan 中哪些变化会阻止自己继续执行。

[handoff]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/docs/platform/iac-handoff.md
[network]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/infra/runtime/network.tf
[worker-infra]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/infra/report-worker/main.tf
