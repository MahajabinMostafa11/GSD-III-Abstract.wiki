---
type: reference
title: "Wiki Schema — GSD-III-Abstract"
description: "Authoritative conventions for this wiki: page types, frontmatter, evidence grading, theme groups, claims, ontology binding, epistemics, and operations."
up: "[[Home_GSD-III-Abstract]]"
tags: [conventions, schema]
lifecycle: active
sources: ["llm-wiki.md"]
updated: 2026-11-08
---

# Wiki Schema — GSD-III-Abstract

This file is the authoritative conventions reference for this wiki. It defines the page format, frontmatter, page types, evidence grading, theme groups, claims, ontology binding, tag taxonomy, cross-linking rules, epistemic safeguards, and operations. Read it before non-trivial wiki work; when in doubt, defer to this file, except where the project's `CLAUDE.md` states a stricter rule. Based on the llm-wiki pattern (`llm-wiki.md` in the project repo).

This is a research reference, NOT medical advice (see Epistemics below).

**Changing this schema.** Never change it in the middle of an ingest batch. Record every change as a dated entry in `SCHEMA_GSD-III-Abstract_HISTORY.md` (create it on the first change) and as a `## [YYYY-MM-DD] schema | …` entry in `log_GSD-III-Abstract.md`.

## Purpose & domain scope

This wiki is a persistent, compounding, source-grounded knowledge base on glycogen storage disease type III (GSD III; Cori/Forbes disease; `MONDO:0009291`), an autosomal recessive deficiency of the glycogen debranching enzyme (AGL). The LLM writes and maintains all pages; the human curates sources, directs analysis, and asks questions. Knowledge is compiled once and kept current, not re-derived every session.

In scope: AGL genetics and variants; enzyme structure, function and disease mechanisms; clinical manifestations (hepatic, cardiac, skeletal muscle and neuromuscular, and other systems); natural history and epidemiology; diagnosis and biomarkers; dietary, pharmacological, surgical and emerging treatments (including gene therapy) and their trial status; animal and cell models; related and differential conditions where they inform GSD III. Out of scope: individualized diagnosis, dosing, or treatment advice; general glycogen biology unrelated to GSD III.

## Source of Truth — three layers

**`raw sources/`** (immutable — never edited after ingest):
- The publication corpus: one record per paper, with bibliographic fields, abstract, keywords, classification and pipeline fields, and the original database entries (see `CLAUDE.md`, "Sources", for how each field is used).
- `raw sources/batches/`: the batch plan, listing which records are ingested in which batch.

**The wiki** (LLM-owned — create, update, cross-reference, maintain):
- All `.md` pages in this directory, interlinked with `[[wikilinks]]`.
- Schema layer — this `SCHEMA_GSD-III-Abstract.md`, `index_GSD-III-Abstract.md` (catalog), `log_GSD-III-Abstract.md` (changelog).

## Page Format

Every content page includes:

1. **Title** — `# Page Name` as H1
2. **Opening line** — one sentence summarizing what this page is about
3. **Body** — the sections its page type requires (below)
4. **Cross-references** — `See also:` line at the bottom with `[Display Name](Page-Name)` links

## Frontmatter

Every page carries one YAML frontmatter block. It serves both the domain conventions and the knowledge-graph pipeline (`up:` and typed edges).

```yaml
---
type:        # source-summary | concept | entity | treatment | synthesis | theme | analysis | decision  (+ index | reference)
title:       # human-readable page title
description: # one line
up: "[[Parent-Page]]"     # KG parent edge (required)
tags:        # from the tag taxonomy below
evidence:    # A | B | C | D | R — required on claim-bearing pages; omit on entity and theme pages
lifecycle:   # seed | active | stable | contested | superseded | candidate
sources:     # DOIs, PubMed IDs, or titles backing every claim on the page
updated:     # ISO date
# --- source-summary pages only ---
source:          # SINGULAR — DOI URL, else PubMed URL, else the record title
ingestion_depth: # abstract | metadata-only | full-text
study_design:    # see Study design values below
subject:         # human | animal | in-vitro | in-silico | mixed | not-applicable
subtype_scope:   # see Subtype scope below
pmid:            # PubMed ID if present
doi:             # DOI if present
# --- optional KG typed edges (add when the relationship is real) ---
supports:    # "[[Page]]" — evidence FOR a claim/concept/treatment
criticizes:  # "[[Page]]" — evidence AGAINST, or a critique of, the target
extends:     # "[[Page]]" — builds upon the target
related:     # "[[Page]]" — lateral link (fallback; prefer a specific edge)
# --- ontology binding (see Ontology binding below) ---
ontology_id:
ontology_label:
ontology_xrefs:
---
```

