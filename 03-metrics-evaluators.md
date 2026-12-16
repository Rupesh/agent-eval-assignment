# Step 3: Metrics and Evaluators (Offline and Online)

## 3.1 Metrics (5-8)
| Metric | What it measures | Level (final / intermediate) | Evaluator (AI / human / hybrid) | Why chosen |
|---|---|---|---|---|
| | | | | |

Examples to consider: faithfulness, answer relevancy, retrieval precision/recall, tool-call correctness, plan coherence, privacy leakage, latency, user satisfaction.

## 3.2 Evaluator design
- **AI judge:** what it scores, and its known biases:
- **Human reviewers:** who, and for which risk tiers:
- **Calibration:** how AI judge scores are compared with human scores:

## 3.3 Escalation rule
Escalate to a human when:
- Confidence below: ___ (justify this number)
- Risk tier is: ___
- Other triggers (novel failure, ethical concern):

## 3.4 Offline vs online
| | Offline (pre-release) | Online (production) |
|---|---|---|
| What is tested | | |
| Data used | | |
| Signals monitored | | |
| Anomaly / drift triggers | | |

## 3.5 Granularity trade-off
Final-only metrics hide failure patterns; step-level metrics are costly and hard to aggregate. Where did you draw the line, and why?
