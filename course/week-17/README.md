# Week 17: Transformer Architecture — Attention & GPT

> **Phase 3 — Understand the Machine**
> Track 1: LLM Fundamentals

---

## Goal

Understand what's happening inside the models you've been calling via APIs. You've been building on top of LLMs for 16 weeks — now understand why your 4K-token prompt works fine but your 8K-token prompt returns garbage.

> "You can get surprisingly far calling LLM APIs without understanding what's underneath. Until you can't. You won't know why your fine-tuned model forgot everything it learned last week. You won't know why switching from GPT-4 to Llama halved your accuracy on the same task."
> — The AI Engineer Guide

**ML Engineers:** Skip this phase (Weeks 17–20). You already know this material.

---

## Study

### Raschka's LLMs-from-scratch — Chapters 3–5

**[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** (~89K stars, updated 2025)

The core. Focus on:
1. **Chapter 3: Attention mechanisms** — Self-attention, multi-head attention, why Q/K/V matrices exist
2. **Chapter 4: GPT architecture** — How attention layers stack, position encoding, the full model structure
3. **Chapter 5: Pretraining** — The pretraining loop. This is the foundation.

What to extract:
- Chapter 2 (tokenization) is important — understand how text becomes numbers
- Chapters 6–7 (fine-tuning) are optional for most AI engineers since you'll use APIs, not train
- The math is important but the code implementations are what make it click

---

## Build

Trace through the attention mechanism implementation in Raschka's repo:

1. Find the multi-head attention code
2. Walk through it with a debugger or print statements
3. Understand the shapes: what are Q, K, V, and why do they have these dimensions?
4. Remove one component (e.g., remove value projection) and see what breaks
5. Write a 1-paragraph explanation of attention in your own words

---

## Checkpoint

- [ ] You can explain what Q, K, and V matrices represent
- [ ] You understand why attention is O(n²) with sequence length
- [ ] You've traced through the attention code and understand the tensor shapes
- [ ] You know why your 4K-token prompt works but 8K-token prompt degrades

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ~89K | Chapters 3–5: attention, GPT architecture, pretraining |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
