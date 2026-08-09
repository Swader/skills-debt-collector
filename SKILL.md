---
name: debt-collector
description: Audit a codebase for removable technical debt and, when asked to act on findings, implement coherent removals safely. Use when the user asks to collect technical debt, find deletion candidates, remove dead code, prune low-value or implementation-coupled tests, simplify test-only seams, make impossible states unrepresentable, apply "parse, don't validate", act on findings, audit stale endpoints/jobs/tests, or look for code smells, deprecated paths, unused code, or expensive stale systems.
---

# Debt Collector

Use this skill to find high-confidence debt removals first, then carry each authorized simplification to its smallest complete conclusion.

## Core Principles

- Make every test justify its maintenance cost. Keep tests that protect distinct behavior, contracts, invariants, regressions, or meaningful failure modes.
- Treat a test as debt when a behavior-preserving source refactor forces a mechanical test rewrite. Tests must assert behavior, not restate implementation.
- After removing a test, inspect the production code again. Remove interfaces, wrappers, factories, exports, setters, dependency-injection hooks, and other seams that exist only for that test.
- Make impossible states unrepresentable. Replace boolean flag combinations, nullable-field clusters, broad bags of options, and partially valid objects with representations that admit only valid domain states.
- Parse, do not repeatedly validate. Convert untrusted boundary input once into a precise internal representation, then let domain code accept that representation instead of carrying validation branches everywhere.
- Follow a simplification through. Delete superseded types, conversion shims, validators, unreachable branches, obsolete errors, test fixtures, and compatibility scaffolding unless a verified external contract still needs them.

## Modes

Start in **audit mode** unless the user asks to "act on findings", "apply them", "start work", "remove", "kill", or otherwise requests implementation.

In audit mode:

1. Read project instructions and current worktree state.
2. Use project-specific runtime or domain skills only when needed to verify a candidate. Generic audit helpers are optional and must not replace this skill's ranking or report format.
3. Search for debt categories:
   - Dead code and unused exports.
   - Dead, duplicated, skipped, obsolete, implementation-coupled, or otherwise low-value tests.
   - Production seams whose only callers or justification are tests.
   - State models that admit invalid combinations and then rely on scattered validation, defensive branches, or fallback behavior.
   - Code paths that appear uncalled or only used by stale compatibility layers.
   - Deprecated feature flags, env vars, API routes, jobs, migrations, cron entries, workflow definitions, and temporary rollouts.
   - Code smells with measurable removal value: needless abstractions, old adapters, broad catch-all handlers, expensive polling, duplicated logic, abandoned tooling, and unreachable branches.
4. Check assumptions with runtime evidence when possible. Use logs, metrics, traces, traffic, usage tables, CI history, package graphs, or project-specific debugging tools. Treat "not found by grep" as a hypothesis, not proof.
5. For each test candidate, identify the exact behavior or failure it uniquely protects. Check overlapping coverage and ask whether a behavior-preserving refactor would leave the test unchanged. If no meaningful regression would escape after deletion, recommend removal.
6. For each state-model candidate, map the valid states and transitions. Identify the boundary parser and the production branches, validators, errors, adapters, and tests that would disappear if invalid states could not enter the domain model.
7. For each promising candidate, gather provenance before ranking it:
   - Who added it and who last materially changed it, if those differ.
   - When it was added and when it was last materially changed.
   - Commit hash and commit subject for each meaningful commit.
   - PR number/title/description summary or review context when available.
   - Any stated reason from the commit message, PR text, code comment, migration note, or docs.
   If provenance cannot be established quickly, say that explicitly; do not omit the field.
8. Before calling anything junk, test the strongest alternate explanations. For example, an "example package" might be a scaffold template, a fixture, a teaching sample, a package-boundary test, or a generated-code sentinel. Check docs, generators, package manifests, tests, scripts, and dynamic/string references before recommending deletion.
9. Stop once you have five strong candidates, unless the codebase is small enough to finish the pass quickly. If you already have a task list from an earlier run, start there and revalidate before adding new candidates.
10. Rank candidates by default preference: lowest removal risk, highest compute or operational gain, then highest line-count or conceptual reduction.

In implementation mode:

1. Revalidate the selected finding before editing.
2. Use project-specific runtime or domain skills only when needed to verify reachability, compatibility, or customer impact. Generic audit helpers are optional and must not replace this skill's ranking or report format. Be self-adversarial: look for hidden call sites, generated-code contracts, public API compatibility, deployment assumptions, migration history, and test fixtures.
3. For test debt, state the distinct behavior and meaningful failure the test claims to protect. Remove the test when that justification is absent or already covered; do not recreate the same implementation assertion elsewhere.
4. Re-read the production code after test removal. Delete test-only seams and collapse abstractions that no longer serve runtime behavior or a verified external contract.
5. For invalid-state debt, parse external input into a narrower representation at the boundary. Update domain code to accept only valid values, then remove the old representation and every branch, validator, adapter, error, fixture, and test made obsolete.
6. Make one coherent patch per finding, in ranked order. Keep it independently reviewable, but complete the simplification instead of leaving a new shim, flag, or parallel path.
7. Add or update tests only where they prove behavior, a domain invariant, a public contract, a known regression, or deletion safety. Prefer focused behavior tests over source inspection, interaction choreography, or broad snapshots.
8. Validate with the project's normal commands. If project instructions require a PR, submit one using the project's workflow; otherwise leave changes local and report exact files and checks.
9. Before finalizing, run a final adversarial pass proportionate to the blast radius. Use optional review skills only when they add distinct evidence.

For scoring details and report format, read [references/debt_protocol.md](references/debt_protocol.md).

## Evidence Standard

Prefer concrete evidence over vibes:

- Static evidence: call graphs, imports, exports, package manifests, route registration, test selectors, generated schemas, dead-code tooling.
- Runtime evidence: logs, metrics, traces, traffic, recent production calls, queue/workflow history, customer-visible usage, CI/job history.
- Historical evidence: deprecation comments, old migration dates, stale feature flags, release notes, previous task lists, PR history.

When evidence conflicts, report the conflict and keep the candidate out of the top five unless the removal can be staged safely.

## Final Reports

For audit mode, report the top five candidates with:

- Candidate name and location.
- Plain-English explanation of what the code is and why someone should care. Assume the reader has not touched that subsystem.
- Origin story: who added it, who last materially changed it, when, commit hashes/subjects, PR numbers/titles/description summaries if available, and the best available stated justification.
- The issue, stated directly in one or two sentences. Make it unmissable what is wrong.
- Evidence gathered and evidence still missing.
- Alternate-use check: explain whether it might be a template, fixture, public compatibility layer, generated artifact, replay/migration shim, customer contract, or deployment hook. State what you checked and what remains unknown.
- For test candidates: the distinct behavior and realistic failure protected, overlapping coverage, and whether a behavior-preserving source refactor would leave the test unchanged.
- For state-model candidates: the valid states, boundary parser, narrower representation, and downstream branches, validators, seams, and tests that become deletable.
- Risk level and blast radius.
- Expected benefit: compute/ops gain, line-count reduction, complexity reduction, or test/runtime simplification.
- Recommended first patch.
- Verdict: `delete now`, `stage first`, `needs runtime proof`, or `do not delete yet`.

For implementation mode, report:

- Findings acted on and why.
- Files changed.
- Validation run and results.
- Remaining risks or follow-up candidates.
