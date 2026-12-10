---
name: plan
description: Research how the community solves the problem, agree test seams, propose a plan with stated assumptions, ask only what has no reasonable default, and for large work split it into vertical tracer-bullet tickets under .scratch. Use for /zstack:plan or when zstack mode routes here.
disable-model-invocation: true
argument-hint: "[what to build]"
---

# Plan

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

Scale every step to the work. A medium task runs steps 1–3 in the conversation and stops; only large work reaches step 4.

## 1. Research

Read the code and context first. Never ask the user what the repo or conversation already answers.

State the scenario and hard constraints in a few sentences, then find how this problem is already solved: official docs, mature open-source implementations, relevant standards. Match the effort to the question; for several independent unknowns, run read-only research subagents in parallel (see `../research/SKILL.md`).

Sort what you found into:

- **Consensus**: adopt it.
- **Divergence**: name the options and when each fits.
- **Our special case**: where the scenario breaks the usual answer.

## 2. Propose and ask

Present the plan: consensus plus the adjustments for this scenario. Write every default you took without asking as an **assumption** the user can overturn.

Ask only where there is no reasonable default and the answer changes what gets built. Rank by impact × uncertainty; around five questions at most, folding the rest into assumptions. Don't ask about implementation details the community already settles.

Ask in one numbered batch so the user can answer at once or accept all recommendations:

```
**Q1. <title>** <question, with options when there are any>
➡️ Recommended: <answer and one-line why>
```

Ask a second round only if an answer opens a real new fork.

## 3. Seams and verification

Decide where the behaviour will be observed and how it will be checked. This is one decision: a seam is only useful if a check passes or fails at it.

- Prefer an existing public seam over a new one; use the highest seam that still catches the behaviour. Across the feature, use as few seams as possible.
- For each seam, write one line on what it catches and what it misses.
- Give each seam its pass/fail check, using the project's existing tests and commands where possible.
- Mark each seam `TDD: yes` when the red-green loop applies. Mark it `TDD: no` with a reason for config, wiring, glue, pure refactors, UI/e2e, or a case with no independent source of truth. See `../tdd/SKILL.md`.
- UI, config and ops changes can be verified by running them for real.

Present the seams in the same numbered batch as the step 2 questions; when there are no questions, show them on their own. The user confirms scope and test boundaries together.

## 4. Split (large work only)

Write `.scratch/<feature>/` in the format in `../zstack/references/scratch-format.md`.

- Cut **vertical tracer-bullet tickets**: each is a narrow but complete path through every layer, demoable or verifiable on its own, and sized for one fresh context. A ticket is not a layer-by-layer step list. If the work doesn't split cleanly, write one ticket.
- Prefactor first: if a small reshape makes the feature easy, make that its own ticket before the feature tickets.
- Give each ticket its **blocking edges**, not just a sequence number: the tickets that must finish first. A ticket with no blockers can start immediately.
- Give each ticket the files or areas it owns, its interfaces, its acceptance criteria and its verify command, so a fresh agent can build it from the ticket, `spec.md` and the code.
- Mark `Parallel: yes` only when its files are disjoint from tickets that could run beside it and no implicit shared decision (naming, data shape, style) is still open. When in doubt, sequence.
- A wide refactor is the exception to vertical slicing: expand (add the new form beside the old), migrate callers in batches by blast radius, then contract (delete the old form). Each batch is its own ticket with its own blocking edge.
- For a refactor (often an accepted audit finding), the first ticket pins the behaviour, and each ticket follows the refactor rules in `../audit/SKILL.md`.
- Settled domain terms go in `GLOSSARY.md`, one line each, if the project keeps one.

Show the ticket list — title, blocked by, what it delivers — and ask whether the granularity and the blocking edges are right. Iterate before writing files. Then tell the user: `/clear`, then `/zstack:implement .scratch/<feature>`.
