---
name: code-simplification
description: Simplify code for clarity without changing behavior. Use after a change works and tests pass but the code feels heavier than it needs to be, when review flags complexity, deep nesting, long functions, unclear names or duplication, or when the user asks to simplify, clean up or untangle code. Not for bug hunting and not for rewrites.
---

# Code simplification

Reduce complexity while preserving behavior exactly. The goal is code a new teammate understands faster, not fewer lines.

Adapted from Addy Osmani's agent-skills `simplify` (via akitaonrails/my-skills), made language and project neutral. It is distinct from the built-in `/simplify` command, which reviews a diff for reuse and efficiency and applies fixes; use this skill when the aim is readability with a strict behavior-preservation guarantee, or when you want the discipline below on a specific piece of code.

## When not to use

- The code is already clear. Do not simplify for its own sake.
- You do not yet understand what it does. Comprehend first.
- The simpler form would be measurably slower in a hot path.
- The module is about to be rewritten.
- Behavior needs to change. That is a different task; do it separately.

## Principles

1. **Preserve behavior exactly.** Same output for every input, same error behavior, same side effects and ordering. If unsure that a change preserves behavior, do not make it. Existing tests must pass without being edited; a test you had to change is evidence the behavior changed.
2. **Follow the project's conventions.** Read the project instructions (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING`, lint config) and neighboring code first. Match naming, error handling, imports and style. Consistency with the codebase beats personal taste; otherwise it is churn.
3. **Prefer clarity over cleverness.** Replace nested ternaries with plain control flow, dense inline chains with named steps when the names explain intent, boolean flag arguments with separate functions.
4. **Keep balance.** Do not inline away names that carry meaning, merge unrelated logic into one function, remove an abstraction that serves testability, or optimize for line count.
5. **Scope to what changed.** Default to recently modified code. No drive-by refactors of unrelated files unless asked.

## Process

1. **Understand before touching.** What is the responsibility? Who calls it and what does it call? What are the edge cases, error paths and tests that define behavior? Why might it have been written this way (check history before removing anything that looks odd)? If you cannot answer, read more.
2. **Find opportunities.** Deep nesting, mixed responsibilities in one function, nested ternaries, flag arguments, repeated conditionals, misleading names, duplicated logic, dead code, wrappers that add nothing, comments that restate the code (prefer renaming over commenting).
3. **Apply one change at a time.** Make it, run the relevant tests, keep it only if behavior is preserved. Keep refactoring separate from feature work, ideally in a separate commit.
4. **Verify.** The result must be easier to read and the diff easier to review than before. Run the project's tests, build, type check and linter. A compiler or vet pass does not flag unused functions, so run the linter that finds dead code if the project has one.

## Checklist

- [ ] Existing tests pass without modification
- [ ] Build, type check and lint pass
- [ ] No error handling weakened or removed
- [ ] No unrelated files touched
- [ ] Names and structure match neighboring code
- [ ] The diff is simpler to review than the original code was to read
