# Plan: Swedish Housing Archive Agent Architecture
**Status:** COMPLETED
**Date:** 2026-03-31
**Goal:** Design and implement the agent architecture, rules, and CLAUDE.md configuration for structured extraction and synthesis of Swedish housing archive documents.

---

## Context

This project processes 20th-century Swedish housing documents (municipal records, parliamentary documents, government statistical reports) in Swedish, producing:
1. Per-document structured English summaries (Markdown) — functioning as finding aids, not research syntheses
2. Four running thematic synthesis documents (policy/legislation, demographics, construction details, documentary cross-references)

**User context:** The user does not read Swedish and cannot catch translation errors independently. Summaries must be accurate and document-specific above all else. The primary use is to determine which documents are worth reading in full.

The existing repo infrastructure (.claude/, CLAUDE.md, templates, scripts) is a fork of the Sant'Anna academic workflow, which is lecture-slide oriented. We need to adapt it for archival document processing — new agents, new rules, updated CLAUDE.md — without breaking the generic template structure.

**Documents live on an external path** — this will be configured in a later phase. For now, agents assume documents are reachable via a path provided by the user.

---

## Folder Structure (new directories to create)

```
extract-archive-info/
├── summaries/                    # Per-document structured Markdown summaries
│   ├── municipal/
│   ├── parliamentary/
│   └── statistical/
├── synthesis/                    # Four running thematic synthesis documents
│   ├── policy-legislation.md
│   ├── demographics.md
│   ├── construction.md
│   └── cross-references.md
├── index/
│   └── document-registry.md      # Master index of all processed documents
└── quality_reports/              # (existing) — plans, logs, merge reports
```

Note: `documents/` directories are not created in-repo — documents live on an external path to be configured later.

---

## Translation Approach

**Approach C: Read Swedish → write English summary directly.**

The ingester reads the document in Swedish, comprehends it natively, and produces the English summary directly without an intermediate artifact. This is the most efficient approach and avoids compounding errors from full-document translation.

**When translation is uncertain:** Use the Swedish term rather than guessing. Do not force an English rendering when the correct translation is unclear. The Swedish term should appear in the `## Flags for Review` section (see summary schema below) so the user can check it manually.

**Two-pass ingestion (within the agent):**
1. **Pass 1 (internal):** Extract raw facts from the document as a bulleted list — what is actually stated, no prose, no translation yet. This grounds the agent before writing.
2. **Pass 2:** Write the English summary from the extracted facts only. The Pass 1 extraction is not saved; it is a working step.

---

## Hallucination Prevention Principles

These apply to the `document-ingester` agent and must be stated explicitly in its instructions:

1. **Evidence only:** Every factual claim must be directly present in the document. No inference, no gap-filling, no "likely" or "probably."
2. **Explicit gaps:** If a summary section has no relevant content in the document, write "Not addressed in this document." Never leave a section empty or infer content.
3. **Source references:** Key quantitative facts (numbers, dates, names, quantities) must note where in the document they appear (page or section reference where possible).
4. **Distinguish facts from interpretation:** If an interpretation is offered, it must be clearly labeled as such and kept brief.
5. **Use Swedish when uncertain:** Never force a translation. If the correct English rendering is unclear, retain the Swedish term and flag it.

---

## Summary Schema (Finding-Aid Structure)

Each summary file follows this structure. Thematic sections are replaced with a finding-aid layout that is harder to hallucinate:

```yaml
---
document_id: [unique slug, e.g. municipal-gothenburg-1947-annual]
source_type: [municipal | parliamentary | statistical]
title_original: [Swedish title]
title_english: [English translation, or Swedish if uncertain]
institution: [issuing body]
date: [YYYY or YYYY-MM-DD]
location: [city/region if applicable]
pages: [N]
ocr_quality: [clean | mixed | poor]
processed_date: 2026-MM-DD
themes: [list of applicable themes from: policy-legislation, demographics, construction, cross-references]
confidence: [high | medium | low]
---
```

Body sections (required):

