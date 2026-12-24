# zstack 方案（v2）

日期：2026-12-08

**已定**
- 插件名：`zstack`
- skill 正文：英文
- 启用方式：手动输入 `/zstack`
- spec / tickets：存放在本地 `.scratch/<feature>/`

**本版改动**：先调研社区和官方做法，再由此推出设计；不再把我在个别项目里观察到的策略写成规则。调研来源见 §7。

**v3（2026-12-10）**：引入 TDD 与预先约定的 test seam，见 §5.4；§5.3 的相反结论已失效。

---

## 1. 调研结论：社区和官方的共识

| 主题 | 共识 | 来源 |
|---|---|---|
| 规则写多死 | 按任务的**脆弱程度**决定：有多种可行做法、需要看情况判断的，只给方向；操作易错、必须保证一致的，才给固定步骤或脚本。"Claude is already very smart. Only add context Claude doesn't already have." | Anthropic Skills 最佳实践；Claude Code 最佳实践（"Most of the time, you want Claude to decide"） |
| 规则从哪来 | 从最小的提示开始，**只在观察到失败后**才加规则；动手写 skill 之前先准备评测场景，并量一下不用 skill 时的基线 | Context engineering；Skills 最佳实践 |
| 先查再问 | 代码和上下文能回答的不问；按业界标准做合理猜测，并记为"假设"；只在没有合理默认值、而且答案会改变产出时才提问，附推荐答案，按"影响 × 不确定性"排序，问题数有上限 | spec-kit `/specify` `/clarify`；superpowers brainstorming |
| 调研是方案的前置步骤 | 未知点先转成调研任务，结论记为"决定 / 理由 / 备选"，然后才进入设计 | spec-kit `/plan` Phase 0 |
| 仪式按规模缩放 | 小改动直接做；文档长短与工作量成正比；主文档用链接引用，不重复内容 | BMAD Fast Lane、Kiro Quick Spec、superpowers；Fowler、Scott Logic、Marmelab 的批评：689 行代码配了 2,577 行 markdown，慢了约 10 倍 |
| 并行写代码 | **读、调研、审查可以并行；写入默认串行。** 只有文件互不相交、且没有共享的隐含决策时才并行写，并且各自用独立的 worktree | Cognition 两篇；superpowers；spec-kit 的 `[P]` 标记；Claude Code 最佳实践 |
| 用 ticket 隔离上下文 | 每个 task 交给一个全新的子 agent，它看不到主会话。因此 task 必须自带足够信息：负责哪些文件、接口（消费什么、产出什么）、怎么验证 | superpowers writing-plans 和 subagent-driven-development；Anthropic 多 agent 研究系统 |
| 测试 | 给 Claude 一个能跑出 pass/fail 的检查；要求贴出命令和输出作为证据。是否严格 TDD，社区并不统一：spec-kit 默认测试可选，superpowers 强制 TDD，而后者的 token 成本是用户最常抱怨的一点 | Claude Code 最佳实践；spec-kit；superpowers |
| 审查 | 由不共享写代码上下文的全新 reviewer 来做，对照 spec，跳过风格问题；spec 符合度和代码质量合并成一次审查 | Cognition 2026；Claude Code 最佳实践；superpowers 6 |
| 成本 | 单个 agent 约是普通对话的 4 倍 token，多 agent 约 15 倍；只在任务价值够高时才用。每个角色用够用的最弱模型；思考深度由 effort 控制，而不是靠提示词措辞 | Anthropic 多 agent 研究系统；superpowers；Claude Code 最佳实践 |

**由此得出 zstack 的写法**：
- 绝大多数规则写成**原则加判断依据**，由模型按场景决定。
- 只有两处写死，因为它们是"窄桥"：
  - `.scratch` 的文件格式——`implement` 和子 agent 都要读它；
  - 不可逆操作必须先确认。
- 不写死任何具体数字（并发数、问题数、行数）。可以给社区的参考值，但明确是"参考"。
- 项目特有的策略（例如 e2e 什么时候跑、测试负载上限）不进 skill，由项目自己的指令文件提供。

---

## 2. 形态

