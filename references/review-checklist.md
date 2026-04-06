# Review checklist and log format

## Review checklist

After each workflow, check:

1. Page count stayed reasonable.
2. Titles are short, stable, and reusable.
3. Source/topic/entity/synthesis boundaries are clear.
4. New notes link to supporting notes.
5. Any new topic/entity note is clearly justified.

## Required review summary

Always end with:
- files created
- files updated
- files renamed or merged if any
- human review concerns

## Log format

`99_System/log.md` must remain a lightweight human-readable change log. Do not place instructions, examples, or scaffolding in it.

Append exactly one block per workflow run using this exact structure:

```md
## [YYYY-MM-DD HH:mm] <workflow> | <short title>
- <one-sentence summary of the current change>
```

Rules:
- Use a short human-readable title that describes the current change.
- The bullet should describe only the current change in plain language.
- Keep the entry concise and reviewable. Do not turn the log into a file inventory.
- Prefer reverse-chronological insertion directly below the `# Log` heading.
- If reverse insertion is not practical in the current workflow, append the new block to the end instead.
- Do not rewrite older entries unless the user explicitly asks to normalize the log.
