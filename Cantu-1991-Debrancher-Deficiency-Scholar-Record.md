---
type: source-summary
title: "[Garbled Google Scholar record, \"JM CANTU\"] — likely a duplicate scrape of Azael Meza, Ayub, Cantú & Flores 1991"
description: "A severely garbled Google Scholar record (title mis-scraped as an author's name, \"JM CANTU\"; authors field garbled) whose one-sentence abstract fragment, journal, volume, and page number closely match this corpus's Azael Meza et al. 1991 diet-therapy case report; treated as a likely duplicate scrape of the same article, not merged per this project's no-merge rule."
up: "[[Theme-Genetics-And-AGL]]"
tags: [theme/genetics, evidence/case-report, subtype/unspecified, status/metadata-only, status/truncated-abstract, status/possible-duplicate, status/needs-review]
evidence: D
lifecycle: active
sources: ["title:4e1e7c98961c"]
updated: 2026-11-09
record_key: "title:4e1e7c98961c"
source: "JM CANTU [garbled title] (Arch. Invest. Méd. (Méx.) 22:285, 1991)"
ingestion_depth: metadata-only
study_design: case-report
subject: human
subtype_scope: unspecified
related: "[[AzaelMeza-1991-Diet-Therapy-Severe-Debrancher-Deficiency]]"
---

# [Garbled Scholar record] — likely duplicate of Azael Meza et al. 1991

A **severely garbled Google Scholar record**: its title field,
"JM CANTU," is almost certainly a mis-scraped author name rather than
an actual title, and its authors field ("De Oc, Biomédica; Flores, J")
appears to be fragments of the journal name ("Archivos de
Investigación Médica") rather than real author names. Its journal,
volume, and page number (22:285) match the **start page** of this
corpus's [Azael Meza, Ayub, Cantú & Flores 1991](AzaelMeza-1991-Diet-Therapy-Severe-Debrancher-Deficiency)
record (Arch Invest Med (Mex) 1991;22(3-4):285-8) exactly, and "Cantú"
— one of that record's authors — appears in this record's garbled
title. This page treats it as a **likely duplicate scrape of the same
article**, not merged, per this project's no-merge rule.

## Citation

- **Authors:** as scraped, "De Oc, Biomédica; Flores, J" — almost
  certainly not real author names (see above). The companion record,
  [Azael Meza, Ayub, Cantú & Flores 1991](AzaelMeza-1991-Diet-Therapy-Severe-Debrancher-Deficiency),
  gives the likely true author list as "Azael Meza, A; Ayub, M; Cantú,
  J M; Flores, J" (shares "Flores, J" exactly).
- **Title:** scraped as "JM CANTU" — likely a mis-scraped author name,
  not an actual title.
- **Journal:** Archivos de Investigación Médica (México), 1991;
  volume 22, page 285 (as scraped; no issue number given here, though
  the companion record gives issue 3-4, pages 285-288).
- **DOI:** none given · **PubMed ID:** none given.

## Study type and design

`case-report` (inferred from the companion record's own classification,
given the likely identity), **not independently confirmable** from
this record's own (garbled) fields. Source quality **unassessable**
from this record alone.

## Population or sample

**Not stated in this record.** If this is the same article as the
companion record, the population is one 11-year-old boy with severe
type III.

## Key findings

**Only one sentence fragment is recoverable**: "Debrancher Deficiency
(DD), also known as glycogen storage disease type III [scraped as
'111'], Forbes-Cori disease, limit dextrinosis and
amylo-1,6-glucosidase deficiency, is inherited as..." — **cut off**
before stating the inheritance pattern (presumably "autosomal
recessive," though this is not stated in the recovered text and must
not be assumed as a claim from this record). This reads like an
opening definitional sentence, possibly from the same article's
introduction as the companion record.

## Methods detail

**Not stated in this record.**

## Authors' conclusions

**Not available in this record.**

## Limitations and caveats

- **Severely garbled metadata**: title and author fields do not
  reflect real bibliographic values.
- **Likely duplicate of
  [Azael Meza, Ayub, Cantú & Flores 1991](AzaelMeza-1991-Diet-Therapy-Severe-Debrancher-Deficiency)**,
  based on matching journal, volume, start page, and the "Cantú"/
  "Flores" name fragments — but this is inferred, not confirmed by
  either record stating it directly.
- **Only one truncated sentence** is recoverable as content.
- No GSD III subtype is distinguished.

## Connections

- [Azael Meza, Ayub, Cantú & Flores 1991](AzaelMeza-1991-Diet-Therapy-Severe-Debrancher-Deficiency)
  — the likely true identity of this garbled record, sharing journal,
  volume, and start page.
- [GSD III](GSD-III) · [Theme — Genetics and AGL](Theme-Genetics-And-AGL)
- Later papers in this wiki: none yet link to this record specifically.

## Ontology terms

- Disease: `MONDO:0009291` — glycogen storage disease III.

Identifier retrieved with `scripts/kg/lookup-ontology-term.py` on
2026-11-09.

## Source link

- https://biblat.unam.mx/hevila/Archivosdeinvestigacionmedica/1991/vol22/no3-4/8.pdf

## Record metadata

**Bibliographic.** Authors: as scraped, "De Oc, Biomédica; Flores, J"
(unreliable; see Citation). Publication year: 1991. Journal/Source:
ARCH. INVEST. MÉD. (MÉX.). Volume 22, page 285. No DOI, PubMed ID, or
Web of Science ID given.

**Classification.** GS Document Type: Journal article (BibTeX).
Diseases: Glycogen Storage Disease Type III. Disease Codes: GSD. Times
Cited: empty. Keywords: none given.

**Pipeline.** Sources: Google Scholar (only). Overlap Category: Google
Scholar Only. Needs Review: false (no reasons given in the record
itself; this page adds the tag given the garbled metadata and likely
duplicate status). Corpus Excluded: false (no reasons given). Created
At: 2026-04-16 17:22:24.

**Raw Data (JSON).** Google Scholar only; both the "full_abstract"-
equivalent field and the snippet are the same 170/171-character
fragment quoted above. The record's own Claude Enrichment notes
(below) independently describe this as appearing to be "a case report
or article on Debrancher Deficiency glycogen storage disease" in a
Mexican biomedical journal, consistent with the duplicate hypothesis.

**Claude Enrichment (JSON).** An earlier model (`claude-sonnet-4-6`)
recorded, as LLM-generated metadata and not evidence: Archivos de
Investigación Médica (México) is indexed in BIBLAT, suggesting peer
review; the content appears to be a case report or article on
Debrancher Deficiency glycogen storage disease; confidence "medium."
