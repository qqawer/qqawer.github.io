---
title: "Terraform 和 Pulumi 是写脚本吗？把 AWS 基础设施、账号与权限串起来"
description: "完整区分 Console、eksctl、Terraform 与 Pulumi，理解声明式配置、State、AWS 身份和 IAM 权限，以及基础设施创建与 Kubernetes 应用部署的分工。"
date: 2026-10-11
slug: "aws-infrastructure-as-code"
categories:
    - Documentation
tags:
    - AWS
    - Terraform
    - Pulumi
    - IaC
    - EKS
toc: true
---

教程说可以用 Terraform 或 Pulumi 创建 EKS，这是不是在写脚本？既然不用登录 AWS Console 手动点“创建 EC2”，是不是也不需要提供 AWS 账号？

两个问题应当连起来理解：**Terraform 和 Pulumi 通过配置或代码声明基础设施，再使用有权限的 AWS 身份调用 AWS API。** 它们改变操作方式，并没有绕过账号、身份和权限。

本文是“Go 微服务从 Docker 到 AWS EKS”系列的第五篇。前面的文章依次解释 [直接部署与 Docker](../go-docker-deployment-choices/)、[应用依赖与 Compose](../docker-compose-app-dependencies/)、[微服务架构与本地 Docker 实操](../go-microservices-docker-eks-architecture/)、[EKS 创建与 kubectl](../eks-cluster-kubectl-workflow/)。这里继续展开第三段对话中关于 IaC、凭证与工具选择的内容。

## 同一批云资源，可以通过不同入口创建

假设想在 AWS 创建：

- 一个 VPC。
- 两个 Subnet。
- 一个 EKS Cluster。
- 三台 EC2 Worker Nodes。

可以采用不同方式：

| 方式 | 怎么操作 | 主要特点 |
| --- | --- | --- |
| AWS Console | 登录网页控制台，按页面创建与配置资源 | 操作直观，能够观察资源关系 |
| eksctl | 执行 EKS 专用命令，或使用其配置文件 | 围绕 EKS 集群及相关资源自动安排创建 |
| Terraform | 编写 `.tf` 配置，执行 plan、apply 等命令 | 统一声明和管理基础设施 |
| Pulumi | 用 Python、Go、TypeScript 等语言定义资源，再执行部署 | 用编程语言表达基础设施声明 |

“代码创建”不表示云资源变成了本地程序。这些工具仍然是在远端 AWS 账号中创建 VPC、EC2、EKS 等资源。命令可以在 Mac、管理服务器或 CI/CD 环境执行，AWS 资源的位置不会因此移到执行工具的那台机器上。

## IaC 与普通 Shell 脚本的区别

IaC 是 Infrastructure as Code，基础设施即代码。它把基础设施需求写成可以保存、比较、审查和版本控制的文件。

普通 Shell 脚本也可以逐条调用 AWS CLI，例如执行“创建一个资源，再创建另一个资源”。但脚本是否能重复执行、如何识别已有资源、如何更新或删除，通常需要作者自己设计。

Terraform 的核心模型是声明期望资源，并维护它管理的资源状态。工具结合配置、State 和远端实际情况计算变更，再通过 Provider 调用对应平台 API。

```mermaid
flowchart TB
    files[Terraform 配置：声明期望的基础设施] --> plan[terraform plan：计算变更]
    state[State：资源绑定与管理状态] --> plan
    actual[AWS 上实际存在的资源信息] --> plan
    plan --> apply[terraform apply：执行变更]
    apply --> api[AWS Provider 调用 AWS API]
    api --> resources[创建、更新或删除云资源]
    resources --> state
```

因此，Terraform 不只是“把创建命令顺序执行一遍”。后续改动也是同一个管理模型的一部分。它能计算变更，并不表示每种变更都会原地完成；某些属性修改可能需要替换资源，需要看 plan 的实际结果。

## Terraform：文件写在哪里，命令又在哪里执行

