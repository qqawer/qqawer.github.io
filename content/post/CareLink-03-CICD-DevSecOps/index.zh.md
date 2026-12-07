---
title: "CareLink 实战 03：一次发布怎样从 GitHub 走到 EKS，安全扫描怎样接进来"
description: "逐步追踪 CI、ECR digest、完整发布清单、OIDC、VPC 内 CodeBuild、Helm 和公网验收，并解释增量构建、发布顺序、Checkov 与 ZAP 的真实边界。"
date: 2026-11-12
slug: "carelink-03-cicd-devsecops"
categories: [Documentation]
tags: [CareLink, CI/CD, GitHub Actions, CodeBuild, DevSecOps]
toc: true
---

一次流水线变绿，回答不了“现在网站到底运行哪份代码”。这个问题需要从 commit、CI run、镜像 digest，一直追到 Deployment 和浏览器拿到的前端版本。

CareLink 的 CI/CD 工作重点就在这条链上：通过验证的制品才能发布，私有集群通过受限执行器访问，发布后还要检查真实登录和业务读取。安全工具接在不同层，不能只把它们的名字摆成一排。

<!-- SERIES_NAV -->

> 本文解释 `24a9aa7` 快照的流程，以及 2026 年 10 月的验收。后来为关停环境关闭了自动 CD/ZAP 开关，本文不触发新的发布或扫描。约 17 分钟是一次历史完整发布的记录，不是平均耗时或性能保证。

## 1. 从哪几个文件开始读

![从代码验证到公网验收的交付链路](assets/cicd.zh.svg)

[放大查看流水线图](assets/cicd.zh.svg)

| 文件 | 阅读时回答的问题 |
| --- | --- |
| `.github/workflows/ci.yml` | 哪些事件触发 CI？如何选择构建范围和组装 release？ |
| `.github/workflows/service.yml` | 单个后端服务怎样测试、扫描、构建和发布镜像？ |
| `.github/workflows/deploy.yml` | 哪个成功的 CI run 能触发 staging 部署？ |
| `.github/workflows/deploy-frontend.yml` | 前端制品怎样发布，如何记录版本？ |
| `deploy/codebuild/buildspec.yml` | AWS 私网执行器究竟运行哪些命令？ |
| `scripts/deploy.sh`、`deploy-release.sh` | Helm 参数、部署顺序、就绪检查和 Worker 如何衔接？ |
| `scripts/check-public-deployment.py` | 公网验收是否真的登录并访问后端？ |
| `.github/workflows/security-baseline.yml` | ZAP 在发布链中的位置和触发条件是什么？ |

仓库链接统一固定到[本次核对版本][repo]。固定版本的价值是：以后 main 再改，读者仍能找到当时解释的逻辑。

## 2. CI：产生可追溯制品，不只是编译成功

PR 阶段验证候选代码；main 的成功 CI 才进入受信任的发布路径。后端涉及 Maven 构建、测试及扫描；前端涉及 npm 构建和检查。实际运行哪些 job、哪些被条件跳过，应看该次 run 的 job 状态，不能把 workflow 文件里存在的所有步骤都算成每次执行过。

### 2.1 为什么要有增量选择与完整 release

只改 visit，不一定需要重新构建全部四个后端和前端。但简单地“只发布 visit，其他随便用 latest”会丢失整个系统的版本信息。

项目的做法是根据输入与可信成功基线决定哪些制品可以复用，再组装**完整发布清单**。未变更服务可以沿用经验证的旧镜像，但清单仍明确记录它们。增量构建改变的是构建范围，不应牺牲发布可追溯性。

后端 manifest 的核心结构如下，省略的是说明用值，不是可直接发布的真实清单：

```json
{
  "schema_version": 1,
  "services": {
    "core": {
      "service": "core",
      "tag": "完整的40位Git提交SHA",
      "image": "新加坡ECR地址/carelink/core",
      "digest": "sha256:64位摘要"
    },
    "visit": "同样结构的记录",
    "report": "同样结构的记录",
    "notification": "同样结构的记录"
  }
}
```

