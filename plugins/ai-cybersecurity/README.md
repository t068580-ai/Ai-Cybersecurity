# ai-cybersecurity

A light Claude plugin for securing software, SaaS, serverless and AI projects. It has two skills and one agent:

- **`ai-cybersecurity`**: a read-only, evidence-based security audit against 84 controls (SEC-01 to SEC-84) plus an AI appendix (AI-01 to AI-12). It writes a report with a score, evidence coverage and a release decision, and never edits the project. The full Arabic guide is bundled in `skills/ai-cybersecurity/references/manual.md`.
- **`secure-coding`**: guidance for building and reviewing code securely, based on OWASP Top 10:2025, ASVS 5.0 and the OWASP Top 10 for LLM and Agentic Applications (2026).
- **`security-auditor`** agent: a security-focused review of a change, file or component.

Ask in plain words, in Arabic or English, for example "Run a security audit of this repo" or "راجع هذا الـ diff أمنياً".

Install in Claude Code:

```
/plugin install ai-cybersecurity --marketplace t068580-ai/Ai-Cybersecurity
```

The engineering skills pack is a separate, optional plugin: `ai-cybersecurity-engineering`. Sources and licences are in `THIRD_PARTY_NOTICES.md`. More detail: https://github.com/t068580-ai/Ai-Cybersecurity
