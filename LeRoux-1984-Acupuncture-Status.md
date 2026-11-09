---
type: source-summary
title: "Le Roux, Chung & Sim 1984 — In search of a status for acupuncture"
description: "Not a GSD III record, and not even a glycogen storage disease paper of any kind: a South African Medical Journal piece on acupuncture's clinical status, immediately preceding Hoek et al. 1984's type III case report in the same journal issue. The corpus's scraped abstract text for this record is a direct contamination from the neighboring Hoek paper's content, not from this paper itself."
up: "[[Theme-Models]]"
tags: [theme/models, evidence/other, subtype/other-disease, status/needs-review]
evidence: D
lifecycle: active
sources: ["title:42496035d00c"]
updated: 2026-11-09
record_key: title:42496035d00c
source: "https://journals.co.za/doi/pdf/10.10520/AJA20785135_10487"
ingestion_depth: metadata-only
study_design: review
subject: human
subtype_scope: other-disease
related: "[[Hoek-1984-Glycogen-Storage-Disease-Type-III-Case-Report]]"
---

# Le Roux, Chung & Sim 1984 — In search of a status for acupuncture

**Not a GSD III record, and not a glycogen storage disease paper of any
kind.** The title alone makes this clear: "In search of a status for
acupuncture" is an article about the clinical and scientific standing
of **acupuncture**, published in the South African Medical Journal,
1984, volume 65, issue 1, pages 19-23 — **immediately preceding**
[Hoek et al. 1984](Hoek-1984-Glycogen-Storage-Disease-Type-III-Case-Report)'s
type III glycogen storage disease case report, which occupies pages
23-25 of the **same journal issue.**

**This record's scraped abstract text is a direct data-quality
artefact.** The corpus's "Abstract column" for this record reads: "Type
III (Cori's disease) is one of the commoner disorders and differen-
Cori's disease usually carries a bener prognosis, and a correct
clinical and biochemical diagnosis is therefore..." — this is **word-
for-word the opening of the Hoek et al. paper on the next page**, not
any text from the acupuncture article. The scraping pipeline that
built this corpus's Google Scholar field evidently pulled abstract text
from the **adjacent article** in the same journal issue, producing a
false association between an acupuncture paper and type III glycogen
storage disease.

## Citation

- **Authors:** Le Roux, A G; Chung, C; Sim, C B
- **Title:** In search of a status for acupuncture.
- **Journal:** South African Medical Journal, 1984, volume 65, issue
  1, pages 19-23.

## Study type and design

Unknown from the corpus; likely a review, commentary, or letter (`review`
assigned provisionally) given the title's framing and the Claude
Enrichment note below. GS Document Type: Journal article (BibTeX).
Source quality: Tier 2 (Google Scholar Only, no PubMed/WoS record;
Claude Enrichment flags the abstract/title mismatch itself as likely
indicating "a letter or commentary piece," with only "medium"
confidence — recorded as LLM-generated metadata, not evidence).

## Population or sample

Not applicable to this wiki's subject. The paper's actual subject
(acupuncture) is unrelated to glycogen storage disease.

## Key findings

**None relevant to GSD III exist.** The text available in the corpus
for this record is contamination from the neighboring Hoek 1984 paper,
not this paper's own content. No genuine finding about acupuncture, or
about any glycogen storage disease, is recoverable.

## Methods detail

Not applicable to this wiki's subject.

## Authors' conclusions

Not applicable to this wiki's subject.

## Limitations and caveats

- **This record is a clear corpus data-quality artefact.** The
  "Diseases: Glycogen Storage Disease Type III" assignment and the
  scraped abstract text both trace to the adjacent
  [Hoek 1984](Hoek-1984-Glycogen-Storage-Disease-Type-III-Case-Report)
  article in the same journal issue, not to this paper's own content.
  Flagged `status/needs-review` with the recommendation that this
  record be excluded from the corpus search entirely, if a later
  corpus revision permits.
- **No claim of any kind is filed from this record.**
- **This page is ingested per this project's rule that every corpus
  record gets exactly one page**, even when — as here — the record is
  almost certainly a pure indexing/scraping error.

## Connections

- [Hoek 1984](Hoek-1984-Glycogen-Storage-Disease-Type-III-Case-Report)
  — the actual source of this record's scraped abstract text, on the
  immediately following pages of the same journal issue
  ([*related*](Edge-Types#related)).
- No other substantive connection to any GSD III concept, treatment or
  entity page exists. This page is linked only to the minimum required
  hub and entity pages.
- [GSD III](GSD-III) · [Theme — Models](Theme-Models)

## Ontology terms

- Disease (the corpus's assignment, recorded and **not** endorsed as
  applicable — it is a data-contamination artefact): `MONDO:0009291`
  — glycogen storage disease III.
- No other disease term is bound; acupuncture's clinical status is
  outside this wiki's scope.

Identifier retrieved with `scripts/kg/lookup-ontology-term.py` on
2026-11-09 (cached from this batch's earlier lookups).

## Source link

- https://journals.co.za/doi/pdf/10.10520/AJA20785135_10487

## Record metadata

**Bibliographic.** Authors: Le Roux, A G; Chung, C; Sim, C B.
Publication year: 1984. Journal/Source: SOUTH AFRICAN MEDICAL
JOURNAL. DOI: empty. PubMed ID: empty. Web of Science ID: empty.
Google Scholar ID: empty.

**Classification.** PubMed Publication Types (PT model): empty (no
PubMed record). GS Document Types (derived): Journal article
(BibTeX). Diseases: Glycogen Storage Disease Type III (pipeline
assignment, a data-contamination artefact, not endorsed). Disease
Codes: GSD. Keywords: none given.

**Pipeline.** Sources: Google Scholar. Overlap Category: Google
Scholar Only. Needs Review: false (no reasons given) — the pipeline's
flag; this page adds `status/needs-review` on its own initiative given
the clear data contamination. Corpus Excluded: false (no reasons
given). Created At: 2026-04-16 17:22:43.

**Raw Data (JSON).** Google Scholar entry only, with BibTeX and a
186-character abstract snippet that is, per the analysis above,
contaminated text from the adjacent Hoek 1984 article, not this
paper's own content.

**Claude Enrichment (JSON).** Present: model claude-sonnet-4-6 notes
"the short abstract appears unrelated to the title (likely a metadata
mismatch)," with "medium" confidence and `page_fetch_method:
"fetch_failed_metadata_fallback"` — the LLM enrichment step itself
flagged the same contamination this page's analysis confirms. Recorded
as LLM-generated metadata, not evidence.
