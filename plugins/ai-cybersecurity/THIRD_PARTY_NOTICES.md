# Third-party notices

This plugin bundles material from the sources below. Each keeps its own license.

| Material | Source | License | Changes |
|---|---|---|---|
| `skills/secure-coding/` (SKILL.md and references, except `references/hardening-guide.md`) | https://github.com/agamm/claude-code-owasp, commit 1ae29cb | MIT, see `licenses/claude-code-owasp-MIT.txt` | Skill renamed to secure-coding, description and scope section changed, hardening guide added |
| `skills/secure-coding/references/hardening-guide.md`, `agents/security-auditor.md`, `references/security-checklist.md` | https://github.com/addyosmani/agent-skills, commit 301b02b | MIT, see `licenses/agent-skills-MIT.txt` | The hardening guide is the body of the upstream security-and-hardening skill. The agent's usage notes now point to this plugin's skills and to the optional `ai-cybersecurity-engineering` plugin. |
| `skills/ai-cybersecurity/references/owasp-genai/` | OWASP GenAI Security Project, https://genai.owasp.org/ | CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0/ | Combined Markdown edition split into one file per document |

OWASP material is used under CC BY-SA 4.0; adaptations of it must stay under the same license. Inclusion here does not imply endorsement by OWASP or the authors.

From version 2.0.0 the rest of the agent-skills engineering pack lives in the separate, optional `ai-cybersecurity-engineering` plugin. The copies of the upstream repositories that used to sit under `vendor/`, and the upstream hooks that were never wired, were removed; only their license texts are kept, in `licenses/`.
