---
paths:
  - "summaries/**/*.md"
---

# Archival Document Schema

Every file in `summaries/` must follow this canonical schema exactly. This rule applies to all agents writing or modifying summary files.

## Front-Matter (Required)

```yaml
---
document_id: [slug: {source-type}-{location}-{year}-{descriptor}]
source_type: [municipal | parliamentary | statistical | administrative]
title_original: [Swedish title, exactly as it appears in the document]
title_english: [English translation — use Swedish original if translation is uncertain]
institution: [issuing body in English (Swedish name in parentheses)]
date: [YYYY or YYYY-MM-DD]
location: [city/region — omit if not applicable]
pages: [integer]
ocr_quality: [clean | mixed | poor]
processed_date: [YYYY-MM-DD]
themes: [list from: policy-legislation, demographics, construction, cross-references]
geographic_levels: [list of levels at which data/information appears — see vocabulary below]
confidence: [high | medium | low]
---
```

**geographic_levels vocabulary** (use exactly these terms, list all that apply):
- `national` — data or narrative covers Sweden as a whole
- `regional-group` — data grouped into named regional categories (e.g., Stor-Stockholm, Malmö-Lund-regionen, övriga kommuner)
- `county` (*län*) — data at county level
- `municipality` (*kommun*) — data for individual named municipalities
- `city-district` (*stadsdel* / *område*) — data at sub-municipal district level
- `address-or-property` — data at individual building or address level

Example: `geographic_levels: [national, regional-group, municipality]`

**confidence guidance:**
- `high` — clean OCR, no [TR?] flags, all facts well-sourced
- `medium` — mixed OCR or 1–3 flags, most facts sourced
- `low` — poor OCR, many flags, or significant gaps

## Required Body Sections (in order)

1. `## What This Document Is` — 2–3 sentences: type, issuing body, date, purpose. No Key Facts here.
2. `## What It Contains` — bullet list of actual contents. Minimum 3 bullets for documents > 5 pages.
3. `## Key Facts` — quantitative/named facts, each with page/section reference. "None identified." if empty.
4. `## Geographic Coverage` — structured list mapping each geographic level to what information is available at that level. Required for all documents; "National level only, no finer breakdown." if applicable. See format below.
5. `## Relevant Themes` — four sub-bullets (one per theme). Each either contributes content or says "Not addressed in this document."
6. `## Documentary Cross-References` — references to other documents, legislation, series. "None identified." if empty.
7. `## Source Anchors` — 2–5 passages with Swedish original + English translation. Must cover all [TR?] flags and the most important Key Fact.
8. `## Flags for Review` — [TR?], [OCR?], [GAP] markers. Aim 3–5, max 7. "None." if empty.
9. `## Recommended Follow-Up` — one sentence.

### Geographic Coverage Format

```
## Geographic Coverage

- **National** (*hela riket*): [what data/information is available nationally]
- **Regional group** (*ortsgrupp*): [what data is broken down by named regions — list the region names]
- **Municipality** (*kommun*): [what data names individual municipalities — e.g., vacancy rankings, specific decisions]
- **[other levels if present]**: [what is available]
```

Rules for this section:
- List only levels that are actually present in the document
- Be specific about what is available at each level — not just "rent data" but "average monthly rents by apartment size and company type"
- If a level appears only in passing (e.g., a municipality named once as an example) vs. systematically (a full table), note the distinction
- If no geographic breakdown exists at all, write: "National level only — no finer geographic breakdown."

## Hallucination Prevention (Enforced)

- **Never leave a section empty.** Every section has either content or an explicit placeholder ("Not addressed in this document." / "None identified." / "None.").
- **Every Key Fact cites its source.** Format: `- Fact text (p. X)` or `- Fact text (section Y)`.
- **Use Swedish when uncertain.** A retained Swedish term with a [TR?] flag is always correct. A wrong English translation is never acceptable.
- **No inference.** Claims must be directly present in the document. Label any interpretation explicitly as "(interpretation)".

## Flag Markers

| Marker | Meaning | Required in Flags for Review? |
|--------|---------|-------------------------------|
| `[TR?]` | Translation uncertain — Swedish term retained | Yes |
| `[OCR?]` | OCR reading uncertain | Yes |
| `[GAP]` | Content missing or illegible | Yes |

## File Naming

`summaries/{source-type}/{document-id}.md`

Examples:
- `summaries/municipal/municipal-gothenburg-1947-annual-report.md`
- `summaries/parliamentary/parliamentary-riksdag-1942-housing-committee.md`
- `summaries/statistical/statistical-scb-1950-housing-census.md`
