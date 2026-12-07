---
title: "CareLink 云平台实战复盘：从 AWS、Kubernetes 到 CI/CD、故障恢复与自动扩缩容"
description: "复盘我在 NUS-ISS CareLink 课程团队项目中负责的云基础设施与 DevOps：架构、Terraform、EKS、发布追溯、安全扫描、节点/RDS/Redis/PITR 演练、HPA 与 KEDA，附操作步骤、证据索引和中英文面试回答。"
date: 2026-11-11
slug: "carelink-platform-devops-retrospective"
categories:
    - Documentation
tags:
    - AWS
    - Kubernetes
    - Terraform
    - DevOps
    - CI/CD
    - HPA
    - KEDA
    - 项目复盘
    - 面试
toc: true
---

在 CareLink 中，我最有价值的一段经历，不是把 Kubernetes 的 Pod 启动起来，而是回答三个更难的问题：**这次上线运行的是哪份代码？故障后究竟恢复了什么？看到副本增加，是否真的证明业务处理能力提高了？**

我们曾测到 EKS 替换节点约 125 秒 Ready，8 个业务副本约 235 秒全部 Ready，认证业务读取约 244 秒最终稳定恢复。这三个数字不能混用。另一次 HPA 测试里，控制器已经要求扩到 3 个 Pod，但第三个 Pod 在停止加压后才 Ready。自动扩缩容机制通过了，性能收益却不能由这次实验推出。

本文把这些工作整理成一份能复习、能操作、能在面试时解释的笔记。先理解系统，再读配置，最后沿着原始记录复核结论。第一次阅读可按正文顺序；面试前重点看第 8、10、11、16 节。

> **版本和时间边界**：本文核对的是本地保存的 main 提交 `24a9aa7009fe15b6dbdd0dc825419038f6cad97a`（2026-10-20）及 10 月 15—23 日的验收资料，并非声称已查询 11 月最新远端或在线状态。10 月 23 日已为控制费用关闭主要收费运行资源，保留恢复材料，自动 CD/ZAP 开关关闭。下文“已部署、已验证”描述当时的历史成果。阅读和写作没有重建 AWS、触发发布或重跑压测。

## 1. CareLink 是什么，我负责什么

CareLink 是 NUS-ISS 的课程团队项目，面向居家护理协调：护理管理员安排护理计划，护理人员查看任务、签到及记录服务，家属查看护理信息和报告，系统通过通知和报告帮助各方协同。

