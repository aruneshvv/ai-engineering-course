# Week 19: LLM Internals — Visual Deep Dive

> **Phase 3 — Understand the Machine**
> Track 1: LLM Fundamentals

---

## Goal

Use visual explanations to solidify concepts from Weeks 17–18. When something from Raschka's book doesn't click, Alammar's visual explanations fill the gap.

---

## Study

### Hands-On Large Language Models

**[Hands-On Large Language Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models)** (~23K stars, updated Dec 2025)

From the guide:

> "Don't read it cover to cover. Use it when something from Raschka's book doesn't click. Alammar's visual explanations of transformer internals are the best anywhere. Open it, find the diagram for the concept you're stuck on, understand it, close it."

Use this as a visual reference for:
- Attention mechanism diagrams
- Transformer layer visualizations
- Embedding space visualizations
- How layers transform representations

---

## Build

This week is about consolidation, not new building. Take the Track 1 exit test:

### Track 1 Exit Test

From the guide:

> "Open Raschka's repo. Find the attention mechanism implementation. Explain why the Q, K, and V matrices exist and what breaks if you remove one. If you can answer that cold, you understood the track. If you can't, go back to resource #1."

Write up your answer. Explain it as if teaching someone who can code but hasn't studied transformers. If you struggle, revisit Week 17.

---

## Checkpoint

- [ ] You can explain Q, K, V matrices from memory without looking at code
- [ ] You've used Hands-On LLMs to clarify at least one concept from Weeks 17–18
- [ ] You can explain how attention changes with sequence length (and why that matters for RAG)
- [ ] You can connect theory to practice: how attention mechanisms affect your RAG retrieval quality

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [Hands-On Large Language Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models) | ~23K | Visual reference for transformer internals |

### Bookmark for Reference

| Resource | Stars | Use For |
|----------|-------|---------|
| [labmlai/annotated_deep_learning_paper_implementations](https://github.com/labmlai/annotated_deep_learning_paper_implementations) | ~65K | 60+ papers reimplemented in PyTorch with line-by-line annotations. Invaluable when you need to see the math in code. |
| [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) | ~23K | Most comprehensive LLM list: papers, checkpoints, frameworks. Use as lookup table. |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
