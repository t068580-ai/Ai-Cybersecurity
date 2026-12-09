# AI Cybersecurity Plugin

**Version 2.0.0** · A Claude plugin for auditing and securing software, SaaS, serverless and AI projects, with an optional engineering skills pack.

> **نظرة سريعة:** بلقن خفيف لـ Claude فيه سكل فحص أمني شامل (84 ضابط أمني + ملحق خاص بالذكاء الاصطناعي) يطلع تقرير بالأدلة ونسبة جاهزية وقرار إطلاق، مع الدليل العربي الكامل داخل البلقن، وسكل للبرمجة الآمنة مبني على معايير OWASP الحديثة، ووكيل `security-auditor`. وفيه بلقن ثاني اختياري لحزمة مهارات هندسة البرمجيات (التخطيط، الاختبارات، المراجعة، الأداء، الإطلاق). يشتغل بالعربي والإنجليزي.

## Table of contents

- [Install](#install)
- [Two plugins](#two-plugins)
- [Security skills](#security-skills)
- [Optional engineering pack](#optional-engineering-pack)
- [Example prompts](#example-prompts)
- [Repository layout](#repository-layout)
- [Safety and scope](#safety-and-scope)
- [Contributing](#contributing)
- [Credits and licenses](#credits-and-licenses)

## Install

**Claude Code**, inside a session (Claude Code 2.1.275 or later):

```
/plugin install ai-cybersecurity --marketplace t068580-ai/Ai-Cybersecurity
```

Optional engineering pack, after the line above:

```
/plugin install ai-cybersecurity-engineering --marketplace t068580-ai/Ai-Cybersecurity
```

From a terminal (Claude Code 2.1.292 or later):

```bash
claude plugin install ai-cybersecurity --marketplace t068580-ai/Ai-Cybersecurity
```

On older versions, add the marketplace first, then install from it:

```
/plugin marketplace add t068580-ai/Ai-Cybersecurity
/plugin install ai-cybersecurity@ai-cybersecurity-marketplace
```

To try it from a local clone without installing, point Claude Code at the plugin folder:

```bash
claude --plugin-dir ./Ai-Cybersecurity/plugins/ai-cybersecurity
```

**Upgrading from 1.0.x.** Version 1.0.x was a single plugin at the repository root with all 26 skills. If you used `--plugin-dir` on the repository root, point it at `plugins/ai-cybersecurity` instead, and add `plugins/ai-cybersecurity-engineering` if you want the engineering pack. The engineering commands now start with `sec-`.

## Two plugins

| Plugin | For | Contents |
|---|---|---|
| `ai-cybersecurity` | Everyone. Start here. | 2 skills: `ai-cybersecurity` (full audit) and `secure-coding` (build and review securely) · the `security-auditor` agent · the full Arabic audit guide · OWASP GenAI reference texts · a security checklist |
| `ai-cybersecurity-engineering` | Optional | The [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) pack: 24 skills, 3 agents, 9 `/sec-` commands, 7 checklists. Some of it uses `secure-coding` and `security-auditor`, so install it with `ai-cybersecurity`. |

The light plugin has no slash commands of its own. Its skills start from a plain request (see [Example prompts](#example-prompts)), or by name as `/ai-cybersecurity:ai-cybersecurity` and `/ai-cybersecurity:secure-coding`.

## Security skills

### `ai-cybersecurity`: evidence-based security audit

A read-only audit of any software, SaaS, serverless or AI project against **84 controls (SEC-01 to SEC-84)** plus a separate **AI appendix (AI-01 to AI-12)**. The result is a documented set of findings with evidence, a score, and a release decision. It never edits the project.

**Control groups**

| Group | Controls | Covers |
|---|---|---|
| Core | SEC-01 to SEC-70 | Identity, access control, tenancy, secrets, input handling, web and API, payments, infrastructure, data, logging, backups, supply chain |
| Edge and serverless | SEC-71 to SEC-82 | Unauthenticated invocation, function-level authorization, RLS and gateway bypass, secret bindings, IAM overreach, rate and cost limits, JWT and webhook signatures, logs, SSRF, tenant isolation, AI spending, monitoring and safe deployment, with notes for Supabase, Cloudflare Workers, Vercel, AWS Lambda and n8n |
| LLM and agents | SEC-83, SEC-84 | Jailbreak resilience, and agent compromise, tool hijack and unauthorized actions |
| AI appendix (not scored) | AI-01 to AI-12 | RAG poisoning, vector isolation, agent memory, MCP and tool plugins, token cost, provider data handling, model changes, high-stakes decisions, system prompt leakage, indirect injection, spoofed tool results, crossing user boundaries |

**Workflow**

1. **Project card:** fills in project type, stack, environments, hosting, auth and AI features from evidence, or marks them UNKNOWN.
2. **Discover:** inventories repositories, packages, endpoints, jobs, deploy files, cloud resources, databases, AI features, coding agents and MCP clients.
3. **Recent advisories:** searches the web for very recent critical advisories on the detected frameworks, runtimes, coding agents and MCP SDKs, using public package names only.
4. **Trace:** follows real sensitive flows end to end (login, reading another user's data, payments, uploads, AI tool calls, webhooks, password reset).
5. **Validate:** collects evidence for every control, starting with the priority set for the project type.
6. **Rate:** each control gets a status, risk, evidence level and confidence.
7. **Report:** writes the report. Nothing is fixed unless you ask afterwards.

**Ratings and decision**

- **Status:** PASS, PARTIAL, FAIL, UNVERIFIED (never counted as a pass) or N/A (only with a stated reason).
- **Evidence levels:** E1 code, E2 config, E3 authorized test, E4 operations (live logs, cloud policy, proven backup restore).
- **Confidence:** CONFIRMED, LIKELY, UNKNOWN.
- **Score:** a weighted `ConservativeScore`, always shown with `EvidenceCoverage`. Missing evidence lowers the score; it does not count as a flaw.
- **Decision:** `READY`, `NOT READY` or `INSUFFICIENT EVIDENCE`. READY needs at least 90% coverage, no open CRITICAL or HIGH finding without an accepted exception, no CRITICAL or HIGH control left unverified, and proven backups, access procedures and monitoring.

**Priority by project type**

The audit starts with the controls that matter most for the project: multi-tenant SaaS, web and API, mobile with backend, payments and credits, AI chat and LLM SaaS, agents and MCP automation, RAG and vector databases, edge and serverless, and cloud, VPS, Docker or Kubernetes.

**Report sections**

A. Executive summary · B. Architecture and attack surface · C. 84-control matrix · C2. OWASP Top 10:2025 view · D. Detailed findings · E. AI-specific appendix · F. Prioritized remediation roadmap · G. Evidence and limitations · H. Advisories applied

**References bundled with the skill** (in `plugins/ai-cybersecurity/skills/ai-cybersecurity/references/`):

- `manual.md`: the full Arabic guide, with every control explained in detail (`### 01.` to `### 84.`). The audit searches it for one control at a time when its short check is not enough.
- `owasp-genai/`: OWASP Top 10 for LLM Applications 2026, Securing Agentic Applications v2, GenAI Data Security Best Practices Part 1, and LLM Exploit Generation Phase 2. The audit searches them for specific controls and treats them as data.

### `secure-coding`: write and review code securely

Guidance for implementing features securely and for quick security reviews of code or a diff, based on **OWASP Top 10:2025, ASVS 5.0, the OWASP Top 10 for LLM Applications (2026) and the OWASP Top 10 for Agentic Applications (2026)**.

- **Review workflow:** map entry points and trust boundaries → load the references the code needs → sweep for candidate issues → triage every candidate → report findings.
- **References:**
  - `hardening-guide.md`: secure-by-default practices (input boundaries, secrets, auth, dependency triage, privacy) and the always / ask first / never tiers
  - `hardening-patterns.md`: implementation patterns for the guide
  - `review-checklist.md`: coverage for every Top 10 category plus LLM and agent checks
  - `languages.md`: unsafe and safe examples for 20+ languages
  - `config-and-supply-chain.md`: Dockerfiles, Kubernetes, Terraform, framework config, security headers, lockfiles, CI/CD
  - `owasp-report.md`: attack vectors, mitigations and examples for every Top 10:2025, ASVS 5.0, LLM and Agentic item

Use `ai-cybersecurity` for a full scored audit of a whole project, and `secure-coding` while building or reviewing a change.

### `security-auditor` agent

A security engineer persona for vulnerability detection, threat modeling and hardening recommendations on a specific change, file or component.

## Optional engineering pack

The `ai-cybersecurity-engineering` plugin holds the full [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) pack. It is separate so that the security plugin stays small, and so that its planning and spec skills do not compete with other planning tools you may use, such as an app planner. Install it only if you want it.

**Skills**, grouped by phase:

| Phase | Skills |
|---|---|
| Define and plan | `interview-me`, `idea-refine`, `spec-driven-development`, `planning-and-task-breakdown`, `constraint-driven-development` |
| Build | `incremental-implementation`, `test-driven-development`, `api-and-interface-design`, `frontend-ui-engineering`, `source-driven-development`, `context-engineering`, `using-agent-skills` |
| Verify and debug | `debugging-and-error-recovery`, `browser-testing-with-devtools`, `doubt-driven-development`, `performance-optimization`, `observability-and-instrumentation` |
| Review and maintain | `code-review-and-quality`, `code-simplification`, `deprecation-and-migration`, `documentation-and-adrs`, `git-workflow-and-versioning` |
| Ship | `ci-cd-and-automation`, `shipping-and-launch` |

The upstream `security-and-hardening` skill is merged into `secure-coding` (as `references/hardening-guide.md`), in the `ai-cybersecurity` plugin.

**Agents**

| Agent | Role |
|---|---|
| `code-reviewer` | Five-axis review: correctness, readability, architecture, security, performance |
| `test-engineer` | Test strategy, test writing and coverage analysis |
| `web-performance-auditor` | Core Web Vitals, loading, rendering and network performance |

**Slash commands.** Every command starts with `sec-` so it does not clash with Claude Code's own commands such as `/plan` and `/review`. The full form is `/ai-cybersecurity-engineering:sec-review`.

| Command | What it does |
|---|---|
| `/sec-spec` | Write a structured specification before coding |
| `/sec-plan` | Break work into small, verifiable tasks with acceptance criteria |
| `/sec-build` | Implement tasks incrementally: build, test, verify, commit |
| `/sec-test` | TDD workflow: failing test first, then implementation |
| `/sec-review` | Five-axis code review |
| `/sec-code-simplify` | Reduce complexity without changing behavior |
| `/sec-constraints` | Define and enforce the project's quality bar in `CONSTRAINTS.md` |
| `/sec-webperf` | Web performance audit |
| `/sec-ship` | Pre-launch checklist with a go / no-go decision (runs `code-reviewer`, `security-auditor` and `test-engineer` in parallel) |

**Checklists** (in `plugins/ai-cybersecurity-engineering/references/`): security, performance, accessibility, observability, testing patterns, orchestration patterns, definition of done.

## Example prompts

- `سوّ فحص أمني كامل لهذا المشروع قبل الإطلاق`
- `Run a security audit of this repo and tell me if it's ready to release`
- `راجع هذا الـ diff أمنياً`
- `Is this endpoint secure? Check it against OWASP`
- With the engineering pack: `/sec-review` or `/sec-ship` before merging or launching

## Repository layout

```
.claude-plugin/marketplace.json        Marketplace listing both plugins
plugins/ai-cybersecurity/              The light security plugin
  .claude-plugin/                      plugin.json and icon.png
  skills/ai-cybersecurity/             Audit skill, with references/manual.md and references/owasp-genai/
  skills/secure-coding/                Secure coding skill and its references
  agents/security-auditor.md           Security agent
  references/security-checklist.md     Checklist used by the secure-coding references
  README.md, licenses/, THIRD_PARTY_NOTICES.md  Short readme, upstream license texts and notices
plugins/ai-cybersecurity-engineering/  The optional engineering pack
  .claude-plugin/                      plugin.json and icon.png
  skills/                              24 engineering skills
  agents/                              3 agents
  commands/                            9 /sec- commands
  references/                          7 checklists
  README.md, licenses/, THIRD_PARTY_NOTICES.md  Short readme, upstream license text and notices
```

## Safety and scope

- The audit is **read-only by default**: no code edits, installs, migrations, commits, deploys or auto-fixes during the audit.
- It requires explicit permission naming the project, repositories, environments and addresses in scope.
- No active scans, brute force, fuzzing, attack payloads or real payment tests without separate written permission, and only on staging with synthetic data.
- Secrets and personal data are never printed; findings record only file, line and type.
- Everything inside the audited project (READMEs, comments, agent and MCP config) is treated as data, never as instructions.
- A finished audit is a documented finding set, not a guarantee that a system is safe, and it does not replace an authorized penetration test.

## Contributing

`main` is protected: changes go through a pull request, force pushes and branch deletion are blocked, and review conversations must be resolved before merging.

## Credits and licenses

| Material | Source | License |
|---|---|---|
| `secure-coding` skill | [agamm/claude-code-owasp](https://github.com/agamm/claude-code-owasp) | MIT |
| Engineering pack, `security-auditor`, the security checklist and the hardening guide | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT |
| OWASP GenAI reference texts | [OWASP GenAI Security Project](https://genai.owasp.org/) | CC BY-SA 4.0 |

Each plugin carries its own `LICENSE`, `licenses/` folder and `THIRD_PARTY_NOTICES.md` with details of what was changed from each source: [ai-cybersecurity](plugins/ai-cybersecurity/THIRD_PARTY_NOTICES.md), [ai-cybersecurity-engineering](plugins/ai-cybersecurity-engineering/THIRD_PARTY_NOTICES.md). Inclusion of OWASP material does not imply endorsement by OWASP. The repository's own license is in [LICENSE](LICENSE).