```
zstack/
├── .claude-plugin/plugin.json
└── skills/
    ├── zstack/SKILL.md        # /zstack 启用：内核 + 路由
    ├── setup-zstack/SKILL.md    # 从项目用语初始化 GLOSSARY.md
    ├── domain-modeling/SKILL.md # 设计对话中主动打磨领域模型并更新 GLOSSARY.md
    ├── plan/SKILL.md          # 调研 → 方案 → 验证设计 → 拆分
    ├── implement/SKILL.md     # 按 .scratch 执行
    ├── fix/SKILL.md
    ├── research/SKILL.md      # 只调研
    ├── review/SKILL.md        # 审查 diff
    ├── audit/SKILL.md         # 定期结构审计 + 重构规则
    ├── architecture-design/SKILL.md # 从业务目标与技术约束推导设计，评审架构、按需重构并验证
    ├── product-audit/SKILL.md # 从用户和 API 调用者的实际任务审查体验、提出改法并复测
    └── zstack/references/
        ├── scratch-format.md  # spec / ticket 格式（固定）
        └── brief.md           # 子 agent 简报格式
```

- 不使用 hook，没有常驻注入。启用 `/zstack` 后，内核在整个会话里生效。
- 子 agent 的简报第一行指向 `brief.md` 里的 worker 规则；这和 pstack 的做法一样，但内容短得多。
- 可以由路由进入，也可以直接用 `/zstack:plan` 这样的命令。`setup-zstack`、`domain-modeling`、`architecture-design` 和 `product-audit` 还允许模型按任务描述自动匹配。

---

## 3. 内核（`/zstack`）

**编码**：取自 ponytail，它本身就是一套社区实践。
- 改动前，先找出这次改动必须触及的所有地方。
- 按"最小完整改动"阶梯选做法：不需要的不做 → 复用仓库已有的 → 标准库或平台自带 → 已安装的依赖 → 最少的新代码。
- 已知有局限的捷径，标注 `shortcut:`。
- 永不省略：信任边界上的校验、防止数据丢失的错误处理、安全。

**回复**
- 使用用户的语言，先给结论。
- 声称"完成"时附上证据（命令和输出）。
- 结尾一行：跳过了什么、有什么风险。

**自主**
- 可撤销的事直接做，做完说明。
- 不可逆的操作先确认：force-push、删数据、部署、对外发消息。

**路由**：按规模判断。用户可以随时改判。

| 规模 | 做法 |
|---|---|
| 初始化项目名词表 | `setup-zstack` |
| 推敲领域术语、在设计过程中更新名词表 | `domain-modeling` |
| 小：意图明确，改动局部 | 直接改，然后验证 |
| 中：一个会话做得完 | 在对话里走 `plan` 的前两步（方案写在对话中，不落文件），然后在同一上下文里实现，最后审查 |
| 大：能拆成相对独立的部分，或一个会话装不下 | `plan` 产出 `.scratch`，提示用户 `/clear`，然后 `/zstack:implement` |
| bug | `fix` |
| 只想知道别人怎么做 | `research` |
| 系统设计与架构评审、领域建模、数据与接口设计、职责划分、依赖梳理、系统精简与变更验证 | `architecture-design` |
| 代码结构审计、仓库健康检查、定期清理 | `audit` |
| 产品设计评审、界面或 API 可用性走查、体验优化和改动后的复测 | `product-audit` |

---

### 3.1 `setup-zstack` 初始化项目名词表

`/zstack:setup-zstack`（Codex 用 `$zstack:setup-zstack`）默认在项目根目录创建 `GLOSSARY.md`。从项目文档和实际流程提取已确定的领域概念，每个概念用一行写明首选名称和定义，用 `_Avoid_` 标出项目中出现过的同义词。歧义留在对话里确认。空项目先建标题，已有条目的名词表保持原样。

沿用 [mattpocock 的领域建模方法](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md)和[名词表格式](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/GLOSSARY-FORMAT.md)中的术语选择规则。已有 `GLOSSARY-MAP.md` 时按上下文定位，已有其他名词表时避免重复建表。设计讨论中由 `domain-modeling` 持续维护术语，`plan` 拆票时补充确定的术语，`audit` 检查实现与定义是否一致。

### 3.2 `domain-modeling` 主动打磨领域模型

`/zstack:domain-modeling` 用于设计讨论中主动维护领域模型，而不仅是从名词表里读词。沿用 mattpocock 的 domain-modeling：对照名词表质疑冲突用词、把模糊或过载的词收敛为精确名称、给泛化名词加上所属概念、用具体边界场景检验概念关系、对照代码发现矛盾，并在术语一确定时更新 `GLOSSARY.md`。名词表的位置和格式沿用 `setup-zstack`。

