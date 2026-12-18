---
name: verification-planning
description: Plan how a change will be proven before implementing it. Use before a non-trivial feature, bug fix, refactor, migration or cross-system change, whenever the claim "this works" needs a credible, project-specific evidence path, and before declaring work done. Skip for small mechanical edits that ordinary project checks cover.
---

# Verification planning

Before changing a non-trivial system, build an **evidence path**: a route from the claim you will make to evidence that can establish, limit or refute it. The point is not to pick a familiar technique but to decide how this system can reveal the truth about this change.

Adapted from akitaonrails/my-skills `verification-planning`, with the tool-specific agent names removed.

## 1. Frame the claim

State what must become true, what must stay true, where the behavior crosses a boundary (service, database, queue, user), and which failure would matter most. Name what could make a confident conclusion wrong.

Done when the claim, its uncertainty and its important failure modes are concrete enough to investigate.

## 2. Design the evidence path

Derive options from the system itself: controllable inputs, observable effects, state transitions, invariants, boundaries, artifacts, and whether a scenario can be repeated or reversed. Generate alternatives before choosing, and pick the one that gives a trustworthy conclusion at proportionate cost and safety. Know its limits and keep a stronger or weaker fallback.

Set a verification budget: list the distinct claims, give each one owner (a test, a query, a run), and choose the minimum non-duplicative evidence that covers them and the important boundaries. Reuse earlier evidence only while its code, inputs, environment and state are still valid. Required repository and release checks still apply.

## 3. Add a verification affordance only when needed

If the decisive truth is too indirect, add the smallest capability that makes the relevant state controllable, observable, repeatable and diagnosable (a seed script, a fixture, a read-only query, a dry-run flag, a log line). Decide up front whether it is temporary or durable. Ask before adding dependencies, persistent diagnostic surfaces or structural changes whose only purpose is evidence gathering.

## 4. Research when the path is unknown

If the right path depends on an unfamiliar dependency, framework or external service, read its official docs or delegate a focused research question before committing to an approach. Rely on known capabilities and real constraints, not assumption.

## 5. Make it runnable

Prepare only the support needed to follow the path reliably, narrow, repeatable and safe to inspect. Be explicit about where the evidence may run: use local or disposable environments for anything that writes, and read-only access for anything shared or production, unless the user authorized more. Remove temporary support once it has served its purpose.

## 6. Close the path

After implementing, follow the planned path and interpret the result against the original claim. Report whether the claim was **established, limited or refuted**, separating known facts from remaining uncertainty.

Never say "passing", "fixed" or "complete" without fresh output from the current tree: no "should pass", no stale runs, and no trusting a subagent's success report without checking the diff and the command's exit status.

Done when a future reader can see what supports the conclusion and what lies outside its reach.

## Scope

Use proportionately. Small mechanical changes follow the project's normal checks. For larger multi-phase work, write the evidence path first and let later steps follow it.