Terraform 通常使用 HCL 配置语言，文件后缀是 `.tf`。例如想描述一台 EC2 服务器，可以在本地创建一个基础设施项目目录，并在其中写 `main.tf`：

```hcl
provider "aws" {
  region = "ap-southeast-1"
}

resource "aws_instance" "my_server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "MyServer"
  }
}
```

这个例子保留原对话的结构，用来解释 Terraform 的表达方式。`ami-xxxxxxxx` 是占位符，必须换成目标区域中有效、与实例架构兼容的 AMI；真实部署还需要明确网络、安全组和访问安排。它不是复制后立即可完成全部生产配置的模板。

| 配置 | 含义 |
| --- | --- |
| `provider "aws"` | 使用 AWS Provider 与 AWS 服务交互 |
| `region` | 指定资源操作区域 |
| `resource "aws_instance"` | 声明一个 EC2 实例资源 |
| `my_server` | Terraform 配置中的本地资源名称 |
| `ami` | EC2 使用的机器镜像 ID |
| `instance_type` | 实例规格 |
| `tags` | 给远端资源附加标签 |

`my_server` 是 Terraform 内部引用这个资源的名字，`Name = "MyServer"` 是 AWS 资源标签。它们不是同一个字段，也不代表工具已经知道登录哪一个 AWS 账号。

在存放 `main.tf` 的目录执行：

```bash
terraform init
terraform plan
terraform apply
```

这三个命令的阶段不同：

1. `init` 初始化工作目录，准备 Provider 和配置的后端等依赖。
2. `plan` 计算并显示准备创建、修改或删除的资源。
3. `apply` 执行相应变更，通过 AWS API 操作真实资源。

不是把 `main.tf` 上传到 EC2 后，EC2 才能创建自己。Terraform 在管理端读取配置，再向 AWS 请求创建 EC2。

### EKS 也可以用同样方式声明

创建 EKS 时，配置可以涉及 VPC、Subnet、IAM Role、EKS Cluster、Node Group 等资源。原对话中的结构可以重绘为：

```mermaid
flowchart TB
    tf[Terraform 文件：定义 VPC、Subnet、EKS、Node Group] --> apply[terraform apply]
    apply --> api[使用当前 AWS 身份调用 API]
    api --> cp[EKS 控制平面：AWS 托管]
    api --> vpc
    cp <-->|连接集群网络| vpc
    subgraph vpc[AWS 账号内的 VPC 与 Subnet]
        n1[Worker Node 1]
        n2[Worker Node 2]
        n3[Worker Node 3]
    end
```

图中继续保留控制平面与用户账号内工作节点的边界，避免把托管控制平面理解成一个普通业务 EC2 实例。

### State 记录什么

