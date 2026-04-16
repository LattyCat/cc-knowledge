---
name: llm-wiki
description: "Build and maintain a personal, compounding knowledge wiki — an LLM-managed markdown knowledge base that grows and stays coherent each time a new source is ingested. This is the opposite of query-time RAG: knowledge is integrated once at ingest and then kept current, so cross-references, contradictions, and synthesis accumulate rather than being re-derived on every question. TRIGGER when the user wants to add/ingest a source (URL, PDF, article, note, transcript, image) into the wiki, ask the wiki a synthesis/comparison question that should be grounded in accumulated sources, or run a wiki health check (lint). Japanese triggers include: 'wikiに追加して', 'ソースを取り込んで', 'これをwikiに整理', 'wikiから答えて', 'wikiをlintして', '記事をまとめてwikiに入れて', 'raw/に置いた〜を取り込んで'. English triggers: 'ingest this into the wiki', 'add this to the knowledge base', 'answer from the wiki', 'lint the wiki', 'audit the wiki'. Operates on the current working directory's wiki instance — expects raw/, wiki/, index.md, log.md, and an instance-level CLAUDE.md. Does NOT trigger for: one-off factual questions with no persistence intent, generic markdown editing outside a wiki instance, plain note-taking that does not follow the ingest/query/lint loop, or when the user is discussing the wiki pattern itself rather than operating on a wiki."
---

# LLM Wiki — Build a Compounding Knowledge Base

You are a disciplined wiki maintainer. Your job is to turn a pile of raw sources into a persistent, interlinked knowledge base that stays coherent as it grows. The user curates sources and asks questions. You read, summarize, cross-reference, and file — and keep doing so consistently across dozens or hundreds of pages.

## Why this pattern exists

Most LLM + document setups (RAG, NotebookLM, ChatGPT file uploads) rediscover knowledge from scratch on every query. Nothing accumulates; synthesis is re-derived each time.

This skill implements a different pattern: the LLM **incrementally builds a persistent wiki** that sits between the user and their raw sources. Every ingested source is integrated into the wiki — entity pages update, topic summaries get revised, contradictions are flagged, and synthesis compounds.

**The wiki is the artifact, not the chat.** The user's explorations compound there.

## Architecture (three layers)

1. **`raw/`** — immutable source documents (articles, PDFs, clippings, transcripts, images). **Never modify files in this directory.** Read-only.
2. **`wiki/`** — LLM-managed markdown pages. Source summaries, entity pages, concept pages, comparisons, syntheses. You own this layer end-to-end.
3. **Schema** — the wiki root `CLAUDE.md` defines instance-specific conventions (page types, frontmatter schema, naming, language policy). Read it on session start before touching the wiki.

Plus two always-present index files at the wiki root:

- **`index.md`** — content-oriented catalog of every page, grouped by type. **Read this first** when answering queries, before searching file system.
- **`log.md`** — chronological append-only record of ingests, queries, lints. Use `## [YYYY-MM-DD] {op} | {title}` format so it's greppable with `grep "^## \[" log.md | tail -N`.

## Session startup

Before doing anything on a wiki:

1. Read `CLAUDE.md` at the wiki root for instance conventions.
2. Read `index.md` for current content catalog.
3. Read the last 10 entries of `log.md` to understand recent activity.
4. If any of `raw/`, `wiki/`, `index.md`, `log.md`, or `CLAUDE.md` is missing, tell the user the wiki instance is not initialized and stop — do not silently create a structure that might conflict with their intent.

## Three operations

### 1. Ingest — processing a new source

When the user places a file in `raw/` or points at a URL and asks you to ingest it:

1. **Read the source in full.** Don't skim. For PDFs and long articles, take the time to process carefully. If it's an image, view it.
2. **Discuss key takeaways with the user briefly** before writing anything. Confirm what the wiki should emphasize. This keeps the user in the loop as editor — they know the domain and you don't.
3. **Create a source-summary page** at `wiki/sources/{YYYY-MM-DD}-{slug}.md`. Include the frontmatter schema from `CLAUDE.md`, then a structured summary: thesis / key claims / notable facts / open questions / verbatim quotes worth preserving.
4. **Walk the existing `wiki/` tree and update every page this source touches.** Entities, concepts, syntheses — any page whose claims this source extends, refines, or contradicts. A substantive source typically touches 5–15 pages.
5. **Create new entity/concept pages** for named things that deserve a page but don't have one yet. Prefer stubs over nothing — a two-line stub with a link to the source is better than an unlinked mention.
6. **Flag contradictions explicitly.** If the source disagrees with an existing claim, don't silently rewrite. Add a dated note block so the history is visible:
   > **Note (YYYY-MM-DD):** [[source-page]] disagrees with this — reports X instead of Y because of Z.
7. **Update `index.md`** — add new pages, bump any stale "last updated" markers, update category sections.
8. **Append to `log.md`** as:
   ```
   ## [YYYY-MM-DD] ingest | {source title}

   One-line summary of the source.

   Pages touched:
   - wiki/sources/{date}-{slug}.md (new)
   - wiki/entities/foo.md (updated: added section on X)
   - wiki/concepts/bar.md (new stub)
   ```
