# AI PRD Template

A PRD template for features where the core logic is a model, not deterministic code. Sections marked 🤖 are the ones that don't exist in a classic PRD — they're also the ones that get you caught unprepared in launch review if you skip them.

Delete the guidance notes (in *italics*) as you fill it in.

---

# [Feature name]

**Author:** · **Status:** Draft / In review / Approved · **Last updated:**
**Eng lead:** · **Design:** · **Data/ML:**

## 1. Problem

*What user problem are we solving, for whom, and what's the evidence? Same rigor as any PRD. If the honest answer is "we want to say we have AI," stop here and save everyone a quarter.*

## 2. Why AI (and why now) 🤖

*Justify the approach, not just the problem. What does a model do here that rules/heuristics/UX can't? What's the fallback if the model underperforms — and is the fallback maybe just… the product?*

## 3. Solution overview

*User experience first: entry point, what the user sees, how they correct or override the AI. Include the interaction contract: is output a draft the user approves, or an action taken automatically? (This one choice drives most of your risk profile.)*

## 4. Model behavior spec 🤖

*The heart of an AI PRD. For the model's job, define:*

- **Inputs:** what the model receives (user input, retrieved context, history)
- **Expected behavior:** what a great output looks like — with 3–5 worked examples, including one hard case
- **Boundaries:** what it must never do (invent policy, give medical/legal advice, mention internal systems, …)
- **Out-of-scope behavior:** what it does when asked for something it shouldn't do (refuse how? escalate where?)
- **Uncertainty behavior:** what it does when it doesn't know (say so? ask a clarifying question? fall back to search?)

## 5. Quality bar & evals 🤖

*Link the full [eval plan](eval-plan-template.md). Summarize here:*

- **Eval set:** N cases, covering happy path / edge / adversarial
- **Metrics & launch bar:** e.g. task success ≥ X%, unacceptable-failure rate ≤ Y%, format validity ≥ Z%
- **Grading method:** exact match / rubric / model-graded (spot-checked by humans)
- **Regression policy:** evals run on every prompt or model change; a drop below bar blocks the change

## 6. Failure modes & mitigations 🤖

*AI features fail differently: confidently, plausibly, and at scale. Enumerate:*

| Failure | User impact | Severity | Mitigation |
|---|---|---|---|
| Hallucinated facts | User acts on wrong info | High | Ground in retrieved docs; cite sources; escape hatch |
| Off-brand / unsafe tone | Trust damage | Med | Constraint block + adversarial evals |
| Prompt injection via user content | Data leak / policy bypass | High | Delimit untrusted input; output filtering |
| Model unavailable / slow | Feature down | Med | Timeout → graceful fallback UX |

## 7. Data & privacy 🤖

*What user data reaches the model? Under what agreement (zero-retention? training opt-out?)? What's retrieved into context and could it cross permission boundaries? Loop in legal/security here, not at launch review.*

## 8. Cost & latency budget 🤖

*Cost per user action at projected volume (with caching), and the latency budget for the UX. Name the model tier per pipeline step and what triggers a downgrade/upgrade decision.*

## 9. Rollout & learning plan

*Staged rollout with eval gates: internal dogfood → beta cohort → GA. What signals move you between stages? How does production feedback flow back into the eval set? Who reviews flagged outputs, at what cadence?*

## 10. Success metrics

*Business/user metrics (adoption, task completion, retention, deflection) — separate from model quality metrics in §5. An AI feature can score 95% on evals and still solve a problem nobody has.*

## 11. Non-goals

*What this feature deliberately does not do in v1. For AI features this section carries double weight: every capability you leave open is behavior you have to eval, secure, and support.*

## 12. Open questions

| Question | Owner | Needed by |
|---|---|---|
