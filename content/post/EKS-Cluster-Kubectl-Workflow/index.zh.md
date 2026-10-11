---
title: "EKS 命令到底在哪里执行：创建集群、配置连接与部署应用"
description: "区分 eksctl create cluster、aws eks update-kubeconfig、kubectl config set-cluster 和 kubectl apply，解释管理端、控制平面、工作节点及 kubeconfig 的关系。"
date: 2026-10-11
slug: "eks-cluster-kubectl-workflow"
categories:
    - Documentation
tags:
    - AWS
    - EKS
    - Kubernetes
    - kubectl
toc: true
---

Kubernetes 和业务容器都运行在服务器上，为什么教程还让人在自己的 Mac 上执行命令？`kubectl config set-cluster` 是创建集群吗？`eksctl create cluster` 又有什么不同？

这些疑问集中在三个不同阶段：**创建 AWS 基础设施、配置管理工具的连接方式、操作集群内部资源。** 命令执行在自己的电脑上，并不表示集群也运行在那里。

本文承接 [Go 微服务的 Docker 与 EKS 架构](../go-microservices-docker-eks-architecture/)，将第三段对话中关于执行位置、连接配置和创建集群的问答整合成完整流程。其他主题见 [部署方式](../go-docker-deployment-choices/)、[应用依赖](../docker-compose-app-dependencies/) 和 [Terraform、Pulumi](../aws-infrastructure-as-code/)。

## 先把管理端与运行端分开

Kubernetes 集群运行在服务器和云基础设施上，业务 Pod 运行在集群使用的计算资源上。kubectl 是客户端工具，用于向 Kubernetes API Server 发出管理请求。

```mermaid
flowchart TB
    mac[MacBook 终端：安装 kubectl]
    api[AWS EKS 控制平面：API Server]
    mac -->|HTTPS 管理请求| api
    api --> n1
    api --> n2
    subgraph n1[EC2 Worker Node 1]
        p1[Goods Pod 1]
    end
    subgraph n2[EC2 Worker Node 2]
        p2[Goods Pod 2]
    end
```

这张图表达“客户端请求由控制平面接收，工作负载运行在节点上”的管理关系，不表示 API Server 单独承担所有调度和执行工作。

例如在 Mac 终端输入：

```bash
kubectl get pods
```

发生的过程是：

1. kubectl 读取当前连接配置和认证方式。
2. 向目标集群的 API Server 发出查询请求。
3. 控制平面返回相应 Namespace 的 Pod 资源信息。
4. kubectl 把结果显示在 Mac 终端。

Pod 并没有因此运行在 Mac 上。你的电脑是命令发起方，AWS 的工作节点是应用运行方。

### 不用自己的电脑，也可以管理集群

kubectl 可以安装在另一台管理服务器上。例如先从自己的终端登录服务器：

```bash
ssh ubuntu@你的服务器IP
```

这条命令中的用户名和 IP 是示意，应替换成实际的管理服务器信息。登录后，如果服务器已经安装和配置 kubectl，就能在它的终端执行：

```bash
kubectl get pods
```

关键不是“是否自己的 Mac”，而是这台管理端是否满足以下条件：

- 安装了可用的 kubectl，以及认证需要的工具。
- 配置好了 kubeconfig。
- 有适当的认证身份和 Kubernetes 访问权限。
- 网络能够访问集群 API Server。

三种常见的执行位置如下：

| 方式 | kubectl 执行位置 | 用途 |
| --- | --- | --- |
| 本地管理 | Mac、Windows、Linux 开发机 | 日常查询、调试和操作 |
| 远程管理 | EC2、Linux 管理服务器或跳板机 | 在具备目标网络访问条件的环境中操作 |
| 自动部署 | GitHub Actions、Jenkins 等 CI/CD 执行环境 | 按发布流程操作集群资源 |

```mermaid
flowchart LR
    local[开发机 kubectl] --> api[同一个 Kubernetes API Server]
    remote[管理服务器 kubectl] --> api
    ci[CI/CD 中的 kubectl] --> api
```

如果 API Server 是私有 endpoint，管理端就要有通往该私有网络的路径。kubeconfig 保存地址，不会替你自动打通网络。

## 连接之前，到底要先创建什么

按使用 EC2 托管节点的 EKS 学习流程来看，首先准备的是 AWS 资源和权限。

### AWS 账号与 IAM 权限

