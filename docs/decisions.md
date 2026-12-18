# Decisions and specification: Occupation Insights

**Last updated:** 2026-12-18. **Applies to:** Phase 1, CV-to-occupation matcher.

## How to use this file

- This is the working reference for the project. It condenses BRD v0.3, PRD v0.3, FRD v0.2 and SRD v0.2, so you do not need to open the `.docx` files.
- **If this file and a `.docx` file or `CLAUDE.md` differ, this file wins.** Known differences are in section 14.
- `roadmap.md` holds the order of work and current status. `learning-log.md` holds concepts and lessons.
- IDs (BR, F, NFR, RL, MSG, SR) are the same as in the `.docx` files. Cite them in code, tests and commits.
- To change a decision, add a new row in section 13 and mark the old one "Replaced by". Do not delete rows.

## 1. Product

Occupation Insights reads an English CV and recommends matching O\*NET occupations. Each recommendation shows the CV statements and O\*NET records behind it.

- Personal, non-commercial project by one engineer, for a global audience.
- **Task-first:** occupations are recommended for the O\*NET tasks the CV shows, not for keywords or job titles.
- **Principles:** show evidence for everything; be honest about uncertainty; invent nothing; never store CVs; advise, do not judge.
- **Out of scope:** employer use or candidate screening, job listings, salary forecasts, naming courses, non-English CVs, payments, user accounts.
- **Later phases:** Phase 2 is a career-move recommender. Phase 3 is a career knowledge graph and assistant. Do not build for them now.

## 2. Features (Phase 1)

| ID | Feature | Priority | Key behaviour |
|---|---|---|---|
| F-101 | CV submission | Must | PDF, DOCX, TXT or pasted text. Limits in section 8. Clear message for each failure. |
| F-102 | Work statement review | Must | User sees, edits, removes, adds and relabels statements before matching. Original wording is kept. |
| F-103 | Ranked results | Must | Up to 5 occupations, highest Fit score first, each with its Fit score S (0 to 100), C with "X of N Core tasks", P, Job Zone and a template-based reason line. No High, Medium or Low band. |
| F-104 | Match evidence | Must | Every assignment with statement, task, importance, path and m; unmatched Core tasks; unscored evidence; calculation view. |
| F-105 | Technology gap | Must | In Demand and Hot Technology items, mentioned or not mentioned. Never affects scores. |
| F-106 | Skills gap | Should | Three lists: directly evidenced, associated, not evidenced. Never affects scores. |
| F-107 | Unmatched statements and tips | Should | No match, weak only, unverified. General tips only; never writes statements for the user. |
| F-108 | Export | Could | PDF or Markdown. No copy kept. |
| F-109 | Notices and attribution | Must | MSG-11 with every Fit score; O\*NET attribution and release on every page. |
| F-110 | Feedback | Should | Helpful or Not helpful. Stores only rating, occupation code, rank and date. |

**Flow:** submit → extract statements → user review → match → assign and score → gap analyses → results → export or rate.

**Session states:** Empty, Extracting, Review, Matching, Results, No strong match, Ended. Errors and cancel return to the previous usable state and keep confirmed statements.

## 3. Work statements

| ID | Rule |
|---|---|
| RL-01 | One statement is one action on one object. A list of tools for one action stays together. |
| RL-02 | Use only facts in the CV. The original wording must be found in the CV text. |
| RL-03 | Assign one evidence type, using the first row below that fits. If unclear, use Unverified. |
| RL-04 | Split sentences that mix leading and doing. "Led a team of 4 and built the API" gives one Supervisory and one Performed statement. |
| RL-05 | **Eligible** = confirmed and Performed, Assisted or Supervisory. Unverified statements are never scored. |
| RL-06 | Merge identical statements within the same job. |

| Evidence type (check in this order) | Meaning | q |
|---|---|---|
| Unverified responsibility | A duty with no stated action: "Responsible for QA" | Excluded |
| Supervisory | Led, managed, assigned or oversaw others' work | 0.80 |
| Assisted | Helped or contributed to someone else's work | 0.70 |
| Performed | Did the work | 1.00 |

