# zstack

A manually activated dev mode for Claude Code. Type `/zstack` to turn it on for the session.

| Command | What it does |
|---|---|
| `/zstack` | Lean-code rules, reply rules, and routing by task size |
| `/zstack:plan` | Research prior art → agree test seams → plan with assumptions → few questions → `.scratch` tickets |
| `/zstack:implement .scratch/<feature>` | One fresh subagent per ticket, TDD at the agreed seams; parallel worktrees only for disjoint tickets |
| `/zstack:fix` | Reproduce → root cause → fix → before/after evidence |
| `/zstack:tdd [behaviour]` | Red-green at a pre-agreed seam: failing test → least code → next slice |
| `/zstack:research` | Consensus / divergence / recommendation, with links |
| `/zstack:review` | Fresh-context review of a diff against the spec |
| `/zstack:audit [area \| since <ref> \| repo]` | Periodic structural audit: drift, structure, conflicting definitions, bloat, shortcut debt; then refactor what you pick |

Install:

```
/plugin marketplace add zibyn/skills
/plugin install zstack@zstack
```

Design notes and sources: [docs/plan.md](docs/plan.md).
