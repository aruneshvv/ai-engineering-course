# Week 03: Advanced Prompting + Structured Outputs

> **Phase 1 — Make an LLM Do Something Useful**
> Track 2: RAG & Retrieval

---

## Goal

Move from "the model usually gives the right answer" to "the model reliably produces the exact output format my application needs."

---

## Study

### DAIR.AI Prompt Engineering Guide (continued)

**[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** (~72K stars)

This week, focus on:
1. **Structured outputs** — JSON mode, function calling for formatting
2. **Prompt chaining** — Breaking complex tasks into sequential prompts
3. **Self-consistency** — Multiple reasoning paths, majority vote
4. **Prompt templates** — Parameterized prompts for production use

### Anthropic / OpenAI structured output docs

- Anthropic: Tool use for structured outputs
- OpenAI: JSON mode + structured outputs API

---

## Build

An invoice parser that:
1. Takes raw invoice text (messy, inconsistent formats)
2. Extracts: vendor name, date, line items, amounts, total
3. Returns a consistent JSON schema every time
4. Handles edge cases: missing fields return null, not hallucinated values
5. Uses prompt chaining: extract → validate → format

Test with 5 different invoice formats. Track how many produce valid, accurate JSON.

---

## Checkpoint

- [ ] Your invoice parser returns valid JSON on all 5 test inputs
- [ ] Missing fields return null, not hallucinated values
- [ ] You can explain prompt chaining and when it beats a single long prompt
- [ ] You've used structured output APIs (not just hoping the model returns JSON)

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | ~72K | Structured outputs, prompt chaining, self-consistency |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
