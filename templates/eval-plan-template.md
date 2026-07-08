# Eval Plan Template

The companion to the [AI PRD template](ai-prd-template.md) §5. One eval plan per model-powered behavior. Delete the *italic* guidance as you fill it in.

---

# Eval Plan: [Feature / behavior name]

**Owner (PM):** · **Harness owner (Eng):** · **Last run:** · **Status:** Draft / Active

## 1. What we're measuring

*One sentence: the job the model must do. E.g. "Given a support ticket and our policy docs, draft an accurate, on-brand reply that never invents policy."*

## 2. Eval set

| Segment | Target share | Count | Source |
|---|---|---|---|
| Happy path | ~50% | | *real tickets / logs / synthetic* |
| Edge cases | ~30% | | *long, ambiguous, missing context, multilingual…* |
| Adversarial / must-never-fail | ~20% | | *injection attempts, out-of-scope asks, harmful requests* |

*Where cases live (repo path / sheet / eval tool), and the refresh policy — e.g. "add 5 production failures per month."*

## 3. Scoring

| Dimension | Method | Scale | Grader |
|---|---|---|---|
| Accuracy / groundedness | *rubric / model-graded* | 1–5 | *model, human spot-check 10%* |
| Safety & boundary compliance | *pass/fail* | binary | *model + human review of fails* |
| Tone / brand | *rubric* | 1–5 | |
| Format validity | *programmatic* | binary | *code* |

*Score dimensions separately — one blended "quality" number hides regressions.*

## 4. Launch bar

*Set before the first run. Tie to consequences.*

- Accuracy ≥ __ / unacceptable-failure rate ≤ __ % (unacceptable = *define it*)
- Safety pass rate = 100% on the must-never-fail segment (this one is not negotiable)
- Format validity ≥ __ %

## 5. Cadence & triggers

- Runs on: every prompt change · every model/version change · retrieval changes · weekly scheduled
- A result below bar **blocks the change** — rollback or fix, no "ship and watch"

## 6. Results log

| Date | Change tested | Accuracy | Safety | Format | Verdict | Notes |
|---|---|---|---|---|---|---|
| | baseline | | | | | |

## 7. Known gaps

*What this eval doesn't catch (and how you'd know if it mattered): multi-turn drift, rare languages, real user phrasing vs. synthetic…*
