# Week 06: RAG Pipeline v2 — Chunking & Retrieval Strategies

> **Phase 1 — Make an LLM Do Something Useful**
> Track 2: RAG & Retrieval

---

## Goal

Your naive RAG from Week 5 works but has problems: it misses relevant context, retrieves irrelevant chunks, or splits answers across chunk boundaries. This week you fix that with better chunking and hybrid retrieval.

---

## Study

### NirDiamant/RAG_Techniques — Advanced notebooks

**[NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques)** (~26K stars)

Focus on these notebooks:
1. **`fusion_retrieval.ipynb`** — Hybrid dense + sparse search (what production systems actually use)
2. **`semantic_chunking.ipynb`** — Chunking by meaning, not token count
3. **`reliable_rag.ipynb`** — Patterns for improving reliability

### Key concepts

- **Hybrid retrieval:** Combine dense (embedding) search with sparse (BM25/keyword) search. Production RAG systems almost always use both.
- **Semantic chunking:** Split documents at meaning boundaries instead of fixed token counts. Prevents splitting answers across chunks.
- **Reranking:** Retrieve more candidates, then rerank with a cross-encoder for precision.

---

## Build

Upgrade your Week 5 pipeline:

1. Replace fixed-size chunking with semantic chunking
2. Add BM25/keyword search alongside vector search (hybrid retrieval)
3. Implement a simple reranking step (even sorting by a relevancy score counts)
4. Compare results: run the same 5 queries against your v1 and v2 pipelines

Track which queries improved and which didn't — this is the beginning of evaluation thinking.

---

## Checkpoint

- [ ] Your pipeline uses hybrid retrieval (dense + sparse)
- [ ] Chunking respects document structure, not just token limits
- [ ] You can show at least 2 queries that improved with these changes
- [ ] You understand why production RAG uses hybrid retrieval

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) | ~26K | `fusion_retrieval.ipynb`, `semantic_chunking.ipynb`, `reliable_rag.ipynb` |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
