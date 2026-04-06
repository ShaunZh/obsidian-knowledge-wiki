**[English](./README.md)** | 简体中文

# Obsidian Vault Maintainer

## 来源

这个 skill 的设计来源于 Andrej Karpathy 在 2026 年 4 月 4 日发布的文章 [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)。

这篇文章的核心观点是：个人知识系统不应该像传统的查询时 RAG 一样，在每次提问时都从原始文件中重新检索和拼装信息。更好的方式是让 LLM 持续维护一个可积累、可链接、可演化的 markdown wiki（知识维基）。新的资料只需要被认真读一遍，然后被提炼成可复用的笔记、链接到已有页面，并用于更新不断演进的综合理解，而不是每次查询都从头重建答案。

```mermaid
flowchart LR
    A["原始资料"] --> B["持续演化的 Wiki"]
    B --> C["答案、综合结论、决策"]
    C --> B
    D["Schema / Skill 规则"] --> B
    E["人类"] --> A
    E --> C
```

Karpathy 在文章中描述了三层结构：

- raw sources（原始资料）作为不可变的事实来源
- wiki（知识维基）作为由 LLM 持续维护的知识层
- schema（规则层）作为约束，使 LLM 更像一个有纪律的 wiki 维护者，而不是泛化聊天机器人

他还强调了一组高频操作：导入新资料、基于 wiki（知识维基）回答问题、周期性地 lint 和修复知识库，以及维护诸如 index（索引）和时间顺序 log（日志）这样的导航文件。人类负责收集资料、提问和审阅结果；LLM 负责摘要、交叉链接、更新页面，并保持知识库结构的一致性。

```mermaid
flowchart TD
    A["不可变原始资料"] --> B["由 LLM 维护的 Wiki"]
    B --> C["Source Notes（来源笔记）"]
    B --> D["Topic Notes（主题笔记）"]
    B --> E["Entity Notes（实体笔记）"]
    B --> F["Synthesis Notes（综合笔记）"]
    G["Schema / Workflow 规则"] --> B
    H["Index + Log"] --> B
```

这个 skill 是对该思路在 Obsidian 中的一种偏工程化、偏约束式的 Codex 实现。具体来说，它把文章里的理念落地成了：

- 一个固定的 Obsidian vault 目录结构，用于分离原始资料、Source Notes（来源笔记）、Topic Notes（主题笔记）、Entity Notes（实体笔记）、Synthesis Notes（综合笔记）、templates（模板）和 system files（系统文件）
- 一组明确的命令工作流：`/init`、`/ingest`、`/query`、`/refine`、`/lint`、`/promote-synthesis`
- 一套 note taxonomy（笔记类型体系），把“持续积累的 wiki（知识维基）”这个抽象概念转化为可复用的页面类型
- `99_System/index.md` 和 `99_System/log.md`，作为文章里 index（索引）和 log（日志）的具体实现，并在初始化后的 vault 中分别显示为“索引”和“日志”
- 一组轻量的运行规则和模板，让这个流程在不同会话中仍然可重复执行

最终结果不是对原文的逐字复刻，而是同一思想的一个更受约束、更便于实践的版本：使用 LLM 维护一个持续演进的 markdown wiki（知识维基），保持 raw（原始资料）不可变，让有价值的答案沉淀为长期资产，并把知识库视为一个会随着 ingest、query 和维护而不断改进的系统。

```mermaid
flowchart TD
    A["/ingest"] --> B["读取单个原始资料"]
    B --> C["创建或更新 notes（笔记）"]
    C --> D["更新 index（索引）"]
    D --> E["写入简短日志"]

    F["/query"] --> G["先读取 index（索引）"]
    G --> H["读取相关 notes（笔记）"]
    H --> I["基于 wiki（知识维基）回答"]
    I --> J["保存可复用 synthesis（综合笔记）"]
    J --> E

    K["/refine 或 /lint"] --> L["检查最近 notes（笔记）或指定目标"]
    L --> M["收紧结构、链接和标题"]
    M --> E
```

```mermaid
flowchart LR
    A["人类"] -->|"收集资料"| B["01_Raw"]
    A -->|"提出问题"| C["Codex Skill"]
    C -->|"写入和更新"| D["02_Sources / 03_Topics / 04_Entities / 05_Syntheses"]
    C -->|"维护"| E["99_System/index.md + log.md"]
    A -->|"在其中审阅结果"| F["Obsidian"]
    D --> F
    E --> F
```

这个仓库提供了一个 Codex skill，用于初始化并维护一个固定结构的 Obsidian 知识库。

这个 skill 面向这样一种工作方式：原始资料保持不可变，可复用知识被提升为结构化笔记，高价值答案被保存为 Synthesis Notes（综合笔记）。

## 这个 Skill 能做什么

这个 skill 支持以下工作流：

- `/init`
- `/ingest <filename>`
- `/query <question>`
- `/refine [target]`
- `/lint [target]`
- `/promote-synthesis <title-or-path>`

## Vault 结构

这个 skill 只适用于下面这套固定目录结构：

- `00_Schema/`
- `01_Raw/`
- `02_Sources/`
- `03_Topics/`
- `04_Entities/`
- `05_Syntheses/`
- `90_Templates/`
- `99_System/`
- `slides/`

## 工作流模型

- `01_Raw/` 存放原始资料，不应被修改。
- `02_Sources/` 存放以 source（来源）为中心的笔记。
- `03_Topics/` 存放可复用的 Topic Notes（主题概念笔记）。
- `04_Entities/` 存放可复用的 Entity Notes（实体笔记）。
- `05_Syntheses/` 存放可复用的答案和 Synthesis Notes（综合笔记）。
- `99_System/` 存放 index（索引）、log（日志）等轻量系统文件。

这个 skill 倾向于优先更新已有的强笔记，而不是不断创建新页面，并尽量让整个 vault 保持小而清晰、便于审阅且可复用。

## 日志

这个 vault 的日志被刻意设计成轻量形式。

每次工作流执行后，都会向 `99_System/log.md` 写入一条简短记录，格式如下：

```md
## [YYYY-MM-DD HH:mm] <workflow> | <short title>
- <one-sentence summary of the current change>
```

推荐行为：

- 如果方便，优先把新条目插入到 `# 日志` 下面
- 如果不方便，再追加到末尾
- 保持条目简洁、可读

## 仓库结构

- [`SKILL.md`](./SKILL.md)：skill 的主定义文件
- [`references/workflow-details.md`](./references/workflow-details.md)：工作流步骤细节
- [`references/note-types.md`](./references/note-types.md)：note taxonomy（笔记类型体系）边界
- [`references/review-checklist.md`](./references/review-checklist.md)：review 和日志规则
- [`assets/bootstrap/`](./assets/bootstrap)：初始化新 vault 时会复制进去的文件

## Bootstrap 输出

当 `/init` 在空目录中运行时，它会创建固定的目录结构，并复制以下 bootstrap 文件：

- `00_Schema/Usage Guide.md`
- `90_Templates/*.md`
- `99_System/index.md`
- `99_System/log.md`
- `99_System/dashboard.md`
- `99_System/orphans.md`
- `99_System/recent_changes.md`
- `99_System/source_backlog.md`
- `99_System/topic_map.md`
- `slides/README.md`

## 说明

- 推荐使用 Git 保存历史，但不会自动初始化 Git。
- 这个 skill 假设重要变更会由人类进行审阅。
- 这个仓库定义的是 skill 本身；初始化后的 Obsidian vault 才是这个工作流真正运行的工作空间。
