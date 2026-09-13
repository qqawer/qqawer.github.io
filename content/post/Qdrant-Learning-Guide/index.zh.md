---
title: "Qdrant 学习笔记：从 Docker 持久化到混合检索"
description: "结合 Qdrant Dashboard 的九篇教程，用可运行的请求解释向量、过滤、全文索引、稀疏向量、RRF 与多租户，并接回本地 Python RAG 练习。"
date: 2026-09-13
slug: "qdrant-learning-guide"
categories:
    - Documentation
tags:
    - Qdrant
    - RAG
    - Docker
    - 向量数据库
    - 学习笔记
toc: true
---

## 从已经跑通的 RAG 开始

已经知道“切片 → embedding → 召回 → 重排 → 生成答案”之后，学习 Qdrant 要回答一个具体问题：**把片段存进数据库以后，怎样反复查它、限制查询范围，并在重启后继续使用？**

本文以本地 Qdrant **v1.19.1** 的 Dashboard 九篇教程为线索，整理于 2026-09-13。示例中的星球和恐龙都是演示数据，手写向量只用于观察数据库行为，不代表真实模型理解了这些内容。

| 教程 | 要弄懂的问题 | 当前学习优先级 |
| --- | --- | --- |
| Quickstart | 一条向量记录长什么样，怎么按相似度找它？ | 先动手 |
| Load Content | 已经做好的向量数据怎么导入？ | 理解快照 |
| Basic Filtering | 怎样只查某一类数据？ | 先动手 |
| Advanced Filtering | 数组里多个条件必须属于同一项，怎么表达？ | 遇到数组时练 |
| Full-text Filtering | 包含某些词，与意思相近有什么区别？ | 做一次对照 |
| Multivectors | 一个片段为什么会有多条向量？ | 先理解 |
| Sparse Vectors | 稀疏向量怎样计算匹配分数？ | 为混合检索打基础 |
| Hybrid Search | 两路召回怎样合成一个排序？ | 下一次检索实验 |
| Multitenancy | 多个人的笔记和记忆怎样分开查？ | 长期记忆会用到 |

这些教程覆盖数据库这一层。它们不会自动完成笔记切片、用户偏好提取或 LLM 回答。

## 先把 Docker、目录挂载和网页连起来

### 使用项目里的 Compose 配置

本地练习项目名为 `py-learning`。进入项目目录；如果保存位置不同，调整第一行：

```bash
cd ~/Downloads/py-learning
mkdir -p data/qdrant_storage
```

项目根目录的 `compose.yaml` 内容如下。已经有这个文件时，直接使用现有配置：

```yaml
name: py-learning

services:
  qdrant:
    image: qdrant/qdrant:v1.19.1
    ports:
      - "127.0.0.1:6333:6333"
    volumes:
      - ./data/qdrant_storage:/qdrant/storage
    restart: unless-stopped
```

在 Docker Desktop 已启动的情况下运行：

```bash
docker compose up -d qdrant
docker compose ps
curl --fail http://127.0.0.1:6333/readyz
```

