# Week 10: Agent Frameworks Survey

> **Phase 2 — Make It Production-Grade**
> Track 3: AI Agents

---

## Goal

Now that you understand the raw primitives (Week 9), survey the frameworks. Pick one to go deep on. Understand the tradeoffs.

---

## Study

### HuggingFace Agents Course

**[huggingface/agents-course](https://github.com/huggingface/agents-course)** (~25K stars, updated 2025–26)

Four multi-framework units covering smolagents, LlamaIndex, and LangGraph:
- **Skip unit 1** if you already know agent basics (you do, from Week 9)
- **Pick the framework unit that matches your stack**
- The agentic RAG unit is where Track 2 and Track 3 connect — save it for Week 12

### Framework comparison

| Framework | Strength | When to Use |
|-----------|----------|-------------|
| **smolagents** | Minimal, readable source code (~1,000 lines) | When you want to understand internals |
| **LangGraph** | Stateful, persistent state, multi-step | When you need complex orchestration |
| **OpenAI Agents SDK** | Tightly integrated with OpenAI | When you're all-in on OpenAI |

Don't learn all three. Pick one as your primary. Read the others enough to know their tradeoffs.

---

## Build

Build the same agent from Week 9 (two tools: API + database) using a framework:
1. Implement it in your chosen framework
2. Compare: lines of code, debuggability, error handling
3. Note what the framework handles for you (tool dispatch, conversation history, retries)
4. Note what it hides from you (prompt construction, error recovery logic)

---

## Checkpoint

- [ ] You've surveyed at least 2 agent frameworks
- [ ] You can articulate why you chose one over the others
- [ ] Your framework-based agent works the same as your raw-API agent from Week 9
- [ ] You understand what the framework abstracts away and what it doesn't

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [huggingface/agents-course](https://github.com/huggingface/agents-course) | ~25K | Multi-framework view: smolagents, LlamaIndex, LangGraph |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