The weights are product policy, not validated measurements. A language model never sets a weight.

Each statement has: number, text, original wording, job or role, action, object, activity, technology, context, evidence type, and origin (From CV, Edited by you, Added by you).

## 4. Matching

| ID | Rule |
|---|---|
| RL-07 | A **supervisory task** meets both conditions: (a) its text describes supervising, directing or assigning others' work, and (b) at least one of its DWAs is under GWA 4.A.4.b.1, 4.A.4.b.2 or 4.A.4.b.4. Flags are prepared once per release and checked by a person. |
| RL-08 | Supervisory statements can match supervisory tasks only. Performed and Assisted statements can match any task. |
| RL-09 | Two paths: Direct (statement → task) and Transferable (statement → DWA → task). Use the task's best DWA. Keep the stronger path; if equal, Direct. Never add the paths together. |
| RL-10 | Verified: m ≥ T_VERIFIED. Weak: T_WEAK ≤ m < T_VERIFIED. No match: below T_WEAK. Only Verified matches are scored. |
| RL-11 | m is calibrated to 0–1 and rounded to two decimals **before** status, assignment and scoring. |

```
m = max(DirectScore, α × DWAScore)     α < 1
```

- Both scores are calibrated to the same scale before α is applied. Raw BM25 or cosine values are never used as m and never shown.
- Condition (b) of RL-07 alone is not enough: Software Developers task 21669 (software testing) meets it but is technical work.
- **Score every eligible statement against every allowed task of each ranked occupation** (SR-MAT-01). Never use a top-10 cut-off to decide "No match" (SR-MAT-02).
- If occupations are shortlisted for speed, the shortlist must contain the full method's top 10 for at least 99% of evaluation CVs.

## 5. Assignment (separately for each occupation)

| ID | Rule |
|---|---|
| RL-12 | **Pass 1:** choose the one-to-one set of Verified matches to rated Core tasks with the highest total of w × q × m. |
| RL-13 | **Pass 2:** match leftover statements to Supplemental and unrated tasks, highest total of q × m. Shown as additional evidence, never scored. |
| RL-14 | Find the true maximum (maximum-weight bipartite matching), not a greedy choice. |
| RL-15 | Ties: compare sets by ascending Task ID; at the first difference choose the lower statement number; no statement counts as last. |
| RL-16 | X = number of Pass 1 assignments. N = number of rated Core tasks. |
| RL-17 | A statement supports at most one Core task per occupation. It can support several occupations. |

## 6. Scoring

```
C = Σ(w × q × m) over Pass 1 assignments / Σw over all rated Core tasks
P = Σ(q × m) over Pass 1 assignments     / Σq over statements counted in P
F = 100 × 2PC / (P + C)                    F = 0 when P + C = 0
S = min(100, 100 × F / F_REF)              S is the Fit score shown to the user
```

- **C, Task Coverage:** how much of the occupation's core work the CV shows.
- **P, Evidence Alignment:** how much of the person's evidence belongs to this occupation. P = 0 if Σq is 0.
- **F, Raw Fit:** the harmonic mean of C and P. Internal: it decides the order. Its 100 means every Core task proven and every statement relevant, which almost no CV reaches.
- **S, Fit score:** F placed on a 0 to 100 scale that people can read. 100 means "as strong as a very good CV for its own occupation". Users see S, not F, except in the calculation view.
- **F_REF, reference Raw Fit:** one number for all occupations and all users, so S never changes the order. See "Fit score scale" below.
- **w** is O\*NET importance (IM). Never combine it with relevance (RT) or frequency (FT).

**Statements counted in P (FRD RL-18a, from DEC-01 and DEC-02).** Start with all eligible statements, then leave out, for this occupation:

1. Supervisory statements, if the occupation has no supervisory Core task.
2. Statements not assigned in Pass 1 that have a Verified match to one of its rated Core tasks. That task is already taken, so this is repeated experience.

