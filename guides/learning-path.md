# The AI PM Learning Path

A 12-week, project-based path from "I use ChatGPT sometimes" to "I ship AI products and can defend my decisions to an engineering team." No CS degree required. Every phase ends with an artifact you can put in a portfolio.

**The core rule: you learn by shipping, not by watching.** Courses are the seasoning, projects are the meal.

---

## Phase 1 — Use AI like a power user (Weeks 1–2)

**Goal:** Develop intuition for what models are good at, bad at, and weird about.

- Pick one frontier model (Claude, GPT, or Gemini) and use it for *all* your PM work for two weeks: PRD drafts, meeting summaries, user-feedback synthesis, SQL queries.
- Keep a **failure journal**: every time the output disappoints you, write down what you asked, what you got, and what you had to change. This journal becomes your prompting instincts.
- Learn the vocabulary honestly: tokens, context window, temperature, system prompt, hallucination, fine-tuning vs. RAG vs. prompting. You should be able to explain each to a stakeholder in one sentence.

**Artifact:** Your failure journal, cleaned up into "10 things I learned about working with LLMs."

## Phase 2 — Learn to prompt like it's a spec (Weeks 3–4)

**Goal:** Treat prompts as product artifacts: versioned, tested, owned.

- Read [Prompting for PMs](prompting-for-pms.md) in this repo.
- Take one recurring task from Phase 1 and write a *reusable* prompt for it: role, context, constraints, output format, examples.
- Test it against 10 different inputs. Watch it break. Fix it. That loop — not any tutorial — is the skill.

**Artifact:** A prompt library of 5 prompts you actually reuse, with notes on failure modes.

## Phase 3 — Build your first agent (Weeks 5–8)

**Goal:** Ship one small end-to-end AI product. This is the phase most PMs skip, and it's the one that changes everything.

- Use Claude Code or the Claude API with Python. You will copy-paste and that's fine.
- Build something with **one job**: an agent that triages your inbox, summarizes competitor changelogs weekly, or screens survey responses. Structure it as *workflows* (instructions in markdown), an *agent* (the model deciding), and *tools* (small scripts that do the work). See [ai-pm-educator](https://github.com/aly-coding/ai-pm-educator) for a real example of this architecture.
- Experience the full lifecycle: it works in the demo → it fails on real input → you add guardrails → it mostly works → you decide what "mostly" is acceptable. Congratulations, you now understand AI product management.

**Artifact:** A public GitHub repo with a README that explains the problem, the architecture, and what you'd do next.

## Phase 4 — Learn evals, the actual PM superpower (Weeks 9–10)

**Goal:** Be the person in the room who can answer "how do we know it's good?"

- Read [Writing Evals](writing-evals.md) in this repo.
- Write an eval set for your Phase 3 agent: 20–30 real input cases, expected behavior for each, and a scoring method (exact match, rubric, or model-graded).
- Run it before and after a prompt change. Feel the difference between "I think it's better" and "it's better on 24 of 28 cases."

**Artifact:** An eval plan + results table in your project repo.

## Phase 5 — Package it for the market (Weeks 11–12)

**Goal:** Convert the work into hireability.

- Write an [AI PRD](../templates/ai-prd-template.md) for your project *as if you were pitching it inside a company* — including risks, eval criteria, and a rollout plan.
- Publish a write-up: what you built, what broke, what you'd tell another PM. Post it where your target employers read.
- Update your resume and LinkedIn with the project — described as a *product decision story*, not a coding exercise: "Shipped X, defined quality via Y evals, cut failure rate from A to B."

**Artifact:** A portfolio: 1 shipped agent, 1 PRD, 1 eval plan, 1 public write-up.

---

## After the 12 weeks

- **Go deeper on retrieval**: build a RAG feature over your own documents and learn why "just add RAG" is never just.
- **Go deeper on agents**: multi-step tool use, memory, when *not* to use an agent.
- **Teach someone.** Explaining evals to another PM is the fastest way to find the holes in your own understanding.

> Most "learn AI" advice for PMs is a reading list. This is a shipping list. The difference is what gets you hired.