不引入上游的 ADR 部分：不建 `docs/adr/`，也不在术语讨论中提议写 ADR。

---

## 4. `plan`（v3 更新见 §5.4）

**1. 调研**
- 先读代码和上下文，用几句话写清场景和硬约束。
- 找出这个问题在社区里的成熟做法：官方文档、主流开源实现、相关标准。调研规模与问题大小相称；有多个独立问题时，可以并行派只读子 agent 去查。
- 结论分成三类：
  - **共识**：直接采用；
  - **分歧**：写明选项和各自适用的场景；
  - **本场景的特殊点**。

**2. 方案与提问**
- 共识和合理默认值直接写成**假设**，不提问；用户可以推翻。
- 只有"没有合理默认值、答案又会改变产出"的点才提问，按影响 × 不确定性排序，每个问题附推荐答案。
- 问题**编号后一次性列出**，方便用户批量回答或回"全部按推荐"。这是你的习惯，因此保留。
- 问题数量参考 spec-kit 的上限 5 个；超出时只问最关键的几个，其余写成假设。
- 不问实现细节。

**3. 验证设计**
- 为每个交付点定一个能跑出 pass/fail 的检查，优先复用项目已有的测试和命令。
- 新增测试只用在有判断逻辑的地方。是否先写失败的测试（TDD），由场景决定：bug 有低成本的复现方式，或用户要求时才用。

**4. 拆分**（只用于"大"规模）
- 写 `.scratch/<feature>/spec.md` 和 `issues/NN-<slug>.md`。
- 每个 ticket 写明：负责哪些文件或区域、接口（消费什么、产出什么）、被哪些 ticket 阻塞、验证命令。
- 文件互不相交、也没有隐含共享决策的 ticket，标记为可并行。
- spec 只记录决策和链接，不粘贴代码，不重复调研原文。

---

## 5. `implement`、`fix`、`research`、`review`（v3 更新见 §5.4）

| Skill | 要点 |
|---|---|
| `implement` | 读 `.scratch`，按依赖顺序推进。**每个 ticket 交给一个全新的子 agent**，以此隔离上下文；简报只给路径和 ticket 编号。标记为可并行的 ticket 才同时跑，各自用一个 worktree；其余串行执行。每个 ticket 结束时贴出验证证据，并更新它的 Status。全部完成后跑一次项目级验证，然后交给 `review`。子 agent 默认继承当前模型；只有在机械性的 ticket 上才降级。 |
| `fix` | 复现 → 缩小范围 → 修根因 → 用原来的复现方式验证。有低成本的测试路径时，先把回归测试写出来。 |
| `research` | 只读。优先一手资料，结论附链接。产出"决定 / 理由 / 备选"；内容多时写入 `.scratch/<topic>/research.md`。 |
| `review` | 使用全新子 agent，只给它 spec 和 diff。检查顺序：正确 > 安全 > 负载 > 是否有测试 > 性能 > 精简（取自 ponytail-review）。每条发现都要有具体触发场景，跳过风格问题。范围是 diff、分支或 PR；整仓库的结构审计交给 `audit`（§5.1）。 |

### 5.1 `audit`（v2.1 新增）

**问题**：智能体习惯沿着现有实现继续写，反复下来就是实现膨胀、结构不合适、定义冲突。内核原本只有“复用周围代码的写法”“保持现有结构”，没有反向约束。

**借鉴**
- ponytail-audit / ponytail-debt：整仓库一次性报告，不改代码；每条发现要有具体场景；`shortcut:` 账本，没写升级条件的标 `no-trigger`。
- mattpocock improve-codebase-architecture / codebase-design / domain-modeling：先用 git 历史找热点再扫；删除测试、单实现接口只是假想的扩展点；一个概念一个名字（`_Avoid_`）；被否决且理由重要的写成 ADR，避免反复提。
- pstack refactoring / redesign-from-first-principles / model-the-domain / migrate-callers-then-delete / encode-lessons-in-structure：问“如果今天按全部需求重写会是什么样”；先锁定行为、先删后加、同一次改动里迁移调用方并删除旧接口、可读性没改善就回滚；反复出现的机械问题改成 lint 或脚本。

