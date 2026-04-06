# 工作流细节

## /init

1. 确认当前目录为空。
2. 如果非空，立即停止。
3. 创建固定的目录结构。
4. 将 bootstrap assets 复制到对应位置。
5. 报告已创建的目录和文件。
6. 将 Git 作为可选的下一步建议给用户。

## /ingest <filename>

1. 校验文件名参数。
2. 读取目标 raw 文件。
3. 创建或更新一个 source note。
4. 提取关键观点、主张、实体和可复用主题。
5. 仅在明确有复用价值时，创建或更新 topic/entity notes。
6. 添加链接。
7. 更新 system index。
8. 写入一条简短的变更日志。
9. 报告 created files、updated files 和需要人工关注的 review concerns。

## /query <question>

1. 先读取 system index。
2. 只读取最相关的 notes。
3. 基于 vault 起草答案。
4. 如果答案可复用，则保存为 synthesis note。
5. 添加链接。
6. 写入一条简短的变更日志。
7. 报告 created files 和 updated files。

## /refine [target]

1. 判断是否提供了 target。
2. 如果没有，则检查最近相关的日志条目和最近的工作流产出。
3. 精修结构、标题和链接。
4. 优先保留更少但更强的 notes。
5. 写入一条简短的变更日志。
6. 报告 renamed、merged、created 和 updated files。

## /lint [target]

1. 确定范围。
2. 检查结构薄弱和内容陈旧的问题。
3. 只做安全的结构性修改。
4. 写入一条简短的变更日志。
5. 报告变更以及仍然存在的 concerns。
