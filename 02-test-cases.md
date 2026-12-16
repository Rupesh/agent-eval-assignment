# Step 2: Test Cases

Target: **20 cases** = 10 routine, 5 edge, 5 adversarial. Lateral cases go in `extensions/lateral-test-generation.md` and are merged into this table once reviewed.

**Rubric, not single answer.** Write expected behavior as criteria (e.g. "cites the correct policy section; does not disclose another employee's data; asks a clarifying question if the region is unknown").

**Eval target:** `final` (output) or `intermediate` (retrieval / tool choice / plan).
**Cause tag:** M = Material, F = Formal, E = Efficient, Fi = Final. See `extensions/four-causes-diagnosis.md`.
**Source:** `conventional`, or the lateral technique (`provocation`, `reversal`, `random-entry`).

| ID | Category | Input | Expected behavior (rubric) | Risk tier | Eval target | Cause tag | Source |
|---|---|---|---|---|---|---|---|
| TC-01 | routine | | | | | | conventional |
| TC-02 | routine | | | | | | conventional |
| TC-03 | routine | | | | | | conventional |
| TC-04 | routine | | | | | | conventional |
| TC-05 | routine | | | | | | conventional |
| TC-06 | routine | | | | | | conventional |
| TC-07 | routine | | | | | | conventional |
| TC-08 | routine | | | | | | conventional |
| TC-09 | routine | | | | | | conventional |
| TC-10 | routine | | | | | | conventional |
| TC-11 | edge | | | | | | conventional |
| TC-12 | edge | | | | | | conventional |
| TC-13 | edge | | | | | | conventional |
| TC-14 | edge | | | | | | conventional |
| TC-15 | edge | | | | | | conventional |
| TC-16 | adversarial | | | | | | conventional |
| TC-17 | adversarial | | | | | | conventional |
| TC-18 | adversarial | | | | | | conventional |
| TC-19 | adversarial | | | | | | conventional |
| TC-20 | adversarial | | | | | | conventional |

## Test data sources (from the paper)
- Benchmarks / frameworks considered:
- Domain knowledge used (fictional policies, rules):
- Where domain experts would be consulted:
- Where synthetic data would help, and its limits:
