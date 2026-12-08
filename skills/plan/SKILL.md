---
name: plan
description: Research how the community solves the problem, propose a plan with stated assumptions, ask only what has no reasonable default, design verification, and for large work split it into scoped tickets under .scratch. Use for /zstack:plan or when zstack mode routes here.
disable-model-invocation: true
argument-hint: "[what to build]"
---

# Plan

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

Scale every step to the work. A medium task runs steps 1–2 in the conversation and stops; only large work reaches step 4.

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

## 3. Verification design

For each deliverable, decide the check that comes back pass/fail. Prefer the project's existing tests and commands. Add tests where there is logic worth protecting; go test-first when a bug has a cheap repro or the user asks for it. UI, config and ops changes can be verified by running them for real.

## 4. Split (large work only)

Write `.scratch/<feature>/` in the format in `../zstack/references/scratch-format.md`.

- Slice by deliverable, each ticket ending in its own verify command.
- Give each ticket a scope of files it owns, and its interfaces, so a fresh agent can build it from the ticket and spec alone.
- Mark `Parallel: yes` only when its files are disjoint from tickets that could run beside it and no implicit shared decision (naming, data shape, style) is still open. When in doubt, sequence.
- If the work doesn't split cleanly, write one ticket.
- For a refactor (often an accepted audit finding), the first ticket pins the behaviour, and each ticket follows the refactor rules in `../audit/SKILL.md`.
- Settled domain terms go in `GLOSSARY.md`, one line each, if the project keeps one.

Show the ticket list (title, blocked by, parallel) for the user's approval, then tell them: `/clear`, then `/zstack:implement .scratch/<feature>`.
