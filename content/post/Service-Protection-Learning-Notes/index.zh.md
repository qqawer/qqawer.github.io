---
title: "Go 服务保护学习笔记：参考 mxshop，从商品查询理解限流、熔断和降级"
description: "参考 mxshop，用 Sentinel 保护商品查询：从入口限流、错误比例熔断，到慢调用熔断、并发名额与取消释放，记录两批真实本地实验。"
date: 2026-10-16
slug: "go-query-protection-mxshop"
categories:
    - Documentation
tags:
    - Go
    - Sentinel
    - 微服务
    - 限流
    - 熔断
    - 学习笔记
toc: true
---

商品搜索已经能查中文，Trace 也能指出 ES 请求在哪一步失败。接下来需要回答的是：知道依赖坏了之后，还要不要让每个新请求继续打过去？入口突然来了很多请求，又该在哪一层阻止它们？

这篇记录服务保护的两批实验，只选商城商品列表 `GET /g/v1/store/goods`。参考 mxshop 的 Sentinel 接入方式，沿用项目已有的 sentinel-golang v1.0.4，第一批加入入口限流、商品 RPC 的错误比例熔断和明确失败提示；第9节起继续加入慢调用熔断与并发隔离。实际运行仍使用本地合成商品、真实 Web/RPC/ES/MySQL，观察工具延续[链路追踪笔记]({{< ref "/post/Distributed-Tracing-Learning-Notes" >}})中的 Jaeger。

本文的一条主线是：**先分清请求为什么被拒绝，再核对被拒绝后依赖是否真的没有执行。** 只看见一个429或503，还不足以证明服务得到了保护。

## 1. 限流、熔断和降级分别解决什么

| 机制 | 触发依据 | 本批动作 |
| --- | --- | --- |
| 限流 | 到达入口的请求量 | 超过统计窗口阈值，返回429，不进入商品RPC |
| 熔断 | 已完成的商品RPC中，依赖故障所占比例 | 打开期间返回503，暂时不调用商品RPC |
| 降级 | 已经故障或被熔断时，给调用方的替代处理 | 返回固定暂不可用提示、degraded标记和重试建议 |

本批选择失败提示型降级。商品查询失败时返回503，正文没有商品data或伪造的total:0；用户能区分“现在无法查询”和“查询成功但没有匹配商品”。正常空结果仍然返回200、total:0。

这三者可以组合，但不能互相代替。请求量很低时依赖也可能坏掉，此时限流并不能识别它；依赖一切正常时流量也可能过大，不能等到错误率升高再保护入口。

第1—8节保留第一批实验及其参数；当时只启用错误比例熔断。现有5秒查询期限仍然存在。第二批进一步识别尚未超时但已经偏慢的调用，并限制同时占用的依赖调用数，详见第9—12节；分布式配额没有扩展。

## 2. mxshop 的示例怎样用 Sentinel

