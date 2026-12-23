# zstack

A dev mode for Claude Code and Codex. Type `/zstack` in Claude Code or `$zstack:zstack` in Codex to activate it for the session.

| Claude Code command | What it does |
|---|---|
| `/zstack` | Lean-code rules, reply rules, and routing by task size |
| `/zstack:plan` | Research prior art → agree test seams → plan with assumptions → few questions → `.scratch` tickets |
| `/zstack:implement .scratch/<feature>` | One fresh subagent per ticket, TDD at the agreed seams; parallel worktrees only for disjoint tickets |
| `/zstack:fix` | Reproduce → root cause → fix → before/after evidence |
| `/zstack:tdd [behaviour]` | Red-green at a pre-agreed seam: failing test → least code → next slice |
| `/zstack:research` | Consensus / divergence / recommendation, with links |
| `/zstack:review` | Fresh-context review of a diff against the spec |
| `/zstack:audit [area \| since <ref> \| repo]` | Periodic structural audit: drift, structure, conflicting definitions, bloat, shortcut debt; then refactor what you pick |
| `/zstack:product-audit [task] [audit \| improve \| retest]` | Check a task from the UI and API through to the business outcome, including failure recovery. Reports findings by default. |

## Claude Code

```
/plugin marketplace add zibyn/skills
/plugin install zstack@zstack
```

## Codex

```sh
codex plugin marketplace add zibyn/skills
codex plugin add zstack@zstack
```

For a local checkout, run `codex plugin marketplace add .` from the repository root in place of the first command.

In a new session, use `$zstack:<name>` for the commands above, for example `$zstack:plan` or `$zstack:implement .scratch/<feature>`. When a skill suggests `/clear`, start a fresh thread in the same project.

For example, `$zstack:product-audit Can a buyer submit a request for approval and check its status after a timeout?` asks for an audit. To implement a fix, specify which finding to address and the permitted scope. To retest, supply the original acceptance criteria or refer to the earlier report.

Design notes and sources: [docs/plan.md](docs/plan.md).