然后打开 [Qdrant Dashboard](http://127.0.0.1:6333/dashboard)。本文的 `127.0.0.1` 链接都指向**阅读者自己的电脑**，需要本机服务运行，不能通过它访问别人的数据库。

| 配置 | 具体含义 |
| --- | --- |
| `image` | 使用固定版本的 Qdrant 镜像，方便复现实验 |
| `127.0.0.1:6333:6333` | 本机 6333 端口转发到容器 6333，仅本机访问 |
| `./data/qdrant_storage` | 本机保存数据库文件的目录，相对于 Compose 文件 |
| `/qdrant/storage` | Qdrant 在容器内使用的存储目录 |
| `restart: unless-stopped` | Docker 运行时按此策略恢复服务；手动停止后不会立即重启 |

这里挂载的是**整个目录**。数据库会创建多份内部文件，不能用一个空白 `.txt` 文件替代。6333 提供 REST API 和网页；当前练习使用 HTTP，不需要另外映射 gRPC 的 6334 端口。参见 [Qdrant 本地启动说明](https://qdrant.tech/documentation/quickstart/) 和 [Docker bind mount 文档](https://docs.docker.com/engine/storage/bind-mounts/)。

### 平时要用的命令

以下命令都在 `compose.yaml` 所在目录执行：

```bash
# 查看最近日志
docker compose logs --tail 50 qdrant

# 停止，保留容器和挂载目录
docker compose stop qdrant

# 再次启动
docker compose up -d qdrant

# 重启服务
docker compose restart qdrant
```

如果要验证“删除容器后数据是否还在”，可以依次执行下面两条。`down` 会短暂中断服务，并删除此 Compose 项目的容器和网络；本例的挂载目录会保留：

```bash
docker compose down
docker compose up -d qdrant
```

检查实际挂载，而不是只看配置文件：

```bash
docker inspect py-learning-qdrant-1 --format '{{json .Mounts}}'
```

应看到 `Type` 为 `bind`，`Source` 指向项目的 `data/qdrant_storage`，`Destination` 为 `/qdrant/storage`。项目的 `.gitignore` 应包含下面一行，避免把数据库内部文件提交到 Git：

```gitignore
/data/qdrant_storage/
```

**持久化表示数据能跨进程、跨容器生命周期保存，不表示已经有备份。** 删除这个本机目录仍会丢失数据。备份可使用后文提到的快照；运行中的数据库目录也不适合随意复制后当作一致性备份。

### 命名卷也是持久化，和目录挂载有什么区别？

| 保存方式 | 数据在哪里 | 退出或重建之后 |
| --- | --- | --- |
| Python 中的 `location=":memory:"` | 当前 Python 进程的内存 | 进程退出后消失 |
| Docker 命名卷 | Docker 管理的存储区域 | 容器删除后通常仍在；显式删除卷会丢失 |
| 当前 bind mount | 项目的 `data/qdrant_storage` | 新容器重新挂载同一目录即可继续使用 |

如果选择命名卷，Compose 的相关部分可以写成：

```yaml
services:
  qdrant:
    image: qdrant/qdrant:v1.19.1
    ports:
      - "127.0.0.1:6333:6333"
    volumes:
      - qdrant_storage:/qdrant/storage
    restart: unless-stopped

volumes:
  qdrant_storage:
```

这是另一种配置方案，**切换配置不会自动搬运已有数据**。从命名卷改成空目录后看到空库，通常是挂载位置换了；需要先做快照恢复或停机迁移。`docker compose down -v` 会额外删除该项目声明的非外部命名卷，不要把它当成普通停止命令。

本次 Mac 目录挂载实际启动时出现过：

```text
Unrecognized filesystem - cannot guarantee data safety
```

迁移后的数据读取校验通过，但这不能证明该共享文件系统长期兼容。保存重要数据时应使用受支持的存储；本地也可以选择 Docker 管理的命名卷。具体限制见 [Qdrant 文件系统错误说明](https://qdrant.tech/documentation/operations/common-errors/#incompatible-file-system)。

### 不使用 Compose 时的等价启动方式

下面是 `docker run` 的独立替代方案，**与前面的 Compose 二选一**；不要同时占用本机 6333 端口。在项目目录运行：

```bash
docker run -d \
  --name qdrant-study \
  --restart unless-stopped \
  -p 127.0.0.1:6333:6333 \
  --mount "type=bind,source=$(pwd)/data/qdrant_storage,target=/qdrant/storage" \
  qdrant/qdrant:v1.19.1
```

其中 `-d` 表示后台运行，`--mount` 明确指定本机目录与容器目录的映射。对应的停止和启动命令是 `docker stop qdrant-study`、`docker start qdrant-study`。两种启动方式可以指向同一份数据，但不能让两个数据库进程同时读写同一个存储目录。

## 看懂网页里的请求：Collection、Point、Vector、Payload

接下来标记为 `http` 的代码块，应复制到 Dashboard 的 **Console** 执行，每次执行一个请求。它们不是 Python 代码，也不能直接粘贴到终端。终端使用的是前面的 `bash` 命令。

本文为练习集合添加 `learn_` 前缀，避免与已有的 `study_notes` 混在一起；部分数据作了缩减。每节按“创建 → 写入 → 查询”的顺序运行。已经创建过同名集合时，跳过创建步骤；同 ID 的写入是更新，不会自动增加新记录。

| 概念 | 在笔记 RAG 中怎么理解 |
| --- | --- |
| Collection | 一组按相应向量配置存放的数据，例如 `study_notes` |
| Point | 一条记录；当前练习中对应一个 chunk |
| ID | Point 的唯一标识，可用无符号整数或 UUID |
| Vector | embedding 生成的数字，用来计算相似度 |
| Payload | JSON 格式的正文、来源、用户 ID 等附加信息 |

向量负责比较相似度，payload 让程序拿回可读内容，也提供过滤字段。返回一个相似点，只说明它在当前检索规则下靠前，不等于它一定能回答问题。

## 1. Quickstart：写入向量，然后看召回分数

对应 [本地 Quickstart 教程](http://127.0.0.1:6333/dashboard#/tutorial/quickstart)。

### 创建一个四维集合

```http
PUT /collections/learn_star_charts
{
  "vectors": {
    "size": 4,
    "distance": "Dot"
  }
}
```

`size: 4` 要求每条向量包含四个数字，不是只能保存四条记录。`Dot` 表示按点积比较向量。我们的中文笔记模型输出 **512 维**，不能直接塞进这个四维集合。

### 写入五条记录

```http
PUT /collections/learn_star_charts/points?wait=true
{
  "points": [
    {"id": 1, "vector": [0.05, 0.61, 0.76, 0.74], "payload": {"colony": "Mars"}},
    {"id": 2, "vector": [0.19, 0.81, 0.75, 0.11], "payload": {"colony": "Jupiter"}},
    {"id": 3, "vector": [0.36, 0.55, 0.47, 0.94], "payload": {"colony": "Venus"}},
    {"id": 4, "vector": [0.18, 0.01, 0.85, 0.80], "payload": {"colony": "Moon"}},
    {"id": 5, "vector": [0.24, 0.18, 0.22, 0.44], "payload": {"colony": "Pluto"}}
  ]
}
```

`wait=true` 让请求等待写入操作完成，方便紧接着查询。这里的数字由教程手工给定，没有下载或运行 embedding 模型。

### 查询最相似的三条

```http
POST /collections/learn_star_charts/points/query
{
  "query": [0.2, 0.1, 0.9, 0.7],
  "limit": 3,
  "with_payload": true
}
```

教程原页使用 `/points/search` 和 `vector` 字段；本文统一使用 Query API，即 `/points/query` 和 `query` 字段。不要只改 URL 却保留另一套请求体。

预期排名如下，浮点显示可能有细小差异：

| 排名 | ID / 名称 | Dot 分数 |
| --- | --- | --- |
| 1 | 4 / Moon | 1.362 |
| 2 | 1 / Mars | 1.273 |
| 3 | 3 / Venus | 1.208 |

以 Moon 为例，分数是对应位置相乘再求和：

```text
0.2×0.18 + 0.1×0.01 + 0.9×0.85 + 0.7×0.80 = 1.362
```

所以，**召回本身就有分数**。本例使用 Dot，分数越大越靠前，超过 1 很正常；它不是“136.2% 可信”。当前笔记集合用的是 Cosine，不应把这里的 Dot 分数当成笔记检索阈值。

`with_payload: true` 请求返回可读信息；需要同时查看向量时再加 `with_vector: true`。完整字段见 [Query API](https://api.qdrant.tech/api-reference/search/query-points)。

## 2. Load Content：恢复一份已经做好向量的快照

对应 [本地 Load Content 教程](http://127.0.0.1:6333/dashboard#/tutorial/loadcontent)。这一节可以先阅读，远程快照不是完成后面练习的前置条件。

```http
PUT /collections/learn_midjourney/snapshots/recover
{
  "location": "http://snapshots.qdrant.io/midlib-v1.16.0.snapshot"
}
```

请求告诉 Qdrant 服务端下载并恢复教程提供的快照。容器需要能访问该地址；下载量、服务端版本与快照兼容性也会影响恢复结果。

恢复完成后可以统计记录数：

```http
POST /collections/learn_midjourney/points/count
{
  "exact": true
}
```

教程给出的这份数据是 **5,417 条、512 维、Cosine**。这是教程的数据说明；本文没有下载恢复这份远程快照，也没有把该条数当成本机实测结果。

快照和 Markdown 的导入流程不同：

```text
原始笔记：读取文件 → 切片 → embedding → 写入 Qdrant
数据库快照：恢复已经保存的配置、向量和 payload 等数据
```

即使这份数据与我们的 BGE 模型都是 512 维，也不能推断它们可以互相查询。**维度一致只满足形状要求，模型和编码方式还必须兼容。**

恢复快照也说明了备份的用途：数据量大时，不必每次都从原始文档重新计算向量。自己的集合可以通过快照 API 创建备份，再下载保存；详细范围和恢复限制见 [Qdrant 快照文档](https://qdrant.tech/documentation/snapshots/)。

## 3. Basic Filtering：先规定“哪些记录有资格参与”

对应 [本地 Basic Filtering 教程](http://127.0.0.1:6333/dashboard#/tutorial/filteringbeginner)。

### 准备可以过滤的字段

```http
PUT /collections/learn_terraforming
{
  "vectors": {"size": 4, "distance": "Dot"}
}
```

```http
PUT /collections/learn_terraforming/points?wait=true
{
  "points": [
    {"id": 1, "vector": [0.1, 0.2, 0.3, 0.4], "payload": {"land": "forest", "color": "green", "life": true, "humidity": 40}},
    {"id": 2, "vector": [0.2, 0.3, 0.4, 0.5], "payload": {"land": "lake", "color": "blue", "life": true, "humidity": 100}},
    {"id": 3, "vector": [0.3, 0.4, 0.5, 0.6], "payload": {"land": "steppe", "color": "green", "life": false, "humidity": 25}},
    {"id": 4, "vector": [0.4, 0.5, 0.6, 0.7], "payload": {"land": "desert", "color": "red", "life": false, "humidity": 5}},
    {"id": 5, "vector": [0.5, 0.6, 0.7, 0.8], "payload": {"land": "marsh", "color": "black", "life": true, "humidity": 90}},
    {"id": 6, "vector": [0.6, 0.7, 0.8, 0.9], "payload": {"land": "cavern", "color": "black", "life": false, "humidity": 15}}
  ]
}
```

给过滤字段创建 payload 索引。下面三个请求分别执行：

```http
PUT /collections/learn_terraforming/index?wait=true
{
  "field_name": "color",
  "field_schema": "keyword"
}
```

```http
PUT /collections/learn_terraforming/index?wait=true
{
  "field_name": "life",
  "field_schema": "bool"
}
```

```http
PUT /collections/learn_terraforming/index?wait=true
{
  "field_name": "humidity",
  "field_schema": {"type": "integer", "range": true}
}
```

`keyword` 适合颜色、用户 ID 这类精确值；`bool` 对应真假；整数范围索引用于湿度区间。它们帮助数据库高效筛选 payload，和按向量相似度查找用到的索引不是同一个东西。

小型本地数据在没有字段索引时也可能正常过滤，不应理解成“没建索引就必定查不到”。但数据量变大后性能会受影响，开启严格模式时还可能限制未索引字段的过滤。

### 用 must 表达“同时满足”

```http
POST /collections/learn_terraforming/points/scroll
{
  "filter": {
    "must": [
      {"key": "life", "match": {"value": true}},
      {"key": "color", "match": {"value": "green"}}
    ]
  },
  "limit": 10,
  "with_payload": true,
  "with_vector": false
}
```

返回 ID 1：森林既有生命，又是绿色的。

注意这里是 **scroll**：按条件浏览记录，没有输入问题向量，因此没有“和问题有多相似”的排序。这里的 `limit` 是一页最多返回几条；还有数据时，使用响应里的 `next_page_offset` 作为下一次的 `offset` 继续翻页。

可以保留上面请求的其他部分，替换 `filter` 做以下对照。表格中是完整的 `filter` 值，但不是独立 HTTP 请求：

| 筛选目标 | `filter` 的值 | 本组数据中符合的 ID |
| --- | --- | --- |
| 黑色 | `{"must":[{"key":"color","match":{"value":"black"}}]}` | 5、6 |
| 无生命，或者黑色 | `{"should":[{"key":"life","match":{"value":false}},{"key":"color","match":{"value":"black"}}]}` | 3、4、5、6 |
| 排除无生命 | `{"must_not":[{"key":"life","match":{"value":false}}]}` | 1、2、5 |
| 湿度恰好 40 | `{"must":[{"key":"humidity","range":{"gte":40,"lte":40}}]}` | 1 |

`must` 是都满足；`should` 是至少一个满足；`must_not` 是其中条件都不能满足。`gte/lte` 包含边界，`gt/lt` 不包含。上表“排除 false”和“等于 true”在当前所有记录都有布尔字段时结果相同，不能直接推到缺失字段等其他数据情况。

### 把过滤与向量检索放在同一次请求里

```http
POST /collections/learn_terraforming/points/query
{
  "query": [0.2, 0.1, 0.9, 0.7],
  "filter": {
    "must": [{"key": "color", "match": {"value": "black"}}]
  },
  "limit": 2,
  "with_payload": true
}
```

现在只让 ID 5、6 参与匹配，再按它们与查询向量的相似度返回结果。可以从逻辑上理解为“先限定范围，再找相似”，实际执行计划由 Qdrant 决定。

迁移到笔记场景，就是“只查某个用户、某份文件、某个章节里的相关内容”。过滤不会重新生成 embedding；它约束的是哪些记录可以被返回。进一步阅读 [Qdrant Filtering](https://qdrant.tech/documentation/concepts/filtering/)。

## 4. Advanced Filtering：多个条件必须落在同一个数组元素上

对应 [本地 Advanced Filtering 教程](http://127.0.0.1:6333/dashboard#/tutorial/filteringadvanced)。这一节值得记住的不是更复杂的语法，而是**普通数组匹配可能把不同元素的属性拼在一起**。

### 用两只恐龙观察差别

```http
PUT /collections/learn_dinosaurs
{
  "vectors": {"size": 4, "distance": "Dot"}
}
```

```http
PUT /collections/learn_dinosaurs/points?wait=true
{
  "points": [
    {
      "id": 1,
      "vector": [0.1, 0.2, 0.3, 0.4],
      "payload": {
        "name": "t-rex",
        "diet": [
          {"food": "leaves", "likes": false},
          {"food": "meat", "likes": true}
        ]
      }
    },
    {
      "id": 2,
      "vector": [0.2, 0.3, 0.4, 0.5],
      "payload": {
        "name": "diplodocus",
        "diet": [
          {"food": "leaves", "likes": true},
          {"food": "meat", "likes": false}
        ]
      }
    }
  ]
}
```

创建两个数组字段索引：

```http
PUT /collections/learn_dinosaurs/index?wait=true
{
  "field_name": "diet[].food",
  "field_schema": "keyword"
}
```

```http
PUT /collections/learn_dinosaurs/index?wait=true
{
  "field_name": "diet[].likes",
  "field_schema": "bool"
}
```

先试普通过滤：

```http
POST /collections/learn_dinosaurs/points/scroll
{
  "filter": {
    "must": [
      {"key": "diet[].food", "match": {"value": "meat"}},
      {"key": "diet[].likes", "match": {"value": true}}
    ]
  },
  "with_payload": true
}
```

**两条记录都会匹配。** 梁龙的某一项 `food` 是 `meat`，另一项 `likes` 是 `true`；两项分别满足了两个条件，但并不表示它喜欢肉。

### nested 限定为同一个元素

```http
POST /collections/learn_dinosaurs/points/scroll
{
  "filter": {
    "must": [
      {
        "nested": {
          "key": "diet",
          "filter": {
            "must": [
              {"key": "food", "match": {"value": "meat"}},
              {"key": "likes", "match": {"value": true}}
            ]
          }
        }
      }
    ]
  },
  "with_payload": true
}
```

这次只返回 ID 1。进入 `diet` 的 nested 范围以后，内部字段写 `food`、`likes`，要求同一个对象同时满足条件。

这类结构也会出现在“一个商品有多种规格，每种规格有自己的价格与库存”中。只要希望某个规格同时满足价格和库存条件，就要考虑是否需要 nested。

原教程还展示了 `has_id`。它限制的是整个 Point 的 ID，不能放在 nested 的子过滤器中；需要时与 nested 并列放在外层 `must`。

## 5. Full-text Filtering：匹配词，不是理解句子的意思

对应 [本地 Full-text Filtering 教程](http://127.0.0.1:6333/dashboard#/tutorial/filteringfulltext)。为便于观察，下面把原教程缩成两条短文本，并使用独立集合。

```http
PUT /collections/learn_text_charts
{
  "vectors": {"size": 4, "distance": "Dot"}
}
```

```http
PUT /collections/learn_text_charts/points?wait=true
{
  "points": [
    {
      "id": 1,
      "vector": [0.05, 0.61, 0.76, 0.74],
      "payload": {"colony": "Mars", "description": "Mars has a cold desert climate."}
    },
    {
      "id": 4,
      "vector": [0.18, 0.01, 0.85, 0.80],
      "payload": {"colony": "Moon", "description": "The Moon could host colonies in underground caves."}
    }
  ]
}
```

### 没有全文索引时，先观察子串匹配

```http
POST /collections/learn_text_charts/points/scroll
{
  "filter": {
    "must": [{"key": "description", "match": {"text": "host colonies"}}]
  },
  "with_payload": true
}
```

在允许未索引过滤的本地配置下，这段连续子串能匹配 Moon。若严格模式拒绝此查询，先完成下一步索引，再继续实验。

### 建立全文索引后，按分词结果匹配

```http
PUT /collections/learn_text_charts/index?wait=true
{
  "field_name": "description",
  "field_schema": {
    "type": "text",
    "tokenizer": "word",
    "lowercase": true
  }
}
```

`type: text` 表示全文索引；`word` 是本例采用的分词方式；`lowercase` 让大小写归一化。原页面的文字还提到 token 长度范围，但其展示的 JSON 没有配置 `min_token_len` 或 `max_token_len`，不能把那段说明当成这份配置已经设置了长度限制。

现在换一个词序查询：

```http
POST /collections/learn_text_charts/points/scroll
{
  "filter": {
    "must": [{"key": "description", "match": {"text": "caves colonies"}}]
  },
  "with_payload": true
}
```

仍然能匹配 Moon：原句里并没有连续出现 `caves colonies`，但索引后的文本包含这两个词。这里的 `match.text` 要求查询中的词都匹配，不要求它们按查询顺序紧挨着出现。

| 能力 | 主要判断什么 |
| --- | --- |
| `keyword` + `match.value` | 字段值是否精确匹配，例如 `user_id` |
| 全文索引 + `match.text` | 文本是否符合查询词条件 |
| Dense 向量检索 | 模型编码后的语义表示是否相近 |
| 稀疏检索，例如 BM25 表示 | 按稀疏特征权重计算并排序 |

**全文过滤返回的是“符合条件的记录”，这一步不自动产生 BM25 排名。** 本例也没有配置词干还原，不应想当然地认为 `caves` 和 `cave` 必定等价。中文笔记需要另外观察分词效果，不能仅凭这个英文示例判断检索质量。

## 6. Multivectors：一个 Point 存一组向量

对应 [本地 Multivectors 教程](http://127.0.0.1:6333/dashboard#/tutorial/multivectors)。原页使用 ColBERT 场景，下面改成可以手算的示例：**每条向量依然是四维，只让前两维有非零值。** 向量值使用浮点数表示。

```http
PUT /collections/learn_multivectors
{
  "vectors": {
    "size": 4,
    "distance": "Dot",
    "multivector_config": {"comparator": "max_sim"}
  }
}
```

```http
PUT /collections/learn_multivectors/points?wait=true
{
  "points": [
    {
      "id": 1,
      "vector": [[1.0, 0.0, 0.0, 0.0], [0.0, 1.0, 0.0, 0.0]],
      "payload": {"label": "同时包含两种示意特征"}
    },
    {
      "id": 2,
      "vector": [[1.0, 0.0, 0.0, 0.0]],
      "payload": {"label": "只包含第一种示意特征"}
    }
  ]
}
```

Point 1 有两条四维向量，Point 2 有一条四维向量。**`size: 4` 管每一行的长度，不限制一个 Point 必须有四行。**

```http
POST /collections/learn_multivectors/points/query
{
  "query": [[1.0, 0.0, 0.0, 0.0], [0.0, 1.0, 0.0, 0.0]],
  "limit": 2,
  "with_payload": true
}
```

`max_sim` 的计算方式是：拿查询的每一条向量，分别在文档的向量组里找最大相似度，最后把这些最大值相加。

```text
Point 1：第一条查询的最佳匹配是 1，第二条也是 1，总分 2。
Point 2：第一条查询的最佳匹配是 1，第二条是 0，总分 1。
```

它不是把整个矩阵里最大的一个数字当作最终分数，也不要求每条查询向量匹配不同的文档向量。定义见 [Qdrant Multivectors](https://qdrant.tech/documentation/concepts/vectors/#multivectors)。

ColBERT 这类模型会为文本生成更细粒度的多向量表示，再在查询时比较；手写上面的矩阵只是学习存储和打分接口，并没有运行 ColBERT。它通常需要更多存储和计算，当前“一段笔记 → 一条 512 维向量”的练习可以继续保留。

还要区分：**multivector 是一个向量字段存多行；named vectors 是给不同向量字段起名字。** 后面的 dense + sparse 混合检索用的是不同字段，不是本节这个矩阵配置。

## 7. Sparse Vectors：只保存非零位置和权重

对应 [本地 Sparse Vectors 教程](http://127.0.0.1:6333/dashboard#/tutorial/sparsevectors)。

Dense 向量通常保存一个固定长度的数字列表。Sparse 向量用两组数字表达非零部分：

```json
{
  "indices": [1, 42],
  "values": [0.22, 0.8]
}
```

意思是“第 1 号特征权重 0.22，第 42 号特征权重 0.8，其余位置为 0”。`indices` 是特征编号，不是 Point ID；两组列表要一一对应，特征编号不能重复。真实文本里的编号与权重由编码器或检索算法产生，不能临时随意给文档和问题分别编号。

### 创建并写入稀疏向量

```http
PUT /collections/learn_sparse_charts
{
  "sparse_vectors": {"keywords": {}}
}
```

这里的 `keywords` 是我们给稀疏向量字段起的名字；配置中没有 dense 那样的固定 `size`。

```http
PUT /collections/learn_sparse_charts/points?wait=true
{
  "points": [
    {"id": 1, "vector": {"keywords": {"indices": [1, 42], "values": [0.22, 0.8]}}},
    {"id": 2, "vector": {"keywords": {"indices": [2, 35], "values": [0.15, 0.65]}}},
    {"id": 3, "vector": {"keywords": {"indices": [10, 42], "values": [0.3, 0.5]}}},
    {"id": 4, "vector": {"keywords": {"indices": [0, 3], "values": [0.4, 0.3]}}},
    {"id": 5, "vector": {"keywords": {"indices": [2, 4], "values": [0.9, 0.8]}}}
  ]
}
```

### 看哪些相同特征贡献了分数

```http
POST /collections/learn_sparse_charts/points/query
{
  "query": {"indices": [1, 42], "values": [0.22, 0.8]},
  "using": "keywords",
  "limit": 3
}
```

`using` 告诉 Qdrant 查哪个向量字段。这个例子按相同编号的权重相乘再相加：

| Point | 与查询重合的特征 | 分数 |
| --- | --- | --- |
| 1 | 1、42 | `0.22×0.22 + 0.8×0.8 = 0.6884` |
| 3 | 42 | `0.8×0.5 = 0.4` |

因此，即使 `limit` 为 3，这个稀疏查询也不意味着一定会返回三条；本例有重合特征并得到正分的只有两条。

再换一组查询：

```http
POST /collections/learn_sparse_charts/points/query
{
  "query": {"indices": [0, 2, 4], "values": [0.4, 0.9, 0.8]},
  "using": "keywords",
  "limit": 3
}
```

预期依次为 ID 5（1.45）、ID 4（0.16）、ID 2（0.135）。可以自己检查每一项乘积来自哪个特征。

BM25 或学习型稀疏编码器都可以产生适合检索的稀疏表示。**把一条 BGE dense 向量删去几个数字，不会自动变成 BM25。** 两种表示如何生成，要在应用的导入和查询流程里分别安排。

## 8. Hybrid Search：两路召回，用 RRF 融合名次

对应 [本地 Hybrid Search 教程](http://127.0.0.1:6333/dashboard#/tutorial/hybridsearch)。这里开始接近 RAG 学习路线里的“稠密向量 + 稀疏特征双路召回”。

### 同一个 Point 保存两种表示

```http
PUT /collections/learn_terraforming_plans
{
  "vectors": {"size": 4, "distance": "Cosine"},
  "sparse_vectors": {"keywords": {}}
}
```

```http
PUT /collections/learn_terraforming_plans/points?wait=true
{
  "points": [
    {
      "id": 1,
      "vector": {
        "": [0.02, 0.4, 0.5, 0.9],
        "keywords": {"indices": [1, 42], "values": [0.22, 0.8]}
      },
      "payload": {"description": "Plans about Mars colonization."}
    },
    {
      "id": 2,
      "vector": {
        "": [0.3, 0.1, 0.6, 0.4],
        "keywords": {"indices": [2, 35], "values": [0.15, 0.65]}
      },
      "payload": {"description": "Study on Jupiter gas composition."}
    },
    {
      "id": 3,
      "vector": {
        "": [0.7, 0.5, 0.3, 0.8],
        "keywords": {"indices": [10, 42], "values": [0.3, 0.5]}
      },
      "payload": {"description": "Venus geological terrain analysis."}
    }
  ]
}
```

空字符串 `""` 表示本例没有命名的默认 dense 向量，`keywords` 表示稀疏字段。这是原教程的写法；也可以给 dense 字段显式起名，但创建、写入和查询必须一致。

这些数字仍是示意数据，不能把 `42` 自行解释为某个固定词。真正处理笔记时，应当对同一个 chunk 计算两种兼容各自查询方式的表示，再保存到同一个 Point。

### prefetch 各自召回，主查询再融合

```http
POST /collections/learn_terraforming_plans/points/query
{
  "prefetch": [
    {
      "query": {"indices": [1, 42], "values": [0.22, 0.8]},
      "using": "keywords",
      "limit": 20
    },
    {
      "query": [0.01, 0.45, 0.67, 0.89],
      "using": "",
      "limit": 20
    }
  ],
  "query": {"fusion": "rrf"},
  "limit": 10,
  "with_payload": true
}
```

这里有两个层次的数量：`prefetch` 的 `limit: 20` 是每路先取的候选上限，最外层的 `limit: 10` 是融合后最多返回多少条。数据库里只有三条时，不会凭空补出十条。

RRF（Reciprocal Rank Fusion）主要利用**各路结果里的名次**。同一个点在多路里都靠前，通常会得到更多贡献。它避免直接把 sparse 点积与 dense Cosine 当成同一量纲相加；具体计算和可配置参数见 [Qdrant Hybrid Queries](https://qdrant.tech/documentation/concepts/hybrid-queries/)。

本例在 v1.19.1 中实测返回 ID **1 → 3 → 2**，分数约为 **1.0、0.5833、0.3333**。这里返回的是融合分数，不能再把它当作某一路的 Cosine 相似度或模型置信度。

这一节的处理过程是：

```text
问题 ─→ dense 编码 ─→ dense 候选 ─┐
                                ├─→ RRF 合并排序 ─→ 返回片段
问题 ─→ sparse 编码 ─→ sparse 候选 ┘
```

**RRF 与之前练习的 cross-encoder 重排是不同步骤。** RRF 根据各路排名融合；cross-encoder 会读取“问题 + 候选片段”并重新评分。以后可以组合为“混合召回 → RRF → cross-encoder → LLM”，但每多一步都要用实际问题检查是否有收益。

当前只有几段笔记，先理解请求结构即可。等出现“准确术语能匹配，纯语义检索却排得不好”之类的具体问题，再用同一组问题比较 dense 与 hybrid 的结果。

## 9. Multitenancy：按用户查记忆，分组不等于隔离

对应 [本地 Multitenancy 教程](http://127.0.0.1:6333/dashboard#/tutorial/multitenancy)。一个租户可以是用户、团队或公司；本节让多个用户的数据保存在同一个集合里。

### 给每条记录带上用户标识

```http
PUT /collections/learn_central_library
{
  "vectors": {"size": 4, "distance": "Dot"}
}
```

```http
PUT /collections/learn_central_library/index?wait=true
{
  "field_name": "group_id",
  "field_schema": {"type": "keyword", "is_tenant": true}
}
```

```http
PUT /collections/learn_central_library/points?wait=true
{
  "points": [
    {"id": 1, "vector": [0.1, 0.2, 0.3, 0.4], "payload": {"group_id": "user_1", "text": "我是 Python 初学者"}},
    {"id": 2, "vector": [0.5, 0.6, 0.7, 0.8], "payload": {"group_id": "user_2", "text": "我希望直接看数学推导"}},
    {"id": 3, "vector": [0.9, 1.0, 1.1, 1.2], "payload": {"group_id": "user_1", "text": "讲解时先给一个例子"}}
  ]
}
```

这里把原教程的部门通信记录改成了用户偏好，向量仍为手写演示值。`is_tenant: true` 给数据库提供按租户组织和优化存储的提示；**它不会自动替请求加上用户过滤，更不负责判断访问者是谁。** 参见 [Qdrant Multitenancy](https://qdrant.tech/documentation/guides/multitenancy/)。

### 查询必须明确限定当前用户

```http
POST /collections/learn_central_library/points/query
{
  "query": [0.2, 0.1, 0.9, 0.7],
  "filter": {
    "must": [{"key": "group_id", "match": {"value": "user_1"}}]
  },
  "limit": 2,
  "with_payload": true
}
```

这次只返回 user_1 的 ID 3、1，不会因为 user_2 的向量相似就把它返回。

在应用里，后端应从已确认的用户身份取得 `group_id`，统一附加查询范围；不能把这种隔离交给 LLM 自己决定。读、改、删和混合检索的各条候选路径也都要遵守同一范围。单独给 payload 写上一个用户标签，并没有建立完整的访问控制。

### group_by 是整理结果的另一个功能

```http
POST /collections/learn_central_library/points/query/groups
{
  "query": [0.01, 0.45, 0.6, 0.88],
  "group_by": "group_id",
  "limit": 5,
  "group_size": 2,
  "with_payload": true
}
```

这个请求最多返回五组，每组最多两条。我们的数据只有两个用户，因此会看到两组。

**这个分组请求没有用户过滤，能看到多个用户的数据。** 它适合本地观察或有权限的管理视角，不是普通用户隔离查询的替代品。放到笔记 RAG 中，按 `document_id` 分组还可以避免结果全部来自同一篇文档；同样要先考虑查询应有的访问范围。

## 接回当前 Python 项目：哪些步骤已经改变？

### 数据库常驻，embedding 按需运行

当前 `rag_step4_qdrant.py` 的职责分成两条路径：

```text
导入 / 更新：
docs/doc.md → 判断版本 → 切片 → 本地 BGE embedding
            → AgentScope KnowledgeBase → Docker Qdrant → 挂载目录

提问：
当前问题 → 本地 BGE embedding → 查询已经保存的 Qdrant 数据
        → 打印召回分数和 chunk 正文
```

| 组件 | 当前实际使用的内容 |
| --- | --- |
| 文档切片 | AgentScope 的 `TextParser`、`ApproxTokenChunker`，近似 token 预算 256、重叠 32 |
| Embedding | `BAAI/bge-small-zh-v1.5`，通过 FastEmbed 在本机 CPU 运行，输出 512 维 |
| 模型文件 | 本地缓存目录 `.cache/fastembed`；与 Qdrant 的数据目录分开 |
| 框架连接 | 自定义 `LocalChineseEmbedding` 适配器 + AgentScope `KnowledgeBase`、`QdrantStore` |
| 向量数据库 | Docker 中的 Qdrant，`study_notes` 集合，512 维、Cosine |
| 数据持久化 | `data/qdrant_storage` 挂载到容器 `/qdrant/storage` |
| 当前新脚本的输出 | 召回分数和片段；没有接入重排或 Gemini |

本项目安装的 AgentScope 为 `2.0.7.post1`，相关抽象可以对照 [AgentScope 2.0.7 RAG 文档](https://docs.agentscope.io/versions/2.0.7/zh/building-blocks/rag)。`index/search` 命令、版本判断和终端打印属于本项目编写的练习逻辑，不是直接复制整份框架模板。

这里没有单独启动 vLLM 或 HTTP embedding 服务。模型在运行 Python 查询脚本时加载，退出脚本后释放；Qdrant 容器可以继续运行。启动 Qdrant 本身也不会自动加载我们选择的 BGE 模型。

### 先导入，之后只查询

在项目目录执行，以下命令依赖练习项目已有的代码和虚拟环境，并非 Qdrant 安装后的通用命令：

```bash
# 首次导入，或者修改 docs/doc.md 后更新
.venv/bin/python rag_step4_qdrant.py index

# 查询已保存的笔记
.venv/bin/python rag_step4_qdrant.py search "时间停止手表有什么用？" --top-k 3

# 连续提问，输入 exit 退出
.venv/bin/python rag_step4_qdrant.py search
```

笔记和相关处理代码未变化时，重复 `index` 会显示复用，跳过切片与文档 embedding。笔记发生变化时才重新处理并更新对应文档版本。

**每个新问题仍要生成问题向量。** 有了持久化数据库，省下的是重新切片、计算文档向量和重新写库；如果后续接回重排与回答，它们仍在每次查询中执行。

这份新脚本与旧的 `rag_step2.py`、`rag_step3_chat.py` 要分开看：旧练习有重排或聊天流程，新脚本专门验证数据库持久化与召回，没有因为数据库换成 Docker 就自动迁移全部功能。

### 网页里怎样看到 chunk？

打开 [study_notes 集合](http://127.0.0.1:6333/dashboard#/collections/study_notes)，进入 Points，展开 payload：

```text
Point
├── id                         当前片段的标识
├── vector                     512 维向量
└── payload
    ├── document_id            所属文档版本
    └── chunk
        ├── content.text       片段正文
        ├── source             来源文件路径
        ├── chunk_index        片段编号，从 0 开始
        ├── total_chunks       文档片段总数
        └── metadata           模型、导入版本等信息
```

也可以在 Console 读取前五条记录：

```http
POST /collections/study_notes/points/scroll
{
  "limit": 5,
  "with_payload": true,
  "with_vector": false
}
```

这个网页可以浏览记录、按条件查询、操作 payload，也可以用已有点的向量找相似内容。当前并没有把本地 BGE 接入网页的文本输入，因此输入中文问题的语义搜索仍通过 Python 脚本完成。

修改笔记正文时，编辑 `docs/doc.md` 后重新运行 `index`。**只在网页改 `content.text` 不会自动重算向量**，否则可能出现“返回文字已经变了，但排序仍依据旧内容”的情况。

## 这一轮应该学到哪里？

对初学阶段，不需要把九种能力一次性接进程序。先完成下面三个可观察的实验：

1. **验证保存**：查看 `study_notes` 的条数和某个片段，重启容器，再确认两者仍在。
2. **验证分数与过滤**：运行 Quickstart 看 Moon 的分数，再在基础过滤例子中限制颜色，观察候选范围变化。
3. **验证用户范围**：运行多租户例子，把查询里的 user_1 改成 user_2，确认只得到该用户的记录。

然后再做 dense 与 hybrid 的对照，使用同一批问题检查排名，而不是为了加功能而加功能。Multivectors 与 nested 可以等具体数据形状需要时深入。

阶段 2 的下一条主线仍是**自动长期记忆**：从聊天中提取值得保留的信息，保存、检索、更新，再用于后续回答。当前 JSON 偏好练习已经能显式保存信息，Qdrant 也已具备持久化基础；Mem0 尚未接入。数据库负责保存和查找，并不会仅凭保存了一段聊天文本就自动判断它是不是长期偏好。

## 验证范围与阅读入口

本地笔记练习此前已验证：真实 BGE 模型导入 5 个片段，查询能召回包含“暂停时间五秒”的片段，重复导入会复用；从命名卷迁移到目录挂载并重建容器后，五条记录的 ID、payload 和向量校验一致。这些结果属于该练习数据，不代表检索质量已经全面评估。

本文九节均对照本机 Dashboard 教程整理。2026-09-13 对文中的请求另做了以下校验：

| 校验项 | 结果与范围 |
| --- | --- |
| HTTP 代码块 | 39 个请求体均能解析为 JSON；其中 37 个请求在本机 Qdrant 执行通过 |
| 基础过滤表格 | 额外执行 4 组条件，返回 ID 与表格一致 |
| 排名和分数 | 核对了 Dot、multivector、sparse 的示例结果，以及 hybrid 排序 |
| 数组与全文过滤 | 验证了普通数组过滤与 nested 的差别，以及全文索引前后的例子 |
| 多租户 | 检查了用户过滤和分组返回值 |
| 远程快照 | 跳过恢复与后续计数两个请求，未下载数据；5,417 条来自原教程说明 |

执行时将 `learn_` 集合名替换成随机的临时测试前缀，结束后删除了全部八个测试集合。现有 `study_notes` 只做读取，校验前后五条记录的 ID、payload 和向量一致。文中的 shell 命令与 HTTP 请求分开检查，没有为了测试教程而重建当前数据库容器。

网页界面与 API 可能随版本变化。本文使用的主要阅读入口如下，除了本机教程，还可以查看公开文档：

- [Qdrant Web UI](https://qdrant.tech/documentation/web-ui/)：网页和 Console 的用途。
- [Qdrant Local Quickstart](https://qdrant.tech/documentation/quickstart/)：Docker 与客户端连接。
- [Qdrant 向量表示](https://qdrant.tech/documentation/concepts/vectors/)：dense、sparse、named vectors 与 multivectors。
- [Qdrant 过滤](https://qdrant.tech/documentation/concepts/filtering/)：布尔条件、范围、数组和文本匹配。
- [Qdrant 混合查询](https://qdrant.tech/documentation/concepts/hybrid-queries/)：prefetch、融合与多阶段查询。
- [Qdrant 多租户](https://qdrant.tech/documentation/guides/multitenancy/)：租户字段和数据组织。
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)：目录映射与生命周期。
