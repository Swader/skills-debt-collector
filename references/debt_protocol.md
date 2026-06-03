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

## Runtime assumption checks

When a project-specific debugging or production-ops skill exists, use it to check assumptions such as:

- Has this endpoint, job, queue, or workflow run recently?
- Is this feature flag still enabled for anyone?
- Does traffic still hit this route or handler?
- Does any active customer, tenant, integration, or deployment config reference this path?
- Are old tests protecting compatibility that still matters?

Use bounded checks. If logs only go back 30 days, say that. Do not turn "no recent evidence" into "unused for years" unless the data actually supports that range.

## Missing skill URLs

In final reports, list missing helper skills with canonical URLs only when the source is known from local metadata, project docs, or an installed skill's repository. Do not turn arbitrary GitHub search results into recommended install links.

- `audit-code`: `https://github.com/Swader/agent-skills-audit`
- `be-thorough`: `https://github.com/Swader/skill-be-thorough`
- `clauditor`: `https://github.com/Swader/clauditor`
- `thermo-nuclear-code-quality-review`: use the local Codex skill when installed. If it is missing and no canonical source is documented, report that no canonical public source was found instead of linking a similarly named repository.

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
