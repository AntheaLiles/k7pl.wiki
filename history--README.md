<!--
SPDX-FileCopyrightText: 2026 Cyprien PIERRE
SPDX-License-Identifier: CC-BY-4.0
-->

# History

This directory holds dated historical records: former working notes, the PR-02 campaign reports, superseded tracking views, and closed programmes. They explain earlier states, decisions and lines of reasoning; none of them describes the current state of the project. Current tracking starts at [the dashboard](tracking--DASHBOARD).

Each file keeps its original language (mostly French); the titles below are translated. Every Markdown file of this directory must be linked from this index: `scripts/ci/test_history_index.py` checks it on every pull request.

## Superseded research and lexical registers — 25 October 2026

The [consolidated core-vocabulary inventory](research--core-vocabulary-historical-inventory-2026-10-25) is the sole active entry point for the lexical workstream. These sources are historical evidence, not current registers or normative decisions.

- [Arc G naming method](history--2026-10-25-arc-g-methode) — archived source copy; the pre-cleanup source is also preserved on the inventory baseline.
- [Arc G name collection](history--2026-10-25-arc-g-collecte) — archived source copy; comparisons and past naming choices are not ratifications.
- [Research-question register](history--2026-10-25-research-questions-register) — broad historical register retained for provenance; only its lexical branch is relevant to the current inventory.
- [Corpus-gap sourcing list](bibliography--a-sourcer-manques) — the historical verification log dated 31 August 2026. Reassessed in the 25 October 2026 core-vocabulary audit: its provenance value and incoming documentation links are preserved, and no execution-time consumer was identified by the targeted reference search. Replacing the old path was blocked by a tooling safety check; the physical retirement remains the sole outstanding cleanup item. See the [audit addendum](research--core-vocabulary-audit-2026-10-25#107-reevaluation-de-lexception-de-consolidation-docsbibliographya-sourcer-manquesmd).
- [Corpus-gap register](https://github.com/AntheaLiles/k7pl/blob/67deffa0dbacc30975430c0bff5a2da4e1bacb79/docs/research/manques.md) — immutable snapshot of the version before its active path was retired.
- [Bibliography acquisition list](https://github.com/AntheaLiles/k7pl/blob/67deffa0dbacc30975430c0bff5a2da4e1bacb79/docs/bibliography/a-charger.md) — immutable snapshot; not a current acquisition queue.
- [Empirical naming bibliography](https://github.com/AntheaLiles/k7pl/blob/c88c968e66e5951bbf300efe3e39a515df8d8aa3/docs/bibliography/a-sourcer-nommage.md) — immutable baseline snapshot; no longer a prerequisite for the completed Arc G method.

One dated bibliography source still remains at its historical path with an explicit non-current status banner. Its retention value, backlinks and lack of an identified execution-time consumer were reassessed on 25 October; physical retirement remains blocked and is not counted as completed. The first three copies above were archived in-tree; for entries not copied, the commit-pinned snapshots preserve provenance without attempting to reconstruct a blocked source.

## Former working notes, 28 August – 9 September 2026

Notes of the former Org-mode working setup, imported on 2026-10-01 (origin in [the provenance table](history--2026-10-07-provenance-migration)).

- [2026-09-02-arbitrages.md](history--2026-09-02-arbitrages) — the three arbitrations, their options, and what they have in common (instructed 2 September; none decided there).
- [2026-09-02-plan.md](history--2026-09-02-plan) — the work plan (dated 28 August; archived as the state of 2 September).
- [2026-09-02-strategie.md](history--2026-09-02-strategie) — closing strategy, based on the state of the forty-two workstreams (2 September).
- [2026-09-02-theoremes-rediges.md](history--2026-09-02-theoremes-rediges) — the drafted theorems, ready for the adjustment pass (2 September).
- [2026-09-02-todo-manuscrit.md](history--2026-09-02-todo-manuscrit) — manuscript to-do list: the adjustment programme (established 28 August).
- [2026-09-04-evolutions-style.md](history--2026-09-04-evolutions-style) — stylistic changes, state at 4 September (marked obsolete on 8 September).
- [2026-09-04-pdf-ameliorations.md](history--2026-09-04-pdf-ameliorations) — what the PDF shows, survey of 4 September (marked obsolete on 8 September).
- [2026-09-05-cascade-polices.md](history--2026-09-05-cascade-polices) — font sizes and the two levers: typographic settings of the former LaTeX preamble.
- [2026-09-07-corrections-emacs.md](history--2026-09-07-corrections-emacs) — corrections to carry into the Emacs configuration (marked obsolete on 8 September).
- [2026-09-07-passe-theoremes.md](history--2026-09-07-passe-theoremes) — theorem pass: the convention, and chapter 2 done (7 September).
- [2026-09-07-remise-emacs.md](history--2026-09-07-remise-emacs) — Emacs hand-over of 7 September (replaced on 8 September).
- [2026-09-08-arbitrages-ouverts.md](history--2026-09-08-arbitrages-ouverts) — the single list of arbitrations left to the author (state of 8 September).
- [2026-09-08-instruction-g-01-g-05-g-06.md](history--2026-09-08-instruction-g-01-g-05-g-06) — instruction of G-01, G-05 and G-06 (8 September).
- [2026-09-08-plan-realisation.md](history--2026-09-08-plan-realisation) — recovery and delivery plan (state of 8 September).
- [2026-09-08-refonte-outillage.md](history--2026-09-08-refonte-outillage) — tooling overhaul: audit, plan, and what must be decided (state of 8 September).
- [2026-09-08-remise-emacs.md](history--2026-09-08-remise-emacs) — hand-over of 8 September: the recovered `[rmq:]` notes, the float grid, table 3.1 (former Emacs/LaTeX rendering).
- [2026-09-09-seance.md](history--2026-09-09-seance) — session of 9 September: what was executed.

## PR-02 campaign

The correction campaign that followed the six PR-02 peer reviews (see [peer-review/](peer-review--README)).

- [pr-02-plan-de-traitement.md](history--pr-02-plan-de-traitement) — PR-02 treatment plan (state at 30 September).
- [2026-10-01-pr-02-avancement.md](history--2026-10-01-pr-02-avancement) — PR-02 progress report (state of 1 October, 10:59).

### Session reports 01–20 (30 September – 5 October 2026)

- [01](history--2026-09-30-pr-02-01-bloq-03-et-06) — BLOQ-03 and BLOQ-06 corrected, and what the computation rectified (30 September).
- [02](history--2026-09-30-pr-02-02-vague-0) — wave 0: the two-axis seal (30 September).
- [03](history--2026-09-30-pr-02-03-vague-0-fin) — wave 0 closed (30 September).
- [04](history--2026-09-30-pr-02-04-couche-3-parallele) — parallel layer 3 written (30 September).
- [05](history--2026-10-01-pr-02-05-couche-2) — layer 2 written (1 October).
- [06](history--2026-10-01-pr-02-06-theoremes) — the theorems revisited under concurrency (1 October).
- [07](history--2026-10-01-pr-02-07-non-interference-et-fact) — non-interference recast, and the open factorisations (1 October).
- [08](history--2026-10-01-pr-02-08-fact-suite) — the metatheory schemas: six, and what they absorb (1 October).
- [09](history--2026-10-01-pr-02-09-port-et-fact2) — the PORT batch, and a factorisation that cancels a cost (1 October).
- [10](history--2026-10-01-pr-02-10-fact-second-rang) — second-rank factorisations (1 October).
- [11](history--2026-10-01-pr-02-11-bloq-sur-le-verso) — the BLOQ cards corrected in the Verso source (1 October).
- [12](history--2026-10-01-pr-02-12-fact-17-et-16) — FACT-17 and FACT-16 (1 October).
- [13](history--2026-10-01-pr-02-13-fact-fin) — end of the FACT batch (1 October).
- [14](history--2026-10-01-pr-02-14-preuves) — the PREUVE batch (1 October).
- [15](history--2026-10-01-pr-02-15-fusion-annexe-e) — merging Annex E into the body; decisions of 1 October.
- [16](history--2026-10-01-pr-02-16-nota-et-ratifications) — NOTA and PORT closed in the Verso source (1 October).
- [17](history--2026-10-01-pr-02-17-impl-et-struct) — IMPL and STRUCT (1 October).
- [18](history--2026-10-01-pr-02-18-reecr) — statement rewrites (REECR) (1 October).
- [19](history--2026-10-05-pr-02-19-preuves-detaillees) — detailed proofs (5 October).
- [20](history--2026-10-05-pr-02-20-slice) — the Slice rule (PREUVE-12) (5 October).

### Session reports 21–62 (7 October 2026)

All dated 7 October 2026; they cover the architecture of the grade and the stage C theoretical objects. Two distinct reports carry the number 38, with different titles and content; both are kept.

- [21](history--2026-10-07-pr-02-21-grade-architecture) — architecture of the full grade (TRANS-02).
- [22](history--2026-10-07-pr-02-22-kind-indexed-kernel) — test of the kernel with typed grades.
- [23](history--2026-10-07-pr-02-23-kernel-signatures) — signatures of the `Box–App–SubBox–substitution` kernel.
- [24](history--2026-10-07-pr-02-24-hybrid-grade-architecture) — towards a hybrid grade architecture.
- [25](history--2026-10-07-pr-02-25-level-algebra-test) — test of the level factor against the global algebra.
- [26](history--2026-10-07-pr-02-26-budget-action) — algebraic status of the budget.
- [27](history--2026-10-07-pr-02-27-global-multiplication-vs-scaling) — multiplication of the global grade versus scaling.
- [28](history--2026-10-07-pr-02-28-signature-calculus) — signature calculus for grades.
- [29](history--2026-10-07-pr-02-29-scale-laws) — minimal laws of `Scale`.
- [30](history--2026-10-07-pr-02-30-index-scale-effect) — the `!` / `Scale` / `φ` triple.
- [31](history--2026-10-07-pr-02-31-rule-local-scalars) — local typing of scaling scalars.
- [32](history--2026-10-07-pr-02-32-bang-interface) — formal interface of the exponential `!`.
- [33](history--2026-10-07-pr-02-33-scale-factorization) — local factorisation of `Scale`.
- [34](history--2026-10-07-pr-02-34-scale-usage-algebra) — algebraic test of `Scale_Usage`.
- [35](history--2026-10-07-pr-02-35-decisive-index-tests) — decisive tests of the index of `!`.
- [36](history--2026-10-07-pr-02-36-budget-factorisation-test) — budget test of the factorisation.
- [37](history--2026-10-07-pr-02-37-grade-notation-closure) — closing the grade notation collision.
- [38 (decomposed coherence law)](history--2026-10-07-pr-02-38-coherence-factorisee) — decomposition of the coherence law.
- [38 (separated coherence laws)](history--2026-10-07-pr-02-38-scale-coherence-laws) — separation and verification of the coherence laws required by substitution once `Usage` and `Exec` are separated.
- [39](history--2026-10-07-pr-02-39-sc-usage-effect-separation) — closing the `Sc` case by separating context and effect.
- [40](history--2026-10-07-pr-02-40-macro-occurrence-vs-grade) — occurrence bound versus effect multiplicity.
- [41](history--2026-10-07-pr-02-41-budget-time-interface) — budget/time interface.
- [42](history--2026-10-07-pr-02-42-full-grade-coercion-factorization) — factorisation of full-grade coercions.
- [43](history--2026-10-07-pr-02-43-scale-usage-interface) — explicit interface of `Scale_Usage`.
- [44](history--2026-10-07-pr-02-44-modes-versus-usage-intervals) — closing the boundary between modes and usage intervals.
- [45](history--2026-10-07-pr-02-45-cost-budget-candidates) — test of the `Cost_Budget` candidates.
- [46](history--2026-10-07-pr-02-46-full-grade-coercion-closure) — partial closure of full-grade coercions.
- [47](history--2026-10-07-pr-02-47-substitution-closure-matrix) — closure matrix of graded substitution.
- [48](history--2026-10-07-pr-02-48-budget-carrier-test) — test of the budget carrier against work/depth cost.
- [49](history--2026-10-07-pr-02-49-kappa-notation-separation) — separating the two uses of `κ`.
- [50](history--2026-10-07-pr-02-50-canonical-budget-scalarisation) — canonical scalarisation of the budget.
- [51](history--2026-10-07-pr-02-51-indexed-usage-grading-closure) — minimal closure of usage grading.
- [52](history--2026-10-07-pr-02-52-theory-object-closure-inventory) — closure inventory of the theoretical objects.
- [53](history--2026-10-07-pr-02-53-theory-object-final-obligations) — closing the signatures and bounding the remaining obligations.
- [54](history--2026-10-07-pr-02-54-budget-admissibility-closure) — semantic closure of the scalar budget.
- [55](history--2026-10-07-pr-02-55-when-budget-semantics) — decisive test of `When` and the budget.
- [56](history--2026-10-07-pr-02-56-full-grade-conversion-laws) — exact conversion law of the full grade.
- [57](history--2026-10-07-pr-02-57-substitution-architecture-closure) — closing the substitution matrix.
- [58](history--2026-10-07-pr-02-58-stage-c-validation-gate) — validation state of stage C.
- [59](history--2026-10-07-pr-02-59-when-budget-resolution) — resolution of the `When` case and of budget admissibility.
- [60](history--2026-10-07-pr-02-60-canonical-cost-aggregators) — canonical aggregators of temporal cost.
- [61](history--2026-10-07-pr-02-61-coercion-transport-closure) — closing the transport law of graded coercions.
- [62](history--2026-10-07-pr-02-62-theory-object-closure-boundary) — closure boundary of the theoretical objects.

## Closed figure-rendering workstream

- [Figure-sheet closure (2026-10-22)](history--2026-10-22-figure-sheets-closure) — source-level reconciliation of twelve specification figures with captions, alt text and surrounding prose; includes closure evidence and scope limits.
- [TikZ proof of concept (2026-10-14)](history--2026-10-14-tikz-poc) — closed evaluation of shared PDF/SVG rendering from TikZ sources.
- [TikZ proof-of-concept results (2026-10-14)](history--2026-10-14-tikz-poc-results) — technical outcomes, rendered-output inspection and known limits.

## Closed figure-rendering workstream

- [Figure-sheet closure (2026-10-22)](history--2026-10-22-figure-sheets-closure) — source-level reconciliation of twelve specification figures with captions, alt text and surrounding prose; includes closure evidence and scope limits.
- [TikZ proof of concept (2026-10-14)](history--2026-10-14-tikz-poc) — closed evaluation of shared PDF/SVG rendering from TikZ sources.
- [TikZ proof-of-concept results (2026-10-14)](history--2026-10-14-tikz-poc-results) — technical outcomes, rendered-output inspection and known limits.

## Superseded tracking views

- [2026-10-01-registre-obligations.md](history--2026-10-01-registre-obligations) — historical obligations register, snapshot of 2026-10-01 produced by the former Org tooling; not the current register.
- [2026-10-07-dashboard-fr.md](history--2026-10-07-dashboard-fr) — former French dashboard: the manuscript and what remained before implementation (state at 1 October).
- [correspondance-theoremes-org.md](history--correspondance-theoremes-org) — correspondence between printed statement numbers and labels, snapshot of 1 October 2026 (LaTeX-printed numbers). **Read by `scripts/suivi.py`** to fill the "Reviewed no." column of [tracking/correspondance-enonces.md](tracking--correspondance-enonces); the script silently returns no numbers if the file is missing, so it must not be renamed or moved.

## Continuous integration, 5 October 2026

- [2026-10-05-ci-mesure-initiale.md](history--2026-10-05-ci-mesure-initiale) — CI initial measurement and reconnaissance (batch 0).
- [2026-10-05-ci-optimisation.md](history--2026-10-05-ci-optimisation) — CI optimisation: batches completed.

## Documentation architecture and coherence review, 7–9 October 2026

- [2026-10-07-provenance-migration.md](history--2026-10-07-provenance-migration) — document provenance: where each file imported from the working folder came from, and what was done to it.
- [2026-10-08-documentation-architecture-plan.md](history--2026-10-08-documentation-architecture-plan) — documentation architecture and migration plan (closed 2026-10-08).
- [2026-10-08-legacy-documentation-migration-programme.md](history--2026-10-08-legacy-documentation-migration-programme) — legacy documentation migration programme (closed 2026-10-08).
- [2026-10-09-coherence-review.md](history--2026-10-09-coherence-review) — coherence review workstream (closed 2026-10-09).

## OpenSSF campaign, 10 October 2026

- [2026-10-10-openssf-remediation-plan.md](history--2026-10-10-openssf-remediation-plan) — original OpenSSF remediation plan, before the automation wave.
- [2026-10-10-openssf-conformance-checklist.md](history--2026-10-10-openssf-conformance-checklist) — archived OpenSSF Best Practices and OSPS Baseline working checklist, moved out of tracking.
- [2026-10-10-openssf-automation-closeout.md](history--2026-10-10-openssf-automation-closeout) — close-out of the automation and documentation-consolidation wave.
