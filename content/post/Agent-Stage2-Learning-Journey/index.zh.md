---
title: "Agent 阶段2学习记录：从 RAG 到带记忆的资料研究助手"
description: "沿着一次真实的 Python 学习过程，理解切片、embedding、召回与重排、短期历史、摘要压缩、Mem0 长期记忆，以及 AgentScope 如何选择工具；附实验结果、代码对应和运行方法。"
date: 2026-09-14
slug: "agent-stage2-learning-journey"
categories:
    - Documentation
tags:
    - AI Agent
    - AgentScope
    - RAG
    - Memory
    - Mem0
    - Qdrant
    - Python
    - 学习笔记
toc: true
---

进入阶段2时，我已经大概知道 RAG 的流程：把资料切开，做 embedding，检索相关片段，再交给模型回答。但真正跑代码后，困惑都变得具体了：每次运行是不是又把整份笔记处理一遍？模型为什么记得上一轮？压缩上下文怎么还需要 Prompt？给助手起了个名字，为什么它会被保存进数据库？

这些问题贯穿了这次练习。最终的产出是一个终端里的资料研究助手：它能查询笔记、搜索和阅读网页、筛选证据、输出引用，也能连续追问和保存用户偏好。

这篇记录沿着实际走过的路径展开。读到最后，希望能看懂一次请求中，**哪些信息来自笔记，哪些来自历史或长期记忆，下一步由模型选择还是由代码固定执行。**

如果还不熟悉 Agent 与 Workflow，可以先看 [AI Agent 入门]({{< relref "post/AI-Agent-Beginner-Guide/index.zh.md" >}})。本文中的命令针对已经建立的 `py-learning` 练习项目；代码块是关键逻辑节选，完整文件的阅读顺序放在后面。

## 这段学习路程怎样安排

最初路线写的是“RAG + Memory + 编排 + Prompt 工程”。对 Python 初学者，我更容易跟上的方式，是每次只增加一个可以观察的变化。

| 顺序 | 做出的东西 | 当时需要弄懂的问题 |
| --- | --- | --- |
| 1 | 打印一篇笔记的全部切片 | chunk 长什么样，大小和 overlap 控制什么？ |
| 2 | 只召回，先不生成答案 | 检索到底找到了哪些原文？ |
| 3 | 加入重排，再让 LLM 回答 | 相关性最高的一块是否足够回答？ |
| 4 | 连续对话、滑动窗口和摘要练习 | 下一轮究竟收到哪些历史信息？ |
| 5 | 多轮 RAG | “那它呢”怎样变成一个完整的检索问题？ |
| 6 | JSON 偏好、Docker Qdrant | 退出程序以后，什么信息还在？ |
| 7 | Mem0 自动长期记忆 | 谁判断值得保存，谁提取，谁真正存储？ |
| 8 | 综合资料研究 Agent | 模型怎样选择工具，怎样根据结果继续行动？ |

练习没有要求同时掌握六套框架。主框架沿用 AgentScope，其他项目用来理解产品结构、编排思路和不同层次的能力。

## 1. RAG：先看到证据，再判断答案

### 从“19 个片段”到“5 个片段”

最早使用阶段一学习笔记试切片时，得到过 19 块。后来换成 `docs/doc.md`，当前配置切出了 5 块。片段数量是资料内容和切片参数共同作用的结果，并不是框架固定返回的数量。

这份 `doc.md` 是一篇哆啦 A 梦与赛亚人的虚构故事。选故事作为测试资料有一个好处：可以要求模型按照这份特定文本回答，观察它有没有用常识补上资料里没有的内容。故事里的道具和能力不能当作官方原作设定。

第一步用到的核心代码是：

```python
parser = TextParser()
sections = await parser.parse(
    file=path.read_bytes(),
    filename=str(path.resolve()),
)

chunker = ApproxTokenChunker(
    parameters=ApproxTokenChunker.Parameters(
        chunk_size=256,
        overlap=32,
    ),
)
chunks = await chunker.chunk(sections)
```

这段位于 `rag_step1.py` 的 `chunk_note()`。`chunk_size` 和 `overlap` 按这个切分器的**近似 token 数**理解，不能直接当作汉字数；overlap 让相邻片段保留一部分重复内容，降低边界附近信息被割裂的影响。

