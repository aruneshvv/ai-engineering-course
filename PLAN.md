# AI Engineering Course — Execution Plan

> Based on "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)
> Guide last updated: March 2026

---

## What This Plan Produces

A single markdown file (`course.md`) containing a **26-week, self-paced AI engineering course** structured week-by-week. Each week specifies what to study, which resources to use, what to build, and how to verify you understood it.

---

## Source Material Summary

The guide has 3 parts:
1. **The Career Case** — why AI engineering, market data, role definition
2. **The Curriculum** — 5 learning tracks, each with sequenced resources, skip lists, and exit checkpoints
3. **The Roadmaps** — 3 transition paths (SWE→AI, ML→AI, DS→AI) with monthly milestones

### The 5 Tracks (from Part 2)

| Track | Core Skill | Key Resources |
|-------|-----------|---------------|
| 1. LLM Fundamentals | Understand what's under the hood | rasbt/LLMs-from-scratch, mlabonne/llm-course, Hands-On Large Language Models |
| 2. RAG & Retrieval | Connect LLMs to real data | DAIR.AI Prompt Engineering Guide, NirDiamant/RAG_Techniques, openai/openai-cookbook, anthropics/courses |
| 3. AI Agents | Build agents that actually work | panaversity/learn-agentic-ai, huggingface/agents-course, LangChain Academy, huggingface/smolagents |
| 4. Hardware & Inference | Optimize cost and latency | vllm-project/vllm, sgl-project/mini-sglang, xlite-dev/LeetCUDA, xlite-dev/Awesome-LLM-Inference |
| 5. Security & Evaluation | Prove it works, break it on purpose | confident-ai/deepeval, explodinggradients/ragas, Azure/PyRIT, confident-ai/deepteam |

### The 3 Roadmaps (from Part 3)

| Starting Point | Timeline | What You're Adding |
|---------------|----------|-------------------|
| Software Engineer | 6 months (26 weeks) | LLM APIs, RAG, agents, evaluation |
| ML Engineer | 2-3 months (8-12 weeks) | Prompt engineering, RAG patterns, agent architectures |
| Data Scientist | 6-9 months (26-36 weeks) | Production engineering first, then full AI stack |

---

## Design Decisions

### 1. Primary path: Software Engineer → AI Engineer (6 months)

**Why:** It's the most common transition path per the guide, the most comprehensive (covers all 5 tracks), and maps cleanly to 26 weeks. The ML and DS paths are subsets/reorderings of the same material — I'll add notes for those audiences to skip/rearrange.

### 2. Week structure: Learn → Build → Verify

