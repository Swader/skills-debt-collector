# Debt protocol

## Candidate ranking

Score candidates qualitatively. Do not pretend precision where there is none.

Default order:

1. Lowest risk.
2. Highest compute, cost, operational, or CI-time gain.
3. Highest line-count or conceptual reduction.

Use this shorthand in reports:

| Field | Meaning |
| --- | --- |
| Confidence | How strongly the evidence supports removal. |
| Risk | Compatibility, data, security, customer, or release risk. |
| Gain | Runtime cost, build/CI cost, operations, code size, or maintenance gain. |
| First patch | The smallest useful change that proves or captures the deletion. |

## Fast audit checklist

Use fast repo scans first, then verify only promising hits:

- Search for deprecation markers: `deprecated`, `legacy`, `temporary`, `todo`, `remove after`, `sunset`, `migration complete`, `old`, `v1`, `compat`.
- Inspect package and route registries for names that have no reachable callers.
- Compare test names and fixtures to removed features or old API shapes.
- Look for feature flags, env vars, cron jobs, queues, workflows, and webhooks with no current usage.
- Look for expensive code that runs on schedules, startup, indexing, polling, or broad scans.
- Check skipped tests and snapshots that pin obsolete behavior.

## Provenance checks

Every reported candidate needs a short origin story. The point is not blame; it is to understand whether the code solved a real problem that may still exist.

For each candidate, collect what you can quickly:

- `git log --follow -- <path>` for the commit that added or last materially changed the file.
- `git log --diff-filter=A --follow -- <path>` when supported, or inspect the earliest meaningful commit, to find why the code first entered the repo.
- `git blame <path>` for the specific stale branch, deprecated marker, skip, registry entry, or suspicious code.
- `git show --stat --summary <commit>` and `git show --name-only <commit>` to understand the surrounding change.
- If the commit subject includes a PR number, inspect that PR with the project's normal GitHub tooling when available. Capture the PR title, description summary, and any explicit rationale.
- Search nearby docs, comments, migration files, release notes, and task references for the reason the code exists.

Report:

- Author and date.
- Creation commit when found, plus the most recent material commit if different.
- Commit hash and subject for each cited commit.
- PR number/title/description summary when known.
- Stated reason, if found.
- Whether the provenance looks product-driven, migration/replay-driven, test/scaffold-driven, mechanical, or unknown.

If history is noisy, say so plainly. A repo-wide formatting commit, dependency update, or generated-file commit is usually not the real origin.

## Alternate-use checks

Do not call code junk until you have tried to disprove that conclusion.

Common false positives:

- Example or demo packages that are actually templates, scaffolds, package-boundary tests, documentation samples, or onboarding exercises.
- Deprecated Temporal/workflow/activity code kept for replay compatibility.
- Old routes, actions, or API fields kept for public clients, old product users, webhooks, mobile apps, or partner integrations.
- Migrations and rollback helpers kept because historical deploys may still run them in fresh environments.
- Generated artifacts, snapshot fixtures, schema sentinels, and tests that guard backwards compatibility.
- Deploy-only references in Helm, Terraform, CI, cron, worker queues, env vars, feature flags, or dynamic imports.

For example/demo/package candidates, explicitly check package names, README/docs, scaffolding scripts, templates, generators, workspace references, path aliases, tests, import sites, and release/task notes. The report must say whether the candidate is verifiably unused, intentionally reusable, or ambiguous.

## Runtime assumption checks

When a project-specific debugging or production-ops skill exists, use it to check assumptions such as:

- Has this endpoint, job, queue, or workflow run recently?
- Is this feature flag still enabled for anyone?
- Does traffic still hit this route or handler?
- Does any active customer, tenant, integration, or deployment config reference this path?
- Are old tests protecting compatibility that still matters?

Use bounded checks. If logs only go back 30 days, say that. Do not turn "no recent evidence" into "unused for years" unless the data actually supports that range.

## Finding report format

Use enough detail that a skeptical maintainer can understand and challenge the finding without rerunning the whole audit. Keep the language simple. Define subsystem terms when needed.

For each finding:

1. **Name and locations**: exact files, registries, routes, jobs, tests, or config.
2. **Plain-English summary**: what this code does in ordinary terms.
3. **The issue**: one direct sentence explaining why this is debt.
4. **Origin story**: author/date, commit, PR title/number if available, and stated justification or "not found".
5. **Evidence**: static evidence, runtime evidence, historical evidence, and what is missing.
6. **Could this be intentional?**: template/fixture/compat/replay/deploy/customer-contract checks and their results.
7. **Risk and blast radius**: what could break if removed.
8. **Benefit**: compute, CI, ops, line count, or mental-model reduction.
9. **First patch**: the smallest patch that proves the deletion path.
10. **Verdict**: `delete now`, `stage first`, `needs runtime proof`, or `do not delete yet`.

Avoid vague phrasing such as "seems unused" on its own. Say "I found no imports outside X, no package-script references, no docs claiming it is a template, and no deploy references; I did not check production telemetry because this is not a runtime path."

## Missing skill URLs

In final reports, list missing helper skills with canonical URLs only when the source is known from local metadata, project docs, or an installed skill's repository. Do not turn arbitrary GitHub search results into recommended install links.

- `audit-code`: `https://github.com/Swader/agent-skills-audit`
- `be-thorough`: `https://github.com/Swader/skill-be-thorough`
- `clauditor`: `https://github.com/Swader/clauditor`
- `thermo-nuclear-code-quality-review`: `https://github.com/cursor/plugins/blob/main/cursor-team-kit/skills/thermo-nuclear-code-quality-review/SKILL.md`

For project-specific debugging skills, do not use generic search links. Link to the project's own skill, runbook, or docs if one is known; otherwise report the missing capability without a URL.

## Implementation safety checklist

Before deleting:

- Re-read the code around each call site and registration point.
- Check generated files, public schemas, migrations, background jobs, CLI entry points, and config.
- Search for string-based references and dynamic imports.
- Check tests for intentionally pinned legacy behavior.
- Check logs/metrics if the removed path is reachable at runtime.
- Prefer small staged patches when runtime evidence is incomplete.

After deleting:

- Run focused tests and type/lint/build checks according to project instructions.
- Re-run static searches for leftover references.
- Re-run `audit-code` if available.
- Run `thermo-nuclear-code-quality-review` if available before finalizing implementation work.
