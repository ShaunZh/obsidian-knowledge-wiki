---
name: obsidian-vault-maintainer
description: initialize and maintain an obsidian-style markdown vault for long-term knowledge accumulation using codex. use when the user wants to create a vault in an empty folder, ingest a specific raw file from 01_Raw into source/topic/entity notes, answer questions from the vault and save reusable syntheses, refine recent or targeted notes, lint the vault structure, or promote a synthesis note. this skill is for the fixed vault layout with 00_schema, 01_raw, 02_sources, 03_topics, 04_entities, 05_syntheses, 90_templates, 99_system, and slides.
---

仅在以下固定 vault 结构中使用此 skill：

- `00_Schema/`
- `01_Raw/`
- `02_Sources/`
- `03_Topics/`
- `04_Entities/`
- `05_Syntheses/`
- `90_Templates/`
- `99_System/`
- `slides/`

## 命令语义

将用户请求视为以下工作流之一：

- `/init`
- `/ingest <filename>`
- `/query <question>`
- `/refine [target]`
- `/lint [target]`
- `/promote-synthesis <title-or-path>`

如果用户在自然语言里混用了这些命令，仍按对应命令语义执行。

## 工作流总览

1. 识别命令。
2. 校验必需参数。
3. 按下面的工作流步骤执行。
4. 只做本次请求要求的修改。
5. 最后输出简洁的 review summary：created files、updated files、renamed/merged files（如有）以及 human review concerns。

需要时请阅读这些参考文件：

- Workflow details: `references/workflow-details.md`
- Note type boundaries: `references/note-types.md`
- Review checklist and log format: `references/review-checklist.md`

## /init

当用户希望在当前目录初始化一个新 vault 时使用。

### 必需行为

- 先确认当前目录为空。
- 如果目录非空，停止并提示用户：`Please run /init in an empty folder.`
- 如果目录为空，严格创建固定的 vault 结构。
- 将 `assets/bootstrap/` 中的 bootstrap 文件写入新 vault。
- 不要自动初始化 Git。
- 初始化完成后，说明 Git 是推荐的，但不是必需的。

### 要创建的内容

创建这些目录：

- `00_Schema/`
- `01_Raw/`
- `02_Sources/`
- `03_Topics/`
- `04_Entities/`
- `05_Syntheses/`
- `90_Templates/`
- `99_System/`
- `slides/`

通过复制对应 asset 内容创建这些文件：

- `00_Schema/Usage Guide.md`
- `90_Templates/source_note.md`
- `90_Templates/topic_note.md`
- `90_Templates/entity_note.md`
- `90_Templates/synthesis_note.md`
- `99_System/index.md`
- `99_System/log.md`
- `99_System/dashboard.md`
- `99_System/orphans.md`
- `99_System/recent_changes.md`
- `99_System/source_backlog.md`
- `99_System/topic_map.md`
- `slides/README.md`

## /ingest <filename>

当用户希望处理单个 raw 文件时使用。

### 校验规则

- 必须提供明确的文件名参数。
- 如果缺少文件名，停止并提示：`/ingest 需要提供 01_Raw/ 中的文件名。`
- 将目标解析为 `01_Raw/<filename>`。
- 如果文件不存在，停止并提示该文件未在 `01_Raw/` 中找到。

### 行为要求

- 绝不要修改 raw 文件。
- 使用 source template，在 `02_Sources/` 中为该 raw source 创建一个 source note。
- 只有在明确可复用时才创建或更新 topic/entity notes。
- 优先更新已有的强笔记，而不是创建新笔记。
- 在相关 notes 之间补充内部链接。
- 当新增了可长期保留的页面时，更新 `99_System/index.md`。
- 按 `references/review-checklist.md` 中的轻量日志格式，在 `99_System/log.md` 中写入一条简短日志。

## /query <question>

当用户希望得到一个基于 vault 的回答时使用。

### 校验规则

- 问题不能为空。
- 如果缺少问题，停止并提示：`/query 需要一个问题。`

### 行为要求

- 先读取 `99_System/index.md`。
- 只读取最相关的 source/topic/entity notes。
- 回答应基于 vault，而不是直接基于 raw files；只有在验证需要时才回看 raw。
- 如果答案具备复用价值，使用 synthesis template 将其保存到 `05_Syntheses/`。
- 在有帮助时添加 backlinks。
- 按 `references/review-checklist.md` 中的轻量日志格式写入一条简短日志。

## /refine [target]

当用户希望精修最近结果或某个指定 note 时使用。

### 行为要求

- 如果提供了 target，只精修该文件或目录。
- 如果没有提供 target，则结合 `99_System/log.md` 中最近相关的真实日志块和最近产出的 notes 来精修最近一轮结果。忽略标题、空行和任何非日志内容。
- 优先保留更少但更强的 notes。
- 只有在明确提升复用性或结构质量时，才进行 merge、rename 或进一步收紧内容。
- 保持 `references/note-types.md` 中定义的 note type 边界。
- 按 `references/review-checklist.md` 中的轻量日志格式写入一条简短日志。

## /lint [target]

当用户希望做维护性检查时使用。

### 行为要求

- 如果提供了 target，只 lint 该文件或目录。
- 如果没有提供 target，则 lint 整个 vault。
- 检查 orphan pages、重复或重叠的 notes、弱标题、陈旧或证据不足的表述，以及缺失链接。
- 只做安全的结构性改进。
- 按 `references/review-checklist.md` 中的轻量日志格式写入一条简短日志。

## /promote-synthesis <title-or-path>

当用户希望将一个可长期保留的 synthesis 从 `draft` 提升为 `active` 时使用。

### 校验规则

- 必须提供明确的标题或路径。
- 如果缺少参数，停止并提示：`/promote-synthesis 需要一个 synthesis 标题或路径。`

### 行为要求

- 解析目标 synthesis note。
- 确认它已经具备长期保留和复用价值。
- 将其 metadata 中的状态从 `draft` 更新为 `active`。
- 如有帮助，补充 supporting links。
- 如有需要，更新 `99_System/index.md`。
- 按 `references/review-checklist.md` 中的轻量日志格式写入一条简短日志。

## 非显而易见的操作规则

- Source notes 回答的是：这个来源具体说了什么。
- Topic notes 回答的是：这个可复用概念是什么。
- Entity notes 回答的是：这个实体为什么重要。
- Synthesis notes 回答的是：某个具体问题的可复用答案是什么。
- 当你不确定是否需要创建 topic/entity note 时，优先创建更少的 notes，而不是更多。
- `99_System/log.md` 是一个轻量、可读的变更日志。优先把新条目按倒序插入到 `# 日志` 标题下方；如果不方便，再追加到末尾。
- 对于无 target 的 `/refine`，请结合最近一条真实日志块和最近的工作流产出来判断范围。
- 推荐使用 Git 保存版本历史，但除非用户明确要求，否则不要初始化或配置 Git。
