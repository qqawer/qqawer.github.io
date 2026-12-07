---
title: "Elasticsearch 学习笔记：从中文搜索到 Go 商城接入"
description: "以 ES 8.19、Kibana 和商品搜索实验为线索，串起 Mapping、分词、倒排索引、相关性、Bulk 与 refresh，再解释 MySQL 数据导入、搜索框调用链和同步边界。"
date: 2026-10-05
slug: "elasticsearch-learning-notes"
categories:
    - Documentation
tags:
    - Elasticsearch
    - Kibana
    - Go
    - MySQL
    - 微服务
    - 学习笔记
toc: true
---

学会在 Kibana 里写 `PUT`、`GET` 和 `_search` 之后，还需要把几个问题接起来：数据库里已经有商品，为什么 ES 里还要存一份？搜索框输入的关键词经过谁，最后才到 ES？商品改价或下架以后，两边又怎样保持一致？

这篇笔记沿着一件商品的路径展开：**MySQL 保存业务事实，Go 程序把用于搜索的商品资料写入 ES；用户搜索时，后端利用 ES 找候选商品，再按业务规则组织返回结果。** 分词、Mapping、查询 DSL 和数据同步，分别负责这条路径上的不同部分。

本文基于语雀《从 0 到 1 实现微服务》第 10 章的学习路线，以及 Elastic 官方文档整理。环境使用 **Elasticsearch / Kibana 8.19.22、SmartCN 8.19.22、官方 Go 客户端 v8.19.7**。这些是实验固定版本，不代表最新版本；文中的版本化文档对应 8.19 行为。

截至整理时，本地环境与 40 条合成商品实验已经验证，商城仍使用 MySQL `LIKE`。后半部分的全量导入、持久同步和接口接入属于教学计划中的设计，尚未在商城实现。

## 1. 先分清 ES、Kibana 和商品服务

Elasticsearch 提供文档存储、索引和检索 API；Kibana 的 Dev Tools 是调用这些 API 的操作界面。浏览器中能看到 Kibana，并不代表商城的搜索框已经接通 ES。

本地实验的地址关系是：

```text
浏览器打开 localhost:5601
    → Kibana Dev Tools
    → Docker 网络中的 es:9200
    → Elasticsearch

Mac 上的 curl / Go 程序
    → localhost:9201
    → 容器内的 Elasticsearch:9200
```

宿主机的 `9201` 是 Docker 映射出来的端口；容器之间使用服务名 `es` 和容器端口 `9200`。Kibana 容器里的 `localhost` 指它自己，所以连接配置使用 `http://es:9200`。