Each week follows this pattern:
- **Theme** — one-sentence focus for the week
- **Study** — specific chapters/sections from the resources (not "read the whole repo")
- **Build** — a hands-on task or mini-project
- **Checkpoint** — how to verify you understood it (from the guide's exit tests)
- **Resources** — credited repos/links with GitHub stars

### 3. Theory follows practice (guide's core philosophy)

The guide says: "Call an LLM API on day one. Build a basic RAG pipeline in week two. Theory fills in around practice."

So Track 1 (LLM Fundamentals/theory) is NOT placed first. Instead:
- Weeks 1-8: Hands-on LLM APIs, prompting, RAG (Tracks 2 partial)
- Weeks 9-14: Agents + tool use (Track 3)
- Weeks 15-18: LLM internals theory (Track 1) — now you have context for WHY it matters
- Weeks 19-22: Evaluation & Security (Track 5)
- Weeks 23-26: Production deployment, Hardware/Inference (Track 4), portfolio

### 4. Checkpoints align with the guide's exit tests

The guide defines a checkpoint at the end of each track. I'll place these at the right week boundaries so learners know if they need to loop back.

### 5. Resource crediting

Every resource gets:
- Full repo name (org/repo format)
- GitHub star count (as of March 2026, per the guide)
- Specific sections/chapters to focus on (the guide is very opinionated about this)
- Link attribution

---

## Week-by-Week Outline

### Phase 1: Make an LLM Do Something Useful (Weeks 1-8)

**Goal:** Go from zero to a working RAG pipeline with proper prompt engineering.

| Week | Focus | Primary Resources | Build |
|------|-------|-------------------|-------|
| 1 | First API call + environment setup | Anthropic's API quickstart, OpenAI's quickstart | Call an API, get a response, swap models |
| 2 | Prompt engineering fundamentals | DAIR.AI Prompt Engineering Guide (~72K stars) — chain-of-thought, ReAct sections | Structured output from 3 different prompt patterns |
| 3 | Advanced prompting + structured outputs | DAIR.AI guide continued — few-shot, system prompts | Build a classification pipeline with consistent JSON output |
| 4 | Embeddings + vector storage | OpenAI cookbook (~60K stars) — embeddings guide, RAG sections | Embed 10 real documents, store in Pinecone/Qdrant |
| 5 | RAG pipeline v1 — naive implementation | NirDiamant/RAG_Techniques (~26K stars) — simple_rag.ipynb | Build naive RAG: chunk, embed, store, retrieve, generate |
| 6 | RAG pipeline v2 — chunking & retrieval strategies | NirDiamant/RAG_Techniques — fusion_retrieval, semantic_chunking | Upgrade with hybrid retrieval (dense + sparse) |
| 7 | RAG pipeline v3 — production patterns | OpenAI cookbook, reliable_rag notebook | Add reranking, context window management, error handling |
| 8 | RAG checkpoint + first portfolio project | pguso/rag-from-scratch, patchy631/ai-engineering-hub | **Checkpoint:** Slack bot / internal docs QA system using embeddings |

**Exit test (from guide):** "Take 10 documents you care about. Build a naive RAG pipeline in under 50 lines. Ask a question that requires information from two different documents. If the answer is accurate and grounded, you understood the track."

### Phase 2: Make It Production-Grade — Agents & Evaluation (Weeks 9-16)

**Goal:** Add tool use, agent patterns, and systematic evaluation.

| Week | Focus | Primary Resources | Build |
|------|-------|-------------------|-------|
| 9 | Function calling + tool use primitives | Anthropic's tool use docs, OpenAI's function calling guide | Agent that calls 2 tools (API + database) |
| 10 | Agent frameworks survey | huggingface/agents-course (~25K stars) — pick your framework unit | Build same agent in smolagents and LangGraph, compare |
| 11 | Multi-step agents + MCP | panaversity/learn-agentic-ai (~3.9K stars) — OpenAI Agents SDK + MCP sections | Agent with planning step + graceful failure recovery |
| 12 | Agentic RAG — where Track 2 meets Track 3 | anthropics/courses (~19K stars) — tool-use course, huggingface/agents-course agentic RAG unit | RAG agent that decides when to retrieve vs. answer directly |
| 13 | Agent deep dive — read the source | huggingface/smolagents (~26K stars) — read agents.py (~1,000 lines) | Understand CodeAgent internals, customize tool resolution |
| 14 | Agent checkpoint | LangChain Academy (LangGraph course) | **Checkpoint:** Agent with 2 tools, planning step, failure recovery |
| 15 | Evaluation fundamentals | confident-ai/deepeval (~14K stars) — 50+ metrics for RAG, agents, chatbots | Run DeepEval on your RAG pipeline from Phase 1 |
| 16 | RAG-specific evaluation | explodinggradients/ragas (~13K stars) — faithfulness, answer relevancy, contextual precision | RAGAS scores on 10 queries, diagnose lowest-scoring query |

**Exit test (from guide):** "Build an agent that uses two tools, includes a planning step before execution, and recovers from a tool call failure without crashing."

### Phase 3: Understand the Machine (Weeks 17-20)

**Goal:** Fill in the theory gaps that make debugging easier.

| Week | Focus | Primary Resources | Build |
|------|-------|-------------------|-------|
| 17 | Transformer architecture — attention, GPT | rasbt/LLMs-from-scratch (~89K stars) — chapters 3-5 (attention, GPT architecture, pretraining) | Trace attention mechanism implementation in code |
| 18 | Training, tokenization, fine-tuning decisions | rasbt/LLMs-from-scratch — ch2 (tokenization), mlabonne/llm-course (~76K stars) — LLM Engineer track | Run quantization notebook, understand when to fine-tune vs. prompt |
| 19 | LLM internals visual reference | Hands-On Large Language Models (~23K stars) — use as visual reference for concepts from weeks 17-18 | Explain Q, K, V matrices and what breaks if you remove one |
| 20 | Reasoning & inference-time scaling (optional) | rasbt/reasoning-from-scratch (~3.8K stars) — chapter 1 | Skim inference-time scaling concepts |

**Exit test (from guide):** "Open Raschka's repo. Find the attention mechanism implementation. Explain why the Q, K, and V matrices exist and what breaks if you remove one."

### Phase 4: Security, Red-Teaming & Production Hardening (Weeks 21-24)

**Goal:** Prove your system works AND prove it can't be broken.

| Week | Focus | Primary Resources | Build |
|------|-------|-------------------|-------|
| 21 | OWASP Top 10 for LLM Applications | OWASP Top 10 for LLM Applications (essential reading) | Audit your RAG system against OWASP checklist |
| 22 | Red-teaming with PyRIT | Azure/PyRIT (~3.4K stars) — multi-modal attacks framework | Run PyRIT against your agent pipeline |
| 23 | Offensive security + Deepteam | confident-ai/deepteam (~1.4K stars) — 50+ vulnerabilities, 20+ attack methods | Map your system vulnerabilities to OWASP and NIST |
| 24 | Eval checkpoint | Anthropic's evaluation guide, Braintrust platform | **Checkpoint:** Full eval suite with RAGAS faithfulness + answer relevancy on 10 queries |

**Exit test (from guide):** "Take your RAG system. Run RAGAS faithfulness and answer relevancy on 10 queries. Find the lowest-scoring query. Explain why it scored low."

### Phase 5: Ship It (Weeks 25-26)

**Goal:** Deploy a real system. Build your portfolio piece.

| Week | Focus | Primary Resources | Build |
|------|-------|-------------------|-------|
| 25 | Production deployment + monitoring | Anthropic's quickstarts repo, Langfuse/Helicone for observability, vllm-project/vllm (~75K stars) if self-hosting | Deploy your best project with monitoring and cost tracking |
| 26 | Portfolio piece + interview prep | alexeygrigorev/ai-engineering-field-guide (real take-home assignments) | **Final checkpoint:** A deployed system with a URL, eval dashboard, and real users |

**Exit test (from guide):** "A deployed system that real people use. Not a certificate. Not a badge. A URL."

---

## Supplementary Resources (Use Alongside, Not Sequentially)

These are referenced throughout the guide but aren't primary learning material:

| Resource | Use For |
|----------|---------|
| pguso/rag-from-scratch | RAG without frameworks — good when stuck in weeks 5-8 |
| patchy631/ai-engineering-hub | Step-by-step RAG project tutorials |
| jamwithai/production-agentic-rag-course | 7-week production RAG course — good parallel track for weeks 9-16 |
| NirDiamant/GenAI_Agents (~7K+ stars) | 45 agent notebook implementations — supplementary practice |

## Post-Course: What to Study Next

From the guide's "What to Study After the Tracks" section:

| Category | Resource | Why |
|----------|----------|-----|
| Production-ready | DataTalksClub/mlops-zoomcamp (~14K stars) | 9-week MLOps course: MLflow, monitoring, CI/CD, Terraform |
| Production-ready | Chip Huyen's aie-book (~14K stars) | Bridges classical MLOps and modern AI engineering |
| Going deeper | Google DeepMind AI Research Foundations (Oct 2025) | 8-course sequence on transformers, taught by Gemini Lead |
| Going deeper | Stanford CS336 (Spring 2026) | Language Modeling from Scratch — the most rigorous LM course |
| Quick ramps | DeepLearning.AI short courses (50+ courses) | 1-2 hour courses with OpenAI, Anthropic, LangChain |
| Quick ramps | microsoft/generative-ai-for-beginners (~98K stars) | 21 lessons covering the full stack — breadth, not depth |
| Multimodal | Vision APIs (GPT-4o, Claude's vision, Gemini) | Document processing, visual QA, content moderation |
| Multimodal | Audio (Whisper, real-time voice APIs) | Next layer after text-based systems |

## For ML Engineers (2-3 Months / 8-12 Weeks)

Skip weeks 17-20 (you already know the theory). Compress the course:
- Weeks 1-3: Prompting (resist the fine-tuning urge)
- Weeks 4-6: RAG pipeline
- Weeks 7-8: Agents + tool use
- Weeks 9-10: Evaluation (your ML background is an advantage here)
- Weeks 11-12: Ship + portfolio
- Start interviewing at week 5

## For Data Scientists (6-9 Months)

Add a **production engineering prerequisite** before week 1:
- Pre-week 1: FastAPI + Docker (build one endpoint, containerize it)
- Pre-week 2: Git branching + first deploy
- Pre-weeks 3-4: DataTalksClub MLOps Zoomcamp weeks 1-4
- Then follow the main 26-week course
- The mental model shift: from "model quality" to "system quality, including the model"

---

## File Structure

```
ai-engineering-course/
├── How_To_Break_Into_Ai_Engineering_2026.pdf   # Source material
├── PLAN.md                                      # This file (execution plan)
└── course.md                                    # The week-wise course (to be generated)
```

---

## Credits

This course is derived entirely from **"How To Break Into AI Engineering (2026 Edition)"** published by [The AI Engineer](https://theaiengineer.substack.com) (March 2026). The original guide is 100% free.

The guide's philosophy: "This is not a textbook. Don't read it front to back. This guide tells you which skills to learn, in what order, and what to skip."

All GitHub repositories, star counts, and resource recommendations are credited to the original guide authors. Star counts are as of March 2026.
