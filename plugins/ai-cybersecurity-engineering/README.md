# ai-cybersecurity-engineering

An optional add-on to the `ai-cybersecurity` plugin. It holds the [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) engineering pack: 24 skills for specs, planning, test-driven development, debugging, review, performance and launch; the `code-reviewer`, `test-engineer` and `web-performance-auditor` agents; and 7 checklists.

Its 9 commands start with `sec-` so they do not clash with Claude Code's own commands: `/sec-spec`, `/sec-plan`, `/sec-build`, `/sec-test`, `/sec-review`, `/sec-code-simplify`, `/sec-constraints`, `/sec-webperf` and `/sec-ship`.

Some of it uses the `secure-coding` skill and the `security-auditor` agent from `ai-cybersecurity`, so install both:

```
/plugin install ai-cybersecurity --marketplace t068580-ai/Ai-Cybersecurity
/plugin install ai-cybersecurity-engineering --marketplace t068580-ai/Ai-Cybersecurity
```

Sources and licences are in `THIRD_PARTY_NOTICES.md`. More detail: https://github.com/t068580-ai/Ai-Cybersecurity
