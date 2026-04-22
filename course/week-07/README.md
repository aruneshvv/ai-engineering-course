# Week 07: RAG Pipeline v3 — Production Patterns

> **Phase 1 — Make an LLM Do Something Useful**
> Track 2: RAG & Retrieval

---

## Goal

Move from "works on my test queries" to "handles real user input reliably." Add error handling, context window management, and production-grade patterns.

---

## Study

### OpenAI Cookbook — Production RAG patterns

**[openai/openai-cookbook](https://github.com/openai/openai-cookbook)** (~60K stars)

Focus on:
- RAG best practices
- Context window management (what happens when retrieved chunks exceed the context limit)
- Error handling patterns for retrieval failures

### NirDiamant/RAG_Techniques — reliable_rag

**[NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques)** (~26K stars)

- `reliable_rag` notebook for production reliability patterns

### Key concepts

- **Context window management:** Your retrieved chunks might exceed the model's context. How do you prioritize?
- **Fallback behavior:** What happens when retrieval returns nothing relevant?
- **Citation and grounding:** Can the model point to which source it used?
- **Query preprocessing:** Some user queries are terrible. Rewrite them before retrieval.

---

## Build

Add production hardening to your pipeline:

1. **Query rewriting** — Rephrase vague user queries before retrieval
2. **Context window management** — Handle cases where retrieved content exceeds limits
3. **Fallback handling** — Graceful response when no relevant chunks are found ("I don't have information about that" instead of hallucination)
4. **Source citation** — Include which document(s) the answer came from
5. **Error handling** — API failures, empty results, malformed queries

---

## Checkpoint

- [ ] Your pipeline handles vague queries by rewriting them
- [ ] It gracefully handles "no relevant results" instead of hallucinating
- [ ] Answers include source citations
- [ ] API failures produce useful error messages, not crashes

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | ~60K | RAG best practices, context management |
| [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) | ~26K | `reliable_rag` notebook |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