- `## What This Document Is` — 2–3 sentences: document type, issuing body, date, purpose. No facts beyond identification.
- `## What It Contains` — bullet list of the actual contents: what data, decisions, statements, tables, or records are present. One bullet per distinct item. No prose.
- `## Key Facts` — specific quantitative or named facts (numbers, dates, names, legislation references), each with a page/section reference where possible. If no key facts are present, write "None identified."
- `## Relevant Themes` — for each of the four themes, one sentence: either what the document contributes to that theme, or "Not addressed."
- `## Documentary Cross-References` — other documents, legislation, statistical series, or prior reports cited or referenced within this document. If none, write "None identified."
- `## Source Anchors` — 2–5 passages: Swedish original + English translation side by side. Must include: any passage underlying a `[TR?]` flag, and the passage(s) supporting the most important fact. This section provides ground truth for later verification.
- `## Flags for Review` — **bounded section** (aim for 3–5 items maximum; if more arise, prioritize the most consequential). Each flag is one line:
  - `[TR?]` — Swedish term retained or translation uncertain: the Swedish term, brief note on why it was retained
  - `[OCR?]` — OCR reading uncertain: the passage, what the likely reading is
  - `[GAP]` — relevant information appears to be missing or illegible from the document
  - Format: `[FLAG-TYPE] page X — brief description`
- `## Recommended Follow-Up` — one sentence: is this document worth reading in full, and if so, which section?

---

## Agents to Create

### 1. `document-ingester` (`/.claude/agents/document-ingester.md`)

**Purpose:** Process a single document and produce a structured Markdown summary.
- Accepts a path to a PDF or OCR `.txt` file
- Uses two-pass approach: internal fact extraction (Swedish) → English summary
- Applies hallucination prevention principles throughout
- Uses Swedish terms when translation is uncertain; flags them in `## Flags for Review`
- Keeps `## Flags for Review` to 3–5 items maximum; prioritizes consequential flags
- Outputs to `summaries/{source-type}/{document-id}.md` following canonical schema
- Tools: Read, Bash, Glob, Grep

### 2. `archive-reviewer` (`/.claude/agents/archive-reviewer.md`)

**Purpose:** Quality-control a completed summary. Read-only; produces a report.
- Checks all required schema fields are populated
- Verifies every `## Key Facts` entry has a source reference
- Flags any body section that is neither "Not addressed" nor populated (empty sections indicate potential hallucination risk)
- Checks that all `[TR?]` and `[OCR?]` items in the body are documented in `## Flags for Review`
- Spot-checks `## Source Anchors`: Swedish original and English translation should be semantically aligned
- Checks `## Flags for Review` length — if >7 items, flag as "review section too long; consider reducing or splitting document"
- Verifies internal consistency (dates, institutions, document IDs)
- Outputs to `quality_reports/{document-id}_archive_review.md`
- Tools: Read, Grep, Glob

### 3. `thematic-synthesizer` (`/.claude/agents/thematic-synthesizer.md`)

**Purpose:** Update one thematic synthesis document by incorporating newly processed summaries.
- Accepts a theme name (`policy-legislation` | `demographics` | `construction`) and a list of summary files to incorporate
- Reads the current synthesis file and all specified summaries
- Produces an updated synthesis: chronologically organized, with source citations to document IDs
- Preserves prior synthesis content; adds new material without redundancy
- Outputs to `synthesis/{theme}.md`
- Tools: Read, Glob, Grep

### 4. `cross-reference-tracker` (`/.claude/agents/cross-reference-tracker.md`)

**Purpose:** Specialist for the documentary cross-references dimension.
- Scans all summaries for `## Documentary Cross-References` sections
- Builds/updates `synthesis/cross-references.md` as a structured network: document → referenced documents
- Flags documents that appear frequently as reference targets (likely foundational sources)
- Tools: Read, Glob, Grep

---

## Rules to Create

### 1. `archival-document-schema.md` (`/.claude/rules/archival-document-schema.md`)

**Path scope:** `summaries/**/*.md`

Defines the canonical YAML front-matter + body structure for every summary document. References the finding-aid schema above. Enforces hallucination prevention principles.

### 2. `swedish-translation-protocol.md` (`/.claude/rules/swedish-translation-protocol.md`)

Guidelines for Swedish → English translation in archival context:
- **When uncertain, use Swedish** — never force a translation; flag with `[TR?]`
- Render institutional names in English with Swedish original in parentheses on first use, if translation is confident
- Key administrative vocabulary: maintain glossary of standard translations (in `archival-knowledge-base.md`)
- Period-specific orthography (pre-1906 reform spellings, etc.)
- OCR error patterns in Swedish (å/a confusion, ö/o, etc.)
- Flag dates in Julian vs Gregorian calendar if relevant

