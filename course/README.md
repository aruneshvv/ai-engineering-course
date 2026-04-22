# AI Engineering Course — 26 Weeks

> Derived from **"How To Break Into AI Engineering (2026 Edition)"** by [The AI Engineer](https://theaiengineer.substack.com) — 100% free, last updated March 2026.

---

## Philosophy

> "Call an LLM API on day one. Build a basic RAG pipeline in week two. Add agent patterns in month two. Theory fills in around practice. Not the other way around."
> — The AI Engineer

This course follows the **Software Engineer → AI Engineer (6 months)** roadmap. It covers all 5 tracks from the guide, reordered so you build first and understand why later.

---

## Course Structure

### Phase 1: Make an LLM Do Something Useful (Weeks 1–8)

| Week | Focus |
|------|-------|
| [Week 01](week-01/README.md) | First API Call + Environment Setup |
| [Week 02](week-02/README.md) | Prompt Engineering Fundamentals |
| [Week 03](week-03/README.md) | Advanced Prompting + Structured Outputs |
| [Week 04](week-04/README.md) | Embeddings + Vector Storage |
| [Week 05](week-05/README.md) | RAG Pipeline v1 — Naive Implementation |
| [Week 06](week-06/README.md) | RAG Pipeline v2 — Chunking & Retrieval Strategies |
| [Week 07](week-07/README.md) | RAG Pipeline v3 — Production Patterns |
| [Week 08](week-08/README.md) | RAG Checkpoint + First Portfolio Project |

### Phase 2: Make It Production-Grade (Weeks 9–16)

| Week | Focus |
|------|-------|
| [Week 09](week-09/README.md) | Function Calling + Tool Use Primitives |
| [Week 10](week-10/README.md) | Agent Frameworks Survey |
| [Week 11](week-11/README.md) | Multi-Step Agents + MCP |
| [Week 12](week-12/README.md) | Agentic RAG — Where Retrieval Meets Agents |
| [Week 13](week-13/README.md) | Agent Deep Dive — Read the Source Code |
| [Week 14](week-14/README.md) | Agent Checkpoint |
| [Week 15](week-15/README.md) | Evaluation Fundamentals |
| [Week 16](week-16/README.md) | RAG-Specific Evaluation with RAGAS |

### Phase 3: Understand the Machine (Weeks 17–20)

| Week | Focus |
|------|-------|
| [Week 17](week-17/README.md) | Transformer Architecture — Attention & GPT |
| [Week 18](week-18/README.md) | Training, Tokenization & Fine-Tuning Decisions |
| [Week 19](week-19/README.md) | LLM Internals — Visual Deep Dive |
| [Week 20](week-20/README.md) | Reasoning & Inference-Time Scaling |

### Phase 4: Security, Red-Teaming & Production Hardening (Weeks 21–24)

| Week | Focus |
|------|-------|
| [Week 21](week-21/README.md) | OWASP Top 10 for LLM Applications |
| [Week 22](week-22/README.md) | Red-Teaming with PyRIT |
| [Week 23](week-23/README.md) | Offensive Security + Deepteam |
| [Week 24](week-24/README.md) | Evaluation Checkpoint — Full Eval Suite |

### Phase 5: Ship It (Weeks 25–26)

| Week | Focus |
|------|-------|
| [Week 25](week-25/README.md) | Production Deployment + Monitoring |
| [Week 26](week-26/README.md) | Portfolio Piece + Interview Prep |

---

## Adapting for Your Background

### ML Engineers (2–3 Months)

You already know model internals. Skip Phase 3 (Weeks 17–20). Compress:

| Weeks | Focus |
|-------|-------|
| 1–3 | Prompting (resist the fine-tuning urge) |
| 4–6 | RAG pipeline |
| 7–8 | Agents + tool use |
| 9–10 | Evaluation (your ML background is your edge) |
| 11–12 | Ship + portfolio |

Start interviewing at week 5.

### Data Scientists (6–9 Months)

Complete the [prerequisites](phase-00-prerequisites/README.md) before Week 1:

| Pre-Weeks | Focus |
|-----------|-------|
| 0a | FastAPI + Docker |
| 0b | Git branching + first deploy |
| 0c–0d | DataTalksClub MLOps Zoomcamp (weeks 1–4) |

Then follow the full 26-week course. The mental model shift: from "model quality" to "system quality, including the model."

---

## All Resources Referenced

### Track 1: LLM Fundamentals
| Resource | Stars | Used In |
|----------|-------|---------|
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ~89K | Weeks 17–18 |
| [mlabonne/llm-course](https://github.com/mlabonne/llm-course) | ~76K | Week 18 |
| [Hands-On Large Language Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models) | ~23K | Week 19 |
| [rasbt/reasoning-from-scratch](https://github.com/rasbt/reasoning-from-scratch) | ~3.8K | Week 20 |

### Track 2: RAG & Retrieval
| Resource | Stars | Used In |
|----------|-------|---------|
| [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | ~72K | Weeks 2–3 |
| [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) | ~26K | Weeks 5–7 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | ~60K | Weeks 4, 7 |
| [anthropics/courses](https://github.com/anthropics/courses) | ~19K | Week 12 |

### Track 3: AI Agents
| Resource | Stars | Used In |
|----------|-------|---------|
| [panaversity/learn-agentic-ai](https://github.com/panaversity/learn-agentic-ai) | ~3.9K | Week 11 |
| [huggingface/agents-course](https://github.com/huggingface/agents-course) | ~25K | Weeks 10, 12 |
| [LangChain Academy](https://academy.langchain.com) | N/A | Week 14 |
| [huggingface/smolagents](https://github.com/huggingface/smolagents) | ~26K | Week 13 |

### Track 4: Hardware & Inference
| Resource | Stars | Used In |
|----------|-------|---------|
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | ~75K | Week 25 |
| [sgl-project/mini-sglang](https://github.com/sgl-project/mini-sglang) | ~1K | Week 25 |
| [xlite-dev/LeetCUDA](https://github.com/xlite-dev/LeetCUDA) | ~10K | Bonus |
| [xlite-dev/Awesome-LLM-Inference](https://github.com/xlite-dev/Awesome-LLM-Inference) | ~5K | Bonus |
| [vllm-project/llm-compressor](https://github.com/vllm-project/llm-compressor) | ~2.9K | Week 25 |

### Track 5: Security & Evaluation
| Resource | Stars | Used In |
|----------|-------|---------|
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | ~14K | Week 15 |
| [explodinggradients/ragas](https://github.com/explodinggradients/ragas) | ~13K | Week 16 |
| [Azure/PyRIT](https://github.com/Azure/PyRIT) | ~3.4K | Week 22 |
| [confident-ai/deepteam](https://github.com/confident-ai/deepteam) | ~1.4K | Week 23 |

### Supplementary & Post-Course
| Resource | Stars | Category |
|----------|-------|----------|
| [pguso/rag-from-scratch](https://github.com/pguso/rag-from-scratch) | N/A | RAG reference |
| [patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub) | N/A | RAG tutorials |
| [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) | N/A | Production RAG |
| [NirDiamant/GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents) | ~7K+ | Agent practice |
| [DataTalksClub/mlops-zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) | ~14K | MLOps |
| [Chip Huyen's aie-book](https://github.com/chiphuyen/aie-book) | ~14K | AI Engineering |
| [alexeygrigorev/ai-engineering-field-guide](https://github.com/alexeygrigorev/ai-engineering-field-guide) | N/A | Interview prep |
| [labmlai/annotated_deep_learning_paper_implementations](https://github.com/labmlai/annotated_deep_learning_paper_implementations) | ~65K | Paper reference |
| [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) | ~23K | LLM lookup table |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | ~98K | Quick ramps |

---

## Credits

All content derived from **"How To Break Into AI Engineering (2026 Edition)"** by The AI Engineer (theaiengineer.substack.com). Original guide is 100% free. All repository recommendations, star counts, and study sequences are credited to the original authors. Star counts as of March 2026.
