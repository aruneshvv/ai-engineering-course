# Week 24: Evaluation Checkpoint — Full Eval Suite

> **Phase 4 — Security, Red-Teaming & Production Hardening**
> Track 5: Security & Evaluation — EXIT CHECKPOINT

---

## Goal

Consolidate everything from Weeks 15–23 into a comprehensive evaluation and security suite. This is the Track 5 exit test.

---

## Study

### Review and integrate

This week is about integration, not new material. Bring together:
- **DeepEval** (Week 15) — Functional evaluation
- **RAGAS** (Week 16) — RAG-specific evaluation
- **OWASP audit** (Week 21) — Threat model
- **PyRIT** (Week 22) — Red-teaming
- **Deepteam** (Week 23) — Offensive security

### Anthropic's evaluation guide (revisit)

**[Anthropic's evaluation guide](https://docs.anthropic.com/en/docs/build-with-claude/develop-tests)** — Revisit for regression testing patterns. Now that you have eval scores, you need to track them across prompt versions and model changes.

---

## Build: Comprehensive Eval Suite

Build a full evaluation pipeline for your RAG + agent system:

1. **Functional eval** (DeepEval):
   - 10+ test cases with ground truth
   - Answer relevancy, faithfulness, hallucination metrics
   - Automated scoring

2. **RAG eval** (RAGAS):
   - Faithfulness and answer relevancy on your RAG queries
   - Contextual precision and recall
   - Root cause analysis for failures

3. **Security eval** (PyRIT + Deepteam):
   - Prompt injection resistance
   - Data exfiltration resistance
   - Excessive agency checks

4. **Regression tracking:**
   - Store scores per prompt version
   - Alert when scores drop below threshold
   - Track improvement over time

---

## Track 5 Exit Test

From the guide:

> "Take your RAG system from Track 2. Run RAGAS faithfulness and answer relevancy on 10 queries. Find the lowest-scoring query. Explain why it scored low: was it a retrieval failure (wrong chunks), a generation failure (model ignored the context), or a chunking failure (the answer was split across chunks)? If you can diagnose the root cause, you understood the track. If you can only see the score, go back to resource #1."

### Self-assessment

- [ ] You have a complete eval suite covering functional, RAG-specific, and security metrics
- [ ] You can diagnose root causes of evaluation failures
- [ ] You can show eval scores and explain what they mean
- [ ] You can demonstrate your system resists common attack patterns
- [ ] Scores are tracked across iterations so you can show improvement

If you can check all boxes, move to Phase 5 (Ship It). If not, revisit the specific weak area.

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | ~14K | Full eval suite |
| [explodinggradients/ragas](https://github.com/explodinggradients/ragas) | ~13K | RAG-specific evaluation |
| [Azure/PyRIT](https://github.com/Azure/PyRIT) | ~3.4K | Red-teaming |
| [confident-ai/deepteam](https://github.com/confident-ai/deepteam) | ~1.4K | Offensive security |
| [Anthropic's evaluation guide](https://docs.anthropic.com/en/docs/build-with-claude/develop-tests) | N/A | Regression testing patterns |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