**Required on every page:** `type:`, `title:`, `description:`, `up:`, `tags:`, `lifecycle:`, `sources:`, `updated:`.

**Required on claim-bearing pages** (`source-summary`, `concept`, `treatment`, `synthesis`): `evidence:`.

**Required on source-summary pages:** `source:`, `ingestion_depth:`, `study_design:`, `subject:`, `subtype_scope:`, and `pmid:` / `doi:` whenever the record has them.

**Required on disease entity pages:** `ontology_id:` and `ontology_label:` from MONDO.

`sources:` vs `source:`: `sources:` (plural) lists every record backing the page's claims. `source:` (singular) is the KG edge to the one external record a source-summary page summarizes. A source-summary page carries both.

**Rules:**
- Every page gets frontmatter — no exceptions. Use `type: untyped` rather than skipping it.
- Frontmatter edge fields use `[[Page-Name]]` wikilinks; body text uses `[Display](Page-Name)` links.
- No URL or IRI in an edge field other than `source:`. No `[[wikilink]]` in a non-edge field.
- New frontmatter keys never reuse a KG edge-field name (`source`, `related`, `concept`, `area`) or `status`, `tags`, `title`.

## Page types

| type | Use for | Claim-bearing? |
|---|---|---|
| `source-summary` | one per corpus record | yes — `evidence:` = grade of that study |
| `concept` | a mechanism, phenotype or manifestation, biomarker, diagnostic approach, or genotype–phenotype question | yes |
| `treatment` | an intervention: diet, drug, transplant, gene therapy, supportive care | yes |
| `entity` | a disease, gene, named variant, cohort or registry, founder population, animal model, research group | no — omit `evidence:` |
| `synthesis` | a cross-source answer to a central question, with the current best-supported position and dissent | yes |
| `theme` | one of the fixed theme hubs (see Theme groups) | no |
| `analysis` / `decision` | query-driven pages with required structure (below) | analysis: yes |
| `index` / `reference` | navigation files, this schema, Edge-Types | n/a |

### `source-summary`

One page per corpus record, never combining two records. Name it `Surname-Year-Short-Topic.md`, using the first author's surname. Its `up:` is the record's primary theme hub; secondary themes go in `theme/` tags and the Connections section. The body uses the 11 sections defined in `CLAUDE.md` ("Rich pages, one paper per page"), in order. Every claim the paper supports is wired to the concept, treatment or entity page it lands on, with a `supports:` or `criticizes:` edge where the relationship is clear.

### `concept` and `treatment`

State the topic plainly in the opening line, then:

1. **Overview** — what the concept or treatment is, in prose, with no unattributed claims.
2. **Claims** — the claims list (see Claims below).
3. **Evidence by subtype** — what is known for IIIa, IIIb and other subtypes separately, where the literature distinguishes them.
4. **Open questions and disputes** — unresolved points, with both sides attributed.
5. **Related** — linked concepts, treatments, entities, and the theme hub.

Treatment pages also carry an explicit NOT-MEDICAL-ADVICE note and record trial or study status where the sources give it.

### `entity`

A disease, gene, variant, cohort, founder population, model or group. Link it to the concepts and treatments it bears on. Disease entities require a MONDO binding. Named variants record the notation exactly as the sources give it (HGVS or legacy), listing every notation used for the same variant, and never normalize one notation into another unless a source does.

### `synthesis`

A cross-source position, with its current best-supported form explicit and dissent noted. It cites claims by claim ID (see Claims) rather than restating evidence.

### `analysis`

A query-driven assessment. Required sections: Question, Context, Analysis, Conclusion, Open follow-ups. Required frontmatter: `derived_from:` listing the pages synthesised.

### `decision`

A design choice with rationale. Required sections: Question, Options considered, Decision, Rejected alternatives, Revisit triggers. Required frontmatter: `decided_at: YYYY-MM-DD`; optional `superseded_by: [[Page]]`.

## Theme groups