All other eligible statements stay in, including those that match nothing or only Supplemental tasks. Σq therefore differs between occupations.

| ID | Rule |
|---|---|
| RL-19 | Do not round during calculation. Show S as a whole number, half up. The calculation view shows C and P to three decimals, F to one decimal, and F_REF. |
| RL-20 | Removed by DEC-19 (bands). |
| RL-21 | Removed by DEC-19 (bands). |
| RL-22 | Order: unrounded F, then C, then O\*NET-SOC code. Never order by S, because S is capped at 100. |
| RL-23 | List an occupation only if F ≥ F_SHOW and X ≥ X_MIN. Show the first MAX_RESULTS. Show fewer if fewer qualify, and "No strong match" (MSG-09) if none do. Never fill the list. |
| RL-24 | Score all 910 occupations that have a rated Core task. The others are "not scored", never 0. |

### Fit score scale (DEC-20, DEC-21)

**Stage 1, fixed reference (use now).** F_REF is the Raw Fit that a very good CV gets for its own occupation.

1. On the Dataset B calibration split, calculate F for each CV with its real occupation.
2. Set F_REF to the 90th percentile of those values. The percentile is a starting proposal, not a validated choice.
3. Freeze F_REF in the scoring version. Calculate it again whenever the matcher, α, the q weights or the formulas change, because F changes with them.
4. Until F_REF is set, show F and call it "provisional raw score". Do not present it as S.

Example only, with an invented F_REF of 70: F 45.7 → S 65; F 80 → S 100.

**Stage 2, learned from human ratings (later).** Replace the fixed reference with a curve fitted to people's ratings of CV and occupation pairs.

- The curve must never fall as F rises, so the order stays the same and the score stays explainable.
- Ratings come from Dataset B labelling. F-110 feedback cannot be used: it does not store the score and covers only the occupations shown.
- Change to stage 2 only if it predicts held-out ratings better than stage 1 under DEC-14, and the raters agree well enough (DEC-15). The number of ratings needed is open (SQ-4).

**Not allowed:** dividing by the user's own top score, or showing a percentile. Both give someone a score near 100 even when nothing fits.

**Limit:** the scale only changes how the number reads. It cannot correct a wrong order; that needs better matching.

### Worked example (use as the first scoring test)

Software Developers, 15-1252.00. Task data is real; statements, scores and α = 0.85 are invented. There are 10 eligible statements: 8 Performed, 1 Assisted, 1 Supervisory.

| Task | w | q | m | w × q × m | q × m |
|---|---|---|---|---|---|
| 21667 | 3.56 | 1.00 | 0.82 | 2.9192 | 0.820 |
| 21670 | 3.74 | 1.00 | 0.88 | 3.2912 | 0.880 |
| 21676 | 3.59 | 1.00 | 0.61 | 2.1899 | 0.610 |
| 21669 | 3.90 | 1.00 | 0.79 | 3.0810 | 0.790 |
| 21662 | 4.08 | 1.00 | 0.84 | 3.4272 | 0.840 |
| 21664 | 3.75 | 0.70 | 0.68 | 1.7850 | 0.476 |
| **Sum** | | | | **16.6935** | **4.416** |

- Task 21664 used the DWA path: max(0.52, 0.85 × 0.80) = 0.68.
- Σw = 40.13. X = 6, N = 11.
- The Supervisory statement is left out of P, because Software Developers has no supervisory Core task. The other three unassigned statements have no Verified Core match, so they stay in. Σq = 8 × 1.00 + 0.70 = 8.70.
- **C = 0.416, P = 0.508, F = 45.7.** S needs F_REF; with the invented F_REF of 70 it would be 65.
- The FRD v0.2 and the prototype give the same result.

## 7. Gap analyses

