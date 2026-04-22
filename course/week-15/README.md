# Week 15: Evaluation Fundamentals

> **Phase 2 — Make It Production-Grade**
> Track 5: Security & Evaluation

---

## Goal

Learn to systematically evaluate your LLM systems. Evaluation went from optional to mandatory in twelve months. You need to prove your system works.

> "Nobody hands production access to an engineer who can't prove the system works. If you're deploying AI without systematic evaluation, you're one bad output away from a headline."
> — The AI Engineer Guide

---

## Study

### DeepEval — The closest thing to pytest for LLMs

**[confident-ai/deepeval](https://github.com/confident-ai/deepeval)** (~14K stars, updated Mar 2026)

50+ metrics for RAG, agents, and chatbots. v3.0 adds agent evaluation pipeline. Start every eval journey here.

Focus on:
1. **Setting up DeepEval** in your project
2. **Core metrics:** answer relevancy, faithfulness, hallucination
3. **Running evals** on your RAG pipeline from Phase 1
4. **Interpreting results** — what each metric tells you and what it doesn't

### Anthropic's Evaluation Guide

**[Anthropic's evaluation guide](https://docs.anthropic.com/en/docs/build-with-claude/develop-tests)** — The most practical guide to building eval suites for LLM applications. Covers test case design, scoring rubrics, and regression testing. Written by engineers who evaluate Claude, so the patterns are battle-tested at scale.

### Key concepts

- **LLM evaluation is multi-dimensional.** A response can be fluent, well-formatted, and completely wrong. Single-metric tools miss exactly this.
- **Evaluation is not validation.** You're not checking if the output is "correct" — you're measuring faithfulness, relevancy, groundedness, and toxicity.

---

## Build

Run DeepEval on your RAG pipeline from Phase 1:

1. Create a test dataset: 10 questions with known correct answers
2. Run your RAG pipeline on all 10
3. Evaluate with DeepEval: answer relevancy, faithfulness, hallucination metrics
4. Identify the weakest results — which questions does your system handle poorly?
5. Start a simple eval tracking sheet: query, expected answer, actual answer, scores

---

## Checkpoint

- [ ] DeepEval is installed and running on your RAG pipeline
- [ ] You've evaluated 10 queries with at least 3 different metrics
- [ ] You can interpret what each metric score means
- [ ] You've identified which queries your system handles poorly and have a hypothesis for why

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | ~14K | 50+ LLM metrics, pytest-like evaluation |
| [Anthropic's evaluation guide](https://docs.anthropic.com/en/docs/build-with-claude/develop-tests) | N/A | Test case design, scoring rubrics, regression testing |
| [Braintrust](https://www.braintrust.dev/) | N/A | Eval platform — graduate to this when your eval suite outgrows notebooks |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
