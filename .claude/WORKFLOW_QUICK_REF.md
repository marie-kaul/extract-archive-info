# Workflow Quick Reference

**Model:** Contractor (you direct, Claude orchestrates)

---

## The Loop

```
Your instruction
    ↓
[PLAN] (if multi-file or unclear) → Show plan → Your approval
    ↓
[EXECUTE] Implement, verify, done
    ↓
[REPORT] Summary + what's ready
    ↓
Repeat
```

---

## Archival Pipeline (Primary Workflow)

```
"Process this document: [path]"
    ↓ document-ingester → summary
    ↓ archive-reviewer → score >= 80?
    ↓ thematic-synthesizer (per theme)
    ↓ cross-reference-tracker
    ↓ index updated
    ↓ "Ready to commit" — you decide when
```

---

## I Ask You When

- **Design forks:** "Option A vs. Option B. Which?"
- **Ambiguity:** "Spec unclear on X. Assume Y?"
- **Scope question:** "Also process Y while here, or focus on X?"
- **Review failure:** "Summary scored below 80 after 2 rounds. Here's what's left."

---

## I Just Execute When

- Running the pipeline on a provided document path
- Archive review (read-only)
- Updating synthesis and index
- Session logging

---

## Quality Gates

| Score | Action |
|-------|--------|
| >= 80 | Ready to commit summary |
| < 80  | Fix and re-review (max 2 rounds), then escalate to you |

Synthesis documents: no hard gate — living documents.

---

## Non-Negotiables

- **Evidence only** — no inference in summaries
- **Use Swedish when uncertain** — [TR?] flag, never a wrong translation
- **Empty sections must say "Not addressed"** — never leave blank
- **Every Key Fact cites its source** — page or section reference required

---

## Preferences

**Reporting:** Flag-first — lead with any [TR?] or [OCR?] items needing your attention
**Session logs:** Always (post-plan, incremental, end-of-session)
**Flags for Review:** Aim 3–5 items; max 7 per summary

---

## Exploration Mode

For experimental work, use the **Fast-Track** workflow:
- Work in `explorations/` folder
- 60/100 quality threshold (vs. 80/100 for production)
- No plan needed — just a research value check (2 min)
- See `.claude/rules/exploration-fast-track.md`

---

## Next Step

You provide document path → pipeline runs → summary ready for your review.
