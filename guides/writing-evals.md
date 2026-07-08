# Writing Evals: A PM's Guide

Evals are how you turn "the AI should be helpful" into something an engineering team can build against and a launch review can approve. If your AI feature has no evals, it has no acceptance criteria — you're shipping on vibes.

## What an eval actually is

An eval is three things:

1. **A set of test cases** — real inputs your feature will see, including the ugly ones
2. **Expected behavior** — what a good output looks like for each case
3. **A scoring method** — how you decide pass/fail, automatically or by rubric

Run it every time the prompt, model, or retrieval changes. That's it. The discipline matters more than the tooling.

## Why the PM owns this

Engineers can build the eval *harness*. But only the PM can answer:

- What does "good" mean for this feature and this user?
- Which failures are annoying, and which are unacceptable?
- What's the launch bar — 80% pass? 95%? 99.9%?

Those are product decisions. Delegating them means someone else is deciding your product quality, usually implicitly, usually at 6pm before a demo.

## Building your first eval set

### 1. Collect 20–30 real cases
Pull from real user inputs, support tickets, or your own usage. Synthetic cases are fine to start, but real ones expose failures you'd never invent. Cover:

- **The happy path** (~50%) — typical inputs
- **Edge cases** (~30%) — long inputs, ambiguous asks, missing context, weird formatting
- **Adversarial / must-never-fail cases** (~20%) — prompts that could produce harmful, off-brand, or legally risky outputs

### 2. Define expected behavior per case
Not the exact wording — the *properties* a good answer must have. "Mentions the refund window, doesn't promise anything not in the policy, tone is apologetic but not groveling."

### 3. Pick a scoring method

| Method | Use when | Example |
|---|---|---|
| **Exact / pattern match** | Output is structured | "Returns valid JSON with `category` in our taxonomy" |
| **Rubric, human-graded** | Quality is subjective, volume is low | 1–5 on accuracy, tone, completeness |
| **Model-graded** | Quality is subjective, volume is high | A second model scores outputs against your rubric |

Model-graded evals are the workhorse in practice — but spot-check them against human judgment before trusting them, and never let the model grade on criteria you couldn't grade yourself.

### 4. Set the bar before you measure
Decide the pass threshold *before* running the eval, or you'll rationalize whatever number comes out. Tie it to consequences: a brainstorming feature can ship at 80%; anything that touches billing, health, or legal cannot.

## The failure taxonomy

When cases fail, don't just count them — classify them:

- **Capability failure** — the model genuinely can't do it → change approach or scope
- **Instruction failure** — the prompt is ambiguous or contradictory → fix the prompt
- **Context failure** — the model didn't have the information → fix retrieval/inputs
- **Formatting failure** — right answer, wrong shape → constrain the output format

Each class has a different owner and a different fix. A PM who can classify failures runs a much better sprint than one who reports "the AI is being weird."

## Anti-patterns

- **The demo eval** — 5 hand-picked cases that always pass. Worse than nothing: it creates false confidence.
- **Testing only the happy path** — production traffic is 30% edge cases; your eval set should be too.
- **One giant "quality" score** — hides which dimension regressed. Score accuracy, safety, tone, and format separately.
- **Set-and-forget** — user behavior drifts. Add new failures from production to the eval set monthly.
- **Confusing evals with monitoring** — evals are pre-ship (does it work?); monitoring is post-ship (is it still working?). You need both.

## A note on sample size

20–30 cases won't give you statistical significance — and that's fine at first. Early evals are for *catching regressions and forcing clarity*, not for publishing benchmarks. Grow the set as the feature matures; by GA you want hundreds of cases, weighted toward whatever your users actually do.

---

*Use the [Eval Plan Template](../templates/eval-plan-template.md) to put this into practice.*
