---
name: tdd
description: Test-driven development reference for zstack — seams, red-green vertical slices, test standards, anti-patterns, and when not to use TDD. Used by plan, implement and fix, and callable as /zstack:tdd.
disable-model-invocation: true
argument-hint: "[behaviour]"
---

# TDD

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

This is a reference, not a session driver. `plan` agrees the seams; `implement` and `fix` run the loop. Every section applies on every cycle: read it before the first test, not after.

## Seams

A **seam** is the public boundary where you observe behaviour without reaching inside: a function's contract, a request/response, a CLI command, a component's rendered output and events.

- Test only at seams. Never test private functions, internal collaborators or state.
- Test only at **pre-agreed** seams. `plan` names them in the spec. When `implement` runs without that, the orchestrator resolves them before dispatch and tells the user what it added. A worker that cannot find its seam stops and reports; it does not invent one.
- Prefer an existing seam over a new one, and the highest seam that still catches the behaviour. Across the feature, fewer seams beat more.
- For each seam, know what it catches and what it misses. Testing effort is finite; spend it on the critical path.

## The loop

Red → green, one **vertical slice** at a time:

1. Write one failing test at the seam. It must fail because the behaviour is missing, not because of a typo, import or setup error.
2. Write the least code that makes it pass. Do not implement the next test's behaviour in advance.
3. Repeat with the next behaviour.

- The first cycle is a **tracer bullet**: one narrow path end to end.
- No refactoring inside the loop. It belongs to a separate pass: `review`, or `audit` for a structural change.
- Do not batch tests ahead of implementation. Bulk tests verify imagined behaviour and lock in a structure before you understand the code.

## What a good test is

- Reads as a capability: "user can check out with a valid cart", not "checkout calls paymentService.process".
- Survives a rewrite of the internals: break the behaviour and it fails; change only the internals and it still passes.
- Takes its expected value from an independent source: the spec, a worked example, a known-good literal. Never recompute it the way the code does.
- Drives the real public interface. A side channel, such as querying the database directly, is not the seam.
- Mocks only system boundaries: external APIs, the clock, randomness, sometimes the filesystem or the database. Never mock your own modules.

## Anti-patterns

| Anti-pattern | Tell |
|---|---|
| Implementation-coupled | The test breaks on an internal rename or refactor although behaviour did not change. |
| Tautological | `expect(add(a, b)).toBe(a + b)`, or any expected value computed the same way as the code. |
| Horizontal slicing | A batch of tests landed before any implementation, with no test seen red. |

## When not to use TDD

Default to the loop when the change has a public seam and an independent source of truth. Skip it, and say why in the ticket, when:

- The change is config, wiring, glue, type annotations or straight CRUD delegation: run it instead.
- It is a pure structural refactor: existing tests pin the behaviour; add a characterization test first if none exist.
- It is a UI or end-to-end flow: make the behaviour work, then add the browser test. Browser tests are too slow for a red-green loop.
- There is no independent truth to assert against: the test would only restate the implementation.
