---
title: "应用放进 Docker 后，MySQL 和 Redis 应该放在哪里？"
description: "完整理解应用容器的外部依赖、Compose 网络、localhost 的含义、数据库持久化、启动顺序，以及从本地依赖容器到 AWS 托管服务的变化。"
date: 2026-10-11
slug: "docker-compose-app-dependencies"
categories:
    - Documentation
tags:
    - Docker
    - Docker Compose
    - MySQL
    - Redis
toc: true
---

一个 Application 用到了 Redis 和 MySQL，运行它的 Docker 镜像时，是不是还得启动 Redis、MySQL 两个容器？

准确的要求是：**运行应用时，必须让它能够访问可用的 MySQL 和 Redis 服务。** 这些依赖可以运行在 Docker 容器中，也可以安装在其他服务器上，或由 AWS RDS、ElastiCache 等托管服务提供。应用镜像通常只打包应用及其运行文件，不会因为代码调用了数据库，就自动生成一个数据库服务。

本文承接 [为什么 Go 项目还会使用 Docker](../go-docker-deployment-choices/)，继续处理“应用开始容器化后，依赖怎么运行和连接”。后续文章是 [Go 微服务架构与实操](../go-microservices-docker-eks-architecture/)、[EKS 管理流程](../eks-cluster-kubectl-workflow/) 和 [基础设施即代码](../aws-infrastructure-as-code/)。

## 一个应用，三个独立的服务

用商品服务举例，各组件负责的事情不同：

| 组件 | 职责 |
| --- | --- |
| Go Application | 处理商品查询等业务逻辑 |
| MySQL | 保存商品、用户等持久化数据 |
| Redis | 缓存商品信息等数据 |

本地练习时，可以把它们放在同一台 Docker Host 上，分别运行三个容器：

```mermaid
flowchart TB
    subgraph host[Docker Host]
        subgraph network[Docker Network]
            app["Go App<br/>应用容器"]
            mysql["MySQL<br/>数据库容器"]
            redis["Redis<br/>缓存容器"]
            app -->|mysql:3306| mysql
            app -->|redis:6379| redis
        end
        volume["mysql_data<br/>数据库数据卷"]
        mysql --> volume
    end
```

这不是把 Go、MySQL、Redis 全部塞进一个容器。三个服务拥有各自的进程和生命周期，通过网络协作。应用更新时通常只替换应用容器，不需要把数据库跟着重建。

也可以采用下面的关系：

```mermaid
flowchart TB
    app[Docker 中的 Go Application] --> mysql[另一台服务器上的 MySQL 或 AWS RDS]
    app --> redis[另一台服务器上的 Redis 或 AWS ElastiCache]
```

无论采用哪种形式，应用都要获得正确的主机地址、端口、凭证，并具备网络访问条件。“我启动了应用容器”和“依赖已经就绪、能被应用访问”是两个需要分别验证的结果。

## 用 Docker Compose 一起定义和启动服务

当然可以执行三次 `docker run`，分别启动应用、MySQL 和 Redis。但你还需要手动安排网络、环境变量和数据库数据卷。Compose 把这些运行关系放进一个声明式配置文件中。

在应用项目根目录创建 `docker-compose.yml`。同一个目录中还应有用于构建应用的 `Dockerfile`，而应用需要监听 8080 并读取下面的连接配置：

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      MYSQL_HOST: mysql
      REDIS_HOST: redis
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: "123456"
      MYSQL_DATABASE: goods
    volumes:
      - mysql_data:/var/lib/mysql

  redis:
    image: redis:7

volumes:
  mysql_data:
