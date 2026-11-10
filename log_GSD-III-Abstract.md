---
type: index
up: "[[Home_GSD-III-Abstract]]"
---

# Log — GSD-III-Abstract

Chronological record of wiki activity.

## [2026-11-08] create | Wiki initialized
- by: MahajabinMostafa11 via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-11-09] lint | Post-batch-1 lint pass
- by: MahajabinMostafa11 via claude-code
- Ran `/wiki-lint` after completing batch 1 (169/169 records ingested).
  `linkcheck.py` clean (no dead links, no orphans, no missing required
  frontmatter, no `type: untyped`, every typed edge has its required
  body back-reference). No index gaps, no naming-convention
  deviations, all five special files present and well-formed.
- `scripts/wiki-reciprocity.py` flags 900 one-way links against
  SCHEMA's literal "Bidirectional: if A links to B, B links back to A"
  rule. On inspection, ~55% concentrate in roughly 15 heavily-cited
  hub-like pages (GSD-III: 162 inbound one-way links, Glycogen-
  Debranching-Enzyme: 68, GSD-I: 43, Hepatic-Involvement-In-GSD-III:
  35, GSD-II-Pompe-Disease: 28, Glycogenosis-Classification: 28,
  Myopathy-In-GSD-III: 19, and others), with the remainder a long tail
  of early landmark papers (Williams-1968, Hug-1962, Eberlein-1962,
  etc.) cited by many later records. This is inherent to a citation-
  network-shaped wiki ingested chronologically over 25 years of
  literature: central entities and foundational papers are cited far
  more often than they can cite back without each becoming an
  unreadable list of every citing page.
- Decision (user-confirmed): leave as-is rather than mass-edit ~900
  links or force an artificial fix. The rule actually enforced
  throughout batch 1's ingestion — `linkcheck.py`'s requirement that
  every typed edge (`supports`/`criticizes`/`extends`) carry a body
  back-reference on its target — is satisfied for all 169 records and
  all edited concept/entity pages. SCHEMA's literal bidirectional
  wording is broader than what scales for hub pages; recorded here
  as a known, accepted gap rather than silently ignored. A future
  session could formally narrow SCHEMA's bidirectional rule to typed
  edges and specific pairwise relationships if this comes up again.

## [2026-11-09] batch | Batch 1 (1959–1984)
- by: MahajabinMostafa11 via claude-code
- model: claude-sonnet-5 (sessions also ran partly under claude-opus-5
  before a mid-batch model switch; attribution on later commits reads
  "Claude Sonnet 5" per the applicable system instruction at commit time)
- records ingested: 169; pages created: 169 source-summary pages (one
  per corpus record) plus 16 concept, 6 treatment, 13 entity and 10
  theme-hub pages (35 of these existed or were seeded earlier in the
  batch and were updated repeatedly as later records added claims;
  1 new concept page, Hematologic-Findings-In-GSD-III, was created
  mid-batch for a coagulation finding with no prior home); pages
  updated: every concept/treatment/entity page named above was edited
  multiple times across the batch as new records' claims were wired in
- flags: `status/needs-review` 33, `status/needs-ontology` 4,
  `status/truncated-abstract` 23, `status/metadata-only` 57,
  `status/possible-duplicate` 24, `status/contested` 9 (not in the
  skill's standard list but worth recording: 3 concept pages are
  `lifecycle: contested`, holding open multi-paper disputes the corpus
  does not resolve)
- new claims: 218 numbered claims (`**C1.**`, `**C2.**`, ...) across
  all concept/treatment pages — all created during this batch, since
  it is the wiki's first ingest; claims extended: not separately
  counted, but every claim above C1 on a pre-existing page was added
  incrementally as later records' evidence arrived, consistent with
  the "claim IDs are never renumbered or reused" rule
- coverage: `check-batch-coverage.py` reports 169/169 with a page, 0
  missing, 0 doubled. `linkcheck.py` reports clean on every commit in
  the batch (no dead links, no missing frontmatter, no orphans, every
  typed edge has its required body back-reference).
- `/wiki-lint` run after completion: clean except for a structural
  finding from `scripts/wiki-reciprocity.py` (900 one-way links against
  SCHEMA's literal bidirectional-link rule, concentrated in ~15
  heavily-cited hub-like pages and a long tail of early landmark
  papers); reviewed with the user and accepted as a known,
  structurally-inherent gap rather than fixed — see the lint entry
  immediately above this one for the full analysis.
