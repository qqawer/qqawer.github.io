---
title: "Go 程序可以直接部署到 Linux，为什么还要 Docker？"
description: "从一个 Go 程序到十个微服务，理解 Linux、容器镜像、环境隔离和版本交付的职责，判断什么时候直接部署更合适。"
date: 2026-10-11
slug: "go-docker-deployment-choices"
categories:
    - Documentation
tags:
    - Golang
    - Docker
    - 微服务
toc: true
---

一个 Go 应用用到了 MySQL 和 Redis，把它编译成 Linux 可执行文件，上传服务器运行，不也可以吗？服务器已经是 Linux，为什么还要构建 Linux 容器镜像？

这个疑问很合理。**Docker 不是 Go 程序运行的前提，也不是微服务的强制要求。** 对于一个 Go 程序、一台 Linux 服务器和简单的依赖关系，直接部署完全可以满足需要。理解 Docker 的价值，要从“程序能否运行”继续看向“怎样交付、隔离、更新和管理多个程序”。

本文属于“Go 微服务从 Docker 到 AWS EKS”系列。接下来依次阅读 [应用与数据库依赖](../docker-compose-app-dependencies/)、[架构与本地实操](../go-microservices-docker-eks-architecture/)、[EKS 与 kubectl](../eks-cluster-kubectl-workflow/)、[基础设施即代码](../aws-infrastructure-as-code/)。

## 一个 Go 项目，直接部署就能成立

假设项目叫 `goods-service`，负责商品查询，需要访问 MySQL 和 Redis。你在 Mac 上开发，目标服务器运行 Linux，CPU 架构是 amd64，而且项目可以关闭 CGO、使用纯 Go 构建。那么可以执行：

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o goods-service .
```

这条命令在开发机或构建机的项目目录执行，各部分含义如下：

| 部分 | 作用 |
| --- | --- |
| `CGO_ENABLED=0` | 禁用 CGO；前提是项目及其依赖支持这种构建方式 |
| `GOOS=linux` | 生成面向 Linux 的可执行文件 |
| `GOARCH=amd64` | 选择目标 CPU 架构，必须与服务器匹配 |
| `go build` | 编译当前项目 |
| `-o goods-service` | 指定输出文件名 |
| `.` | 编译当前目录的包 |

如果服务器是 ARM64，就应选择对应的 `GOARCH=arm64`。选择 Linux 只是确定操作系统，不能代替 CPU 架构的选择。

把文件上传服务器后，可以在那里执行：

```bash
chmod +x goods-service
./goods-service
```

`chmod +x` 给文件添加可执行权限，`./goods-service` 启动当前目录下的程序。编译好的 Go 应用通常不需要服务器再安装 Go 编译器；实际是否需要动态库、证书文件或其他运行文件，仍取决于应用本身。

最简单的运行关系是：

```mermaid
flowchart TB
    subgraph host[Linux 服务器：直接部署]
        app[Go Application：二进制程序]
        mysql[MySQL：服务器上安装的服务]
        redis[Redis：服务器上安装的服务]
        app --> mysql
        app --> redis
    end
```

也可以让 MySQL、Redis 运行在另一台服务器，甚至使用云托管服务。应用真正需要的是可用的地址、凭证和网络连接，不是某一种固定的部署形式。

如果程序正常启动、能连接数据库、能处理业务请求，那么这里没有技术理由要求你一定加上 Docker。长期运行时，通常还会交给 systemd 等服务管理器处理启动、重启和日志。这些能力可以在直接部署的方案中实现。

## 同样是 Linux，运行环境仍然可能不同

“服务器都选 Linux”解决了一部分兼容性问题，但两台 Linux 服务器不一定具有完全相同的用户态环境。

| 环境 | 服务器 A | 服务器 B |
| --- | --- | --- |
| 操作系统发行版 | Ubuntu 22.04 | Ubuntu 24.04 |
| Python | 3.10 | 3.12 |
| OpenSSL | 某个 3.x 小版本 | 另一个 3.x 小版本 |
| 系统依赖库 | 应用需要的库已安装 | 部分库缺失 |
| 应用结果 | 在当前条件下可运行 | 可能因依赖差异失败 |

这里的表格是解释环境差异的例子，并不表示这些版本组合一定会导致错误。问题在于：如果程序依赖特定的解释器、动态库或文件，部署时就必须管理它们。

直接部署 Python 项目时，可能需要在服务器上安装 Python 和数据库开发库。例如，在使用 apt 的 Linux 系统上，安装步骤可能包含：

```bash
sudo apt install python3
sudo apt install libpq-dev
```

具体软件包取决于应用依赖。这两条命令也不是“安装完所有 Python 项目都能运行”的通用配方。

Docker 则让你在构建阶段定义应用的用户态运行环境。例如，在 Python 项目根目录写 `Dockerfile`：

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "main.py"]
```

