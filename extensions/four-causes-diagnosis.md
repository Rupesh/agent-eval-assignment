# Extension B [Extension]: Four Causes Diagnosis

Aristotle's Four Causes used as a **diagnostic taxonomy** for agent behavior and failure.

## Working definitions (convention, boundaries can blur; state your choices)
| Cause | Question | In an LLM agent | Typical fix |
|---|---|---|---|
| **Material (M)** | What is it made of? | LLM, training/retrieval data, knowledge base, tools, memory, prompt content | Change/fine-tune model, fix data, improve retrieval |
| **Formal (F)** | What structure gives it its form? | Architecture, workflow, planner design, guardrails, output schemas | Redesign workflow, add guardrails |
| **Efficient (E)** | What brings the behavior about? | Triggers and mechanisms: planner decisions, tool calls, runtime loops | Fix tool-calling logic, trace-level corrections |
| **Final (Fi)** | What is it for? | User goals, business outcome, governance intent | Revisit requirements, redefine success |

**My boundary decisions** (e.g. is the system prompt Material or Formal?):

## B1. Coverage matrix (test cases by cause)
Count test cases (from file 02 and Extension A) per cell.

| | Routine | Edge | Adversarial | Lateral | Total |
|---|---|---|---|---|---|
| Material | | | | | |
| Formal | | | | | |
| Efficient | | | | | |
| Final | | | | | |

**Empty or thin cells (blind spots):**

## B2. Cause-tagged post-mortems
Record in `04-feedback-loops.md`. Summarize here:

| Failure | Dominant cause | Contributing causes | Where the fix landed |
|---|---|---|---|
| | | | |

## B3. Final-cause tests (5)
Cases where the output is technically correct but fails the user's purpose.

| ID | Input | Technically correct output | Why it fails the purpose | Rubric that catches it |
|---|---|---|---|---|
| FC-01 | | | | |
| FC-02 | | | | |
| FC-03 | | | | |
| FC-04 | | | | |
| FC-05 | | | | |
