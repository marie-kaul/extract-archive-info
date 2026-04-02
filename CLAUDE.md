# CLAUDE.MD -- Swedish Housing Archives

**Project:** Swedish Housing Archives — Dropbox Million Program
**Branch:** main

---

## Core Principles

- **Plan first** — enter plan mode before non-trivial tasks; save plans to `quality_reports/plans/`
- **Verify after** — confirm output at the end of every task
- **Accuracy over completeness** — summaries must be trustworthy; gaps are better than guesses
- **Evidence only** — every claim in a summary must be directly present in the source document
- **Use Swedish when uncertain** — never force a translation; flag with `[TR?]` instead
- **[LEARN] tags** — when corrected, save `[LEARN:category] wrong → right` to MEMORY.md

---

## Folder Structure

```
extract-archive-info/
├── CLAUDE.md                    # This file
├── .claude/                     # Rules, agents, skills, hooks
├── summaries/                   # Per-document structured English summaries (finding aids)
│   ├── municipal/
│   ├── parliamentary/
│   └── statistical/
├── synthesis/                   # Four running thematic synthesis documents
│   ├── policy-legislation.md
│   ├── demographics.md
│   ├── construction.md
│   └── cross-references.md
├── index/
│   └── document-registry.md    # Master index of all processed documents
├── quality_reports/             # Plans, session logs, archive review reports
├── explorations/                # Research sandbox
├── templates/                   # Session log, quality report templates
└── master_supporting_docs/      # Supporting papers

Documents live at:
`/Users/mariekaul/Dropbox (Personal)/Academia Corner (active)/research projects (formal)/dropbox-million-program/read/in-swedish/documents from johan at boverket/docs_from_archive_3103/`

Organized in 5 parts (part1–part5). **Documents within a part are of similar type; documents across parts may differ significantly.** Ignore `all_merged.pdf`. See `.claude/rules/archival-knowledge-base.md` for part inventory and document type notes.
```

---

## Document Processing Pipeline

```
Document path provided
    ↓ document-ingester agent
summaries/{type}/{id}.md
    ↓ archive-reviewer agent
quality_reports/{id}_archive_review.md  (score >= 80 to proceed)
    ↓ thematic-synthesizer agent (per applicable theme)
synthesis/{theme}.md
    ↓ cross-reference-tracker agent
synthesis/cross-references.md
    ↓ update index/document-registry.md
    ↓ commit when user signals
```

---

## Quality Thresholds

| Score | Gate | Meaning |
|-------|------|---------|
| 80 | Commit summary | All required fields, evidence anchored, flags documented |
| 90 | High confidence | No flags, full coverage |
| 60 | Exploration | Partial, flagged for follow-up |

Synthesis documents are living — no hard quality gate.

---

## Archival Schema Quick Reference

| Field | Values |
|-------|--------|
| `source_type` | `municipal` \| `parliamentary` \| `statistical` \| `administrative` |
| `ocr_quality` | `clean` \| `mixed` \| `poor` |
| `confidence` | `high` \| `medium` \| `low` |
| `themes` | `policy-legislation`, `demographics`, `construction`, `cross-references` |

**Flag markers:**
- `[TR?]` — translation uncertain, Swedish term retained
- `[OCR?]` — OCR reading uncertain
- `[GAP]` — content missing or illegible

---

## Key Rules

| Rule | Scope | Purpose |
|------|-------|---------|
| `archival-document-schema.md` | `summaries/**` | Canonical summary schema |
| `swedish-translation-protocol.md` | `summaries/**`, `synthesis/**` | Translation guidelines + term glossary |
| `archival-orchestrator.md` | `summaries/**`, `synthesis/**` | Pipeline loop + scoring rubric |
| `archival-knowledge-base.md` | `summaries/**`, `synthesis/**` | Term glossary, institutions, legislation |

---

## Current Project State

See `index/document-registry.md` for the master list of processed documents.

| Synthesis | File | Status |
|-----------|------|--------|
| Policy & Legislation | `synthesis/policy-legislation.md` | Empty — awaiting documents |
| Demographics | `synthesis/demographics.md` | Empty — awaiting documents |
| Construction | `synthesis/construction.md` | Empty — awaiting documents |
| Cross-References | `synthesis/cross-references.md` | Empty — awaiting documents |