- questions for the user (compiled from the batch's running notes):
  - **Corpus abstract-field contamination**, confirmed in two
    instances: record `title:42496035d00c` ("In search of a status for
    acupuncture") carries an abstract snippet scraped from the
    immediately following article in the same journal issue (a
    genuine GSD III case report, Hoek 1984); and three early records
    (Hers 1963, McArdle 1963, Hers 1964 chapter) carry abstracts that
    belong to unrelated papers entirely (brain catecholamines, a
    rhabdomyolysis vignette, and a modern G6Pase membrane-topology
    study respectively). All four are `Needs Review: false` in the
    pipeline's own flag. Recommend the corpus owner review the
    scraping step that assembles the "Abstract column" / Google
    Scholar fields for off-by-one or cross-article contamination,
    since this was found twice independently in 169 records.
  - **Records assigned to GSD III whose own content does not support
    it**, beyond the acupuncture case above: a plant-genetics maize
    paper (Pan & Nelson 1984), a cystic-fibrosis paper (Impero 1981),
    a McArdle's-disease case report (Hains 1984), and two pituitary-
    tumor papers (Landolt 1975, Kalbitzer 1978) — all string-matched
    into the corpus via "debranching enzyme deficiency" or an
    incidental MeSH heading, none actually about GSD III. Also several
    early records whose own content contradicts the type III
    assignment (Wilson & Clark 1960, Andersen 1962, Chan 1963, Rowland
    1963, Briggs & Haworth 1964). All tagged `status/needs-review` /
    `subtype_scope: other-disease` with the mismatch documented on each
    page; none contribute a type III finding.
  - **At least 6 likely duplicate-paper pairs or same-author-circle
    overlaps** where the corpus indexed one underlying paper or patient
    cohort more than once under different record keys: Özand/Tokatli/
    Amiri 1967 (Google Scholar + WoS/PubMed records of the same paper);
    Moses 1966 / Steinitz 1966 (probable shared patients, same four
    authors, same year, same triamcinolone-induction finding); Dietl/
    Sasse 1977 (confirmed same fructose-mouse-liver paper, Google
    Scholar vs. PubMed/WoS keys); and a cluster of four Russian-
    language records (Popova 1976, Tabolin 1977, Leont'ev 1978,
    Rosenfeld 1980) sharing Rozenfel'd/Chibisov authorship, where
    metadata-only abstracts make it impossible to tell whether they
    describe the same or different patients. Every pair/cluster is
    tagged `status/possible-duplicate`, both pages kept per the
    project's no-merge rule, and the finding's patient count is
    attributed to one page only wherever this wiki cites it.
  - **Truncated abstracts that remove the paper's actual result**
    (23 records tagged `status/truncated-abstract`): several of the
    corpus's largest or most consequential studies are cut off exactly
    before their findings — a 5-case limit-dextrinosis degradation
    study (Hug 1961), an 18-case enzyme-assay study (Illingworth &
    Brown 1962), an 8-case full lipid panel (Jakovcic 1966, the
    corpus's largest lipid study), the first comprehensive description
    of ocular changes in generalized glycogenosis (Toussaint 1965),
    and a genetic/ethnographic study of GSD in Israel (Levin 1967, the
    single largest content gap found in the batch). If a corpus
    revision can recover fuller abstract text for these specific
    records, it would materially improve several concept pages' grade.
  - **Indexing/MeSH errors independent of truncation**: at least 4
    records carry a MeSH heading for the wrong enzyme (e.g.
    β-glucuronidase instead of amylo-1,6-glucosidase; glucose-6-
    phosphate dehydrogenase instead of glucose-6-phosphatase), and one
    PNAS paper is misclassified by the pipeline as a conference
    paper. Documented on the affected pages, not corrected from memory.
  - **A tooling note, not a corpus-data issue**: pages whose title
    contains literal brackets (PubMed's convention for a translated
    non-English title, e.g. "[Forbes' disease]") break the
    `update-hubs.py`/`update-index.py` auto-generated link display
    text just enough that `linkcheck.py`'s body-link regex cannot
    credit the resulting index/hub entries toward a page's required
    ≥2-inbound-links count. Worked around per-page throughout the
    batch with an extra hand-written plain-text link; a script-level
    fix (stripping brackets from generated display text, or fixing the
    regex to tolerate nested `]`) would remove the need for that
    workaround in future batches.
  - **Substantive open scientific questions the corpus leaves
    unresolved** (not corpus-data problems, but genuine gaps a future
    batch might close): whether the historical "limit dextrinosis A/B"
    division corresponds to the modern IIIa/IIIb subtypes; whether the
    Hug 1962 vs. Perkoff 1962 glucagon-response discrepancy is
    reconcilable once feeding state is accounted for; and whether
    carrier-detection methods that succeeded via cultured fibroblasts
    (Besley 1983) or urine (Lundblad 1983) will replicate as cleanly
    in larger, independent samples than the single families reported
    so far.

## [2026-11-09] update | Fix pass after batch 1 (rule change)
- by: MahajabinMostafa11 via claude-code
- **Rule change, recorded before this pass began:** CLAUDE.md and the
  schema were updated between batches. The 11-section source-summary
  layout is now fixed (none merged, none renamed, none added; a
  duplicate-record page keeps the same 11 sections, folding "why this
  is the same paper" / "what this record adds" into Citation rather
  than using extra headings). A new `hub: true` frontmatter flag exempts
  theme hubs, MONDO-bound disease entity pages, and the disease's own
  gene and enzyme pages from the full bidirectional-backlink
  requirement. Non-hub reciprocity is now satisfied by lighter
  mechanisms: a paper that only passingly mentions a concept or
  treatment is named on a "Further papers" line in that page's Related
  section (rather than needing its own claim); a later source-summary
  page that cites an earlier one is named on a "Later papers in this
  wiki" line in the earlier page's Connections section; any other pair
  links back in Related/See also. Batch completion now additionally
  gates on `scripts/check-page-structure.py` (0 failing) and
  `scripts/wiki-reciprocity.py` (0 one-way links), alongside the
  existing `check-batch-coverage.py` gate.
- **No new records were ingested and no new claims were added in this
  pass.** Every change below is structural: reorganizing existing page
  text into the fixed layout, or adding a cross-reference link. Content
  was drawn only from each page's own existing prose and, where a page
  needed re-splitting, from `scripts/show-record.py` against the same
  batch-1 record it was already built from.
- **Counts fixed:**
  - `hub: true` added to 12 pages: the 10 entity pages with a MONDO
    `ontology_id` (GSD-III, GSD-I, GSD-II-Pompe-Disease,
    GSD-V-McArdle-Disease, GSD-VI, Galactosemia,
    Hereditary-Fructose-Intolerance, Fructose-16-Bisphosphatase-
    Deficiency, Diabetes-Mellitus, Endocardial-Fibroelastosis), plus
    AGL-Gene and Glycogen-Debranching-Enzyme as named by the user.
  - 14 source-summary pages restructured to the exact 11 sections (4
    duplicate-record pages had "Why this is the same paper" / "What
    this record adds" folded into Citation and a condensed "Findings,
    methods and conclusions" section split into the 5 proper sections;
    the remainder had a missing section added or a merged heading
    split), confirmed by `check-page-structure.py` dropping from 14
    failing to 0 failing across all 169 source-summary pages.
  - 529 one-way links fixed across 133 target pages (111 source-summary,
    14 concept, 6 treatment, 2 entity), confirmed by
    `wiki-reciprocity.py` dropping from 529 violations to 0 across 214
    content pages. 43 of these were initially mislabeled (a concept,
    treatment or entity page's link was added to a paper's "Later
    papers in this wiki" line, which is reserved for paper-to-paper
    citation) and were corrected to a plain Connections back-link
    before the final 0/0 result.
- coverage: `check-batch-coverage.py` still reports 169/169 with 0
  missing, 0 doubled — unchanged, since no records were ingested.
- The `batch-1` tag was moved to this fixed state; the pre-fix state is
  preserved under the `batch-1-original` tag.

## [2026-11-10] batch | Batch 2 (1985–1999)
- by: MahajabinMostafa11 via claude-code
- model: claude-sonnet-5
- records ingested: 156; pages created: 156 source-summary pages (one
  per corpus record, confirmed 1:1 by `check-batch-coverage.py`); pages
  updated: 46 pre-existing pages (`index_GSD-III-Abstract.md` counted
  separately below) — 15 concept/treatment/entity/hub pages gained new
  numbered claims, Variants-table rows, or substantive paragraphs
  (`Abnormal-Glycogen-Structure-In-GSD-III`, `AGL-Gene`,
  `Cardiac-Involvement-In-GSD-III`, `Cultured-Cell-Systems`,
  `Dietary-Management`, `Glycogen-Debranching-Enzyme`,
  `Glycogenosis-Classification`, `GSD-In-Israel-Cohort`,
  `Hepatic-Involvement-In-GSD-III`, `Heterozygote-Detection-In-GSD-III`,
  `Hyperlipidemia-In-Glycogenoses`, `Leukocyte-And-Blood-Cell-Enzyme-Assay`,
  `Myopathy-In-GSD-III`, `Natural-History-And-Adult-Outcome`,
  `Prenatal-And-Newborn-Diagnosis`); the remaining 31 modified files
  were pre-existing pages (mostly batch-1 source-summary pages, plus a
  handful of entity/theme pages such as `GSD-III`, `GSD-VI`,
  `GSD-II-Pompe-Disease`) whose "Later papers in this wiki" or
  Connections line gained a reciprocal back-link to a new batch-2 page
- flags: `status/needs-review` 44, `status/needs-ontology` 0,
  `status/truncated-abstract` 13, `status/metadata-only` 36,
  `status/possible-duplicate` 5 (counted within this batch's 156 pages
  only)
- new claims: 105 numbered claims (`**C17.**`, `**C18.**`, ... continuing
  each page's existing numbering) added across the 15 pages listed
  above; claims extended: 0 in the sense of an existing claim's own
  text being rewritten (confirmed by diff: zero `**Cn.**` lines were
  deleted between the `batch-1` tag and this batch's completion — the
  "claim IDs are never renumbered or reused" rule held throughout);
  dozens of pre-existing claims instead gained a `Later papers in this
  wiki` or `Contradicted or complicated by` cross-reference pointing to
  a new claim, which is how this batch recorded claim relationships
  without editing claim text in place
- coverage: `check-batch-coverage.py` reports 156/156 with a page, 0
  missing, 0 doubled. `check-page-structure.py` reports 0 failing
  across all 325 source-summary pages. `wiki-reciprocity.py` reports 0
  one-way links across 370 content pages — both checks were run and
  brought back to 0/0 after every single record throughout the batch,
  not only at the end.
- `index_GSD-III-Abstract.md` rebuilt: all 156 new pages inserted into
  their tagged theme section's Source-summaries subsection in
  chronological order (263 total placements, since pages tagged with
  more than one theme appear more than once, per the index's own
  stated convention); the Flagged-pages section and the Counts section
  were regenerated from current frontmatter across all 325
  source-summary pages. `Home_GSD-III-Abstract.md`'s Categories section
  was not changed, since no new concept/treatment/entity/hub page was
  created during this batch (only claims were added to existing ones).
- `/wiki-lint` run after completion: orphan-page scan found exactly one
  orphan, `SCHEMA_GSD-III-Abstract_HISTORY` — a pre-existing changelog
  page from before this batch, not a batch-2 artifact, left as-is;
  dead-link scan of the rebuilt index found 0 broken links; naming
  convention scan found 0 deviations across all 325 source-summary
  pages; special-file integrity (Home, Home_GSD-III-Abstract, index,
  log, SCHEMA, Edge-Types) confirmed present and well-formed.
- notable cross-record findings surfaced during ingestion (not
  resolved, recorded as open questions rather than silently
  smoothed over):
  - Two records share the exact title "A novel point mutation in an
    acceptor splice site of intron 32 (IVS32 A-12-->G) but no exon 3
    mutations in the glycogen debranching enzyme gene in a homozygous
    patient with glycogen storage disease type IIIb" — the primary
    report (Okubo et al. 1998) and a Comment/Letter by Chen, Y T
    (1999), one of the two authors whose own 1996 paper's "exon 3
    mutations specifically cause IIIb" hypothesis the 1998 record
    contradicts. The comment's content is metadata-only (no abstract),
    so whether Chen's reply accepted, qualified, or disputed the
    contradiction is unknown and left unresolved on `AGL-Gene.md`.
  - A second, separate priority tension: Shen, Bao & Chen 1997's
    abstract states "this is the first identification of a disease
    mutation in this gene", but the same corpus already holds an
    earlier-published 1996 paper by two of the same three authors
    reporting five other disease mutations in the same gene. Neither
    record resolves the discrepancy; both are recorded as written,
    with the tension noted on the 1997 page rather than silently
    corrected.
  - Several records' corpus "Diseases" field tags type III while the
    record's own title and content are about a different disease
    entirely: phosphorylase-b-kinase deficiency (Sahin et al. 1998,
    Spriggs et al. 1999 — the second case of this exact mismatch
    pattern in two batches), nemaline myopathy (Mori et al. 1996), and
    (ambiguously, MeSH names type II while the title and corpus
    Diseases field say type III) a 1998 cornstarch-pregnancy case
    report. Each was tagged `status/needs-review` and given an honest
    page stating the mismatch, per the project's established
    off-topic-record convention; no change was made to the underlying
    corpus or its indexing pipeline.
  - Several records' Abstract column field contained scraped,
    unrelated content rather than the paper's own text (an
    LDL-apheresis reference list on Akazawa et al. 1997's record; an
    author/affiliation header on Artan et al. 1998's record) — both
    were still usable via a surviving title fragment or a separate
    Google Scholar field, and are tagged `status/truncated-abstract`.
- questions for the user: none requiring a decision — the open items
  above are recorded as unresolved scientific/data-quality questions
  on the relevant pages, not as choices the batch process itself
  needed to make.
