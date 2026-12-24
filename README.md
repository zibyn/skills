# zstack

A dev mode for Claude Code and Codex. Type `/zstack` in Claude Code or `$zstack:zstack` in Codex to activate it for the session.

| Claude Code command | What it does |
|---|---|
| `/zstack` | Lean-code rules, reply rules, and routing by task size |
| `/zstack:setup-zstack` | Create `GLOSSARY.md` from project vocabulary and preserve existing definitions |
| `/zstack:domain-modeling` | Sharpen terms in a design discussion and update `GLOSSARY.md` as they settle |
| `/zstack:plan` | Research prior art → agree test seams → plan with assumptions → few questions → `.scratch` tickets |
| `/zstack:implement .scratch/<feature>` | One fresh subagent per ticket, TDD at the agreed seams; parallel worktrees only for disjoint tickets |
| `/zstack:fix` | Reproduce → root cause → fix → before/after evidence |
| `/zstack:tdd [behaviour]` | Red-green at a pre-agreed seam: failing test → least code → next slice |
| `/zstack:research` | Consensus / divergence / recommendation, with links |
| `/zstack:review` | Fresh-context review of a diff against the spec |
| `/zstack:architecture-design` | Design systems around business goals and technical constraints. Review tradeoffs, trace dependencies, and identify what can be removed together. Refactor or verify changes on request. |
| `/zstack:audit [area \| since <ref> \| repo]` | Periodic structural audit: drift, structure, conflicting definitions, bloat, shortcut debt; then refactor what you pick |
| `/zstack:product-audit [task] [audit \| improve \| retest]` | Walk through a UI, API, or end-to-end task from the user’s or caller’s perspective. Recommend concrete improvements by default. Implement or retest on request. |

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

Run `$zstack:setup-zstack` in a project to create `GLOSSARY.md` at its root. It checks the project's docs, code and tests for established terms and flags ambiguous names for discussion. A populated glossary stays unchanged on repeat runs.

Run `/zstack:domain-modeling` during a design discussion to challenge terms against `GLOSSARY.md`, test edge cases and record terms as they settle. For a new project glossary, start with `setup-zstack`.

`$zstack:architecture-design Do invoice downloads need a separate file table and a background job?` asks for a design review. Ask explicitly to implement a refactor or to verify that a previous change still meets the original acceptance criteria.

For example, `$zstack:product-audit Can a buyer submit a request for approval and check its status after a timeout?` asks for an audit. To implement a fix, specify which finding to address and the permitted scope. To retest, supply the original acceptance criteria or refer to the earlier report.

Design notes and sources: [docs/plan.md](docs/plan.md).
