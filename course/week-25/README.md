# Week 25: Production Deployment + Monitoring

> **Phase 5 — Ship It**
> Track 4: Hardware & Inference (partial) + Production

---

## Goal

Deploy an AI feature that handles real traffic. Everything before this was practice. This phase is production: real users, real consequences.

> "The difference between months 3-4 and months 5-6 is everything that happens when real users touch your system: error handling, cost tracking, latency monitoring, feedback loops, edge cases you didn't think of."
> — The AI Engineer Guide

---

## Study

### If deploying behind hosted APIs (Anthropic, OpenAI)

Focus on monitoring and cost optimization:
- **[Langfuse](https://langfuse.com/)** or **[Helicone](https://helicone.ai/)** — Observability for LLM applications. Track costs, latency, token usage.
- **Prompt caching** — Reduce costs for repeated context patterns
- **Latency profiling** — Find bottlenecks in your pipeline (not the model)

### If self-hosting open-weight models

This is where Track 4 becomes mandatory:

- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** (~75K stars, Mar 2026) — Deploy a model, measure throughput, understand continuous batching. Start here.
- **[sgl-project/mini-sglang](https://github.com/sgl-project/mini-sglang)** (~1K stars, Dec 2025) — Walk through the request lifecycle from prompt to token output. This is how you understand what vLLM does under the hood.
- **[vllm-project/llm-compressor](https://github.com/vllm-project/llm-compressor)** (~2.9K stars, Mar 2026) — HuggingFace model to optimized vLLM deployment. Run W4A16 or FP8 quantization on one model. Understand the tradeoff between model size, speed, and quality.

### Reference projects

- **[Anthropic's quickstarts repo](https://github.com/anthropics/anthropic-quickstarts)** — Deployable reference projects if you need a starting point
- Set up error handling, cost tracking, and latency monitoring from day 1

---

## Build

Deploy your best project from this course to production:

1. **Deploy the system** — Your RAG pipeline or agent, accessible via a URL
2. **Add monitoring:**
   - Request logging (inputs, outputs, latency)
   - Cost tracking (tokens used, API costs)
   - Error tracking (failures, timeouts, hallucination flags)
3. **Add observability:**
   - Langfuse or Helicone integration
   - Dashboard showing key metrics
4. **Security testing before ship:**
   - Run PyRIT one more time on the deployed version
   - Verify OWASP mitigations work in production

### If self-hosting (Track 4 path)

Deploy a 7B model with vLLM:
- Measure tokens/second at batch size 1 vs 32
- Explain why they differ
- Bonus: explain what PagedAttention does for concurrent requests

---

## Checkpoint

- [ ] Your system is deployed and accessible via a URL
- [ ] Monitoring is in place: request logs, cost tracking, error tracking
- [ ] You've run security tests on the deployed version
- [ ] You can show latency, cost, and quality metrics on a dashboard

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | ~75K | Model serving, throughput measurement, continuous batching |
| [sgl-project/mini-sglang](https://github.com/sgl-project/mini-sglang) | ~1K | Request lifecycle from prompt to token output |
| [vllm-project/llm-compressor](https://github.com/vllm-project/llm-compressor) | ~2.9K | Model quantization: W4A16, FP8 |
| [Langfuse](https://langfuse.com/) | N/A | LLM observability and monitoring |
| [Helicone](https://helicone.ai/) | N/A | LLM cost tracking and analytics |
| [Anthropic quickstarts](https://github.com/anthropics/anthropic-quickstarts) | N/A | Deployable reference projects |

### Hardware & Inference — Reference Only

These are valuable but not required for deployment. Come back when you hit a cost ceiling or latency wall.

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [xlite-dev/LeetCUDA](https://github.com/xlite-dev/LeetCUDA) | ~10K | GPU programming with 200+ CUDA kernels (for optimization) |
| [xlite-dev/Awesome-LLM-Inference](https://github.com/xlite-dev/Awesome-LLM-Inference) | ~5K | Papers-with-code for every inference technique |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
