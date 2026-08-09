# Debt Collector

`debt-collector` is a Codex skill for finding technical debt worth deleting, then removing it carefully when asked.

It looks for dead code, tests that mirror implementation or duplicate stronger coverage, test-only production seams, invalid state models, deprecated routes, old jobs, abandoned feature flags, unused compatibility layers, and expensive code paths that no longer earn their keep. It prefers candidates that are low risk, likely to reduce compute or operational cost, and capable of producing a coherent simplification.

The skill is intentionally skeptical. Static search is a lead, not proof. It uses project-specific debugging, logs, metrics, or production-ops skills when a candidate needs runtime proof. If the user asks to act on findings, it switches into implementation mode and works through the candidates one coherent patch at a time.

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
Apply the debt findings, but keep each patch coherent and behavior-tested.
```

## Optional helpers

Project-specific debugging or production-ops skills can supply logs, metrics, traces, and runtime checks when a candidate needs them. Generic audit and review skills may supplement complex or high-risk removals, but they are optional and must not replace the debt-specific ranking or report format.
