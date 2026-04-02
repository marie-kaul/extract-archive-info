---
paths:
  - "summaries/**"
  - "synthesis/**"
---

# Archival Knowledge Base

Project-specific reference for consistent interpretation across all Swedish housing archive documents. **This file grows as documents are processed.** When a new term, institution, or legislation reference is established, add it here.

All agents working on summaries and synthesis should check this file before translating terms or identifying institutions.

---

## Term Glossary

Standard translations for recurring Swedish administrative and housing vocabulary. When a term appears in a document, use the English rendering listed here — do not translate independently.

| Swedish Term | English Rendering | Notes |
|-------------|-------------------|-------|
| *allmännytta* / *allmännyttan* | the public housing sector (allmännyttan) | Keep Swedish in parentheses; "allmännytta" is the principle, "allmännyttan" is the sector |
| *hyresreglering* | rent regulation | Use "rent regulation" consistently, not "rent control" |
| *bostadsbrist* | housing shortage | |
| *egnahem* | owner-occupied smallholder housing | Period-specific; refers to subsidized single-family homeownership program |
| *hyresgäst* | tenant | |
| *fastighet* | property / real estate | |
| *tomtmark* | building plot | |
| *bostadsförmedling* | housing allocation office | |
| *kommunal* | municipal | Always distinguish from *statlig* |
| *statlig* | state / national | Always distinguish from *kommunal* |
| *byggnadslov* | building permit | |
| *bostadsrätt* | cooperative apartment / tenant-ownership | Do not translate as "condominium" — Swedish bostadsrätt is a distinct tenure type |
| *hyresrätt* | rental apartment | |
| *egnahemsrörelsen* | the homestead movement | Historical movement promoting smallholder homeownership |

*[Add new terms as they are encountered in documents]*

---

## Institution Register

Standard English names for recurring Swedish institutions.

| Swedish Name | English Name | Active Period | Notes |
|-------------|-------------|--------------|-------|
| *Bostadsstyrelsen* | National Housing Board | 1948–1988 | Central state housing authority |
| *Socialstyrelsen* | National Board of Health and Welfare | 1912– | Relevant for housing-welfare intersection |
| *Statistiska centralbyrån* (SCB) | Statistics Sweden | 1858– | Main statistical authority |
| *Riksdagen* | Parliament (Riksdag) | | Use "Parliament (*riksdag*)" on first reference |
| *Kungliga Maj:t* | His/Her Majesty's Government | | Formal name for Swedish government in older documents |
| *AB Stockholmshem* | Stockholm Municipal Housing Company | | Municipal housing company |
| *HSB* | HSB (National Association of Tenants' Savings and Building Societies) | 1923– | Major cooperative housing organization |
| *Svenska Riksbyggen* | Riksbyggen | 1940– | National cooperative housing organization |

*[Add new institutions as they are encountered]*

---

## Legislation Register

Key laws and regulations referenced across the archive.

| Swedish Name | English Name | Year | Notes |
|-------------|-------------|------|-------|
| *Hyresregleringslagen* | Rent Regulation Act | 1942 | Wartime rent freeze, extended postwar |
| *Bostadsförsörjningslagen* | Housing Supply Act | 1947 | Municipal obligation to plan housing supply |
| *Egnahemslånelagen* | Homestead Loan Act | 1904 (orig.) | State loans for owner-occupied small houses |
| *Byggnadslagen* | Building Act | 1947 | Main planning and building legislation |
| *Stadsplanelagen* | Town Planning Act | 1931 | Predecessor to 1947 Building Act |

*[Add new legislation as it is encountered]*

---

## Document Series Register

Recurring document series in the archive.

| Series Name | Source | Frequency | Content |
|------------|--------|-----------|---------|
| *Bostadsräkning* | SCB | Decennial (census) | National housing census data |
| *Bostadsbyggnadsbehovet* | Bostadsstyrelsen | Annual/periodic | Housing need projections |

*[Add new series as they are encountered]*

---

## Source Archive Structure

**Root path:** `/Users/mariekaul/Dropbox (Personal)/Academia Corner (active)/research projects (formal)/dropbox-million-program/read/in-swedish/documents from johan at boverket/docs_from_archive_3103/`

**Important:** Documents are grouped into 5 parts. **Documents within the same part are of similar type** — same series, same issuing body, or same document format. Documents across parts may differ significantly in type, format, and content. When processing a new part for the first time, note the document type in the knowledge base table below before processing individual files.

Ignore: `all_merged.pdf` (combined file, not a source document)

| Part | Files | Naming Pattern | Document Type | Source Type | Notes |
|------|-------|---------------|---------------|-------------|-------|
| part1 | 7 | `H 8 a`–`H 8 g` | Archive inventory sheets (*förteckningar*) for the H 8 series of monthly housing loan statistics | statistical (reference) | Each PDF is a 1-page finding aid listing archive boxes for one sub-series (H 8a–g). The underlying monthly data (blanketter 265A–K from *länsbostadsnämnderna*) is in physical boxes not present here. Processed as one combined summary. |
| part2 | 9 | `SUI_YYYY_N`, `sui_YYYY_N` | Statistik/Utredningar/Information — reports from Bostadsstyrelsen, Planeringsbyrån | statistical, parliamentary | Predominantly statistical surveys (rents, vacancies, housing programs, demand). One document (sui1971_5) is a parliamentary monitor (*Bostadsfrågan i riksdagen*, Oct–Dec 1970), source_type: parliamentary. |
| part3 | 31 | `sfo_N`, `sfo_YYYY_NrN` | Administrative circulars (*skrivelser*) from Bostadsstyrelsen — internal correspondence and policy instructions | administrative | Grouped into 6 combined summaries by theme. See document-registry.md. |
| part4 | 17 | `sla_YYYY_N`, `sla_N` | Slä series (*skrivelser till länsbostadsnämnderna*) — numbered administrative circulars from Bostadsstyrelsen to county housing boards, distributing housing construction quotas and loan frameworks | administrative | Covers 1950–1975. OCR clean. Grouped into 3 combined summaries: early circulars 1950-1965, loan frameworks 1970-1971, municipal allocation 1971-1975. |
| part5 | 6 | `b6, b8, d6, e4a, e4b, f4` | Archive finding aids (förteckningar/register) created 2016-10-18 by Bostadsstyrelsen's Planerings-/Boendebyrån, describing physical archive boxes | administrative | Same document type as Part 1. Codes correspond to archive series: B 6 (KBP outgoing correspondence), B 8 (press releases), D 6 (filed documents register), E 4a/E 4b (municipal housing programs, KBP), F 4 (housing needs surveys + older municipal programs). Processed in 2 combined summaries. |

**Protocol for first document in a new part:**
1. Identify the document series (name, issuing body, date range)
2. Update this table with document type and source_type
3. Add any series-specific translation or formatting notes
4. Then proceed with the full ingestion pipeline for all documents in the part

---

## Known Cross-Reference Relationships

Pre-established relationships between documents in the archive. Updated by cross-reference-tracker.

*[To be populated as documents are processed]*

---

## Amendment Log

| Date | Change | Document that triggered it |
|------|--------|--------------------------|
| *[To be populated]* | | |