`release-manifest.py` 会要求四个服务齐全、仓库与所选 registry 对应、tag 为完整 SHA、digest 格式正确。首次发布不能缺任何一个服务；增量发布需要完整基线。前端还有对应的制品与版本记录，不应把这个后端 JSON 误当成唯一的所有制品格式。[清单校验源码][manifest]

### 2.2 tag 与 digest 分别做什么

tag 方便人阅读，例如对应某个 commit；digest 标识实际镜像内容。Deployment 选用 `repository@sha256:...`，能够把部署对象绑定到该次记录的镜像，而不只依赖可能被重新指向的 tag。

追溯时要保留：仓库、commit、CI run ID、各服务 digest、前端制品来源。只截 ECR 中一个镜像列表，无法证明集群已经运行那份镜像。

## 3. CD：GitHub 如何进入私有 EKS

`deploy.yml` 的自动入口是成功 CI 的 `workflow_run`。代码还检查来源仓库、事件和分支，并通过 source/release 选择逻辑拒绝不合适或已被更新版本取代的发布。

这能避免“某个 workflow 成功，就拿任意 artifact 发布”的问题。PR 测试通过不等于 PR 制品可以直接获得生产式部署身份。

实际发布身份链是：

```text
GitHub job
  → OIDC 短期身份
  → 允许触发指定 CodeBuild
  → CodeBuild 服务角色在 VPC 中运行
  → 访问私有 EKS endpoint
  → Kubernetes namespace 内的部署权限
```

CodeBuild 是 AWS 的执行服务，本项目用它执行部署，不是长期运行 Spring Boot 的服务器。应用运行在 EKS Worker 节点上。把发布放入 VPC，是为了接入私有集群，同时给执行器单独设置网络和身份边界。

ECR 存镜像、CodeBuild 执行命令、EKS 运行应用，它们解决不同问题。CodeBuild 日志应能看到所选 release、安装工具校验、部署命令及验收结果；无需暴露 Secrets 的值。

### 3.1 为什么不能让四个服务完全无序并行

最终发布顺序为：

1. 部署 core，等就绪。
2. 部署 report，等新版消费者/API 兼容能力就绪。
3. visit 和 notification 在最多两个并行任务的限制下部署。
4. 对接独立 report-worker，完成部署与 Ingress 检查。
5. 发布前端至 S3、刷新 CloudFront，运行公网验收。

理由有两个：两台节点承受不了无限并行的 Java 冷启动与 surge；新生产者先于支持新消息的消费者上线，可能造成兼容性问题。只把 Kubernetes 的 rollout 弄绿，不能自动解决跨服务消息契约升级。

API 和 Worker 使用同一 report 镜像时，启动 profile 和配置仍不同。发布脚本要保证旧的批量 scheduler 不会与新的 Worker 链路同时运行，避免重复任务。这是代码契约与平台配置共同决定的行为。

## 4. 公网验收具体做了什么

`check-public-deployment.py` 不只访问首页：

1. 请求 `/version.json`，核对前端 commit 与选定的 release SHA。
2. 为每个测试角色使用独立 CookieJar，避免 Session 混用。
3. 请求 CSRF endpoint，取得 token，再提交登录。
4. 核对登录返回的用户名，检查 Session cookie 的 Secure 属性。
5. 调用该角色的业务读取路径，例如 reports、visits、notifications。
6. 核对 HTTP 状态、JSON Content-Type，并解析 JSON。
7. 登出，输出角色级验收结果。

这证明发布后的登录与所列读取路径可用，但仍不是所有业务内容的完整验收。该脚本对业务响应主要检查可解析 JSON，不等同于逐字段证明报告内容正确；KEDA 的业务结果另有数据库断言。

恢复环境后，如需手工运行，应由私有运行配置注入 `CARELINK_PUBLIC_URL`、`RELEASE_SHA`、`CARELINK_SMOKE_PASSWORD`。密码不能写进博客、命令历史或截图。本次写作不运行它，因为它会真实登录网站。

