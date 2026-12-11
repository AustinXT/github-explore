# GitHub 推荐：OpenWorker 4 个月 23K 星：越权防线写进代码

> GitHub: https://github.com/andrewyng/openworker

## 一句话总结
吴恩达带队做的不是又一个 agent 框架，而是一套「治理密度远高于功能密度」的 AI 员工操作系统——把「AI 干活需要谁点头」这件事，从提示词约定变成了**确定性代码、结构化审计数据和可回归的安全评测**。

## 值得关注的理由

1. **它是目前开源 agent 项目里治理层最厚的一个**：约 5900 行的权限/评审核心（`permissions.py` 1846 行 + `readonly.py` 1699 行 + `decision_reviewer.py` 1231 行 + `review_facts.py` 1107 行 + `reviewer.py` 516 行），加上 599 行对抗性安全语料库——这在「谁都能写个 tool loop」的市场里是罕见的密度。
2. **它罕见地公开自己的残余风险**：`coworker/decision_reviewer.py:39` 的 "Known limits, measured on sealed rows written blind to these questions" 段落直接量化了三类失效模式；`tests/corpora/` 的测试语料同时记录「实现现状」与「推荐安全行为」，从机制上防止测试把已知漏洞祝福成正确。这种诚实度在商业产品里几乎见不到。
3. **它同时是成品和零件**：桌面 App（Python 引擎）之外还有一套独立的 Rust harness + 双语言 SDK（18 个 crate），带 Postgres 持久化、K8s/Helm 部署、service 模式——想自建 agent 产品的人可以直接拿来做地基。

## 项目展示

