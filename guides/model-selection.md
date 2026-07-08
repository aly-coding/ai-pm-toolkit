# Choosing a Model: A Decision Framework

Model names and prices change every quarter; this framework doesn't. It's written to survive the next model release — check current pricing and benchmarks at the provider's docs, then run this process.

## Step 0: You are choosing per-task, not per-company

"We're a [provider] shop" is a procurement statement, not an architecture. Real products mix tiers: a frontier model for the hard reasoning step, a small fast model for classification and routing, sometimes different models for different features. Choose per task.

## Step 1: Classify the task

| Task type | What it needs | Typical tier |
|---|---|---|
| Classification, routing, extraction | Speed, cost, consistency | Small/fast model |
| Drafting, summarization, chat | Fluency, tone control | Mid-tier |
| Multi-step reasoning, agents, code | Frontier capability, tool use | Top-tier / extended thinking |
| High-volume + high-stakes | All of the above | Frontier for hard cases, small model for the rest, with a router |

Rule of thumb: **prototype with the strongest model, then downgrade** until quality breaks — measured by your [evals](writing-evals.md), not by vibes. Starting cheap means you never learn whether the task is even possible.

## Step 2: Score the four axes

1. **Quality** — on *your* eval set. Public benchmarks tell you a model is generally capable; they say nothing about your refund-policy summarizer. Never choose on leaderboard rank alone.
2. **Latency** — interactive UX needs fast time-to-first-token; batch jobs don't care. Decide which you are before comparing numbers.
3. **Cost** — model your *real* traffic: (input tokens + output tokens) × volume. Long system prompts and retrieved context often make input tokens dominate. Prompt caching changes this math dramatically for repeated context — ask your engineers about it before declaring something unaffordable.
4. **Constraints** — context window vs. your longest realistic input, data-residency/compliance requirements, rate limits at your projected peak, and whether the model supports what the feature needs (tool use, vision, structured output).

## Step 3: Run the bake-off

1. Take your eval set (20–30 real cases — build it first, this is the prerequisite for everything).
2. Run 2–3 candidate models with the *same* prompt.
3. Score with the same rubric. Blind the graders if humans are scoring.
4. Compare quality delta against cost delta. A 3% quality gain for 10× cost is a bad trade for a drafting aid and a great trade for a medical intake tool. That judgment call is the PM's job.

## The questions to ask in the room

- "Which step in this pipeline actually needs the expensive model?"
- "What does our eval set say — not the benchmark, ours?"
- "What's the cost per *user action*, at projected volume, with caching?"
- "What happens to quality if we swap the router's misses to the big model instead of upgrading everything?"
- "How locked in are we? What's the cost of re-evaluating in 6 months when the landscape shifts?" (It will shift.)

## Anti-patterns

- **Benchmark shopping** — choosing on leaderboard rank for tasks nothing like yours
- **Premature optimization** — building on the cheapest model and concluding "AI can't do this"
- **The one-model architecture** — paying frontier prices to classify support tickets into five buckets
- **Ignoring latency until beta** — users abandon slow AI features they'd have loved at half the quality and a third the wait
- **Choosing forever** — the right answer has a shelf life of months; re-run the bake-off when the landscape moves
