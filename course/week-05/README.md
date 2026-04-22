# Week 05: RAG Pipeline v1 — Naive Implementation

> **Phase 1 — Make an LLM Do Something Useful**
> Track 2: RAG & Retrieval

---

## Goal

Build your first RAG pipeline end-to-end. No frameworks. Understand every step: chunk → embed → store → retrieve → generate.

> "RAG is how most companies actually ship AI in 2026. Not fine-tuning (too expensive for most teams), not training from scratch (that's for organizations with eight-figure compute budgets). The pattern is simpler: connect the LLM to your data and let it cite real sources instead of hallucinating."
> — The AI Engineer Guide

---

## Study

### NirDiamant/RAG_Techniques — Start with simple_rag.ipynb

**[NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques)** (~26K stars, updated 2025–26)

Collection of standalone notebooks. Start with:
1. **`simple_rag.ipynb`** — The baseline. Build this first.
2. Read through the approach — understand chunking, embedding, retrieval, generation as distinct steps

Don't try to run all 20+ notebooks. Pick the techniques your use case needs.

---

## Build

A naive RAG pipeline in under 50 lines:

```
Documents → Chunk → Embed → Store in Vector DB → Query → Retrieve top-k → Generate answer with context
```

Requirements:
1. Use your 10 documents from Week 4
2. Simple fixed-size chunking (start with 500 tokens, 50-token overlap)
3. Retrieve top-3 chunks per query
4. Pass retrieved chunks as context to the LLM
5. Generate a grounded answer

Build it WITHOUT frameworks. No LangChain, no LlamaIndex. Raw API calls so you understand every step.

---

## Checkpoint

- [ ] Your pipeline answers questions grounded in the source documents
- [ ] You can trace exactly which chunks were retrieved for any given query
- [ ] The pipeline is under 50 lines of core logic (excluding imports/setup)
- [ ] You understand each step: chunk, embed, store, retrieve, generate

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) | ~26K | Start with `simple_rag.ipynb` for the baseline |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