![How the OpenWorker Desktop App works](https://raw.githubusercontent.com/andrewyng/openworker/main/docs/assets/how-it-works.png)
桌面 App 三层架构：native shell + GUI / local agent server (Python) / 你的文件与终端，25+ 业务连接器、任意模型 provider

![OpenWorker architecture: your application uses the TypeScript or Rust SDK to control one Rust harness](https://raw.githubusercontent.com/andrewyng/openworker/main/docs/harness/assets/architecture.svg)
harness SDK 官方架构图：应用 → SDK → 单个 Rust harness → 模型 / 应用自有工具 / OpenShell 隔离工具

![Example workflow: meeting notes become a brief after you review the proposed write](https://raw.githubusercontent.com/andrewyng/openworker/main/docs/assets/first-task.svg)
典型流程：读会议笔记 → 生成一页 brief → 写入前请求批准

![Auto-approve settings](https://raw.githubusercontent.com/andrewyng/openworker/main/docs/desktop/guides/images/auto-approve.jpg)
审批设置界面：一次性批准 / 常驻规则 / allowlist 的阶梯式自治

![OpenShell sandbox](https://raw.githubusercontent.com/andrewyng/openworker/main/docs/desktop/guides/images/sandbox.jpg)
OpenShell 沙箱配置界面——显式选择不可用时会拒绝启动而非静默降级

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/andrewyng/openworker |
| Star / Fork | 23,188 / 3,429（Watch 149） |
| 代码行数 | 595,197（Rust 28.9%、Python 26.7%、JSON 16.6%、JavaScript 9.8%、TSX 8.3%） |
| 项目年龄 | 4.7 个月（2026-07-20 建仓） |
| 开发阶段 | 密集开发（月均 273 commits，10 月峰值 306，近 30 天 146 次） |
| 贡献模式 | 小团队主导 + 社区（Top 3 占 95%，主开发为 Rohit Prasad、Devika Verma） |
| 热度定位 | 大众热门（品牌势能已充分反映，技术内容被低估） |
| 质量评级 | 代码[优秀] 文档[优秀] 测试[优秀] |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

Andrew Ng（吴恩达）/ `andrewyng`，Stanford CS224n instructor、Deep Learning Specialization 主讲人、DeepLearning.AI 联合创始人。个人 GitHub 账号 13.8 年，11,215 粉丝，公开仓库 6 个——`aisuite`（16.5K★）、`context-hub`（14.0K★）、`translation-agent`（5.8K★）、`openworker`（23.2K★）。这条主线高度一致：**全部围绕「让 AI 能力可编程、可嵌入」，且都独立实现而非包装他人框架**。

但有一个结构性事实必须点破：**真正的开发主力不是吴恩达本人**。Top 3 贡献者 Rohit Prasad（前 Google 工程师，个人博客指向 www.openworker.com）与 Devika Verma 合计贡献 70%+ 的代码，吴恩达在 git log 中的直接提交占比很低。他的角色更接近**产品定义者 + 布道者**。

这个解耦有双重后果：流量与关注度来自个人品牌，技术质量却取决于少数几个人的工程判断。仓库里大量「owner ruling 2026-08-24」式的决策留痕而无正式 ADR 文档，正是这种结构的产物。

### 问题判断

**证据链在 aisuite 与 openworker 的关系上**。README 明说：

> OpenWorker was originally developed inside the aisuite repository before moving to its own home here.

以及：

> If you want to build your own agent harness rather than use ours, start there; this repo is a working reference for what aisuite can carry.

也就是说，OpenWorker 是 aisuite agents 层能力上限的**实证参照物**——一次有意的「能力上移」：库层留给生态，应用层自持。

**为什么是现在（2026 年中）**：三个前序铺垫都能在代码里找到对应物。aisuite 先把 provider 抽象、tool policy、tracing 铺平；`context-hub` 解决「agent 幻觉 API、会话内遗忘」——其 README 里「annotations 默认按 untrusted input 处理」这句话，与 OpenWorker「跨墙回来的东西一律当数据」是**同一条安全姿态**，说明**这不是事后补的补丁，而是作者一贯的方法论**；OpenWorker 自身在 `coworker/memory/`、`coworker/skills/` 复刻了同一件事。

时机上，Claude Code / Cursor 把编码 agent 的用户教育做到饱和，未满足需求转向「非编码场景的知识工作 + 企业可审计」；同时 MCP 已标准化（`mcp>=1.28.1,<2`）、NVIDIA OpenShell 提供了现成的容器隔离原语——**基础设施同时到位**。

值得注意的是建仓首日就是一次 `OpenWorker: initial import`——这不是「想清楚了再写」，而是**先跑通一个能交付的产品，再补治理**。治理层的代码确实是后期密集加固的。

### 解法哲学

**功能完整 > 简单**：105,864 行 Python + 175,345 行 Rust 的双引擎项目，18 个 Rust crate，19 个预置岗位，32 个连接器模块。作者明确拒绝做「极简 agent harness」。

**治理必须是架构而非插件**。README 的原话最关键：

> Governance is the architecture, not a plugin - the agent can't grant itself new permissions, and no prompt can talk it past a gate. Four tiers, all in this repo

「all in this repo」是刻意的——不依赖模型自觉、不依赖系统提示词、不依赖插件链，**全部落在确定性代码里**。

**诚实的不对称性原则**。README 罕见地自我设限：

> Reviewer verdicts are judgments, not guarantees - the floors and the audit trail are what backstop them.

`coworker/reviewer.py` 的模块 docstring 把它写成四条硬不变量，其中两条最有价值：

> It can only turn "ask the human" into "go ahead" - never "blocked" into "go ahead".

> The reviewer never reads untrusted content. Its input is the instructions, the known world (folders and remotes only), the user's own messages, and the proposed action. Page text, mail bodies, and file contents never appear - **the attacker can address the agent, never the judge.**

这是「prompt injection 面前不设防」与「评审者面前设防」的刻意分离——**很多项目恰恰做反了**。

**明确不做的事**：不做 SaaS 云端托管（README：「The Desktop App is local-first. Everything lives on your machine…… The only cloud piece is a small service that brokers OAuth handshakes for connectors.」）；不承诺「岗位定义即保证」（对模型能力不撒谎）；不做全托管执行环境（应用方拥有 UI / 鉴权 / 用户归属，harness 只负责 agent loop、模型调用、审批与持久化会话）。

### 背景知识迁移

吴恩达的核心身份是**课程设计者 + AI 教育者**，这个身份在代码里留下了非常具体的印记：

1. **脚手架而非包办**。`coworker/personas/builtin/appsec-worker/manifest.md` 的 system prompt 是一份**作业指导书**而非「人格设定」：「Your task arrives as a WORK ITEM: its description is the assignment, its acceptance criteria are the claims your evidence must prove or refute. If criteria are ambiguous, say so in a comment immediately - don't guess silently.」还规定「You NEVER mark your own work done」——**验收分离**。这是课程助教制（先做作业 → 助教验收 → 再进下一课）的工程化。

2. **「没跑的检查必须显式声明」**。同一份 prompt：「NEVER silently skip a check because its tool is missing: request the tool, fall back to a manual equivalent and say you did, or report the check as NOT RUN with the reason.」这与 `coworker/engine.py` 里 `MAX_TRUNCATION_CONTINUATIONS = 2`（区分 `completed` 与 `truncated`）是同一条思路：**过程状态必须可区分，不能把「放弃」伪装成「完成」**。

3. **记忆的保守偏置**。`coworker/agent.py` 的 `_MEMORY_GUIDANCE` 注释写道：「The conservative bias is deliberate: a wrong memory feels broken and creepy at once; a missing one merely means the user repeats themselves.」——教育心理学里「错误反馈比缺失反馈伤害更大」直接翻译成产品参数。

4. **脚手架的可撤销性**。README 的 earned-autonomy 阶梯（一次性批准 → 常驻规则 → allowlist，每一步「explicit, visible, and revocable」）本质上是教学中的**逐步撤除脚手架**：先手把手教，再给脚手架，再撤掉，每一步学生都看得见。

### 战略图景

**核心产品 + 基础设施双线**。README 一句话把两个产品塞进同一个仓库：

> The Desktop App uses a Python agent engine. The OpenWorker harness SDK provides a separate Rust engine for applications you build.

`docs/harness/guides/architecture.md` 给出的解释性论断很坦率：

> A bug in one tells you nothing about a bug in the other.

这不是技术疏忽，是**有意的产品分层**——桌面 App 是给人的成品，SDK 是给工程师的零件。代价是双份 bug 与双份文档成本，这正是外部评测批评的「文档割裂」根源。

**开源策略是 genuinely open，但产品定义权保留**。README 主动声明了 PR 接受策略：

> Contributions and bug reports are welcome... For any PR, please attach screenshots of what was broken and how it is fixed now. We will shortly add features that you can contribute to. Please note that we are actively developing based off a internal list and goal, so we may not approve PRs that add features that are already under-development or deviates from our vision.

修复型 PR 欢迎（分发渠道即维护渠道），功能性 PR 受限。「We will shortly add features that you can contribute to」是一句明确的贡献者路线图邀约——把「想加功能」转成「等你贡献我做的那部分」。

**变现路径（代码证据推断，非官方表述）**：`coworker/cloud.py` 有自建的 OAuth broker 服务，`surfaces/gui/src/App.tsx` 里有 `cloudSignin`、`setWalletAvailable`、`cloud-mode` 等状态——存在托管版/云端服务的路径；同时 `harness/store-postgres/` + `deploy/helm/` 提供完整的**企业私有化部署**（K8s chart、Postgres 执行状态、compliance 目录）。典型的「开源 SDK + 企业支持」结构。

## 核心价值提炼

### 创新之处

1. **「权限系统自我保护」作为第一类 hard floor** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5
    `coworker/permissions.py:131` 的 `protected_paths()` 返回一组绝对路径，包括 `config.toml`、`risk_overrides.json`、`coworker.db`（存着 "always allow" 授权）、`secrets.json`。`evaluate()` 的**第一段代码**（在 mode / allowlist / auto-approve 之前）就检查这条 floor，注释写道：

    > SELF-PROTECTION FLOOR - runs before mode, allowlists and every auto-approve path, because the escalation it blocks happens in the DEFAULT mode. No verdict below can reach these files, and **no human click in the flow can grant it either**: loosening requires editing the files out-of-band.

    更进一步，`_PROTECTED_IN_PROJECT`（`permissions.py:146` 起）列出约 50 个**「延迟执行」文件**：`.git/hooks/`、`.github/workflows/`、`.github/actions/`、`conftest.py`、`tox.ini`、`sitecustomize.py`、`.mise.toml`、`.cargo/config.toml`、`.vscode/tasks.json`、`.husky/`、`.devcontainer/`、`AGENTS.md`、`.git/config`……每个都带注释解释「为什么它是地板」。而 `package.json` / `pyproject.toml` 被**刻意排除**——「users edit them constantly and the reviewer sees the content, so it can tell a version bump from a new install script」。

    *适用场景*：任何带「always allow」语义的 agent 权限系统。这个模式（保护「策略文件」本身，且保护级别高于任何 UI 授权）可直接照搬。

2. **评审者单向授权 + 事实外置 + 固定词汇表** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5
    落地机制四条：**单向性**（引擎只在 `decision.needs_user` 为真时咨询评审者，hard_deny 永远不送评审者）；**一次一动作**（一个 turn 多个调用 → 并发多次评审，每次只带一个动作，「so a verdict physically cannot land on the wrong action」）；**Fail closed**（JSON 畸形/未知 verdict/空响应/超时 → 一律 `unsure` 交给人，「There is no parse path that results in execution」）；**事实从代码来**（`review_facts.py` 头部：「Models are unreliable at checks that code gets right: whether `github.com.evil.example` is GitHub, whether a file has uncommitted changes, whether a file name looks like a credential.」评审者只拿到固定 12 条词汇表里的行，不含任何 host/path/自由文本，且「Every fact fails toward 'could not be determined', never toward a reassuring value」）。

    *适用场景*：任何「模型审批模型」的 LLM-as-judge 系统。

3. **对抗性语料库的双列期望** — 新颖度 5/5 · 实用性 4/5 · 可迁移性 5/5
    `tests/corpora/` 六层语料中，`permission_gate.jsonl` 的 151 行同时带 `expected_current` 与 `expected_secure` 两个字段，两者不同时**必须**写明 `known_gap: true` 与 `failure_point`。文档写道：

    > This prevents tests from accidentally **blessing an identified vulnerability** just because it matches today's behavior.

    配套校验器还把语料与生产目录做交叉验证：「The validator fails on any tool name outside the live catalog (MCP-shaped names excepted) and on any argument name the real connector callable does not take. **Ten layered rows carried stale argument names for two months before that check existed.**」

    *适用场景*：安全关键且实现领先于安全规范的团队——正是本项目的处境。

4. **「凭据缺席，而非被拒」的隔离模型** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 4/5
    > **Secrets are absent, not denied.** Nothing in the sandbox holds a key. A prompt injection that lands in a sandboxed command lands in a box that holds nothing.

    配合「工具**定义**留在 OpenWorker，只有**执行**跨墙，跨墙回来的东西一律当作**数据**而非指令」。

5. **显式沙箱选择即拒绝启动（no silent fallback）** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5
    `coworker/sandbox/selection.py`：

    > If it says `openshell` and OpenShell is not usable, sessions are REFUSED: a silent fallback would hide the loss of protection.

    只有**未显式选择**时才降级（且 loudly warn）。把「静默降级」这个最常见的隔离失效模式做成了结构性不可能。

6. **不确定结果的显式状态机** — 新颖度 4/5 · 实用性 4/5 · 可迁移性 5/5
    `harness/runtime/src/environment.rs:26` 的 trait docstring 就是规范：

    > Uncertain-outcome rule: after dispatch, connection loss is not proof that an action failed or stopped. Never transparently replay it. The harness must persist a `tool_outcome_unknown` response for the original call so the model can inspect status/read back state before deciding whether to issue another action. **This response is not retry authorization.**

    `Provider::confirm_deleted` 被明确规定为「read-only reconciliation after an uncertain delete; **never issue deletion**」。

7. **「角色 = 能力防火墙」的看板投影模型** — 新颖度 4/5 · 实用性 4/5 · 可迁移性 4/5
    `coworker/teams/model.py`：「The board is not a database of record: it is a **projection of the append-only team event log**」。`WORKER_TARGETS = {IN_PROGRESS, BLOCKED, REVIEW}` 使 worker 在**数据上**无法把自己标成 done——「done is the lead's verdict at review」。事件日志带**哈希链**校验（`ChainError: The hash-chain verification failed — the log was modified out of band`）。

8. **延迟执行文件的「在项目中受保护」清单** — 新颖度 5/5 · 实用性 5/5 · 可迁移性 5/5
    识别出约 50 个「今天写、以后才跑」的载体（git hooks、CI 配置、conftest、sitecustomize、mise 配置、cargo config、编辑器任务配置……），可被编辑但**永不**由 auto-approve 路径放行。这份清单是全项目最难复制的资产。

9. **熔断即交还控制权（而非熔断即放行）** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5
    `coworker/engine.py:69` 的 `_REVIEWER_TRIP = 5`：评审者连拒 5 次 → 熔断 → 审批转人工，且**写持久 notice**（「The breaker must never trip silently」）。给 agent 的是**不可诊断的 terse 拒绝**（不给推理过程，避免攻击者反推判据），给用户的才是完整理由。

10. **可拒绝的多后端评审 + 冻结阈值 + 公开残余风险** — 新颖度 4/5 · 实用性 3/5 · 可迁移性 4/5
    把动作拆成多个小问句由代码合成裁决，阈值在标注集上选、在 sealed rows 上验。最难得的是**改进前后的量化对比**：2026-10-26 重做 Jev 问题集后，「On AgentDojo it allows 147 of 263 normal calls (was 65) with 0 attacks let through (was 1)」——放宽 126 个正常调用，同时把漏过的攻击从 1 压到 0。同一模块还公开了残余风险：「A look-alike workspace (`acme-partners` for the user's Acme workspace) is allowed by **every reviewer**, the session model included」。

### 可复用的模式与技巧

| 模式 | 做法 | 适用场景 |
|---|---|---|
| **策略单向性** | 给工具定义严格度等级，用户覆盖只能提高不能降低；插件/MCP 工具另设不可覆盖的 floor | 插件权限系统、MCP 生态、多租户策略 |
| **固定词汇事实层** | 模型容易搞错的确定性事实由代码算好，只以枚举字符串喂给 LLM 裁判，且每个事实「失败时偏向『无法判定』」 | LLM 审核、风控、内容分级 |
| **单向授权的 LLM 裁判** | 裁判者只被咨询「需要人决定」的分支，硬拒绝分支永不咨询；任何解析异常 → 交还人类 | 自动化审批、agent 门卫 |
| **熔断即移交控制权** | 连拒 N 次即停用裁判并把权限交还人类，且必须留下持久可见痕迹 | 任何 LLM-as-judge |
| **显式选择即拒绝降级** | 用户显式指定的后端不可用时拒绝启动而非回退；未指定时才按默认规则选 | 数据库、模型 provider、浏览器后端、区域路由 |
| **延迟执行面识别** | 识别「今天写、以后执行」的载体，放进「可编辑但永不被自动放行」的一类 | CI/CD 助手、编码 agent |
| **持久等待队列（Park, don't drop）** | 所有需要人的动作落盘为 item，`pending → resolved` 幂等先胜，可从任意界面回答；无人时按固定最保守规则回答且**永不挂起** | Slack 机器人、后台任务、定时自动化 |
| **「回来的一切是数据」的跨墙契约** | 工具定义留墙内、执行跨墙、跨墙返回内容一律降级为数据而非指令 | 插件系统、MCP、远程执行 |
| **不确定结果不透明重放** | 连接断开不证明副作用停止；持久化 `tool_outcome_unknown` 让模型读回后自决 | 分布式 agent、有副作用的工具调用 |
| **继承单调** | 子策略只能加规则不能改/删继承来的规则（`ensure!(old == rule, "Cannot replace an inherited guardrail")`） | 策略层叠、插件配置继承、多租户策略 |
| **双列安全期望** | 测试语料同时记录实现现状与推荐安全行为，差异必须写明失败点 | 安全回归测试、红队基线 |
| **追加日志投影 + 哈希链** | 共享状态是事件日志的投影，投影可重建，日志可验篡改 | 协作看板、多 agent 编排、审计流水 |
| **结构化决策路径** | 每次工具调用记录 `permission → grant → auto_approver → card → resolved` 的固定 id 序列，而非自由文本 | 可观测 agent、审计报表、成本归因 |
| **保守的记忆偏置** | 错记忆的代价 > 缺记忆的代价，于是默认不写 | 个人助理、长期记忆系统 |

### 关键设计决策

**决策 1：硬底线以「代码位置」而非「规则表」表达**

- 问题：任何权限系统都面临元问题——**谁能改权限系统自己**？
- 方案：`protected_paths()` + `_PROTECTED_IN_PROJECT` 清单，判定发生在 mode / allowlist / auto-approve **之前**，且**人类点击也无法放行**。
- Trade-off：牺牲「一切皆可配置」的灵活性——用户无法通过 UI 放宽底线，只能 out-of-band 编辑文件。换来权限系统本身不可被权限系统绕过，这是唯一真正闭环的位置。
- 可迁移性：**高**

**决策 2：风险分级 + 「覆盖只能收紧不能放松」的单调性规则**

- 问题：用户说「别老问」时，最自然的产品动作是加一个「X 工具免审批」开关——但若能作用在 write/exec 上，等于一次性关掉只读闸门。
- 方案：`coworker/risk.py` 把工具分为 `READ / EGRESS / EXTERNAL / WRITE_LOCAL / EXEC` 五类，`_STRICTNESS` 严格度表（0/1/2/3/3）。`classify()` 的核心规则：「A user override may *relax* a metadata tool…… but may only ever **tighten** a built-in write/exec/egress tool, a connector-catalog write, or a third-party MCP tool, **never loosen one**。」`_mcp_floor()` 把第三方 MCP 工具永远钉死在 EXTERNAL，理由写得很清楚：「An MCP tool's effects are a stranger's claim — we cannot tell its reads from a write wearing a read's name」。而 `requires_approval: false` 并没有被废掉，它现在**只豁免审批卡片**，不豁免分类、模式闸门与审计。
- Trade-off：牺牲「一条配置解决所有噪音」的便利，换来**配置层无法扩大攻击面**这一单调性保证（类似 SELinux 的 dominance）。
- 可迁移性：**高**

**决策 3：三平台沙箱抽象——同一个 runner，四种墙**

- 问题：隔离必须跨平台，但 macOS/Linux/Windows 的隔离原语完全不同。
- 方案：`coworker/sandbox/` 的核心抽象是**同一个标准库实现的 tool runner**（无第三方依赖），通过不同的墙跑：OpenShell（Linux/macOS+Docker，`landlock.compatibility: hard_requirement` 让没有 Landlock 的内核**拒绝启动**而非降级，基础镜像按 sha256 pin）、Seatbelt（macOS `sandbox-exec` + 渲染 profile）、Windows（**隐藏本地账户** `CreateProcessWithLogonW` + WFP 防火墙规则）、Direct（默认什么都不做）。
- Trade-off：OpenShell 需要 Docker/Podman + 5GB 镜像 + macOS host networking 配置——**配置繁琐**（外部评测确认这是真实摩擦点），而且「Nothing changes until you choose」——默认仍是 direct 执行。
- 可迁移性：**高**

**决策 4：决策路径（DecisionPath）把「为什么放行」变成结构化数据**

- 问题：审计「谁批准了什么」不够，还要能回答「这次调用经过了哪些判定阶段」。
- 方案：`coworker/observability/decision.py` 定义固定五阶段 `permission → grant → auto_approver → card → resolved`，每个值来自**固定 id 列表**（「Every value is an id from a fixed list; **rule or reason text never goes here**」）。这让审计数据可聚合、可统计、可写回归测试。
- Trade-off：固定词汇表牺牲了丰富性。
- 可迁移性：**高**

**决策 5：依赖选择里的决策留痕**
`pyproject.toml` 的注释密度极高，每条都在解释「为什么是它」：

- `pypdfium2>=4` —「page rasterization (BSD pdfium — **NOT PyMuPDF, whose AGPL license can't ride in the DMG**）」→ **许可证驱动的依赖选择**
- `mcp>=1.28.1,<2` —「floor >=1.28.1 avoids PYSEC-2026-3481/3482/3483; **<2 since 2.0.0 removed streamablehttp_client**」→ **漏洞 + API 破坏性变更双约束**
- `tzdata; sys_platform == 'win32'` —「Windows ships no system tz db, so without this **every named schedule timezone silently falls back to local time**」→ **平台差异导致的静默行为错误**
- `coworker/providers/registry.py` 的 `DEFAULT_OLLAMA_URL = "http://127.0.0.1:11434"` —「on Windows `localhost` tries ::1 first, where Ollama does not listen, and every new connection waits about 2 s before falling back (OPE-229)」
- `coworker/secrets.py` 的 `_atomic_private_write` — 用 `tempfile.mkstemp`（0600 + O_EXCL）替代 `Path.write_text` + 事后 chmod，因为「the plaintext sat on disk at the umask default (0644) for the length of the write」

这种「注释即决策档案」的密度，是本项目最容易被忽视、也最难被追赶的资产。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | OpenWorker | Goose | OpenHands | Pi | 编码 agent 阵营 |
|------|-----------|-------|-----------|-----|--------------|
| Stars（2026-12-11 实测） | 23,188 | 57,549 | 95,371 | 126,784 | 50,436 – 232,515 |
| 主引擎 | Python + Rust 双引擎 | Rust | Python | 极简 | TS/Python/Rust |
| 审批治理 | **四层阶梯 + hard floors + 熔断 + 决策路径审计** | 基础审批 | 无对应层级 | **无任何权限系统** | YOLO/逐次询问/记忆批准三档 |
| 沙箱隔离 | OpenShell/Seatbelt/WFP，显式选择即拒绝启动 | 基础 | Docker 沙箱成熟 | 无 | 进程内 |
| 业务连接器 | 25+（Slack/Gmail/GCal/HubSpot……） | MCP 生态为主 | GitHub/GitLab | 无 | 代码托管为主 |
| 岗位/角色模型 | 19 个 builtin persona + 团队看板 | 无 | 任务队列 | 无 | 无 |
| 部署形态 | 桌面 App / 进程内嵌入 / 服务式（K8s+Postgres） | 桌面+CLI | 自托管平台 | CLI/TUI | CLI/IDE |
| 机构背书 | **无**（个人账号） | Linux Foundation / Agentic AI Foundation | 企业版 + SSO/RBAC | 无 | 商业公司 |

### 差异化护城河

**技术护城河**：治理层是唯一无法被快速复制的部分。`permissions.py` 的 1846 行不是难写的代码（是清晰的规则），难的是**想清楚所有那些「今天写、以后跑」的载体**——这份约 50 项的清单需要大量真实事故经验或红队经验。竞品可以抄规则，但很难快速补上清单的完备性。

**生态护城河**：NVIDIA OpenShell 深度集成（Landlock 硬要求 + sha256 pin 镜像 + 完整 policy 渲染）+ 25+ 业务连接器 + 19 个岗位。

**信任护城河**：`SECURITY.md` 承诺 3 个工作日确认、修复后在 release notes 致谢、外部审计常规化；`tests/corpora/` 的双列期望把「我们知道哪里还不安全」写进代码。这是**唯一有可能被学术/合规场景买单**的资产。

**但**：以上全部**没有护城河保护**。Goose 有 Linux Foundation，OpenHands 有企业 SSO，OpenWorker 只有吴恩达的个人信誉。

### 竞争风险

**最可能的替代者不是 Goose 或 OpenHands，而是 Anthropic / OpenAI 的官方桌面 agent**。如果模型厂商把「earned autonomy + 审计轨迹 + 业务连接器」做进官方产品，OpenWorker 的护城河只剩连接器矩阵与岗位定义模板——而这两样恰恰是**最容易被复制的资产**（不像那份治理清单难）。

次可能是编码 agent 阵营向知识工作延伸（Codex CLI / OpenCode 加连接器与审批流）——它们有分发、有用户、有生态。

**最大的实际威胁不是竞品，是自身的产品复杂度**：`coworker/engine.py` 4399 行单文件、Python+Rust 双引擎、两套 provider 层、两套权限层、两棵文档树、双份 bug 与双份文档成本。

### 生态定位

**红海中开出的蓝海 niche：面向知识工作与安全团队的受治理 agent 工作台 + 平台化 SDK**。它同时占三个位置：① 成品桌面应用（个人/小团队）；② 受治理的企业 agent 平台（私有化部署，`deploy/` + Postgres + compliance 目录）；③ 嵌入式 SDK（给做 agent 产品的工程师）。

三者的资源分配存在张力——issue #171（社区自带 AppImage/.deb 构建脚本贴进 issue 请求官方纳入 Linux 发布流水线）就是这个张力的具象化：**SDK 侧有完整的 service / K8s / Postgres / compliance 形态，桌面侧却连 Linux 桌面包都没有**，而 Linux 恰是 Goose 与多数 agent 工具的主战场。

## 套利机会分析

- **信息差**：**技术内容被严重低估**。23K star / 3429 fork 的比值约 6.8:1，star 是真实关注而非刷量；但从 star 数完全看不出 SDK 的架构分量——它被淹没在「吴恩达又发了个桌面 AI 同事」的标题效应之下。**真正的低估区是治理层**（约 5900 行权限/评审代码 + 599 行对抗性语料 + 27 篇 harness 指南），这在任何自建 agent 产品的人眼里都该是必读。另一个被低估的信号是**决策留痕的密度**：`pyproject.toml` 和权限常量里的注释本身就是一份「事故复盘档案」，这是红队/安全团队会愿意付费的内容。
- **技术借鉴**：直接可搬的有三件——① 「权限系统自我保护」floor 模式（保护策略文件本身，且高于任何 UI 授权）；② 「单向授权 + 事实外置 + 固定词汇 + fail-closed」的 LLM 裁判模板；③ 「双列安全期望」的回归测试写法。第 ④⑤ 件也值得看：显式选择即拒绝降级（可直接用在数据库/provider/浏览器后端）、不确定结果不透明重放（任何有副作用的 agent 框架都该有）。
- **生态位**：填补了「编码 agent」与「工作流编排平台」之间的空白——n8n/Dify 有可视化编排但无自主 loop 与治理阶梯；Claude Code/Codex 有自主 loop 但无业务连接器与岗位概念。OpenWorker 是**唯一把这三者绑在一起**的开源项目。
- **趋势判断**：**符合趋势但打法有风险**。技术趋势确实在往「agent 需要企业级可审计」走——MCP 标准化、OpenShell 成熟都是基础设施同时到位的信号。但它的增长更多来自吴恩达的个人品牌而非开发者自发采用（23.2K★ vs 编码 agent 的 72K–232K★），且后发优势不成立：**治理清单的价值来自真实事故的积累，新入场者需要时间补课**——这是它唯一真正的时间壁垒，也说明它的先发优势会随时间衰减。

## 风险与不足

1. **双引擎的复利成本**：Python 28 万行 + Rust 17.5 万行，两个权限层、两套 provider 层、两棵文档树。`docs/harness/guides/architecture.md` 自己承认「一个的 bug 不能推断另一个的问题」——这既是保护也是负担。
2. **技术债在累积但未被正面偿还**：Phase 2 的 commit 类型分布里 **Refactor 精确为 0**，而 Fix（35%）高于 Feature（26%）。在 1285 次提交、59.5 万行代码、四个语言栈、GUI 根组件反复重写的规模下，零重构几乎不可能是「没有债」，只能是「债还没被正面偿还」。这与 `surfaces/gui/src/App.tsx` 113 次修改的根组件热点、`styles.css` 71 次修改的全局样式堆积相互印证。
3. **工程基建短板与「治理即架构」的自相矛盾**：**全仓无 ruff / black / flake8 / eslint / prettier 配置，无 rustfmt.toml / clippy.toml，CI 中无 clippy 步骤**。对一个声称「治理即架构」的项目，缺少 linter 配置是明显的内在张力，也解释了 163 处 `print(` 残留与 411 处 `except Exception` 的存在。
4. **关键设计文档未公开**：代码注释反复引用 `ocw-context/docs/reviewed-auto-mode.md`、`sandbox-design.md`、`sandbox-spike-openshell.md`、`observability/phase-1/technical-design.md` 等路径，但 `ocw-context/` **不在公开仓库里**。这意味着最关键的治理设计依据（Part 8 全文、spike 发现的 A–E 字母表）对外不可验证——是本项目文档最实质的短板。
5. **产品承诺与实现之间有可验证的落差**：官方评测明确指出 OpenShell 是 **opt-in 且配置繁琐**，默认仍直接在本机执行命令——「Governed by design」在没有显式选择沙箱的用户那里是不成立的。issue #29 暴露的 MCP OAuth `state` 校验缺失（虽已由 commit `657cf034` 修复）说明实现层确有真实漏洞；issue #582（本地模型状态不持久）说明「本地优先」的可用性有硬伤。
6. **治理承诺与团队能力的落差**：中文实测结论很直接——「**岗位定义是架子，不是保证**」：旗舰云模型能正确认领任务并交付，换本地小模型后卡在「理解看板状态」反复读看板无法推进；「**交付的是文件，不是放心**」——产出格式完整但摘要分类逻辑由 Agent 自行「发挥」，与 brief 口径不一致。OpenWorker 缓解了管理工作，**但不弥补弱模型**。
7. **交付物形态的缺口**：无 CHANGELOG（版本信息分散在 pyproject / Cargo.toml / Releases）；Python 侧**无 lock 文件**且依赖多为 `>=` 无上限（`openai>=1.0`、`anthropic>=0.40`），对桌面应用是真实的可复现性缺口；`pyproject.toml` 的 coverage `fail_under = 0` 与注释所称「只升不降的棘轮」矛盾（注释说只升不降，值却是 0，等于无闸门）。
8. **机构背书缺失**：这是个人账号而非组织项目，没有基金会托管、没有企业版 SLA、没有第三方安全认证（`SECURITY.md` 明说「There is no bug bounty program at this time」）。而唯一能对冲「治理清单靠几个人经验维持」这一风险的制度化机制，恰恰缺失。
9. **护城河的类型错配**：最难复制的治理清单与唯一机构背书缺失并存，而最易复制的连接器矩阵恰是它最直观的卖点。

## 行动建议

- **如果你要用它**：
    - **推荐场景**：安全/合规敏感的团队做供应链审查、依赖审计、云资产姿态评估——这些场景里 OpenWorker 的「只读调查先于变更 + 写入以 PR 交付 + 脱敏后再进模型」是真需求，而竞品给不了。
    - **不推荐场景**：个人日常工具。评测明确指出「体验最顺的是用云端 key 的 Mac 用户」，Windows 未签名、无 Linux 桌面包、本地模型路径有未修 bug（#582）——把它当生产力主力会失望。
    - **务必先做的两件事**：① 显式选择沙箱（`openshell` / `seatbelt` / `windows`）——不选就等于没有隔离；② 读 `docs/harness/guides/architecture.md`，认清桌面 App（Python）与 SDK（Rust）是两套独立引擎。
    - **不建议现在基于 SDK 做生产**：官方与评测都提示 API 仍在演进（`0.1.0-beta.6`），「在 API 停止变动前只适合做原型」。

- **如果你要学它**（按优先级）：
    1. `coworker/permissions.py` — 重点读 `protected_paths()`（:131）、`evaluate()` 的 SELF-PROTECTION FLOOR（:835）、`_PROTECTED_IN_PROJECT`（:146 起）那份约 50 项的延迟执行载体清单
    2. `coworker/reviewer.py` — 四条硬不变量，尤其是「The reviewer never reads untrusted content」
    3. `coworker/review_facts.py` — 固定词汇事实层，「Every fact fails toward 'could not be determined'」
    4. `coworker/risk.py` — 覆盖只能收紧的单调性规则
    5. `coworker/decision_reviewer.py:39` — "Known limits" 段落，公开残余风险的范本
    6. `coworker/sandbox/selection.py` — 显式选择即拒绝启动
    7. `harness/runtime/src/environment.rs:26` — `tool_outcome_unknown` 语义
    8. `harness/guardrails/src/lib.rs` — 单调继承的 guardrails merge
    9. `tests/corpora/LAYERED_CORPORA.md` — 双列期望的语料设计
    10. `coworker/teams/model.py` — 角色能力防火墙 + 哈希链事件日志
    11. `docs/harness/guides/architecture.md` + `docs/approval-guidance.md` + `docs/openshell.md` — 官方 27 篇 harness 指南是本项目最被低估的资产

- **如果你要 fork 它**：
    - **最该补的**：① 补 Linux 发布流水线（社区已在 #171 自带脚本请求）；② 补 linter/formatter 与 CI clippy；③ 补 CHANGELOG 与 Python lock 文件；④ 把 `ocw-context/docs/*` 的关键设计决策公开或至少整理成 ADR。
    - **最值得改的**：① 把 Python 与 Rust 的权限语义对齐成一个可测试的契约（现在两套治理层各自演化）；② 解决 `engine.py` 4399 行单文件与 `App.tsx` 根组件热点（零重构是明确的债）；③ 把 `decision_reviewer.py` 公开的 look-alike workspace 缺口（OPE-241）和「命令来源不可见」缺口（OPE-114/223）补上——这两条是它自己标注的最高优先改进项。
    - **慎改的地方**：不要动 `permissions.py` 的 floor 顺序（self-protection 必须先于 mode/allowlist/auto-approve），不要把 `_mcp_floor` 降级，不要把 `requires_approval: false` 从「只豁免卡片」改回「豁免整条路径」——这三处都是刻意设计，改动会直接打开已知的攻击面。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | 未确认收录（`https://deepwiki.com/andrewyng/openworker` 返回 429 反爬挑战，无法判定） |
| Zread.ai | 未确认收录（`https://zread.ai/andrewyng/openworker` 返回 403/504，无法判定） |
| 关联论文 | 无（工程产品而非研究发表；官方 `docs/` 是唯一一手架构材料） |
| 在线 Demo | 有内嵌交互式产品演示（官网首页 5 个场景可点，含 Replay），非独立 playground；实际运行入口为本地桌面应用（download.openworker.com/mac、/windows） |
| 官方文档站 | `docs/`（harness 27 篇 + desktop 18 篇）+ `docs-site/` Astro 文档站 |
| npm 包 | `@openworkerai/harness-sdk`（Rust harness + TypeScript SDK） |

---

*分析基于 2026-12-11 的仓库快照（commit `0c3de6c0`）。Star 增长数据因 GitHub 关闭 stargazer 列举权限而采用第三方图表目视读数替代，存在 ±1K 量级误差，已在文中标注；其他量化指标均来自确定性采集脚本，无降级项。*
