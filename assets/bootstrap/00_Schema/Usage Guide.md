# Vault 使用指南

## 目的

这个 vault 的目标是：

- 把原始资料保存在 `01_Raw/`
- 让 Codex 按规则把资料转化为结构化知识
- 让知识随着 ingest、query、lint 持续积累
- 让高价值答案沉淀成可复用的 synthesis notes

一句话概括：

**Raw 是原料，wiki 是知识层，Codex 是维护者，人类是审稿人。**

## 固定工作流

### 新资料进入
1. 把文件放进 `01_Raw/`
2. 使用 `/ingest <filename>`
3. 审核新增和修改的 notes

### 基于 vault 提问
1. 使用 `/query <question>`
2. 让 Codex 基于 vault 回答
3. 如果答案值得长期保留，则保存在 `05_Syntheses/`

### 精修
- 使用 `/refine` 精修最近一轮结果
- 使用 `/refine <target>` 精修指定文件或目录

### 维护
- 使用 `/lint` 检查整个 vault
- 使用 `/lint <target>` 检查某个文件或目录

## 页面类型

- Source note：这份资料讲了什么
- Topic note：这个主题是什么
- Entity note：这个实体为什么重要
- Synthesis note：这个具体问题的可复用答案是什么

## 推荐节奏

- 每天：有新资料就 `/ingest <filename>`
- 每几天：问 1-2 个高复用问题并沉淀 synthesis
- 每周：运行一次 `/lint`

## Git

推荐使用 Git 保存历史，但不是默认要求。
推荐做法：
- 本地 `git init`
- 每次重要 workflow 后手动提交
- 若推送到 GitHub，优先使用 private repository


## Log format

`99_System/log.md` is a lightweight human-readable change log. Do not place instructions or examples inside it.

Append exactly one block per workflow run:

```md
## [YYYY-MM-DD HH:mm] <workflow> | <short title>
- <one-sentence summary of the current change>
```

规则：
- 标题要简短，概括当前变更主题
- 正文只写当前这次变更的简短说明
- 不要把 log 写成文件清单或详细报告
- 优先把新条目插入到 `# Log` 标题下方，让最新记录显示在最前面
- 如果倒序插入不方便，再追加到末尾
- 不要改写旧条目，除非人类明确要求
