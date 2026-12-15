# Roadmap: Occupation Insights

**Last updated:** 2026-12-15. Rules, formulas and parameters are in `decisions.md`.

## Current status

- **Phase 1, release R0. Requirements are written; no code exists yet.** The Python files in `src/matcher` and `evals/run_evals.py` are empty.
- **Next step:** R0 step 1, load and check the O\*NET data.
- **Blocked by:** nothing for steps 1 to 5. Step 6 needs a second labeller (SQ-1).

| Item | Status |
|---|---|
| BRD v0.3, PRD v0.2, FRD v0.1, SRD v0.1 | Drafts written |
| Clickable prototype with invented data | Done; uses the older P formula |
| Software design | Not started |
| Code, datasets, evaluation | Not started |

## Rules of work

1. Finish each step's "Done when" before starting the next.
2. Build the simplest version first, and measure it before adding anything.
3. Do not work on Phase 2 or 3, or on the web interface, during R0.
4. Record new decisions in `decisions.md` and lessons in `learning-log.md`.
5. The owner writes the code. An AI assistant mentors and reviews unless asked for code (`CLAUDE.md`).

## R0: Internal alpha

Goal: prove the matching works, using a command line or notebook.

| Step | Work | Done when |
|---|---|---|
| ☐ 1 | Load and check O\*NET files | Row counts match `decisions.md` section 9, links are valid, a missing column stops the program |
| ☐ 2 | Assignment and scoring, with m values typed by hand | AT-01, 03, 04, 07, 08, 14 and 15 pass; assignment agrees with exhaustive search on small random cases |
| ☐ 3 | Supervisory task flags | The 1,641 candidate tasks are checked and AT-05 passes |
| ☐ 4 | BM25 search over tasks and DWA names | Any statement returns ranked tasks, with scores for every task of an occupation |
| ☐ 5 | Labelling guidelines | Hard cases are covered, for example "is mentoring supervising?" |
| ☐ 6 | Dataset A, about 200 pairs | Pairs come from several methods; 20% are labelled twice; kappa ≥ 0.60 |
| ☐ 7 | Measure the BM25 baseline | Recall@10 and the worst errors are recorded |
| ☐ 8 | Try sentence embeddings | Kept or rejected by DEC-14 |
| ☐ 9 | Try a cross-encoder, only if ordering close candidates is the main error | Kept, rejected or skipped, with the reason |
| ☐ 10 | Calibrate m; set α, T_VERIFIED and T_WEAK | Frozen as a scoring version |
| ☐ 11 | Rule-based CV reading and statement extraction | Extraction measured separately |
| ☐ 12 | Dataset B, starting with 30 synthetic CVs | Split by candidate; relevant occupations labelled |
| ☐ 13 | Set the band thresholds; compare the old and new P; test q at ±0.10 | DEC-01 and DEC-02 confirmed or replaced; thresholds frozen |
| ☐ 14 | One-command evaluation report | The report runs and R0 results are added to `decisions.md` |

**Notes**

- Step 2 comes before any search work because it needs no model and has known correct answers.
- Steps 8 and 6 overlap: an embedding model is needed to collect pairs for Dataset A before it is judged in step 8.
- Write a short software design before step 1 if the folder responsibilities in `src/matcher` are unclear.

## R1: Private beta

Goal: 10 to 20 invited users, through a web interface. F-101 to F-105, F-109 and F-110 must work.

- ☐ Settle the design questions (SQ-2, SQ-3) and the cost cap (PQ-1).
- ☐ Build CV submission, review, results, evidence and technology gap screens.
- ☐ Update the prototype or build directly with the new P formula.
- ☐ Test the score display with 3 or 4 people: do they read 46 as a failed test?
- ☐ Pass the privacy marker test, changed-details fairness test, unsafe-file test and CV-instruction test.
- ☐ Meet the time targets (NFR-01).
- ☐ Collect feedback.

## R2: Public version 1.0

- ☐ Dataset B has at least 50 CVs, with consented real CVs in the test set only.
- ☐ On the test set: top-5 accuracy ≥ 70%, task match precision ≥ 80%, grounding 100%.
- ☐ Cost cap and visitor limit are active.
- ☐ Accessibility (WCAG 2.2 AA) and browser checks pass.
- ☐ O\*NET attribution wording is confirmed.
- ☐ All Must-have features are accepted. F-106, F-107 and F-108 are included if ready.

## Later phases (do not start)

| Phase | Delivers | Starts when |
|---|---|---|
| 2 | Career-move recommender: next occupations, target-role search, gap for each move, comparison | Phase 1 targets are met or consciously revised |
| 3 | Career knowledge graph, ordered roadmaps, and an assistant that cites O\*NET | Phase 2 exit criteria are met |

## Main risks

| Risk | Response |
|---|---|
| Labelling takes longer than building | Start with 200 pairs; write guidelines first |
| Small datasets give unclear results | Report intervals; act only on large differences |
| Users misread the score | Band, X of N and MSG-11 always shown; test in R1 |
| Scope grows | New ideas go in the list below |

## Ideas for later

- (none yet)
