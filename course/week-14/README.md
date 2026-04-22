# Week 14: Agent Checkpoint

> **Phase 2 — Make It Production-Grade**
> Track 3: AI Agents — EXIT CHECKPOINT

---

## Goal

Consolidate your agent skills. If you chose LangGraph as your framework, go deeper this week. This is the Track 3 exit test.

---

## Study

### LangChain Academy (if LangGraph is your framework)

**[LangChain Academy](https://academy.langchain.com)**

Take the LangGraph course:
- Covers persistent state and multi-step agent architectures
- Skip if you went the smolagents or LlamaIndex route
- This is the stateful deep dive — the most complex agent patterns

### Production agentic RAG (supplementary)

**[jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course)** — 7-week course that builds a complete production RAG system: keyword search, hybrid retrieval, agentic RAG, monitoring with Langfuse. Use as supplementary material, not a primary learning path.

**[NirDiamant/GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents)** (~7K+ stars) — 45 agent notebook implementations. Good for extra practice on specific agent patterns.

---

## Build: Agent Checkpoint Project

Build a **support ticket router** that:
1. Reads incoming tickets
2. Classifies urgency (using an LLM, not rules)
3. Pulls relevant documentation via RAG
4. Drafts a response
5. Uses function calling, retrieval, and structured output in one system

This combines everything from Phases 1 and 2:
- Prompt engineering (Week 2–3)
- RAG retrieval (Weeks 5–8)
- Tool use / function calling (Week 9)
- Agent orchestration (Weeks 10–13)

---

## Track 3 Exit Test

From the guide:

> "Build an agent that uses two tools (an API call + a database read), includes a planning step before execution, and recovers from a tool call failure without crashing. If your agent retries or routes around the failure, you understood the track. If it throws an unhandled exception, you need more time with resource #1."

### Self-assessment

- [ ] Your agent uses at least 2 tools
- [ ] It includes a planning step before execution
- [ ] It recovers from tool call failures (retry or route around)
- [ ] It produces structured output
- [ ] You can explain: what framework you chose, why, and what tradeoffs you accepted

If you can check all boxes, move to Phase 2 Part 2 (Evaluation). If not, revisit Week 11.

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [LangChain Academy](https://academy.langchain.com) | N/A | LangGraph course for stateful agents |
| [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) | N/A | 7-week production RAG course (supplementary) |
| [NirDiamant/GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents) | ~7K+ | 45 agent notebook implementations (supplementary) |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