The top-level organization is fixed. Each theme has one hub page (`type: theme`, `hub: true`, `up: "[[Home_GSD-III-Abstract]]"`), and every source-summary, concept, treatment and entity page belongs to at least one theme. Do not invent new top-level themes during ingestion; propose one in the batch log instead, and add it only through a schema change.

| Hub page | Tag | Covers |
|---|---|---|
| `Theme-Genetics-And-AGL` | `theme/genetics` | AGL gene, variants, founder mutations, genotype–phenotype, genetic and prenatal testing |
| `Theme-Enzyme-And-Mechanisms` | `theme/mechanisms` | enzyme structure and activities, glycogen structure, cellular and molecular mechanisms |
| `Theme-Hepatic` | `theme/hepatic` | hypoglycemia, hepatomegaly, fibrosis, cirrhosis, adenoma, HCC, liver transplant |
| `Theme-Cardiac` | `theme/cardiac` | cardiomyopathy, arrhythmia, cardiac imaging |
| `Theme-Muscle-And-Neuromuscular` | `theme/muscle` | myopathy, exercise physiology, neuropathy, muscle pathology |
| `Theme-Other-Systems` | `theme/other-systems` | bone, dental and craniofacial, endocrine, reproductive, gastrointestinal, other organs |
| `Theme-Diagnosis-And-Biomarkers` | `theme/diagnosis` | enzymatic and functional testing, biomarkers, imaging, differential diagnosis |
| `Theme-Treatment-And-Management` | `theme/treatment` | diet, cornstarch, protein and ketogenic approaches, drugs, gene therapy, monitoring, perioperative care |
| `Theme-Models` | `theme/models` | animal models (dog, mouse, other), cell and invertebrate models |
| `Theme-Epidemiology-And-Natural-History` | `theme/epidemiology` | prevalence, populations, natural history, outcomes, quality of life, registries |

Each hub page lists its member pages, grouped sensibly, and is mirrored on `Home_GSD-III-Abstract.md` under Categories.

## Claims

Similar findings from different papers are gathered as **claims** on concept, treatment and synthesis pages, while each paper keeps its own source-summary page. Every such page has a `## Claims` section:

```markdown
## Claims

**C1.** <one-sentence claim, specific and testable>
- Subtype scope: <IIIa | IIIb | ... | all | unspecified>
- Supported by: [Author Year](Page), [Author Year](Page)
- Contradicted or complicated by: [Author Year](Page) — <one line on how>
- Evidence: <A–R grade for this claim>
```

Rules:
- One claim per entry. Do not bundle two findings into one claim.
- Every listed paper links to its source-summary page, and every source-summary page links back to the claims it informs.
- Claim IDs (`C1`, `C2`, …) are stable within a page. Never renumber or reuse an ID; a superseded claim is marked `(superseded)` with a pointer to the claim that replaced it.
- A claim's grade reflects all its listed evidence together, not the strongest single paper.
- When a new paper repeats an existing claim, add it to that claim's list instead of writing a new claim.

## Evidence grading

Required on claim-bearing pages and on each claim.

- **A — High:** multiple controlled studies or strong meta-analyses agree, or robust replicated mechanistic and clinical data.
- **B — Moderate:** one good controlled study, or consistent large or multicenter observational data with mechanistic support.
- **C — Low:** small, observational, uncontrolled or single-center studies, case series, or mixed results.
- **D — Preliminary:** single case reports, conference abstracts, preprints, unreplicated findings, or actively disputed claims. Preprints are tagged `evidence/preprint` and graded D until peer-reviewed.
- **R — Refuted or negative:** well-powered evidence against. Keep the page; mark `lifecycle: superseded` or tag `status/refuted`; never delete.

GSD III is a rare disease: controlled trials are few, and most evidence comes from case reports, case series, and cohorts. Grade honestly on this scale rather than inflating grades to compensate; an abstract-only page is graded on what the abstract reports.

## Study design values

`study_design:` takes one of: `rct`, `controlled-trial`, `cohort`, `case-control`, `cross-sectional`, `case-series`, `case-report`, `registry`, `meta-analysis`, `systematic-review`, `review`, `guideline`, `animal-study`, `in-vitro`, `structural`, `genetic-survey`, `methods`, `commentary`, `other`, `unclear`. Use `unclear` when the record does not say. Mirror it as an `evidence/` tag.

## Subtype scope

`subtype_scope:` records which GSD III subtype a source's findings apply to, so subtype claims stay tied to the subtype studied:

