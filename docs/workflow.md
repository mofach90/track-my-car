# Claude Code field guide

Run shell commands from the project root in Zed. Slash commands go inside Claude Code. Install only the tools for the current phase. Skip an installation if already available.

## 1 · Discovery

In the terminal, install [Matt Pocock's skills](https://github.com/mattpocock/skills) for this project and start Claude Code:

~~~sh
npx skills@latest add mattpocock/skills --skill grill-me --skill grilling -a claude-code --copy -y
claude
~~~

This uses the skills CLI to copy both skills into local agent tooling. They are intentionally outside the Git allowlist. Check that both are available in Claude's skills list. The [grill-me entry point](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) calls grilling; do not start a second parallel interview.

Paste into Claude:

~~~text
/grill-me Read CLAUDE.md and docs/discovery/brief.md. Start with the first interview decision, one question per turn. Recommend an answer, explain the trade-off, and wait. Treat docs/discovery/requirements.md as hypotheses. Verify facts from primary sources. Do not design, code or edit files yet.
~~~

After the interview, in the SAME session:

~~~text
Summarize what we agreed, what the driver has not confirmed, and what only a bench test can answer. Show contradictions and proposed acceptance thresholds. Wait for my corrections. After I confirm, update docs/discovery/brief.md and docs/discovery/requirements.md with sanitized decisions, IDs and measurable scenarios. Leave unknowns explicit. Stop before architecture.
~~~

If ending early, request a sanitized checkpoint with unresolved questions and resume from it next time. Never imply that an interrupted interview is complete.

## 2 · Architecture after requirements approval

Install [Google EGM](https://github.com/google/elephant-goldfish-model) once in the terminal. Start a fresh session.

~~~sh
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
claude
~~~

Run these separately, approving the concept and each draft section as you proceed. Use the actual path Claude returns in the last command.

~~~text
/egm:egm-brainstorm Use docs/discovery/brief.md and docs/discovery/requirements.md. Compare configuration-only with the smallest extension needed for any proven gap. Trace each alert from physical trigger to recipient. Cover power, thermal limits, sleep, SIM failure, authorization, stale GPS, server outage, transport and access control, retention, operating cost, rollback and test evidence. Do not implement.
~~~

~~~text
/egm:egm-draft
~~~

~~~text
/egm:egm-review design_draft.md
~~~

The Elephant develops the design with context. Goldfish reviewers need fresh contexts and the written evidence. Resolve findings before approving. Save the approved design under docs/designs/ and add only its reviewed path and directory to .gitignore as exceptions. Do not publish working notes or review transcripts.

## 3 · Configuration or code?

Map each approved requirement to a native setting, a manual procedure, an experiment, or a demonstrated gap. Start with the bench plan. If native settings suffice, deliver sanitized configuration guidance, a recovery runbook and evidence. No custom application is required just to use this workflow.

For a proven gap, use [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack). In Claude Code, install the official adapter:

~~~text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
~~~

Restart Claude, run setup once, then replace the placeholders with one approved task:

~~~text
/pstack:setup-pstack
~~~

~~~text
/pstack:poteto-mode Address only <requirement ID and demonstrated gap>. Reproduce the failure using synthetic data. Define pass/fail and rollback first. Implement the smallest change, exercise the actual result, show evidence and remaining limitations, then stop. No production access, vehicle commands, commits or pushes.
~~~

## 4 · Publish the starter only

The distribution contains a clean first Git commit in a Git bundle. Clone it before interviewing. Inspect the initial files and author metadata. If desired, use your configured GitHub noreply address and run git commit --amend --reset-author --no-edit before the first push.

~~~sh
git log -1 --format=fuller
git ls-files
gh auth status
gh repo create fmc130-traccar --public --source=. --remote=origin --push
gh repo view --json url,visibility
~~~

If not signed in, use gh auth login first. Confirm the active account. The create command targets that personal account and publishes committed history. If the name already exists, stop and inspect it; do not force-push.
