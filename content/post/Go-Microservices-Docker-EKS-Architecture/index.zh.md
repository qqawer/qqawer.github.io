---
title: "Go 微服务从 Docker 到 AWS EKS：先理解架构，再运行第一个容器"
description: "串联用户、商品、订单服务与 Docker、ECR、EKS、Service、ALB、RDS 和 Redis，从完整架构走到可逐条解释的 Go 服务与 Docker 多阶段构建。"
date: 2026-10-11
slug: "go-microservices-docker-eks-architecture"
categories:
    - Documentation
tags:
    - Golang
    - Docker
    - Kubernetes
    - AWS
    - EKS
toc: true
---

学习 AWS 上的 Kubernetes，容易一开始就落到 `eksctl create cluster` 或 `kubectl apply` 上。但在执行这些命令之前，更需要看清一条完整路径：Go 源代码在哪里编译，镜像在哪里保存，容器在哪里运行，用户流量怎样进入服务，数据库又放在哪里。

这里用一个 Go 电商微服务项目串起这条路径。原对话具体展开了架构和第一个用户服务的 Docker 实操；商品、订单、ECR 上传和 Kubernetes 部署属于后续阶段。本文保留这个进度边界，先把已经展开的部分完整写清楚。

系列的其他文章是 [部署方式的选择](../go-docker-deployment-choices/)、[Compose 与依赖服务](../docker-compose-app-dependencies/)、[EKS 创建与远程管理](../eks-cluster-kubectl-workflow/) 和 [Terraform、Pulumi 与 AWS 身份](../aws-infrastructure-as-code/)。

## AWS、Kubernetes、EKS 的关系

| 名称 | 含义 |
| --- | --- |
| AWS | 云平台，提供计算、网络、数据库、存储等资源 |
| Kubernetes，简称 K8s | 容器编排平台，管理容器化应用的部署、调度、副本和恢复 |
| Amazon EKS | AWS 的托管 Kubernetes 服务，负责管理 Kubernetes 控制平面 |

原对话的层次图可以表达为：

```mermaid
flowchart TB
    aws[AWS 云平台：计算、网络、存储等基础设施] --> cp[Amazon EKS：托管 Kubernetes 控制平面]
    cp --> n1
    cp --> n2
    subgraph n1[工作节点 Node 1]
        p11[Pod A]
        p12[Pod B]
    end
    subgraph n2[工作节点 Node 2]
        p21[Pod A]
        p22[Pod B]
    end
```

这里的节点代表运行应用的计算资源，Pod 是 Kubernetes 调度的基本工作负载单位。本文沿用 EKS 控制平面配合 EC2 Worker Nodes 的学习模型；它不是 EKS 所有计算模式的穷举。

EKS 托管控制平面，不等于业务配置全部自动完成。你仍然需要选择计算资源、定义业务工作负载、配置网络、权限和访问入口。

## 三个 Go 微服务的目标结构

假设电商项目分成三个服务：

| 微服务 | 目标业务职责 | 示例端口 |
| --- | --- | --- |
| `user-service` | 用户注册、登录 | 8081 |
| `goods-service` | 商品查询、管理 | 8082 |
| `order-service` | 创建订单、查询订单 | 8083 |

项目还要使用 MySQL 和 Redis。为了先把部署过程讲清楚，起步使用 HTTP；gRPC 是后续可以加入的服务通信方式。

这三个服务的独立性体现在：各自有代码目录、构建产物和部署配置，也可以分别更新或扩容。本文的用户服务先返回简单文本，用来验证链路，不会在这个阶段实现注册、登录等完整业务。

### 部署到 AWS 后，请求经过哪些组件

原对话中的目标架构包括浏览器、Application Load Balancer、EKS 内的三个服务，以及托管数据库和缓存。下面保留这组组件，并把 Kubernetes Service 入口明确画出：

```mermaid
flowchart TB
    browser[用户或浏览器：HTTP 请求] --> alb
    subgraph aws[AWS 云环境]
        alb["Application Load Balancer<br/>外部入口与路径转发"]
        subgraph workloads[EKS 中的业务工作负载]
            us["Kubernetes Service<br/>用户服务"] --> up["user-service Pod<br/>8081"]
            gs["Kubernetes Service<br/>商品服务"] --> gp["goods-service Pod<br/>8082"]
            os["Kubernetes Service<br/>订单服务"] --> op["order-service Pod<br/>8083"]
        end
        rds[Amazon RDS：MySQL]
        cache[ElastiCache：Redis]
        alb --> us
        alb --> gs
        alb --> os
        up --> rds
        gp --> rds
        op --> rds
        up --> cache
        gp --> cache
        op --> cache
    end
```