需要一个可以操作目标账号的 AWS 身份，以及创建或访问相关资源的 IAM 权限。AWS API 权限和集群内 Kubernetes 权限还要分别满足：能描述 EKS 集群，不等于就能在 Kubernetes 中查看所有 Pod 或创建 Deployment。

### VPC、Subnet 和网络配置

EKS 需要相应的网络配置，包括 VPC、子网和安全组。可以采用符合要求的现有网络，也可以由创建工具新建网络。

这里可以先把 VPC 理解成 AWS 上的逻辑网络范围，Subnet 是其中的子网。具体地址、路由和访问控制必须根据采用的集群方案配置，不能把“有一个 VPC”视为所有网络条件都已满足。

### EKS Cluster 与控制平面

创建一个 EKS 集群，例如 `my-cluster`。EKS 会管理 Kubernetes 控制平面。

控制平面运行在 AWS 管理的基础设施中，并不是把普通 Kubernetes 控制节点直接部署进你某个业务子网。它会通过相应网络集成与集群使用的 VPC 资源通信。

### 运行 Pod 的计算资源

本系列采用 Managed Node Group，让 EC2 实例加入集群作为工作节点。业务 Pod 随后运行在这些节点上。

连接控制平面并不要求先有 Worker Nodes；但要让普通业务 Pod 真正运行，需要提供符合该工作负载要求的计算资源。不要把“API Server 可以访问”和“应用已有地方运行”混为一个结果。

### 管理端的工具与凭证

在 Mac 上可以执行：

```bash
brew install awscli kubectl
```

AWS CLI 用于调用 AWS API，kubectl 用于操作 Kubernetes API。使用 IAM 用户 API 凭证的传统配置方式是：

```bash
aws configure
```

如果组织采用 IAM Identity Center，通常使用相应的 SSO 配置与登录方式，而不是把 Console 登录密码填到 `aws configure`。工具如何识别账号和身份，在 [IaC 与 AWS 身份](../aws-infrastructure-as-code/)中进一步展开。

## aws eks update-kubeconfig：告诉客户端怎样连接已有集群

如果 EKS 集群名是 `my-cluster`，所在区域是新加坡 `ap-southeast-1`，在准备好的管理端执行：

```bash
aws eks update-kubeconfig \
  --region ap-southeast-1 \
  --name my-cluster
```

它的目标是一个**已经存在的 EKS 集群**。AWS CLI 获取集群连接信息，并创建或合并 kubeconfig。常见默认文件位置是：

```text
~/.kube/config
```

文件中包含 API Server 地址、证书信息、用户认证相关配置、context 等。EKS 认证通常通过 kubeconfig 的 exec 配置调用 `aws eks get-token`，而不是在这个文件里固定保存一个永远有效的访问令牌。具体流程见 AWS 的 [EKS kubeconfig 文档](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html)。

逐项解释这条命令：

| 部分 | 含义 |
| --- | --- |
| `aws eks` | 操作 AWS EKS 服务的 CLI 命令组 |
| `update-kubeconfig` | 更新管理端的 Kubernetes 连接配置 |
| `--region ap-southeast-1` | 指定集群所在 AWS 区域 |
| `--name my-cluster` | 指定目标 EKS 集群名 |

它不会在 Mac 安装 Kubernetes 控制平面，不会创建 Worker Node，也不会部署 Go 应用。配置写入成功，只说明这一步完成；实际使用还依赖认证、授权和网络访问。

### 为什么要有 context

假设 AWS 上有两个集群：

```text
AWS
├── Dev Cluster
└── Production Cluster
```

同一台管理机输入 `kubectl get pods`，到底查询哪一个？kubeconfig 需要把目标集群和身份组合起来。Kubernetes 中的 context 通常包含 cluster、user，以及可选的 namespace；current-context 决定默认使用哪一组。

可以检查：

```bash
kubectl config get-contexts
kubectl config current-context
```

第一条列出 context，第二条显示当前 context。需要切换时：

```bash
kubectl config use-context <context-name>
```

`<context-name>` 应替换为实际名称。这些命令解释了为什么同一个 kubectl 可以管理不同集群；配置结构可参考 [Kubernetes kubeconfig 文档](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)。

### 验证节点和 Pod

连接配置完成且拥有访问权限后，执行：

```bash
kubectl get nodes
```

对话中的简化输出是：

```text
NAME          STATUS   ROLES    AGE
ip-10-0-1-10  Ready    <none>   10m
ip-10-0-2-20  Ready    <none>   10m
```

