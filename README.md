![Agent Evaluation Assignment Banner](assets/banner.png)
# Agent Evaluation Assignment: Evaluation-Driven Development with Lateral Thinking and the Four Causes

A theoretical, paper-based exercise: design the full evaluation approach for an LLM agent **without writing code**.

## Based on
Xia, B., Lu, Q., Zhu, L., Xing, Z., Zhao, D., Zhang, H.
*Evaluation-Driven Development of LLM Agents: A Process Model and Reference Architecture.* arXiv:2411.13768.
https://arxiv.org/abs/2411.13768

The 4-step process model (plan, test cases, offline/online evaluation, analyze and improve) is the backbone. Everything marked **[Extension]** is my own addition, not from the paper.

## The three layers

| Layer | Role | Plugs into |
|---|---|---|
| EDD (the paper) | Structure: lifecycle, feedback loops, architecture | Whole assignment |
| **[Extension]** Lateral Thinking | Generation: what haven't we thought to test? | Step 2 (test cases), Step 4 (fix options) |
| **[Extension]** Aristotle's Four Causes | Diagnosis: why did it fail, where does the fix belong? | Step 3 (tagging failures), Step 4 (root cause) |

Loop: lateral thinking generates unusual cases -> some fail -> Four Causes classify the failure and point to the fix -> the fix becomes a new test case.

## Scenario
Fill in `01-evaluation-plan.md`. Use a **fictional** agent and **fictional** data only.

## Contents

| File | Paper step |
|---|---|
| `01-evaluation-plan.md` | Step 1: Define evaluation plan |
| `02-test-cases.md` | Step 2: Develop test cases |
| `03-metrics-evaluators.md` | Step 3: Offline and online evaluation |
| `04-feedback-loops.md` | Step 4: Analyze and improve |
| `05-critique.md` | Reflection on the paper's limits |
| `extensions/lateral-test-generation.md` | Extension A |
| `extensions/four-causes-diagnosis.md` | Extension B |
| `extensions/combined-reflection.md` | Extension C |

## Suggested order
1 -> 2 -> 3 -> 4 -> Extension A -> Extension B -> Extension C -> 5

## Self-assessment (score 1-5)
- [ ] Goals are testable
- [ ] Risk prioritization justifies test coverage
- [ ] Criteria are rubric-based, not just pass/fail
- [ ] Intermediate steps are evaluated, not only outcomes
- [ ] Clear human-escalation rule
- [ ] Loop ends with a new test case
- [ ] Critique is honest

## Key findings
_Fill in after completing the assignment (3-5 bullets)._

## Limitations
_This is a theoretical exercise on a fictional agent. No empirical validation was performed._

## License
Choose one (e.g. CC BY 4.0 for the write-up).
