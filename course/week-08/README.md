# Week 08: RAG Checkpoint + First Portfolio Project

> **Phase 1 — Make an LLM Do Something Useful**
> Track 2: RAG & Retrieval — EXIT CHECKPOINT

---

## Goal

Consolidate everything from Weeks 1–7 into your first real portfolio project. This is the Phase 1 exit test.

---

## Study

### Reference implementations (use if stuck, not as primary learning)

- **[pguso/rag-from-scratch](https://github.com/pguso/rag-from-scratch)** — Builds RAG with every function explained. No frameworks, no black boxes. Good reference if you're stuck on any component.
- **[patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub)** — Step-by-step RAG project tutorials if you want a second reference implementation.

---

## Build: First Portfolio Project

**A Slack bot / internal docs QA system** that:
1. Indexes your company's internal docs (or any real document collection)
2. Uses embeddings and hybrid retrieval (from Weeks 4–6)
3. Returns accurate, grounded answers with source citations
4. Handles edge cases: vague queries, no-match queries, long documents
5. Runs as a deployable service (even if just locally for now)

This is the checkpoint from the guide: "A Slack bot that answers questions about your company's internal docs using embeddings and Claude."

---

## Phase 1 Exit Test

From the guide:

> "Take 10 documents you actually care about (not a tutorial dataset). Build a naive RAG pipeline in under 50 lines: embed, store, retrieve, generate. Ask a question that requires information from two different documents to answer correctly. If the answer is accurate and grounded, you understood the track. If it hallucinates or only uses one document, you need more time with resource #2."

### Self-assessment

- [ ] Your system answers multi-document questions accurately
- [ ] Answers are grounded — no hallucination
- [ ] Source citations are present and correct
- [ ] You can explain every component: chunking strategy, embedding model, retrieval method, prompt structure
- [ ] You built it without frameworks (you understand every step)

If you can check all boxes, move to Phase 2. If not, spend more time with NirDiamant/RAG_Techniques.

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [pguso/rag-from-scratch](https://github.com/pguso/rag-from-scratch) | N/A | Reference implementation, every function explained |
| [patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub) | N/A | Step-by-step RAG project tutorials |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