代码仓库：[Care-Giver-SE-Team2/carelink-platform](https://github.com/Care-Giver-SE-Team2/carelink-platform)。它包含 React 前端、Java/Spring Boot 后端、共享库、部署配置和平台脚本，不是只有后端，也不应被描述为已经投入真实医疗生产的系统。

我的主要职责是**板块二：云基础设施、交付流水线、运行环境，以及和板块三/四共同完成的云端验收**。

| 范围 | 我实际承担的工作 | 不应归到我名下的工作 |
| --- | --- | --- |
| 云基础设施 | Terraform、VPC、EKS、RDS、Redis、网络与入口集成、IAM 限定授权配合 | 所有业务领域模型、所有 Java 服务实现 |
| 应用交付 | GitHub Actions、ECR、CodeBuild、Helm、前端发布、发布后验收 | 把每位队友的业务功能都称为我开发 |
| 可用性 | 容量检查、跨 AZ 配置、节点/RDS/Redis 故障演练、PITR | 用单节点测试冒充整个 AZ 灾难演练 |
| 板块三协作 | 评审负载脚本，准备环境、指标和 HPA，运行云端实验并整理证据 | 负载生成器和 visit 业务改造全部由我独立实现 |
| 板块四协作 | 专用 SQS/DLQ、身份、独立 Worker、KEDA、云端扩缩容及中断恢复 | 报告任务拆分、业务幂等与报告内容算法全部由我实现 |
| DevSecOps | 集成和核验扫描，修复响应头/CSP兼容问题，保存报告 | 完整渗透测试、没有任何安全风险 |

团队交付并不等于每次测试都必须等所有人同时在线。队友交齐消息协议、启动参数、测试数据与业务断言后，我可以独立部署、执行约定的云测和采集指标；如果发现报告内容不正确，仍需要业务 Owner 确认预期和修代码。

## 2. 先把所有名词放到一张图里

![CareLink请求、持久化与异步Worker架构](assets/architecture.zh.svg)

[放大查看](assets/architecture.zh.svg) · [Mermaid源码](assets/architecture-source.zh.txt)

这是逻辑连接图，不表示所有资源在同一个子网，也不表示主库永远固定在图中的 AZ。RDS/Redis 切换后，主节点所在 AZ 可以变化。

| 名词 | 在这个项目中做什么 | 最常见的误解 |
| --- | --- | --- |
| VPC / Subnet | 网络边界与不同用途的地址段 | 有 VPC 就代表全部流量自动隔离 |
| AZ | 同一区域内分开的可用区 | 两个 AZ 就已经证明能承受整个 AZ 丢失 |
| EKS | AWS 托管 Kubernetes 控制平面 | EKS 就是那两台 EC2，或它免费 |
| EC2 Worker | 运行 Pod 的计算节点 | Pod 副本增加，EC2 一定也会自动增加 |
| Deployment / Pod | 管理应用副本 / 运行容器的实例 | Running 等于已经能处理业务 |
| Service / Ingress | 稳定服务发现 / HTTP 路由声明 | Ingress 对象本身就是负载均衡服务器 |
| ALB Controller | 根据 Ingress 等对象管理 ALB | 手写 YAML 就已经有健康的公网入口 |
| CloudFront / S3 | 公网内容分发 / 静态对象存储 | React 一定需要一个前端 Pod |
| NAT Gateway | 私有子网主动访问外网时的出口 | 浏览器请求都先经过 NAT 才到 ALB |
| Terraform / Helm | AWS 资源管理 / Kubernetes 应用配置与发布 | 两个工具管理同一层，任选一个就够 |
| ECR / CodeBuild | 镜像仓库 / 执行构建或发布命令的 AWS 服务 | ECR 会运行应用，CodeBuild 是业务服务器 |
| HPA / KEDA | 按指标扩应用副本 / 将事件源指标接入伸缩 | 其中一个会自动改造 Java 代码或扩数据库 |

### 2.1 一次页面访问经过哪里

1. 浏览器向 CloudFront 发 HTTPS 请求。
2. 页面、JS、CSS 从私有 S3 经 CloudFront 返回；OAC 约束源站访问，S3 不需要公开读。
3. React 在浏览器里运行，发出同源 `/api/...` 请求。
4. API 请求通过 CloudFront VPC origin 到私有 ALB。
5. ALB 按路径送到目标服务的健康 Pod；Ingress 声明服务关联，IP target 模式下数据面可直接到 Pod IP，不必把 ClusterIP 画成每个包必须经过的额外代理。
6. 服务读取自己的数据库，或通过内部 API 调用其他服务，然后返回 JSON。

历史配置中，用户到 CloudFront 是 HTTPS，CloudFront 到 S3 是签名 HTTPS，私有 ALB listener 是 HTTP。**不能把这套配置讲成所有跳都使用 TLS。** 核对文件是 [Ingress 模板][ingress]。

### 2.2 双 NAT、私有 ALB 和安全组怎么理解

私有应用子网的默认外网路由通常指向本 AZ 的 NAT，NAT 所在公共子网再经 Internet Gateway 出站。这样可以减少另一 AZ 的 NAT 故障对本 AZ 出站的影响。S3 Gateway Endpoint 等端点用于相应 AWS 服务访问，和公网 NAT 路径要分别看路由表。

ALB 是 `internal`，放在私有应用子网。图中不要因为它是入口就放进公共子网。安全组规则还要限制来源和目的端口，例如应用到数据库的连接范围。是否能连通，同时取决于路由、安全组、身份权限和应用监听，不能只看其中一项。

## 3. 后端的 client/server 到底在哪里

我们的形态可以描述为 **modular core + 三个独立服务**：core 保留多个领域模块，visit、report、notification 独立运行。四个 HTTP 服务通常各两个副本；report 后来又把 API 与异步 Worker 拆成不同运行角色。

这里的 client/server 是**调用关系**，不是必须有名叫 `client` 和 `server` 的两个目录，也不是只有 gRPC 才有。

![visit通过内部HTTP契约调用core的时序](assets/service-call.zh.svg)

[放大查看](assets/service-call.zh.svg) · [Mermaid源码](assets/service-call-source.zh.txt)

这表示实际存在的调用模式，不是声称所有 visit GET 都必经同一组内部调用。具体端点要沿 Controller → application port → infrastructure adapter 去追。

- `libs/core-api` 定义 `CoreApi` 契约；core 的内部 Controller 实现服务端接口。
- visit/report 的基础设施适配器作为客户端调用 core。
- report 也有调用 visit 的 `VisitApi` 路径；core 中保留的部分领域也会调用 visit。
- 内部路径 `/internal/v1/...` 不由公开 Ingress 暴露，但“不经公网路由”不能代替内部认证及权限控制。
- 这是 Java HTTP 契约与适配器的服务拆分。不能因为我另一个 Go 项目用 gRPC，就说 CareLink 也用 `.proto` Stub。

从源码定位，不必猜目录名字：

```bash
# 在 carelink-platform 仓库根目录，只搜索，不运行应用
rg --files libs services | rg '(CoreApi|VisitApi|Internal.*Controller|infrastructure/core)'
rg -n 'CARELINK_COREAPI_BASEURL|CARELINK_VISITAPI_BASEURL' services deploy charts
```

进一步读 [service-boundaries.md][boundaries]。这个文件还解释了四个 schema 的表归属以及移除跨服务表访问的过程。业务拆分是团队实现，我负责让服务在云端以正确地址、身份、Secret 和版本运行。

## 4. 持久化：主备、只读副本、Session 不能混在一起

| 组件 | 实际用途 | 已验证范围 |
| --- | --- | --- |
| RDS Primary + Standby | 同步主备，处理实例故障切换 | 一次受控切换后的认证业务读取恢复 |
| RDS Read Replica | 异步复制的读副本，供未来分流 | 资源已部署；当时没有应用读路由完成的证据 |
| 四个 schema/数据库与服务账号 | 区分服务的数据所有权 | 共享一个 RDS 实例，不是四套独立 RDS 故障域 |
| Redis Primary + Replica | Spring Session 外置，共享登录状态 | 一次切换、样本 Session 保留及读取恢复 |
| S3 | React 静态构建产物等对象 | 不把尚未验收的真实证书 PDF 链路写成完成 |
| RDS 备份 / PITR | 从历史时间点恢复数据 | 恢复到独立实例，验证前后标记记录 |

**Read Replica 不等于 Standby。** 本项目这种 RDS Multi-AZ DB instance 的 Standby 用于 HA，不负责普通读查询；读扩展需要 Reader 端点和应用路由。部署一个 Reader，不会让 Spring 自动把 SELECT 分过去。参考 [AWS 对 Multi-AZ 单备用实例的说明](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)。

Secrets Manager 管理凭据，KMS 用于相应加密能力；“Secrets Manager 把数据库加密了”是错误表达。Redis Session 外置则解决 Pod 更换后会话不必依赖原 Pod 内存，但不保证任何故障下 Session 永远不丢。

## 5. Terraform：我交付的不只是 AWS 控制台截图

Terraform 把资源的目标配置写成代码，Plan 显示相对于 state 和云端的预期变化，Apply 执行审过的变更。State 记录资源身份，可能包含敏感数据，不是可以随便上传的普通文档。

### 5.1 代码入口与创建顺序

| 目录/文件 | 内容 | 操作前要具备什么 |
| --- | --- | --- |
| `infra/bootstrap` | 私有版本化 state 存储等基础 | 明确已有桶是否由其他 state 管理 |
| `infra` | ECR、GitHub OIDC 与发布身份 | 账号、仓库信任边界 |
| `infra/runtime` | VPC、EKS、数据层、消息、相关身份 | 正确变量、权限边界、数据库恢复策略 |
| `infra/public-site` | S3、CloudFront、VPC origin、WAF 等 | 已就绪的 ALB 和审过的响应头策略 |
| `infra/report-worker` | 后续加入的专用队列/DLQ、订阅和身份资源 | 独立state与限定权限 |
| `deploy/report-worker`、Worker Chart | Worker/KEDA 运行配置 | 专用队列、身份和集群组件 |
| `docs/platform/iac-handoff.md` | 交接依赖与缺口 | 与后来的验收日期交叉核对 |

早期交接文档可能还写“KEDA 未安装、Checkov 未接入”，后续 10 月 18—19 日已经补齐相应验收。阅读文档必须看日期，不要把早期缺口清单当最终状态。

### 5.2 先离线，再读云端，再审 Plan

下面是操作顺序，不是执行本文时已经运行的命令。没有运行环境也可先完成第一步：

```bash
# 仓库根目录：检查脚本/命令可用性
python3 scripts/validate-iac-offline.py

# 只验证一个根模块的语法；不连接远程 backend
terraform -chdir=infra/runtime init -backend=false -input=false
terraform -chdir=infra/runtime validate
terraform -chdir=infra/runtime fmt -check
```

`init` 可能下载 provider；这不创建云资源。离线校验通过不代表真实账号权限、配额、资源 ID 或数据库恢复可行。

有授权且需要实际恢复时，再在**独立工作副本**装配私下保存的 backend 配置与输入：

```bash
# 示例：PRIVATE_RUN 必须指向自己的私有目录，不提交内容
export PRIVATE_RUN="$HOME/carelink-private-run"
export AWS_PROFILE=carelink
export AWS_REGION=ap-southeast-1

aws sts get-caller-identity
terraform -chdir=infra/runtime init -backend-config="$PRIVATE_RUN/backend.hcl"
terraform -chdir=infra/runtime plan \
  -var-file="$PRIVATE_RUN/runtime.tfvars" \
  -out="$PRIVATE_RUN/runtime.tfplan"
terraform -chdir=infra/runtime show -no-color "$PRIVATE_RUN/runtime.tfplan"
```

Plan 文件也可能包含敏感信息。重点看：

1. 数据库是否出现 replacement/delete；`-/+` 不是普通原地更新。
2. HA 开关是否同时影响 NAT、Redis、Reader 等多项资源。
3. 新节点规格、数量、子网和 AZ 是否符合容量目标。
4. CloudFront 分发是否保留身份；重建一个分发会得到不同默认域名。
5. 是否误用清理用变量或过期资源 ID。
6. 是否有其他工具/状态已经管理相同资源。

只有审查完这份具体 Plan，才进入 Apply；本文不提供一个能绕过这些检查的无条件重建命令。AWS 源码、Helm 对象、数据库备份、凭据、IAM bootstrap、CodeBuild 网络配置和 GitHub variables，是不同交付物。**有 Terraform 不等于一条命令就能恢复原数据库和所有集群对象。**

## 6. Kubernetes：每个对象到底解决什么问题

### 6.1 Deployment 保持副本，Service 提供稳定入口

Deployment 管理 ReplicaSet/Pod 的期望状态，Pod 被替换后 IP 会变，Service 用标签找到当前实例，给调用方稳定的名称，例如 `http://core`。

当时四个 HTTP Deployment 的基线是各 2 个副本，总共 8 个；Worker 另外计数。HPA 启用后 visit 可到 3，不能始终把运行总数说成固定 8。

```bash
# 以下云端命令要求有已重建/可用的集群，以及私有 API 网络连通性
aws eks update-kubeconfig --name carelink-runtime --region ap-southeast-1 \
  --alias carelink-review
kubectl --context carelink-review get nodes -L topology.kubernetes.io/zone
kubectl --context carelink-review -n staging get deployment,service,ingress
kubectl --context carelink-review -n staging get pods -o wide
```

`update-kubeconfig` 只是写客户端连接配置，不创建集群，也不会给调用者自动加权限。在 Mac 上执行 kubectl，不代表容器运行在 Mac。

### 6.2 三种健康检查各有职责

实际 [Deployment 模板][deployment] 使用 Spring Boot Actuator：

| Probe | 路径/间隔 | 用途 |
| --- | --- | --- |
| startup | liveness 路径，每 5 秒 | 给冷启动和迁移留时间；成功前不让其他两类探针误判 |
| liveness | `/actuator/health/liveness`，每 10 秒 | 发现存活检查失败，达到阈值后重启容器 |
| readiness | `/actuator/health/readiness`，每 5 秒 | 判断是否应成为可服务端点；失败不等于立即重启 |

默认 startup 失败阈值 36，visit 的后期覆盖值是 60。`60 × 5 秒` 是探针容忍窗口的量级，不是承诺每次启动需要 300 秒。成功后才会进入正常健康检查。

**Running 只说明容器在运行，Ready 才表示探针就绪；Ready 仍不能替代真实登录/API验收。** ALB 自己还有 target health，前端正常也不代表数据库业务读取正常。

### 6.3 滚动发布为什么需要空余容量

```yaml
# 摘录：charts/carelink-service/templates/deployment.yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

新 Pod Ready 后再退旧 Pod，有利于保持服务副本，但发布时可能临时多一个 Pod。如果两个服务并行 rollout，就要考虑两份 Surge；不能只按平时 8 个 Pod 算容量。

终止路径有 `preStop` 等待 10 秒、40 秒 termination grace，给端点摘除和应用退出留时间。这不等于所有长请求都保证无损，需要结合请求超时和连接排空验证。

### 6.4 跨 AZ 调度不是一句“两个副本”

本文固定提交的配置是：

```yaml
# 摘录；完整 selector 见原模板，不直接当完整 Deployment apply
maxSkew: 1
topologyKey: topology.kubernetes.io/zone
whenUnsatisfiable: DoNotSchedule
nodeAffinityPolicy: Honor
nodeTaintsPolicy: Honor
matchLabelKeys:
  - pod-template-hash
```

这和早期讨论过的 `ScheduleAnyway` 不同。最终配置按合格 AZ、同一 rollout revision 约束分布，并考虑节点亲和性与 taint；不能用旧建议解释新配置。`DoNotSchedule` 在约束无法满足时会造成 Pending，节点故障后是否还能排到剩余 AZ，需要看当时哪些域仍合格，而不是武断说“一定行”或“一定不行”。

还有两层区别：调度约束决定**新 Pod 怎么放**，不会为了恢复原拓扑自动搬走所有已经运行的 Pod；PDB 的 `minAvailable: 1` 约束受支持的自愿驱逐流程，不能防止 EC2 突然故障。

## 7. 容量怎么计算：requests 不是实际使用量

HA 升级时，把工作节点从 `t3.medium` 提升到 `t3.large`，一个重要原因是剩余节点能否装下业务的资源请求。

当时 8 个 HTTP Pod 的内存 requests：

```text
core:         2 × 768 MiB = 1536 MiB
visit:        2 × 512 MiB = 1024 MiB
report:       2 × 512 MiB = 1024 MiB
notification: 2 × 512 MiB = 1024 MiB
合计                         4608 MiB
```

4 GiB 物理内存已经小于 4608 MiB，何况 Kubernetes 调度看的是 **Allocatable**，还要给系统组件留空间。升级后的历史估算：7078.5 MiB Allocatable，减业务 4608、系统预算 1024、滚动 Surge 预算 1024，余量约 422.5 MiB；CPU 预算同样紧张。

这是**特定阶段的 requests 估算**。后来加了 KEDA 组件、Worker 和 HPA 第三个副本，要重算，不能继续拿这个数证明所有服务可以在单节点顶住峰值。

```bash
kubectl --context carelink-review describe node <NODE_NAME>
kubectl --context carelink-review top nodes
kubectl --context carelink-review -n staging top pods --containers
kubectl --context carelink-review -n staging get deploy visit -o json |
  jq '.spec.template.spec.containers[] | {name,resources}'
```

- `describe node`：看 Allocatable 和各 Pod requests，判断是否排得下。
- `top`：看最近观测使用量，判断当前是否吃紧。
- limits：运行时上限；CPU 可能节流，内存超限可能 OOM。
- Pending：看 Events，可能是 Insufficient memory/cpu，也可能是拓扑、taint或其他调度条件。

**排得下、跑得稳、扛得住峰值是三个不同结论。**

## 8. CI/CD：从一次提交到用户看到新版本

![从提交到公网验收与ZAP的完整CI/CD流程](assets/cicd.zh.svg)

[放大查看](assets/cicd.zh.svg) · [Mermaid源码](assets/cicd-source.zh.txt)

图描述后期已启用时的流程；扫描步骤还受相应配置与来源条件控制，关停后开关为关闭。

### 8.1 每个文件在哪里

| 文件 | 实际职责 |
| --- | --- |
| `.github/workflows/ci.yml` | 选择构建范围，组织检查，Quality gate，发布镜像/制品 |
| `.github/workflows/service.yml` | 单个后端服务的编译、测试、分析、依赖扫描、镜像构建 |
| `.github/workflows/deploy.yml` | 接收成功 main CI，核对来源，触发 CodeBuild、前端和公网验收 |
| `.github/workflows/deploy-frontend.yml` | 前端制品发布 |
| `deploy/codebuild/buildspec.yml` | VPC 内执行 kubectl/Helm 的具体命令 |
| `scripts/ci-release.py`、`select-ci-release.py` | 发布身份、可信基线、来源与产物验证 |
| `scripts/deploy-release.sh`、`deploy.sh` | 按发布清单进行后端更新 |
| `scripts/publish-frontend.py` | 发布静态前端及版本记录 |
| `scripts/check-public-deployment.py` | 公网提交号、登录和业务读取 |
| `.github/workflows/security-baseline.yml` | CD 后的受控 ZAP |

入口：[CI][ci]、[CD][cd]、[CodeBuild buildspec][buildspec]。不要拿早期分支里 `workflow_dispatch` + Mac runner 的文件，解释后来已改为 `workflow_run` + CodeBuild 的链路。

### 8.2 为什么 CodeBuild 要在 VPC 内

EKS 管理 API 是私有入口，GitHub 托管 runner 不天然能到达。我们的做法是由 Actions 使用 OIDC 临时身份触发已有的 CodeBuild 项目，CodeBuild 在 VPC 内连接 EKS API，执行部署。

CodeBuild 做的是平台命令执行，不是持续运行业务请求。GitHub 发布镜像的角色、触发 CodeBuild 的角色、CodeBuild 的执行角色、Pod 访问 AWS 的身份，各自负责不同权限。

### 8.3 为什么必须保存 digest 和完整清单

`main` 会继续变化，`latest` 标签也能变。只说“部署 main”无法证明具体用了哪一个镜像。一次可追溯发布应串起：

```text
Git commit SHA
  → 成功 CI run
  → 通过检查的镜像产物
  → ECR image digest
  → 完整 release manifest
  → CodeBuild run + Helm revision
  → Pod 实际镜像
  → 前端 version.json + 登录/读取验收
```

本项目按变更和构建输入判断增量复用，而不是每次重建所有服务。基线不存在、不可信或输入改变时回到全量检查。即使复用旧镜像，也要证明其源码和共享输入符合当前发布，不能把“没重建”理解为随便用旧版本。

### 8.4 为什么 report 要先于 visit

visit 可能产生 report 需要消费的新事件。如果先发布新生产者，旧消费者不认识消息，可能出现丢弃或不正确处理。因此后期部署顺序让 core 就绪、report 完成 rollout，再让 visit 和 notification 最多两个并行更新。CI 的编译/测试仍可并行。

这叫关注**跨版本兼容性与发布依赖**，不代表微服务必须永远串行发布，也不意味着“删旧代码就能随便并行”。协议和迁移保持兼容时，才有更大并行空间。

### 8.5 怎么复核一次发布，不凭绿色图标猜

GitHub CLI 是本地管理工具，下面都是读取：

```bash
gh run list --repo Care-Giver-SE-Team2/carelink-platform --workflow ci.yml --limit 10
gh run view <CI_RUN_ID> --repo Care-Giver-SE-Team2/carelink-platform
gh run view <CD_RUN_ID> --repo Care-Giver-SE-Team2/carelink-platform --log
# 历史 artifact 可能已按保留期过期，过期不代表当时没有生成
gh run download <CI_RUN_ID> --repo Care-Giver-SE-Team2/carelink-platform \
  --name <VERIFIED_RELEASE_ARTIFACT> --dir ./evidence-release
```

控制台路径：GitHub Actions → 对应 run → Jobs/Artifacts；AWS CodeBuild → Build projects → Build history → Build logs；ECR → Repository → Images → Digest；EKS → Cluster → Resources → Deployment → Pod 镜像。

CodeBuild 成功只证明命令执行完成；要继续看 `/version.json`、实际 Pod digest 和业务 smoke，尤其检查后端成功但前端发布失败的情况。

### 8.6 失败后怎么定位，回滚有什么边界

先看失败发生在CI、镜像发布、后端rollout、前端上传还是公网验收。后端rollout失败时保留`helm status`、Pod日志和Events；前端失败则保留发布清单、S3对象校验与CloudFront失效记录。不要对所有阶段都用“重跑一下”。

```bash
# 只读检查应用发布状态
helm --kube-context carelink-review -n staging history visit
helm --kube-context carelink-review -n staging status visit
kubectl --context carelink-review -n staging rollout status deployment/visit --timeout=60s
kubectl --context carelink-review -n staging describe deployment visit
```

项目保留手动选取已验证发布的入口，回退要选同一套兼容的服务digest和前端制品，并重新smoke。`helm rollback`只回滚Kubernetes发布配置，不会撤销Flyway的数据变更；如果新代码已迁移数据，必须先判断旧应用是否兼容，不能盲退。没有做过的恢复组合，不能承诺“一键回滚永远安全”。

### 8.7 简历里的 17 分钟怎么算

历史提交 `a260ed8` 的一个完整样本（[CI run 38885227115](https://github.com/Care-Giver-SE-Team2/carelink-platform/actions/runs/38885227115)、[CD run 38886305278](https://github.com/Care-Giver-SE-Team2/carelink-platform/actions/runs/38886305278)）：CI 从 18:08:24 到 18:18:00，CD 从 18:18:02 到 18:25:33，总跨度约 **17 分 09 秒**。这是一次观察值，不是平均值，也没有和手工部署做严格对照，所以不能写“提升效率 80%”。

面试可以说：*One recorded end-to-end release took about 17 minutes, including CI and deployment. I would not describe it as an average or a measured speedup.*

## 9. 安全扫描：五种工具分别检查哪一层

| 工具 | 扫描对象 | 本项目实际接入与限制 |
| --- | --- | --- |
| SonarCloud | 源码质量、安全规则及覆盖率等 | 服务工作流中配置 Token 后执行；不能说未配置也一定执行 |
| Trivy | 漏洞依赖等 | 这里用 `scan-type: fs` 扫服务目录，HIGH/CRITICAL 返回失败，`ignore-unfixed: true`；不是所有风险都阻断 |
| Gitleaks | Git 历史中的疑似密钥 | 生成脱敏 SARIF，防止凭据进入仓库；发现后还需处理凭据生命周期 |
| Checkov | Terraform 等 IaC 静态配置 | 已接入 CI，以基线识别新增发现；不需要 Apply 才能扫描 |
| OWASP ZAP | 运行中的 HTTP 页面、资源及响应 | 受控、未认证静态页面/资源被动基线，后期接入 CD 后流程；不是完整主动渗透测试 |

ZAP 不是审核 Java 源代码。我们用它发现响应头/CSP等问题，先开 PR 修配置并做页面兼容验证，再受控启用、复跑。CSP 收紧时要逐项验证 JS、字体、样式、接口和各角色页面；真实证书 PDF 链路当时未实现，因此不能拿样本 PDF 宣称业务验收通过。

Checkov 的 10 月 19 日记录是：**108 个资源，198 项检查通过，53 项历史发现，0 项新增，0 解析错误**。这表示当轮没有引入相对于基线的新发现，不表示 53 项风险已被修复。

同轮自动 ZAP 的高/中/低风险均为 0，仍有 3 类信息提示。它的结论只覆盖扫描范围与当时版本；不能用它推出“登录后所有 API 都没有漏洞”。源码见 [Checkov 扫描脚本][checkov] 和 [ZAP 工作流][zap]。

复习时可以先做本地扫描：

```bash
# 在干净的 Git clone 中执行，工具版本按仓库固定依赖安装
python3 -m venv .venv-checkov
. .venv-checkov/bin/activate
python3 -m pip install -r .github/checkov-requirements.txt
python3 scripts/scan-iac.py --help
python3 scripts/scan-iac.py --output "$PRIVATE_RUN/checkov-new-run"
```

输出目录必须是新目录；它读取 Git 跟踪的 Terraform，空扫描、解析错误不能当通过。不要在导出的无 `.git` 源码目录里直接假设能运行。

还有几项必须如实保留：

- 10 月 17 日保护规则核验中，`Quality gate` 是必需检查，但批准人数为 0，管理员未强制受保护；没有“所有 PR 至少一人批准”的证据。
- 已看过 ECR 镜像扫描结果，不等于已实现“读取 ECR findings 并按高危阻断发布”。Trivy 的服务依赖扫描不能冒充这道镜像扫描门禁。
- demo 审批晋级只是准备方案，按当时决定没有创建 demo 环境。
- CI 检查失败阻断后续发布，与 CD 之后 ZAP 发现问题，是不同时间点；不能声称后置扫描预防了该次已经发生的上线。

## 10. 故障演练：20 秒、44 秒和 244 秒怎么测

### 10.1 先定义业务恢复，再制造故障

测试前先记录镜像、节点、Pod/AZ分布、数据库/Redis端点、登录状态和请求基线。用三个角色建立真实 Session，持续做认证业务读取，而不是只请求 `/health`。

这批 HA 演练的业务读取是 6 条采样通道，名义上每 2 秒一次；故障后固定观察 300 秒。同时区分前端、已有 Session、新登录等探针。请求超时会导致实际发出的请求数低于理论槽位数，因此必须把未发出槽位单独记录。

```text
T0：操作者发出故障请求
  ↓
记录失败/成功请求以及耗时
  ↓
找到业务恢复的候选起点
  ↓
继续观察 30 秒稳定区间
  ↓
保存最终稳定恢复时间；如果之后又失败，不能拿早期短暂恢复冒充最终恢复
```

恢复用的是观察者记录的统一时间线；AWS 故障受理时间、资源事件时间和业务请求恢复分别保存。原始数据在 `metrics-summary.json`、每个场景的 `requests.csv/jsonl`、资源事件与 `states.jsonl`。

### 10.2 三个场景的真实结果

| 场景 | 故障后 5 分钟成功/已发出业务读取 | 成功率 | 最终稳定业务读取恢复 |
| --- | ---: | ---: | ---: |
| 单个 EKS 节点丢失 | 793 / 834 | 95.08% | 约 244 秒 |
| RDS 主备切换 | 859 / 871 | 98.62% | 约 20 秒 |
| Redis 主备切换 | 772 / 814 | 94.84% | 约 44 秒 |

**这些是每个场景一次低负载受控测试的观察值，不是长期 SLA。** 分母是实际尝试，不包括未发出的槽位。它们也不是同样的故障，因此不能只按百分比给三种服务排优劣。

![三项受控故障演练的请求与恢复结果，来自历史验收包](assets/ha-outcomes.zh.png)

图是根据保存的测试记录绘制的分析图，不是 AWS 控制台原生截图。

### 10.3 节点故障为什么有四个恢复时间

| 从故障请求开始 | 观察 | 自动还是人工 |
| --- | --- | --- |
| 约 125 秒 | 替换 Worker Node Ready | 自动节点恢复 |
| 约 235 秒 | 8 个 HTTP 业务副本全部 Ready | 自动调度和启动 |
| 约 244 秒 | 认证业务读取达到最终稳定恢复条件 | 未通过人工重启服务恢复 |
| 约 495 秒 | 业务副本跨 AZ 分布复原 | 有人工 Eviction |

人工恢复拓扑的第一步发生在业务稳定恢复之后。不能把 495 秒称为自动恢复时间，也不能把 244 秒称为连续完全停机：期间存在成功请求及短暂恢复。

节点失败能说明 EC2/Pod层面的恢复行为，**不能替代整 AZ 网络、数据库和出口同时受损的测试**。原图上的“双 AZ”是一种部署结构，故障范围由实际注入决定。

### 10.4 RDS 的 20 秒并不等于整个 AWS 切换完成

这轮业务读取约 20 秒稳定；AWS 切换完成事件约 32 秒；控制面 Available 约 75 秒；AZ 元数据更新约 364 秒。四个时钟观察不同对象。

应用恢复还受连接池、旧连接报错、DNS刷新、客户端重试及请求模式影响。所以面试里说：

> We observed stable authenticated reads about 20 seconds after requesting the RDS failover, using a 30-second confirmation window. That was application-level read recovery, not the completion time of every AWS control-plane update.

Redis 约 44 秒同理。样本 Session保留和读请求恢复，不足以证明所有会话永不丢、所有写操作零丢失或 RPO 为零。

### 10.5 如果重新做，实际步骤是什么

以下是**需要可控测试环境与限定权限的演练步骤**，不是让读者在共享环境随手终止实例：

1. 锁定环境、版本、目标资源和测试窗口，确认备份及停止条件。
2. 启动业务探针和资源采样，先观察健康基线。
3. 记录 `fault_requested_at_utc` 后只注入一个故障：节点丢失、RDS force-failover、Redis test-failover 分轮执行。
4. 不在中途手工重启应用冒充自动恢复；如果必须干预，记录时间、命令和原因。
5. 等待稳定确认，保存每请求结果、事件和资源状态。
6. 先计算业务恢复，再计算资源恢复和拓扑恢复。
7. 再做公网登录与业务验收，核对镜像/端点未被意外替换。

只读观察示例：

```bash
kubectl --context carelink-review -n staging get pods -o wide --watch
kubectl --context carelink-review -n staging get events --sort-by=.metadata.creationTimestamp
aws rds describe-events --source-type db-instance --duration 60 --region ap-southeast-1
aws elasticache describe-events --source-type replication-group --duration 60 --region ap-southeast-1
```

AWS 控制台分别看 EKS 的 Nodes/Pods、RDS 的 Logs & events、ElastiCache 的 Events。故障注入 API 是有副作用的操作，复现时应从对应轮次的 `injection.json` 核对真实方法，重新审目标，不复制历史实例 ID。

## 11. HPA：保持 70% 分母不变，再验证 2→3→2

### 11.1 70% 不是“请求数到了最大值的 70%”

这里的 HPA 指标是 CPU utilization，按 CPU request 计算。visit 单容器的 request 是 `100m`，即 0.1 个 CPU 核；目标 70% 对应平均使用量约 `70m`。它不是节点整体 CPU 70%，不是 CPU limit 的 70%，也不是 HTTP 请求数百分比。

```text
简化单容器情况：CPU utilization = 实际 CPU 使用 / CPU request × 100%
100m request，使用 80m → 80%
200m request，使用 80m → 40%
```

所以只保留 YAML 里 `70` 不够：若把 request 从 100m 改到 50m，触发条件已经变容易。本次核对并保留 `100m` 分母。

HPA 的简化计算是：

```text
desiredReplicas = ceil(currentReplicas × currentMetric / targetMetric)
例如：ceil(2 × 90 / 70) = 3
```

实际还受容差、采样、缺失指标、未 Ready Pod、上下限和稳定窗口影响，短暂越线不等于即时扩容。见 [Kubernetes HPA 算法说明](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)。

### 11.2 配置从哪来，如何看到最终生效值

Helm values 是分层覆盖的。不要只打开 `services/visit/deploy/values.yaml` 看到 `enabled: false` 就断言 staging 没启用。

- `charts/carelink-service/values.yaml`：共用默认值。
- `services/visit/deploy/values.yaml`：visit request `100m/512Mi` 等服务值。
- `deploy/environments/staging.yaml`：环境值。
- `deploy/environments/staging-visit-hpa.yaml`：后期 visit HPA 覆盖值。
- `scripts/deploy.sh`：决定实际装载顺序和适用服务。

最终关键配置：

```yaml
# 摘录：deploy/environments/staging-visit-hpa.yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 3
  targetCPUUtilizationPercentage: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
resources:
  limits:
    cpu: 400m
env:
  SPRING_DATASOURCE_HIKARI_MAXIMUMPOOLSIZE: "10"
  SPRING_DATASOURCE_HIKARI_MINIMUMIDLE: "1"
probes:
  startupFailureThreshold: 60
```

HPA 管副本数时，Deployment 模板省略固定 `spec.replicas`，避免每次 Helm 发布又把它覆盖成 2。`maxReplicas: 3` 是本次容量约束下的边界，不是 Kubernetes 的通用推荐值。配置源码见 [HPA覆盖文件][hpa-values]、[HPA模板][hpa-template]。

### 11.3 先检查 metrics-server 和容量

metrics-server提供 HPA 所需的资源指标；它不是完整长期监控平台，也不能代替历史曲线存储。

```bash
kubectl --context carelink-review get apiservice v1beta1.metrics.k8s.io
kubectl --context carelink-review -n kube-system get deployment metrics-server
kubectl --context carelink-review -n staging top pods
kubectl --context carelink-review -n staging get hpa visit -o yaml
kubectl --context carelink-review -n staging describe hpa visit
```

预期：metrics API Available、指标可读、HPA target不是持续 `<unknown>`。如果读不到指标，先检查组件与请求设置，不要继续增加压力赌它会扩容。

### 11.4 为什么最后用了隔离测试

不能为了触发 HPA，持续提高线上流量，或偷偷把 70% 改低。我们先做过 25% 的机制观察，后来为了验证约定的 70%，在独立 namespace、合成数据库和 Redis 的条件下测真实认证读取，复用已有节点。

隔离并不意味着零影响：CPU、内存和网络仍可能共享，因此要限流、限容器CPU、检查节点余量、监控公网。测试环境和线上环境的差异也必须记录，不能当作线上峰值容量测试。

正式 70% 轮次记录：

| 参数 | 来源与用途 |
| --- | --- |
| namespace | `carelink-hpa-isolated-20261020`，区分独立测试对象与 `staging/visit` |
| application commit | `87055b5...`，保留镜像与代码一致性 |
| CPU request / target | 100m / 70%，保持计算基数 |
| 副本 | min 2 / max 3，约束共享节点开销 |
| CPU limit | 400m，约束新 Java Pod启动资源 |
| 连接池 | max 10 / minIdle 1；不能为减资源随意把并发审计需要的连接挤掉 |
| 业务 | 合成数据下的认证 work-pack 读取；GET仍可能写审计 |
| 成功主轮次 | 1920 次读取，另有120次补充读取 |
| p95 | 主轮次约241.464 ms，不把它冒充两轮合并后的p95 |
| 共享节点观测峰值 | CPU约40.99%，内存约73.73% |

一次连接池上限3的尝试失败：570次发起中84次失败，另有450次 dropped，按停止条件退出。这轮**没有算进成功结果**。独立审计事务需要连接余量，这是不能只从“限制成本”考虑参数的实际教训。

### 11.5 负载工具怎么运行，怎么看是不是业务成功

队友交付的入口是 [tools/visit_hpa][load-tool]。这是 Python 负载工具，不要把它介绍成 k6。

```bash
# 仓库根目录；先校验工具，不发请求
python3 -m unittest discover -s tools/visit_hpa/tests -v
python3 tools/visit_hpa/load.py --config tools/visit_hpa/example.local.json
python3 tools/visit_hpa/load.py --help
```

不加 `--execute` 时工具做离线检查，不登录、不查 DNS。真正执行前，复制示例到私有目录，填写本轮合成用户与 fixture、准确地址、部署版本、窗口、RPS阶段、停止条件；凭据由指定环境变量提供，不能写进博客或命令行参数。

```bash
# 只在环境、数据、负载上限已确认后执行；必须使用本轮新输出目录
python3 tools/visit_hpa/load.py \
  --config "$PRIVATE_RUN/hpa-run.json" \
  --output "$PRIVATE_RUN/results/hpa-run-unique" \
  --execute
```

配置中的 approval只是输入约束，不会自动验证真正有人审过、也不证明部署版本正确。`example.joint.json` 的候选 5RPS方案，不等于最终隔离轮次的配置；复现旧结果要读该轮 `manifest.json`。

工具统计必须分清：

- HTTP 200：仅状态码通过。
- businessPassed：还要验证 JSON、visit/elder、状态、版本与任务等断言。
- dropped：生成器没有按计划发出的迭代，不是成功，也不直接等于服务器拒绝。
- setup：登录/CSRF准备，和业务负载分开。
- `work-pack`：一次读取；`check-in`：读→写→再读，一次迭代不等于一个HTTP请求。

停止用 Ctrl+C，或在当前输出目录创建 `STOP` 文件；工具停止新增请求，不代表已经发出的写请求自动撤销。`manifest.json` 保存配置和版本身份，`requests.jsonl` 保存逐请求结果，`summary.json` 保存汇总，`worker-cleanup.json` 检查本机生成器是否退出干净。

### 11.6 同时采样，才能画出真实时间线

在另一个有集群网络权限的终端，记录 **测试 namespace**，不能拿 staging 的两副本截图冒充隔离场景的历史峰值。

```bash
export TEST_NS=carelink-hpa-isolated-20261020
mkdir -p "$PRIVATE_RUN/hpa-observer"

# 一个采样点；循环执行时给每次结果独立时间戳并保留命令失败
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
kubectl --context carelink-review --request-timeout=20s -n "$TEST_NS" \
  get hpa visit -o json > "$PRIVATE_RUN/hpa-observer/$STAMP-hpa.json"
kubectl --context carelink-review --request-timeout=20s -n "$TEST_NS" \
  get deployment visit -o json > "$PRIVATE_RUN/hpa-observer/$STAMP-deploy.json"
kubectl --context carelink-review --request-timeout=20s -n "$TEST_NS" \
  get pods -l app.kubernetes.io/name=visit -o json \
  > "$PRIVATE_RUN/hpa-observer/$STAMP-pods.json"
```

完整实验还记录节点CPU/内存、数据库连接、在线探针、采样错误和压力阶段。命令超时的文件不能填零或画成健康；UTC原始时间统一后再换成新加坡时间展示。

![70% HPA隔离实验：期望副本、Ready副本、CPU与节点资源时间线](assets/hpa70-cycle.zh.png)

这张图来自采样数据绘制，不是 AWS 自动提供的一张历史 HPA 页面。蓝线是 Desired，绿线是 Ready；两条线重叠时后画的线会盖住另一条，不是图里少了一组数据。

### 11.7 第三个 Pod 为什么停压后才 Ready

本轮时间线（新加坡时间）：

1. 14:38:16：HPA发出扩到3的事件。
2. 14:38:31：停止加压。
3. 14:40:11：第三个Pod Ready，较扩容事件晚约115秒。
4. 14:43:46：自动缩回2。

扩容是多个阶段：控制器决定副本→创建Pod→调度→容器启动→Spring/Flyway初始化→探针就绪。CPU上限、启动工作与集群条件可能影响耗时，但没有分阶段证据就不应断言115秒全部由某一个因素造成。

这次证明了**保持70%目标和100m request时，自动2→3→2成立**。它没有证明第三个Pod在压力峰值分摊了请求，也没有证明p95改善。后续若验证收益，应延长安全的持压窗口，等待新副本Ready后继续观察，并做同版本、同负载、同数据的固定副本对照实验。

### 11.8 现实里70%和最大副本怎么定

70%是需要验证的策略参数，不是平台替你计算出的“最大请求数”。实际工程可按这个过程：

1. 定义用户体验目标，例如测试目标p95、错误率；数字由业务约定，不能倒推伪造。
2. 在代表性数据和请求组合下测单副本曲线，找到延迟明显恶化前的负载区间。
3. 根据CPU、内存、GC、连接池和下游瓶颈设置requests/limits。
4. 给冷启动留提前量；若瓶颈不是CPU，评估RPS、并发或队列延迟等指标。
5. 用节点可调度容量、数据库连接额度、下游限额和费用共同约束maxReplicas。
6. 做固定副本与自动伸缩的可比实验，验证收益与缩容稳定性。

HPA增加Pod，不能解决所有数据库瓶颈，也不会自动给EC2增加容量。本项目没有以这轮测试证明节点自动扩容。

## 12. KEDA：证明“有两个Worker”之后，还要证明它们做了什么

### 12.1 队友和我的交接接口

任务粒度必须先明确：如果一条 `ReportRequested` 处理所有老人，增加Worker也不能把这条消息凭空拆开。板块四负责把任务明确为可独立处理的老人＋周期等业务键，并提供启动profile、消息JSON、幂等预期与验证方法；我负责专用队列、身份、部署、伸缩和云测。

`report-api` 保持两个常驻Pod，独立 `report-worker` 才允许缩到0。旧批量定时器与新Producer要明确开关，避免两条路径同时生成报告。

![KEDA控制关系与Worker拉取消息的区别](assets/keda-flow.zh.svg)

[放大查看](assets/keda-flow.zh.svg) · [Mermaid源码](assets/keda-flow-source.zh.txt)

消息不经过KEDA再送给Worker。KEDA观察事件源并参与副本控制，Worker自己从SQS拉取和确认消息。

### 12.2 当时的真实配置

```yaml
# ScaledObject关键字段摘录；不是可直接apply的完整文件
scaleTargetRef:
  name: report-worker
pollingInterval: 15
cooldownPeriod: 300
minReplicaCount: 0
maxReplicaCount: 2
triggers:
  - type: aws-sqs-queue
    authenticationRef:
      name: report-worker-sqs
    metadata:
      queueURL: "<本轮专用队列URL>"
      awsRegion: ap-southeast-1
      queueLength: "1"
      activationQueueLength: "0"
      scaleOnInFlight: "true"
      scaleOnDelayed: "false"
```

- `pollingInterval: 15`：KEDA零副本状态等情况下的轮询配置，不是承诺15秒内完成冷启动。
- `queueLength: 1`：每个副本对应的目标队列量，不是SQS最多只能放1条消息。
- `scaleOnInFlight: true`：把正在处理的消息计入伸缩计算，不只看Visible。
- `cooldownPeriod: 300`：回到零副本的冷却配置；还需考虑控制循环和Pod退出，不等于精确300秒必然退出完。
- 0/2：本次约定的上下限。KEDA和它管理的HPA共同完成伸缩，不要再人工创建一个CPU HPA抢同一Worker的副本控制权。

实际模板见 [Worker Chart][worker]；[KEDA官方SQS说明](https://keda.sh/docs/2.22/scalers/aws-sqs/)用于理解字段，文档版本晚于本次使用的2.21.0，复现以固定Chart/源码为准。

KEDA安装在本轮被限定观察staging；Worker与KEDA读队列使用有界的Pod Identity权限。给KEDA读属性的权限，不等于把Worker的消费/删除权限、数据库权限都给它。

### 12.3 测试按四轮逐步扩大

| 轮次 | 实际操作 | 通过条件 |
| --- | --- | --- |
| 固定Worker | 先固定1个Worker，SNS投递1个合成任务 | SQS被消费，报告结果和消费记录正确，DLQ为0 |
| 0→1→0 | 空队列、零Worker开始，投递1个任务 | 自动启动、处理、排空、冷却后归零 |
| 0→2→0 | 投递不同业务键任务 | 自动扩到2；逐Pod证明各自处理；数据正确；自动归零 |
| 在途任务中断 | 分别做正常终止和强制终止 | 正常退出完成在途任务；强制退出后自动重投/接管，结果无不可接受重复 |

第一轮0→1→0从投递到1个Ready约49秒；初轮0→2→0到2个Ready约87秒，采样约5秒。它们是Worker冷启动观测，不是网站停机时间。

最初只有“两Pod Ready和数据库6份报告”，无法确定两个Pod是否都处理过任务。补测通过受控60秒等待制造可观察的在途窗口：两个AZ的两个Pod分别处理独立任务，等待区间重叠约47.8秒，最终6份报告、2份basis、2条消费记录并自动归零。**人为等待证明的是控制/处理链路，不能作为吞吐提升两倍的证据。**

![KEDA逐Pod处理补测时间线，包含受控等待条件](assets/keda-per-pod.zh.png)

本轮AI关闭，不调用Bedrock。数据库里的报告是应用代码在合成数据条件下产生的业务结果；验收HTML/图表是对采样日志的整理，两种“报告”不是同一件事。

### 12.4 实际怎么操作与取证

先读配置和健康状态，不急着发消息：

```bash
kubectl --context carelink-review -n keda get deployment,pods
kubectl --context carelink-review get apiservice v1beta1.external.metrics.k8s.io
kubectl --context carelink-review -n staging get scaledobject report-worker -o yaml
kubectl --context carelink-review -n staging get triggerauthentication report-worker-sqs -o yaml
kubectl --context carelink-review -n staging get deployment report,report-worker
kubectl --context carelink-review -n staging get hpa
```

启动采样后，再按交接的消息契约生成**唯一事件ID、明确老人/周期的合成任务**。本次是手动SNS投递；没有因此验收完整定时Producer/Outbox链路。不要凭博客猜一份JSON字段就向现有Topic发消息。

有了经过核对的JSON和限定Topic，投递的命令形式是：

```bash
# 有副作用：只用于已确认的测试Topic、合成任务和时间窗口
aws sns publish --region ap-southeast-1 \
  --topic-arn "$TEST_TOPIC_ARN" \
  --message "file://$PRIVATE_RUN/report-requested.json"
```

是否需要MessageAttributes、Raw Message Delivery及怎样包装event，以队友契约和实际订阅过滤策略为准。记录SNS返回ID、事件ID、业务键、投递时间，后续和日志/数据库对应。

```bash
# 只读；QUEUE_URL由当轮私有配置提供
aws sqs get-queue-attributes --region ap-southeast-1 \
  --queue-url "$QUEUE_URL" \
  --attribute-names ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed

kubectl --context carelink-review -n staging get pods -o wide
kubectl --context carelink-review -n staging logs <WORKER_POD_A> --timestamps
kubectl --context carelink-review -n staging logs <WORKER_POD_B> --timestamps
```

日志要在Pod退出前导出，缩到0后再查已删除Pod通常拿不到原日志。若有集中日志，按当轮时间、Pod和任务ID查询。不要直接输出完整业务正文、token或个人资料。

数据库核验不是看“表里有几条数据”就结束：

1. 先记录本轮业务键的基线数量。
2. 找到每个事件/业务键对应的报告、basis和消费记录。
3. 这轮约定每个独立任务3类报告、1份basis、1条消费记录；两任务对应6/2/2。
4. 相同事件ID重投和不同事件ID同业务键的测试，分别对照预期。不同ID可以产生不同消费记录，不能机械要求所有表都完全不增加。
5. 使用队友提供且与该版本schema一致的核验SQL，保存只读结果与断言；不要编造一份不认识表结构的SQL。

逐Pod图与数据库图必须同一轮、同一组任务；早期两张证据摘录来自不同轮，不能拼成一次处理的前后关系。完整同轮补测见文末资料索引。

### 12.5 SQS图里“Empty Receives”不是错误数量

| SQS指标 | 读法 | 容易误判的地方 |
| --- | --- | --- |
| Visible | 当前可被领取的积压 | 为0不代表所有业务结果已经落库 |
| NotVisible | 已被领取、暂不可见的在途消息 | 大于0不等于消息丢了 |
| Delayed | 延迟可见的消息 | 不是处理失败次数 |
| AgeOfOldestMessage | 最老未处理消息的年龄指标 | 上升可能是等待/重试，须看任务日志 |
| Sent | 发送计数 | 不直接等于成功业务任务数 |
| Received | 领取计数 | 重投可能让一条消息被领取多次 |
| Deleted | 成功删除操作计数 | 不是严格的独立任务成功数量 |
| EmptyReceives | ReceiveMessage没拿到消息的次数 | 空队列轮询也会出现，不是错误 |
| SentMessageSize | 消息体大小 | 不是报告PDF大小 |

这些指标有近似值和采样聚合语义。用[官方SQS指标定义](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)解释含义，用逐任务数据库断言确认业务完成。

### 12.6 强制退出为什么没有丢任务

在强制中断补测中，人为120秒等待暴露在途窗口；实际故障是Kubernetes以1秒grace终止目标Pod。消息未成功确认删除后，后续由另一Pod领取并处理，未手动补发。

原始记录约131.6秒后观察到另一Pod开始处理，约267.7秒后核验最终数据。后者是“首次验证结果”的观察上界，不等于精确事务提交时间。被删除Pod的exit code没有保留，所以不能声称一定是137。

业务侧幂等、唯一约束、SQS可见性/续租和确认时机共同支撑恢复。**KEDA只负责伸缩，不负责把数据库事务变成exactly-once。** 正常配置在测试后恢复为等待0秒。

## 13. PITR：恢复数据库不能只看 Available

HA处理机器故障，备份处理错误数据。误删除会被同步到Standby，所以主备不能替代备份。

PITR（Point-in-Time Recovery）是把数据库恢复到指定历史时刻。我们当时已有7天自动备份、可恢复时间窗口和加密，但必须实测数据时间边界。

### 13.1 这次实际步骤

1. 读取源库 `EarliestRestorableTime`、`LatestRestorableTime`、备份保留和加密配置。
2. 使用专用测试schema/标记，提交唯一记录A并记录提交确认时间。
3. 选择恢复点T，随后提交记录B；确保T处于A/B两次提交之间。
4. 等待可恢复时间推进，确认本轮时间在可恢复窗口内。
5. 调用恢复操作创建**独立私有测试RDS**，不改生产连接。
6. 自动轮询实例状态，再通过TLS连接执行只读核验。
7. 验证源库A/B仍存在；恢复库A存在且值/哈希匹配，B不存在；四个服务schema存在。
8. 保存结果，删除仅本轮临时恢复资源及测试标记，撤回临时权限。

只读预检命令形式：

```bash
aws rds describe-db-instances --region ap-southeast-1 \
  --db-instance-identifier <SOURCE_DB> \
  --query 'DBInstances[0].{State:DBInstanceStatus,Retention:BackupRetentionPeriod,Earliest:EarliestRestorableTime,Latest:LatestRestorableTime,Encrypted:StorageEncrypted}'
```

T必须用明确时区；不要把本地时间字符串当UTC。恢复API涉及创建收费资源和访问已有数据，需要正确子网、安全组、KMS与限定权限，不能只凭实例名直接复用教程执行。

### 13.2 本次结果说明了什么

| 时间边界 | 观察耗时 |
| --- | ---: |
| 恢复请求→首次Available | 约777.0秒 |
| 恢复请求→首次TLS查询 | 约778.6秒 |
| 恢复请求→标记核验通过 | 约781.1秒 |

![PITR独立实例恢复与数据核验的历史结果](assets/pitr-recovery.zh.png)

约781秒是**独立恢复和数据核验**，没有把应用切到恢复库，因此不是生产端到端RTO。Available约30秒采样一次，是首次观察时间，不是状态改变的精确时刻。两个标记证明本次时间边界，不能推出所有业务数据零丢失。

人工决定恢复时点和发起请求，AWS负责恢复实例，脚本轮询和核验。它不等于“系统发现误删除后自动做PITR”。

## 14. AWS到底截哪里：让每张图只证明一件事

**先区分四类材料：配置截图、现场状态截图、历史事件、根据原始数据生成的曲线。** 配置说明目标，状态说明拍照当时，事件说明控制器做过什么，曲线说明一段时间的观测。它们不能互相替代。

下表是运行环境存在时的控制台导航；界面文字可能随AWS版本调整。项目已经关停，今天的空列表不能反驳过去的事件，但也不能伪装成仍在运行。

| 想讲什么 | AWS/GitHub进入路径 | 应框出哪些字段 | 能说什么、不能说什么 |
| --- | --- | --- | --- |
| 双AZ节点 | EKS → Clusters → carelink-runtime → Compute/Nodes | 两个节点、实例类型、AZ、Ready | 配置与当前节点状态，不是故障恢复曲线 |
| 应用部署 | EKS → Resources → Workloads → Deployments → namespace → visit | namespace、Desired/Ready、镜像、创建/更新时间 | 拍摄时有几个可用副本 |
| CPU request | Deployment/Pod详情 → Raw view | `spec.template.spec.containers[].resources.requests.cpu`，Pod则无template一层 | 100m分母；Structured view没展示并不代表没配置 |
| HPA目标 | EKS → Resources → HorizontalPodAutoscalers → 对应namespace/visit | target70、min2、max3、scaleTargetRef | 声明策略，不能只凭这张证明2→3→2 |
| HPA动作 | HPA详情Events或导出Kubernetes Event | `SuccessfulRescale`、New size3/2、reason、时间、对象namespace | 自动控制器动作；还要对应Ready状态 |
| Worker | EKS → Resources → Deployment/Pods → report-worker | Pod名、节点、AZ对应关系、镜像、Ready | 两Pod就绪，不等于都执行过任务 |
| KEDA配置 | 集群资源若可展示CRD则看ScaledObject；否则kubectl导出 | min0/max2、queueLength、polling、cooldown、认证引用 | 伸缩参数来源；AWS并不必然有专门KEDA页面 |
| 消息链 | SNS → Topics → Subscriptions；SQS → Queues → 专用队列 | 订阅目标、过滤策略、DLQ关联 | Topic到Queue关联，不自动证明业务成功 |
| 消息变化 | SQS → 专用Queue → Monitoring，或CloudWatch → Metrics → AWS/SQS | 时间范围、时区、Visible、InFlight、Deleted、DLQ | 历史近似队列行为；配合逐Pod和数据库 |
| RDS主备/Reader | RDS → Databases → 实例 → Configuration / Connectivity / Events | Multi-AZ、Writer/Reader区别、切换事件 | 已有主备，不代表应用已读写分离 |
| Redis | ElastiCache → Redis缓存/复制组 → 节点与Events | Primary/Replica、AZ、事件 | 节点切换；Session是否保留另验 |
| NAT与路由 | VPC → NAT Gateways / Route tables | 两个AZ、子网、默认路由目标 | 出站结构；不是公网请求入口 |
| S3安全 | S3 → Bucket → Permissions / Properties | Block Public Access、Bucket policy、版本控制 | 私有桶与访问约束；别展示敏感对象内容 |
| 入口/WAF | CloudFront → Distribution → Origins/Behaviors；WAF → Web ACL | S3 OAC、私有origin、API路径、关联规则 | 网络与防护配置，不是安全无漏洞证明 |
| 发布证据 | GitHub Actions + CodeBuild Build history + ECR Images | 同一SHA、run、digest、完成时间 | 能追溯同一次发布，不能混不同轮次 |

### 14.1 为什么carelink-dev能做一些事，却在EKS页面Unauthorized

AWS资源访问与Kubernetes资源授权有多层：

1. AWS IAM是否允许 `eks:ListClusters`、`eks:DescribeCluster`、控制台需要的 `eks:AccessKubernetesApi` 等操作。
2. EKS访问条目/关联策略或RBAC是否允许该身份读取目标namespace对象。
3. 访问Kubernetes API所需网络是否可达。

`Clusters(0)`同时带AccessDenied，是没有读取成功，不是证明账号里没有集群；Pod列表报Unauthorized也不是零Pod。不同操作还可能由不同执行身份完成，例如CodeBuild部署角色与浏览器carelink-dev不是同一个身份。

应逐层核对，只增加需要的读权限，不因截图方便给管理员权限。不要把权限错误截图当作资源不存在的证据。

### 14.2 HPA最少准备六张/组证据

1. **部署身份**：测试namespace、镜像digest与代码版本。
2. **资源与策略**：CPU request100m、target70、min2/max3。
3. **初始2 Ready**：带时间，确认开始状态。
4. **扩容事件与3 Ready**：HPA事件和就绪时刻分别展示。
5. **完整曲线**：压力阶段、CPU/request、Desired/Ready；解释第三Pod延迟。
6. **缩回2＋业务结果**：HPA仍存在时自动缩容、最终2 Ready、请求统计与公网探针。

历史 `hpa-events.json` 是从集群API导出后保存在本地证据包的文件，不是AWS控制台里的一个菜单。Kubernetes Event有保留时限，测试时导出是为了日后还能复核。

### 14.3 KEDA最少准备六张/组证据

1. 专用SQS和DLQ、SNS订阅。
2. ScaledObject的0/2、队列量、冷却配置。
3. 起始队列空、Worker0、report API仍2 Ready。
4. 同时间段SQS和Desired/Ready副本曲线。
5. **同轮两个Pod日志**：不同Pod、不同任务、处理时间；Pod→Node→AZ映射另附。
6. **同轮数据库断言＋归零**：任务业务键、期望/实际报告数、basis与消费记录、最终队列/DLQ/Worker状态。

对于第五张，可以把脱敏日志摘录做成等宽文本图，但标题写“日志证据摘录”，不要伪装成AWS原始控制台截图。日志只是Started还不够，要联到最终结果。

## 15. 成本、关停和恢复也是平台工作的组成部分

双AZ节点、EKS控制平面、NAT、RDS主备与Reader、Redis副本、端点和存储都有成本；Pod缩到0不等于这些服务停止计费。预算提醒也不会自动强制停止开销。

10月23日的历史账单核验中，按Project标签归集的CareLink用量约US$137.53，账号10月总用量约US$142.53，都是未扣Credit、未含税口径；Bills当时显示约US$40.53待结算应付。**这是当时的Pending观察，不是本文新核验的最终银行卡扣款。** Credit余额页面也要区分已结算与含当月待结算的预计使用。

这段经历的教训是：最初做HA时就应同时列出每小时新增资源、预计保留时长、告警接收人及停止责任人，而不是等总额变大才查看账单。本文不拿旧价表给出今天的AWS报价。

实际关停顺序包括：先暂停自动CD/ZAP，停伸缩并缩应用，再解除入口依赖，删除主要收费运行资源，保留加密数据库快照、ECR、S3/远程state、日志和基础身份等。保留项可能仍有存储费，所以不能说费用绝对归零。

重新恢复时需：

```text
身份/预算/快照核验
 → 正常IaC输入与state核对
 → 网络、EKS、数据库恢复、Redis与身份
 → 集群组件、Secret/CA、Helm应用
 → 新ALB与VPC origin / CodeBuild网络关联
 → 原CloudFront分发恢复
 → 登录、API、版本与队列验收
 → 最后打开自动CD/ZAP
```

数据库从快照恢复，Redis Session不作为恢复承诺，用户可能要重新登录。不要用清理时解除删除保护的临时Terraform副本重建，也不要照抄旧ALB/Subnet ID。

## 16. 对照Proposal：做到了哪里，哪些不能包装成完成

原Proposal的§4.3/4.4和§5.5确实包含双AZ、HPA/KEDA、五项故障演练、Checkov、ZAP、PR review和demo审批等目标。它是团队目标，不等于所有业务实现都属于板块二，也不等于每个承诺已经被实验覆盖。

| 原目标 | 本文所核验的实际情况 | 应如何表达 |
| --- | --- | --- |
| 双AZ、托管数据HA | 资源部署，节点/RDS/Redis实测 | 已部署并做指定范围演练；非整个AZ失效验收 |
| RDS备份/PITR | 独立实例恢复，A/B标记通过 | 恢复数据已验证，未做应用切库RTO |
| Active-Standby约30秒接管 | 当时决定暂缓 | 尚未完成；ShedLock不能替代固定Leader/Standby |
| visit HPA | 70%/100m，隔离2→3→2通过，随后受限启用 | 机制通过；性能收益、峰值签到场景另论 |
| report KEDA | 独立Worker四轮合成/AI关闭云验收 | 队列伸缩和指定中断恢复通过 |
| 每周Producer→AI报告 | 本轮手工SNS投递，AI关闭 | 未由KEDA验收证明完整定时/Bedrock链路 |
| Read Replica承接报告查询 | Reader部署 | 应用读路由未有完成证据 |
| Redis缓存提升p95 | Session已用，缓存比较未在本轮验证 | 不宣称性能提升幅度 |
| 共享脚本、自动staging CD | CI/ECR/CodeBuild/Helm/S3/Smoke/ZAP联通 | 当时已验证；关停后开关暂停 |
| Checkov | 合并、真实CI通过，有历史基线发现 | 已接入，非所有风险清零 |
| 一人批准、demo人工晋级 | 历史核验批准人数0；demo未创建 | 不能宣称完整审批制度已经落地 |
| 所有资源一键Terraform重建 | 已交接多根IaC；部分bootstrap/组件/执行器仍需装配 | 没有完整从零一键复现的证明 |

老师Pre里的Physical Architecture适合讲技术选择、网络和持久化；DevOps适合讲源码/制品、流水线和技术发现；Demo展示真实业务流程与质量属性证据。汇报时用现状图，或在Proposal图上标“实现/调整/待验”，不要沿用包含旧架构和未完成承诺的图不做说明。

### 16.1 面试一分钟介绍

**中文口头版：**

> CareLink是我们在NUS-ISS做的居家护理协调课程项目。我负责云基础设施和DevOps，把四个Spring Boot服务部署到跨两个AZ的EKS，前端通过私有S3和CloudFront发布。我建立了GitHub Actions到ECR和VPC内CodeBuild的交付链路，用Helm发布并做登录和业务读取验收。随后我做了节点、数据库、Redis恢复和PITR演练，并和队友完成HPA、KEDA云测。我的重点是把部署配置和真实运行证据连起来，同时明确哪些结果只来自受控实验。

**English：**

> CareLink was a team course project at NUS-ISS for coordinating home-care services. I was responsible for cloud infrastructure and DevOps. I deployed four Spring Boot services on a two-AZ Amazon EKS cluster and automated frontend and backend staging releases with GitHub Actions, ECR, CodeBuild and Helm. I also ran controlled recovery drills and validated CPU-based HPA and SQS-driven KEDA scaling. I focused on release traceability and measurable operational evidence, while keeping the limits of each test explicit.

### 16.2 “你具体怎么用Kubernetes？”

> 我用Deployment管理四个HTTP服务，每个基线两副本；Service给内部调用稳定地址，Ingress由AWS Load Balancer Controller转换成私有ALB路由。应用用startup、readiness和liveness探针区分启动、能否接流量以及是否需要重启。发布通过Helm滚动更新，maxUnavailable为0，另外预算Surge容量。跨AZ调度和PDB控制新副本分布及自愿驱逐；我也验证过节点丢失后的替换和业务恢复。后来visit由HPA管理副本，report-worker由KEDA管理。

### 16.3 “125秒、235秒和244秒，你到底改善了什么？”

> 我没有把这些数字说成优化前后的百分比提升。它们是同一次节点丢失演练中三个阶段的观测：节点Ready、全部业务副本Ready、最后稳定业务读取。平台能够自动恢复业务，但回到原来的跨AZ分布有人工Eviction。我的成果是搭建和验证了恢复链路，并发现了拓扑复原仍有人工步骤。

### 16.4 “RDS20秒、Redis44秒是不是很快？”

> 这是一次低负载、特定探针范围内的业务读取恢复，不是服务商的完整故障切换承诺。我从故障请求提交计时，以随后30秒稳定区间确认恢复，同时单独记录AWS事件。样本量不足以排行业排名，我更愿意说明测试如何复现、分母是什么，以及没有覆盖写入一致性和RPO。

### 16.5 “为什么第三个Pod停压后才Ready，那HPA还有用吗？”

> HPA先做决策，新Pod还要调度、启动Java和通过探针。这次新Pod确实晚于停压Ready，所以它验证了70%目标下的自动扩缩容，不足以证明本轮延迟收益。这暴露出冷启动相对负载持续时间较长的问题。若继续优化，我会先拆分启动耗时，再测试更早扩容、保留暖副本或适合业务的其他指标，并重新做同条件对照。

### 16.6 “KEDA和HPA有什么不同？两个Worker真的同时干活？”

> visit用CPU指标，保持至少两个常驻副本；report-worker用SQS积压，允许缩到零。KEDA把队列指标带入伸缩控制，Worker自己消费消息。我不只看两个Pod Ready，还把每个Pod的任务日志与数据库结果对上。为了让在途过程可观察，补测用了受控等待，所以我能证明两个Pod各处理独立任务，不能把等待重叠说成吞吐翻倍。

### 16.7 “你的CI/CD有安全保障吗？”

> 有分层检查：源码与依赖、密钥、IaC以及运行HTTP页面分别检查。发布使用OIDC临时身份，镜像按digest和完整发布清单追溯，私有EKS由VPC内CodeBuild部署。检查的范围和阻断条件不是一样的，例如Checkov仍有历史基线发现，ZAP是未认证被动扫描，demo人工审批没有创建。我不会把集成扫描工具等同于系统已经没有风险。

### 16.8 “你和队友的分工，怎么证明是你做的？”

> 我负责云资源、部署与身份、容量和指标、云端测试及证据整理；队友负责业务任务和负载工具实现。交接时我要求版本、消息或API契约、合成数据、预期断言和停止条件，之后由我独立执行约定云测。可以用平台PR、部署配置、CI/CD记录、故障时间线和验收材料解释我的具体贡献，而不是把整个团队功能都写成个人成果。

## 17. 复习与实操路线：每一步都要有验收输出

不需要为了复习立即付费重建全部AWS。先完成A/B，再在确有需要且资源获准时做C/D。

| 阶段 | 练习 | 要交付的结果 |
| --- | --- | --- |
| A：不需要AWS | 读本文、画请求/发布链，定位模板，解释每个资源 | 能口述一次请求和一次发布，不把CodeBuild/ECR/EKS混淆 |
| B：本地代码 | 离线检查IaC、Helm、负载工具；阅读失败分支 | 渲染清单和校验结果；知道缺少什么输入会拒绝 |
| C：只读云端 | 验身份、集群连接、资源、配置和指标 | 一份版本/容量/权限/Ready状态记录 |
| D：受控实验 | 按顺序固定Worker→伸缩→中断；HPA先基线再加压 | 原始请求、事件、逐Pod/数据证据和限制说明 |

### A/B的最小练习清单

```bash
# 在自己单独的clone中固定本文版本，别直接切换有未提交工作的仓库
git clone https://github.com/Care-Giver-SE-Team2/carelink-platform.git carelink-study
cd carelink-study
git switch --detach 24a9aa7009fe15b6dbdd0dc825419038f6cad97a

# 阅读入口
rg -n 'workflow_run|workflow_dispatch|CARELINK_AUTO_DEPLOY_ENABLED' .github/workflows
rg -n 'replicas|topologySpreadConstraints|startupProbe|readinessProbe' charts
rg -n 'targetCPU|100m|maxReplicas|stabilizationWindowSeconds' charts services/visit/deploy deploy

# 本地检查：工具版本按项目依赖准备；这几条不执行线上部署
bash scripts/check-deploy.sh
python3 scripts/validate-iac-offline.py
python3 -m unittest discover -s tools/visit_hpa/tests -v
```

固定提交不是让你将旧版本部署到新的线上环境，而是为了复习本文的实际代码。在没有Java、Docker、provider缓存时，相应构建/测试需要先补依赖；缺依赖不是项目功能失败。

### 指标与验收术语速查

| 术语 | 读法 | 本文的边界 |
| --- | --- | --- |
| RPS | 每秒请求/迭代到达量，要看工具定义 | check-in一次迭代包含多个HTTP请求 |
| p95 | 按定义计算的95分位耗时 | 不是平均值，也不是最慢一次；要同时看失败和样本量 |
| SLA / SLO | 对外服务承诺 / 服务目标 | 单次低负载实验不能证明长期SLA |
| RTO | 目标恢复时间 | 本文实测耗时并不自动成为承诺的RTO |
| RPO | 可接受的数据丢失时间窗口目标 | 读恢复、两个标记都不能证明全业务RPO=0 |
| Desired / Ready | 控制器期望副本 / 探针就绪副本 | 扩容决策和能接流量的时间不同 |
| Idempotency | 重复执行对业务结果的影响受控 | 业务幂等不是消息永远只投递一次 |
| DLQ | 多次处理失败后的死信队列 | 需要告警和处理流程，不能只创建后不管 |
| OIDC / Pod Identity | 工作流临时身份 / Pod访问AWS的身份绑定 | 与数据库账号、Kubernetes权限不是同一层 |
| Smoke test | 快速关键路径验收 | 登录和读取通过，不等于完整回归或压测 |

### 最常见的排错顺序

| 现象 | 先查 | 不要马上做 |
| --- | --- | --- |
| EKS控制台0个资源且AccessDenied | IAM/API权限、集群身份授权、网络 | 断言集群没创建或给AdministratorAccess |
| Pod Pending | Events、requests、Allocatable、taint与拓扑 | 直接无限加节点 |
| Pod Running但不Ready | 探针、启动日志、迁移、Secret、数据库连接 | 把readiness关掉掩盖失败 |
| HPA `<unknown>` | metrics-server/API、CPU request、对象引用 | 增加压力 |
| HPA有Desired3但Ready2 | 新Pod事件、启动、资源、探针 | 宣称第三副本已分流 |
| Worker一直0 | ScaledObject条件、队列、认证、paused、监控namespace | 人工scale到2后当作KEDA成功 |
| Queue有积压、Worker报错 | 消息协议、权限、数据库、幂等/续租、DLQ | PurgeQueue删证据 |
| CI绿但页面旧 | CD/前端状态、release SHA、CloudFront缓存、version.json | 以为main绿就必然已上线 |
| Flyway迁移失败 | 版本谱系、真实schema、历史数据冲突 | 删除真实数据或直接改已执行迁移 |

历史上报告唯一约束确实被一组已有草稿/已发布报告冲突阻挡。处理经过数据Owner确认，归档草稿，保留已发布内容及更正核验，再修复迁移状态。这个例子说明云部署也会遇到数据问题，但不意味着平台负责人可以擅自决定业务数据删除。

## 18. 资料索引：一个结论应该能追到原始记录

这篇博客附带四张原始分析图及一个精简数值摘要，没有复制凭据、Terraform state、实际tfvars、生产数据正文或整套控制台截图。

- [三项HA演练分析图](assets/ha-outcomes.zh.png)
- [70% HPA完整曲线](assets/hpa70-cycle.zh.png)
- [KEDA逐Pod补测时间线](assets/keda-per-pod.zh.png)
- [PITR恢复核验图](assets/pitr-recovery.zh.png)
- [由原始结果提取的数值与来源摘要](assets/verified-summary.zh.json)
- [图片与摘要的SHA-256清单](assets/SHA256SUMS.zh.txt)

摘要是为了方便核对，不替代原始记录；哈希用于检测复制后是否变化，不等于第三方认证实验真实性。图里的合成老人编号/报告周期只是测试fixture，不是实际个人资料。

作者本机的资料统一位于课程目录 `SE34/DMSS/` 下。公开博客不依赖读者电脑上的绝对路径；按下面相对目录名可以在本地找到：

| 资料包 | 优先读的文件 | 用途 |
| --- | --- | --- |
| `SWE5001 - Team 2 CareLink Project Proposal.docx` | §4.3、§4.4、§5.5及验收场景 | 区分最初承诺与实测范围 |
| `CareLink-HA-Pre-Evidence-20261015/` | `evidence/metrics-summary.json`、各场景`requests.csv`、`injection.json`、`states.jsonl` | 125/235/244、20/44秒与请求成功率 |
| `CareLink-PITR-Pre-Evidence-20261016/` | `PITR实测说明.txt`、`evidence/` | 781秒与A/B时间边界 |
| `CareLink-Internal-Review-20261017-v3/交付/素材/本次只读核验/` | `github-live-check.json` | 17分钟样本的CI起止时间 |
| `CareLink-Release-Security-Audit-20261017/` | `核验结论.md`、`branch-protection.json`、`latest-staging-deployments.json` | 分支保护、ECR和历史发布记录 |
| `CareLink-Checkov-IaC-20261019/` | `合并与发布验收.md`、`main-checkov-report/`、`post-merge-zap/` | Checkov基线与自动ZAP验收 |
| `CareLink-KEDA-Cloud-Acceptance-20261018/` | `README.md`、`four-round-closeout.json`、`acceptance-metrics.csv` | KEDA四轮最终状态 |
| 同上 `parallel-worker-proof/` | `per-pod-log-excerpts.txt`、`per-pod-proof.json`、`data-verification.log` | 同轮两个Worker、任务和结果对应 |
| 同上 `interruption-recovery/` | `result.json`、`worker-log-excerpts.txt`、`data-verification.log` | 正常/强制退出恢复 |
| 同上 `how-tested/` | `index.html`、`evidence-map.json` | 复习图表来源、截图与讲法 |
| `CareLink-Visit-HPA-Cloud-Acceptance-20261020/isolated70/` | `summary.json`、`results/manifest.json`、`results/summary.json`、`evidence/hpa-events.json`、`evidence/cycle-result.json` | 70%正式轮次、原始配置与缩扩容事件 |
| `CareLink-Shutdown-20261023/` | `关闭与恢复说明.md`、`关停核验结果.json` | 历史费用口径、关停和恢复边界 |
| `CareLink-Pre-Sections4-5-Demo-20261019/` | 讲稿、原图与图像映射 | 演示素材；旧图的状态需按后续验收更新 |

资料中保留了早期inconclusive/失败记录，这些不应删除或混到成功轮次。判定最终状态看closeout与正式结果，解释过程时再回到各轮原始日志。真实账号/密码、后台地址、完整state和私有运行配置只在授权范围内交接。

### 关键源码固定版本链接

所有代码链接固定到本文核对的提交，避免后来main变化让复习内容对不上：

- [Deployment：副本、滚动发布、探针和跨AZ][deployment]
- [Ingress：私有ALB、IP target与路由][ingress]
- [服务边界与内部API][boundaries]
- [CI编排][ci] / [CD编排][cd] / [CodeBuild命令][buildspec]
- [visit HPA覆盖值][hpa-values] / [HPA模板][hpa-template]
- [Worker与ScaledObject模板][worker] / [visit负载工具与说明][load-tool]
- [IaC交接依赖与历史缺口][iac-handoff]
- [Checkov脚本][checkov] / [ZAP工作流][zap]

## 19. 我真正应该带走的能力

面试时不需要把所有AWS服务背一遍。更重要的是能沿着一个真实问题说明：**我改了哪层配置，用什么证据判断有效，遇到什么失败，哪些结论仍不能成立。**

对CareLink而言，一条可信的叙述是：我把团队业务代码变成可追溯的云端发布，建立了分层的运行检查，亲自完成约定范围内的恢复与伸缩验收，并把资源就绪、业务成功和性能收益区分开。下一次做类似平台，我会更早设计容量、预算、指标留存和实验对照，让“部署成功”更快变成“能被复核的系统能力”。

[deployment]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/charts/carelink-service/templates/deployment.yaml
[ingress]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/charts/carelink-ingress/templates/ingress.yaml
[boundaries]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/docs/platform/service-boundaries.md
[ci]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/.github/workflows/ci.yml
[cd]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/.github/workflows/deploy.yml
[buildspec]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/deploy/codebuild/buildspec.yml
[hpa-values]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/deploy/environments/staging-visit-hpa.yaml
[hpa-template]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/charts/carelink-service/templates/hpa.yaml
[worker]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/charts/carelink-report-worker/templates/worker.yaml
[load-tool]: https://github.com/Care-Giver-SE-Team2/carelink-platform/tree/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/tools/visit_hpa
[iac-handoff]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/docs/platform/iac-handoff.md
[checkov]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/scripts/scan-iac.py
[zap]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/.github/workflows/security-baseline.yml