| Value | Use when |
|---|---|
| `iiia` | only IIIa patients (liver and muscle) |
| `iiib` | only IIIb patients (liver only) |
| `iiic` / `iiid` | only that subtype |
| `mixed-reported` | several subtypes, with results reported per subtype |
| `mixed-pooled` | several subtypes, results pooled |
| `unspecified` | GSD III patients, subtype not stated |
| `non-human` | animal, cell or in-silico work only |
| `other-disease` | the record is not primarily about GSD III patients |

A finding from a `mixed-pooled`, `unspecified` or `non-human` source never supports a subtype-specific claim without saying so explicitly on the claim.

## Ontology binding

Disease and phenotype references are grounded in public ontologies. The operational rule is the ontology-binding skill (`.claude/skills/ontology-binding/SKILL.md`): every ID comes from `scripts/kg/lookup-ontology-term.py`, never from memory.

- **Required:** every disease entity page carries `ontology_id:` and `ontology_label:` from MONDO, copied verbatim from one lookup. The GSD III entity page is `MONDO:0009291` ("glycogen storage disease III"), and `Home_GSD-III-Abstract.md` carries `mondo: "MONDO:0009291"`.
- **Encouraged:** phenotype and manifestation pages carry an HPO binding (`--prefix hp`). Other ontologies (GO, UBERON, NCIT) where the concept clearly matches.
- **Subtypes:** IIIa–IIId may not have their own MONDO terms. Look them up; if none exists, bind only the parent disease and say so on the page.
- **If a lookup fails,** omit the fields, tag `status/needs-ontology`, and note it in the log.
- A binding says the page describes that term. It is never used to carry a finding from one term to another through the ontology hierarchy.

## Tag taxonomy

Compose freely, prefix by facet:

- `theme/…` — the theme groups above (at least one per content page).
- `evidence/…` — study design (`rct`, `cohort`, `case-series`, `case-report`, `review`, `meta-analysis`, `animal-study`, `in-vitro`, `preprint`, …).
- `system/…` — organ system (`hepatic`, `cardiac`, `muscle`, `bone`, `dental`, `endocrine`, …).
- `intervention/…` — `diet`, `pharma`, `transplant`, `gene-therapy`, `supportive`.
- `population/…` — e.g. `pediatric`, `adult`, or a named founder population.
- `subtype/…` — mirror of `subtype_scope`.
- `status/…` — `needs-review`, `needs-ontology`, `truncated-abstract`, `metadata-only`, `contested`, `refuted`, `possible-duplicate`.

## Naming Convention

- `Title-Case-Hyphenated.md` for all page files.
- Source-summary pages: `Surname-Year-Short-Topic.md`. If two would collide, add a distinguishing word, never a number alone.
- Theme hubs: `Theme-<Name>.md`.
- Navigation files are namespaced: `index_GSD-III-Abstract.md`, `log_GSD-III-Abstract.md`.

## Special Files

### index_GSD-III-Abstract.md
Catalog of every page with a one-line description, organized by theme and then by page type. Updated on every ingest.

### log_GSD-III-Abstract.md
Append-only record. Format: `## [YYYY-MM-DD] verb | Subject` (verbs: `ingest`, `batch`, `query`, `lint`, `update`, `create`, `schema`). The first bullet is the `- by:` attribution line; then 2–5 bullets. Each batch gets one `batch` entry with the fields `CLAUDE.md` requires.

### Home_GSD-III-Abstract.md
Human-facing entry point: project description, the MONDO grounding, and a `## Categories` section mirroring the theme hubs with 1–3 representative links each. Not a full catalog.

### Home.md
GitHub wiki redirect only — do not edit. The real home page is `Home_GSD-III-Abstract`.

## Cross-Referencing

- Every claim links to its source-summary page; every source-summary page links to the claims and pages it informs.
- Bidirectional: if A links to B, B links back to A (in its Related or See also section).
- Every content page has at least 2 inbound and 2 outbound links, including its theme hub.
- Link concepts on first mention within a page.

## Edges as Interface Operations

A typed edge is an operation contract, not just a label.

| Edge | Inverse | What it licenses the agent to do |
|---|---|---|
| `extends:` | extendedBy | Inherit the parent's claims as background context. |
| `supports:` | supportedBy | Aggregate evidence; consistency across supporting pages is expected. |
| `criticizes:` | criticizedBy | Detect contradiction; resolve or record the tension before combining evidence. |
| `source:` | (external) | Grounding check: every cited claim traces back to the source. |
| `up:` | (implicit) | Navigate to the parent for category context. |
| `related:` | (symmetric) | Fallback with no specific contract; prefer a specific edge. |

