# Debt Collector

`debt-collector` is a Codex skill for finding technical debt worth deleting, then removing it carefully when asked.

It looks for dead code, stale tests, deprecated routes, old jobs, abandoned feature flags, unused compatibility layers, and expensive code paths that no longer earn their keep. It prefers candidates that are low risk, likely to reduce compute or operational cost, and easy to explain in a small patch.

The skill is intentionally skeptical. Static search is a lead, not proof. When a project has debugging, logs, metrics, or production-ops skills available, it uses them to check assumptions before recommending a removal. If the user asks to act on findings, it switches into implementation mode and works through the candidates one targeted patch at a time.

Findings are meant to be readable by someone who has not lived in the subsystem. Each one explains what the code does, why it is debt, who added or last changed it, when that happened, which commit or PR carried it, and what justification was found. It also checks the obvious ways a "dead" thing might still be intentional, such as example packages used as templates, replay shims, compatibility layers, fixtures, generated files, or deploy-only hooks.

## Install

Clone this repository into your Codex skills directory:

```sh
git clone https://github.com/swader/skills-debt-collector.git ~/.codex/skills/debt-collector
```

Then start a new Codex session so the skill is discovered.

## Example prompts

```text
Use $debt-collector to audit this repo and propose the top 5 kills.
```

```text
Act on the $debt-collector findings and start removing the first candidate.
```

```text
Apply the debt findings, but keep each patch small and well tested.
```

## Helper skills

The skill is stronger when these are installed:

- [`audit-code`](https://github.com/Swader/agent-skills-audit)
- [`be-thorough`](https://github.com/Swader/skill-be-thorough)
- [`clauditor`](https://github.com/Swader/clauditor)
- [`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins/blob/main/cursor-team-kit/skills/thermo-nuclear-code-quality-review/SKILL.md)
- A project-specific debugging or production-ops skill for logs, metrics, traces, and runtime checks

Final reports name which helper skills were available and which were missing. They include links when a canonical source is known.