它表示示例节点处于 Ready 状态。真实输出中的名称和数量取决于你的计算资源。

查看所有 Namespace 中的 Pod：

```bash
kubectl get pods -A
```

`-A` 表示所有 Namespace；不带这个参数时，通常查询当前 context 的 namespace，未配置时使用 default。这一步是查询资源，不会创建业务 Pod。

## kubectl config set-cluster：只写连接配置的一部分

对话起点是一条 `kubectl config set-cluster` 命令。它容易因为含有 `cluster`，被理解成“创建 Kubernetes 集群”。实际作用是修改 kubeconfig 中的 cluster 条目。

下面是手动配置示意，不是可直接连接某个真实 EKS 的地址：

```bash
kubectl config set-cluster my-cluster \
  --server=https://example.eks.amazonaws.com \
  --certificate-authority=ca.crt \
  --embed-certs=true
```

| 参数 | 作用 |
| --- | --- |
| `my-cluster` | kubeconfig 中 cluster 条目的本地名称 |
| `--server` | Kubernetes API Server 地址 |
| `--certificate-authority` | 用于验证服务端证书的 CA 文件 |
| `--embed-certs=true` | 把 CA 数据嵌入 kubeconfig |

命令通常在管理端执行，`ca.crt` 也要在那里可读取。这条命令只记录集群地址与 CA 信息，不创建远程集群，不建立持续网络连接。

要正常调用 Kubernetes，还需要用户认证配置、context 及当前 context 的选择。对于 EKS，优先使用 `aws eks update-kubeconfig` 通常更方便，因为它会处理这些配套连接配置。

## eksctl create cluster：真正创建 AWS 上的运行环境

`eksctl` 与 `kubectl` 的名字很接近，但管理对象不同。下面的命令在 AWS 上创建新的 EKS 集群：

```bash
eksctl create cluster \
  --name my-cluster \
  --region ap-southeast-1 \
  --nodes 2
```

`--name` 选择集群名，`--region` 选择区域，`--nodes 2` 指定该简化示例的节点数量。其余配置依赖 eksctl 的默认值和工具版本，因此它是入门示意，不是完整的生产部署配置。

使用默认新建网络的路径时，资源关系可以画成：

```mermaid
flowchart TB
    cmd[管理端：eksctl create cluster] --> api[AWS API：创建云资源]
    api --> cp[EKS 控制平面：AWS 托管基础设施]
    api --> vpc
    cp <-->|与集群网络集成| vpc
    subgraph vpc[账号中的 VPC]
        subgraph sa[Subnet A]
            n1[EC2 Worker Node 1]
        end
        subgraph sb[Subnet B]
            n2[EC2 Worker Node 2]
        end
    end
```

这条命令的创建流程通常包括：

1. 根据配置创建或使用 VPC、Subnet 等网络资源。
2. 创建 EKS 控制平面。
3. 创建节点组等计算资源。
4. 配置节点加入 Kubernetes 集群。
5. 更新管理端的 kubeconfig，便于后续使用 kubectl。

因此，它不是启动一个 Docker 容器，而是建立 Kubernetes 的云端运行环境。AWS 的 [eksctl 入门文档](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eksctl.html)也说明了自动资源创建及 kubeconfig 更新流程。

命令可以在 Mac 上执行，也可以在已准备好的 EC2 管理服务器上执行。Mac 的工具安装示例是：

```bash
brew install eksctl
```

前提仍然是 AWS 身份和创建所需的 IAM 权限。eksctl 代表当前身份调用 AWS API，不会把 Kubernetes 安装在这台 Mac 上。

### Console 与 eksctl 是两种创建入口

通过 AWS 网页控制台，可以按以下关系创建：

```mermaid
flowchart TB
    console[AWS Console] --> eks[EKS 页面]
    eks --> create[Create Cluster]
    create --> config[配置 VPC、Subnet、IAM Role 等]
    config --> cluster[创建 EKS Cluster]
    cluster --> compute[配置计算资源，例如 Node Group]
```

Console/CLI 路径让你更直接看到每项资源的创建过程；eksctl 可以按配置自动安排多项资源。两者都能创建 EKS，只是操作入口和自动化方式不同。

如果不用 AWS EKS，而是在自己的 Linux 服务器上自行搭建 Kubernetes，则不需要 `eksctl create cluster`，可以采用 kubeadm 等相应工具。那是另一条控制平面与节点的运维路径。

## kubectl apply：在已有集群里声明应用资源

