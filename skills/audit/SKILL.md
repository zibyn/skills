---
name: audit
description: Periodic structural audit of an area or the whole repo, for code that grew by following the existing shape instead of fitting it, finding bloat, wrong structure, conflicting definitions and forgotten shortcuts. Ranked report with evidence, changes nothing until the user picks. Use for /zstack:audit, "audit the repo", "find bloat", "health check", or when implement suggests it.
disable-model-invocation: true
argument-hint: "[area | since <ref> | repo]"
---

# Audit

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

Agents extend code the way it already looks. Over many changes that adds branches, near-copies and second names for the same thing, and the shape stops fitting the requirements. This audit asks what the code would look like if it were built today for everything it now has to do, and where it has drifted from that.

Correctness and security are `review`'s job. Report a serious bug you happen to see, but don't hunt for them here.

## 1. Scope

Take the first that applies:

1. The area the user named, or `repo` for everything.
2. `since <ref>`, or else the changes since the last report in `.scratch/audit/` (`git log --since=<its date> --name-only`).
3. No previous report: the hot spots, the files that changed most in a long stretch of `git log`. Recently changed code is where a better shape pays back soonest.

Then read what the audit must not contradict: the project's instructions (CLAUDE.md / AGENTS.md), its glossary (`CONTEXT.md`, `GLOSSARY.md`) if it keeps one, its ADRs, and the **Declined** section of earlier reports. Don't re-suggest what was declined unless the friction has grown, and say what changed.

Map the scope before judging it: entry points, main flows, the modules and the concepts they own.

## 2. Look for

For a large scope, give each lens, or each area, to a read-only subagent in parallel, briefed per `../zstack/references/brief.md`. Grep the debt ledger yourself.

1. **Drift**: shape that grew by following the existing pattern instead of fitting it.
   - A switch or if-chain on a kind or type that grows by one branch per feature, spread across files.
   - A second flag or field that must stay in sync with the first.
   - Near-copies made by cloning a neighbour, that now must change together.
   - Old and new paths living side by side: compatibility shims, adapters for callers that no longer exist, half-finished migrations.
   - Special cases pushed into generic code.
2. **Structure**:
   - Shallow modules: wrappers that only forward, an interface nearly as big as what it hides. Use the deletion test: would deleting it make the complexity vanish, or spread it across its callers? Only the second earns its place.
   - A seam with one implementation: an interface, factory or plugin point with nothing varying across it.
   - One concept spread across many files, so one change touches all of them.
   - One module doing unrelated jobs. Split by job, never by line count.
   - Reader load: too many layers between a question and its answer, or mutable state the reader must track.
3. **Definitions**:
   - One concept under two names, or one name meaning two things.
   - The same type, constant, enum, config key or schema defined twice, free to drift apart.
   - The same rule implemented differently in two places.
   - Code that contradicts the glossary, an ADR or the docs.
4. **Bloat**: dead code, unused options, flags, config and dependencies, speculative features, helpers that reinvent the repo's own or the standard library's. Before calling anything unused, grep the whole tree, including tests, fixtures, config, strings and dynamic references.
5. **Debt and guardrails**:
   - The `shortcut:` ledger: `git grep -nE '(#|//|/[*]|--) ?shortcut:'`. Flag markers with no upgrade trigger, and markers whose trigger the current load already crosses.
   - A finding of a kind that keeps coming back and is mechanical (a banned import, a file-location rule, a duplicate-definition pattern) should become a lint, test or script, not another instruction. Say which check, in the project's existing tooling.

## 3. Check before you report

- Every finding carries evidence: `file:line` on both sides of a conflict or a near-copy, the grep output for "unused", the branch count for a growing chain.
- Every finding names its cost in concrete terms: "the next payment method touches these 5 files", "`Order.status` and `isPaid` disagree after a refund". No concrete cost, no finding.
- Name the target shape in one or two sentences: what it would be if built today. Prefer a target that deletes code, branches or invalid states. A target that only adds indirection isn't one.
- A `shortcut:` that names its limit is a decision, not a finding, unless the load already crosses it.
- No style or taste.

## 4. Report

Reply in the user's language. Start with what the scope does in two or three sentences, and how you chose the scope.

Number the findings across the report, most valuable first, so the user can say "do 2 and 5". Each finding:

```
N. <title> (<file:line>, ...) [Strong | Worth exploring | Speculative]
   - Now: what the code does and how it got this shape.
   - Problem: the concrete cost, with evidence.
   - Target: the shape if built today.
   - Cost: rough size of the change, and its risk.
   - If skipped: what the next changes will pay.
```

End with:

- `Lean: -<N> lines, -<M> dependencies possible.` when it applies.
- `Debt: <N> shortcut markers, <M> with no trigger, <K> past their trigger.`
- `Guardrails:` checks worth adding, if any.
- `Not checked:` what you didn't read.

Save it to `.scratch/audit/<YYYY-MM-DD>.md`, with an empty `## Declined` section at the end, then ask which findings to act on.

## 5. After

- **Declined**: record each one in the report's Declined section with the user's reason. When the reason is load-bearing and a future audit would need it to avoid re-suggesting the change, offer an ADR if the project keeps them.
- **Accepted**: small and local, do it now under the refactor rules below. Large or cross-cutting, route to `../plan/SKILL.md`, with the finding as the input, and have the tickets follow these rules.

### Refactor rules

The structure changes; the behaviour does not.

1. **Pin the behaviour first.** Existing tests if they cover it; otherwise a characterization test, snapshot or output diff, before anything moves. Typecheck and lint are not a pin.
2. **Subtract before you add.** Delete the dead code, one-caller wrappers and orphan references first, then build the target shape on what is left.
3. **Migrate every caller and delete the old path in the same change.** No shims, no parallel old and new paths. Check renames against strings, docs and config, where they hide.
4. **Prove nothing changed.** Run the pin on the result. If a real bug or missing feature turns up, split it out; don't fold it into the refactor.
5. **Keep it only if the code got easier to read.** Fewer layers, branches, definitions or lines somewhere. If not, revert it.

Report: what changed shape, the pin and its output before and after, and the line delta.