图中表达的是逻辑访问关系，并不是某一种 ALB target type 的逐跳数据包路径。原对话把 ALB 放在应用入口，不能据此推断“写一个 Ingress 就一定出现 ALB”。使用这一方案，还需要 AWS Load Balancer Controller 或相应集成来根据资源配置管理 AWS 负载均衡器。AWS 的 [EKS 实例学习资源](https://docs.aws.amazon.com/eks/latest/userguide/learn-eks.html) 中包含对应入口、网络和存储实践。

各组件的作用要分开看：

- Docker 用来构建 Go 应用的容器镜像，也可以在本地运行容器。
- Amazon ECR 是镜像仓库，保存镜像；它不负责运行容器。
- Kubernetes 根据资源声明调度和管理容器化应用。
- EKS 提供托管 Kubernetes 控制平面；它不替你编译 Go 源代码。
- Kubernetes Service 为一组 Pod 提供稳定的服务入口，避免调用方依赖某个临时 Pod 地址。
- ALB 提供外部流量入口，并可按规则转发到对应服务。
- RDS 和 ElastiCache 提供托管数据库、缓存，业务应用通过网络访问它们。

MySQL 和 Redis 不必放在 Kubernetes 容器中运行。前一篇 [Compose 与依赖服务](../docker-compose-app-dependencies/)中的本地依赖容器，到了云端可以换成托管服务。

### 从代码到运行中的应用

```mermaid
flowchart TB
    code[Go 源代码：开发与修改] --> image[Docker Image：构建应用镜像]
    image --> ecr[Amazon ECR：保存镜像]
    ecr --> node[EKS 工作节点：拉取镜像并创建 Pod 中的容器]
    node --> app[运行中的 Go 微服务]
    app --> access[通过 Service 与配置好的外部入口提供访问]
```

不要把“推送镜像到 ECR”和“部署应用到 EKS”混成一步。镜像仓库里有镜像，并不表示集群已经创建了业务 Pod；集群里有 Pod，也不表示外部访问和数据库连接已经配置完成。

## 先在本地运行第一个 Go 服务

第一阶段不需要创建 AWS 云资源。需要本地 Go 开发环境、可用的 Docker 环境，以及终端。下面的路径与文件都位于你自己的项目目录，不是在 EKS 工作节点里编辑。

### 创建项目目录

在终端执行：

```bash
mkdir go-eks-demo
cd go-eks-demo

mkdir user-service goods-service order-service
```

`mkdir` 创建目录，`cd` 进入刚创建的项目目录。最终结构是：

```text
go-eks-demo/
├── user-service/
├── goods-service/
└── order-service/
```

每个目录将来都可以构建自己的 Docker 镜像。当前先进入用户服务目录：

```bash
cd user-service
go mod init example.com/user-service
```

`go mod init` 初始化 Go Module，创建 `go.mod`，记录模块名及后续依赖信息。`example.com/user-service` 是这个教学项目的模块名，不意味着此时需要购买域名或把代码上传到这个地址。

### 写 main.go，注册业务路由和健康检查路由

在 `user-service` 目录创建 `main.go`：

```go
package main

import (
    "fmt"
    "log"
    "net/http"
)

func main() {
    http.HandleFunc("/users", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello from user-service")
    })

    http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "OK")
    })

    log.Println("User service running on :8081")
    log.Fatal(http.ListenAndServe(":8081", nil))
}
```

`http.HandleFunc("/users", ...)` 注册路由；访问 `/users` 时执行对应处理函数。`fmt.Fprintln` 把文本写入 HTTP 响应。

`/health` 是一个最小健康检查端点，当前只证明 HTTP 处理函数能够响应。它没有检测 MySQL 或 Redis，因为这个程序此时还没有接入它们。

`http.ListenAndServe(":8081", nil)` 启动 HTTP Server，在 8081 端口监听。`nil` 表示使用默认的路由处理器。`log.Fatal` 在监听调用返回错误时记录错误并退出。

在当前目录执行：

```bash
go run main.go
```

它会编译并运行程序，这个终端会持续显示应用日志。打开另一个终端验证：

```bash
curl http://localhost:8081/users
curl http://localhost:8081/health
```

对应预期响应是：

```text
Hello from user-service
OK
```

这里是直接在本地运行 Go 程序，还没有使用 Docker。先验证这个结果，可以把应用自身问题与后续的镜像、端口映射问题分开定位。

## 用 Dockerfile 把服务打包成镜像

在同一个 `user-service` 目录创建 `Dockerfile`：

```dockerfile
# 第一阶段：编译 Go 程序
FROM golang:1.25-alpine AS builder

WORKDIR /app

COPY go.mod ./
COPY main.go ./

RUN CGO_ENABLED=0 GOOS=linux go build -o server .

# 第二阶段：运行程序
FROM alpine:3.22

WORKDIR /app

COPY --from=builder /app/server ./server

EXPOSE 8081

CMD ["./server"]
```

这里保留原对话采用的版本标签，用来解释构建流程，不把它们称为当前最新版本。

| Dockerfile 指令 | 作用 |
| --- | --- |
| `FROM golang:1.25-alpine AS builder` | 使用包含 Go 编译器的镜像，给构建阶段命名为 builder |
| `WORKDIR /app` | 设置这个阶段后续指令的工作目录 |
| `COPY go.mod ./` | 把模块文件复制进镜像构建环境 |
| `COPY main.go ./` | 复制本示例的源代码 |
| `RUN ... go build -o server .` | 构建期间生成 Linux 可执行文件 server |
| `FROM alpine:3.22` | 开始第二个阶段，使用较小的基础运行镜像 |
| `COPY --from=builder ...` | 从第一阶段复制编译结果到最终镜像 |
| `EXPOSE 8081` | 声明应用预期监听的容器端口，不自动发布到宿主机 |
| `CMD ["./server"]` | 指定容器启动时默认执行的程序 |

这是多阶段构建：编译需要 Go 编译器，但运行这个纯 Go 示例不需要整个 Go 开发环境。最终镜像只保留第二阶段及复制进去的文件，不带上第一阶段的整套编译工具。

这个 Dockerfile 只复制 `go.mod`、`main.go`，适合当前单文件示例。真实项目新增包目录、静态资源或外部依赖后，必须调整复制和依赖下载步骤，不能机械沿用两条 `COPY`。

### Linux 镜像与 CPU 架构仍要匹配

`GOOS=linux` 选择目标操作系统，而这个 Dockerfile 没有固定 `GOARCH`。普通本地构建会围绕所选构建平台生成对应产物。

因此，在 Apple Silicon Mac 上构建出来的镜像，不能不检查架构就部署到 amd64 EC2 节点。后续发布到 ECR 时，要为目标平台构建，或构建包含所需架构的多平台镜像。具体机制见 Docker 的 [多平台构建文档](https://docs.docker.com/build/building/multi-platform/)。这是从本地容器走向云服务器时需要保留的条件。

## 构建镜像，再启动容器

先在运行 `go run` 的终端按 Ctrl+C 停止程序，释放宿主机的 8081 端口。然后在有 `Dockerfile` 的 `user-service` 目录执行：

```bash
docker build -t user-service:v1 .
```

| 部分 | 含义 |
| --- | --- |
| `docker build` | 根据 Dockerfile 构建镜像 |
| `-t user-service:v1` | 设置镜像名 user-service 和标签 v1 |
| `.` | 使用当前目录作为构建上下文 |

构建完成后查看本地镜像：

```bash
docker images
```

镜像是可以用来创建容器的交付产物。它出现在镜像列表中，还不代表应用已经启动。继续执行：

```bash
docker run -d \
  --name user-container \
  -p 8081:8081 \
  user-service:v1
```

各部分的作用是：

- `docker run`：根据指定镜像创建并启动一个容器。
- `-d`：后台运行，命令返回后容器继续执行。
- `--name user-container`：设置容器名，方便检查和管理。
- `-p 8081:8081`：把宿主机的 8081 映射到容器的 8081。
- `user-service:v1`：使用刚才构建的镜像及标签。

这条命令与 `EXPOSE` 的区别很关键：`EXPOSE` 是镜像中的端口说明，`-p` 才在这里建立宿主机访问容器的端口映射。

验证容器与响应：

```bash
docker ps
curl http://localhost:8081/users
curl http://localhost:8081/health
```

预期还是返回 `Hello from user-service` 和 `OK`。区别在于，这次 Go 进程运行在 Linux 容器环境中；宿主机通过发布的 8081 访问它。

```mermaid
flowchart TB
    curl[Mac 终端：curl localhost:8081/users] --> port[宿主机 8081 端口映射]
    port --> container[Docker 容器：8081]
    container --> go[Go HTTP Server：users 路由]
    go --> response[Hello from user-service]
```

如果 `docker ps` 没有显示运行中的容器，可以查看退出容器和日志：

```bash
docker ps -a
docker logs user-container
```

成功运行容器，是这个阶段的验收标准；它还不是 EKS 部署成功的证明。

## 接下来怎样走向 AWS

原对话为后续学习安排了五个阶段。这些内容已经有明确的衔接关系，但对话尚未提供完整的 ECR 推送命令和 Deployment、Service、Ingress 配置，所以这里保留为后续实施路线。

```mermaid
flowchart TB
    local[阶段 1：运行用户服务并验证 Docker 容器]
    three[阶段 2：增加商品、订单服务，用 Compose 组合本地 MySQL 与 Redis]
    ecr[阶段 3：创建 ECR 仓库，用 docker tag 和 docker push 上传镜像]
    eks[阶段 4：创建 EKS 与计算资源，用 kubectl get nodes 检查节点]
    yaml[阶段 5：定义 Deployment、Service、Ingress 及入口集成]
    deps[阶段 6：连接 RDS 与 ElastiCache，配置网络、Secret 和健康检查]
    local --> three --> ecr --> eks --> yaml --> deps
```

这里各阶段应验证的结果不同：

| 阶段 | 需要看到的结果 |
| --- | --- |
| 本地单服务 | 路由响应正常，镜像能构建，容器能启动 |
| 三服务与本地依赖 | 三个服务可访问，数据库和缓存连接正常 |
| ECR | 仓库中存在目标镜像，平台架构符合运行节点 |
| EKS | 控制平面可访问，计算资源正常加入并处于可用状态 |
| Kubernetes 应用 | Pod 就绪，Service 可访问，外部入口规则正确 |
| 托管依赖 | 网络、身份和凭证配置正确，业务连接与调用通过 |

创建 EKS、EC2、负载均衡器和相关网络资源可能产生费用，即使没有部署业务也可能继续计费。练习时需要理解所创建资源，结束后通过相应工具清理，并检查残留资源；这不是本地 Docker 成功后可以忽略的一步。

## 学习顺序与官方资料

原对话把学习路径分成六层：

| 阶段 | 学习内容 | 目标 |
| --- | --- | --- |
| Docker | Image、Container、Dockerfile | 把 Go 服务打包成可运行镜像 |
| Kubernetes 基础 | Pod、Node、Deployment、Service | 理解声明式工作负载并先做本地练习 |
| AWS 基础 | EC2、VPC、IAM、ECR | 理解计算、网络、权限和镜像仓库 |
| EKS | eksctl、kubectl、Node Group | 在 AWS 创建并访问 Kubernetes 集群 |
| 微服务部署 | Ingress、负载均衡、HPA | 建立访问入口与扩缩容配置 |
| 进阶 | Helm、CloudWatch、CI/CD | 管理应用发布、可观测性与自动化 |

AWS 官方提供了可继续学习的材料：

- [EKS 官方入门](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html)：提供 eksctl 以及 Console/CLI 两条入门路径，适合理解集群及计算资源的创建过程。
- [Amazon EKS Workshop](https://www.eksworkshop.com/docs/introduction)：按基础、可观测性、安全、网络和自动化等模块组织实操，适合在理解概念后练习。
- [Learn Amazon EKS by example](https://docs.aws.amazon.com/eks/latest/userguide/learn-eks.html)：汇集示例、开发者 Workshop 和基础设施学习资源。

Mac 上的工具安装示例是：

```bash
brew install awscli
brew install kubectl
brew install eksctl
```

AWS CLI 用于调用 AWS API，kubectl 管理 Kubernetes 资源，eksctl 用于创建和管理 EKS 基础设施。安装工具之后还需要配置 AWS 身份和访问权限，这部分在 [EKS 创建与远程管理](../eks-cluster-kubectl-workflow/) 和 [IaC 与 AWS 身份](../aws-infrastructure-as-code/)中展开。

本阶段应先拿到明确的结果：`user-service:v1` 能启动成容器，`/users` 与 `/health` 都有预期响应。理解并验证这条本地链路后，再把镜像仓库、集群和外部依赖逐层接上，部署中的每个组件才有清晰的位置。

## 对话来源与系列分流

主要来源是 [AWS K8s 教程与 Go 微服务部署对话](https://chatgpt.com/share/e/6acb82d7-80dc-83ec-9e6a-8b07e05c20f8)。架构、学习路线、用户服务代码、多阶段 Dockerfile 和命令解释集中在本篇。

[第二段对话](https://chatgpt.com/share/e/6acb8303-ec2c-83ec-bc0e-6d427286a649)分流为部署方式与依赖管理两篇；[第三段对话](https://chatgpt.com/share/e/6acb8310-417c-83ec-9606-8fc11490a0f7)分流为 EKS 管理与 IaC 两篇。三段材料合成五篇后，按主题承接，不按聊天消息顺序堆叠。原对话中的架构和流程关系均用可编辑 Mermaid 图重绘。