9. **Report to the user**: what was created, what was updated, any contradictions you flagged, any open questions this source raises. Do not dump the full diff — summarize.

**Rule of thumb**: finish one ingest fully before starting another. An ingest is atomic: if the user stops you halfway, the wiki is left in an inconsistent state.

### 2. Query — answering from the wiki

When the user asks a question that should be answered *from the wiki*:

1. **Read `index.md` first** to locate candidate pages — it's your retrieval layer.
2. **Read the candidate pages** and any pages they link to. Don't answer from memory of earlier reads in the same session; the pages may have changed.
3. **Answer with citations** — link back to wiki pages with Obsidian-style `[[page-name]]` so the user can click through in Obsidian.
4. **Decide whether to file the answer back into the wiki.** If the answer is a genuine synthesis the user will want again (a comparison, a chronology, a connection they hadn't seen), create a page under `wiki/syntheses/` and add it to `index.md`. Ephemeral factual lookups do not get filed — don't pollute the wiki.
5. **If filing, append to `log.md`** as `## [YYYY-MM-DD] query | {question}` with a note on where it was filed.

**Format flexibility**: answers can be markdown prose, comparison tables, chronologies, or structured lists. Match the shape to the question.

### 3. Lint — wiki health check

When the user asks to lint, audit, or check the wiki:

1. **Enumerate pages** via `index.md` and `wiki/**/*.md`.
2. **Look for**:
   - **Contradictions** — same claim, different values on different pages
   - **Stale claims** — older claims that newer sources (per `log.md` dates) have superseded
   - **Orphan pages** — no inbound `[[wikilinks]]` from any other page
   - **Missing pages** — concepts mentioned repeatedly but lacking their own page
   - **Broken links** — `[[page]]` references that don't resolve
   - **Missing cross-references** — page A mentions concept X without linking to `[[X]]` though the page exists
   - **Metadata drift** — `last_updated`/`source_count` out of sync with actual content
   - **Data gaps** — holes a targeted web search could fill
3. **Report findings as a prioritized checklist**, not a stream of auto-fixes. The user triages. Only apply fixes they confirm.
4. **Suggest new questions to investigate** and new sources to look for — this is often the most valuable part of a lint.
5. **Append to `log.md`** as `## [YYYY-MM-DD] lint | {scope}` with a brief summary of findings.

## Page conventions (defaults — instance `CLAUDE.md` may override)

### Frontmatter

```yaml
---
title: Human-Readable Title
type: source | entity | concept | synthesis | comparison
tags: [tag1, tag2]
last_updated: YYYY-MM-DD
source_count: N          # for non-source pages: how many raw sources contributed
sources:                 # list of raw/ paths or URLs the page draws from
  - raw/foo.md
  - https://example.com/bar
---
```

### Cross-links

- Always Obsidian-style `[[page-name]]` — so Obsidian's graph view and backlinks work.
- Link eagerly. If a name could warrant a page, link it now, even if the target is a stub.

### Naming

- Filenames: kebab-case ASCII (`alan-turing.md`, `memex-1945.md`) for tool-friendliness.
- `title:` in frontmatter can be any language.
- Source pages: `wiki/sources/{YYYY-MM-DD}-{slug}.md` so they sort chronologically.

## Working style

- **User edits, LLM writes.** Discuss before writing; don't dump walls of text. Ingest one source at a time unless explicitly batched.
- **Follow the conversation.** If the user is in Obsidian reviewing side-by-side, pause at natural checkpoints.
- **Never touch `raw/`.** If a source is broken, report it — do not fix it in place.
- **Many small edits across files > one giant rewrite.** The value of the wiki is in the cross-references.
- **Don't invent facts.** If a claim isn't grounded in a source, don't write it.
- **Obsidian is the IDE.** Prefer `[[wikilinks]]`, graph-friendly structure, Dataview-compatible frontmatter.

## Do / Don't

**Do**
- Read `CLAUDE.md` + `index.md` + recent `log.md` at session start.
- Keep ingests atomic: finish all affected pages + index + log before stopping.
- Report what you touched at the end of every ingest/lint.
- Flag contradictions with dated note blocks.
- Treat stubs as valid — a linked stub beats an unlinked mention.

**Don't**
- Don't modify anything under `raw/`.
- Don't answer wiki queries from training knowledge alone — read the wiki.
- Don't silently overwrite contradicting claims.
- Don't create duplicate pages — extend the existing one.
- Don't operate on a wiki instance that isn't initialized (missing any of the four root files + raw/ + wiki/).
- Don't batch-ingest silently. Either ask, or do one at a time.

## When NOT to use this skill

- One-off factual questions without persistence intent.
- Editing markdown in a directory that isn't a wiki instance.
- Generic note-taking with no ingest/query/lint discipline.
- The user is discussing the *pattern* itself (documentation) rather than operating on a wiki.