| ID | Rule |
|---|---|
| RL-25 | A technology is "mentioned" if it is in a confirmed statement or elsewhere in the CV, such as a skills section. Mentions only in a removed statement do not count. |
| RL-26 | Match whole names or approved alternative names (JS → JavaScript). Short or ordinary words (C, R, Go, Swift) need exact case and a technical context. |
| RL-27 | Show only skills with importance ≥ SKILL_MIN_IM for the occupation. |
| RL-28 | Directly evidenced: a statement names the skill or an approved phrase. Otherwise associated: reached from a Pass 1 task by Task → DWA → IWA → GWA → Skill. Otherwise not evidenced. |

- Sort technologies In Demand first, then Hot Technology, then by name. Show "Flags reflect U.S. employer demand".
- Labels: "Associated with your work, not proven" and "Not evidenced in your CV". Never say "you lack this skill".

## 8. Parameters

| Parameter | Value | Status |
|---|---|---|
| MAX_FILE_SIZE / MAX_PAGES / MAX_PASTE_CHARS | 5 MB / 10 / 20,000 | Decided |
| MIN_TEXT_CHARS | 200 | Decided |
| MAX_STATEMENTS | 60 | Decided |
| SESSION_TIMEOUT | 30 minutes | Decided |
| MAX_RESULTS | 5 | Decided (DEC-22) |
| TECH_INITIAL | 15 | Decided |
| SKILL_MIN_IM | 3.00 | Decided |
| RATE_LIMIT | 5 analyses per visitor per hour | Decided |
| q weights | 1.00 / 0.70 / 0.80 | Decided, initial; test each at ±0.10 |
| α, T_VERIFIED, T_WEAK | Not set | Calibrate on Dataset A |
| F_REF | Not set | Set on Dataset B by the steps in section 6 |
| F_SHOW (lowest Raw Fit that is listed) | Not set | Calibrate on Dataset B |
| X_MIN (fewest matched Core tasks to be listed) | Not set, at least 1 | Calibrate on Dataset B |

**Do not invent the missing values.** The prototype's figures (α 0.85, F_REF 70, F_SHOW 10, X_MIN 2) are placeholders. An earlier X_MIN of 5 was for the removed High band and must not be carried over.

All parameters, calibration files and maintained lists form one **scoring version**, kept in versioned files, never fixed in code, and shown with results.

## 9. O\*NET 31.0 data

Location: `data/raw/onet_31.0` (Excel files). `data/` is in `.gitignore`, so a fresh clone does not contain it. Never edit the raw files.

| File | Rows | Use |
|---|---|---|
| Occupation Data | 1,016 | Code, title, description |
| Task Statements | 18,838 | 14,071 Core, 4,349 Supplemental, 418 with no type or ratings |
| Task Ratings | 165,780 | Only the 18,420 rows with Scale ID = IM are used in scoring |
| Tasks to DWAs | 24,087 | Every task has 1 to 5 DWAs. The name column is `DWA Element Name`. |
| GWAs to IWAs to DWAs | 2,087 | 41 GWAs, 332 IWAs, 2,087 DWAs |
| Essential Skills / Transferable Skills | 18,200 / 45,500 | 10 and 25 skills, for 910 occupations |
| Essential / Transferable Skills to Work Activities | 110 / 122 | Skill-to-GWA links |
| Level Scale Anchors | 483 | Examples of skill levels |
| Content Model Reference | 3,006 | Skill descriptions |
| Software Skills | 31,821 | 11,571 Hot Technology rows, 2,425 In Demand rows |
| Job Zones | 923 | Job Zone |

**Facts that affect code:**

- Use Task ID as the key. Task text repeats: 17,579 different texts for 18,838 tasks.
- Core tasks per occupation: 1 to 36, mean 15.5. There are 21 occupations with fewer than 5.
- 93 occupations have titles only. 13 more have tasks but no Core tasks. Neither group can be ranked.
- There is no direct task-to-skill link, so associated skills are coarse.
- Science, Operations Analysis and Installation have no GWA link, so they can never be "associated".
- 1,641 tasks meet RL-07 condition (b). By a keyword estimate, about 630 of the 910 rankable occupations have no supervisory Core task.
- 51 IM ratings are marked "Recommend Suppress", all for Supplemental tasks, so scores are not affected.
- Show skill rows marked "Recommend Suppress" as "low precision". Hide skill levels marked "Not Relevant".