**设计**
- `/zstack:audit [区域 | since <ref> | repo]`。范围依次取：用户指定 → 上次报告以来的改动 → 改动热点。只读，报告存到 `.scratch/audit/<date>.md`，末尾有 Declined 一节。
- 五个检查方向：跟着旧实现走、结构、定义冲突、膨胀、技术债和自动检查。正确性和安全仍归 `review`。
- 每条发现要有证据（两边的 `file:line`、grep 输出）、具体代价、目标结构和强度。
- 用户选中的条目，小的按重构规则直接改，大的交给 `plan`。被否决的写进 Declined；理由重要的提议写 ADR。
- **预防**：内核加三条——结构本身是难点时要说出来；只能靠“再加分支、同步标志、近似代码或新名字”才放得进去，就先整理结构或标为审计候选；一个概念一个定义，替换内部接口时同一次改动删除旧接口。`review` 的 Lean 一项同步检查这类问题。
- **定期**：不用 hook。`implement` 结束时，如果出现审计候选，或者这个区域在上次审计后已经落地了几个功能，提示运行 audit。需要定时运行时，用户可以自己用 `/schedule`。
- 重构规则放在 audit 里，`plan` 和 `implement` 引用它，不单独做 `refactor` 命令。

### 5.2 对照上游 issue 的修补（v2.2）

调研了 ponytail、pstack、mattpocock、superpowers 的 issue。这次只照搬上游已有的做法，需要自己设计的暂不改。

| 问题 | 改动 | 照搬自 |
|---|---|---|
| Claude Code 的 worktree 默认从默认分支起步，不是工作分支（已实测） | 并行 ticket 的 worker 先确认 base，不对就 reset；交付前合并工作分支最新提交 | mattpocock `implement-spec`；mattpocock#1329 |
| 崩溃后 `doing` 的 ticket 无人处理 | `implement` 加 Resume：用 git 重建状态，不重做，跑 Verify 后再落地或重派剩余部分 | pstack `session-pickup` |
| review 的"没有错误结果就不算发现"滤掉了 Lean | Lean 算判断项，引用代码行，项目规范优先 | mattpocock `code-review` 的坏味道基线；ponytail#1295 |
| review 只看一处调用就判定"未使用" | 判定前全仓 grep | ponytail-audit（#714）；ponytail#1358 |
| review 后一个修复者处理所有发现 | 按文件分批，交给多个新子 agent 并行；重试时带上一个 agent 的报告和分支 | mattpocock#1469；pstack poteto-mode |
| review 漏掉新建的未跟踪文件 | 范围包含 `git ls-files --others --exclude-standard`，启动前确认 diff 非空 | mattpocock `code-review`（PR #1532） |

暂不改：`.scratch` 不入库、修复后重跑 Verification、由编排者自己建 worktree。三家都没有现成做法，等遇到问题再设计。

### 5.3 测试护栏（v2.2，已被 §5.4 取代）

> v3 已推翻本节结论；以下保留为当时的记录。

pstack 和 mattpocock 都有 `tdd` skill。zstack 仍按 §1 不强制 TDD，只把两边的护栏并进现有 skill：

| 改动 | 位置 | 照搬自 |
|---|---|---|
| 修复前先跑回归测试，确认是因为这个 bug 失败；宁可不写也不写坏测试；不为迁就错误实现改测试或削弱断言 | `fix` 第 4 步 | pstack `tdd` |
| 用"两种设想改动"判断测试：把行为改坏必须失败，只改内部实现必须通过；无理由削弱的断言也算 Tested 发现 | `review` 第 4 项 | pstack `principle-test-behavior-not-implementation`；mattpocock `tdd` 的 Anti-patterns |
| 证据要来自真实产物，并在改动所在的那一层验证；typecheck、lint、"能编译"、子 agent 自述不算；验证不了就写"未验证" | 内核 Replies | pstack `principle-prove-it-works`、feature playbook 第 5 步 |
| worker 写测试用同一判断标准，期望值取自需求；新检查先见它失败一次再信它通过 | `brief.md` worker 规则 | pstack `principle-test-behavior-not-implementation`；pstack formal verification（没见过失败的检查不算证明） |

没有照搬 mattpocock 的"先和用户确认 seam"和纵向切片循环：它们会让每个功能都走 TDD，与 §1 的取舍冲突。

暂不做：pstack 的 `create-verification-skill`（为项目生成驱动真实应用的验证 skill）。工作量大，等遇到 UI 改动确实验证不了时再考虑。

### 5.4 TDD 与 seam（v3，2026-12-10）