这里没有使用一个专门的“chunk 模型”。`TextParser` 和 `ApproxTokenChunker` 是解析、切分组件。切片可以用规则实现，某些更复杂的语义切片才会借助模型。本阶段先把固定规则的流程跑通。

```bash
.venv/bin/python rag_step1.py docs/doc.md
```

运行后先读全部片段，尤其是每块的开头和结尾。之后出现的不少答案问题，在这里已经能看到原因。

### embedding、向量库和聊天模型分别负责什么

教程视频中常见 `SentenceTransformer("某个模型名称")`。它会加载对应的模型资源，首次使用可能需要下载。我们的代码选择了另一种实现：FastEmbed 通过 ONNX Runtime 在本机运行模型。

| 组件 | 本次实现 | 输入与输出 |
| --- | --- | --- |
| 切片 | AgentScope `ApproxTokenChunker` | 文档 → 多个带来源的 chunk |
| Embedding | 本地 `BAAI/bge-small-zh-v1.5` | 文本 → 512 维向量 |
| 向量存储和检索 | AgentScope `KnowledgeBase`、`QdrantStore` | 保存记录，按向量相似度召回候选 |
| 重排 | 本地 `BAAI/bge-reranker-base` | 问题与候选原文 → 每个候选的新分数 |
| 回答 | AgentScope + Google 模型 | 问题与筛选后的证据 → 文字回答 |

本地模型首次使用需要下载，之后复用 `.cache/fastembed`。加载到本地进程，与部署一个对外提供 embedding API 的 HTTP 服务，是两种运行方式；本项目采用前者。

学习时可以先停在检索：

```bash
.venv/bin/python rag_step2.py --retrieve-only
```

当前这个参数表示只看向量召回，跳过重排和聊天模型。这样可以先确认“证据有没有被找到”，再进入生成答案的步骤。

### 重排解决了什么，又没有解决什么

向量召回为每块资料算出相似度；重排模型再逐对读取“问题 + 候选原文”，给候选重新评分。

```python
documents = [result.chunk.content.text for result in results]
scores = await reranker.score(question, documents)

ranking = sorted(
    range(len(results)),
    key=lambda i: scores[i],
    reverse=True,
)
selected = ranking[:rerank_top_n]
```

因此要分清两个数量：`retrieval_top_k` 决定先召回多少块，`rerank_top_n` 决定最后给 LLM 多少块。当前这份资料一共只有 5 块，召回 5 块相当于把全部片段取出，并没有验证一个大知识库的召回能力。

最有帮助的一次实验，是固定问题“哆啦 A 梦使用的三个秘密道具分别是什么”，只改变重排后保留的数量。2026-09-11，两种配置各运行了一次。

| 配置 | 实际证据 | 当次观察到的回答 |
| --- | --- | --- |
| 保留前 1 块 | 只给片段2，第三件道具名称在末尾被截断 | 模型指出截断，并推测名称可能是“精神与时光屋” |
| 保留前 2 块 | 片段2加片段3，包含完整名称 | 模型给出“精神与时光屋便携版” |

两次重排顺序相同：片段2、片段3、片段4、片段1、片段5。排第一的片段相关性最高，却没有覆盖完整答案；补齐名称的片段排第二，在 `top_n=1` 时被筛掉了。

这个例子说明，**重排排名靠前与证据完整是两件事**。已经没有进入候选集的内容，重排也找不回来。这次每种设置只跑了一次，不能推导出“任何问题都应该给两块”或“片段越多越好”。

召回的 Cosine 分数、Cross-Encoder 的原始重排分数也不能直接比较，更不能读成“回答正确率”。后者可以是负数。当前练习只用分数排序，没有建立经过评测的最低相关性阈值。

学到这里，已经足够先继续后面的内容。按段落切、按语义切、混合召回，都可以等具体错误再次出现时再做对照。

## 2. 短期记忆：下一轮收到什么，才可能记住什么

### 第二轮需要一个仍在运行的输入循环

一开始的 RAG 脚本回答一次就退出。为了出现第二轮，程序需要持续接收输入，并保留第一轮状态。