## 5. 怎样复核“17 分钟发布”

选用的历史提交是 `a260ed8`，不是随意取两张截图上的时间相减：

| 记录 | UTC 时间 / 标识 |
| --- | --- |
| CI run | `38885227115`，事件为 push |
| CI 开始 | 2026-10-16 10:08:24 |
| CI 完成 | 10:18:00 |
| CD run | `38886305278` |
| CD 开始 | 10:18:02 |
| CD 完成 | 10:25:33 |
| 从 CI 开始到 CD 完成 | 1029 秒，即 17 分 09 秒 |

可在不访问 AWS 的情况下复算：

```python
from datetime import datetime

start = datetime.fromisoformat("2026-10-16T10:08:24+00:00")
end = datetime.fromisoformat("2026-10-16T10:25:33+00:00")
seconds = int((end - start).total_seconds())
print(seconds, divmod(seconds, 60))
# 1029 (17, 9)
```

来源为保存的 GitHub run 与 deployment 核验记录，数值摘录见[系列证据摘要](assets/verified-summary.zh.json)。它不包含开发时间，也不是对比手动发布后的提升百分比。缓存、变更范围和冷启动都会影响其他轮次耗时。

### 5.1 截图要能连成一条版本链

| 去哪里 | 保留内容 | 这张图回答什么 |
| --- | --- | --- |
| GitHub → Actions → CI run | commit、触发事件、job 结果、时间 | 谁的代码通过了哪些检查？ |
| Actions artifacts / release 记录 | 四个服务 tag 与 digest | 本次选了哪些镜像？ |
| AWS → ECR → Repository → Image | digest、tag、扫描时间 | 镜像确实存在吗？ |
| AWS → CodeBuild → Build history | build ID、release 来源、阶段结果 | 谁执行了部署？ |
| EKS → Resources → Deployment → Raw view | image digest、Ready 状态、namespace | 当前工作负载运行什么？ |
| 公网版本与角色验收日志 | `/version.json`、登录及读取通过 | 用户路径是否可用？ |

如果某个镜像复用了历史构建，digest 对应的源码 SHA 可以早于此次完整 release 的 SHA；这不一定是发布错了，要结合输入指纹和 manifest 判断。

## 6. 安全工具分别拦什么

| 工具 | 输入 | 在本项目里的作用 | 不能据此推断 |
| --- | --- | --- | --- |
| SonarCloud | 源码、测试/覆盖率材料 | 代码质量分析与质量门检查，受 token/条件影响 | 每次 job 都一定执行、所有缺陷都被发现 |
| Gitleaks | Git 内容/历史 | 检查疑似泄露凭据 | 没有真实密钥泄露风险 |
| Trivy | 服务目录等扫描目标 | workflow 中对高危/严重依赖问题设置退出条件 | 已完成所有 ECR 镜像层的强制阻断 |
| Checkov | Terraform 配置 | IaC 规则检查与历史基线对比 | 基线内发现已经修复 |
| OWASP ZAP | 运行中的 HTTP 响应 | 发布后受控被动扫描和报告留存 | 全认证接口渗透测试通过 |
| ECR 扫描 | 仓库镜像 | 独立的镜像漏洞发现证据 | 结果自动成为 CD 的强制门禁 |

### 6.1 Checkov 为什么“通过”仍有 53 项发现

历史一次扫描覆盖 108 个资源，结果为 198 个通过检查、53 项已记录基线发现、0 项新增发现、0 解析错误。198 是检查计数，不是资源数。

基线用于让新增风险可控暴露，不能把旧风险改名后当成不存在。每个基线项目仍需要说明是否整改、为何暂缓、由谁负责。项目脚本还防止“扫描到零资源所以全绿”、解析异常或工具退出状态与报告不一致等假成功。

源码入口是 `scripts/scan-iac.py`，依赖版本在 `.github/checkov-requirements.txt`。需要在真实 Git checkout 中运行，因为扫描范围来自被 Git 跟踪的 `.tf` 文件。输出目录应为新建私有路径，例如：

