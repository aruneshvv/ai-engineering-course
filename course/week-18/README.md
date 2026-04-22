# Week 18: Training, Tokenization & Fine-Tuning Decisions

> **Phase 3 — Understand the Machine**
> Track 1: LLM Fundamentals

---

## Goal

Understand tokenization, the training process, and when fine-tuning makes sense vs when better prompting is the answer.

---

## Study

### Raschka's LLMs-from-scratch — Chapter 2

**[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** (~89K stars)

- **Chapter 2: Tokenization** — How text becomes tokens, why tokenization affects everything downstream. This is the core chapter that explains why the same text costs different amounts across models.

### mlabonne/llm-course — LLM Engineer track

**[mlabonne/llm-course](https://github.com/mlabonne/llm-course)** (~76K stars, updated 2025–26)

Go straight to The LLM Engineer track (RAG, deployment, prompt engineering). Skip The LLM Scientist track unless you plan to fine-tune models yourself. Run the quantization notebook either way — understanding the size/speed/quality tradeoff matters for deployment decisions.

### When to fine-tune (and when not to)

From the guide:

> **Fine-tune when:** (1) you need consistent behavior across thousands of similar inputs and prompt engineering can't hold the pattern, (2) you need to reduce latency by distilling a large model's behavior into a smaller one, (3) you have domain-specific language the base model consistently mishandles, or (4) you need to reduce cost at scale by moving from a frontier model to a fine-tuned smaller model.

> **Don't fine-tune when:** you have fewer than 500 high-quality examples, the behavior you want can be achieved with better prompting, or you're still iterating on what "good output" looks like. Fine-tuning locks in behavior. Make sure it's the right behavior first.

---

## Build

1. **Tokenization exercise:** Take the same text and tokenize it with different models' tokenizers. Compare token counts and how they split words differently.
2. **Quantization notebook:** Run the quantization notebook from mlabonne/llm-course. Understand the tradeoff between model size, speed, and quality.
3. **Fine-tuning decision framework:** Take 3 use cases from your work and evaluate each against the fine-tune vs prompt decision criteria above. Document your reasoning.

---

## Checkpoint

- [ ] You understand how tokenization affects prompt costs and context limits
- [ ] You've run a quantization example and can explain the size/speed/quality tradeoff
- [ ] You can articulate when to fine-tune vs when to improve prompting
- [ ] You understand why the same text has different token counts across models

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ~89K | Chapter 2: tokenization |
| [mlabonne/llm-course](https://github.com/mlabonne/llm-course) | ~76K | LLM Engineer track, quantization notebook |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
