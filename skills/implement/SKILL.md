---
name: implement
description: Implement a feature from .scratch/<feature>/ tickets, one fresh subagent per ticket, in parallel worktrees only where tickets are marked parallel, then verify and review. Use for /zstack:implement or when zstack mode routes here.
disable-model-invocation: true
argument-hint: ".scratch/<feature>"
---

# Implement

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

You orchestrate; ticket agents write. Read `spec.md` and the ticket headers (Status, Blocked by, Parallel), not the whole codebase.

## Loop

1. **Ready set**: tickets with `Status: todo` whose blockers are all `done`.
2. **Dispatch** each ready ticket to a fresh subagent, briefed per `../zstack/references/brief.md` with the worker rules. The brief points to the ticket and `spec.md`; it doesn't restate them.
   - Tickets marked `Parallel: yes` may run together, each in its own worktree (`isolation: "worktree"`) on its own branch.
   - Everything else runs one at a time on the working branch.
   - Mechanical tickets can use a cheaper model; otherwise inherit the session model.
3. **Check** each report: the verify command's output must show a pass. Look at the diff, not just the report. If it failed or went out of scope, send a fresh subagent with the original brief plus what went wrong.
4. **Land** it: merge worktree branches back, resolve conflicts, set the ticket `Status: done`.
5. Repeat until no ticket is `todo`. Set `Status: doing` when you dispatch, so a resumed session knows where things stand.

If a ticket proves wrong (the scope doesn't hold, an interface changes), stop and update the spec and affected tickets before continuing. Tell the user if it changes a decision they made.

## Finish

1. Run the spec's **Verification** once on the integrated result, in the way the project's own instructions prescribe.
2. Run `../review/SKILL.md` on the branch diff against `spec.md`. Fix what must be fixed in one fresh subagent.
3. Report: tickets done, the verification output, review verdict, decisions made along the way, anything skipped. Commit, push or open a PR as the user's usual flow asks.
4. Suggest `/zstack:audit <area>` when review or a ticket agent named an audit candidate, or when the area has taken several features since the newest report in `.scratch/audit/` (or has never been audited).

Refactor tickets follow the refactor rules in `../audit/SKILL.md`: pin the behaviour first, subtract before adding, migrate every caller and delete the old path in the same change.
