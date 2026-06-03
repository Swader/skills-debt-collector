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

In final reports, list missing helper skills with URLs. Prefer canonical repository URLs if known from local metadata. If not known, use a search URL:

- `audit-code`: `https://github.com/search?q=audit-code+codex+skill&type=repositories`
- `be-thorough`: `https://github.com/search?q=be-thorough+codex+skill&type=repositories`
- `clauditor`: `https://github.com/search?q=clauditor+codex+skill&type=repositories`
- `thermo-nuclear-code-quality-review`: `https://github.com/search?q=thermo-nuclear-code-quality-review+codex+skill&type=repositories`

For project-specific debugging skills, include the missing skill name and a best-effort project or GitHub search URL.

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