```bash
python3 scripts/scan-iac.py --output /tmp/carelink-checkov-review-new
```

先按 workflow 安装固定依赖，确认目录尚不存在。这个命令是离线 IaC 分析，不会替你 apply Terraform，但工具初始化仍可能下载依赖。扫描报告也要先检查敏感配置后再分享。

### 6.2 ZAP 是扫描代码的吗

ZAP 分析的是运行网站的请求/响应，不是像编译器那样读 Java 源码。本项目接入的是受控、未认证的被动基线，主要检查网页和静态响应，避免对业务 API 做主动攻击式扫描。

“被动”描述分析方式，不代表完全不发网络请求；爬取或取得页面仍会请求网站。目标、路径、时间和请求范围要由脚本约束。`security-baseline.yml` 在成功 staging 部署后按开关触发，独立保存 artifact，并不会自动发布、回滚或改变网站。

历史响应头/CSP 整改先在 PR 验证页面、字体和接口兼容，再受控启用并复扫。10 月 19 日保存结果的高/中/低风险均为 0，仍有 3 类信息提示。这是该范围的扫描结果，不能写成全站不存在漏洞。

### 6.3 审批门禁和自动部署不要混讲

当时 main 有质量检查保护，但所核验的 required approving reviews 为 0，管理员绕过仍可用。demo 审批晋级方案准备过，环境未创建，也没有验证完整审批发布。

因此可以说“集成了质量和安全检查，并提供发布追溯”，不应说“所有 main 变更都强制一人批准，所有环境必须人工晋级”。这些属于另外的治理规则。

## 7. 发布失败时，怎样决定回滚哪一层

先确认失败在哪：CI 失败还没有新制品；CodeBuild 权限/网络失败可能尚未触达集群；rollout 失败可能新旧 Pod 并存；公网 smoke 失败可能是入口或前后端版本不匹配。

处理顺序是保存失败 run、读取选定 manifest、确认已改变的资源，再决定回滚。上一份完整 release 的价值在于提供明确的镜像和前端版本，而不是临时猜一个“昨天的 tag”。

数据库迁移尤其要单独判断。回滚应用镜像不会自动撤销 Flyway 迁移，也不保证旧代码兼容新 schema。不能用一条 `helm rollback` 代替数据恢复方案。先查迁移是否可向后兼容，必要时采用前向修复，并与业务 Owner 确认。

## 8. 面试回答与复习题

> 我用 GitHub Actions 做构建、测试和安全检查，将通过验证的镜像发布到 ECR，并用完整 release manifest 记录四个服务的 commit 和 digest。CD 用 OIDC 获取短期身份，触发 VPC 内的 CodeBuild，通过 Helm 部署到私有 EKS。发布顺序考虑服务兼容和两台节点的容量，前端随后发布到 S3/CloudFront，再用真实角色登录和业务读取做 smoke test。一次保存的完整发布从 CI 开始到 CD 完成是 17 分 09 秒。

追问时，能回答以下问题才算理解了流水线：

- CI 绿了而 ECR 没有新镜像，可能是合法的未发布/复用路径，还是错误？到哪个 job 和 manifest 查？
- main 只改文档，会不会触发 CD？答案必须来自 workflow 条件，不能凭文件类型猜。
- 一个旧 CI 比新 CI 更晚完成，会不会把网站覆盖回旧版本？到 source selection 逻辑查。
- ZAP 通过和 Checkov 通过分别证明什么，哪些发现仍然保留？
- 回滚镜像后数据库迁移还在，应该找谁确认兼容性？

[repo]: https://github.com/Care-Giver-SE-Team2/carelink-platform/tree/24a9aa7009fe15b6dbdd0dc825419038f6cad97a
[manifest]: https://github.com/Care-Giver-SE-Team2/carelink-platform/blob/24a9aa7009fe15b6dbdd0dc825419038f6cad97a/scripts/release-manifest.py
