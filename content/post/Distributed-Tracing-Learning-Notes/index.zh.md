---
title: "Go 链路追踪学习笔记：从商品搜索到订单、商品与库存"
description: "解释 OpenTelemetry、Trace 与上下文传播，参考 mxshop 接通搜索和订单、商品、库存，用真实 RocketMQ/MySQL 验证下单、异步超时关单、库存补偿、消费重试和 outbox 重启传播。"
date: 2026-10-16
slug: "go-distributed-tracing-mxshop"
categories:
    - Documentation
tags:
    - Go
    - OpenTelemetry
    - Jaeger
    - gRPC
    - 微服务
    - 学习笔记
toc: true
---

搜索框提交“苹果”，最后得到 5 件商品，中间已经经过了 HTTP、Web handler、gRPC、商品服务、Elasticsearch 和 MySQL。结果正确时，我们知道功能跑通了；请求变慢或者返回 503 时，只看页面就不知道问题发生在哪一段。

链路追踪把这一次请求中的相关操作连接起来：**用同一个 Trace ID 串起跨服务调用，用有父子关系的 Span 记录每段操作的时间和状态。** 关键在于上下文怎样穿过 HTTP 和 gRPC，而不只是启动一个 Jaeger 页面。

本文记录 2026-10-16 在 `grpctest`、`grpctest_web` 中完成的三批改造。第一批是商品搜索，第 9 节起扩展到订单 Web→订单 RPC→商品/库存 RPC及同步事务回调，第 14 节起继续接异步消费、订单超时和库存补偿。正常 Web/RPC 入口已经有追踪代码，运行验收使用独立本地演示环境；云端没有开启追踪。

## OpenTelemetry 是什么，和 Jaeger 有什么区别