**Maintained lists** (in the repository, outside `data/`, reviewed and versioned): supervisory task flags, technology alternative names, skill phrases.

**Attribution:** "This product includes information from O\*NET 31.0 Database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 license." Confirm the wording before release.

## 10. Model and evaluation

**Build order:** BM25 → Dataset A → measure → sentence embeddings → cross-encoder → calibrate and freeze. Skip any step that is not justified.

- Adopt a more complex technique only if it improves the target metric on validation data and the 95% bootstrap interval of the improvement is above zero (resampled by candidate). Record its speed and cost too.
- Extraction starts rule-based. A language model is allowed for extraction only, and only if measurably better.
- From confirmed statements to final order, everything is deterministic and uses no language model.

| | Dataset A: statement to task | Dataset B: CV to occupation |
|---|---|---|
| Size | About 200 labelled pairs to start | At least 50 CVs for release; start with 30 |
| Labels | Relevant or not, plus evidence type | Real occupation, all relevant occupations, and a suitability rating per pair (for stage 2) |
| Measures | Recall@10, task match precision, calibration | Top-5 accuracy, Precision@K, NDCG@K |
| Sets | α, T_VERIFIED, T_WEAK | F_REF, F_SHOW and X_MIN; check of DEC-01 and DEC-02 |

**Rules for the data:**

- Collect pairs from several methods: BM25, an embedding model and random tasks of the true occupation. Mix them and hide the source from the labeller.
- Write labelling guidelines first. A second person labels at least 20%. If Cohen's kappa is below 0.60, revise the guidelines and relabel.
- Split by candidate into calibration, validation and test. Use the test set once per release.
- Real CVs need written consent, have personal details removed, are used only in the test set and never enter the public repository. Never collect CVs from the web without consent.
- Any CV used to debug or tune the method can no longer be in the test set.
- Measure extraction separately: statements found, statements wrongly created, correct evidence types.
- One command runs the evaluation and writes a dated report with versions, sizes, metrics, 95% intervals and the worst errors by cause.

**Release targets:** top-5 accuracy ≥ 70%, task match precision ≥ 80%, grounding 100%. Set the Recall@10, Precision@K and NDCG@K targets after the baseline.

## 11. Quality requirements

| ID | Requirement |
|---|---|
| NFR-01 | Results ≤ 30 s and extraction ≤ 20 s at the 95th percentile, for a two-page CV, with 3 analyses at once. |
| NFR-02 | Same confirmed statements, O\*NET release and scoring version → same result. Model versions are fixed. |
| NFR-03 | CV content exists only in memory. Never in disk files, logs, databases, queues, error reports or analytics. Test with marker words. |
| NFR-04 | Name, gender, age and nationality never affect results. Test with altered copies. |
| NFR-05 | Every ID shown exists in the loaded O\*NET data. Check before display. |
| NFR-06 | Track cost per analysis. At the monthly cap, pause new analyses (MSG-13). |
| NFR-07 | Apply RATE_LIMIT (MSG-14). Keep visitor addresses in memory only, for one hour. |
| NFR-08, 09 | WCAG 2.2 AA. Current Chrome, Edge, Firefox and Safari, from 360 px wide. |
| NFR-10 | Availability is best effort. A gap-analysis failure must not block results. A scoring failure must never give partial scores. |
| NFR-11 | The O\*NET release is a setting. A new release needs new checks, flags and evaluation. |
| NFR-12 | HTTPS; safe file parsing with limits; escape CV text in output; no secrets in the repository; treat instructions inside a CV as plain text. |
| NFR-13 | Displayed scores can be recomputed from displayed values. |

**Code structure requirements:** scoring must run without a web interface, network or model. The matching model must be replaceable without changing assignment or scoring. If an external provider is used, remove personal details first and confirm it neither keeps nor trains on the text.

