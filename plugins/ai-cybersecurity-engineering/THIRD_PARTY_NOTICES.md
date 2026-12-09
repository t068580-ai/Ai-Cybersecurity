# Third-party notices

| Material | Source | License | Changes |
|---|---|---|---|
| `skills/`, `agents/`, `commands/`, `references/` | https://github.com/addyosmani/agent-skills, commit 301b02b | MIT, see `licenses/agent-skills-MIT.txt` | The security-and-hardening skill was merged into `secure-coding`, which ships in the `ai-cybersecurity` plugin, and references to it were renamed. Commands moved from `.claude/commands/` to `commands/` and were renamed with a `sec-` prefix (for example `/review` is now `/sec-review`) so they do not clash with Claude Code's built-in commands; they call skills by this plugin's name. Upstream hooks and the rest of the upstream repository are not included. |

This plugin is the optional engineering add-on to `ai-cybersecurity`. Some skills and `/sec-ship` use the `secure-coding` skill and the `security-auditor` agent from that plugin.
