# Week 23: Offensive Security + Deepteam

> **Phase 4 — Security, Red-Teaming & Production Hardening**
> Track 5: Security & Evaluation

---

## Goal

The offensive playbook. DeepEval tells you if your system works. Deepteam tells you how it breaks. Map your vulnerabilities to OWASP and NIST frameworks.

---

## Study

### confident-ai/deepteam

**[confident-ai/deepteam](https://github.com/confident-ai/deepteam)** (~1.4K stars, updated 2026)

The offensive playbook:
- **50+ vulnerabilities** categorized and documented
- **20+ attack methods** with implementations
- Maps to **OWASP, NIST, MITRE** frameworks

Focus on:
1. **Vulnerability categories** — Understand the taxonomy
2. **Attack methods** — How each vulnerability is exploited
3. **Mapping to standards** — How findings map to OWASP and NIST
4. **Combining with DeepEval** — DeepEval measures, Deepteam breaks

### How DeepEval and Deepteam work together

- **DeepEval** (Week 15): Tells you if your system works correctly under normal conditions
- **Deepteam** (this week): Tells you how your system breaks under adversarial conditions
- Together: comprehensive quality and security assurance

---

## Build

Run Deepteam against your systems:

1. Run the vulnerability scanner against your RAG pipeline
2. Run the vulnerability scanner against your agent
3. Map every finding to an OWASP category from Week 21
4. Prioritize: which vulnerabilities are highest risk for your specific use case?
5. Implement mitigations for your top 3 vulnerabilities

Create a security report for your system:
- Vulnerabilities found (with OWASP mapping)
- Attack methods that succeeded
- Mitigations implemented
- Residual risks acknowledged

---

## Checkpoint

- [ ] You've run Deepteam against your RAG and agent systems
- [ ] Findings are mapped to OWASP and NIST categories
- [ ] You've implemented mitigations for your top 3 vulnerabilities
- [ ] You have a security report documenting findings and mitigations

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [confident-ai/deepteam](https://github.com/confident-ai/deepteam) | ~1.4K | 50+ vulnerabilities, 20+ attack methods, OWASP/NIST mapping |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