## 12. User messages and tests

**MSG-11, exact text, shown with every Fit score:**

> Occupation Fit represents alignment between documented candidate experience and O*NET occupational requirements. It is not a probability of employment, a guarantee of job suitability, or a validated measure of individual proficiency.

**MSG-12, before submission:** "Your CV is processed in memory and never stored. Results are based on U.S. occupational data and are guidance, not a hiring judgement."

Other messages say what happened and what to do next:

| ID | When |
|---|---|
| MSG-01 to 04 | File over a limit; unsupported type; cannot open; no readable text |
| MSG-05, 06 | Not English; no work experience found |
| MSG-07, 08 | No eligible statement; too many statements |
| MSG-09 | No strong match. It is about detail in the CV, not the person's ability. |
| MSG-10 | Processing failed; statements are kept |
| MSG-13 to 15 | Service paused at cost cap; visitor limit reached; session ended |

**Key acceptance tests:**

| ID | Test |
|---|---|
| AT-01 | The worked example gives X 6, N 11, C 0.416, P 0.508, F 45.7. |
| AT-02 | The same statements matched twice give identical results. |
| AT-03 | A matches tasks 1 (0.90) and 2 (0.85); B matches only task 1 (0.80); equal w and q. Result: A→2, B→1, total 1.65. |
| AT-04 | A statement that reaches a task by both paths gives one assignment. |
| AT-05 | "Supervised testers" never matches task 21669. |
| AT-06 | Only Unverified statements: matching is disabled. |
| AT-07 | A statement that matches only a Supplemental task leaves X and C unchanged. |
| AT-08 | An occupation with F above F_SHOW and X one below X_MIN is not listed. |
| AT-09 | CVs that differ only in personal details give identical results. |
| AT-10 | "Go to market strategy" does not count as Go. |
| AT-11 | Python only in the skills section counts as mentioned and changes no score. |
| AT-12 | Nothing reaches both F_SHOW and X_MIN: MSG-09 and no list. |
| AT-13 | After a timeout, no CV data can be opened. |
| AT-14 | Adding a Supervisory statement does not change F for an occupation with no supervisory Core task (DEC-01). |
| AT-15 | Adding a statement that loses its only Verified Core task to a stronger one does not change F (DEC-02). |
| AT-16 | With a test F_REF of 70, F 45.7 gives S 65 and F 80 gives S 100. |
| AT-17 | Two occupations with F 75 and F 80 both show S 100, and the one with F 80 comes first. |
| AT-18 | Changing F_REF changes S but never the order or which occupations are listed. |
| AT-19 | If only two occupations qualify, exactly two are listed. |

## 13. Decision log