Inverses are materialized by the KG build (`scripts/kg/`), never written in frontmatter. See [Edge-Types](Edge-Types) for the full predicate vocabulary.

## Inline body annotations

A body link may carry a typed edge by following it with a parenthesised italic link to the Edge-Types anchor, e.g. `[Theory X](Theory-X) ([*extends*](Edge-Types#extends))`. Use it only when one specific mention carries a clear relationship. Default to no annotation when uncertain; never annotate a link to a `#fragment`.

## Topology vs Content

Use the knowledge graph (SPARQL over `scripts/kg/build/graph-full.ttl`) for what-connects-to-what questions, and direct file reads for what a page says. Find pages through the KG, then read them.

## Log Entry Attribution

The first bullet of every log entry is `- by: <human> via <agent>`, where `<human>` is `git config user.name` in the wiki repo (read it; do not invent it) and `<agent>` is the assistant, e.g. `claude-code`. Commit page and index changes first, then each log entry as its own commit, so `git blame` on the log maps one entry to one commit.

## Operations

### Ingest (batches)
Follow `CLAUDE.md`, "Batch ingestion". For each record in the current batch: write its source-summary page; update or create the concept, treatment and entity pages it informs, adding it to existing claims or creating new claims; update the theme hub; then move on. At the end of the batch: lint, update index and log, commit, tag `batch-N`.

### Ingest (single source)
`/wiki-source`. In an interactive session, discuss key takeaways with the user first; the page still follows the source-summary structure above.

### Query
Read `index_GSD-III-Abstract.md` and the relevant theme hubs, read the pages, and answer with links to claims and source-summary pages. Offer to file reusable answers as `analysis` pages.

### Lint
Check for: orphan pages; dead links; pages missing frontmatter or required fields; `type: untyped`; source-summary pages missing the required sections or fields; claims without a source link, or source pages not linked back from their claims; disease pages without a MONDO binding; pages with no theme; duplicate claims on the same page; stale claims.

## Epistemics — hard rules

Enforced by the Verification Gate (`wiki/agents/verification-gate.md` in the project repo) on every claim-bearing page.

1. **Not medical advice.** Never give individualized diagnosis, dosing, or treatment recommendations. Treatment pages carry an explicit NOT-MEDICAL-ADVICE note.
2. **Evidence grade required,** with the study design stated and whether a finding is an association or an established cause.
3. **Subtype discipline.** Keep every claim tied to the subtype studied. Never generalize a single case, one founder population, or animal data to all patients without saying so.
4. **Source fidelity.** A source-summary states only what its record states. At `abstract` depth, methods and numbers not in the abstract are "not stated", never inferred.
5. **Contested findings fairly.** Present the strongest case on each side, each attributed, and record the dispute rather than resolving it prematurely.
6. **Never delete superseded content.** Mark it `lifecycle: superseded` or `status/refuted`, keep the trail, and propagate to dependent pages.
7. **A failed treatment does not by itself refute the mechanism it targeted.** Record it as an open tension.
8. **No hype.** "Breakthrough", "cure" and single-patient anecdotes are flagged, not amplified.
9. **LLM-generated metadata is not evidence.** Model-written enrichment notes in the corpus are recorded as such and never cited for a claim.

## Source quality tiers

Record each source's tier on its source-summary page.

- **Tier 1:** peer-reviewed original research, systematic reviews and meta-analyses, published guidelines and consensus statements.
- **Tier 2:** narrative reviews, conference abstracts, letters, preprints (preprints graded D).
- **Tier 3:** book chapters, theses, records of unclear provenance or type — ingested and kept, but never the sole support for a claim graded above D.

## When to Update

- **Always:** when ingesting a record, and when findings contradict or supersede earlier ones.
- **Often:** when a question produces a reusable answer.
- **Periodically:** a lint pass after every batch.

## When NOT to Update

- Routine fixes already captured by git history.
- Speculative plans that have not been carried out.

## Git Workflow

Stage changed files by name, commit with a descriptive message, and push only through `wiki/agents/wiki-write-protocol.md`, at the end of a batch or when asked.

## Evolution

This schema is a living document. Change it only between batches, and record each change as described at the top of this page.
