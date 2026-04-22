# Week 20: Reasoning & Inference-Time Scaling

> **Phase 3 — Understand the Machine**
> Track 1: LLM Fundamentals (Optional)

---

## Goal

Understand reasoning models and inference-time scaling. This is optional unless you're targeting reasoning-heavy applications.

---

## Study

### rasbt/reasoning-from-scratch

**[rasbt/reasoning-from-scratch](https://github.com/rasbt/reasoning-from-scratch)** (~3.8K stars, updated 2025)

From the guide:

> "Optional unless you're targeting reasoning-heavy applications. Worth skimming chapter 1 to understand inference-time scaling even if you don't run the code."

Focus on:
- **Chapter 1:** Inference-time scaling — why spending more compute at inference time (chain-of-thought, beam search, multiple samples) can match or exceed larger models
- How reasoning models (o1, o3, DeepSeek-R1) differ from standard chat models
- When to use reasoning models vs standard models (cost/latency tradeoff)

### Going deeper (optional, for after the course)

From the guide's "What to Study After the Tracks" section:
- **Google DeepMind AI Research Foundations** (Oct 2025) — 8-course sequence on transformers, taught by Gemini Lead Oriol Vinyals
- **Stanford CS336** (Spring 2026) — Language Modeling from Scratch. The most rigorous LM course, for understanding at the math level

---

## Build

This week is lighter on building. If you're doing the exercises:

1. Skim Chapter 1 of reasoning-from-scratch
2. Compare the same complex reasoning task (multi-step math, logical deduction) across:
   - Standard model (Claude/GPT-4) with no chain-of-thought
   - Standard model with chain-of-thought prompting
   - Reasoning model (if available: o1, DeepSeek-R1)
3. Note the quality difference and the latency/cost tradeoff

If you're skipping this week (acceptable — the guide marks it optional), move directly to Week 21.

---

## Checkpoint

- [ ] You can explain what inference-time scaling means
- [ ] You understand when reasoning models are worth the latency/cost tradeoff
- [ ] You've compared standard vs chain-of-thought vs reasoning model on the same task
- [ ] OR: You've made an informed decision to skip this and move to Phase 4

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [rasbt/reasoning-from-scratch](https://github.com/rasbt/reasoning-from-scratch) | ~3.8K | Chapter 1: inference-time scaling |

### Post-Course Deep Dives

| Resource | What It Is |
|----------|-----------|
| [Google DeepMind AI Research Foundations](https://deepmind.google/learning-resources/) | 8-course transformer sequence by Gemini Lead |
| [Stanford CS336](https://cs336.stanford.edu/) | Language Modeling from Scratch — the most rigorous course |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
