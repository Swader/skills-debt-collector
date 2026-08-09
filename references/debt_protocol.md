# Debt protocol

## Candidate ranking

Score candidates qualitatively. Do not pretend precision where there is none.

Default order:

1. Lowest risk.
2. Highest compute, cost, operational, or CI-time gain.
3. Highest line-count or conceptual reduction, including invalid states and test-only seams eliminated.

Use this shorthand in reports:

| Field | Meaning |
| --- | --- |
| Confidence | How strongly the evidence supports removal. |
| Risk | Compatibility, data, security, customer, or release risk. |
| Gain | Runtime cost, build/CI cost, operations, code size, or maintenance gain. |
| First patch | The smallest coherent change that proves and completes the deletion. |

## Fast audit checklist

Use fast repo scans first, then verify only promising hits:

- Search for deprecation markers: `deprecated`, `legacy`, `temporary`, `todo`, `remove after`, `sunset`, `migration complete`, `old`, `v1`, `compat`.
- Inspect package and route registries for names that have no reachable callers.
- Compare test names and fixtures to removed features or old API shapes.
- Look for feature flags, env vars, cron jobs, queues, workflows, and webhooks with no current usage.
- Look for expensive code that runs on schedules, startup, indexing, polling, or broad scans.
- Check skipped tests and snapshots that pin obsolete behavior.
- Find tests that mirror source tables, constants, algorithms, call order, private structure, or broad snapshots instead of observable behavior.
- Find test-only exports, wrappers, interfaces, factories, setters, injectable collaborators, and visibility changes.
- Find boolean flag combinations, nullable-field clusters, broad option bags, repeated validators, and defensive branches that reveal an over-permissive state model.

## Test-value sweep

Make each test answer: "What meaningful bug would escape if this test disappeared?"

A test earns its place when it uniquely protects at least one of:

- User-observable behavior or a public compatibility contract.
- A domain invariant or a security, data-integrity, authorization, or failure boundary.
- A known regression with a realistic counterexample.
- Integration between components where the contract itself is the behavior.

Treat a test as a removal candidate when it:

- Reads source text or syntax only to enforce an implementation shape already covered by the compiler, type checker, linter, or build.
- Copies a production table, constant, algorithm, or branch structure into its expectations.
- Pins private call order, mock choreography, helper boundaries, or snapshots that change during behavior-preserving refactors.
- Duplicates a stronger test without protecting a different boundary or failure.
- Constructs states that the domain model should make impossible.

Do not use "the test passes" as its justification. Identify the distinct behavior, realistic failure, overlapping coverage, and a meaningful counterexample that makes it fail. Architectural tests, generated-code drift checks, and compatibility snapshots can be valuable when they protect an explicit contract; name that contract instead of classifying them by shape alone.

In implementation mode, remove the unjustified test first and run the relevant suite. Then inspect production code for seams that no runtime caller or external contract needs. Delete those seams and simplify their callers in the same coherent change.

## Impossible-state tree shaking

Use "make impossible states unrepresentable" and "parse, don't validate" as design rules:

1. Enumerate the valid domain states and transitions. Separate trusted internal state from untrusted API, database, config, queue, and user input.
2. Parse each untrusted input at its boundary into a distinct, precise internal representation. Reject failure there; do not pass a broad partially valid object inward and repeatedly validate it.
3. Replace flag combinations, nullable-field clusters, stringly modes, and option bags with the language's simplest suitable sum/product types, tagged variants, value objects, or separate operations.
4. Change domain functions to accept only the valid representation. Make illegal combinations impossible to construct through normal code paths.
5. Follow the change to its conclusion: delete old types, validators, defensive branches, fallback states, obsolete errors, adapters, test builders, and tests for states that can no longer exist.

Do not mistake a type-only claim for a runtime boundary. Preserve parsing for untrusted or persisted data. Verify serialization, database, API, workflow replay, and public compatibility before deleting old representations. If a real external contract needs a transitional form, name the owner and removal condition; do not add an unowned conversion shim.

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
- Architecture tests or source-shape checks that protect an explicit build, layering, code-generation, or public compatibility contract.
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
9. **Test justification**: the distinct behavior and realistic failure protected, overlapping coverage, or why no test justifies its maintenance cost.
10. **State-model conclusion**: invalid states admitted today, the narrower representation, the boundary parser, and the downstream code that becomes deletable. Use `not applicable` when this is not a state-model finding.
11. **First patch**: the smallest coherent patch that proves and completes the deletion path.
12. **Verdict**: `delete now`, `stage first`, `needs runtime proof`, or `do not delete yet`.

Avoid vague phrasing such as "seems unused" on its own. Say "I found no imports outside X, no package-script references, no docs claiming it is a template, and no deploy references; I did not check production telemetry because this is not a runtime path."

## Implementation safety checklist

Before deleting:

- Re-read the code around each call site and registration point.
- Check generated files, public schemas, migrations, background jobs, CLI entry points, and config.
- Search for string-based references and dynamic imports.
- Check tests for intentionally pinned legacy behavior.
- For each test removal, name the meaningful failure it catches, check overlapping coverage, and distinguish explicit contracts from implementation shape.
- For each state-model change, locate every untrusted or persisted boundary that must parse the narrower representation.
- Check logs/metrics if the removed path is reachable at runtime.
- Prefer small staged patches when runtime evidence is incomplete.

After deleting:

- Run focused tests and type/lint/build checks according to project instructions.
- Re-run static searches for leftover references.
- Search for test-only seams, old representations, redundant validators, unreachable branches, obsolete errors, and conversion shims left behind by the deletion.
- Run a final adversarial review proportionate to the blast radius. Use optional review skills only when they add distinct evidence.
