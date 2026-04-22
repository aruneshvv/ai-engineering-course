# Week 21: OWASP Top 10 for LLM Applications

> **Phase 4 — Security, Red-Teaming & Production Hardening**
> Track 5: Security & Evaluation

---

## Goal

Learn the threat model every production AI system gets measured against. If you're shipping AI to users, this is the checklist your security team will hand you.

> "A year ago, AI evaluation was a nice-to-have that teams skipped to ship faster. Then OWASP published a Top 10 for AI Agents. Microsoft battle-tested PyRIT against every Copilot product before open-sourcing it. Evaluation went from optional to mandatory in twelve months."
> — The AI Engineer Guide

---

## Study

### OWASP Top 10 for LLM Applications

**[OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)** — Essential reading

Read the full document, not a summary. This covers:
1. **Prompt injection** — Direct and indirect
2. **Training data poisoning**
3. **Model denial of service**
4. **Supply chain vulnerabilities**
5. **Sensitive information disclosure**
6. **Insecure output handling**
7. **Excessive agency** — Agents with too many permissions
8. **Overreliance** — Users trusting AI output without verification
9. **Model theft**
10. **Insecure plugin design**

For each vulnerability, understand:
- What it is
- How it applies to your RAG and agent systems
- What mitigations exist

---

## Build

Audit your own systems against the OWASP checklist:

1. Take your RAG system from Phase 1 and your agent from Phase 2
2. Go through each of the 10 vulnerabilities
3. For each one: Is your system vulnerable? How?
4. Document findings in a simple table: vulnerability | applies? | severity | mitigation

Focus especially on:
- **Prompt injection:** Can a user craft input that makes your RAG system ignore its instructions?
- **Excessive agency:** Does your agent have access to tools it shouldn't?
- **Insecure output handling:** Does your system sanitize LLM output before displaying it?

---

## Checkpoint

- [ ] You've read the full OWASP Top 10 for LLM Applications
- [ ] You've audited your RAG system and agent against all 10 vulnerabilities
- [ ] You can explain prompt injection (direct and indirect) and your mitigation strategy
- [ ] You've documented at least 3 real vulnerabilities in your own systems

---

## Resources

| Resource | What to Extract |
|----------|----------------|
| [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Full threat model — read the whole document |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
