# Learning log: Occupation Insights

**Last updated:** 2026-12-15. Decisions are in `decisions.md`; the order of work is in `roadmap.md`.

**For AI assistants:** this file lists ideas the project has used so far. It does not prove that Murad has mastered them. "My explanation" lines are written by Murad; do not fill them in. If one is empty, ask about the idea before relying on it.

## 1. Lessons from the requirements stage

These came up while the requirements were written in December 2026.

### L-01 Check the data before designing around it
- **What happened:** the first plan used a task-to-skill table. O\*NET has none; skills link only to 41 broad work activities.
- **Lesson:** open the files and count before writing a requirement.

### L-02 A rule that sounds right can fail on real records
- **What happened:** "a task is supervisory if its DWA is under a supervising activity" wrongly included software testing (task 21669).
- **Lesson:** test each rule on real examples, and look for one that breaks it.

### L-03 Two paths to the same fact are not two pieces of evidence
- **What happened:** a statement could reach a task directly and through a DWA, and so count twice.
- **Lesson:** take the stronger path and match one to one.

### L-04 Best for each is not best overall
- **What happened:** giving each statement its best task can block a better total (AT-03: 1.65 against 0.90).
- **Lesson:** this is an assignment problem. Learn maximum-weight bipartite matching.

### L-05 Similarity is not a percentage
- **What happened:** the prototype showed cosine similarity as if it were a match percentage.
- **Lesson:** a cosine of 0.70 does not mean "70% match". Calibrate on labelled data first.

### L-06 Ask what a formula punishes
- **What happened:** the first formula for P lowered the Fit of people who led others or repeated similar work.
- **Lesson:** change one input at a time and ask whether the result moves in a sensible direction.

### L-07 Searching and scoring are different jobs
- **What happened:** using the top 10 search results for scoring would mark real matches as missing.
- **Lesson:** Recall@10 compares search methods. It must not decide what gets scored.

### L-08 How you collect labels can decide the winner
- **What happened:** labelling only BM25 results would make BM25 look almost perfect.
- **Lesson:** collect candidates from several methods and hide which method found them.

### L-09 Small test sets give wide ranges
- **What happened:** with 40 CVs, a measured 70% means roughly 55% to 82%.
- **Lesson:** report intervals, and do not trust small differences.

## 2. Concepts to learn, in the order the roadmap needs them

Write two or three sentences in your own words after using each one.

| Concept | Question to answer | Roadmap step | My explanation |
|---|---|---|---|
| Harmonic mean | Why use it for F instead of the average? Try C = 0.9, P = 0.1. | R0-2 | |
| Bipartite matching | Why does a greedy choice fail in AT-03? | R0-2 | |
| Deterministic ties | Why does RL-15 matter if ties are rare? | R0-2 | |
| Tokenization | What happens to "C#", "CI/CD" and "tested" / "testing"? | R0-4 | |
| BM25 | Why does a rare word count more? Why does text length matter? | R0-4 | |
| Cohen's kappa | Why is 90% agreement sometimes poor? | R0-6 | |
| Recall@K and Precision@K | Which matters more for search, and which for what users see? | R0-7 | |
| Sentence embeddings | Which BM25 errors should they fix? Which new errors might they add? | R0-8 | |
| Bootstrap interval | Why resample by candidate and not by pair? | R0-8 | |
| Cross-encoder | Why is it more accurate and slower than comparing embeddings? | R0-9 | |
| Calibration | What should be true of all matches with m = 0.80? | R0-10 | |
| Data leakage | How could the same CV in two splits mislead you? | R0-12 | |
| NDCG@K | What does it measure that Precision@K does not? | R0-12 | |
| Prompt injection | What could a sentence hidden in a CV do to a language model? | R1 | |

## 3. Log entries

Copy this template for each working session, newest first.

```
### YYYY-MM-DD: title
- Roadmap step:
- What I tried:
- What I expected:
- What happened (numbers):
- What I learned:
- What is still unclear:
- Next:
```

### 2026-12-15: Requirements finished
- Roadmap step: before R0
- What was done: Phase 1 changed to task-first matching; FRD and SRD drafted; recommended options accepted (`decisions.md` section 13).
- What I learned: *(to be written by Murad)*
- What is still unclear: *(to be written by Murad)*
- Next: R0 step 1, load and check the O\*NET data.