**决策**：推翻 §5.3 的“不强制 TDD、不照搬 seam 确认和纵向切片”。新版把 TDD 设为默认，但按 seam 豁免；`plan` 先定 seam，`implement` 中 `TDD: yes` 的 worker 在 seam 上跑 red-green。

**改动**

| 位置 | 改动 |
|---|---|
| `skills/tdd/SKILL.md`（新增） | seam 定义、red-green 纵向切片、测试标准、三个反模式（实现耦合、同义反复、横向切片）、豁免矩阵。`plan`、`implement`、`fix`、`review` 通过路径引用，也可 `/zstack:tdd` |
| `plan` | 第 3 步从“验证设计”改为“seams 与验证”：每个 seam 写 catches/misses、pass/fail 检查和 `TDD: yes` / `no`；seam 与问题同批让用户确认。第 4 步按 mattpocock `to-tickets` 重写：纵向 tracer bullet、每片适配一个 fresh context、先 prefactor、blocking edges、wide refactor 用 expand–contract，写文件前先确认粒度 |
| `scratch-format` | spec 增加 Problem / Solution / 可选 User stories / Test seams / Out of scope；ticket 增加 `TDD`、`Seams`、`Acceptance criteria`，保留 Scope / Interfaces / Verify |
| `implement` | dispatch 前检查 ticket 的 seam/TDD，缺失时由编排者回填；worker 读 tdd、只在 ticket 的 seam 上 red-green，过程中 typecheck 和单文件测试，全量留给 Finish；Check 阶段要求报告里能看到测试先失败。保留 resume、worktree、合并和分批修复 |
| `brief` | worker 规则加入 seam 禁令、red-green 循环和测试标准 |
| `review` | Tested 项检查：只用 spec 同意的 seam、三个反模式、测试名描述能力、无失败记录的批量测试 |
| `fix` | 有真实 seam 的 bug 先写失败的回归测试，再修根因 |

**没有采纳**

- to-spec 的“纯综合、不访谈”：zstack 保留调研 + 编号提问，to-spec 只用于最后的落盘。
- 发布到 issue tracker：继续用 `.scratch`。
- spec 不写文件路径：对 spec 成立；ticket 的 `Scope` 保留，因为 fresh subagent 和 worktree 并行需要文件归属。
- 每个 `/implement` 只做一个 ticket：zstack 的 `implement` 编排整张任务图，对应上游 `implement-spec`；隔离发生在 worker 层。
- 强制长 user stories：按任务规模可选。

**验证**：静态检查 frontmatter 和相对路径；用三个真实任务（小修 / 中功能 / 大需求）跑 baseline 与新版，确认 seam 在实现前确定、测试先红后绿、ticket 是纵向切片。

---

## 6. 怎么验证 zstack 本身

按 Skills 最佳实践的做法：先评测，再补规则。

1. 从你的历史里挑 3 个真实任务：一个小修复、一个中等功能、一个可拆分的大需求。
2. 分别在不启用插件和启用 `/zstack` 两种情况下各跑一次，比较 token、提问数、产出的文档行数和最终结果。
3. 第一版只写最少的规则；后续只针对观察到的失败补规则。

---

## 7. 来源

- Anthropic Skills 最佳实践：https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- Claude Code 最佳实践：https://code.claude.com/docs/en/best-practices
- Anthropic 多 agent 研究系统：https://www.anthropic.com/engineering/multi-agent-research-system
- Context engineering：https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Cognition：https://cognition.com/blog/dont-build-multi-agents ，https://cognition.com/blog/multi-agents-working
- spec-kit：https://github.com/github/spec-kit
- superpowers：https://github.com/obra/superpowers ，https://blog.fsck.com/2026/06/15/Superpowers-6/
- Kiro specs：https://kiro.dev/docs/specs/
- BMAD-METHOD：https://github.com/bmad-code-org/BMAD-METHOD
- ponytail（audit / debt / review）、mattpocock skills（to-spec、to-tickets、implement、implement-spec、tdd、code-review、improve-codebase-architecture、codebase-design、domain-modeling、retro）、pstack（refactoring playbook 及相关 principle）：本地插件缓存中的 skill 原文
- 对 SDD 的批评：https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html ，https://blog.scottlogic.com/2025/11/26/putting-spec-kit-through-its-paces-radical-idea-or-reinvented-waterfall.html ，https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html
