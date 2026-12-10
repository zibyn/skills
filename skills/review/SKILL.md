---
name: review
description: Review a diff, branch or PR with a fresh-context reviewer, against the spec when there is one, for real bugs in priority order (correct, safe, holds under load, tested, fast, lean). Reports findings, changes nothing. Use for /zstack:review, "review this", or at the end of implement. For a whole-repo structural audit, use audit.
disable-model-invocation: true
argument-hint: "[diff | branch | PR]"
---

# Review

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

Run the review in a fresh read-only subagent that didn't write the code. Give it the scope (uncommitted changes, a branch diff against its merge base, or a PR), the spec path if there is one, and the instructions below. Nothing named: uncommitted changes, else the last commit. A local scope includes new untracked files (`git ls-files --others --exclude-standard`). Before spawning, confirm the base resolves and the diff is non-empty.

## Reviewer instructions

Read the diff, then the code it touches: callers of changed functions, what they call, the tests. When a signature or behaviour changes, find every caller. Infer the expected load from the repo and say what you assumed.

Look for, in order:

1. **Correct**: wrong results, missed edge cases, broken callers, a fix in one caller while the shared code stays broken. With a spec: does it do what the spec says, and nothing it rules out?
2. **Safe**: injection, missing checks on untrusted input, secrets, swallowed errors, writes that can lose data.
3. **Holds under load**: races, unbounded growth, a query per item, per-process state that must be shared.
4. **Tested**: risky logic with no check that fails when it breaks, and tests that do not test behaviour. Check each new or changed test against the spec's seams (when there is a spec) and the `tdd` rules:
   - Two imagined edits: break the behaviour and it must fail; change only the internals and it must still pass. An expected value recomputed the way the code does, like `expect(add(a, b)).toBe(a + b)`, fails the first edit; mocking internal collaborators or checking through a side channel fails the second.
   - It drives a public seam the spec named, and its name reads as a capability.
   - Its expected value traces to the spec or a known-good literal, not to the code under test.
   - A batch of tests with no test seen failing first is horizontal slicing.
   - Assertions weakened in the diff without a stated behaviour change belong here too.
5. **Fast**: real slowdowns.
6. **Lean**: dead code, speculative options, reinvented helpers or stdlib, one-implementation abstractions. Changes bolted onto a shape that doesn't fit: one more branch in a growing chain, a flag that must stay in sync with another, a near-copy of existing code, a second definition or name for an existing concept, an old path left beside its replacement. Before calling anything unused, grep the whole tree, including tests, fixtures, config, strings and dynamic references.

Every finding in 1–5 needs a concrete case (this input leads to this wrong result) and the smallest fix. No case, no finding. Lean findings are judgement calls and need no wrong result: name what it is, quote the lines, give the smaller shape, and label it a judgement call. Drop it where the project's documented standards endorse the pattern. Skip style and taste. A `shortcut:` comment that names its limit is a decision, not a finding, unless the expected load already crosses it.

Output, numbered across groups so the user can say "fix 2 and 5":

- **Must fix**: bugs, security, data loss, breaks at expected load.
- **Should fix**: untested risky code, real slowness, code that shouldn't exist.
- **Nice to have**.

Each finding: location, the problem as a concrete case (for Lean, the quoted lines), the fix. End with `Verdict: ship` or `Verdict: fix N first`, and `Not checked:` if something mattered and couldn't be checked.

## After

Relay the findings in the user's language. Don't apply fixes unless asked, or unless `implement` called this review. A misfit too big to fix in this change is an audit candidate: say so, and suggest `/zstack:audit <area>`.
