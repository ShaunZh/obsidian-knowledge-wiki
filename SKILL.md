---
name: obsidian-vault-maintainer
description: initialize and maintain an obsidian-style markdown vault for long-term knowledge accumulation using codex. use when the user wants to create a vault in an empty folder, ingest a specific raw file from 01_Raw into source/topic/entity notes, answer questions from the vault and save reusable syntheses, refine recent or targeted notes, lint the vault structure, or promote a synthesis note. this skill is for the fixed vault layout with 00_schema, 01_raw, 02_sources, 03_topics, 04_entities, 05_syntheses, 90_templates, 99_system, and slides.
---

Use this skill only for the fixed vault layout below:

- `00_Schema/`
- `01_Raw/`
- `02_Sources/`
- `03_Topics/`
- `04_Entities/`
- `05_Syntheses/`
- `90_Templates/`
- `99_System/`
- `slides/`

## Command semantics

Treat the user's request as one of these workflows:

- `/init`
- `/ingest <filename>`
- `/query <question>`
- `/refine [target]`
- `/lint [target]`
- `/promote-synthesis <title-or-path>`

If the user mixes ordinary prose with one of these commands, follow the command semantics.

## Workflow overview

1. Identify the command.
2. Validate required arguments.
3. Follow the workflow steps below.
4. Make only the requested changes.
5. End with a compact review summary: created files, updated files, renamed/merged files if any, and human review concerns.

Read these references when needed:

- Workflow details: `references/workflow-details.md`
- Note type boundaries: `references/note-types.md`
- Review checklist and log format: `references/review-checklist.md`

## /init

Use when the user wants to initialize a new vault in the current directory.

### Required behavior

- First verify the current directory is empty.
- If the directory is not empty, stop and tell the user: `Please run /init in an empty folder.`
- If the directory is empty, create the fixed vault layout exactly.
- Write the bootstrap files from `assets/bootstrap/` into the new vault.
- Do not initialize Git automatically.
- After initialization, mention that Git is recommended but optional.

### Files to create

Create these directories:

- `00_Schema/`
- `01_Raw/`
- `02_Sources/`
- `03_Topics/`
- `04_Entities/`
- `05_Syntheses/`
- `90_Templates/`
- `99_System/`
- `slides/`

Create these files by copying the corresponding asset contents:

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

Use when the user wants to process exactly one raw file.

### Validation

- Require an explicit filename argument.
- If the filename is missing, stop and say: ``/ingest requires a filename from 01_Raw/.``
- Resolve the target as `01_Raw/<filename>`.
- If the file does not exist, stop and say that the file was not found in `01_Raw/`.

### Behavior

- Never modify the raw file.
- Create one source note for the raw source in `02_Sources/` using the source template.
- Create or update topic/entity notes only when clearly reusable.
- Prefer updating existing strong notes over creating new notes.
- Add internal links among relevant notes.
- Update `99_System/index.md` when a durable page is added.
- Add one short log entry to `99_System/log.md` using the exact lightweight log format in `references/review-checklist.md`.

## /query <question>

Use when the user wants an answer grounded in the vault.

### Validation

- Require a non-empty question.
- If the question is missing, stop and say: ``/query requires a question.``

### Behavior

- Read `99_System/index.md` first.
- Read only the most relevant source/topic/entity notes.
- Answer from the vault, not from raw files unless needed for verification.
- If the answer is reusable, save it in `05_Syntheses/` using the synthesis template.
- Add backlinks when useful.
- Add one short log entry using the exact lightweight log format in `references/review-checklist.md`.

## /refine [target]

Use when the user wants to improve recent results or a specific note.

### Behavior

- If a target is provided, refine only that file or directory.
- If no target is provided, refine the most recent workflow outputs using the latest relevant real log block in `99_System/log.md` together with the recent notes themselves. Ignore headings, blank lines, and any non-entry text.
- Prefer fewer, stronger notes.
- Merge, rename, or tighten notes only when it clearly improves reuse or structure.
- Preserve note-type boundaries from `references/note-types.md`.
- Add one short log entry using the exact lightweight log format in `references/review-checklist.md`.

## /lint [target]

Use when the user wants maintenance checks.

### Behavior

- If a target is provided, lint only that file or directory.
- If no target is provided, lint the whole vault.
- Check for orphan pages, duplicate or overlapping notes, weak titles, stale or weakly supported claims, and missing links.
- Make only safe structural improvements.
- Add one short log entry using the exact lightweight log format in `references/review-checklist.md`.

## /promote-synthesis <title-or-path>

Use when the user wants to promote a durable synthesis from `draft` to `active`.

### Validation

- Require an explicit title or path.
- If missing, stop and say: ``/promote-synthesis requires a synthesis title or path.``

### Behavior

- Resolve the synthesis note.
- Confirm it is already durable and reusable.
- Update its metadata from `draft` to `active`.
- Add supporting links if useful.
- Update `99_System/index.md` if needed.
- Add one short log entry using the exact lightweight log format in `references/review-checklist.md`.

## Non-obvious operating rules

- Source notes answer: what this source says.
- Topic notes answer: what this reusable concept is.
- Entity notes answer: why this entity matters.
- Synthesis notes answer: what the reusable answer to a specific question is.
- When unsure whether to create a topic/entity note, create fewer notes, not more.
- `99_System/log.md` is a lightweight human-readable change log. Prefer inserting new entries in reverse chronological order directly below the `# Log` heading. If that is not practical, append to the end instead.
- Use the latest real log block together with the recent workflow outputs to determine scope for `/refine` without a target.
- Recommend Git for version history, but never initialize or configure Git unless the user explicitly asks.
