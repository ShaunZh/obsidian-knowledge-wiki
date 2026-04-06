# Review checklist 与日志格式

## Review checklist

每次工作流结束后，检查：

1. 页面数量是否保持在合理范围内。
2. 标题是否简短、稳定、可复用。
3. Source/topic/entity/synthesis 的边界是否清晰。
4. 新 notes 是否链接到了支撑它们的 notes。
5. 新建的 topic/entity note 是否有明确理由。

## 必需的 review summary

结尾必须包含：
- files created
- files updated
- files renamed or merged（如有）
- human review concerns

## 日志格式

`99_System/log.md` 必须保持为轻量、可读的变更日志。不要在其中放入说明文字、示例或脚手架内容。

每次工作流执行后，必须写入且只写入一个日志块，格式如下：

```md
## [YYYY-MM-DD HH:mm] <workflow> | <short title>
- <one-sentence summary of the current change>
```

规则：
- 使用一个简短、可读的标题来概括当前变更。
- bullet 只描述本次当前变更，使用自然语言。
- 保持条目简洁、可审阅，不要把日志写成文件清单。
- 优先将新条目按倒序插入到 `# 日志` 标题下方。
- 如果当前工作流不方便倒序插入，则追加到文件末尾。
- 除非用户明确要求规范化旧日志，否则不要改写已有条目。