核对的 mxshop 固定提交为 `2bbe1b3a0eaa59bf26a3a2047769979a0e206c11`。其 [InitSentinel](https://github.com/iceymoss/mxshop/blob/2bbe1b3a0eaa59bf26a3a2047769979a0e206c11/mxshop-api/goods-web/initialize/sentinel.go) 配置 Direct+Reject 规则，商品列表 handler 使用 Entry 申请通行，通过后在结束时 Exit。

示例把Threshold设为3、StatIntervalInMs设为2000，意思是这个统计周期内的请求数量阈值为3，不能直接读作3QPS。Sentinel v1.0.4的 [flow.Rule文档](https://pkg.go.dev/github.com/alibaba/sentinel-golang@v1.0.4/core/flow) 明确将Threshold解释为给定统计周期内的数量。

我们原来已经依赖同一SDK，但买家商品列表没有接入保护。本批保留“规则资源名与Entry一致、先申请再执行、最后Exit”的方法，并把两个问题拆为独立资源：入口控制流量，出站调用统计依赖健康。资源名固定，不按关键词、商品ID或用户输入动态生成。

| 资源 | 方向 | 保护位置 |
| --- | --- | --- |
| store.goods.query | Inbound | 买家列表参数解析之后、调用RPC之前 |
| store.goods.rpc.list | Outbound | 一次商品RPC及其结果校验 |

管理列表、商品详情和订单/库存没有被这两个资源顺带保护。本批也没有升级SDK或接入控制台；这里讨论的是本次固定版本的实际行为。

## 3. 为什么要有两个 Entry

一次商品查询先经过入口限流。通过后，再申请依赖资源。如果前者已经拒绝，后者不进入统计，因此429不会被计成“商品服务出了错”。

```text
解析查询参数
  ↓
入口限流 ──拒绝──→ 429
  ↓通过
商品RPC熔断检查 ──拒绝──→ 503，degraded:true
  ↓通过
真实RPC → 校验商品结果 → 完成错误记录和Exit
  ├─ 正常/空结果：原200响应
  └─ 依赖故障：503，degraded:true
```

入口限流先执行，所以两种保护同时成立时可能先得到429。它并不排队等待下一窗口。限流采用 Direct+Reject，SDK按统计窗口判断是否允许进入。

请求开始的Entry必须在结束时配对Exit；对RPC错误还需要调用TraceError。仅仅把HTTP改为503，SDK并不知道依赖失败了。[Sentinel Go熔断说明](https://sentinelguard.io/en-us/docs/golang/circuit-breaking.html)说明了手动记录错误的要求。

完成函数接收最终错误，商品结果校验也发生在完成之前，避免“RPC返回成功，但商品数据不合法”被记成健康调用。第一批只用defer结束Entry；第二批改为写HTTP正文前显式完成，defer作为兜底，并保证只执行一次。商品可售和库存准备状态的原有校验仍然执行。

### 哪些错误参与熔断

本批把Unavailable、DeadlineExceeded、Internal、DataLoss、Unknown及本地deadline视作依赖故障。RPC响应无法通过商品结果校验时使用固定DataLoss错误。

参数错误、NotFound和用户取消不标为依赖错误；正常空结果也不标错。已进入RPC资源的这些调用仍是一次已完成调用，只是不增加错误分子。Web本地解析就拒绝的非法分页参数则在Entry之前返回400，既不调用RPC，也不消耗这个资源的通行量。

因此，错误比例不是“HTTP所有非200状态的比例”。用户传错参数和后端基础设施故障需要分别处理。

## 4. 熔断不是永久关闭：Closed、Open、Half-open

教学规则为10秒统计窗口、至少3次调用、错误比例达到50%时打开，3秒后允许一次探测。这是为了小样本中看清状态变化，不是经过容量评估的生产配置。

```text
Closed：正常调用并统计错误
  └─ 样本数达标且错误比例>=50% → Open
Open：暂时拒绝调用
  └─ 冷却3秒后的新请求 → Half-open探测
Half-open：允许一次实际调用
  ├─ 失败 → 重新Open
  └─ 成功 → Closed，并重置该熔断统计
```

源码里的边界是 **大于或等于50%**。官方概念文档使用“超过阈值”的描述，精确比较应以本次 [v1.0.4固定源码](https://github.com/alibaba/sentinel-golang/blob/v1.0.4/core/circuitbreaker/circuit_breaker.go)为准。最低样本也必须满足，不能把“一个失败请求”直接推导为立即熔断。

冷却到期不会后台自动证明服务健康，仍需要新请求发起探测。第一次探测如果失败，又进入一个打开周期。Retry-After只是客户端重试建议，不能保证等待这些秒数后依赖必然恢复。

这些状态和限流统计保存在单个Web进程内，重启会清除。多起几个实例不等于共享同一个5QPS限额，本批没有实现按用户/IP或整个集群统一分配额度。

## 5. 降级响应怎样保持业务语义

接口为三种情形提供不同机器码：

| HTTP | code | 正文含义 |
| --- | --- | --- |
| 429 | GOODS_QUERY_RATE_LIMITED | 查询过于频繁，请稍后重试 |
| 503 | GOODS_QUERY_CIRCUIT_OPEN | 当前被熔断，暂不调用商品RPC |
| 503 | GOODS_QUERY_DEPENDENCY_UNAVAILABLE | 实际调用依赖后失败 |

两种503使用固定msg“商品查询暂不可用，请稍后重试”，都带degraded:true，并且不携带原始依赖错误。429的Retry-After为1秒；503建议等待配置的冷却秒数。

已有商城client将429映射为“请求过于频繁”，将503映射为“服务暂时不可用”的固定文案，因此无需更改页面请求协议。本批实际验收的是HTTP接口和Trace，没有把源码核对写成浏览器点击验收。

本批实现对应 Web `7a181bc`，可对照 [保护规则与响应](https://github.com/qqawer/grpctest_web/blob/7a181bc/goods-web/protection/query.go)和[实际路由测试](https://github.com/qqawer/grpctest_web/blob/7a181bc/goods-web/router/protection_test.go)。RPC `6fbddb3` 保存[实验脚本与复现说明](https://github.com/qqawer/Go-MicroServices-E-commerce-System/tree/6fbddb3/labs/protection)。

## 6. 启动本地实验

继续使用已有环境：商品Web在18022、商品RPC在15052、ES在9201、Jaeger在16686，商城页面仍为3002。数据为原16条合成商品。

在Web仓库根目录构建；核对并停止旧goods-web demo进程后，带保护开关重新启动：

```sh
mkdir -p .local/tracing
CGO_ENABLED=0 go build -mod=readonly -o .local/tracing/goods-web ./cmd/goods-es-demo
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://127.0.0.1:4318/v1/traces \
OTEL_TRACES_SAMPLER_ARG=1 .local/tracing/goods-web -protect
```

旧PID和日志在Web的 `.local/tracing/goods-web.{pid,log}`；停止前先核对进程命令，避免使用历史PID。不指定profile时是第一批basic参数；当前运行的第二批slow参数见第11节。去掉-protect并重启该demo可以关闭保护。

教学参数固定为5次/1000ms、最少3次、打开3000ms。正常goods-web入口新增启动配置，默认关闭：

```json
{"query_protection":{"enabled":true,"qps":50,"min_requests":20,"open_ms":5000}}
```

这段只是展示显式开启及代码默认值，不表示50QPS经过生产容量标定。10秒错误统计窗口和50%比例本批固定。规则在启动时装载，配置变更需要重启；没有新增规则热更新。云端Nacos和部署均未修改，也没有数据库迁移。

## 7. 逐步验证，而不是先做大规模压测

RPC仓库新增验证脚本，依次运行：

```sh
python3 labs/protection/verify.py normal
python3 labs/protection/verify.py empty
python3 labs/protection/verify.py burst
python3 labs/protection/verify.py fault
```

前三项只读商品接口。fault会实际停止实验ES容器，在finally中启动恢复，并等待ES健康后才继续；使用的是本机实验容器，不操作云端。脚本先让熔断器恢复健康、等待旧样本窗口过去，避免把前一轮的成功流量混入故障实验。

### 正常与空结果

搜索“苹果”返回200和5件商品，样本HTTP耗时42.278ms、6个Span。搜索“火星探测器”返回200和0件商品，26.492ms、5个Span，没有MySQL回读，也没有degraded标记。

### 一批20次顺序请求

本次20次HTTP请求在约43ms内完成，得到5个200和15个429。被拒绝样本约0.362ms，Trace ID为 [556dc507e60e986238d9bdc606b949a5](http://127.0.0.1:16686/trace/556dc507e60e986238d9bdc606b949a5)，只有Web入口一个Span。

这批是顺序请求，用来观察拒绝分支，不是并发压测。不能根据43ms推算生产吞吐量，也不能由此保证并发竞争时完全没有阈值超发。

### 停ES：真实失败与熔断拒绝要分开看

本次实际停止 `grpctest-es-lab-es-1`。连续前三次请求仍进入商品RPC，访问ES失败后返回503/degraded，各有5段，首个样本64.782ms。

之后熔断打开，样本 [0f0e2d9417e2dd0e828de62563846e13](http://127.0.0.1:16686/trace/0f0e2d9417e2dd0e828de62563846e13) 约0.910ms返回503，只有Web Span。虽然HTTP状态都是503，前者表示“尝试了依赖并失败”，后者表示“保护策略阻止了调用”。

### 半开失败后重开，恢复后再关闭

等待3秒后，ES仍停着。探测样本5.720ms，重新出现5段调用，并因真实依赖失败而再次打开；紧接着的请求0.336ms返回503，只有1段。

随后脚本启动ES并等待可查询。恢复探测 [cf37a0132e773dff24a093123f3fa9dc](http://127.0.0.1:16686/trace/cf37a0132e773dff24a093123f3fa9dc) 返回200、5件商品、6段，36.875ms；再一次查询也为200/6段，7.685ms。依赖已经恢复，保护策略也确实恢复放行。

ES启动过程中，容器端口可能已存在，但连接仍会被关闭。最初就绪轮询遇到过这个过渡状态，修正等待逻辑后完整故障实验通过。docker start返回只说明启动动作完成，不能替代应用健康检查。

## 8. 用Trace确认保护发生在哪一层

HTTP根Span新增固定属性protection.result：allowed、rate_limited、circuit_open或dependency_error。它不含关键词或凭据。429是预期流控，不标服务器Error；503按原中间件规则标Error。

| 路径 | Span数量 | 实际执行 |
| --- | ---: | --- |
| 正常且有商品 | 6 | HTTP、RPC两端、搜索、ES、MySQL |
| 正常无商品 | 5 | 同上但没有MySQL回读 |
| 依赖实际失败 | 5 | 进入RPC及ES，失败后未回读MySQL |
| 限流或熔断拒绝 | 1 | 只有Web入口 |

验证脚本核对响应、数量、服务集合、父子关系、保护标记和输入排除。独立路由测试还通过RPC替身的调用计数证明“被拒绝时没有调用RPC”，覆盖取消/业务错误、空结果、半开失败/恢复、损坏响应及关闭开关后的原接口行为。

Web完整ci/check.sh通过，包含Go race回归；本地demo构建及四组真实实验通过。ES最终green，原40/420/旧16/当前16四个索引的ID和业务字段逐项不变。原合成库存100、订单5笔也未改动。证据保存在RPC `.local/protection/`，Jaeger重启会丢失内存历史，届时重跑生成新ID。

第一批完成商品列表这一处的限流、错误熔断和失败提示。接下来仍只围绕这一处接口，验证“返回200但很慢”和“同时占用过多调用”两种情况。


## 9. 返回200，也可能需要慢调用熔断

第一批停ES后请求明确失败。第二批换一个情况：每次搜索最终都正确返回商品，但要多等400ms。如果入口每秒都放进许多新查询，这些等待会重叠，占住连接和处理能力。只统计错误比例，就无法识别这一组成功的慢调用。

本次在同一出站资源上增加Sentinel的SlowRequestRatio，原ErrorRatio仍保留。教学规则为：10秒窗口、至少3次已完成调用、RT **大于200ms** 算慢，慢调用比例 **大于等于50%** 时打开3秒。精确比较来自本次[v1.0.4固定源码](https://github.com/alibaba/sentinel-golang/blob/v1.0.4/core/circuitbreaker/circuit_breaker.go)，不是把所有成功响应都视作健康。

打开后返回的仍是503/GOODS_QUERY_CIRCUIT_OPEN，Trace另加protection.breaker=SlowRequestRatio，便于区分到底是哪条规则拒绝。冷却后的探测如果返回200但仍然慢，慢调用熔断器会重新打开；足够快才通过这一策略的恢复判断。错误比例策略也会独立检查它自己的状态。

这里测量的是Web端商品RPC及商品结果校验的耗时，包含网络和RPC内的实验延迟；它不是浏览器整次加载时间，也不是单独的ES耗时。现有5秒deadline负责限制一次等待的期限，慢调用规则则依据已完成调用判断后续是否放行。规则不能在一次调用刚到200ms时立即终止它。

## 10. 并发隔离：给尚未完成的调用留2个名额

QPS回答“一个窗口通过了多少次”，并发数回答“此刻还有多少次没有结束”。即使QPS不高，调用持续变慢，也会积累越来越多尚未完成的请求。第二批因此加入独立的max_inflight限制。

本次用容量为2的Go channel保存占用名额。发送成功就预订一个，channel已满就立即拒绝，不等待空位。这个操作将检查容量和占位合在一起，避免并发请求分别检查后都判断有空位。[Go官方Effective Go](https://go.dev/doc/effective_go#channels)也展示了用缓冲channel限制并行工作的用法；这里选择非阻塞申请，不设等待队列。

```go
select {
case slots <- struct{}{}:
    // 获得一个商品RPC名额，继续检查熔断。
default:
    // 返回503 / GOODS_QUERY_BUSY，不执行RPC。
}
```

完整顺序如下。它延续mxshop的Entry/Exit接入位置，新增的慢调用规则与channel名额是本项目这批扩展；核对的mxshop商品示例没有提供这套完整实验。并发限制没有使用Sentinel isolation规则，也没有创建线程池。

```text
解析参数 → 入口QPS → 非阻塞预订并发名额 → 熔断检查
                       │满               │打开
                       ↓                 ↓
                   503 BUSY          归还名额，503 CIRCUIT_OPEN
                                         │通过
                                         ↓
                         RPC → 校验结果 → 记录/Exit/归还 → HTTP正文
```

并发满返回GOODS_QUERY_BUSY、degraded:true、Retry-After:1，Trace标记concurrency_limited。它不会增加RPC的依赖错误计数。熔断拒绝也归还刚拿到的名额；通过后的成功、失败和取消都走完成函数。

完成函数使用sync.Once：写响应前显式完成，defer再兜底也不会重复Exit或归还。这一处也修正了第一批纯defer的时序：如果先把JSON发给客户端，下一次请求有机会先到，而上一次的统计与释放还没有结束。现在先完成依赖统计和释放，再写正文，慢调用计时也不含后续正文编码与写出。

这些名额只在单Web进程内限制商品RPC及结果校验，没有跨实例共享，也没有限制所有HTTP连接。取消HTTP后，下游能否提前停止取决于它是否遵守Context；本轮实验注入器明确支持取消。

## 11. 怎样制造慢查询，才能复现而不改商品业务

RPC演示入口增加可选的-query-delay-file，只匹配买家GoodsList。它读取宿主机控制文件中的0—5000毫秒，在真实handler之前用可取消计时器等待，记录lab.goods.delay Span。等待结束后仍然执行真实ES搜索和MySQL回读。生产goods_srv handler没有注入延迟，HTTP参数和请求头也无法修改这个值。

在RPC仓库根目录初始化文件、构建并应用额外Compose覆盖层：

```sh
mkdir -p .local/protection
printf '0\n' > .local/protection/query-delay-ms
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -mod=readonly -o .local/tracing/goods-rpc ./cmd/goods-es-demo
docker compose -f labs/tracing/compose.yaml -f labs/protection/slow.compose.yaml \
  --profile demo up -d --no-build --force-recreate goods-rpc
```

这条构建命令对应本机Apple Silicon。文件只读挂载到容器，由宿主机脚本原地改数值；没有该覆盖层时，原追踪实验不需要此文件。重启商品runner会按原逻辑用相同ID/字段重新索引样例，因此本次另做了业务字段逐项比对，而不宣称整个实验没有ES写入。

Web有三种教学profile。每次独立实验先核对并停止18022旧demo，再启动全新进程，清除上一轮熔断样本。

| profile | QPS | 慢阈值ms | 并发名额 | 目的 |
| --- | ---: | ---: | ---: | --- |
| basic | 5 | 关闭 | 不限制 | 复现第一批 |
| slow | 50 | 200 | 2 | 慢调用与恢复，同时保留并发保护 |
| isolation | 50 | 关闭 | 2 | 单独观察并发，不受慢熔断影响 |

三种都用最少3次、打开3秒。提高这批QPS是为了避免第一批5QPS先挡住并发实验，并不是测出了新的容量。在Web仓库构建、启动slow：

```sh
CGO_ENABLED=0 go build -mod=readonly -o .local/tracing/goods-web ./cmd/goods-es-demo
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://127.0.0.1:4318/v1/traces \
OTEL_TRACES_SAMPLER_ARG=1 .local/tracing/goods-web -protect -protect-profile slow
```

再在RPC仓库执行第一组；完成后把Web重启成isolation profile，执行第二组：

```sh
python3 labs/protection/verify_slow.py slow
# 将Web重启为isolation profile后，再执行：
python3 labs/protection/verify_slow.py isolation
```

脚本在finally里把注入延迟恢复0。最后Web已切回slow profile，正常查询没有人为等待。正式入口也支持slow_ms、max_inflight字段，缺省0分别关闭新增策略；本次没有修改云端配置。所有阈值均为教学值。

## 12. 两组实测：慢成功、并发拒绝与取消释放

### 400ms慢成功触发熔断，快探测恢复

第一组设置400ms延迟，发起真实查询。前三次都是200、5件商品，耗时437.282、407.160、406.748ms，Trace各7段且没有Error。7段比正常6段多出来的正是lab.goods.delay；因此不能把这400ms归因成ES自身性能下降。

| 步骤 | 实际结果 | Trace观察 |
| --- | --- | --- |
| 第4次查询 | 503，0.591ms | 仅Web根Span，SlowRequestRatio |
| 等3秒后慢探测 | 200，405.780ms | 7段，真实访问依赖 |
| 探测后的查询 | 503，0.360ms | 再次只有1段，已重新打开 |
| 设0再等3秒，快探测 | 200，4.482ms | 恢复正常6段 |
| 后续查询 | 200，4.624ms | 继续6段，恢复放行 |

可打开[慢成功Trace](http://127.0.0.1:16686/trace/d23b2744c0fa50b7a276307622b3f300)看延迟位置，再打开[慢调用熔断拒绝Trace](http://127.0.0.1:16686/trace/084caff63e518b4411681cb49260d6f7)看protection.breaker。即使两边都曾经返回200，探测是否足够快仍会改变下一次查询的通行结果。

### 8个同时请求，2个执行、6个立即繁忙

第二组用isolation profile，注入1200ms。8个客户端通过Barrier同时发送查询，结果为2个200、约1243ms，各7段；6个503/GOODS_QUERY_BUSY、18.421—19.068ms，各1段，没有RPC。

按同一个Web进程发出的出站RPC Span时间区间计算，观察到重叠峰值为2；没有依赖跨机器时钟直接比较。可对照[实际通过样本](http://127.0.0.1:16686/trace/b9c0cd206525003ff7bf79c1b644fb57)与[繁忙拒绝样本](http://127.0.0.1:16686/trace/8f84269f0bafed03ce3475ff4b7b144a)。设回0后，新查询200/4.090ms，证明正常完成会归还名额。

### 客户端真的断开后，等待有没有停止

接着注入4000ms，让两个实际HTTP连接占满名额；第三次请求确认BUSY。关闭这两个客户端连接后，两段lab.goods.delay只持续约257.020/257.165ms，就因Context取消结束，未进入ES搜索。新的查询在2秒断言范围内通过，响应约4.009ms。

取消Trace各4段，服务端HTTP Span记408。客户端已经断开，没有收到一个408响应正文。脚本为关闭后定位Trace注入了模拟W3C父级，该虚拟父Span没有上报；Jaeger可能提示缺失外部父级，不应把它当作正常搜索断链。样本为[取消Trace](http://127.0.0.1:16686/trace/918d03e289f5403098a587b5451b008a)。

这证明本地这一条Context取消路径会提前结束等待、归还名额。它没有证明所有第三方依赖都能被强制终止。HTTP已取消也不代表MySQL和ES参与同一个事务；本批只涉及调用保护。

### 回归与当前环境

Web路由race测试用可阻塞RPC替身验证占满2个后，20个并发申请全部BUSY，RPC峰值仍2；另测用户取消后可再次申请。慢规则测试覆盖慢200、慢探测重开、快探测关闭。RPC注入器测试覆盖取消、非目标方法和数值限制。这些测试已加入各仓CI允许列表，两仓完整ci/check.sh通过。

实际脚本同时核对HTTP、Trace父子、延迟位置、拒绝无RPC及恢复；证据保存于RPC的.local/protection/advanced。原40/420/16/16索引的ID和业务字段逐项相同，合成库存100、订单5笔未变。最终注入值0，Web为slow profile，正常查询200、5件商品、6段。

第二批代码已保存为Web `29b0694`（[规则与名额](https://github.com/qqawer/grpctest_web/blob/29b0694/goods-web/protection/query.go)、[路由并发测试](https://github.com/qqawer/grpctest_web/blob/29b0694/goods-web/router/isolation_test.go)）及RPC `e51db03`（[完整复现步骤](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/e51db03/labs/protection/ADVANCED.md)、[实际验证脚本](https://github.com/qqawer/Go-MicroServices-E-commerce-System/blob/e51db03/labs/protection/verify_slow.py)）。文章检查无警告，Hugo构建通过；文章本身只保存在本地Blog，未发布。

慢调用与并发保护这批已完成，范围仍是本地买家商品列表。共享限额、缓存商品降级和其他接口没有扩展；本机小样本耗时也不代表生产性能。Jaeger内存历史若重启，应重新运行脚本获取新的Trace链接。
