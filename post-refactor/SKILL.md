---
name: post-refactor
description: Focused clean-code sweep after a refactor, a cleanup series or a handful of recently merged PRs. Use when the user says "post-refactor", "after the refactor", "we merged a few PRs", "clean code check", or wants a check for regressions, leftover dead code, duplicated helpers, magic values, stale docs, missing tests or flaky tests in what just changed. Not a full PR audit and not an architecture review.
---

# Post-refactor sweep

Answer one question: did the recent changes leave the touched code cleaner, safer and covered, or did they leave regressions and cleanup debt?

Adapted from akitaonrails/my-skills `post-refactor`, with the stack-specific commands and agent names removed. It looks at code that already landed, so it complements a pre-merge review (`/code-review`) and does not repeat it. Do not reopen decisions already made in merged work.

## 1. Pick the narrowest range

1. A range the user names, used exactly.
2. Otherwise changes since the last release tag (`git describe --tags --abbrev=0`).
3. Otherwise the last 3 to 8 related commits or merged PRs.
4. If the range spans unrelated areas, review each area separately.

Do not widen into architecture review unless a finding shows real risk.

## 2. Map the changed surface

Collect the commit range, the files grouped by area, config, schema and dependency changes, tests added or changed, and public or user-facing surfaces touched. Use cheap git commands and focused reads; do not read the whole repository.

## 3. Run the project's own gate

Use the checks the project documents (CLAUDE.md, README, CI config, Makefile): formatter, linter or static analysis, tests, dependency and security audit. If nothing is documented, infer the standard ones for the stack. A tool that is not installed is a verification gap to report, not a pass. Linters that find unused code matter most here: compilers and vet tools do not flag a function that nothing calls anymore.

## 4. Review the changed code for refactor fallout

- Changed behavior, defaults, serialization, migrations, auth, scoping, I/O boundaries or error handling.
- New panics, unchecked errors, broad catches or lossy fallbacks in runtime paths.
- Code moved or extracted into the wrong package for the people who use it; helpers and tests left unused after a move or delete.
- Duplicated helpers, and over-abstraction (a new interface or generic with one caller).
- Magic values that should be named constants or config.
- Comments and docs that no longer match the behavior.
- Hidden coupling between modules introduced by the move.
- Data loss, destructive operations, auth bypass, secret leakage, unsafe path handling.

Prefer practical fixes. Do not demand an abstraction for one-off logic unless duplication already causes drift.

## 5. Review tests and flake risk

- Missing regression tests for fixes or behavior changes.
- Tests that assert implementation details, or snapshots so broad they hide the real assertion.
- Sleeps, wall-clock or network dependence, shared global state, writes outside temp dirs, order dependence, tests that pass only when run alone.
- A test that cannot fail when the business rule changes. Check by undoing the rule and confirming a test fails.

If a test looked flaky, rerun that exact target once. A pass on rerun is "observed transient", reported with that evidence, not "fixed".

## 6. Classify findings

- **BLOCKING:** likely regression, vulnerability, data loss, auth or scope bypass, failing gate, reproducible flake.
- **SHOULD-FIX:** maintainability or test gap likely to grow; duplication with drift risk; missing test for a real behavior change.
- **NIT:** safe to defer.
- **OBSERVATION:** verified healthy, or a watch item.

Each finding needs the file and line, why it matters, a suggested fix or next check, and whether you verified it by a command, a test or a read.

## Fix policy

Report only. Edit code only if the user asks, keep fixes small, and rerun the relevant check after each batch. If you delegate part of the review to a subagent, give it the range without pre-judged findings, keep it read-only, and check its findings against the code before relying on them.

## Output

```
Post-refactor result
Range: <range>
Gate: pass | fail | partial (what was not run)

Findings
- [SEVERITY] file:line, issue, recommended action, how verified

Coverage and flake notes
Clean-code notes
Next step: one concrete action, or none
```

If nothing needs changing, say so and list the checks that passed.
