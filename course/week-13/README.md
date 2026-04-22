# Week 13: Agent Deep Dive — Read the Source Code

> **Phase 2 — Make It Production-Grade**
> Track 3: AI Agents

---

## Goal

Read the source code of an agent framework. Understanding how CodeAgent resolves tool calls teaches you more about how agents work than any tutorial.

> "Read agents.py end-to-end (~1,000 lines). That's the whole framework. Understanding how CodeAgent resolves tool calls teaches you more about how agents work than any tutorial. Small enough to read in an afternoon."
> — The AI Engineer Guide

---

## Study

### HuggingFace smolagents — Read the source

**[huggingface/smolagents](https://github.com/huggingface/smolagents)** (~26K stars, updated 2026)

Read `agents.py` end-to-end. It's ~1,000 lines. Focus on:

1. **How tools are registered and discovered** — The tool schema system
2. **How the agent loop works** — Plan → act → observe → repeat
3. **How tool calls are resolved** — From model output to function execution
4. **How errors are handled** — What happens when a tool fails
5. **How conversation history is managed** — What the agent remembers between steps

This is source code education, not a tutorial. You're reading production code to understand the architecture.

---

## Build

After reading the source:

1. **Extend smolagents** with a custom tool that does something specific to your domain
2. **Trace a complete agent run** — Log every step: planning, tool selection, tool execution, result handling, final answer
3. **Break it intentionally** — Make a tool return an error and observe how the agent recovers
4. Write a brief doc (for yourself) explaining the agent loop in your own words

---

## Checkpoint

- [ ] You've read agents.py end-to-end
- [ ] You can explain the agent loop: plan → act → observe → repeat
- [ ] You built a custom tool and integrated it
- [ ] You can trace exactly what happens when a tool call fails

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [huggingface/smolagents](https://github.com/huggingface/smolagents) | ~26K | Read `agents.py` — the whole framework in ~1,000 lines |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