**OpenTelemetry，简称 OTel，是用于生成、采集和导出观测数据的一套开放标准及工具。** 它覆盖 Trace、Metric 和 Log；本项目目前接入的是 Trace，没有顺带启用 OTel 日志和指标。定义见 [OpenTelemetry 官方介绍](https://opentelemetry.io/docs/what-is-opentelemetry/)。

可以从我们项目里的五个角色理解它：

| 角色 | 具体负责什么 |
| --- | --- |
| OTel API | 业务代码通过 `otel.Tracer(...).Start(...)` 开始一段操作 |
| Instrumentation | Gin 中间件和 `otelgrpc` 自动记录 HTTP/RPC 的进出，并传播上下文 |
| SDK | 决定是否采样，管理 Span 生命周期和批处理 |
| Exporter / OTLP | exporter 按 OTLP 协议，把 Span 发到 `4318/v1/traces` |
| Jaeger | 接收追踪，提供查询和调用树展示；本地这次用内存存储 |

所以“接了 OTel”是在应用里具备统一记录和传播追踪的能力；“打开 Jaeger”是在查看已经收集到的数据。本轮应用直接发给 Jaeger，没有另起一个独立 OTel Collector。以后需要多处转发、集中处理时再讨论它。

这也不改变前面学的事务边界：Trace 把订单、商品和库存串成一棵树，**不会把三个服务变成一个数据库事务**。库存扣减的 SQL 事务、订单保存的 SQL 事务和补偿逻辑仍由原业务代码负责。

## 1. 从一次搜索理解 Trace 和 Span

下面这棵树就是本批正常查询产生的结构：

```text
GET /g/v1/store/goods                  goods-web，HTTP server
└─ Goods/GoodsList                    goods-web，gRPC client
   └─ Goods/GoodsList                 goods-srv，gRPC server
      └─ goods.search                goods-srv，业务操作
         ├─ elasticsearch.search     goods-srv，调用 ES
         └─ mysql.goods.read         goods-srv，回读商品资料
```

整个请求是一条 Trace，树里的每个节点是一个 Span。Web 的 gRPC client 和 srv 的 gRPC server 虽然名称相同，但分别代表调用方和接收方的观察。

| 概念 | 这次搜索中的含义 |
| --- | --- |
| Trace | 一次搜索关联起来的全部操作 |
| Trace ID | 整条链共用的标识；本实现为 32 位十六进制字符串 |
| Span | 一段有开始、结束、操作名和状态的工作 |
| Span ID | 单个 Span 的标识，为 16 位十六进制字符串 |
| Parent Span ID | 当前操作由哪一段工作发起，用来连接调用树 |
| Service name | 产生 Span 的进程角色，如 `goods-web`、`goods-srv` |
| Attribute | 描述操作的结构化字段，如路由模板、数据库类型和状态码 |
| Sampling | 决定一条链是否被采集，控制追踪数据量 |

这些概念来自 [OpenTelemetry 的 Trace 模型](https://opentelemetry.io/docs/concepts/signals/traces/)。它们描述执行过程，不是控制业务提交的机制。Span 标红不会触发数据库回滚；此前 ES 写失败时的 MySQL 回滚，仍然由 GORM 事务和错误返回负责。

日志、指标和追踪可以配合使用。日志记录具体事件；指标回答一段时间内错误率、请求量、延迟分布怎样变化；Trace 展开一个具体请求的调用关系。只看一条 Trace，也不能得出系统 P95 或吞吐量。

### 父 Span 的耗时已经包含子 Span

HTTP 请求持续 40 ms，内部 ES 操作 20 ms、SQL 回读 8 ms，并不代表总时间是 68 ms。父 Span 覆盖了子操作的时间；存在并发时，子 Span 之间还可能重叠。

当前搜索先查 ES，再回 MySQL，是顺序执行。`mysql.goods.read` 包括商品查询和分类、品牌的 GORM Preload，没有细分为每条 SQL。分类筛选的预查询目前也没有单独 Span，因此读图时只能在已经埋点的粒度上定位。

## 2. mxshop 做了什么，我们参考了哪里

核对的本地 mxshop 提交为 `2bbe1b3a0eaa59bf26a3a2047769979a0e206c11`。其实现分布在这些位置：

- `mxshop-api/goods-web/middlewares/tracing.go`：Gin 中间件创建 HTTP Span。
- `mxshop-api/order-web/initialize/srv_conn.go`：gRPC 客户端拦截器。
- `mxshop_srvs/order_srv/main.go`：初始化 Jaeger Tracer，添加 gRPC 服务端拦截器。
- `mxshop_srvs/order_srv/handler/order.go`：购物车读取、查商品、查库存、保存等业务子 Span。

可在 [mxshop 固定版本源码](https://github.com/iceymoss/mxshop/tree/2bbe1b3a0eaa59bf26a3a2047769979a0e206c11)中对照。这个分层适合学习：请求入口负责开始追踪，通信层负责跨进程传播，业务代码负责把有意义的步骤展开。

不过，代码里的 `opentracing`、`github.com/uber/jaeger-client-go` 和旧 `otgrpc` 并不是本次新增依赖的选择。Jaeger Go 客户端仓库已明确弃用，并建议迁移到 OpenTelemetry，参见[维护方说明](https://github.com/jaegertracing/jaeger-client-go)。

| 层次 | mxshop 的示例 | 本项目本批实现 |
| --- | --- | --- |
| HTTP 入口 | Gin Trace 中间件 | Gin 中间件，提取 W3C 上下文并写回请求 Context |
| gRPC 调用 | OpenTracing client/server interceptor | `otelgrpc` 的 client/server stats handler |
| 业务分段 | 手动开始、结束 Span | `goods.search`、ES 和 MySQL 依赖 Span |
| 数据上报 | 旧 Jaeger Reporter/Agent | OTLP/HTTP，发送到 Jaeger 的 4318 |
| 初始化时机 | 被核对的 Web 中间件在每次请求内创建 Tracer | 每个进程启动时初始化一次，正常退出时 Flush |

Jaeger 继续负责收集、查询和展示，OpenTelemetry SDK 负责在应用进程内生成和导出 Span。[Jaeger 官方入门文档](https://www.jaegertracing.io/docs/2.22/getting-started/)也推荐使用 OpenTelemetry SDK。

### 固定版本与兼容范围

| 组件 | 本次使用版本 |
| --- | --- |
| Jaeger | 2.22.0，容器镜像固定 digest |
| OTel API / SDK / OTLP exporter | 1.34.0 |
| otelgrpc | 0.59.0 |
| RPC 仓库 gRPC | 1.71.0 |
| Web 仓库 gRPC | 由 1.67.3 升至 OTLP 依赖需要的 1.69.4 |
| 本地 Go | 1.25.6 |

RPC 仓库原有 OTel API 为 1.34.0，本次按该版本配套 SDK 和 instrumentation，避免为这一批学习整体升级无关依赖。它是本次构建和测试通过的固定组合，不表示最新 SDK。Web 的 gRPC 小版本变化也经过原有回归检查。

## 3. 一条链怎样跨过 HTTP 和 gRPC

Go 的 `context.Context` 同时可以携带请求取消、截止时间和当前 Span。这里复用的是已有业务 Context，不把 Gin Context 强转为 Jaeger SDK 的私有 Span 类型。

Web 中间件的核心过程是：

```go
ctx := otel.GetTextMapPropagator().Extract(
    c.Request.Context(),
    propagation.HeaderCarrier(c.Request.Header),
)
ctx, span := otel.Tracer("mxshop/http").Start(ctx, "GET /g/v1/store/goods")
defer span.End()
c.Request = c.Request.WithContext(ctx)
c.Next()
```

上面是简化后的机制示意，实际代码使用路由模板、Server kind、状态属性和错误标记。已有 StoreList handler 通过 `c.Request.Context()` 派生 5 秒超时，因此这个父 Span 会继续进入 RPC 调用。

HTTP 请求如果带有合法的 `traceparent`，就延续上游 Trace；没有则新建。格式可以这样理解：

```text
00-11111111111111111111111111111111-2222222222222222-01
版本            Trace ID                父 Span ID    采样标记
```

`traceparent` 只是传递追踪身份，不是认证凭据。格式及传播方式见 [OpenTelemetry Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)。

gRPC 两端的配置分别是：

```go
// Web 作为调用方
conn, err := grpc.NewClient(target,
    grpc.WithTransportCredentials(insecure.NewCredentials()),
    grpc.WithStatsHandler(otelgrpc.NewClientHandler()),
)

// 商品服务作为接收方
server := grpc.NewServer(
    grpc.StatsHandler(otelgrpc.NewServerHandler()),
)
```

客户端 handler 从传入 Context 中读取父 Span，经 gRPC metadata 发送给服务端；服务端 handler 提取后创建接收 Span。这里使用项目已有本地明文 gRPC 连接方式，追踪功能没有改变原连接的认证设计。[otelgrpc API](https://pkg.go.dev/go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc@v0.59.0)提供这些标准接入点。

如果在调用前换成 `context.Background()`，就会失去原请求里的 Span、取消和截止时间。即使两边都能上报数据，也可能变成两条互不关联的链。这也是“两个服务都出现在 Jaeger 下拉框”不能作为链路打通证据的原因。

## 4. 商品服务里记录哪些步骤

本次改造的主要文件如下，路径分别相对于 RPC 或 Web 仓库：

| 文件 | 职责 |
| --- | --- |
| 两仓 `internal/tracing/tracing.go` | 进程级 SDK、OTLP 导出、采样、退出 Flush |
| Web `internal/tracing/http.go` | HTTP Span、Context 提取、`X-Trace-ID` 响应头 |
| Web `goods-web/srv_conn/srv_conn.go` | 商品 RPC 客户端埋点 |
| RPC `goods_srv/main.go` | 商品 RPC 服务端埋点 |
| RPC `goods_srv/handler/goods_search.go` | 搜索业务、ES I/O、MySQL 回读 Span |
| 两仓 `cmd/goods-es-demo/main.go` | 本地演示沿用同一追踪代码 |
| RPC `labs/tracing/compose.yaml` | Jaeger 与追踪演示 RPC |
| RPC `labs/tracing/verify.py` | 查询真实接口与 Jaeger，校验 Trace |

本批源码对应 RPC 提交 `d474e04`、Web 提交 `f3779b1`，可直接对照 [RPC 搜索埋点](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/d474e04/goods_srv/handler/goods_search.go)、[SDK 初始化](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/d474e04/internal/tracing/tracing.go)和 [Web HTTP 中间件](https://github.com/qqawer/grpctest_web/blob/f3779b1/internal/tracing/http.go)。

ES、MySQL 两段 Span 都由商品服务发出。它们测量的是客户端观察到的调用耗时；本轮没有给 ES/MySQL 服务器安装追踪代理，因此 Jaeger 不会凭空出现第三、第四个 service。

ES 请求读取响应体后结束 `elasticsearch.search`，随后解析候选 ID；有候选才执行 `mysql.goods.read`。外层 `goods.search` 包含完整搜索过程。这样可以直接观察到“没有匹配商品时不回 MySQL”的执行分支。

错误通过 Span status 标记。手动依赖 Span 使用固定的 `operation failed` 描述，原始错误仍由现有业务错误处理接管；没有把包含查询内容的原始错误串直接写入追踪属性。

### 为什么没有把关键词放进 Span 名称

实际 HTTP Span 名称为 `GET /g/v1/store/goods`，详情路由使用 `/g/v1/store/goods/:id` 模板。关键词、token、请求正文、原始 SQL、DSN 都不作为 Span 属性。

这样既避免把输入内容带进追踪，也让大量不同商品详情归到同一操作名。测试请求特意携带专用关键词标记和伪造 Authorization，校验导出的 Span 中没有这些输入。这里说明的是本次追踪数据，不能推断整个项目的所有日志都经过同样检查。

## 5. 本地启动与实际操作

以下假定之前的 ES/MySQL 本地学习环境已经准备，商品库为 `es_store_demo`，ES 索引为 `grpctest-goods-store-demo-ik`。环境文件和商品数据沿用之前的实验，不需要从云端导出业务数据。

### 第一个终端：启动 Jaeger 与商品 RPC

进入 `grpctest` 仓库根目录，构建当前 Mac ARM64 对应的容器二进制：

```sh
mkdir -p .local/tracing
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -mod=readonly \
  -o .local/tracing/goods-rpc ./cmd/goods-es-demo

docker compose -f labs/tracing/compose.yaml up -d --no-build jaeger
```

首次从旧 ES 演示切换时，先停掉旧同名 RPC 容器并改名保存：

```sh
docker stop grpctest-es-store-goods-rpc
docker rename grpctest-es-store-goods-rpc grpctest-es-store-goods-rpc-before-tracing
```

本次改造已经完成该切换，当前环境重复使用时跳过这两条。随后执行：

```sh
docker compose -f labs/tracing/compose.yaml --profile demo up -d --no-build goods-rpc
```

RPC 容器访问 `http://jaeger:4318/v1/traces`；宿主机 Web 进程访问 `http://127.0.0.1:4318/v1/traces`。容器内的 localhost 指自身，不能照抄宿主机地址。

Jaeger UI 为 <http://127.0.0.1:16686>。Compose 仅绑定本机 16686 和 4318，Jaeger 512 MiB 上限；使用内存存储，重启或重建后历史 Trace 会丢失。保存到本地的验证 JSON 则继续存在。Jaeger 没有复用商品 ES 来保存 Trace。

### 第二个终端：启动商品 Web

进入 `grpctest_web` 仓库根目录。先确认旧演示 Web 已停止，释放 18022，再运行：

```sh
mkdir -p .local/tracing
CGO_ENABLED=0 go build -mod=readonly -o .local/tracing/goods-web ./cmd/goods-es-demo

OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://127.0.0.1:4318/v1/traces \
OTEL_TRACES_SAMPLER_ARG=1 .local/tracing/goods-web
```

本次工作结束时 Web 已在后台运行，PID 记录在 Web 仓库 `.local/tracing/goods-web.pid`，日志在 `.local/tracing/goods-web.log`。重启前先核对 PID 对应的命令，不使用历史 PID 猜测进程。

前端仍使用 <http://127.0.0.1:3002/#/goods>，继续代理到 18022。搜索框不需要知道 Jaeger 地址；本批 Trace 从 Web 入口开始，没有给浏览器 JavaScript 加 SDK。

### 第三步：发一个请求，按 Trace ID 找到它

```sh
curl -i 'http://127.0.0.1:18022/g/v1/store/goods?q=%E8%8B%B9%E6%9E%9C'
```

响应头中有 `X-Trace-ID`。打开 Jaeger，可以按该 ID 查找，也可以选择 `goods-web`，点击 Find Traces，再打开本次搜索。

CLI 的完整验证在 RPC 根目录运行：

```sh
python3 labs/tracing/verify.py success
python3 labs/tracing/verify.py empty
```

脚本检查 HTTP 状态、商品数量、同一 Trace ID、两个 service、每一级 Parent Span ID、错误标记和输入排除，保存 JSON 并打印可打开的 Jaeger 链接。Jaeger 2.22 使用 `/api/v3/traces/{id}` 查询 OTLP JSON，不能直接照搬旧 `/api/traces` 的响应格式。

再执行下面一条可以测试上游上下文传播：

```sh
python3 labs/tracing/verify.py success --propagate
```

该模式发送一个模拟的 `traceparent`，断言 HTTP 与 RPC 延续这个 ID。模拟的外部父 Span 自身没有上报，所以界面可能提示缺少外部父节点；正常模式由 HTTP 创建完整的根链。

## 6. 本次真正观察到了什么

### 正常查询：6 个 Span

搜索“苹果”返回 HTTP 200 和 5 件商品。验证样本的 Trace ID 为 `5977d81e6c8693902c42280fd1c9800a`，同一条链包含前面的 6 个 Span，父子关系逐项一致。

| Span | 本次样本耗时 |
| --- | ---: |
| HTTP 入口 | 38.602 ms |
| Web gRPC client | 38.383 ms |
| srv gRPC server | 34.597 ms |
| 商品搜索 | 33.995 ms |
| ES I/O | 24.378 ms |
| MySQL 商品回读及 Preload | 8.872 ms |

数据来自本机小样例的一次请求，只用于练习读图，不是性能基准。client/server 差值还包含调度、序列化、网络等因素，不能直接认定全部是网络耗时。

这条链在同一次 Jaeger 进程运行中可通过[本地样本链接](http://127.0.0.1:16686/trace/5977d81e6c8693902c42280fd1c9800a)打开；如果内存历史已清空，重跑脚本生成新 ID。

### 空结果：5 个正常 Span

搜索“火星探测器”返回 HTTP 200 和 0 件商品。这里只有 HTTP、RPC 两端、搜索业务、ES 五段，缺少 `mysql.goods.read`，全部没有 Error 状态。

这是预期的业务分支：ES 没有候选 ID，代码直接返回空列表；查询流程不需要回读 MySQL。空结果与依赖故障在追踪里可以明确区分。

### 停止 ES：错误从依赖传到入口

本次实际执行 `docker stop grpctest-es-lab-es-1`，再发起同一个搜索请求。HTTP 返回 503，追踪中 ES、商品搜索、gRPC 两端和 HTTP 共 5 个 Span 均标记 Error，MySQL 回读没有执行。

故障 Trace ID 为 `ea57418a8dea447e8b09f2b5c8a0cff1`。读图时应先找最深的失败步骤，这次是 `elasticsearch.search`；上层的红色只是错误沿调用链返回的结果。

如果自己重跑，故障期间执行：

```sh
python3 labs/tracing/verify.py failure
```

验证结束后恢复并等待 ES 健康：

```sh
docker start grpctest-es-lab-es-1
docker compose -f labs/elasticsearch/compose.yaml start --wait --wait-timeout 120 es
```

本次故障操作在脚本的 finally 中恢复 ES，随后已验证搜索正常。Trace 帮助解释错误位置，实际返回 503 的行为仍由原有业务错误映射决定。

### 暂停 Jaeger：搜索仍然成功

另一个实验暂停了 Jaeger 容器，持续超过 2 秒的导出超时。在此期间搜索仍返回 HTTP 200、5 件商品，后台日志出现 `traces export ... context deadline exceeded`。恢复采集端后，新请求继续进入 Jaeger。

这证明了这次配置下，追踪上报失败没有中断搜索响应。它不证明高流量下没有任何额外 CPU、内存或延迟开销。

实现使用有界批处理队列，导出超时为 2 秒，导出失败不重试，队列满时也可能丢追踪。正常退出最多给 5 秒 Flush。这些取舍适合本轮本地学习，不构成持久遥测系统；关闭采集服务期间也不能保证保留全部 Span。

## 7. 采样、关闭与常见排查顺序

没有显式 `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`，或者进程启动时设置 `OTEL_SDK_DISABLED=true`，本实现不创建导出 SDK，业务继续运行。启用后默认根采样率 0.1；本地设置 `OTEL_TRACES_SAMPLER_ARG=1` 方便每次练习都能看到数据。

采样采用 ParentBased：有父级时沿用父级的决定。即使本地根采样率设为 1，如果上游传入的是未采样的父级，本次链仍可能不导出。采样控制数据量，不会减少业务请求数量。[采样概念](https://opentelemetry.io/docs/concepts/sampling/)

遇到“没有 Trace”，可以按下面的顺序检查：

1. HTTP 响应是否有 `X-Trace-ID`，进程是否已用新二进制和显式端点重启。
2. Web 和 RPC 是否都配置导出端点，宿主机与容器地址是否正确。
3. 采样标记是否允许采集，是否已经等待批处理导出。
4. gRPC 两端是否安装 stats handler，handler 是否继续传递请求 Context。
5. Jaeger 时间范围是否覆盖请求，内存数据是否因重启清空。

端点和采样环境变量由本项目的 `internal/tracing.Init` 明确处理，不表示自动支持 OTel 规范中的所有配置变量。变更进程环境需要重启，不是修改终端变量后就会影响已经运行的服务。

## 8. 本批验证范围和后续改造

两仓 `bash ci/check.sh` 通过。新增测试在内存 gRPC 服务上验证了 HTTP→client→server 的真实父子传播；OTLP 测试使用本地接收器，验证服务名、错误状态、正常退出 Flush 和采样参数校验。实际运行验证又检查了 Jaeger 收到的数据。

原 40 条实验、420 条历史快照、旧 16 条 SmartCN 对照和当前 16 条 IK 商品的全部文档 ID、业务字段，均与改造前逐项一致。验证记录保存在 RPC 的 `.local/tracing/`；测试没有创建或修改业务商品。

第一批到这里完成商品搜索。当时订单 handler 的旧 OpenTracing 代码、真实库存与 MQ 均未迁移。下面记录随后完成的第二批：保留同样的 HTTP/gRPC 传播方法，进入真实订单、商品和库存调用，并补齐同步事务回调的断点。

## 9. 第二批：为什么下单链路还会断

用户提交订单时，订单服务需要查商品当前价格，再向库存服务申请扣减。我们的现有流程还经过 RocketMQ 事务消息：先保存下单意图及商品快照，发送事务半消息，生产者执行本地事务回调，在回调里扣库存、保存订单，最后根据结果决定事务消息状态。

这里有两处必须分别处理：一处是订单服务作为调用方，继续传播上下文给商品、库存 RPC；另一处是事务生产者切入回调后，能不能找到原请求的 Trace。

mxshop 在固定提交 `2bbe1b3a...` 中示范了订单 Web 客户端、订单 RPC 服务端和订单业务子 Span。核对其 `mxshop_srvs/order_srv/initialize/srv_conn.go` 时，该文件的商品/库存连接没有安装追踪客户端拦截器。因此本次参考其分层，但还需要给我们的下游调用补 `otelgrpc.NewClientHandler()`，才能连上后续服务。

现有共享 `TransactionListener` 会创建新的 `OrderListener{}`，而该回调缺省使用 `context.Background()`。这原本是为了执行独立、有期限的事务工作，但 Background 不带请求的 Span。即使库存服务安装了追踪，调用树也会从这里断开。

### 消息传身份，回调保留独立期限

发送消息前，从当前 Context 把 W3C 追踪信息注入消息属性：

```go
mqCtx, mqSpan := otel.Tracer("grpctest/order").Start(
    ctx, "rocketmq.order.prepare",
    trace.WithSpanKind(trace.SpanKindProducer),
)
tracing.InjectMessage(mqCtx, msg)
_, sendErr := global.MQTransactions.SendMessageInTransaction(mqCtx, msg)
tracing.End(mqSpan, sendErr)
```

共享事务监听器恢复上下文：

```go
ctx := tracing.MessageContext(context.Background(), msg)
return (&OrderListener{Ctx: ctx}).ExecuteLocalTransaction(msg)
```

这两段对应当前实现。`InjectMessage` 通过 MapCarrier 写入 `traceparent` / `tracestate`，没有把 JWT、姓名、地址或订单正文作为追踪属性；回调内再创建 `order.transaction` Span，继续传给 Inventory/Sell。

**消息恢复的是追踪身份，没有继承 HTTP Context 的取消状态。** 回调仍使用原来独立的 15 秒期限；否则用户关闭页面，就可能影响正在进行的库存和订单事务。新增单测专门取消原请求，然后确认从消息恢复出的 Context 仍有效，Trace ID 和父 Span ID 仍一致。传播机制依据 [OTel Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)。

本次记录的是事务生产者的同步本地回调，消息异步投递后由消费者执行的过程尚未纳入这条验收。

本批代码已提交到两仓学习分支：RPC `33438c3`、Web `8a5dde9`。可对照 [事务消息上下文恢复](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/33438c3/internal/tracing/message.go)、[订单创建调用](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/33438c3/order_srv/handler/creation.go)及 [Web 实验入口](https://github.com/qqawer/grpctest_web/blob/8a5dde9/cmd/order-trace-demo/main.go)。

## 10. 改完后，在 Jaeger 看到什么

正常下单得到下面这棵树，共 14 个 Span、4 个 service：

```text
POST /trace-demo/orders                         order-web
└─ Order/CreateOrder client                     order-web
   └─ Order/CreateOrder server                  order-srv
      └─ order.create
         ├─ order.prepare
         │  └─ Goods/BatchGetGoods client
         │     └─ Goods/BatchGetGoods server    goods-srv
         │        └─ mysql.goods.batch_read
         └─ rocketmq.order.prepare              order-srv
            └─ order.transaction
               └─ Inventory/Sell client
                  └─ Inventory/Sell server     inventory-srv
                     └─ inventory.sell
                        └─ mysql.inventory.reserve
```

`order.prepare` 包含已有的幂等请求检查、购物车读取和商品快照准备。查商品通过 MySQL 的 BatchGetGoods，不经过 ES：下单需要当前商品资料，搜索索引承担检索职责。`mysql.inventory.reserve` 包住真实库存 SQL 事务，包括幂等流水、条件扣库存和事务提交/回滚。

`rocketmq.order.prepare` 覆盖发送以及同步本地回调，不能把它整个耗时都解释为 broker 网络耗时。订单库保存、订单明细、购物车软删除和 outbox 写入包含在 `order.transaction` 内，目前没有逐条 SQL Span。SQL Span 仍由应用发出，MySQL 和 broker 本身没有发出服务端 Span。

正常生产入口新增订单 Web 的初始化和 HTTP 中间件、订单/库存 RPC 的服务端 stats handler；Web 和订单服务的出站 RPC 安装客户端 stats handler。商品→库存的既有连接也配置了传播，但这次下单样本实际走的是订单→库存，不把未执行的创建商品分支算进验收结果。

## 11. 本地实际操作：隔离数据，调用真实服务

本次用两个新 SQL 库 `trace_orders_demo`、`trace_inventory_demo`，真实 MySQL、真实本地 RocketMQ 和现有商品服务。三个合成用户分别购买商品 1 的 2 件、101 件、1 件，初始库存 100，单价 44.90 元。这样可以验证成功、库存不足和故障恢复，同时保留原商品库及 ES 数据。

| 入口或组件 | 地址 / 角色 |
| --- | --- |
| 订单演示 Web | `127.0.0.1:18023`，真实下单 handler 和 JWT 中间件 |
| 订单 RPC | 宿主机 `127.0.0.1:15054`，容器内部 50054 |
| 库存 RPC | 宿主机 `127.0.0.1:15053`，容器内部 50053 |
| 商品 RPC | 继续使用本地合成商品服务 15052 |
| RocketMQ | 独立 NameServer、broker，仅实验 Docker 网络可访问 |
| Jaeger | 继续使用 `127.0.0.1:16686` |

三个 demo 入口分别运行在独立进程，避免项目复制的 protobuf 描述符在同一 Go 进程注册冲突。订单、商品、库存 handler 都是真实代码；Web 启动时签发一小时的合成用户 JWT，保存在权限 0600 的本地 token 文件。这里没有验证用户注册/登录全流程，也未把 3002 商城结算页切到这套实验订单库。

### 按顺序启动

先确保第 5 节的 Jaeger、MySQL、商品 RPC 和实验网络运行。RPC 根目录构建两个新增运行器，并用当前源码重建商品运行器：

```sh
mkdir -p .local/tracing/orders
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -mod=readonly -o .local/tracing/orders/order-rpc ./cmd/order-trace-demo
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -mod=readonly -o .local/tracing/orders/inventory-rpc ./cmd/inventory-trace-demo
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -mod=readonly -o .local/tracing/goods-rpc ./cmd/goods-es-demo
docker compose -f labs/tracing/compose.yaml --profile demo up -d --no-build --force-recreate goods-rpc
```

创建实验库，再启动 broker，等就绪后建两个真实主题：

```sh
docker exec grpctest-es-lab-mysql-1 mysql -uroot -e 'CREATE DATABASE IF NOT EXISTS trace_orders_demo CHARACTER SET utf8mb4; CREATE DATABASE IF NOT EXISTS trace_inventory_demo CHARACTER SET utf8mb4;'
docker compose -f labs/tracing/orders.compose.yaml up -d namesrv broker
```

确认 broker 和 NameServer 日志显示启动成功后：

```sh
for topic in order-reback order_timeout; do
  docker exec -e 'JAVA_OPT_EXT=-Xms64m -Xmx128m' grpctest-tracing-orders-broker-1 \
    sh mqadmin updateTopic -n trace-namesrv:9876 -b trace-broker:10911 -t "$topic" -r 4 -w 4
done
docker compose -f labs/tracing/orders.compose.yaml up -d inventory order
docker compose -f labs/tracing/orders.compose.yaml logs --tail 20 inventory order
```

两个服务输出 ready 后，在 Web 根目录启动 Web：

```sh
CGO_ENABLED=0 go build -mod=readonly -o .local/tracing/order-web ./cmd/order-trace-demo
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://127.0.0.1:4318/v1/traces \
OTEL_TRACES_SAMPLER_ARG=1 .local/tracing/order-web
```

当前环境已启动。重启前先核对占用 18023 的进程并停止旧实例，避免新实例覆盖 token 文件；一小时 token 过期后重启 Web。库存及购物车只在首次建库时初始化，重启不会把库存重置为 100，也不会给已成功用户重建购物车。

### 发起一次带幂等键的下单

在 Web 根目录执行下面 Python。JWT 读取到请求头中，不输出它：

```python
import json, urllib.request, urllib.error
from pathlib import Path
case, key = 'success', 'trace-order-success-20261016'
tokens = json.loads(Path('.local/tracing/order-tokens.json').read_text())
req = urllib.request.Request('http://127.0.0.1:18023/trace-demo/orders',
    data=json.dumps({'name': 'trace-only-name', 'address': 'trace-only-address',
                     'mobile': '13800000000', 'post': 'trace-only'}).encode(),
    headers={'Content-Type': 'application/json', 'Authorization': 'Bearer ' + tokens[case],
             'Idempotency-Key': key})
try:
    response = urllib.request.urlopen(req, timeout=30)
except urllib.error.HTTPError as error:
    response = error
print(response.status, response.headers.get('X-Trace-ID'), json.load(response))
```

第一次创建返回 200、`WAIT_BUYER_PAY`、`total_cents: 8980`。复制 `X-Trace-ID` 到 Jaeger，或者在 RPC 根目录检查父子关系：

```sh
python3 labs/tracing/verify_order.py success TRACE_ID
```

当前环境已完成第一次下单，重复运行该请求会复用订单，应该使用 `replay` 校验，而不是要求再次出现 14 段。这个只读脚本也支持 `stock-shortage`、`goods-unavailable`、`recovered`，逐级检查父 Span、service 集合、错误状态和输入排除。

## 12. 五个场景的实际结果及读图方法

| 场景 | 实际 HTTP / 业务结果 | 数据核对 | Span 数 |
| --- | --- | --- | ---: |
| 正常买 2 件 | 200，WAIT_BUYER_PAY，8980 分 | 一个订单、一次扣减，库存 100→98 | 14 |
| 同用户、同幂等键、同正文重试 | 200，同一个订单 ID 和订单号 | 订单和扣减次数不变，库存仍 98 | 5 |
| 买 101 件，库存不足 | 409，CREATE_CANCELLED | 没有成功订单、没有扣减流水，库存仍 98 | 14 |
| 停商品服务后买 1 件 | 504，服务请求超时 | 未保存该用户订单意图，未调用库存，库存仍 98 | 6 |
| 恢复商品服务，同请求重试 | 200，WAIT_BUYER_PAY，4490 分 | 第二个订单、第二次扣减，库存 98→97 | 14 |

正常链 [cf161a0b9c5dec87d65e06c60d1684a0](http://127.0.0.1:16686/trace/cf161a0b9c5dec87d65e06c60d1684a0) 的 14 段父子关系全部核对通过，包括 `rocketmq.order.prepare`→`order.transaction`→库存 RPC。它直接证明回调延续了原请求 Trace，而不是恰巧在多个 service 列表中都能找到数据。

### 为什么重复提交只有 5 段

幂等请求先命中已经保存的订单决策，直接返回原订单。它不再查商品、发事务消息或扣库存。因此 Trace 只剩 HTTP、订单 RPC 两端、`order.create`、`order.prepare`。这比“所有请求都强行显示同样多 Span”更能说明真实业务分支。

重复 Trace 为 `5ffed1764416b0923b3f389415d6dd45`；原订单始终为 ID 1，库存始终 98。当前环境再次重复已完成请求，仍应看到这一分支。

### 为什么库存不足不是整条链都红

库存不足 Trace 为 `ca9f8f3b1b9f92bd644a50be354dff11`。最深的 `mysql.inventory.reserve` 标 Error，`inventory.sell`、订单侧库存 RPC client 和 `order.transaction` 也标 Error，共四段。

但 otelgrpc 0.59.0 的服务端映射不会把 ResourceExhausted 标为 Span Error。该逻辑可查 [otelgrpc 固定版本源码](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/instrumentation/google.golang.org/grpc/otelgrpc/v0.59.0/instrumentation/google.golang.org/grpc/otelgrpc/interceptor.go)。服务端 Span 仍携带 gRPC 状态属性，不能仅凭颜色认定调用正常。

订单服务随后正常返回“创建已取消”的业务结果，订单 RPC 本身 OK；Web 将该结果映射为 HTTP 409，当前 HTTP 中间件只对 5xx 标 Error。因此，业务状态、RPC 状态、Span 状态有各自语义，读图时要一起看。

库存事务回滚后没有扣减流水，订单库意图状态为 Cancelled（2），也没有生成该用户的订单。这里验证的是原有事务与幂等语义，标红本身不负责回滚。

### 商品服务断开，实际是等待到 504

本次停止 `grpctest-es-store-goods-rpc`，在 finally 中启动恢复。故障 Trace 为 `3816da1fd973a63aa8e358dd3c02a9f0`，只有 HTTP、订单 RPC 两端、两个订单业务 Span 和商品 RPC client；这六段均标 Error，没有商品服务 server、没有任何库存 Span。

现有连接策略在断开后等待，直到原请求期限返回超时，所以这次实际 HTTP 是 504。不能预设“停服务一定立即 503”。故障时查询 SQL，60103 用户没有下单意图和成功订单，购物车仍在。

商品恢复且搜索接口返回 200/5 件商品后，用原 key 再次请求成功；恢复 Trace 为 `9ed44a2fc97b50dc761639c28ba44bbe`，重新出现完整 14 段。扣库存只发生一次，最终库存 97。

### 同时查数据，避免只看图得结论

SQL 验证记录在 RPC `.local/tracing/orders/database-after.tsv`。可只读重查：

```sh
docker exec grpctest-es-lab-mysql-1 mysql -uroot -e '
SELECT id,user,status,total_cents FROM trace_orders_demo.orderinfo;
SELECT user_id,request_key,state FROM trace_orders_demo.order_transaction;
SELECT goods,stocks,version FROM trace_inventory_demo.inventory;
SELECT order_sn,status,detail FROM trace_inventory_demo.stockselldetail;
SELECT order_sn,topic,published FROM trace_orders_demo.order_event;
SELECT user,goods,nums FROM trace_orders_demo.shoppingcart WHERE deleted_at IS NULL;'
```

最终有两个成功订单、两条库存扣减流水、库存 97/version 2；库存不足用户的购物车仍保留。两仓完整 `bash ci/check.sh` 通过，含 race 回归；三个新增 demo 入口构建通过，五条真实链的只读父子关系和状态校验通过。

原有 40 条小实验、420 条历史快照、旧 16 条 SmartCN 对照和当前 16 条 IK 商品，全部文档 ID、业务字段仍与第一批基线一致；原搜索接口的追踪及 5 件商品结果也再次验证成功。

## 13. 第二批的验收边界

本轮已打通订单 Web、订单 RPC、商品 RPC、库存 RPC，以及事务生产者执行本地事务回调时的上下文。验证使用真实本地 broker、真实 RPC 和真实 SQL；正常入口的追踪代码也已接好，云端没有开启。

演示尚未启动超时/补偿消费者和恢复 worker。两个成功订单的 `order_timeout` outbox 已发送；库存不足留下的 `order-reback` outbox 仍未发送，保留用于观察，不能据此宣称异步补偿已完成。实验 broker 重建也可能丢消息，本轮没有建立持久消息恢复保证。

这是第二批结束时的状态。下面继续记录实际完成的第三批：HTTP 结束后的消息消费、超时关单及库存补偿。前面的 Span 数、订单和库存状态均是当时快照；启用异步消费者后，旧的合成订单也会自然到期关闭。


## 14. 第三批：HTTP 已返回，为什么 Trace 还在变长

一次新的实验下单，HTTP 大约 **319.240 ms** 就返回 200。约 **30.078 秒之后**，订单服务才收到延迟消息，把未支付订单关闭，再通知库存服务归还两件商品。这些后续工作仍属于同一个 Trace。

Jaeger 里的树可以继续增加节点，但 HTTP Span 早已结束。**Trace 跨越的时间不等于用户等待响应的时间。** 这次处理无需把 HTTP 连接保持30秒，也不需要让消费者持有已经过期的 HTTP Context。

新增部分是下面这条路径：

```text
order.transaction
└─ rocketmq.send order_timeout          Producer
   └─ order_timeout process             Consumer，约30秒后执行
      └─ order.close
         └─ rocketmq.send order-reback   Producer
            └─ order-reback process      Consumer，inventory-srv
               └─ inventory.reback
                  └─ mysql.inventory.release
```

正常首次完成为21个 Span、4个 service。异步消费前同步部分已有15段：第二批的14段核心，加上新增的 outbox 发送 Span。库存消费者直接调用本进程内的 Reback 方法，所以这里没有再增加一对 gRPC Span；broker 本身也没有安装 SDK。

这条正常链的 ID 是 [b7a48e1803406df6b4785df70eebfd73](http://127.0.0.1:16686/trace/b7a48e1803406df6b4785df70eebfd73)。后面又向它发送了重复消息，目前已增加到29段；21段的首次完成证据另存为本地 JSON。

## 15. 参考 mxshop，需要补的两处传播

mxshop 的订单 main 订阅 `order_timeout`，交给 TimeOutReback；库存 main 订阅 `order-reback`，交给 AutoReback。订单超时后发返库消息，库存依据原扣减明细归还数量。可对照 [mxshop 固定版本订单处理](https://github.com/iceymoss/mxshop/blob/2bbe1b3a0eaa59bf26a3a2047769979a0e206c11/mxshop_srvs/order_srv/handler/order.go)和[库存处理](https://github.com/iceymoss/mxshop/blob/2bbe1b3a0eaa59bf26a3a2047769979a0e206c11/mxshop_srvs/inventory_srv/handler/inventory.go)。

被核对的这两处 handler 没有从消息提取 Trace Context，超时 handler 发返库消息还使用 Background。我们的项目已经有自己的持久化订单决策、outbox 和库存幂等处理，因此沿用这条业务路径，补追踪传播，不覆盖原有可靠性逻辑。

本批源码对应 RPC `ae8aa29`、Web `0a2526f`，可对照 [逐消息追踪](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/ae8aa29/internal/tracing/message.go)、[outbox持久化与发送](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/ae8aa29/order_srv/handler/transaction.go)及[完整复现实验](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/ae8aa29/labs/tracing/ASYNC.md)。

### 消费时逐条提取，不能把整批消息当成一个父级

发送方把 `traceparent` 写入消息属性；消费方从消息恢复追踪身份，再开始 Consumer Span。本次公共 ProcessMessage 的核心顺序是：

```go
ctx = tracing.MessageContext(ctx, &msg.Message)
ctx, span := otel.Tracer("grpctest/messaging").Start(
    ctx, "order_timeout process",
    trace.WithSpanKind(trace.SpanKindConsumer),
)
// 使用 ctx 执行关单等业务，按处理结果结束 Span。
```

上面是机制示意，实际 helper 接收固定 topic、记录重消费次数，并把错误状态写成固定描述。TimeOutReback 和 AutoReback 各自在消息循环内使用它。一个回调即使拿到多条消息，每条也有自己的 Trace 身份，不能拿第一条消息的 Context 覆盖整个批次。

本轮选择“单条消息的上下文作为消费 Span 父级”，这是 [OTel 消息追踪规范](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/)允许的单消息关联方式。这里没有实现把多条消息合成一个处理 Span 的聚合模型。

提取上下文仍以 MQ runtime 的 Context 为基础，保留其停机取消信号，再使用原有10秒关单、5秒返库期限。消费者不会继承已经结束的 HTTP 请求。新增单测用两个不同 Trace ID 的消息验证逐消息关联，并验证运行时取消不会被丢掉。

### outbox 必须保存追踪身份，进程重启后才找得回来

如果只在内存中注入消息属性，正常发送可以关联；但发送失败后由后台 dispatcher 重试，原请求 Context 已不存在，链又会断开。

因此增加 `order_event.trace_context`，类型为 nullable JSON。在业务事务创建 outbox 时保存当前 W3C 传播字段，发送事件时读取它、创建 Producer Span，再把发送 Span 的上下文注入消息：

```text
业务事务：订单变化 + outbox正文 + trace_context 一起保存
后台重发：读出事件 → 恢复上下文 → 创建发送Span → 注入消息 → SendSync
消费者：提取消息上下文 → 创建消费Span → 执行业务
```

当前传播器只启用了 W3C TraceContext，保存的字段是 `traceparent` / `tracestate`。JWT、收货人、地址及 HTTP 请求正文不作为追踪元数据保存。已经存在的同一 outbox 事件发生唯一键冲突时，不覆盖第一次创建的追踪身份。

SQL迁移为 `deploy/mysql/migrations/0010_order_event_trace_context.sql`。**部署新代码前必须按既有流程新增列；关闭导出也不能跳过模型所需的列。** 本地演示运行器已对隔离库新增，生产入口不会自动迁移，云端未执行这次迁移。

历史事件的字段为 NULL，仍可发送和消费，但没有保存过的追踪身份无法自动恢复。第三批开启消费者时，第二批两个旧合成订单已过期，实际被关闭并归还3件商品；库存97回到100。本轮新实验以100为基线，旧事件不能追溯地变成完整的新链。

## 16. 本地操作：真正让消息投递给消费者

继续使用第11节的隔离库、真实 MySQL、RocketMQ、商品服务和18023 Web。订单与库存 demo 新增 `--async`，当前 compose 已传该参数：订单启动超时消费者和每5秒 outbox dispatcher，库存启动返库消费者。新实验订单期限设为30秒，生产配置不改。

**演示刻意不启动 RecoverOrders 的直接 RPC 兜底**，以便确认库存归还是由消息消费者完成，避免被后台直接返库掩盖。它不改变生产中原有的调度。

RPC根目录重建两个运行器及复制消息工具，再重建容器：

```sh
mkdir -p .local/tracing/async
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -mod=readonly -o .local/tracing/orders/order-rpc ./cmd/order-trace-demo
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -mod=readonly -o .local/tracing/orders/inventory-rpc ./cmd/inventory-trace-demo
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -mod=readonly -o .local/tracing/async/mq-replay ./cmd/mq-trace-replay
docker compose -f labs/tracing/orders.compose.yaml up -d --no-build --force-recreate inventory order
docker cp .local/tracing/async/mq-replay grpctest-tracing-orders-broker-1:/tmp/mq-trace-replay
```

Web重建并重启第11节的运行器，先核对停止旧进程，再启动新实例。它仍走真实 JWT 中间件，新增60104～60107四个合成身份；token 文件一小时到期后需要重启重新签发，不能根据过期token的401推断订单RPC故障。

使用第11节的 Python 请求代码，只改 `case` 与 `key`：

| case | 用户 / 数量 | 幂等键 |
| --- | --- | --- |
| timeout | 60104，买2件 | trace-async-timeout-20261016 |
| retry | 60105，买1件 | trace-async-retry-20261016 |
| compensation | 60106，买101件 | trace-async-compensation-20261016 |
| outbox | 60107，买1件 | trace-async-outbox-20261016 |

本次均已执行完成。相同用户/key再次请求是幂等读取，不会产生一笔全新的30秒订单；重启也不会重置库存或重建已成功用户的购物车。30秒对应原 timeoutDelay 的延迟等级，真正投递还受broker调度影响，持久化 expires_at 才是关单判断依据。[RocketMQ 延迟消息等级](https://rocketmq.apache.org/zh/docs/4.x/producer/04message3/)

复制返回的 Trace ID，使用只读脚本：

```sh
python3 labs/tracing/verify_async.py timeout TRACE_ID
```

其余场景为 `retry`、`compensation`、`outbox`、`duplicate`。脚本检查跨服务父子、Producer/Consumer kind、重试次数、时间关系及输入排除。`verify_order.py` 则保留同步核心校验，允许异步增加节点，并分别打印同步核心与总数量。

## 17. 真实故障、重投及重启的验收结果

| 场景 | 观察到的行为 | 数据结果 |
| --- | --- | --- |
| 正常超时 | HTTP 200后约30秒，关闭为TRADE_CLOSED，再异步返库 | 100→98→100，首次完整21段 |
| 返库首次失败 | 持库存流水锁40秒，首次5秒期限到达后失败；Broker真实重投成功 | 100→99→100，24段、两次消费，一次Error |
| 库存不足取消 | HTTP 409，事务补偿消息及后续outbox发送均被消费 | 没有成功订单，库存保持100，取消围栏生效 |
| 重复消息 | 额外发两条返库消息和一条超时消息 | 正常链21→29段，库存及version不重复增加 |
| outbox重启重发 | 新进程从事件读取追踪身份，两次发送的父级一致 | 最终24段，仍只关闭一次、归还一次 |

### 返库失败在哪里，重投又在哪里

[失败并恢复的 Trace](http://127.0.0.1:16686/trace/fdc3015428c1db075a181c3418218147) 中，第一次 `mysql.inventory.release`、`inventory.reback`、`order-reback process` 都标 Error。SQL没有提交，回调返回 ConsumeRetryLater。随后出现另一组消费、返库及SQL Span，同一个父级、不同 Span ID，`rocketmq.reconsume_times` 从0变为1，第二次成功。

这个故障通过真实 MySQL 行锁制造：retry订单创建后，在另一会话对它的库存流水 `SELECT ... FOR UPDATE` 并持有40秒。订单30秒到期后，首次返库5秒内等不到锁；释放后由broker重投。不是在测试中直接调用两次handler，也没有把业务错误吞掉当成功确认。

### 重复消费成功，不代表又增加一次库存

复制消息工具发送同订单号、同原追踪属性的新消息。它们在broker里是新的消息ID，业务上则是同一订单的重复指令。这个实验与broker自己重试的实验分别记录。

库存Reback继续读取原扣减快照和流水状态：已释放就返回，不再增加库存。超时handler重复执行时也复用已经发布的outbox，不再生成第二笔归还。因而能看到多次正常消费Span，数据库version却没有多增加。这些成功Span描述的是“幂等处理完成”，不是“再次执行库存加法”。

### 重启后父级保留，证明依赖的是持久字段

[outbox重启 Trace](http://127.0.0.1:16686/trace/1273c0f405fc6529b75e58f9f1cec632) 有两个 `rocketmq.send order_timeout`，两者都挂在重启前的 `order.transaction` 下，消费者继续沿这条链执行。

实验先停止订单进程，再只把该合成事件的 published 改成0，保留 trace_context，模拟“已发送但确认丢失”的待重发状态，然后重新启动。**这里真实发生的是进程重启和消息重发，确认丢失是SQL夹具模拟的，没有实际制造网络丢包。** 两条延迟消息最后都被消费，但SQL只产生一次有效关闭和库存归还。

### 库存不足的补偿，没有把101件加回去

`0f1af26ec66dca3fcc72e11cc1f468ea` 这条链先返回409，没有成功订单。事务半消息成为补偿消息，后续dispatcher还会发送该订单的outbox，所以最终看到两次返库消费，共21段。

由于最初扣减未成功，库存服务保存的是取消围栏（流水status3），库存保持100。它同时阻止同订单号的晚到扣减。不能把“补偿消费成功”理解为“无条件执行一次 stocks + 数量”。

## 18. 本批验证完成后的状态

隔离库最终有5个合成成功订单，全部TRADE_CLOSED；库存100、version10；5条已释放流水、2条取消围栏；outbox待发送0。这个总量包含第二批两个到期订单。stock_released是恢复worker的确认标记，本实验没运行该worker，不能只凭它判断MQ是否已返库。

两仓完整 `ci/check.sh` 通过，包含Go race回归；逐消息上下文测试、四个演示命令构建、真实Trace父级及SQL断言均通过。原40/420/16/16四个ES索引的文档ID和业务字段仍逐项一致，商品搜索也再次验证正常。本地证据位于RPC `.local/tracing/async/`，首次完成快照与后续消息收齐的快照分别保留。

本批完成的是本地demo未支付订单的异步消费、超时关闭和补偿追踪。生产正常消费者已使用同一代码，但云端没有部署；定时RecoverOrders直接RPC兜底的订单关联、支付宝支付竞争、死信处理和追踪持久存储未做本轮真实验收。追踪提供执行证据，业务的一致性仍依靠原有事务、决策和幂等规则。
