# Week 02: Prompt Engineering Fundamentals

> **Phase 1 — Make an LLM Do Something Useful**
> Track 2: RAG & Retrieval

---

## Goal

Learn production prompt engineering. Not ChatGPT tricks — controlling model behavior reliably, repeatedly, at scale.

> "Engineers who rush past prompt engineering spend months debugging problems that were prompt problems all along."
> — The AI Engineer Guide

---

## Study

### Primary: DAIR.AI Prompt Engineering Guide

**[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** (~72K stars, updated 2025–26)

This is the prompting prerequisite. Don't read it front to back. Go straight to:

1. **Chain-of-thought (CoT)** — Making the model show its reasoning
2. **ReAct** — Reasoning + Acting pattern (the prompting patterns RAG depends on)
3. **Few-shot prompting** — Controlling output format with examples
4. **System prompts** — Setting behavior boundaries

Skip the intro if you already call LLM APIs. Bookmark and revisit, don't read front to back.

### Key concepts to internalize

- Zero-shot vs few-shot — when each works
- Chain-of-thought — why "let's think step by step" changes output quality
- System vs user messages — what goes where and why
- Temperature and its real effect on output distribution

---

## Build

A classification pipeline that:
1. Takes a customer support message
2. Classifies it into categories (billing, technical, general)
3. Extracts key entities (product name, issue type)
4. Returns structured JSON consistently

Build it 3 ways:
- Zero-shot (just instructions)
- Few-shot (with examples)
- Chain-of-thought (reasoning before answering)

Compare the consistency and accuracy of each.

---

## Checkpoint

- [ ] You can explain when to use few-shot vs zero-shot
- [ ] Your classification pipeline returns valid JSON on 9/10 inputs
- [ ] You understand why chain-of-thought improves accuracy on reasoning tasks
- [ ] You've read the CoT and ReAct sections of the DAIR.AI guide

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | ~72K | Chain-of-thought, ReAct, few-shot, system prompts |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
