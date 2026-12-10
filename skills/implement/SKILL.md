---
name: implement
description: Implement a feature from .scratch/<feature>/ tickets, one fresh subagent per ticket, TDD at the agreed seams, in parallel worktrees only where tickets are marked parallel, then verify and review. Use for /zstack:implement or when zstack mode routes here.
disable-model-invocation: true
argument-hint: ".scratch/<feature>"
---

# Implement

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

You orchestrate; ticket agents write. Read `spec.md` and the ticket headers (Status, Blocked by, Parallel, TDD, Seams), not the whole codebase.

## Resume

If any ticket is `Status: doing`, a previous session stopped mid-run. Rebuild its state from git rather than redoing it: its branch or worktree, and its commits against the working branch. Compare what landed with the ticket's Deliver, and run its Verify on what is there; a prior report is not proof. Then land it, or re-dispatch only what is left, with the prior branch in the brief.

## Before dispatch

A worker must not choose its own seams. Before dispatching a ticket, check that it names its seams and its `TDD:` decision. If it does not — for example, a spec written before seams were required — derive the candidate seam from `spec.md` and the code around the ticket's Scope, write it into the ticket, and tell the user what you added. Do not dispatch a behaviour ticket with no seam.

## Loop

1. **Ready set**: tickets with `Status: todo` whose blockers are all `done`.
2. **Dispatch** each ready ticket to a fresh subagent, briefed per `../zstack/references/brief.md` with the worker rules and, for `TDD: yes`, the path to `../tdd/SKILL.md`. The brief points to the ticket and `spec.md`; it doesn't restate them. For `TDD: yes`, the worker drives the red-green loop at the ticket's seams: one failing test, the least code to pass it, one vertical slice at a time; typecheck and touched tests as it goes; the project-wide suite is left to Finish.
   - Tickets marked `Parallel: yes` may run together, each in its own worktree (`isolation: "worktree"`) on its own branch. Claude Code branches these worktrees from the default branch, not the working branch, so the brief tells the worker to confirm its worktree is based on the working branch and reset onto it if not, and to merge the working branch's tip into its own branch before reporting.
   - Everything else runs one at a time on the working branch.
   - Mechanical tickets can use a cheaper model; otherwise inherit the session model.
3. **Check** each report: the verify command's output must show a pass, and for `TDD: yes` the report must show the seam test failing before it passed. Look at the diff, not just the report. If it failed or went out of scope, send a fresh subagent with the original brief, what went wrong, and the prior agent's report and branch.
4. **Land** it: merge worktree branches back, resolve conflicts, set the ticket `Status: done`.
5. Repeat until no ticket is `todo`. Set `Status: doing` when you dispatch, so a resumed session knows where things stand.

If a ticket proves wrong (the scope doesn't hold, an interface changes), stop and update the spec and affected tickets before continuing. Tell the user if it changes a decision they made.

## Finish

1. Run the spec's **Verification** once on the integrated result, in the way the project's own instructions prescribe.
2. Run `../review/SKILL.md` on the branch diff against `spec.md`. Fix what must be fixed in fresh subagents: batch the findings so no two batches touch the same files, and run the batches in parallel, each in its own worktree as for `Parallel: yes` tickets. Each brief carries the original spec pointer, its findings, and the review report.
3. Report: tickets done, the verification output, review verdict, decisions made along the way, anything skipped. Commit, push or open a PR as the user's usual flow asks.
4. Suggest `/zstack:audit <area>` when review or a ticket agent named an audit candidate, or when the area has taken several features since the newest report in `.scratch/audit/` (or has never been audited).

Refactor tickets follow the refactor rules in `../audit/SKILL.md`: pin the behaviour first, subtract before adding, migrate every caller and delete the old path in the same change.
