# Week 11: Multi-Step Agents + MCP

> **Phase 2 — Make It Production-Grade**
> Track 3: AI Agents

---

## Goal

Build agents that plan before they act, chain multiple steps, and connect to external tools via the Model Context Protocol (MCP).

> "Model Context Protocol (MCP) is becoming the standard way agents connect to external tools and data sources. Anthropic open-sourced it in late 2024. By early 2026, every major provider has announced support. If your agent can't use MCP, it can't use most of the tool ecosystem."
> — The AI Engineer Guide

---

## Study

### Panaversity — Learn Agentic AI

**[panaversity/learn-agentic-ai](https://github.com/panaversity/learn-agentic-ai)** (~3.9K stars, updated Mar 2026)

The production path. Focus on:
1. **OpenAI Agents SDK sections** — Production-scale agent deployment
2. **MCP integration examples** — How agents discover and call tools via MCP
3. Skip the Dapr/Kubernetes sections unless you're targeting cloud-native deployment at scale

### MCP: The protocol you can't skip

- MCP replaced the fragmentation of every framework having its own tool-calling interface
- One way to describe tools, one way for agents to discover them, one way to call them
- Think of it as "USB for AI tools"

**What to skip:** Any tutorial teaching you to build custom tool-calling protocols from scratch. MCP already solved this. Learn the standard first. Customize later.

---

## Build

A multi-step agent that:
1. **Plans** before executing (decides which tools to call in what order)
2. **Chains** multiple tool calls (output of tool A feeds into tool B)
3. **Recovers** from a tool call failure (retries or routes around the failure)
4. Connects to at least one MCP server

Example: A research agent that:
- Searches a knowledge base (tool 1)
- Summarizes findings (LLM step)
- Writes a structured report (tool 2)
- Handles gracefully when the knowledge base returns no results

---

## Checkpoint

- [ ] Your agent includes a planning step before execution
- [ ] It chains multiple tools in sequence
- [ ] It recovers from a tool call failure without crashing
- [ ] You understand MCP and have connected to at least one MCP server

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [panaversity/learn-agentic-ai](https://github.com/panaversity/learn-agentic-ai) | ~3.9K | OpenAI Agents SDK, MCP integration |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