集群创建好，连接配置也可用之后，应用部署才进入 Kubernetes 资源阶段。例如：

```bash
kubectl apply -f deployment.yaml
```

这条命令在管理端执行，读取管理端当前目录中的 `deployment.yaml`，向当前 context 所指的集群提交资源声明。它不是读取 Worker Node 上同名文件。

`deployment.yaml` 必须事先写好，其中要有有效的资源定义和可被节点拉取的镜像。原对话没有给出完整业务 Deployment，因此这里保留命令用途，不假设文件已经存在。

从声明到运行的关系是：

```mermaid
flowchart TB
    client[管理端：kubectl apply -f deployment.yaml] --> cp[EKS 控制平面：接收期望状态]
    cp --> schedule[控制器与调度器：安排业务 Pod]
    schedule --> node[EC2 Worker Node]
    node --> kubelet[kubelet：管理节点上的 Pod 执行]
    kubelet --> runtime[containerd 等容器运行时：拉取镜像与启动容器]
    runtime --> pod[Goods Pod]
    pod --> container[Goods Container]
    container --> app[Go Application]
```

Docker 可以用于构建镜像，例如在源代码目录执行 `docker build -t goods:v1 .`。之后需要把目标镜像放到节点可访问的镜像仓库，并在 Deployment 中引用它。工作节点上的运行时负责拉取和运行镜像，不要求你 SSH 到每个节点再手动执行 `docker run`。

### 关闭自己的电脑，Pod 会停止吗

不会因为管理机关闭就自动停止。假设已经提交了一个维持三个 Goods Pod 的 Deployment，集群会独立管理它的期望状态。Mac 关闭后，云端节点上的工作负载仍然运行，控制器也仍然可以尝试恢复异常副本。

这不表示应用永远不会故障；恢复仍然依赖控制平面、节点、资源和配置。它说明的是：管理端的终端会话与远端业务生命周期并不绑定。

## 把四类命令放回正确阶段

| 命令 | 阶段 | 主要操作对象 |
| --- | --- | --- |
| `eksctl create cluster` | 创建运行环境 | AWS 上的 EKS 与相关基础设施 |
| `aws eks update-kubeconfig` | 配置客户端连接 | 管理端 kubeconfig，目标是已有 EKS |
| `kubectl config set-cluster` | 手动配置连接信息的一部分 | kubeconfig 中的 cluster 条目 |
| `kubectl get nodes` / `get pods` | 查询集群 | Kubernetes 资源 |
| `kubectl apply -f deployment.yaml` | 声明和更新工作负载 | 已有集群中的 Kubernetes 资源 |

完整顺序可以整理为：

```mermaid
flowchart TB
    identity[准备 AWS 账号、身份与权限] --> network[准备或由工具创建 VPC 与 Subnet]
    network --> cluster[创建 EKS Cluster]
    cluster --> nodes[提供计算资源，例如 Managed Node Group]
    nodes --> tools[管理端安装 AWS CLI 与 kubectl]
    tools --> config[aws eks update-kubeconfig]
    config --> check[kubectl get nodes：验证节点]
    check --> apply[kubectl apply：提交已有的应用 YAML]
    apply --> running[业务 Pod 在工作节点运行]
```

这是便于理解的学习顺序。工具可以提前安装，eksctl 也可能一起创建网络与节点、更新 kubeconfig；连接控制平面也不必等节点创建完成。

EKS 控制平面、EC2 节点及其他资源可能分别计费，集群没有业务 Pod 时也可能产生费用。实验结束时，对自己创建的实验集群，可按相应创建方式清理，例如：

```bash
eksctl delete cluster --name my-cluster --region ap-southeast-1
```

这是一条删除实验资源的命令，应对应自己实际创建的集群。清理之后还需要检查独立创建的数据库、负载均衡器、存储和网络资源是否仍然存在。

理解这些阶段后，命令的位置就清楚了：管理工具放在哪台机器上取决于管理安排；集群在哪里运行取决于基础设施；业务在哪里运行取决于计算资源和 Kubernetes 调度。

## 对话来源

本文整合自 [EKS 命令、远程管理与创建方式对话](https://chatgpt.com/share/e/6acb8310-417c-83ec-9606-8fc11490a0f7) 中的 `set-cluster`、本地管理端、`eksctl` 和创建流程问答。两张重复的“Mac → EKS → Worker Node”图合并为一个管理关系图，其他创建与运行流程保留并重绘。
