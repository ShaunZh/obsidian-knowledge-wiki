**English** | [简体中文](./README.zh-CN.md)

# Obsidian Vault Maintainer

## Origin

This skill is based on Andrej Karpathy's April 4, 2026 gist, [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

The central idea in that article is that a personal knowledge system should not behave like classic query-time RAG, where the LLM repeatedly re-discovers the same information from raw files on every question. Instead, the LLM should incrementally maintain a persistent, interlinked markdown wiki that compounds over time. New sources are read once, distilled into durable notes, linked into existing pages, and used to update the evolving synthesis instead of being re-assembled from scratch for every query.

```mermaid
flowchart LR
    A["Raw Sources"] --> B["Persistent Wiki"]
    B --> C["Answers, Syntheses, Decisions"]
    C --> B
    D["Schema / Skill Rules"] --> B
    E["Human"] --> A
    E --> C
```

Karpathy describes three layers:

- raw sources as the immutable source of truth
- the wiki as the LLM-maintained knowledge layer
- the schema as the rule set that makes the LLM act like a disciplined wiki maintainer instead of a generic chatbot

He also highlights a small set of recurring operations: ingesting new sources, querying the wiki, periodically linting and repairing it, and maintaining special navigation files such as an index and a chronological log. The human curates sources, asks questions, and reviews the results; the LLM does the bookkeeping work of summarizing, cross-referencing, updating pages, and keeping the knowledge base coherent.

```mermaid
flowchart TD
    A["Immutable Raw Sources"] --> B["LLM-Maintained Wiki"]
    B --> C["Source Notes"]
    B --> D["Topic Notes"]
    B --> E["Entity Notes"]
    B --> F["Synthesis Notes"]
    G["Schema / Workflow Rules"] --> B
    H["Index + Log"] --> B
```

This skill is an opinionated Codex implementation of that pattern for Obsidian. In particular, it translates the article into:

- a fixed Obsidian vault layout with separate areas for raw sources, source notes, topic notes, entity notes, syntheses, templates, and system files
- explicit command workflows for `/init`, `/ingest`, `/query`, `/refine`, `/lint`, and `/promote-synthesis`
- a note taxonomy that turns the abstract "persistent wiki" idea into reusable page types
- `99_System/index.md` and `99_System/log.md` as concrete versions of the index and log described in the article
- lightweight operational rules and templates that make the workflow repeatable across sessions

The result is not a literal copy of the article. It is a constrained, practical version of the same idea: use an LLM to maintain a cumulative wiki in markdown, keep raw materials immutable, let useful answers become durable artifacts, and treat the knowledge base as something that improves with every ingest, query, and maintenance pass.

```mermaid
flowchart TD
    A["/ingest"] --> B["Read one raw source"]
    B --> C["Create or update notes"]
    C --> D["Update index"]
    D --> E["Write short log entry"]

    F["/query"] --> G["Read index first"]
    G --> H["Read relevant notes"]
    H --> I["Answer from wiki"]
    I --> J["Save reusable synthesis"]
    J --> E

    K["/refine or /lint"] --> L["Inspect recent notes or target"]
    L --> M["Tighten structure, links, titles"]
    M --> E
```

```mermaid
flowchart LR
    A["Human"] -->|"curates sources"| B["01_Raw"]
    A -->|"asks questions"| C["Codex Skill"]
    C -->|"writes and updates"| D["02_Sources / 03_Topics / 04_Entities / 05_Syntheses"]
    C -->|"maintains"| E["99_System/index.md + log.md"]
    A -->|"reviews results in"| F["Obsidian"]
    D --> F
    E --> F
```

This repository contains a Codex skill for initializing and maintaining a fixed-structure Obsidian knowledge vault.

The skill is designed for a workflow where raw materials stay immutable, reusable knowledge gets promoted into structured notes, and high-value answers are preserved as synthesis notes.

## What The Skill Does

The skill supports these workflows:

- `/init`
- `/ingest <filename>`
- `/query <question>`
- `/refine [target]`
- `/lint [target]`
- `/promote-synthesis <title-or-path>`

## Vault Layout

The skill works only with this fixed vault structure:

- `00_Schema/`
- `01_Raw/`
- `02_Sources/`
- `03_Topics/`
- `04_Entities/`
- `05_Syntheses/`
- `90_Templates/`
- `99_System/`
- `slides/`

## Workflow Model

- `01_Raw/` stores original source material and should not be edited.
- `02_Sources/` contains source-centered notes.
- `03_Topics/` contains reusable concept notes.
- `04_Entities/` contains reusable entity notes.
- `05_Syntheses/` contains reusable answers and conclusions.
- `99_System/` contains lightweight system files such as the index and log.

The skill prefers updating strong existing notes over creating new pages, and it tries to keep the vault small, reviewable, and reusable.

## Logging

The vault log is intentionally lightweight.

Each workflow writes one short entry to `99_System/log.md` using this format:

```md
## [YYYY-MM-DD HH:mm] <workflow> | <short title>
- <one-sentence summary of the current change>
```

Preferred behavior:

- Insert new entries directly below the `# 日志` heading when practical
- Otherwise append to the end
- Keep entries human-readable and brief

## Repository Structure

- [`SKILL.md`](./SKILL.md): main skill definition
- [`references/workflow-details.md`](./references/workflow-details.md): workflow step details
- [`references/note-types.md`](./references/note-types.md): note-type boundaries
- [`references/review-checklist.md`](./references/review-checklist.md): review and log rules
- [`assets/bootstrap/`](./assets/bootstrap): files copied into a newly initialized vault

## Bootstrap Output

When `/init` runs in an empty folder, it creates the fixed directory layout and copies bootstrap files including:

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

## Notes

- Git is recommended but not automatically initialized.
- The skill assumes a human reviews important changes.
- This repository defines the skill; the initialized Obsidian vault is the runtime workspace where the workflow is applied.
