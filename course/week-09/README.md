# Week 09: Function Calling + Tool Use Primitives

> **Phase 2 — Make It Production-Grade**
> Track 3: AI Agents

---

## Goal

Learn the primitives that make agents possible: function calling and tool use. Before you use any agent framework, understand what happens when a model decides to call a tool.

> "Build agent pipelines directly against model APIs. Over-relying on frameworks before understanding the primitives leads to debugging nightmares you can't Google your way out of."
> — The AI Engineer Guide

---

## Study

### Day 1–3: Tool use docs

- **[Anthropic's tool use docs](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)** — How Claude handles function calling
- **[OpenAI's function calling guide](https://platform.openai.com/docs/guides/function-calling)** — How GPT handles function calling

Read both. The pattern is similar but the implementation details differ. Understanding both makes you framework-independent.

### Day 4–7: Build with raw APIs

Don't use LangChain or any framework yet. Build directly against the API:
1. Define a tool schema (JSON Schema)
2. Send it with your prompt
3. Parse the model's tool call response
4. Execute the tool
5. Return the result to the model
6. Get the final answer

---

## Build

An agent that uses two tools:
1. **API call** — Fetch real-time data (weather, stock price, anything with a free API)
2. **Database read** — Query a local SQLite database

The agent should:
- Decide which tool to use based on the user's question
- Handle the tool call → result → final answer loop
- Work without any agent framework (raw API calls only)

---

## Checkpoint

- [ ] You can define tool schemas and pass them to the LLM API
- [ ] Your agent correctly chooses between two tools based on the question
- [ ] You handle the full loop: prompt → tool call → execution → result → final answer
- [ ] You built this without LangChain, smolagents, or any framework

---

## Resources

| Resource | What to Extract |
|----------|----------------|
| [Anthropic tool use docs](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) | Tool schema definition, tool call handling |
| [OpenAI function calling guide](https://platform.openai.com/docs/guides/function-calling) | Function schema, response parsing |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