```

这份配置保留了原对话的教学示例。`123456` 是本地演示密码，实际项目应另行管理凭证和数据库用户；它不是部署到生产环境的密码建议。

逐项理解配置：

| 配置 | 含义 |
| --- | --- |
| `services` | 声明要一起管理的服务 |
| `app`、`mysql`、`redis` | Compose 服务名；同一网络中的容器可用这些名称寻址 |
| `build: .` | 从当前目录的构建上下文构建应用镜像 |
| `ports: "8080:8080"` | 把宿主机 8080 映射到应用容器 8080 |
| `environment` | 给对应容器传入环境变量 |
| `depends_on` 短语法 | 描述启动依赖顺序 |
| `image: mysql:8.0` | 使用指定 MySQL 镜像 |
| `MYSQL_ROOT_PASSWORD` | 供 MySQL 镜像初始化时设置 root 密码 |
| `MYSQL_DATABASE: goods` | 供 MySQL 镜像初始化时创建示例数据库 |
| `mysql_data:/var/lib/mysql` | 把 MySQL 数据目录挂到命名卷上 |
| 顶层 `volumes` | 声明 Compose 管理的命名卷 |

然后在这个文件所在目录执行：

```bash
docker compose up -d
```

`docker compose` 读取项目的 Compose 配置，`up` 创建并启动相应服务，`-d` 表示后台运行。首次运行时会按需构建应用镜像、拉取依赖镜像，并创建网络和数据卷。

它不会替你编写应用代码，也不会让程序自动认识 `MYSQL_HOST` 和 `REDIS_HOST`。**环境变量只有被应用读取并用于连接配置，才会产生效果。** 如果代码把地址写死为 `localhost`，仅修改 Compose 文件仍然无法修正连接目标。

这里的 8080 属于单应用依赖示例。系列后面的用户、商品、订单服务使用 8081、8082、8083；套用本配置时，要同时调整应用监听端口和端口映射。

## 为什么容器中的 localhost 连接不到另一个容器

直接在电脑运行 Go 程序，而且 MySQL、Redis 也运行在这台电脑时，配置可能是：

```go
// MySQL
dsn := "root:123456@tcp(localhost:3306)/goods"

// Redis
redisAddr := "localhost:6379"
```

此时程序中的 `localhost` 指向程序所在主机的回环网络。

当 Go 应用放进普通的独立网络容器后，含义发生变化：`localhost` 指向 **Go 应用容器自身**。而 MySQL 和 Redis 在另外两个容器中，应用访问自己的 3306、6379 并不会自动转发到它们。

```mermaid
flowchart TB
    subgraph appcontainer[Go 应用容器]
        app[Go Application]
        loop[localhost：本容器的回环地址]
        app -->|localhost:3306| loop
    end
    mysql[MySQL 容器]
    app -->|mysql:3306：通过 Compose 网络| mysql
```

使用上面的 Compose 配置时，应连接服务名称：

```go
// MySQL
dsn := "root:123456@tcp(mysql:3306)/goods"

// Redis
redisAddr := "redis:6379"
```

`mysql`、`redis` 是 Compose 网络里的服务名，而不是随意给数据库取的业务名称。Compose 默认给项目创建网络，同一网络的服务可以通过名称互相发现。

这些地址主要用于容器之间访问。在宿主机终端运行 `curl` 或数据库客户端时，不能默认认为宿主机也能解析 Compose 内部服务名。

### 容器间通信端口与宿主机映射端口

上面的 MySQL、Redis 没有声明 `ports`，应用仍然可以通过同一网络访问它们。因为内部通信使用容器监听端口，不需要先把数据库端口发布到宿主机。

应用的 `8080:8080` 则用于让宿主机上的浏览器、curl 等访问应用：

```text
宿主机 localhost:8080
          ↓ 端口映射
应用容器 :8080
          ↓ Compose 内部网络
mysql:3306 / redis:6379
```

当依赖换成远程数据库时，就把主机地址改成远程服务器地址或托管服务的 endpoint，并根据其要求配置凭证、网络和 TLS。不会继续使用只存在于本地 Compose 网络中的 `mysql` 服务名。

## depends_on 保证顺序，不等于数据库可用

这是原对话特别指出的限制：短语法 `depends_on` 让 Compose 先启动 MySQL、Redis，再启动 app，但数据库进程开始运行后，可能还在初始化，尚不能接收业务连接。

```mermaid
flowchart TB
    start[启动 MySQL 容器] --> init[数据库进程初始化]
    init --> ready[数据库可以接受连接]
    start --> app[短语法 depends_on 后启动 app]
    app -. 可能早于数据库就绪 .-> init
