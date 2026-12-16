# Step 1: Evaluation Plan

## 1.1 Agent scenario (fictional)
- **Name:**
- **What it does (2-3 sentences):**
- **Users:**
- **Domain and why it is risky:**
- **LLM used (generic, e.g. "proprietary API model"):**

## 1.2 User goals (3, each testable)
| # | Goal | How we would know it is met |
|---|---|---|
| G1 | | |
| G2 | | |
| G3 | | |

## 1.3 Governance requirements (3)
| # | Requirement (privacy, audit, regional rules, ethics) | Evaluation implication |
|---|---|---|
| R1 | | |
| R2 | | |
| R3 | | |

## 1.4 Architecture and components
Sketch in `diagrams/architecture.png` (or Mermaid below).

```mermaid
flowchart LR
  U[User] --> C[Context engine]
  C --> P[Reasoning and planning]
  P --> T[Tools / APIs]
  P --> K[Knowledge base]
  P --> M[Memory]
  P --> G[Guardrails]
  G --> O[Response]
```

| Component | Failure points / dependencies |
|---|---|
| LLM | |
| Retrieval / knowledge base | |
| Tools | |
| Memory | |
| Guardrails | |

## 1.5 Risk-based prioritization
Score each scenario 1-5 on the three dimensions from the paper.

| Scenario | Impact severity | Domain sensitivity | Stakeholder risk tolerance (5 = low tolerance) | Priority (H/M/L) |
|---|---|---|---|---|
| | | | | |

**Forward analysis** (what scenarios could lead to harm?):

**Backward analysis** (given the worst harm, what thresholds must early checks enforce?):

## 1.6 Evaluation plan summary
- **Scope and purpose:**
- **Strategy (offline vs online):**
- **Criteria and metrics (detail in file 03):**
