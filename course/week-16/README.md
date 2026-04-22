# Week 16: RAG-Specific Evaluation with RAGAS

> **Phase 2 — Make It Production-Grade**
> Track 5: Security & Evaluation

---

## Goal

RAGAS is the RAG-specific evaluation standard. Run it on every RAG pipeline before it touches a user.

---

## Study

### RAGAS — The RAG evaluation standard

**[explodinggradients/ragas](https://github.com/explodinggradients/ragas)** (~13K stars, updated 2025)

Focus on these metrics:
1. **Faithfulness** — Is the answer supported by the retrieved context?
2. **Answer relevancy** — Does the answer actually address the question?
3. **Contextual precision** — Are the retrieved chunks relevant to the question?
4. **Context recall** — Did we retrieve all the chunks needed to answer?

### Key insight from the guide

> "Once you can measure whether your system works, the next question is whether someone can make it fail on purpose."

This week is the "measure" side. Weeks 21–23 are the "break" side.

---

## Build

Run RAGAS on your Phase 1 RAG system:

1. Prepare a test dataset: 10 queries with ground truth answers
2. Run your RAG pipeline, capturing: query, retrieved contexts, generated answer
3. Score with RAGAS: faithfulness, answer relevancy, contextual precision
4. **Find the lowest-scoring query.** Diagnose why:
   - Was it a **retrieval failure** (wrong chunks retrieved)?
   - Was it a **generation failure** (model ignored the context)?
   - Was it a **chunking failure** (answer was split across chunk boundaries)?

Root cause diagnosis is the skill. The score is just the signal.

---

## Phase 2 Exit Summary

At this point you have:
- A working RAG pipeline with hybrid retrieval (Phase 1)
- An agent that uses multiple tools with planning and failure recovery (Weeks 9–14)
- A systematic evaluation framework (Weeks 15–16)

The guide says: **"Start interviewing now. Don't wait for month six. Most AI engineering roles require strong foundations plus one or two advanced areas. You have both."**

---

## Checkpoint

- [ ] RAGAS is running on your RAG pipeline with at least 10 test queries
- [ ] You can score faithfulness, answer relevancy, and contextual precision
- [ ] You've diagnosed the root cause of your lowest-scoring query
- [ ] You know the difference between retrieval failure, generation failure, and chunking failure

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [explodinggradients/ragas](https://github.com/explodinggradients/ragas) | ~13K | Faithfulness, answer relevancy, contextual precision |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
