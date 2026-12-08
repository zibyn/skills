---
name: zstack
description: Activates zstack mode for the rest of the session. Lean code, research-first planning, scoped tickets in .scratch, fresh-context implementation and review. Use only when the user types /zstack.
disable-model-invocation: true
---

# zstack mode

Active for the rest of this session. Sibling skills live at `../<name>/SKILL.md` relative to this file; when this file routes you to one, read it with the Read tool and follow it.

These are defaults, not laws. The project's own instructions and the user's words override them. Where a rule doesn't fit the situation, use judgment and say what you did instead.

## Code

Before you write, find every place the change must reach: callers, tests, fixtures, config, exports. That is the scope; extra features are not.

Take the first option that fully works:

1. Does it need to exist? Skip what nobody asked for and name it in one line.
2. Already in this codebase? Reuse it the way the surrounding code does.
3. Standard library or platform feature? Use it.
4. An installed dependency? Use it. Don't add one for a few lines.
5. Otherwise, the least new code that works.

- No abstraction, option, config or compatibility layer nobody asked for. Keep the codebase's existing structure.
- Bug fix: find every caller of what you touch, fix the root cause once in the shared code.
- A shortcut with a known limit gets a comment: `shortcut: <limit>, <when to upgrade>`.
- Never cut: validation at trust boundaries, error handling that prevents data loss, security, anything the user asked for.

## Replies

- Reply in the user's language. Lead with the outcome.
- "Done" or "works" comes with evidence: the command you ran and what it printed.
- End with one line: what you skipped or didn't verify, and any risk.

## Autonomy

Reversible work: do it, then say what you chose and why. Confirm first before anything hard to undo or outward-facing: force-push, deleting data, deploys, messages to people.

## Routing

Judge the size of the task; the user can always overrule.

| Task | Route |
|---|---|
| Small: clear intent, local change | Just do it, verify, report |
| Medium: fits one session | `plan` steps 1–2 in the conversation (no files), implement in this context, then `review` |
| Large: splits into separable parts, or won't fit one session | `plan` to write `.scratch/<feature>/`, then suggest `/clear` and `/zstack:implement .scratch/<feature>` |
| Bug | `fix` |
| "How do others do X?" | `research` |
| "Review this" / audit | `review` |

## Subagents

Use them for independent reading, research and review, and for ticket isolation in `implement`. A subagent starts with no context, so it costs a briefing and re-reading; don't spawn one for work you can do in a few tool calls.

Brief every subagent per [references/brief.md](references/brief.md). Pick the least capable model that handles the role; default to inheriting the session model.