```text
第一轮：用户说“机器人叫青柚7319” → 助手确认
第二轮：用户问“刚才叫什么”

第二轮请求 = 系统提示 + 第一轮两条消息 + 当前问题
```

`memory_step1.py` 的实际练习中，历史从 0 条变成 2 条，再变成 4 条。消息中的 `role` 区分 `user` 和 `assistant`，顺序表达先后关系。后续调用把这些消息重新放进模型输入，才产生了连续聊天的效果。

在综合版里，每轮会创建一个带历史副本的 Agent，而外层 Python 列表负责保留最近完整问答。因此，“创建新 Agent 对象”本身不能说明它有没有历史，要看有没有传入 `AgentState(context=...)`。对应框架接口见 [运行 Agent](https://docs.agentscope.io/versions/2.0.7/zh/building-blocks/agent/run-agent) 与 [上下文概览](https://docs.agentscope.io/versions/2.0.7/zh/building-blocks/context/overview)。

### 滑动窗口是代码裁剪，摘要压缩还需要生成摘要

第二个练习把历史限制为最近一轮。核心就是 Python 切片：

```python
keep_messages = keep_rounds * 2
history = agent.state.context
agent.state.context = history[-keep_messages:]
```

这里“一轮乘二”只适用于这个普通问答练习：一条用户消息，加一条助手消息。带工具调用的框架内部历史还可能有调用和结果消息，不能不看结构就直接按两条裁剪。

滑动窗口不需要 LLM 帮忙，它直接移出较早消息。实验中，名字离开发送给模型的窗口以后，模型表示看不到该名字。终端还打印着旧内容，不代表旧内容仍在本轮请求中。

摘要练习保留另一种选择：把较早对话概括成较短的文本，再带入后续请求。

```text
较早对话 ──LLM 总结──→ agent.state.summary
最近原文 ──────────→ agent.state.context

下一轮 = 系统提示 + 摘要 + 最近原文 + 当前问题
```

我当时以为压缩全部由框架内的一套固定逻辑完成。实际需要拆成两部分：**框架负责判断阈值、选择需要处理的历史、更新状态；这次使用的摘要式压缩，由 LLM 根据 Prompt 生成摘要内容。**

所以“生成摘要”是这条压缩路径中的工作，不是压缩结束后必须再补的一道步骤。也不是所有上下文缩减都要生成摘要，滑动窗口就不需要。

```bash
.venv/bin/python memory_step3_summary.py
```

在程序里依次输入：

```text
这次练习中，我给机器人取名“青柚7319”。请只回复“收到”。
现在换个话题：2加3等于多少？请只回复计算结果。
/compress
我最开始给机器人取的名字是什么？
```

中间插入算术题，是为了让最近一轮原文不再重复名字。验证时同时看三处：最早消息是否移出原文、摘要是否保留名字、后续能否正确回答。

练习通过 AgentScope 的 [`compress_context()` 接口](https://docs.agentscope.io/versions/2.0.7/zh/building-blocks/context/compress-context) 操作，并临时调整触发预算，方便在两轮短对话里观察压缩。框架按 token 预算和消息边界处理，并不存在一个“永远恰好保留两条”的通用保证。

短对话的摘要还可能比原文长，尤其是带固定结构的摘要。应该看前后 token 估算，不凭“已经摘要”认定省了空间。这个练习的原文和摘要都在进程内，退出后会消失。

### 把历史接回 RAG：为什么“它”能指向时间停止手表

多轮 RAG 最初采用了明确的两步做法：先让 LLM 根据历史补全问题，再检索。

```text
原问题：那它在故事里是怎么使用的？
检索问题：时间停止手表在故事里是怎么使用的？
```

`rag_step3_chat.py` 的 `rewrite_question()` 写的是通用规则：补全指代，保留原意，话题切换时不强行关联旧内容。没有把“它”写死为“时间停止手表”。第一轮没有历史时，直接使用原问题；后续轮次才多一次问题补全调用。

到综合 Agent 时，这个固定的额外调用被省去了。模型看到历史和工具说明后，可以直接在 `search_notes(query=...)` 的参数中写出完整问题。这让“谁决定检索词”也变得可观察：看终端打印的工具参数就知道。

## 3. 长期记忆：先存下来，再学会自动提取

### 从 JSON 到 Qdrant，先验证退出以后还在

长期记忆的第一步很朴素：用 `/set` 把学习背景和讲解偏好写进 `data/user_preferences.json`。重新启动后读取这个文件，把偏好和新问题一起发给模型。

这一步能把“持久化”单独拿出来理解。能跨会话使用的信息不一定需要向量数据库；少量明确字段，用 JSON 就能完成练习。

之后我们把笔记索引移到了 Docker Qdrant。之前 `rag_step2.py` 用的是进程内的 Qdrant 内存模式，每次运行会重新切片和 embedding。持久化版把导入和查询分开：

首次导入，或笔记修改后更新：

```bash
.venv/bin/python rag_step4_qdrant.py index --note docs/doc.md
```

查询已经保存的笔记向量：

```bash
.venv/bin/python rag_step4_qdrant.py search "时间停止手表有什么作用？"
```

导入器检查文件和处理配置的指纹。当前版本已经完整写入时，跳过重复处理；新版本成功写入后，再删除同一文件的旧版本。综合聊天入口只查询，不负责悄悄重建索引。

每次检索仍要为**新的问题**计算 embedding，并给这次候选做重排。省掉的是重复处理没有变化的文档。

Docker 配置沿用这一段：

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

```bash
docker compose up -d qdrant
```

挂载的是整个目录。容器内部的 `/qdrant/storage` 对应项目里的 `data/qdrant_storage`，停止程序或正常重建容器后可以继续使用。删除本机目录仍会丢数据，持久化也不等于已经备份。更完整的 Docker、过滤、快照和混合检索学习记录见 [Qdrant 教程]({{< relref "post/Qdrant-Learning-Guide/index.zh.md" >}})。

### 一个 point 是什么，两个集合各存什么

我在 Dashboard 看到很多字段和数字时，最先问的是：一个 point 是一个 chunk 吗？

在我们的 `study_notes` 数据设计中，是的：一块原文对应一个 point。2026-09-14 检查时，集合中是 `doc.md` 的 5 个 point，`chunk_index` 为 `0～4`。

```text
study_notes 中的一个 point
├── id：记录编号
├── vector：一个 512 维向量
└── payload
    ├── document_id：属于哪份文档
    └── chunk
        ├── content.text：片段原文
        ├── source：来源文件
        ├── chunk_index：原文中的顺序
        └── total_chunks：整份文档的片段数
```

一长串小数是向量的各个维度，不是又切出了几百块。`chunk_index` 表示原文顺序，检索和重排的名次则随问题变化。Qdrant 的 point 是数据库记录；“一个 point 对应一块笔记”是本项目的映射方式，其他项目可以有不同的数据设计。参见 [Qdrant Points](https://qdrant.tech/documentation/manage-data/points/)。

长期记忆后来放在另一个集合 `user_memories`，一条通常是提取后的用户事实。两类记录都可以做向量检索，但用途不同。

| 数据 | 保存位置 | 用途 |
| --- | --- | --- |
| 文档片段与向量 | Qdrant `study_notes` | 回答有关资料的问题 |
| 用户事实、偏好与向量 | Qdrant `user_memories` | 调整讲解方式，回答用户历史信息 |
| Mem0 提取历史、近期用户输入 | `data/mem0_history.db` | Mem0 在后续提取中使用的本地 SQLite 历史 |
| 最近完整问答、当前引用目录 | Python 进程内存 | 支持连续追问；退出或清空后移除 |

### Mem0 自动保存，有两次不同用途的模型判断

独立的 `memory_step5_mem0.py` 为了教学，把每个普通输入都送给 Mem0 提取，再检索和回答。它让“这句话有没有值得存的内容”直接呈现在日志里，但也意味着纯知识问题会多一次提取调用。

综合版改成按需写入。在真实运行中，我输入“我给这次练习的研究助手取名为青柚7319”，日志出现：

```text
[工具 save_current_user_info] Mem0 调用 Google 提取当前用户信息。
[已验证写入的记忆] 1 条
```

随后 `/show` 显示了先前的学习偏好和新保存的助手名字。这一条经过了两次不同职责的 LLM 调用：

```mermaid
flowchart TD
    A[用户给出助手名字] --> B[Agent 使用 Google 判断是否调用记忆工具]
    B --> C[AgentScope 执行 save_current_user_info]
    C --> D[Python 调用 memory.add，infer=True]
    D --> E[Mem0 再调用 Google 提取可保存的事实]
    E --> F[本地 embedding]
    F --> G[Qdrant user_memories]
```

第一处模型选择动作；第二处模型提取内容。真正传给 Mem0 的是当前用户原话：

```python
result = memory.add(
    [{"role": "user", "content": text}],
    user_id=user_id,
    infer=True,
)
```

Mem0 可以返回零条、一条或多条结果。程序还会按返回 ID 从数据库读回，核对用户和记忆文字，之后才打印“已验证写入”。模型说“记住了”本身不能作为保存成功的证据。

这次命名输入没有“请记住”三个字，Agent 仍选择了工具。日志说明自动模式确实会依据语义主动触发，也说明 Prompt 对保存范围的描述不能当成严格的确定性规则。记忆提取同样会受模型影响：配置希望中文表述，实际记录有时仍是英文。需要用 `/show` 看结果，而不是预设它总能正确理解。

本项目使用 Mem0 开源库，配置 Google 提取、本地 FastEmbed 和 Docker Qdrant。Mem0 负责组织提取、检索和存储操作，数据最终落在本机 Qdrant 挂载目录及 SQLite 文件中。官方入门说明可以从 [Mem0 Python Quickstart](https://docs.mem0.ai/open-source/python-quickstart) 开始读，但要对照本项目锁定的版本和自定义 provider 配置。

### 每次回答都会读记忆，但不会每次都写记忆

综合版的普通提问，默认先由 Python 主程序检索当前用户最多三条记忆：

```python
results = memory.search(
    question,
    filters={"user_id": user_id},
    top_k=3,
    rerank=False,
)
```

这里没有把整个数据库都加载给 LLM，也不需要模型自己连接数据库。已有记忆向量复用，新问题仍需要 embedding。之后把检索结果和短期历史一起提供给 Agent。`--no-memory` 会关闭这次运行的记忆读写。

| 日志或命令 | 意思 |
| --- | --- |
| `[本轮相关长期记忆]` | 检索出了以前保存的记录 |
| `[已验证写入的记忆]` | 本轮提取并保存了新内容 |
| `/show` | 列出当前用户已有的记忆，最多 100 条 |
| `/search 学习偏好` | 只检索记忆，不调用聊天模型 |
| `/clear` | 清空短期对话和引用目录，长期记忆仍在 |
| `/delete 记忆ID` | 删除属于当前用户的一条记忆 |

我问手表、Python 方法和人物资料时，日志反复出现同一条“Python 初学者、喜欢先看例子”。这些问题并没有因此被保存成新记忆。当前记录很少，检索也没有额外设置最低分数门槛，所以这条偏好经常被取出；分数和返回位置不能证明它适合每个问题。

这个版本的 Mem0 检索可能融合多种信号，其分数也不能直接当作前面 RAG 的纯 Cosine 分数。`rerank=False` 表示这里没有启用额外的 Mem0 重排器，不影响笔记 RAG 那条独立的 Cross-Encoder 重排流程。

目前使用的 Mem0 提取路径以新增和去重为主，不能假设新偏好总会自动覆盖旧偏好。`/delete` 移除的是参与检索的记忆，SQLite 提取历史仍可能保留旧输入。用户范围过滤也只是这个本地练习的数据范围约束，还不是一套登录和权限系统。

## 4. 把能力交给 Agent：模型选择，代码执行

### 五个工具并不意味着每轮全部运行

RAG 最初是一条固定的 Python 流程。到了 `research_agent.py`，检索被包装成模型可以选择的工具。

```python
tools = [
    FunctionTool(func, is_read_only=True)
    for func in (
        research.search_notes,
        research.search_web,
        research.search_both,
        research.read_web,
    )
]

tools.append(
    FunctionTool(
        save_current_user_info,
        is_concurrency_safe=False,
    )
)
```

最后交给 `Toolkit(tools=tools)` 和 `Agent`。`FunctionTool` 根据函数名称、文档字符串和类型注解描述工具；AgentScope 接收模型产生的工具调用，执行 Python 函数，再把结果交回模型。接口说明见 [AgentScope Python 工具](https://docs.agentscope.io/versions/2.0.7/zh/building-blocks/tool/python-tool)。

| 工具 | 输入 | 执行的工作 |
| --- | --- | --- |
| `search_notes` | 独立检索问题 | 查询已保存的笔记向量，重排后返回默认前三块 |
| `search_web` | 搜索词 | DDGS 返回最多三个标题、URL 和摘要 |
| `read_web` | 搜索结果中的来源编号 | 读取网页文本，当前最多前 12000 字符 |
| `search_both` | 笔记问题、网页搜索词 | 并行查两类资料 |
| `save_current_user_info` | 无模型填写的参数 | 程序把本轮原话和当前用户交给 Mem0 |

保存工具无需模型填写用户 ID，避免它自行决定把信息写给谁。它的写入范围由代码限定，工具按非并发方式注册，每轮保存结果还会被缓存，重复调用时不会再次提取。

普通问题也不需要带“联网”或“查笔记”作为口令。模型会结合当前问题、历史和工具说明做选择；明确说“只根据笔记”或“查官方文档”，是在指定资料范围。`/show` 这类命令则由 CLI 的 Python 分支直接处理。

### 并行、Prompt 和额外模型调用的边界

`search_both` 内部的并行很短：

```python
notes, web = await asyncio.gather(
    self.search_notes(notes_query),
    self.search_web(web_query),
)
```

模型决定是否调用 `search_both`，函数一旦执行，Python 就启动两路独立读取。它们的查询可以不同。读取某个网页的正文则需要先拿到搜索结果编号，这两个动作有依赖关系。

搜索、笔记 embedding 和重排本身不调用聊天 LLM；但 Agent 选择工具、读完结果再回答都需要模型调用。记忆工具内部又会增加 Mem0 的提取调用。因此，看到三行工具日志，不应该直接推算成“三次模型请求”。

这也解释了我对 Prompt 工程的疑惑：难道每种问题都要再写一个 Prompt？当前综合版主要维护一份系统提示，描述工具用途、资料边界、引用方式和偏好优先级，再放入两个工具选择示例。运行时的问题、历史、记忆和证据作为数据进入请求。

| 工作 | 当前由谁负责 |
| --- | --- |
| 理解问题、选择资料来源、归纳答案 | LLM，在提示词和工具描述引导下执行 |
| 最近历史保留几轮 | Python 列表裁剪 |
| 长期记忆限制当前用户 | Python 传入 `user_id` 过滤条件 |
| 两路检索并行 | `asyncio.gather` |
| 重试、超时和调用上限 | SDK 配置与 Python 代码 |
| 哪些个人事实可以提取 | Mem0 提取规则与 LLM |

综合入口默认保留最近三轮完整问答，每轮最多六次 Agent 迭代，研究工具执行预算为八次。网络读取有有限重试；一边检索失败会返回失败状态，另一边成功的资料仍然可以使用。这里没有增加多个 Agent，一个 Agent 已经足够练习这些分工。

### 真实引用比“看起来像引用”多一步

工具返回资料时，`SourceBook` 分配 `[S1]` 等标签。模型在答案里引用这些标签，`SourceBook.render()` 检查已识别的标签是否在来源目录中，再补上真实路径或 URL。

```text
工具返回：
[S1] 笔记第 3 块，包含手表暂停五秒的描述

模型回答：
五秒。[S1]

程序补充：
[S1] 笔记名称、片段位置、来源路径
```

这一步确认了来源编号的存在，仍然没有自动核实每句话是否被原文支持。用户运行日志还暴露了两个实际限制：模型有时自行输出来源列表，程序再追加后出现重复；有时它只用搜索摘要就结束，没有按提示继续读取正文。

因此，验收时应同时看答案和工具日志。`search_web` 返回摘要，只有出现成功的 `read_web` 结果，才能说明这次确实读取了网页文本。当前读取器也只处理公开 HTML 或纯文本，不执行 JavaScript，不读取登录内容或 PDF，并且会截断长页面。

这些结果提醒我：Prompt 可以约束目标，不能代替每一项程序校验。当前实现适合继续学习和检查，来源列表去重、逐句证据核验、网页内容选择等仍有改进空间。

## 5. 最后怎样验收，而不是只看“助手回答了”

### 先观察固定的六个输入

在项目目录运行：

```bash
docker compose up -d qdrant
.venv/bin/python research_agent.py
```

已经有 `study_notes` 时会复用现有向量；新资料要先用前面的 `index` 命令导入。当前实例的资料仍是那篇故事，不能指望它回答文档里没有的 RAG 概念。

| 输入 | 需要核对的证据 |
| --- | --- |
| 时间停止手表有什么作用？ | `search_notes` 日志、保留片段、回答引用 |
| 那它在故事里具体怎么使用？ | 工具参数是否把“它”补全为时间停止手表 |
| 读取 Python 官方文档，给一个 `list.append` 例子 | 是否先搜索，再成功 `read_web`；URL 是否确为官方来源 |
| 同时查笔记中的手表时长和 Python 官方的 `list.pop` 用法 | 是否选择并行工具；两边证据是否分别支持各自结论 |
| 我给这次练习的研究助手取名为青柚7319 | 是否调用保存工具；`/show` 是否确实新增或已有对应记录 |
| 退出、重新启动，再问助手名字 | 没有旧会话原文时，是否检索出保存的事实 |

把故事与 Python 放在同一个问题里，是为了方便观察两路工具。导入真实学习笔记后，再换成同一主题的研究任务，例如“结合我的笔记和官方文档解释工具调用”。

想暂时隔开模型决策，可以直接检查工具：

```bash
.venv/bin/python research_agent.py --check-tools "Python list append official documentation"
```

这个模式并行检索两边并打印结果，不调用 Google 或 Mem0，也不自动读网页正文。使用 `--no-memory` 可以单独观察研究过程；使用 `--question "问题"` 可以回答一次后退出。

### 实际跑通过哪些，哪些仍是模拟测试

截至本次整理，全项目 24 项本地测试通过。它们包含真实 AgentScope 工具循环的模拟 Google 响应、工具参数、来源检查、历史裁剪、重试上限和失败分支等。模拟测试不消耗模型额度，也不能证明真实模型在所有问题上都会选对工具。

真实调用另行验证了：

- Google 模型选择 `search_both`，并行查询 Docker Qdrant 笔记与网页搜索，生成带来源的回答。
- 同一进程追问手表暂停多久，携带历史检索后回答“五秒”。
- 搜索 Python 官方教程后调用 `read_web`，读取正文并生成 `append` 例子。
- 综合版自动调用记忆工具保存测试名字；重新连接 Mem0、使用空对话历史的新 Agent，检索后正确回答。
- 独立 Mem0 练习中，退出脚本、新进程重新读取保存的学习背景和偏好，已经通过实际运行验证。

这些是有限场景下的功能验证。一次成功的工具选择、一个真实的来源编号、一次回忆正确，都需要与输入、实际工具结果和保存状态一起看。

### 这一路的报错也教会了我区分层次

| 现象 | 这次怎样理解和处理 |
| --- | --- |
| `SyntaxError` | 曾把终端运行命令粘进 Python 文件；命令应放在终端执行 |
| HTTP 503、`system_disk_overloaded` | 远端服务报告暂时无法处理请求；当时不能据此归因于本机磁盘或 Qdrant |
| HTTP 429 | 需要区分速率限制与每日额度耗尽；反复短间隔重试不能恢复已经用完的每日额度 |
| 工具成功执行，交回结果时报 HTTP 400 | 本次定位到 AgentScope 当前版本未正确回传 Gemini 工具签名；加入消息格式兼容层后重新验证 |
| SDK 的弃用或推荐用法警告 | 先确认是否真的中断请求，不能把所有 warning 都当作功能失败 |

Gemini 的工具续轮需要保留相应的 `thought_signature`，见 [Google 官方说明](https://ai.google.dev/gemini-api/docs/generate-content/thought-signatures)。本项目的 `gemini_tool_formatter.py` 通过公开 formatter 参数接入，针对已安装版本补回签名，没有修改 `site-packages`。这是一次具体兼容问题的处理方式，以后升级框架时需要重新检查，不能把它当作所有 Gemini 项目的必要步骤。

模型名称、可用额度和 SDK 行为会变化。这里记录的运行配置是 Python 3.14、`agentscope==2.0.7.post1`、`mem0ai==2.0.20`、`fastembed==0.8.0`、`qdrant-client==1.19.0`、`google-genai==2.22.0`，聊天与提取使用 Google `gemini-3.5-flash-lite`。完整依赖锁在项目的 `requirements.txt`，本地 embedding 和重排另用前面列出的 BGE 模型。

## 代码和资料怎样对照着读

读综合版时，先走 `chat_loop()` → `answer_question()` → `search_notes()`。能跟完一次普通提问，再回来看记忆写入和来源管理。

| 练习文件 | 建议先看的函数或内容 |
| --- | --- |
| `rag_step1.py` | `chunk_note()`：读取、切片、来源标签 |
| `rag_step2.py` | `run_rag()`：完整的固定 RAG 流程 |
| `local_embedding.py`、`local_reranker.py` | 本地模型怎样接到检索和重排中 |
| `memory_step1.py`、`memory_step2_window.py` | 输入循环、角色、历史、`trim_history()` |
| `memory_step3_summary.py` | `/compress`、`compress_history()`、摘要和原文状态 |
| `rag_step3_chat.py` | `rewrite_question()`：历史如何影响检索问题 |
| `memory_step4_persistent.py` | JSON 偏好的写入、读取、删除 |
| `rag_step4_qdrant.py` | `index_note()` 与 `make_knowledge()`：导入和查询分离 |
| `memory_step5_mem0.py`、`mem0_step5_config.py` | `add_memories()`、`search_memories()`、模型和存储配置 |
| `research_agent.py` | 组装 Agent、注册工具、每轮读记忆、保留历史 |
| `research_tools.py`、`research_web.py` | 五个工具中的研究能力、来源登记、网页读取 |
| `model_config.py` | `.env` 加载、Google 模型、重试和 formatter 配置 |

这些文件是围绕教学目标编写的应用代码，使用了官方接口；完整研究助手并不是某一页官方模板的直接复制。

最初给出的六份资料，可以分别放在下面的位置：

| 资料 | 在这个阶段怎么用 |
| --- | --- |
| [AgentScope RAG](https://docs.agentscope.io/versions/2.0.7/zh/building-blocks/rag) | 对照 Parser、Chunker、Embedding、VectorStore、KnowledgeBase；写代码时再核对已安装版本 |
| [LlamaIndex Workflows](https://developers.llamaindex.ai/python/llamaagents/workflows/) | 学步骤、事件、共享状态、分支与并行；可以先借鉴编排思路 |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | 观察一个资料研究助手怎样组织搜索、资料收集与报告输出 |
| [RAGFlow](https://github.com/infiniflow/ragflow) | 认识完整 RAG 产品的组成，把文档处理和检索放回产品流程中理解 |
| [Mem0](https://docs.mem0.ai/open-source/python-quickstart) | 跑通提取、保存、按用户检索；单独理解模型和存储配置 |
| [Anthropic Prompt Engineering](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) | 先明确成功标准，再用任务描述、资料结构和少量示例改进表现；专属参数按实际模型调整 |

整理时，最初提供的 AgentScope `2.0.8dev` RAG 链接已返回 404，表中改用与项目安装版本对应的 `2.0.7` 文档。

阶段2的入门综合产出已经出现了：一个能收集资料、筛选和总结、带引用、带记忆的单 Agent。混合检索、语义切片、系统评测、多 Agent 架构还可以继续补；摘要目前也仍是独立练习，综合版用的是滑动窗口。Agent Skill 按原路线留到后面的阶段。

接下来再看到一句“助手记住了”或“Agent 查到了”，我会先找它对应的输入、工具结果和存储记录。能够沿着这条线解释程序发生了什么，再决定下一处值得增加的能力，阶段2里的这些概念才真正连了起来。
