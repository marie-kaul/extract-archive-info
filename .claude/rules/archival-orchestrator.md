---
paths:
  - "summaries/**"
  - "synthesis/**"
  - "index/**"
---

# Archival Orchestrator Protocol

This rule governs the document processing pipeline. It replaces the slide-focused orchestrator for all work in `summaries/`, `synthesis/`, and `index/`.

## The Pipeline

```
Document path provided by user
        ↓
[INGEST]    document-ingester agent
            → summaries/{type}/{document-id}.md
        ↓
[REVIEW]    archive-reviewer agent
            → quality_reports/{document-id}_archive_review.md
            Score >= 80? → continue
            Score < 80?  → fix flagged sections → re-review (max 2 rounds)
        ↓
[SYNTHESIZE] thematic-synthesizer agent
             Run for each theme listed in summary's `themes` field
             → synthesis/policy-legislation.md (if applicable)
             → synthesis/demographics.md (if applicable)
             → synthesis/construction.md (if applicable)
        ↓
[CROSS-REF] cross-reference-tracker agent
            → synthesis/cross-references.md
        ↓
[INDEX]     Update index/document-registry.md (see format below)
        ↓
[COMMIT]    When user signals — not automatic
```

## Quality Gate

- Summary score >= 80: proceed to synthesis
- Summary score < 80: fix and re-review (max 2 rounds)
- After 2 failed rounds: present to user with remaining issues — do not commit

## Scoring Rubric

| Issue | Deduction |
|-------|-----------|
| Missing required schema field | -15 |
| Key Fact without source reference | -10 per instance |
| Empty section (not "Not addressed") | -10 per instance |
| Undocumented [TR?] or [OCR?] in body | -10 per instance |
| Source Anchor missing for [TR?] passage | -7 |
| Flags for Review > 7 items | -5 |
| Poor OCR quality but no flags | -5 |
| "What It Contains" < 3 bullets (non-trivial doc) | -5 |
| confidence inconsistent with flag count | -3 |

## Document Registry Format

`index/document-registry.md` is the master index of all processed documents.

When indexing a new document, append a row to the registry table:

| document_id | source_type | date | institution | themes | confidence | score | processed_date |
|-------------|-------------|------|-------------|--------|------------|-------|----------------|

## Synthesis Documents

Synthesis documents are living — they have no hard quality threshold. They grow as more documents are processed. Never delete or restructure existing synthesis content; append only.

## What This Orchestrator Does NOT Handle

- Compilation, rendering, or deployment (no code runs in this pipeline)
- Lecture slides or LaTeX (use the standard orchestrator-protocol.md for those)
- Committing to git (user signals when to commit)

## Error Handling

If the document-ingester cannot process a file (corrupt PDF, unreadable OCR):
1. Document the failure in `quality_reports/{document-id}_ingest_error.md`
2. Note what was attempted and why it failed
3. Flag for user — do not silently skip
