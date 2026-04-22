# Week 12: Agentic RAG — Where Retrieval Meets Agents

> **Phase 2 — Make It Production-Grade**
> Track 2 + Track 3 intersection

---

## Goal

Combine your RAG pipeline (Weeks 5–8) with your agent skills (Weeks 9–11). Build a RAG agent that decides when to retrieve, what to retrieve, and when to answer directly.

---

## Study

### Anthropic Courses — Tool Use Course

**[anthropics/courses](https://github.com/anthropics/courses)** (~19K stars, updated 2025–26)

Take the tool-use course specifically:
- Shows how retrieval connects to agent tool use
- This is the bridge between Track 2 and Track 3
- Skip the intro Claude courses unless you haven't used the API yet

### HuggingFace Agents Course — Agentic RAG unit

**[huggingface/agents-course](https://github.com/huggingface/agents-course)** (~25K stars)

The agentic RAG unit connects everything:
- Agent decides whether to retrieve or answer from memory
- Agent reformulates queries when retrieval fails
- Agent combines results from multiple retrieval sources

---

## Build

An agentic RAG system that:
1. **Decides** whether to retrieve or answer directly (not every question needs retrieval)
2. **Reformulates** queries when initial retrieval returns poor results
3. **Combines** information from multiple retrieved sources
4. **Uses tool calling** to interact with the vector database (not hardcoded retrieval)
5. Builds on your RAG pipeline from Phase 1

Example: A support agent that:
- Answers common questions from memory (no retrieval needed)
- Retrieves documentation for specific technical questions
- Reformulates and retries when first retrieval is irrelevant
- Cites sources in its response

---

## Checkpoint

- [ ] Your agent decides when to retrieve vs answer directly
- [ ] It reformulates queries on poor retrieval results
- [ ] Retrieval is implemented as a tool call, not a hardcoded step
- [ ] You can trace the agent's decision-making: "retrieved because X" vs "answered directly because Y"

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [anthropics/courses](https://github.com/anthropics/courses) | ~19K | Tool-use course: retrieval → agent bridge |
| [huggingface/agents-course](https://github.com/huggingface/agents-course) | ~25K | Agentic RAG unit |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