这个镜像包含 Python 运行环境、应用代码，以及 `requirements.txt` 中安装的依赖。部署兼容的镜像时，不需要再在宿主机单独安装同样的 Python 版本和 Python 包。若应用还需要系统库，也应在镜像构建步骤中明确安装。

容器镜像携带的是用户态文件和应用环境，**不包含一个独立启动的完整 Linux 内核**。Linux 容器共享运行它们的 Linux 内核；在 Mac 上运行 Linux 容器时，Docker Desktop 等环境通常通过 Linux 虚拟机提供这个内核。因此，镜像也不能抹掉 CPU 架构、内核能力和外部配置的差异。Docker 的 [多平台镜像文档](https://docs.docker.com/build/building/multi-platform/)解释了为什么不同架构需要对应的镜像变体。

### 对纯 Go 项目，这个优势没有那么突出

Go 与上面的 Python 例子不同。一个支持纯 Go 构建的项目已经可以交付成独立二进制文件，部署时不需要完整的 Go 开发环境。这意味着，Docker 在“带上语言运行环境”这一点上的收益，往往没有解释型语言项目那么明显。

所以，不能为了证明 Docker 有用，就把直接部署 Go 程序说成很困难。对于一个简单 Go 服务，直接交付二进制文件可能更省事。Docker 的价值还包括交付形式和隔离方式，需要结合后面的场景判断。

## 从一个程序变成十个服务，管理问题开始出现

假设一台 Linux 服务器上运行十个 Go 服务：

```text
Linux 服务器
├── user-service
├── goods-service
├── order-service
├── payment-service
├── inventory-service
├── cart-service
├── search-service
├── coupon-service
├── message-service
└── gateway-service
```

你仍然可以直接运行十个二进制文件。但每个服务都有自己的版本、配置、监听端口、日志、启动方式和更新步骤。需要解决的问题已经从“如何启动一个程序”变成“如何一致地管理十个服务”。

例如，要更新 `goods-service`，直接部署的过程可能是：

1. 编译新版本。
2. 把文件上传到服务器。
3. 停止或替换旧进程，启动新版本。
4. 检查新版本是否可用。
5. 若失败，恢复旧文件和对应配置。

一个使用 systemd 的部署示意是：

```bash
# 在构建机编译；目标平台应与服务器匹配
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o app .

# 在构建机上传到服务器
scp app user@server:/opt/app/

# 登录服务器后，重启已配置好的 systemd 服务
sudo systemctl restart app
```

这里 `scp` 负责传输文件，`systemctl restart` 操作的是已经存在的服务单元。它不负责替你创建 unit 文件，也不保证更新过程没有停机。直接部署方案可以通过版本目录、软链接、CI/CD 和配置管理工具做得很完善。

Docker 给更新过程提供了另一种交付单位：镜像。例如在构建目录执行：

```bash
docker build -t goods-service:v2 .
```

这会生成名为 `goods-service`、标签为 `v2` 的镜像。部署平台可以用新镜像替换旧容器；如果新版本出现问题，再部署保留的 `goods-service:v1` 镜像。

```mermaid
flowchart TB
    code[商品服务代码] --> build[构建镜像]
    build --> v1[goods-service:v1]
    build --> v2[goods-service:v2]
    v1 --> old[旧容器]
    v2 --> new[新容器]
    new -. 验证失败后重新部署旧镜像 .-> old
```

对话中还有一个简化的命令示例：

```bash
docker build -t myapp:v2 .
docker run -d myapp:v2
```

第一条构建镜像，第二条基于镜像启动一个后台容器。必须理解：**第二条只创建新容器，不能独自完成旧容器替换、流量切换和完整回滚。** 真实部署还需要处理端口、旧容器、环境变量、挂载和依赖关系。Compose 或其他部署平台可以管理这些操作。

Docker 让版本交付更统一，但版本回滚并不是 Docker 独有的功能。回滚应用镜像也不会自动回滚数据库迁移和外部数据变化。

## 隔离：多个项目可以携带不同依赖

再看一台服务器上运行三个项目的例子：

| 项目 | 需要的环境 |
| --- | --- |
| Application A | Redis 6 |
| Application B | Redis 7 |
| Application C | Python 3.11 |

如果所有软件都直接安装在同一台服务器上，你需要安排版本、配置文件、进程和端口。Docker 可以让对应的应用或依赖在独立容器中运行，使用各自的文件系统和用户态依赖。

对话还用两个 Python 版本说明了同一个问题：

```mermaid
flowchart TB
    subgraph direct[直接部署]
        a[项目 A：Python 3.9]
        b[项目 B：Python 3.12]
        manage["同一台 Linux 服务器<br/>管理两个运行环境"]
        a --> manage
        b --> manage
    end
    subgraph docker[Docker 部署]
        ca["容器 A：项目 A<br/>Python 3.9"]
        cb["容器 B：项目 B<br/>Python 3.12"]
        kernel[共享宿主机 Linux 内核]
        ca --> kernel
        cb --> kernel
    end
    direct ~~~ docker
```

不用 Docker 也可以安装多个 Python 版本，或使用虚拟环境。容器的优势是把应用、依赖和运行方式放在一个统一的交付结构中，减少项目之间的直接干扰。

不过，隔离不能理解成“所有冲突都会消失”。两个容器内部都监听 8080 没有问题，但它们若同时映射到同一个宿主机的 8080，就仍然会冲突。宿主机端口、共享目录和资源限制需要明确安排。

## 构建一次，在多个环境交付同一份产物

一个商品服务可能依赖 MySQL、Redis、Elasticsearch，同时需要部署到开发、测试和生产三个环境。

```text
goods-service
├── MySQL
├── Redis
└── Elasticsearch
```

直接部署时，你可以把同一份二进制文件发到三个环境。使用 Docker 时，则可以构建同一份镜像：

```bash
docker build -t goods-service:v1 .
```

然后在各环境部署这份镜像，只调整数据库地址、Redis 地址、凭证和其他配置：

```mermaid
flowchart TB
    image[同一份 goods-service 镜像] --> dev["开发环境<br/>开发数据库与缓存配置"]
    image --> test["测试环境<br/>测试数据库与缓存配置"]
    image --> prod["生产环境<br/>生产数据库与缓存配置"]
```

这样更容易明确各环境使用的是同一份应用构建产物。但相同产物仍然可能因外部服务、数据或配置不同而产生不同结果；镜像不能代替环境配置管理。

## Docker、Kubernetes、AWS EKS 各解决哪一层问题

把这几个概念放到同一条路径上，就能理解为什么容器化常常出现在微服务部署中：

```mermaid
flowchart TB
    app[Go Application：业务代码] --> docker[Docker：构建镜像与运行容器]
    docker --> k8s[Kubernetes：部署和管理容器化工作负载]
    k8s --> eks[AWS EKS：托管 Kubernetes 控制平面]
```

Linux 提供程序运行需要的操作系统。Docker 提供镜像构建、交付和容器运行工具。Kubernetes 管理容器化工作负载，例如维持副本、重启异常容器，以及把 Pod 调度到不同节点。EKS 是 AWS 的托管 Kubernetes 服务。

Kubernetes 与 Docker 并不等同。现代 Kubernetes 通常通过 containerd 等符合 CRI 的容器运行时启动容器，不要求工作节点安装 Docker Engine。你可以使用 Docker 构建镜像，再让 Kubernetes 节点上的容器运行时运行兼容的镜像。

因此，应用依赖 MySQL 和 Redis，并不能推出“必须使用 Docker”。选择 Docker，通常是因为想要统一交付产物、隔离运行环境，或让多个服务更容易接入容器部署平台。

## 怎样判断当前项目是否需要 Docker

| 判断项 | 直接部署 | Docker 部署 |
| --- | --- | --- |
| 简单 Go 项目 | 很适合，二进制文件即可成为交付产物 | 也适合，但要增加镜像与容器管理 |
| 环境隔离 | 可以通过用户、目录和其他工具实现 | 容器提供统一的隔离方式 |
| 多项目部署 | 需要安排进程、配置、端口和依赖 | 可以围绕每个容器安排这些内容 |
| 版本更新与回滚 | 可以实现，需要设计交付流程 | 镜像便于标识和复用版本，仍需部署流程 |
| 资源与维护成本 | 少一层容器工具，简单场景较省事 | 需要维护镜像、运行时和容器配置 |
| 部署到 Kubernetes | 需要先把应用容器化 | 镜像可作为容器工作负载的交付产物 |

如果现在只有一个 Go 服务和一台 Linux 服务器，直接部署是合理的选择。如果开始出现十个服务、多个环境、频繁发布和统一运维需求，容器交付的收益就更容易体现。

Docker 不会自动让 Go 程序更快，也不会凭空增加业务功能。它改变的是应用的打包、交付与管理方式。接下来需要解决的具体问题是：应用变成容器后，MySQL 和 Redis 应该放在哪里，应用又该用什么地址连接它们？这部分在 [Docker Compose 与应用依赖](../docker-compose-app-dependencies/)中展开。

## 对话来源

本文整合自 [Docker Compose 部署依赖服务对话](https://chatgpt.com/share/e/6acb8303-ec2c-83ec-bc0e-6d427286a649) 中关于直接部署、Linux 环境差异、十个服务更新、隔离和多环境交付的连续问答。重复解释合并到相应章节，保留了示例和限制；图按原对话中的关系重绘为 Mermaid。
