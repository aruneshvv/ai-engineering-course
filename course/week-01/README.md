# Week 01: First API Call + Environment Setup

> **Phase 1 — Make an LLM Do Something Useful**
> Track 2: RAG & Retrieval (foundation)

---

## Goal

Call an LLM API. Get a response. Swap models. By end of this week, you have a working LLM in your application. Everything else builds on this primitive.

---

## Study

### Day 1–2: Pick a provider and call the API

- **[Anthropic's API quickstart](https://docs.anthropic.com/en/docs/quickstart)** — Install the SDK, set your API key, send a message, get a response
- **[OpenAI's quickstart](https://platform.openai.com/docs/quickstart)** — Same flow, different provider

Pick one as your primary. Set up the other too — you'll need to swap models later and understanding that LLMs aren't interchangeable is a week-1 lesson.

### Day 3–4: Environment setup

- Python environment (venv or conda)
- API keys in environment variables (never hardcode)
- A simple script that sends a prompt and prints the response
- Try both streaming and non-streaming responses

### Day 5–7: Experiment with model behavior

- Send the same prompt to Claude and GPT-4. Compare outputs.
- Try temperature 0 vs temperature 1. See the difference.
- Send a 100-token prompt and an 8,000-token prompt. Notice what changes.

---

## Build

A CLI tool that:
1. Takes a user question from stdin
2. Sends it to an LLM API
3. Prints the response
4. Can swap between Anthropic and OpenAI with a flag

Keep it under 50 lines. No frameworks.

---

## Key Concept

> "You treat the LLM like a swappable microservice. In software engineering, you can swap Postgres for MySQL and the application logic barely changes. LLMs don't work that way. Switching from GPT-4 to Claude to Llama changes the system's behavior in ways that break your prompts, your evaluation scores, and your edge case handling."
> — The AI Engineer Guide

---

## Checkpoint

- [ ] You can call both Anthropic and OpenAI APIs from a script
- [ ] You understand the difference between streaming and non-streaming
- [ ] You've seen how the same prompt produces different results across models
- [ ] Your API keys are in environment variables, not in code

---

## Resources

| Resource | What to Extract |
|----------|----------------|
| [Anthropic API quickstart](https://docs.anthropic.com/en/docs/quickstart) | SDK setup, first API call |
| [OpenAI quickstart](https://platform.openai.com/docs/quickstart) | SDK setup, first API call |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