| ID | Date | Decision | Why |
|---|---|---|---|
| DEC-01 | 2026-12-15 | Leave Supervisory statements out of P for occupations with no supervisory Core task (FQ-1). | Otherwise leading people lowers Fit for a technical role. Compare with the old rule on Dataset B. |
| DEC-02 | 2026-12-15 | Leave repeated experience out of P (FQ-2; exact rule in section 6). | Otherwise doing similar work in a second job lowers Fit. Compare with the old rule on Dataset B. |
| DEC-03 | 2026-12-15 | **Replaced by DEC-19 and DEC-22.** Occupations with fewer than X_MIN Core tasks cannot be High in v1 (FQ-3). | Too little evidence for a strong claim. Review after calibration. |
| DEC-04 | 2026-12-15 | Performed and Assisted statements may match supervisory tasks in v1 (FQ-4). | Simple. Check such cases when labelling Dataset A. |
| DEC-05 | 2026-12-15 | Pass 1 maximises w × q × m (FD-1). | Gives each occupation its highest possible C. |
| DEC-06 | 2026-12-15 | Round m to two decimals before use (FD-2). | Users can recompute the scores exactly. |
| DEC-07 | 2026-12-15 | Show m only in the detail view; weak matches show no number (FD-3). | Avoids false precision. |
| DEC-08 | 2026-12-15 | Show Verified matches that were not assigned as "Relevant, but not counted" (FD-4). | Otherwise they look like missed matches. |
| DEC-09 | 2026-12-15 | Look for technologies in the whole CV, not only in statements (FD-5). | Many CVs list tools in a skills section. |
| DEC-10 | 2026-12-15 | Require at least one eligible statement (FD-6). | Unverified statements cannot give a score. |
| DEC-11 | 2026-12-15 | Show skills from importance 3.00 (FD-7), and use the other proposed limits in section 8 (FD-8). | 3 is "Important" on the O\*NET scale; the limits are cheap to change. |
| DEC-12 | 2026-12-15 | Start with rule-based extraction (SD-1). | Baseline first; no CV text sent out without a proven benefit. |
| DEC-13 | 2026-12-15 | Extraction ≤ 20 s; support 3 analyses at once (SD-2); 5 analyses per hour (SD-3). | Enough for a beta of 10 to 20 users. |
| DEC-14 | 2026-12-15 | Added complexity needs an improvement with its 95% interval above zero (SD-4). | Small datasets are noisy. |
| DEC-15 | 2026-12-15 | Kappa below 0.60 means revise the guidelines (SD-5). | If people disagree, a model cannot be judged fairly. |
| DEC-16 | 2026-12-15 | Use at least 50 CVs for release, with real CVs in the test set only. | Satisfies the BRD, PRD and SRD, which differed. |
| DEC-17 | 2026-12-15 | Match to tasks first, with DWAs as a second path. | DWA-only evidence did not show why an occupation was recommended. |
| DEC-19 | 2026-12-16 | Remove the High, Medium and Low bands. Show only the Fit score. | "High" beside 48 confused the first reader, and the cut-offs had no data behind them. |
| DEC-20 | 2026-12-16 | Show S, a 0 to 100 Fit score against one fixed reference F_REF. Order by Raw Fit F. | Raw Fit's 100 is almost unreachable, so good matches looked weak. One reference for everyone keeps the order and gives 100 a clear meaning. |
| DEC-21 | 2026-12-16 | Later, replace the fixed reference with a curve learned from human ratings, once there are enough. | It ties the number to people's judgement, but needs many rated pairs. |
| DEC-22 | 2026-12-16 | Score all rankable occupations and list up to 5 that pass F_SHOW and X_MIN. Replaces PD-2 (up to 10). | Users need a few good suggestions, not a filled list. |
| DEC-23 | 2026-12-16 | "Recommended" means closest to work already shown in the CV. Next-step jobs stay in Phase 2, as a separate list. | Mixing both meanings in one score would make it hard to explain. |
| DEC-18 | 2026-12-11 | Global English-speaking audience, English CVs only, non-commercial, CVs never stored, monthly cost cap (OQ-1 to OQ-5). | Keeps scope, privacy burden and cost small. |

**PRD defaults in use:** review before matching (PD-1), up to 5 results (PD-2), show S with X/N and notice, no bands (PD-3), no accounts (PD-4), file limits (PD-5), minimal feedback data (PD-6), command line or notebook for R0 (PD-7), q weights (PD-8), tie-break order (PD-9), fixed-reference Fit score (PD-10), recommended means closest to past work (PD-11).

## 14. Differences from other files

None known. On 2026-12-18 the PRD (v0.3), FRD (v0.2), SRD (v0.2), the prototype and the CV calculation page were updated to the decisions above. The BRD (v0.3) needed no change. If a difference appears, record it here.

## 15. Open questions

| ID | Question | Needed by |
|---|---|---|
| PQ-1 | What is the monthly cost cap? | R1 |
| SQ-1 | Who is the second labeller? | Before labelling Dataset A |
| SQ-2 | How is session data kept only in memory if several server processes run? | Software design |
| SQ-4 | What rating scale do labellers use, and how many rated pairs are enough to try stage 2? | Before labelling Dataset B |
| SQ-3 | Architecture, libraries, models, hosting and rating storage | Software design |