```

所以“容器 running”和“服务 ready”应当分开理解。Docker 的 [Compose 启动顺序文档](https://docs.docker.com/compose/how-tos/startup-order/)明确区分这两种状态。

需要等待就绪时，可以为依赖配置实际健康检查，再使用长语法条件。例如以下是结构示意，必须与服务上的 `healthcheck` 配套：

```yaml
depends_on:
  mysql:
    condition: service_healthy
  redis:
    condition: service_healthy
```

健康检查应判断当前服务是否满足应用连接需要。应用也需要适当的连接重试与重连，因为数据库不仅可能在启动阶段延迟就绪，还可能在应用运行期间重启或暂时不可达。

Compose 的启动等待解决一部分初始顺序问题，并不能代替应用处理运行期间的依赖故障。

## 数据库容器可以替换，数据需要单独保存

配置中的命名卷把 MySQL 数据放在 `mysql_data` 中。它的作用是让数据的生命周期与某个具体容器分开。

这并不意味着数据库备份已经完成。数据卷仍然需要按照实际部署方式管理，不能把“数据在卷里”理解成“丢失宿主机后数据也一定能恢复”。

原示例没有给 Redis 配持久化卷，它首先表达的是“启动一个缓存服务”。如果业务把 Redis 当作需要保留的数据存储，还要单独选择和配置持久化方式。

## 每个微服务都要各自启动一套 MySQL 和 Redis 吗

不一定。用户服务、商品服务、订单服务可以连接同一个 MySQL 实例、同一个 Redis 实例：

```mermaid
flowchart TB
    user[用户服务] --> mysql[共享 MySQL 实例]
    goods[商品服务] --> mysql
    order[订单服务] --> mysql
    user --> redis[共享 Redis 实例]
    goods --> redis
    order --> redis
```

这个图表示基础设施实例共享，不表示三个服务应该随意操作彼此的数据。实例数量和数据所有权是两个不同问题：同一个 MySQL 实例可以承载多个逻辑数据库，各服务仍应明确自己的数据边界、访问权限和变更责任。

因此，不必为了三个应用立即复制出三套数据库和缓存。也不能因为共用一个实例，就默认所有业务表都属于所有服务。

在 AWS 上，MySQL 可以交给 RDS，Redis 可以交给 ElastiCache。这时应用容器或业务 Pod 只运行 Application，通过网络访问托管数据库和缓存。业务镜像不需要把数据库服务打包进去。

## Dockerfile、Compose、Kubernetes 怎样衔接

| 工具或平台 | 在本例中的职责 |
| --- | --- |
| Dockerfile | 定义如何构建应用镜像 |
| Docker Compose | 定义应用、MySQL、Redis 等服务的运行关系、网络和卷 |
| Kubernetes | 管理容器化工作负载的部署、副本、调度和故障恢复 |
| AWS EKS | 在 AWS 上提供托管 Kubernetes 控制平面 |

```mermaid
flowchart TB
    file[Dockerfile：构建单个应用镜像] --> compose[Compose：本地组合应用与依赖]
    compose --> k8s[Kubernetes：用资源声明管理工作负载]
    k8s --> eks[EKS：在 AWS 运行 Kubernetes 工作负载]
```

这是一条学习路线，不能理解成 Compose 文件会自动转换成完整的 EKS 部署。进入 Kubernetes 后，需要重新明确 Deployment、Service、配置、Secret、存储和外部访问等关系。

这篇要建立的判断标准是：应用依赖的是服务接口。依赖服务位于另一个容器、远程服务器还是云托管平台，影响的是连接地址、运行管理和网络条件。下一篇会把这条关系放进 [Go 商品、订单、用户微服务的整体架构](../go-microservices-docker-eks-architecture/)，再从一个真实可执行的 HTTP 服务开始做本地 Docker 实操。

## 对话来源

本文整合自 [Docker Compose 部署依赖服务对话](https://chatgpt.com/share/e/6acb8303-ec2c-83ec-bc0e-6d427286a649) 中的应用依赖、Compose 配置、localhost、实例共享和托管数据库内容，并与 [Go 微服务部署对话](https://chatgpt.com/share/e/6acb82d7-80dc-83ec-9e6a-8b07e05c20f8) 中的 RDS、ElastiCache 架构衔接。原图关系重绘为 Mermaid；健康检查条件和数据生命周期说明用于展开原对话已指出的边界。
