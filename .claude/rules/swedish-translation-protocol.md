---
paths:
  - "summaries/**/*.md"
  - "synthesis/**/*.md"
---

# Swedish Translation Protocol

Guidelines for Swedish → English translation in archival context. Applies to all agents reading Swedish documents and producing English output.

## Core Rule: When Uncertain, Use Swedish

**Never force a translation.** If the correct English rendering is unclear, retain the Swedish term and flag it with `[TR?]` in the `## Flags for Review` section. A wrong translation misleads research; a retained Swedish term with a flag invites verification.

This applies to:
- Administrative terms with no clean English equivalent
- Institutional names where the translation changes meaning
- Legal or technical vocabulary specific to the period
- Any phrase where multiple reasonable English translations exist

## Approach C: Read Swedish → Write English Directly

Read and comprehend the document in Swedish. Produce the English summary directly. Do not produce an intermediate Swedish summary or translate the full document first — work from native Swedish comprehension to English output.

## Institutional Names

On first use: English name (Swedish name in parentheses).
Example: "the National Housing Board (*Bostadsstyrelsen*)"

If confident in the translation: use English thereafter.
If uncertain: use Swedish throughout and flag with [TR?].

## Standard Term Glossary

Build this glossary in `.claude/rules/archival-knowledge-base.md` as documents are processed. Always check the knowledge base before translating a term — consistency across documents matters.

Common starting points:

| Swedish | English | Notes |
|---------|---------|-------|
| *allmännytta* / *allmännyttan* | the public housing sector / municipal housing | Context-dependent; "allmännytta" is the principle, "allmännyttan" often refers to the sector |
| *hyresreglering* | rent regulation | Sometimes "rent control" — use "rent regulation" for consistency |
| *bostadsbrist* | housing shortage | |
| *egnahem* | owner-occupied small houses / homestead housing | Period-specific; "smallholder housing" also used |
| *riksdag* | parliament (*riksdag*) | Use Swedish in parentheses on first reference |
| *kommunal* | municipal | |
| *statlig* | state / national | Context-dependent |
| *bostadsförmedling* | housing allocation office | |
| *hyresgäst* | tenant | |
| *fastighet* | property / real estate | |
| *tomtmark* | building plot | |

## Period-Specific Considerations

**Pre-1906 spelling reform:** Swedish orthography changed significantly in 1906. Older documents may use *hv* (→ *v*), *dt* (→ *t*), *fv* (→ *v*) and double consonants differently. Do not treat these as OCR errors.

**20th-century administrative Swedish:** Formal register, long sentences, passive voice. Translate meaning, not word-for-word.

**OCR error patterns common in Swedish:**
- *å* misread as *a* or *o*
- *ö* misread as *o* or *0* (zero)
- *ä* misread as *a* or *a*
- *rn* misread as *m*
- *fi* ligature misread as *A* or *fl*
- Long *s* (ſ) in older documents misread as *f*

When OCR errors are suspected, flag with `[OCR?]` and note the likely correct reading.

## Calendar Notes

Swedish civil records used the Gregorian calendar throughout the 20th century. No conversion needed for standard dates.

Parish records (if encountered) may use Swedish dating conventions — flag if unusual date formats appear.

## What NOT to Do

- Do not translate *allmännyttan* as "public utility" — it specifically means the municipal non-profit housing sector
- Do not conflate *statlig* (state/national) and *kommunal* (municipal) — this distinction is central to Swedish housing policy
- Do not modernize spelling in quotes — preserve original orthography in `## Source Anchors`