Terraform State 记录配置中的资源与远端对象之间的对应关系，并保存管理所需的信息。它使 Terraform 能继续识别“这项声明对应之前创建的哪个对象”。HashiCorp 的 [State 文档](https://developer.hashicorp.com/terraform/language/state)说明了这个角色。

例如，把一个 Node Group 资源的期望节点数从 3 改成 5，再运行 plan、apply，Terraform 会结合配置与已知状态计算变化。它不是简单地看见数字 5 就无条件再创建五台服务器。实际操作还受节点组属性、容量配置和外部控制器等条件影响。

State 是基础设施管理的重要数据，不能等同于普通代码文件。实际团队项目需要安排后端存储、访问控制和协作方式；不要把状态文件或凭证顺手当成公开博客示例提交。

## Pulumi：用编程语言定义资源

Pulumi 与 Terraform 的目标类似，都是用代码管理基础设施。主要表达方式有所不同：Terraform 常用 HCL，Pulumi 支持 Python、Go、TypeScript 等编程语言。

原对话给出的 Python 示例是：

```python
import pulumi_aws as aws

server = aws.ec2.Instance(
    "my-server",
    ami="ami-xxxxxxxx",
    instance_type="t3.micro",
)
```

`aws.ec2.Instance` 声明 EC2 资源，`ami` 和 `instance_type` 继续表达镜像和规格。这个片段需要放在已经初始化、安装相应依赖且配置好 AWS 区域与身份的 Pulumi 项目中；其中的 AMI 同样是占位符。

然后在项目目录执行：

```bash
pulumi up
```

Pulumi 会预览相应变更并通过部署流程执行。使用熟悉的语言，不表示写了这段 Python 就脱离基础设施管理；Pulumi 仍然通过它的部署引擎、Provider 和状态管理来操作云资源。可参考 [Pulumi Python 文档](https://www.pulumi.com/docs/iac/languages-sdks/python/)。

你正在学习 Go，也可以用 Go 来定义 Pulumi 资源。是否选择它，应考虑团队使用的工具、现有项目及希望采用的配置表达方式，不能只因为“我会 Go”就断言它一定比 Terraform 更合适。

## 不登录 Console，仍然需要 AWS 账号与身份

“Terraform 代替网页点击”并不表示 Terraform 不需要知道操作哪个 AWS 账号。它必须使用有效的 AWS 身份，并受该身份权限约束。

以 Mac 上的 Terraform 为例：

```mermaid
flowchart TB
    subgraph mac[Mac 管理端]
        config[AWS CLI 或其他方式：配置身份来源]
        provider[Terraform AWS Provider：读取可用凭证]
        config --> provider
    end
    provider -->|带认证身份的 API 请求| api[AWS API]
    api --> account[目标 AWS 账号]
    account --> vpc[VPC]
    account --> ec2[EC2]
    account --> eks[EKS]
```

图中的 AWS CLI 主要帮助配置和验证身份，Terraform 并不是每次都要启动 AWS CLI 来代为执行所有创建命令。AWS Provider 会使用所支持的凭证来源调用 AWS API，例如环境变量、共享配置中的 profile，或角色提供的临时凭证。

原对话省略了重复在代码里填凭证的步骤，但省略填写不等于省略认证。

### 方式一：传统 Access Key 配置

如果采用 IAM 用户的 API Access Key，可以在终端执行：

```bash
aws configure
```

交互内容类似：

```text
AWS Access Key ID: AKIA...
AWS Secret Access Key: ********
Default region name: ap-southeast-1
Default output format: json
```

这里的 Access Key ID 和 Secret Access Key 是 API 凭证，**不是 AWS Console 的登录密码**。上面的字符串只表示字段形式，没有提供实际可用的密钥。

配置好适用的身份来源之后，Terraform 的 AWS Provider 可以使用该凭证来源，不需要把密钥直接写进 `main.tf`。

### 方式二：IAM Identity Center 的 SSO

组织采用 SSO 时，可以配置和登录相应 profile，例如：

```bash
aws configure sso --profile learning
aws sso login --profile learning
aws sts get-caller-identity --profile learning
```

`learning` 是示例 profile 名，要按自己配置的身份选择。Terraform 也要使用同一个目标身份，例如在当前终端明确选择：

```bash
export AWS_PROFILE=learning
```

随后在该终端运行 Terraform。是否能操作资源仍由账号中的实际权限决定；登录成功不代表拥有创建 EKS、EC2 或 IAM Role 的所有权限。

原对话建议公司与生产场景优先考虑 SSO 或 IAM Role 提供的临时凭证，这里保留这个方向。具体的身份与凭证来源应遵循实际组织配置，可参阅 [Terraform AWS Provider 文档](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)。

### 先验证当前身份，再操作资源

执行：

```bash
aws sts get-caller-identity
```

使用指定 profile 时，加入 `--profile`，或先通过相应环境变量明确身份来源。原对话中的示例返回是：

```json
{
  "UserId": "EXAMPLEUSERID",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/developer"
}
```

这能帮助确认调用者所在账号和身份。字段值是示意；使用角色或 SSO 时，ARN 形式可能不同。

必须把这个检查与 Terraform 的实际凭证选择对应起来。若 Provider 显式指定了不同 profile 或 assume-role，CLI 的默认身份不一定就是 Provider 最终使用的身份。

## IAM：证明身份与允许操作是两件事

即使凭证有效，如果该身份没有创建 EC2 的权限，`terraform apply` 仍然可能失败。对话中的错误示意是：

```text
UnauthorizedOperation: You are not authorized to perform this operation.
```

三个组件的关系可以概括为：

| 组件 | 决定什么 |
| --- | --- |
| AWS 凭证 | 请求以哪个身份发出 |
| IAM Policy 等权限配置 | 该身份能否执行目标操作 |
| Terraform / Pulumi | 根据配置，以该身份调用 API 管理资源 |

自动化工具没有独立绕过权限的通道。Console、CLI、eksctl、Terraform、Pulumi 都要接受 AWS 账号的授权约束。

### Terraform 运行在 EC2 管理服务器上怎么办

给管理 EC2 关联合适的 IAM Role，可以让程序获取角色提供的临时凭证：

```mermaid
flowchart TB
    role[EC2 关联 IAM Role：提供临时凭证] --> tf[EC2 管理服务器上的 Terraform]
    tf --> api[AWS API：按角色权限处理请求]
    api --> eks[创建或管理 EKS]
    api --> vpc[创建或管理 VPC]
    api --> rds[创建或管理 RDS]
```

这种情况下通常不需要在服务器上手动保存长期 Access Key，但角色的权限依然需要明确配置。命令运行在 EC2，只是改变管理端的位置。

### 各种工具是否都需要身份

| 工具 | 是否需要 AWS 身份 | 用途 |
| --- | --- | --- |
| AWS Console | 需要登录 | 在网页中管理 AWS |
| AWS CLI | 需要 | 通过命令调用 AWS API |
| eksctl | 需要 | 创建和管理 EKS 及相关基础设施 |
| Terraform AWS Provider | 需要 | 根据配置管理 AWS 资源 |
| Pulumi AWS Provider | 需要 | 根据代码声明管理 AWS 资源 |

以前的操作路径是“登录 Console → 点击创建 EC2”。现在的路径是“配置身份 → 编写资源声明 → 执行部署命令 → 工具调用 AWS API”。最终创建的 EC2 仍然可以在同一 AWS 账号的 Console 中查看。

## Terraform 与 Docker Compose 为什么看起来相似

相似之处是：先声明期望状态，再让工具按声明安排资源。不同之处主要是管理对象。

| Docker Compose | Terraform |
| --- | --- |
| 配置常见为 `compose.yaml` 或 `docker-compose.yml` | 配置是目录中的 `.tf` 文件 |
| 声明容器、网络、卷和服务运行关系 | 声明云基础设施等 Provider 支持的资源 |
| `docker compose up -d` | `terraform apply` |
| 启动 Go、MySQL、Redis 等容器 | 创建 VPC、EKS、EC2、RDS 等资源 |

Terraform 还通过 State 维护资源对应关系、计算后续变化。它也能通过 Kubernetes、Helm Provider 管理集群内部资源，所以“Terraform 只能建云资源”并不准确。

不过在项目组织上，很多团队会分开管理基础设施和应用发布：

```mermaid
flowchart TB
    infra[Terraform 或 Pulumi：创建 VPC、EKS、Worker Nodes、数据库等]
    cluster[已存在且可用的 EKS 集群]
    app[kubectl 或 Helm：部署 Goods、Order、User 等应用资源]
    pods[运行中的业务 Pod]
    infra --> cluster --> app --> pods
```

Terraform 与 kubectl 不是二选一。前者可以建立和维护运行环境，后者直接操作 Kubernetes 资源；Helm 则可以把一组应用资源组织成可配置的安装与发布单位。

## Console、eksctl、Terraform 怎样选择

原对话建议先通过 Console 理解资源关系，再学习 Terraform，把手动创建的基础设施写成代码。这是一条适合当前学习阶段的路线，不应演变成“eksctl 不能做生产”或“Console 一定不能管理正式环境”的结论。

| 比较项 | AWS Console | eksctl | Terraform |
| --- | --- | --- | --- |
| 操作方式 | 网页点击 | EKS 专用命令或配置文件 | `.tf` 配置和部署命令 |
| 初次理解资源 | 页面能直接观察资源和设置 | 需要结合创建输出理解自动化资源 | 需要先理解声明、Provider 和 State |
| 自动化 | 手动流程为主 | 可以自动安排 EKS 相关资源 | 可以统一管理多种基础设施 |
| 重复创建 | 手动步骤需要保持一致 | 可通过命令与配置重复创建 | 可以根据资源声明安排环境 |
| 版本控制 | 点击操作不直接形成资源声明 | 配置文件可进入 Git | 配置天然适合 Git 审查 |
| 正式环境 | 可以使用，仍需变更管理 | 可以使用，需明确配置 | 常见选择，需维护状态和权限 |

如果只想先看到 EKS 集群跑起来，eksctl 是有价值的入门工具。若更想逐项理解 VPC、Subnet、IAM、控制平面和 Node Group，Console/CLI 路线更直观。如果要统一管理电商系统需要的云资源，Terraform 的使用范围则更广。

例如整体基础设施可能包含：

```text
AWS
├── VPC
│   ├── Public Subnet
│   └── Private Subnet
├── EKS Cluster
│   ├── Worker Node 1
│   ├── Worker Node 2
│   └── Worker Node 3
├── RDS MySQL
├── ElastiCache Redis
├── S3
├── IAM Roles
└── Load Balancer
```

资源归谁管理要明确：例如通过 Kubernetes 集成创建的 ALB，可以由对应控制器管理，不能再让 Terraform 无计划地接管同一个对象。上面的目录表达资源范围，并不要求所有资源都由同一个工具拥有。

Terraform 项目可以按主题整理为：

```text
infrastructure/
├── main.tf
├── variables.tf
├── outputs.tf
├── vpc.tf
├── eks.tf
├── rds.tf
└── redis.tf
```

同一目录中的 `.tf` 文件共同组成配置，不是依次执行的多个脚本。按资源主题拆文件主要是组织方式。

通过 Git 保存基础设施配置后，也可以把 plan、审查和 apply 接入 CI/CD。但“放进 GitHub”并不自动产生部署能力，还需要执行环境、身份、状态后端和相应发布安排。

## 学习顺序：先理解对象，再自动化它们

```mermaid
flowchart TB
    console[第一阶段：Console 或 eksctl 创建一次 EKS，理解 VPC、Subnet、IAM、控制平面、节点]
    yaml[第二阶段：kubectl 与 YAML，学习 Deployment、Service、Ingress、ConfigMap、Secret]
    tf[第三阶段：Terraform，把基础设施定义保存为代码并实现可重复部署]
    release[继续：Helm、CI/CD、监控与应用发布]
    console --> yaml --> tf --> release
```

这条路线的目标是让每个工具对应一个已经理解的对象。还没弄清楚 EC2、VPC 和 EKS 关系时，直接复制 Terraform 配置，容易把配置正确和系统理解混为一谈。

学习结束时应能明确回答：命令在哪执行，当前使用哪个 AWS 身份，谁提供权限，资源创建在哪个账号里，Terraform State 管理什么，以及应用由哪个工具部署。

练习创建云资源前可以设置 AWS Budget 提醒，并在结束后按资源管理方式清理。Budget 是提醒机制，不是资源会自动停机的保证；EKS、EC2、数据库和负载均衡器等需要分别确认生命周期。

## 对话来源

本文整合自 [IaC、AWS 账号与工具选择对话](https://chatgpt.com/share/e/6acb8310-417c-83ec-9606-8fc11490a0f7) 中的 Terraform、Pulumi、AWS 身份、IAM 权限和学习顺序问答。两份内容相近的 EC2 Terraform 示例合并为一份，原有参数解释、初始化步骤、身份验证、错误场景、目录结构及流程关系保留在对应章节。
