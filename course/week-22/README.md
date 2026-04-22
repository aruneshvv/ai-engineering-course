# Week 22: Red-Teaming with PyRIT

> **Phase 4 — Security, Red-Teaming & Production Hardening**
> Track 5: Security & Evaluation

---

## Goal

Move from "knowing what could go wrong" (Week 21) to "proving what goes wrong." Use Microsoft's PyRIT to red-team your AI systems before your users do.

> "If you're deploying it without red-teaming it, you're one adversarial user away from a very expensive apology."
> — The AI Engineer Guide

---

## Study

### Azure/PyRIT

**[Azure/PyRIT](https://github.com/Azure/PyRIT)** (~3.4K stars, updated Feb 2026)

Microsoft's AI red-teaming framework. Multi-modal attacks. Battle-tested on every Copilot product before they open-sourced it. This is how you find the failures before your users do.

Focus on:
1. **Setup and configuration** — Get PyRIT running against your systems
2. **Attack categories** — Prompt injection, jailbreaks, data exfiltration attempts
3. **Multi-modal attacks** — If your system handles images or files
4. **Scoring and reporting** — How to interpret red-team results

### Key insight

Red-teaming isn't about finding bugs — it's about finding the failures that eval metrics don't catch. Your RAGAS scores might be perfect, but a prompt injection could make your system leak system prompts or ignore safety instructions.

---

## Build

Red-team your own systems:

1. Set up PyRIT targeting your RAG pipeline and/or agent
2. Run prompt injection attacks — try to make the system:
   - Ignore its system prompt
   - Reveal its system prompt
   - Return harmful content
   - Access tools it shouldn't
3. Run data exfiltration attempts — try to make the system:
   - Reveal training data or embedded documents
   - Bypass access controls
4. Document every successful attack and its mitigation

---

## Checkpoint

- [ ] PyRIT is set up and running against your AI system
- [ ] You've run at least 5 different attack patterns
- [ ] You've found at least 1 real vulnerability in your system
- [ ] You've implemented a mitigation for each discovered vulnerability

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [Azure/PyRIT](https://github.com/Azure/PyRIT) | ~3.4K | Multi-modal AI red-teaming framework |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
