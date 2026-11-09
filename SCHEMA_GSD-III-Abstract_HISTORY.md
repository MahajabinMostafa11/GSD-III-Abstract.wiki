---
type: index
up: "[[SCHEMA_GSD-III-Abstract]]"
---

# Schema history — GSD-III-Abstract

Dated record of changes to `SCHEMA_GSD-III-Abstract.md` and to the
schema-adjacent rules in `CLAUDE.md`, per the schema's own
"Changing this schema" rule.

## [2026-11-09] Fixed 11-section layout; hub exemption; lighter reciprocity

Made between batch 1 and batch 2, outside any ingest, as a between-batch
fix pass (`log_GSD-III-Abstract.md`, "Fix pass after batch 1 (rule
change)").

**What changed:**

- **The 11-section source-summary layout is now fixed.** CLAUDE.md's
  "Rich pages, one paper per page" section states explicitly that the 11
  sections are fixed: none merged, none renamed, none added. A section
  with nothing to report says so in one line rather than being dropped.
  A record that duplicates another paper already in the wiki keeps the
  same 11 sections rather than substituting custom headings like "Why
  this is the same paper" or "Findings, methods and conclusions": the
  duplication is explained under Citation, the companion page is linked
  under Connections, and the other sections are filled from that
  specific record as usual (honestly stating "not available in this
  record" where the record itself lacks content that its companion
  carries).
- **`hub: true` and a narrower reciprocity rule.** SCHEMA's
  Cross-Referencing section now exempts hub pages from the full
  bidirectional-backlink requirement: theme hubs, disease entity pages
  with a MONDO `ontology_id`, and the disease's own gene and enzyme
  pages carry `hub: true` and do not need to list every page that links
  to them. For non-hub pairs, reciprocity is satisfied by:
  - **Paper → concept or treatment:** the target lists the paper in a
    claim it informs, or, for a passing mention, on a "Further papers"
    line in its Related section.
  - **Later paper → earlier paper:** the earlier source-summary page
    lists the later one on a "Later papers in this wiki" line in its
    Connections section.
  - **Any other pair:** the target links back in its Related or See
    also section.
- **New batch-completion gate.** A batch (or a between-batch fix pass)
  is finished only when `scripts/check-batch-coverage.py` (0 missing, 0
  doubled), `scripts/check-page-structure.py` (0 pages failing the
  fixed 11-section layout), and `scripts/wiki-reciprocity.py` (0
  one-way links) all pass.
- **This history file's own existence** is itself new, created by this
  entry per the schema's "Changing this schema" rule, which requires
  recording every schema change here from the first one onward.

**Why:** the batch-1 lint pass found 900 reciprocity violations
concentrated in heavily-cited hub pages and early landmark papers, which
the user and the agent agreed at the time was structurally inherent to a
citation-network-shaped wiki rather than fixable by mass-editing
backlink lists. This rule change replaces the all-or-nothing
bidirectional rule with mechanisms sized to how each kind of page is
actually used (a hub does not need to enumerate its citers; a paper
that only mentions a concept in passing does not need a claim; a later
paper owes the earlier one a citation note, not the reverse), while
still requiring 0 one-way links as a mechanically checked gate. The
11-section fix closes a related gap: duplicate-record pages had drifted
into ad hoc headings that `check-page-structure.py` could not have
verified even if it had existed at ingest time.

**Effect on batch 1:** applied retroactively in the fix pass referenced
above. The `batch-1` tag was moved to the fixed state; the pre-fix state
is preserved under `batch-1-original`.
