# cc-wiki — LLM Wiki Instance

This directory is an **LLM Wiki instance**. The skill at `.claude/skills/llm-wiki/SKILL.md` defines the full pattern and operations (ingest / query / lint). This file records the *instance-specific* conventions that override skill defaults.

> On session start, read `.claude/skills/llm-wiki/SKILL.md` for methodology, then this file for instance overrides, then `index.md` for current content, then the last few entries of `log.md` for recent activity.

## Directory layout

```
cc-wiki/
├── raw/                           # Immutable source documents (read-only)
│   └── assets/                    # Images, attachments referenced by sources
├── wiki/                          # LLM-managed markdown pages
│   ├── sources/                   #   Per-source summary pages
│   ├── entities/                  #   People, places, things with their own page
│   ├── concepts/                  #   Ideas, topics, methods, frameworks
│   └── syntheses/                 #   Cross-source comparisons, analyses, filed queries
├── index.md                       # Content catalog — read first when querying
├── log.md                         # Chronological ingest/query/lint log
├── README.md                      # Japanese user guide
├── CLAUDE.md                      # This file — instance configuration
└── .claude/skills/llm-wiki/
    └── SKILL.md                   # Skill definition
```

## Frontmatter schema (this instance)

All wiki pages use:

```yaml
---
title: 人間向けタイトル
type: source | entity | concept | synthesis | comparison
tags: [tag1, tag2]
last_updated: YYYY-MM-DD
source_count: 1
sources:
  - raw/some-article.md
---
```

`source_count` tracks how many raw sources contributed to a non-source page. Bump it every time you update the page from a new source.

## Naming

- Filenames: **kebab-case ASCII** (`alan-turing.md`, `memex-1945.md`).
- `title:` frontmatter: Japanese is fine.
- Source pages: `wiki/sources/{YYYY-MM-DD}-{slug}.md`.

## Language policy

- `raw/` — keep the source's original language. Do not translate source files.
- `wiki/` — **Japanese prose** by default (per user global preference). Technical identifiers, code samples, and file paths stay English.
- `index.md` — Japanese titles + English filenames side by side.
- `log.md` — **English** (greppable, short).

## Cross-links

- Always Obsidian-style `[[page-name]]` (ASCII filename, no extension).
- Link eagerly. Create stubs rather than leaving mentions orphaned.

## Ingest checklist (quick)

1. Read source in full.
2. Discuss takeaways with user briefly.
3. Write `wiki/sources/{date}-{slug}.md`.
4. Walk `wiki/` and update every affected entity / concept / synthesis page.
5. Create stubs for any new named concepts.
6. Update `index.md`.
7. Append to `log.md` as `## [YYYY-MM-DD] ingest | {title}` with a one-line summary and bulleted list of pages touched.
8. Report to user.

Full procedure: `.claude/skills/llm-wiki/SKILL.md` → "Three Operations → Ingest".

## Tooling assumptions

- **Obsidian** opened in parallel for browsing. Graph view and backlinks expected to work.
- **Git** optional but recommended. Group commits by ingest/query/lint op.
- **No embeddings / no vector search.** `index.md` is the retrieval layer; keep it accurate.

## Non-goals

- No auto-translation of raw sources.
- No automatic fixing of lint findings — always present as a checklist for user triage.
- No modifications under `raw/` — ever.