### 3. `archival-orchestrator.md` (`/.claude/rules/archival-orchestrator.md`)

**Path scope:** `summaries/**`, `synthesis/**`

The pipeline loop:

```
Document path provided
    ↓
[INGEST] document-ingester → summaries/{type}/{id}.md
    ↓
[REVIEW] archive-reviewer → quality_reports/{id}_archive_review.md
    ↓         If CRITICAL issues → fix → re-review (max 2 rounds)
[SYNTHESIZE] thematic-synthesizer (relevant themes only)
    ↓
[CROSS-REF] cross-reference-tracker (update synthesis/cross-references.md)
    ↓
[INDEX] update index/document-registry.md
    ↓
[COMMIT] when user signals
```

Quality threshold: summary must score ≥ 80/100 to commit. Synthesis documents are living — no hard threshold.

Scoring rubric:

| Issue | Deduction |
|-------|-----------|
| Missing required schema field | -15 |
| Key fact without source reference | -10 |
| Empty section (not "Not addressed") | -10 |
| Undocumented `[TR?]` or `[OCR?]` in body | -10 |
| Summary < 2 sentences in "What This Document Is" | -5 |
| "What It Contains" has fewer than 3 bullets (unless document is very short) | -5 |
| Flags for Review section > 7 items | -5 |

### 4. `archival-knowledge-base.md` (`/.claude/rules/archival-knowledge-base.md`)

**Path scope:** `summaries/**`, `synthesis/**`

Project-specific reference for consistent interpretation:
- Glossary of Swedish housing administration terms (built up as documents are processed)
- Standard institution name translations
- Key legislation register (laws and their dates)
- Document series register (recurring statistical series, parliamentary series)
- Known document cross-reference relationships (pre-populated as we process)

---

## CLAUDE.md Updates

Replace placeholder fields with:
- **Project:** Swedish Housing Archives — Dropbox Million Program
- **Folder structure table:** updated to show summaries/, synthesis/, index/ (documents/ removed — external path)
- **Commands section:** add document ingestion command
- **Current Project State table:** replaced with Document Registry pointer (`index/document-registry.md`)
- **Beamer Custom Environments / Quarto CSS Classes tables:** replace with archival schema quick-reference
- **Quality gates:** 80/100 for summary commits; synthesis documents are living (no hard gate); 60/100 for partial/flagged summaries

---

## Files to Create/Modify

| Action | File |
|--------|------|
| CREATE | `.claude/agents/document-ingester.md` |
| CREATE | `.claude/agents/archive-reviewer.md` |
| CREATE | `.claude/agents/thematic-synthesizer.md` |
| CREATE | `.claude/agents/cross-reference-tracker.md` |
| CREATE | `.claude/rules/archival-document-schema.md` |
| CREATE | `.claude/rules/swedish-translation-protocol.md` |
| CREATE | `.claude/rules/archival-orchestrator.md` |
| CREATE | `.claude/rules/archival-knowledge-base.md` |
| MODIFY | `CLAUDE.md` |
| MODIFY | `.claude/WORKFLOW_QUICK_REF.md` (if exists) |
| CREATE | `index/document-registry.md` (empty registry) |
| CREATE | `synthesis/policy-legislation.md` (empty stub) |
| CREATE | `synthesis/demographics.md` (empty stub) |
| CREATE | `synthesis/construction.md` (empty stub) |
| CREATE | `synthesis/cross-references.md` (empty stub) |
| CREATE | `summaries/municipal/.gitkeep` |
| CREATE | `summaries/parliamentary/.gitkeep` |
| CREATE | `summaries/statistical/.gitkeep` |

---

## Verification

After implementation:
1. Read each new agent file — confirm two-pass approach, hallucination prevention principles, and output paths are correct
2. Read each new rule file — confirm path scopes are set correctly
3. Read updated CLAUDE.md — confirm no placeholder text remains
4. Confirm all stub directories and synthesis files exist
5. No compilation/rendering needed (no code to run at this stage)

---

## What We Are NOT Doing (Scope Boundaries)

- Not configuring external document paths (later phase)
- Not building a database or vector search index (out of scope for now)
- Not writing any R/Python analysis scripts (later phase)
- Not modifying existing slide/LaTeX agents (they remain intact for the template)
- Not removing existing skills (all skills stay; unused ones are inert)