在 [本地 Dev Tools](http://localhost:5601/app/dev_tools#/console) 中运行：

```http
GET /

GET _cat/indices?v
```

第一条显示集群与版本；第二条列出索引。Dev Tools 里只需要写请求方法、路径和请求体，不必加上 `http://localhost:9201`。这里的 localhost 链接指阅读者自己的电脑。

### 配置和数据挂载解决的是容器生命周期

实验把两个目录挂到宿主机。以下路径相对于 `grpctest` 仓库根目录：

| 宿主机目录 | 容器目录 | 用途 |
| --- | --- | --- |
| `.local/es-lab/elasticsearch/config` | `/usr/share/elasticsearch/config` | ES 配置、JVM 配置和 keystore |
| `.local/es-lab/elasticsearch/data` | `/usr/share/elasticsearch/data` | ES 自己管理的索引文件 |

重建容器并继续挂载相同目录，可以继续使用已有数据；这并不等于已经建立正式备份。`data` 不是放商品 JSON 的导入目录，不能把文件复制进去就期待 ES 自动索引，也不应手工修改内部文件。

这套实验的集群名、单节点模式等设置目前由 Compose 的 `environment` 提供，挂载的 `elasticsearch.yml` 保留镜像默认配置。因此，**挂载了 config，不代表所有生效配置都写在该文件里**。排查时需要同时看 Compose、配置文件和运行中的节点设置。文件权限还必须允许容器中的 ES 用户读写。参见 [ES Docker 配置说明](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docker.html)。

ES 容器限制为 2 GiB，JVM 堆为 1 GiB；Kibana 也限制为 2 GiB。这是小数据学习配置，不是生产容量建议。实验关闭了认证，仅绑定本机访问；不能直接作为公网部署配置。

## 2. 一件商品怎样变成可搜索的文档

ES 接收的是商品资料。名称怎样切词，由写入目标索引的 Mapping 决定。

| 概念 | 商品例子 | 需要分清的地方 |
| --- | --- | --- |
| Document，文档 | 一份商品 JSON | 一件商品通常对应一份搜索文档 |
| Index，索引 | 一组商品文档及其检索结构 | ES 的 index 不等同于 MySQL 中某一条 B-tree 索引 |
| Mapping，字段映射 | 名称是 `text`，价格是整数 | 决定字段怎样保存、索引和查询 |
| `_id` | `421` | ES 文档标识，可以与 MySQL 商品主键对应 |
| `_source` | 写入的商品 JSON 内容 | 查询结果里可返回的文档内容，不是分词列表 |

下面用独立的 `blog-es-goods` 索引演示。它与原来的 40 条商品实验索引分开，按文中顺序执行即可。示例 ID、名称和价格均为合成数据。

### 先确定字段含义，再创建 Mapping

```http
PUT /blog-es-goods
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  },
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "id": { "type": "long" },
      "name": {
        "type": "text",
        "analyzer": "smartcn",
        "fields": {
          "raw": { "type": "keyword" }
        }
      },
      "brief": { "type": "text", "analyzer": "smartcn" },
      "category_id": { "type": "long" },
      "brand_id": { "type": "long" },
      "price_cents": { "type": "long", "coerce": false },
      "on_sale": { "type": "boolean" },
      "inventory_ready": { "type": "boolean" }
    }
  }
}
```

名称和简介要参与全文搜索，所以用 `text`；`name.raw` 保存同一名称的 keyword 表示，用于完整值匹配，并没有多创建一份商品。价格明确为整数分，`599900` 表示 5999 元。分类和品牌用 ID 做精确条件。

`dynamic: strict` 让意外新增的字段直接报错，例如把 `brand_id` 拼成 `brands_id` 时及时暴露问题。`coerce: false` 禁止价格字段自动把字符串等输入转换成预期数值类型。

一个主分片、零个副本适合这个单节点实验。`green` 表示配置要求的分片都已分配，不表示有第二份副本可以接管故障。

已建字段的类型通常不能直接改成另一种类型；修改索引时使用的分词方案，也往往需要新建索引并重新写入文档。提前明确字段用途能减少返工。[官方 Mapping 说明](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/mapping.html)

### 写入资料，分词交给 ES

```http
PUT /blog-es-goods/_doc/421?refresh=wait_for
{
  "id": 421,
  "name": "苹果手机 128G",
  "brief": "双卡拍照，日常通信",
  "category_id": 10,
  "brand_id": 1,
  "price_cents": 599900,
  "on_sale": true,
  "inventory_ready": true
}
```

路径中的 `421` 是 `_id`，请求体中的 `id` 是业务字段。二者没有自动绑定关系，需要导入程序保持一致。另保留数值 `id`，也方便相同分数时进行稳定的次级排序。

重复向同一个索引、同一个 `_id` 写入完整文档，会替换这份文档，不会新增第二件商品。这里只说明当前文档集合不重复，不能推导出重复执行没有版本或存储开销，更不能保证并发旧数据不会覆盖新数据。[Index API](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docs-index_.html)

### 用 `_analyze` 看词，而不是猜词

```http
POST /blog-es-goods/_analyze
{
  "field": "name",
  "text": "苹果手机"
}

POST /blog-es-goods/_analyze
{
  "field": "name",
  "text": "红富士苹果"
}
```

SmartCN 在这两个例子中的输出是：

```text
苹果手机   → 苹果 / 手机
红富士苹果 → 红富士 / 苹果
```

可以把名称字段的倒排结构理解为：

```text
苹果 → 含“苹果”词项的商品 ID
手机 → 含“手机”词项的商品 ID
```

实际底层结构还会保存词频、位置等信息；这张“词 → 文档”的表只是帮助理解检索方向。搜索文本也会经过分析，再用得到的词项查候选文档。

SmartCN 是官方提供的简体中文分析插件。它与课程中的 IK 不同，不应预期 `smartcn`、`ik_smart`、`ik_max_word` 得到同样的词项。本环境安装的是 SmartCN，直接复制 IK 分析器名称会失败。[SmartCN 文档](https://www.elastic.co/guide/en/elasticsearch/plugins/8.19/analysis-smartcn.html)

## 3. 搜“苹果手机”，为什么水果也会出现

现有商城查询的核心条件是：

```sql
WHERE name LIKE '%苹果手机%'
```

这要求名称中存在连续的“苹果手机”。在这组中文样例中，“苹果 智能 手机”不符合条件；MySQL 实际匹配还受排序规则和 `%`、`_` 通配符影响，不能把所有 LIKE 都简化成字节子串比较。

ES 的 `match` 会分析关键词。为了看到差异，再加入三件商品：

```http
POST /blog-es-goods/_bulk?refresh=wait_for
{"index":{"_id":"422"}}
{"id":422,"name":"苹果 智能 手机 256G","brief":"大容量，高清拍照","category_id":10,"brand_id":1,"price_cents":699900,"on_sale":true,"inventory_ready":true}
{"index":{"_id":"423"}}
{"id":423,"name":"红富士苹果 5斤","brief":"脆甜水果，产地直发","category_id":20,"brand_id":2,"price_cents":4990,"on_sale":true,"inventory_ready":true}
{"index":{"_id":"424"}}
{"id":424,"name":"水果礼盒","brief":"内含红富士苹果和香梨","category_id":20,"brand_id":2,"price_cents":9900,"on_sale":true,"inventory_ready":true}
```

### `match` 的 OR、AND 都不是连续子串判断

```http
GET /blog-es-goods/_search
{
  "query": {
    "match": { "name": "苹果手机" }
  },
  "sort": [{ "_score": "desc" }, { "id": "asc" }]
}
```

默认 OR 可以理解为“包含苹果或手机”。因此 421、422、423 都符合条件，水果命中并不是 ES 出错，而是查询允许只出现“苹果”。

改为 AND：

```http
GET /blog-es-goods/_search
{
  "query": {
    "match": {
      "name": { "query": "苹果手机", "operator": "and" }
    }
  },
  "sort": [{ "_score": "desc" }, { "id": "asc" }]
}
```

结果收敛到 421、422。AND 要求两个词都出现，不要求连在一起，也不要求按输入顺序出现。需要词序和位置约束时，再使用 `match_phrase` 等查询。[match 文档](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/query-dsl-match-query.html)

### `term` 精确匹配的是已索引词项

`term` 不会先帮你做全文分词。它适合品牌 ID、分类 ID、状态或 keyword 等精确条件。

| 查询 | 本例结果 | 原因 |
| --- | --- | --- |
| `term(name, 苹果手机)` | 空 | 名称里索引了“苹果”和“手机”，没有合并的这个词项 |
| `term(name, 苹果)` | 421、422、423 | 这些名称确实包含“苹果”词项 |
| `term(name.raw, 苹果手机 128G)` | 421 | keyword 子字段中是完整名称 |

所以，“精确”必须连同字段的索引方式一起理解。在 text 上发 term，不代表拿原始整段文字进行相等比较。[term 文档](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/query-dsl-term-query.html)

### 名称与简介一起查，再用过滤限制范围

```http
GET /blog-es-goods/_search
{
  "query": {
    "bool": {
      "must": [{
        "multi_match": {
          "query": "苹果手机",
          "fields": ["name^3", "brief"],
          "type": "best_fields",
          "operator": "and"
        }
      }],
      "filter": [
        { "term": { "category_id": 10 } },
        { "term": { "brand_id": 1 } },
        { "range": { "price_cents": { "gte": 500000, "lte": 650000 } } },
        { "term": { "on_sale": true } },
        { "term": { "inventory_ready": true } }
      ]
    }
  },
  "sort": [{ "_score": "desc" }, { "id": "asc" }]
}
```

这次只剩 421：属于手机分类和指定品牌，价格在 5000–6500 元之间，同时已经上架且库存准备完成。全文查询决定匹配和相关性；`filter` 判断结构化条件是否通过，不为这些条件增加得分。[Query/filter context](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/query-filter-context.html)

`name^3` 表示给名称字段的得分乘以 3。`best_fields` 默认取最佳字段的得分，不是把两个字段直接加起来。如果用 `operator: and`，要求所有词在至少一个字段中同时匹配；“苹果”只在名称、“手机”只在简介时，不能想当然地认为能命中。跨字段逐词组合是另一种查询需求。[multi_match 文档](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/query-dsl-multi-match-query.html)

字段加权也不等于“名称命中的商品永远排第一”。全文默认评分使用 BM25，会考虑字段中的词项频率、稀有程度和长度等因素。`_score` 用来比较同一次查询中的相关性，不是概率，也不是商品质量分。[Similarity 文档](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/index-modules-similarity.html)

### 40 条商品实验提供了什么证据

2026-10-02 的独立实验，把同一份 40 条合成商品分别导入 MySQL 8.0.46 与 ES 8.19.22。以下表格来自那份固定数据，**不是上面四件商品的结果**；对照关键词时未附加可售过滤。

| 关键词 | 名称 LIKE | 名称 match OR | 名称 match AND | 名称＋简介 multi_match OR |
| --- | ---: | ---: | ---: | ---: |
| 苹果 | 9 | 9 | 9 | 12 |
| 苹果手机 | 4 | 15 | 5 | 19 |
| 手机苹果 | 0 | 15 | 5 | 19 |
| 红富士苹果 | 1 | 9 | 1 | 12 |
| 不存在的火星商品 | 0 | 1 | 0 | 2 |

最后一行尤其值得保留：输入看起来像“肯定不存在”，但分词后包含“商品”，默认 OR 仍匹配到实验文档。“没有连续文本”与“没有任何匹配词项”不是同一个条件。

另一个字段权重对照中，31 号只在名称里出现“苹果”，32 号只在简介里出现“苹果”。从 `name, brief` 改为 `name^3, brief` 后，31 号分数从 2.0304 变为 6.0913，32 号保持 3.7159，排序发生反转。这些分数只针对当时固定语料和查询，不能作为新索引的预期常量。

实验支持的是搜索语义与权重行为。两种查询结果集合不同，又只有 40 条数据，不能据此写成“ES 比 LIKE 快多少倍”。[固定版本的实验代码与说明](https://github.com/qqawer/grpctest/tree/b46e30f2a5932958cca7daeb19818d82bcd3cb01/labs/elasticsearch)

## 4. 写入成功、搜索可见、批量成功是三件事

### 增删改查时，每条命令承诺了什么

下面的命令仍针对四件商品的小索引：

```http
GET /blog-es-goods/_doc/421

POST /blog-es-goods/_update/421?refresh=wait_for
{
  "doc": { "price_cents": 589900 }
}

DELETE /blog-es-goods/_doc/424?refresh=wait_for
```

`_update` 中的 `doc` 用于合并部分字段；向 `PUT /索引/_doc/ID` 发送一个只含价格的新文档，则会用它替换原文档，其他字段不会自动保留。`_create/ID` 可用于只允许新建、已存在时返回冲突的场景。[Update API](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docs-update.html)

按 ID 的 Get API 默认是实时读取。`_search` 读取的则是搜索可见的索引视图：即使写入已确认，新的内容也可能要等 refresh 才能搜到。[Get API](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docs-get.html)

Lucene 通过打开新的 segment 让变更进入搜索视图。这个 refresh 过程不等同于一次完整磁盘提交，也不应与 flush 或业务数据库事务混为一谈。[近实时搜索](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/near-real-time.html)

| 写入选项 | 用来表达什么 |
| --- | --- |
| 默认 `refresh=false` | 本次请求不额外要求刷新，不等于禁止后续自动刷新 |
| `refresh=wait_for` | 等待一次使本次变更可搜索的刷新，再返回 |
| `refresh=true` | 主动刷新相关分片，频繁使用会增加成本 |

实验为了稳定观察“GET 能读到、搜索暂时看不到”，曾临时把专用索引的自动刷新关闭，再显式 `_refresh`，最后恢复 1 秒。它证明了可见性差别，不是在测正常刷新延迟。也不要在关闭自动刷新后直接等待 `wait_for`，却没有其他刷新来源。[refresh 参数](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docs-refresh.html)

### Bulk 的 HTTP 200 还需要继续往里看

前面的 Bulk 使用 NDJSON：每行一个 JSON，`index` 动作之后紧跟文档行，最后一行也要有换行。`delete` 动作则只有动作行。

40 条实验还做过一个小故障：一条正常商品，另一条把整数价格写成 `"invalid"`。请求返回 HTTP 200，但响应中 `errors` 为 true；正常项状态 201，错误项状态 400。

因此，批量导入至少检查三层：请求是否成功、`errors` 是否为 true、每个 `items` 的状态与原因。对字段类型错误，应修正数据或映射后再补入，不能无限原样重试。一次 Bulk 中，其他项成功的结果不会因为一项失败自动回滚。[Bulk API](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docs-bulk.html)

## 5. MySQL 已有商品，Go 程序怎样把它们写入 ES

前面手写 JSON，是为了看清 ES 收到什么。换成商城以后，JSON 的来源变成数据库查询结果，ES 不会因为安装完成就自己去读 MySQL。

下面是计划中的全量导入流程，尚未接入当前商城：

```text
读取一批 MySQL 商品
    → 选择名称、简介、分类、品牌、价格、可售状态等字段
    → 转成 ES 商品文档
    → 用商品 ID 作为 _id，调用 Bulk
    → 检查每项结果，记录失败 ID
    → 继续下一批，最后核对数量与样本内容
```

完整图片列表、订单信息、实际库存数量，不必因为“有一张商品表”就全部复制到 ES。哪些字段进入文档，取决于检索、过滤和排序需要。MySQL 仍保存完整业务资料。

读取数据可以按主键分批，核心 SQL 类似下面这样；它是导入设计示意，不是已经上线的任务：

```sql
SELECT id, name, goods_brief, category_id, brands_id,
       shop_price, on_sale, inventory_ready
FROM goods
WHERE id > ? AND deleted_at IS NULL
ORDER BY id
LIMIT 100;
```

每批记录最后一个 ID，再读取下一批。这样不需要一次把全表加载进内存。但扫描越过某个 ID 后，该商品又发生修改，不会因为“分批扫描”就自动补回来。学习环境可以暂停商品写入后导入；持续写入的系统则需要额外的变更补齐策略。

金额也是转换边界：文章样例直接使用整数分，而商城现有 `shop_price` 的类型和单位需要单独核对。不能把一个历史浮点价格随手乘 100、截断，就宣称金额转换正确；必须明确舍入规则并核对样本。

### Go 客户端把 DSL 发送给同一个 ES API

Kibana 和 Go 并没有两套搜索语言。前者让人手写请求，后者由程序生成请求。

下面是一个可独立运行的 Go 搜索示例，读取本文创建的 `blog-es-goods`。它使用官方客户端的底层请求接口，把 JSON 原样传给 ES，方便与 Dev Tools 对照。它只演示搜索，不会读取 MySQL，也不是商城接口实现。

```go
package main

import (
    "context"
    "fmt"
    "io"
    "log"
    "net/http"
    "strings"
    "time"

    "github.com/elastic/go-elasticsearch/v8"
)

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()

    es, err := elasticsearch.NewBaseClient(elasticsearch.Config{
        Addresses: []string{"http://127.0.0.1:9201"},
    })
    if err != nil {
        log.Fatal(err)
    }
    defer es.Close(context.Background())

    body := `{
      "query": {"match": {"name": {"query": "苹果手机", "operator": "and"}}},
      "sort": [{"_score": "desc"}, {"id": "asc"}]
    }`
    req, err := http.NewRequestWithContext(
        ctx, http.MethodPost, "/blog-es-goods/_search", strings.NewReader(body),
    )
    if err != nil {
        log.Fatal(err)
    }
    req.Header.Set("Content-Type", "application/json")

    res, err := es.Perform(req)
    if err != nil {
        log.Fatal(err)
    }
    defer res.Body.Close()
    data, err := io.ReadAll(res.Body)
    if err != nil {
        log.Fatal(err)
    }
    if res.StatusCode >= 300 {
        log.Fatalf("ES HTTP %d: %s", res.StatusCode, data)
    }
    fmt.Println(string(data))
}
```

保存为独立目录中的 `main.go`，本例验证使用 Go 1.25.6：

```bash
go mod init es-blog-demo
go get github.com/elastic/go-elasticsearch/v8@v8.19.7
go run .
```

示例查询里的关键词是固定字符串。接收用户输入时，应把关键词放进 Go 结构体或 map，再用 `json.Marshal` 编码，不要把用户输入直接拼进 JSON 字符串。在实际服务中还要解析 `timed_out`、分片失败和命中结果，并沿用上游请求的取消信号；HTTP 200 本身不足以代表完整查询成功。

客户端版本跟随所选 ES 系列，不直接复制教程中的旧 `olivere/elastic/v7` 依赖。开启认证/TLS 的部署还需要配置相应身份凭据和 CA；这里使用本地实验连接方式。[官方 Go 8.19 连接说明](https://www.elastic.co/guide/en/elasticsearch/client/go-api/8.19/connecting.html)

## 6. 搜索框怎样经过后端，再返回商品卡片

当前前端已经会把搜索词作为 `q` 参数发送给商品接口。当前商品 RPC 仍执行 MySQL LIKE。下面是计划接通 ES 后的完整查询路径：

```text
搜索框输入“苹果”
    → GET /g/v1/store/goods?q=苹果
    → goods-web：读取 q，调用 GoodsList RPC
    → goods RPC：构建全文查询和过滤条件，请求 ES
    → ES：返回候选商品与相关性顺序，例如 [421, 422]
    → goods RPC：按 ID 读取 MySQL 当前商品资料
    → 检查仍可售，恢复 ES 顺序，组织接口响应
    → goods-web 返回 JSON
    → 前端渲染商品卡片
```

浏览器继续调用商城 API。ES 地址、索引名称和查询 DSL 由后端管理，Kibana 也不在这条用户搜索调用链里。

这个设计选择回读 MySQL，是为了取得当前资料，并再次校验下架、删除、库存准备等业务条件。ES 的候选结果可能有延迟，不能因为它命中了某件商品，就忽略 MySQL 当前状态。下单时仍需独立校验价格和库存；列表查询不能代替成交校验。

上游 mxshop 的 `GoodsList` 已展示“查 ES → 取 ID → 查 MySQL”的思路；当前项目接入时仍需处理下面这些边界，不能直接照搬。[上游参考代码](https://github.com/iceymoss/mxshop/blob/58142016702831ed31a62b9ece431c935a24ba04/mxshop_srvs/goods_srv/handler/goods.go)

### 空结果与排序都需要显式处理

如果 ES 返回空 ID 集合，后端应直接返回空列表。不能把空集合交给 ORM 后，让它意外丢掉筛选条件，变成查询全部商品。

即使 MySQL 使用 `WHERE id IN (421, 422)`，返回顺序也不保证与列表里的顺序相同。可以先把回读结果整理成 `ID → 商品`，再按 ES 的 ID 顺序组装响应。同分时使用唯一的商品 ID 作为次级排序，有助于固定数据下的结果稳定。

### 页码、总数与业务可见性不能混为一谈

`from` 是偏移量，不是页码。第 2 页、每页 12 条，对应：

```text
from = (2 - 1) × 12 = 12
size = 12
```

但如果 ES 找到 12 条，回读 MySQL 后发现其中 3 条已下架，这页最终只有 9 条。即使设置 `track_total_hits: true` 得到精确的 ES 命中数，也不等于精确的当前可售商品总数。

因此接入前要决定接口如何表达短页、是否补查、total 的含义，以及前端如何展示。文档持续变化时，普通 `from/size` 加次级排序也不能保证跨页快照一致；需要更强的一致翻页或深分页时，再考虑 `search_after` 与 PIT。它们也不会自动解决 ES 与 MySQL 两份数据之间的延迟。[官方分页说明](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/paginate-search-results.html)

本项目现有前端对 `total` 和分页范围有校验，所以这是接口合同问题，不能只换掉后端的一行查询。

## 7. 第一次导入以后，商品变化由谁同步

全量导入只是起点。商品创建、改名、改价、库存准备完成、上下架和删除，都可能改变搜索副本。

直接在保存 MySQL 后调用一次 ES，会遇到明确的故障窗口：MySQL 已经提交，ES 请求却失败了。只打印日志，进程重启后可能没有任何记录提醒系统补写。MySQL 事务也无法单独保证另一个系统里的 ES 请求一并成功。

教学计划采用的最小方案，是把待同步工作先保存在数据库中：

```text
同一个 MySQL 事务
    ├── 保存商品变更
    └── 保存该商品的待同步记录
                 ↓ 提交
后台任务读取商品最新状态
    → 写入或删除对应 ES 文档
    → 成功后确认任务；失败则保留并重试
```

这是后续阶段的设计，不是本次实验已经验证的能力。实现时至少还要回答三个问题：

- 同一商品连续变更，怎样避免较慢的旧任务覆盖较新的状态？需要明确串行处理或版本约束。
- 任务 A 执行期间又产生任务 B，确认 A 时怎样避免把 B 一起清掉？需要区分处理的版本或任务代次。
- 商品删除后，较早的更新任务怎样避免重新创建它？需要明确最新状态读取、删除与并发的顺序规则。

固定 `_id` 可以避免重复商品，解决不了这些时序问题。“失败会重试”也必须通过停止 ES、重启任务进程、恢复服务的实验来证明，不能只凭一张任务表下结论。

ES 暂时不可用时，计划要求返回明确错误，并保留可控制的回滚路径。静默换成 LIKE 会改变搜索范围和排序，前面那张对照表已经说明了原因。

## 8. 从语法练习走到商城接入，还需要哪些验证

按教学计划，工作顺序应当对应逐步增加的承诺：

| 阶段 | 要完成的事 | 能证明什么 |
| --- | --- | --- |
| 0：环境 | 固定版本，启动 ES/Kibana，确认资源与挂载 | 本地实验可用 |
| 1：搜索实验 | 分词、查询、过滤、排序、增删改和 Bulk | 能解释命中原因及写入可见性 |
| 2：商品导入 | 确定正式字段，批量导入，核对失败项与样本 | ES 中存在可核对的商品副本 |
| 3：变更同步 | 验证失败保留、恢复、重启和并发顺序 | 已提交变更能够在约定条件下收敛 |
| 4：商城接入 | 处理空结果、排序、可售检查、分页与错误 | 搜索框得到符合业务合同的结果 |
| 5：验收 | 组合查询、同步故障、迟到任务和删除恢复检查 | 这条商城搜索路径在所测场景中正确 |

本文整理时，前两阶段的环境和自动化实验已完成；后四阶段保持待实施。2026-10-05，本文四件商品的 API 示例与 Go 查询程序已在临时索引中验证通过：OR 命中 421、422、423，AND 命中 421、422，组合过滤只命中 421；Go 程序同样返回 421、422。验证后已删除临时索引，原实验仍保留 40 条商品。这些结果验证了文章示例，商城接入仍需后续实施。

课程提供了学习顺序，官方文档用来核对版本语义。旧教程出现自定义 mapping type 时，需要改成 ES 8 使用的无类型接口；路径中的 `_doc` 不表示还可以创建一个自定义 type 来分类商品。[mapping types 移除说明](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/removal-of-types.html)

当搜索框终于能返回商品，真正接通的是两条路径：一条持续把业务事实转换成搜索副本，另一条把用户意图转换成检索条件，再把候选结果还原成当前可用的商品。基础语法提供了操作工具，而这两条路径决定了搜索功能能否解释清楚、检查清楚，并在商品变化后继续正确工作。

## 参考与复现入口

- [语雀：Elasticsearch 学习章节入口](https://www.yuque.com/bobby-zpcyu/lp7nfv/yz73ec)与[ES 集成到 mxshop_srvs](https://www.yuque.com/bobby-zpcyu/lp7nfv/upzldd)：学习路线来源，安装和 API 使用本文核对的版本。
- [实验 README](https://github.com/qqawer/grpctest/blob/b46e30f2a5932958cca7daeb19818d82bcd3cb01/labs/elasticsearch/README.md)、[实验脚本](https://github.com/qqawer/grpctest/blob/b46e30f2a5932958cca7daeb19818d82bcd3cb01/labs/elasticsearch/lab.py)、[40 条合成商品](https://github.com/qqawer/grpctest/blob/b46e30f2a5932958cca7daeb19818d82bcd3cb01/labs/elasticsearch/products.ndjson)：2026-10-02 对照实验的固定版本材料。
- [当前商品查询代码](https://github.com/qqawer/grpctest/blob/b46e30f2a5932958cca7daeb19818d82bcd3cb01/goods_srv/handler/goods.go)：本文记录时仍使用 MySQL LIKE。
- [官方 Go 客户端 v8.19.7](https://github.com/elastic/go-elasticsearch/tree/v8.19.7)：本次使用的客户端版本。

复现 40 条实验时，进入实验目录按 `analyze → seed → search → writes` 执行；`seed` 会重建它自己的实验商品索引。本文的 `blog-es-goods` 单独保存，四件商品的查询示例应在改价、删除示例之前执行；重新执行写入步骤可恢复对应文档，已存在的索引不用重复创建。
