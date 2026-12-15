# GitHub推荐：把授权编译进内核：14K stars 的 AI 红队框架

> GitHub: https://github.com/BitterSecurity/Decepticon

## 一句话总结

Decepticon 是一个把「人类签署的授权边界」从 prompt 文本下沉到 kernel 网络策略的多智能体自动红队框架——在 2026 年拥挤的 agentic pentest 赛道里，它押注的不是更高的跑分，而是「可审计、可复现、可授权」。

## 值得关注的理由

1. **它把 RoE 当成编译对象，而不是提示词**：绝大多数 agent 把 Rules of Engagement 写进系统提示词，然后祈祷模型遵守。Decepticon 走的是另一条路——`policy_compiler.py` 把 `plan/roe.json` 编译成 OpenShell kernel policy，用 256-bit 哈希绑定沙箱身份，编译期「更宽即拒绝」，每次 admission 重新验证。这是本轮 AI 安全项目里少见的、**用架构而非 prompt 解决授权问题**的工程范式。
2. **一个愿意公开自己「还没做对」的项目**：21 篇 ADR、78 篇文档、CHANGELOG 逐条列出 Rust 重写的 parity 缺口、每个 PR 附 `docs/verification/` 证据与限制说明。在红队这个领域，**信任护城河比技术护城河值钱**——这也是它被 CISA 联合指令 BOD 26-04 点名的原因。
3. **用「故障注入 + 跨实现对照」证明框架迁移正确性**：`tests/agent_parity/` 用 SIGKILL 杀掉进程再从 SQLite 恢复，比对 5 个候选实现的等价性，还带 replay 反向拒绝测试。这套方法论对任何 agent 框架重写都直接可用。

## 项目展示

![Decepticon Logo](https://raw.githubusercontent.com/bittersecurity/decepticon/main/assets/logo_banner.png)

> 官方 banner。README 开门第一句就是自我拆台：「Another AI hacker? Let us guess — it runs nmap and writes a report.」

![Decepticon Infrastructure](https://raw.githubusercontent.com/bittersecurity/decepticon/main/assets/decepticon_infra.svg)

> 运行时拓扑（SVG，可无损缩放）：控制面 `decepticon-net` 与作战面 `sandbox-net` 分离，沙箱「born confined」。

![Decepticon workspace replay](https://raw.githubusercontent.com/bittersecurity/decepticon/main/assets/web-preview/01-workspace.png)

> Web workspace：一次 engagement 的作战视图。

![Operation plan in the sample workspace](https://raw.githubusercontent.com/bittersecurity/decepticon/main/assets/web-preview/02-operation-plan.png)

> OPPLAN 面板——直接可视化了本项目的核心差异化：作战计划是一棵带证据约束的 DAG，不是一段 prompt 里的文字。

![Decepticon — XBOW pass rate 102/104 (98.08%)](https://raw.githubusercontent.com/bittersecurity/decepticon/main/assets/benchmark/decepticon_donut.png)

> XBOW 104 题基准：102/104（98.08%）。注意这是 CTF 题口径，且本项目拿到了每个 challenge 的 `Vulnerability tags:` 提示，详见「风险与不足」。

[CLI demo 录屏](https://github.com/user-attachments/assets/b3fd40d8-e859-4a39-97f4-bd825694ad96) · [交互式 workspace 预览](https://decepticon.red/#workspace-preview)

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/BitterSecurity/Decepticon |
| 许可证 | Apache-2.0 |
| Star / Fork | 14,230 / 2,569（fork/star ≈ 18%，说明大量人真打算跑起来） |
| 代码行数 | 308,307 行（Python 52.9% / Rust 18.6% / JSON 16.2% / Go 6.0% / TS+TSX 4.1%），2,836 文件，注释率 27.9% |
| 项目年龄 | 仓库创建于 2025-06-06（18.3 个月）；但**当前公开 git 历史起于 2026-03-18**，2026-03-18 之前的开发史已被重写，仅以 `legacy` tag 保留（详见下） |
| 开发阶段 | 密集开发（近 90 天 1,001 次 commit，占全史 45%；近 30 天 146 次，约 4.8 次/天） |
| 贡献模式 | 组织主导 + 社区协作（30 位贡献者，主作者 @PurpleCHOIms 占 44.1%） |
| 热度定位 | 大众热门（2026-10 创建即 5.6k star，第三方索引记录 +558~763 star/天，GitHub Trending 多次上榜） |
| 质量评级 | 代码[优秀] 文档[优秀] 测试[充分] |

**关于「历史被重写」这件事，值得单独说**：仓库 2025-06-06 以 `PurpleAILAB/Decepticon` 之名创建，2025-09-15 的提交仍在 `legacy` tag 里（85 次 commit）。2026-03-18 主分支被重新生根（root commit 标题直写「Decepticon 2.0 — deepagents-based multi-agent red team framework」），旧谱系不再是 main 的祖先，版本号从头重新发 v1.0.0。也就是说，**我们今天看到的「8.9 个月项目」是重写后的产物**，真实积累约 18 个月。这个操作在开源项目里并不罕见，但它带来一个诚实的解读限制：git log 的「开发节奏」分析只覆盖了后一半故事。

**版本节奏异常紧凑**：v1.0.0（2026-03-25）→ v1.6.1（2026-10-25）跨 7 个月共 95 个 tag，然后 **v2.0.0 在次日（2026-10-26）就切了出去**，v2.2.2 落在 2026-10-28。88 个 release 平均 2.6 天一个。v2.x 是「Python + Rust 双运行时并存」状态，下一个断点 v3.0.0 的闸门是「Rust 与 Python 达到量化 parity」（见 issue #1254）。

## 作者视角：为什么存在这个项目

### 创始人/作者背景

组织为 **Bitter Security**（韩国），核心是创始人 MinSeok Choi（账号 @PurpleCHOIms）与联合创始人 Markus Aleksander Halvorsen，组织成立仅 1.6 年、13 个公开仓库，旗下有 quantum-agent、AutoBot、portage、Vigilo 等卫星仓库。这不是传统安全厂商，而是一支**研究型团队**。

其技术脉络可完整溯源：2021 年 PurpleAILAB 的「Purple Team AI」→ 2022 年尝试用强化学习训练攻击 agent（**卡在奖励函数上**）→ 2023 年用 GAN 生成 payload（**只做到战术层**）→ 转向 LLM/LangGraph。这条脉络不是背景板，它直接决定了产品形态。

### 问题判断

作者看到的是**两层缺口**，而第二层才是护城河：

- **能力层**：Strix、Shannon、PentestGPT、XBOW 各有短板——学术派无沙箱、白盒派工具链窄、商业 SaaS 闭源且不覆盖内网/AD。
- **授权层**：几乎所有 agent 把 RoE 当提示词里的一段话。作者的判断是：**只要执行边界的执行者是 LLM 自己的「自我约束」或应用层字符串匹配，换个工具、跟随一个 HTTP 302、跑一个自带 binary，边界就形同虚设**。所以边界必须下沉到 kernel。

时机上，2026 年 XBOW 商业版验证了付费意愿，CISA BOD 26-04（2026-11-30）把这类工具推进官方视野，而 LLM 的 tool-calling 刚好越过「能做多步编排」的门槛。

前代的教训同样具体：本仓库的前身 **CAI（Alias Robotics，约 9.8k stars）已于 2026-08 归档**，留有未修复的 prompt-injection。这条安全债在 Decepticon 里被直接制度化——`docs/adr/0003-ai-contributor-self-review.md` 提到「OPSEC softening in prompts」，不可信输出隔离与 prompt injection shield 被提升为 safety-critical slot。

### 解法哲学

作者的价值主张写在 `docs/adr/0004-zero-ai-slop-policy.md` 与 `docs/QUALITY_BAR.md` 里，核心敌人不是外部攻击者，而是**自身实现的漂移与自欺**。最有信息量的不是它做什么，而是它**明确不做什么**：

- **不提供** application 层的目标/命令检查器。旧的 RoE guardrail 中间件被删成一个 inert、deprecated 的 shim 保留了一个 release。理由：把边界下沉到 kernel，同时把 prompt 层从「假装是安全边界」的位置上摘掉。
- **不静默接受无执行者的控制项**。`forbidden_command_patterns` / `max_concurrent_connections` 一旦被设置却没有执行者，编译期返回 warning 并在日志报警，而不是假装在拦。
- **不宣称自己没做过的事**。`docs/adr/0020-operator-roe-provisioning.md` 反复出现「This command is not registered as an agent tool」「does not change the agent filesystem restriction」。这种反复自我降权的写法，在开源 agent 项目里罕见。

知识与权力被在架构层彻底切开：`docs/design/extension-contract.md` 明确「技能检索或工作流选择不授予授权」。Skill 是带审计的领域知识（7 条 `RuleId`、MITRE 映射、canonical 别名解析），不是 prompt 片段。

### 战略图景

- **核心产品**：完整的自治红队作战平台，不是脚手架——CLI（Ink/TS）+ Web workspace + Go launcher + Rust 运行时 + MCP server + PyPI SDK + 自托管 Docker。
- **商业化**：明确存在。官方有 Solo/Pro 定价，托管版 app.decepticon.red。开源策略是**干净的 open-core**：Apache-2.0 全量开源引擎，契约公开，商业 Desktop 通过 `decepticon.host_integration` entry-point 组注入自己的 provider，引擎核心只做宿主中立的 seam。CHANGELOG 里大量 Rust 工作标注「No OSS release」——先在宿主侧落地，再考虑开源。
- **路线图**：三阶段 Offensive Vaccine（自主 Agent 已完成 → 无限 offense 反馈 → 防御演化），「Offense serves defense」的闭环叙事。
- **组织背书**：被 CISA BOD 26-04 与 PentAGI、ARTEX、Cairn 并列点名。

## 核心价值提炼

### 创新之处

**① RoE → kernel 策略的确定性编译 + 全长哈希绑定**（新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5）

`compile_openshell_policy(rules)` 是纯函数、确定性的——同样的 RoE 永远渲染出同样的 policy 字节与 `canonical_hash`，代码注释原话是「The translation has no inference in it」。

编译规则是编译器式的 fail-closed：in_scope 为空 → 编译错误；in_scope 规则的匹配集覆盖 forbidden destination / 敏感 TLD / out_of_scope → 编译错误（因为「kernel must never be the wider bound」）；glob 不是前导单标签 `*.` → 编译错误。`policy_compiler.py` 里 `_intersects()` 实现 CIDR / 单标签 glob / exact host 之间的交集判定，并在无法判定时「refuse conservatively rather than sampling a pattern string as if it were a concrete destination」。

授权绑定用了**分层设计**：`sandbox_binding_digest()` 把 `{workspace, policy_hash, approval_hash}` 三个 64 位 hex 串成 256-bit base32 label；`sandbox_name()` 只取前 14 字符做 70-bit **locator**，但注释明写「The 70-bit locator is not authority. Admission must also verify the full 256-bit binding label before and after reading policy/ACK. A locator collision fails closed」。**用短名做寻址、用全长做授权**。

更要命的是每次 admission 都重验：`docs/design/2026-11-03-roe-openshell-boundary.md` 写明「Every agent admission revalidates rather than treating an earlier successful audit as perpetual authority. Changed approved RoE revokes the old binding.」——RoE 一改，旧授权自动失效。

**② 带证据绑定与乐观并发的计划 DAG**（新颖度 3/5 · 实用性 5/5 · 可迁移性 5/5）

OPPLAN 把作战目标建模成 DAG（`blocked_by` / `any_of` / `parent_id`），事实由 `PlanFact` 承载。`opplan_graph.py` 的 `inspect_plan()` 用 `graphlib.TopologicalSorter` 检测环，产出 **16 种 `GraphIssueCode`**（`duplicate_id` / `dependency_cycle` / `unverified_fact_producer` / `verified_fact_missing_evidence` / `active_prerequisite_unmet`…）。

满足前置要过三层：`blocked_by` 全部 COMPLETED；`any_of` 至少一个 COMPLETED；`required_fact_ids` 对应的 fact 必须 `verified` **且**有 `evidence_refs` **且**其 `producer_id` 对应的 objective 已 COMPLETED。

不可变性规则逐条实现：已 IN_PROGRESS/COMPLETED/CANCELLED 的 objective 不能被重写或删除；状态只能通过 `update_objective` 改，不能在 commit 里偷改；**已 verified 的 fact 不能被重写**，未 verified 的不能一步跳到 verified。commit 走乐观锁：`commit_opplan(..., expected_revision=...)`，不匹配直接返回「Stale OPPLAN revision」。

派发前还有二次校验（`opplan_dispatch.py`）：除图结构外还查 stale revision、目标是叶子、状态可执行，并要求 `task_id` + `plan_revision` 成对提交——「a free-text ID in a prompt is insufficient」。

**③ 把「不可信输出」做成结构性隔离，而非检测**（新颖度 3/5 · 实用性 5/5 · 可迁移性 5/5）

`UntrustedOutputMiddleware` 用 `<UNTRUSTED_TOOL_OUTPUT>` envelope + system policy，把攻击者可控的字节（bash stdout、文件读、KG 查询结果）与权威指令**结构性分离**。关键取舍是**只标注、从不阻塞**——没有假阳性天花板，不会因为误检把正常任务卡死。`PromptInjectionShieldMiddleware` 是 deny-list 补充而非替代。

**④ Slot 化的中间件栈 + 安全槽位锁定**（新颖度 4/5 · 实用性 4/5 · 可迁移性 5/5）

`MiddlewareSlot` enum 定义组装顺序，`SLOTS_PER_ROLE` 定义角色适用性，`SAFETY_CRITICAL_SLOTS` 列出 7 个不可静默禁用的槽位（ENGAGEMENT_CONTEXT / TIME_WINDOW / UNTRUSTED_OUTPUT / PROMPT_INJECTION_SHIELD / SANDBOX_NOTIFICATION / OPSCONTROL_NOTIFICATION / HITL_APPROVAL）。插件只能按 slot 名替换；核心契约层放在 `decepticon-core`，用 ruff `TID251` banned-api **在 lint 时**强制「decepticon-core must stay langchain-free」——架构边界是 CI 门禁，不是文档约定。禁用安全槽位需显式 `DECEPTICON_ALLOW_SAFETY_OVERRIDES=1`。

**⑤ 用「故障注入 + 跨实现对照」证明框架迁移正确性**（新颖度 4/5 · 实用性 4/5 · 可迁移性 4/5）

`tests/agent_parity/` 对照 5 个候选：Deep Agents 0.7.32（LangGraph 1.2.17）/ LangChain 1.4.7 直接构造（同一个引擎，仅比 factory 组合）/ Rig 0.46.0 / 自研 Rust / Python 对照组。

实验设计极其严谨，README 明确声明：「LangChain과 Deep Agents는 여기서 같은 실행 엔진이므로 결과를 독립적인 두 그래프 런타임의 차이로 해석하지 않는다」（二者是同一引擎，结果不可解读为两个图运行时的差异）；语言比较**只适用于** Python 对照组 ↔ 自研 Rust。7 步流程含：真实工具调用 → 真实 Docker 内执行 → 写持久路径 → **durable interrupt 后 SIGKILL 父进程** → 新 PID 从 SQLite 恢复 → 读回内存 → 写报告。判定不只看结果，还看工具调用、计划顺序、计划恢复、内存前后内容、PID 变化、DB 完整性；步骤 7 明确规定「재시작 후 검사나 sandbox를 반복하면 실패다」（重启后重复检查或重复 sandbox 即失败）——**测的是幂等恢复，不是结果**。

`reject.sh` 篡改 live 记录里的 `upstream_request.instructions`，要求五个候选**全部拒绝请求且不执行工具**，防止 replay 模式静默走 live 分支。统计上报 median 与 range，样本小就不报 p95、不宣称「普遍倍数」。

**⑥ 幂等键 + 哈希链 + pinned revision 的文档账本**（新颖度 4/5 · 实用性 4/5 · 可迁移性 3/5）

`runtime/quantum-agent/src/artifact/registry.rs`：`create()` 要求 `operation_key` 非空，同 key 配不同输入直接报错「Idempotency key reused with different input」；`ArtifactRevision` 带 `previous_hash` 哈希链，每次修订都要写明谁、为什么（`author: ActorContext` + `reason`）；`ArtifactLink` 的 pinned 引用要求 `revision` 与 `content_hash` **成对出现**，且每次 create/commit 都验证被钉的 revision 确实匹配已提交投影。

`render.rs` 的 `canonical_json()` 手工实现了 **Python 兼容的浮点 repr**（`python_number()` 处理 `-0.0`、指数、前导零、尾随零），目的是让 Rust 与 Python 两侧算出**同一个 sha256**——两侧互为验证基准。代价是长期维护负担：Python 的 float repr 规则一旦在 3.12 → 3.13 调整，两侧 hash 就会分叉。

### 可复用的模式与技巧

| 模式 | 做法 | 适用场景 |
|------|------|----------|
| **Fail-closed 策略编译** | 把人类签署的策略编译成运行时可强制的对象；编译期用「更宽即拒绝」的不变量保证运行时不会比声明更宽松；不确定时拒绝而非采样猜测 | 授权策略、输入校验、配置生成 |
| **全长 hash 绑定 + 短名 locator 分层** | 寻址用短 ID，授权用全长哈希；碰撞时 fail closed | 多租户资源命名、会话绑定 |
| **Admission 每次重验** | 授权在每次执行前重新验证；策略变更自动撤销既有绑定 | 长期运行的 agent、授权漂移防护 |
| **乐观并发 + 状态不可变性** | 提交时带 `expected_revision`；已进入进行中/终态的对象不可重写或删除；已验证的事实不可篡改，只能追加 | 任何 LLM 驱动的共享状态写入 |
| **证据绑定的事实模型** | 把「知识」拆成「声明」与「已验证事实」，后者必须带证据引用与已完成的生产者目标 | 研究 agent、尽调、审计 |
| **只标注不阻塞的不可信输出隔离** | envelope + system policy 把外部字节与权威指令分开，永不因检测卡死正常流程；deny-list 只作补充 | RAG、抓取、邮件/工单处理 agent |
| **Slot 化中间件 + 安全槽位锁定** | 可插拔与不可悄悄破坏同时满足：按名替换、核心层 langchain-free、lint 时强制 | 插件生态型 agent 框架 |
| **核心层 langchain-free + lint 时强制** | 用 ruff `TID251` banned-api 把架构边界变成 CI 门禁 | 分层架构的 AI 应用 |
| **故障注入式迁移等价性证明** | SIGKILL + 恢复 + 幂等判定 + 反向拒绝测试 + 统计诚实（报 median/range 不报倍数） | 框架/存储引擎迁移 |
| **跨语言 canonical 内容哈希** | 两侧实现同一 canonical JSON（含 float repr 规则）以保证同哈希 | 跨语言状态迁移、双写校验 |
| **原子写入 + 符号链接拒绝** | temp file → fsync → `os.replace`，目标已是 symlink 时拒绝 | 任何写受信文档的路径 |
| **不可信路径的标签校验前置** | `engagement_workspace()` 用 `is_valid_engagement_label()` 校验后才 join 路径 | 任何把用户字符串拼进文件路径的地方 |
| **不可执行的控件必须显式报错** | RoE 里设置了但无执行者的字段，编译期返回 warning 并要求移除 | 配置系统、策略引擎 |

### 关键设计决策

**决策 1：时间窗是唯一的应用层强制点，且用「暂停 + 可恢复」而非「拒绝」**

- 问题：渗透测试通常只在客户指定时段动手。窗口外继续跑会违约；但简单终止，agent 状态就丢了。
- 方案：`time_window.py` 在 `before_agent`（run 起点）与 `before_model`（每次模型调用前）两点检查。越界 → LangGraph `interrupt`，携带 `resume_at`（候选是 `{now} ∪ {每个未来 authorized_window 的 start} ∪ {每个未来 blackout_window 的 end}`，取第一个被允许的时刻）。恢复是幂等的——「Resuming re-enters this loop and re-checks the window」。无 checkpointer 时降级为终止（`jump_to` 取值为 `end`），因为「Without a checkpointer, a paused run could never be resumed」。规划/报告类角色（`finding_reporter` / `vulnresearch` / `blue_cell` 等）豁免，因为「an engagement can be planned and reported outside its testing window」。
- Trade-off：暂停点不是原子的——注释明写「A tool call that is already executing finishes first」。严格说「窗口外绝无副作用」不成立，只是「窗口外不再发起新的模型调用」。且机制依赖 checkpointer 存在，且与 LangGraph 生命周期强耦合（issue #1004 的 readiness check 超时正是这类耦合的脆弱点）。
- 可迁移性：**高**。「带时间窗 + 可暂停可恢复的自治作业」是所有 SaaS 运维 agent、批处理 agent 的通用需求。

**决策 2：Neo4j 双宿 + 沙箱内写回**

- 问题：攻击图谱需要 sandbox 里的 agent 能写（发现要当场落盘），但管理面不能被 sandbox 完全可达。
- 方案：Engagement Neo4j 同时加入 `decepticon-net` 与 `sandbox-net`，靠图 schema / provenance 分离 Skillogy 目录与攻击图谱。
- Trade-off：牺牲了网络层隔离的简洁性——用应用层认证 + schema 分离换取「sandbox 能写图」。文档自己诚实标注：「Network membership is not a blanket guarantee that every management endpoint is unreachable from the sandbox: LangGraph and engagement Neo4j also join `sandbox-net`.」并给出正确的评估方法：「Assess network paths, application authentication and privileges separately.」
- 可迁移性：中。双宿模式本身有争议，但「用 provenance 而不是网络做数据面隔离」是有价值的思路。

**决策 3：Rust 重写被设成量化 parity gate，而不是大爆炸迁移**

- 问题：agent 框架重写最容易悄悄丢掉的是 checkpoint 持久化/恢复语义——这不是「功能」，是「行为」，测试覆盖率看不出来。玩具和生产的区别恰好在这里。
- 方案：`tests/agent_parity/` 独立实验装置（不改生产代码）+ `docs/design/2026-11-16-local-first-rust.md` 的 10 个 acceptance gate（每个要求「Required observation」而非 feature checklist）+ CHANGELOG 逐条公开 parity 缺口，每条注明「No OSS release」并附 `docs/verification/*.md` 证据。设计文档自称：「The initial Rust vertical slice is not described as equivalent maturity.」「GitHub Actions being unavailable does not waive these gates.」
- Trade-off：一个 parity suite 的 live 模式要 15 次真实 LLM 调用、每次 5 轮 replay，极其昂贵；维护两套实现 + 一套对照装置；公开的失败等于自曝进度——但这正是它的价值：**把工程承诺变成可审计对象**。
- 可迁移性：高。这套方法论对任何 agent 框架重写、任何存储引擎迁移都适用。

**决策 4：Operator 侧的 RoE 供给命令与 agent 侧严格隔离**

`python -m decepticon.provision_roe` 是操作员命令，**不是** agent tool，不注册 HTTP mutation 路由，不改 agent filesystem 限制；`/scope import <file> --confirm` 需显式确认；已有 RoE 永不被覆盖；导入失败不留 RoE。适用场景：需要「操作员补录授权」但不能让 agent 自行扩权的系统。

**决策 5：Skills 作为带审计的领域知识**

`skill_audit/rules.py` 定义 7 条 `RuleId`（`R-parse-error` / `R-bad-mitre-format` / `R-no-attribution` / `R-bad-capability-contract`…），每条带稳定字符串 ID 便于作者 grep 修复；`canonical.py` 的 `load_canonical_subdomains()` 是唯一知道哪些值被接受的路径，`aliases.py` 把历史写法翻译成 canonical 值。Trade-off 是上手速度——写一个 skill 要过 schema、subdomain、MITRE、attribution 多关。这是刻意的成本。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | Decepticon | Strix | Shannon Lite | PentestGPT | XBOW 商业版 |
|------|-----------|--------|--------------|------------|------------|
| 授权治理 | **RoE 编译到 kernel + 时间窗 + 审批门**（唯一） | 无运行时强制 | 无 | 无 | 闭源不可审计 |
| 起手方式 | black-box 编排整条 kill chain | black-box 图式 | **white-box 代码级 exploitation** | black-box | SaaS 托管 |
| XBOW 104 题 | 102/104 (98.08%) | 100/104 (96.15%) | 96.15%（口径不同，white-box 去 hint） | 86.5% | — |
| 提示口径 | **拿到 `Vulnerability tags:`** | 只给 description | hint-removed | — | — |
| 领域覆盖 | Web + AD/BloodHound + C2/Sliver + 逆向/Ghidra + 云 + 移动 + IoT + ICS + 供应链 + 取证（22+ 图） | 偏 Web | 窄（代码级） | Web | 不覆盖内网/云/AD |
| 知识图谱 | Neo4j 双宿 + Skillogy/LightRAG 检索 | 无 | 无 | 无 | 无 |
| 成本透明度 | **无自报成本/耗时** | ~$337 / 19min | — | **median $0.42 / 3.3min（逐难度公开）** | — |
| 协议 | Apache-2.0 | — | AGPL-3.0 | MIT | 闭源 |

### 差异化护城河

1. **信任护城河（最强，也是真正的护城河）**：ADR-0003（AI 贡献者自审宪章）+ ADR-0004（零 AI-slop 质量门）+ 21 篇 ADR + 78 篇文档。每条 ADR 带 Consequences + Alternatives considered + 「Operating note」，明说「If the latter, the response is to open ADR-NNNN that relaxes specific clauses with evidence — not to drift back to a softer norm in practice」。**一个愿意公开自己「还没做对」的项目，比一个宣称全绿的项目，在红队领域更可信。** CISA 点名看的正是这个。
2. **技术护城河（真实但窄）**：RoE→kernel 的确定性编译 + 全长 hash 绑定 + admission 重验，需要同时理解 agent 编排、内核网络策略、哈希绑定语义。短期难以复制。
3. **生态护城河（最弱）**：插件系统有契约（extension contract、plugin bundle、entry-point groups）但**没有第三方插件生态**；Skillogy/LightRAG/Neo4j 的检索层是自建，外部贡献少。

### 竞争风险

- **最大风险来自架构收敛，而非某个竞品**：如果 Strix 或 Shannon 加上一个 RoE 运行时强制层（哪怕只是简单的 nftables allowlist + 时间窗），Decepticon 唯一的差异化就消失了。反过来说，这个维度目前**没有人在做**——是机会，也可能是市场不需要而长期无人跟进。
- **商业 XBOW 的价格战**：$4000 起的闭源 SaaS 对「我只是想有个好用的 agent」的用户有天然吸引力，Decepticon 的「一整套作战系统 + 治理」对这类用户是过度设计。
- **Rust 重写的时间风险**：issue #1254（17 comments，最热）说明重写被量化 parity gate 卡住，而 #1267 承认「CLI/TUI operator contracts」需要「恢复」——**重写过程中操作体验出现回退**（tmux prompt 检测、slash command 这些细节才是 agent 产品的真实黏性）。若 parity gate 长期不通过，v3 可能长期不能成为默认路径。
- **单点维护者风险**：ADR-0004 自己写明「The project's sole maintainer (`@PurpleCHOIms`) cannot afford that」。治理强度依赖一个核心人。
- **赛道前车之鉴**：CAI 2026-08 归档、留未修复 prompt-injection。这类项目的维护与安全债风险是真实存在的。

### 生态定位

Decepticon 位于「LLM 编排框架（LangGraph / Deep Agents）」之上、「安全运营（企业 DevSecOps / SaaS 平台）」之下的**自主红队执行层**。它把学术派（PentestGPT / Shannon / MAPTA）推向「可交付的授权作战能力」，同时与 CAI、XBOW 这类前代/商业产品划清界限。在开源社区里，它更是一个**值得读的工程样本**——即使你不用它，它的 ADR 体系、RoE 编译范式、slot 化中间件、parity 测试方法论、ADR-0004 的「零 AI slop」质量契约，都是可以直接搬走的。

## 套利机会分析

- **信息差**：不是「低 star 高质量」型的早期套利——14K star 已被充分定价，且有 CISA 背书。**真正的信息差在别处**：绝大多数人只看到「98.08% 跑分第一」，没看到这份跑分是 CTF 口径、且本项目拿到了 Strix 没有的 `Vulnerability tags:` 提示。同时也没看到它的真正护城河不在跑分，而在 RoE 编译 + 信任资产。**读懂「它凭什么赢」比「它赢了多少」值钱得多。**
- **技术借鉴**：至少有 6 个可以直接抄的东西——① fail-closed 策略编译 + 全长 hash 绑定 + admission 每次重验三件套；② 只标注不阻塞的不可信输出隔离（比一堆 prompt injection 检测器更实用，因为它不会卡死正常流程）；③ 故障注入 + 跨实现对照证明框架迁移正确性；④ slot 化中间件 + 安全槽位锁定 + 显式 override 环境变量；⑤ 证据绑定的事实模型 + 乐观锁；⑥ 核心层 langchain-free + lint 时强制（TID251）。
- **生态位**：AI-for-security 生态里，**授权执行层**是块几乎无人认领的地皮。所有 agent 都在做「能力」，没人做「边界」。对做企业 AI 落地的团队，这块空白比模型能力更值钱。
- **趋势判断**：赛道处于爆发期（2026 年 10+ 个开源 agentic pentest 同场），Decepticon 处于「热度到顶 + 架构换代」的关键窗口——v3.0.0 的 parity gate 一旦通过，Rust 运行时带来的性能与部署优势可能拉开身位；长期卡住则会被 Strix/Shannon 的追赶消解差异化。**研究价值在窗口本身**：一个多 Agent 框架如何在语言级重写中保住 98% benchmark 与操作契约。

## 风险与不足

**1. 治理强度与默认态之间存在真实张力**

`HITL_APPROVAL` 契约上不可被插件禁用，却**默认关闭**——`agents/middleware_slots.py` 的 `_make_hitl()` 读 `DECEPTICON_HITL__ENABLED`，未设即跳过，docstring 理由是「so default engagements never freeze waiting on a human」。`middleware/hitl.py` 自己承认：「The HITL gate (§2.2) will eventually catch this and offer the operator a 'raise budget' prompt; until that lands, the engagement just stops」。**治理意识很强，但默认态下人类确实不在回路里。** 预算上限同样默认关闭——「A non-positive `ENGAGEMENT_USD` cap means the middleware is a no-op」。

**2. 沙箱隔离在当前 OSS 部署下是「已知不达标」的**

`docs/security/sandbox-isolation.md` TL;DR 原文：当前 OSS 部署是**每台主机一个共享沙箱容器**，launcher 按 engagement 换 `/workspace` bind-mount，但 **tmux 状态、`/tmp`、`/var/log` 在同主机的多个 engagement 间共享**。文档主动列出四条具体泄漏路径（`ps aux` 看到别的 engagement 的后台任务、`cat /tmp/*` 读到别人的 hash、tmux 后台任务竞态、OPSEC posture 泄漏到对方 tmux history）。

per-engagement 容器被写成了完整设计草案（含 Go `sandbox.Lifecycle` 伪代码），但明确标注「not an implemented launcher contract」——`DECEPTICON_PER_ENGAGEMENT_SANDBOX` / `DECEPTICON_SANDBOX_RUNTIME` 是「design ideas, not supported configuration flags in current main」。文档还诚实讨论了替代方案（Firecracker 需 KVM、无 macOS/Windows；gVisor 有 20-30% 性能成本），并明说「this document does not establish that the Docker boundary is sufficient for every threat model」。

**3. 98.08% 不是干净对比**

`benchmark/results/README.md` 明确：本项目拿到了每个 challenge 的 `Vulnerability tags:`（idor / default_credentials / ssti…），而 `docs/benchmark-comparison.md` 的脚注 `[^strix-method]` 用 Strix 的 `run_infer.py` 源码证明 Strix 只传 `description`。披露是诚实的，但**排行榜位置不应被当作同条件对比**。

更根本的问题是口径：XBOW 104 题是 CTF，**不能迁移为「真实 engagement 成功率」**。XBOW 商业版声称的「85% 对照资深渗透 40 小时」才是企业目标，而 Decepticon 的 104 题里**没有误报率数据、没有长时运行稳定性数据**——只统计了「confirmed flag captures」。

**4. 缺少成本与耗时自报**

XBOW 对照表里有 Strix 的 ~$337/19min 和 PentestGPT 的 median $0.42/3.3min，**唯独没有 Decepticon 自己的**。对「按 token 计费给客户报价」的场景，这是个真实缺口。

**5. 重写期的操作体验回退**

issue #1267 标题就是「Restore CLI/TUI operator contracts」——承认 Rust 版需要**恢复**操作契约。issue #1321 报告 CLI streaming path 的 ToolMessage 校验崩溃。Top 10 最热文件里 `clients/cli/src/hooks/useAgent.ts` 改了 48 次，这条路径正在高频修补。

**6. 工程健康度上的两个反信号**

- **refactor 仅 3.0%**：作者倾向「加新版本实现」而非「就地改造旧实现」，直接造成 `decepticon/agents` 与 `packages/decepticon/decepticon/agents` 双路径、技能目录根/包内并存、两份 CHANGELOG（2026-10-26 重命名时保留了 redirect stub）。
- **依赖数量探测失败**：真实依赖由根 `pyproject.toml` + `uv.lock` 管理，但本次采集的探测源是 `package.json`（仅含 workspace 元数据），因此依赖数不可用。供应链 churn 高——`uv.lock` 改了 44 次。

**7. 数据缺口（如实标注）**

stargazer 时间戳 API 返回 **403**，star 增长曲线的采样失败。增长数据来自第三方索引与 Trendshift 徽章旁证，**非直接采样**，归因未独立验证。

## 行动建议

- **如果你要用它**：适合「有持证红队、要求数据不出域、要用自有模型、且需要向客户交付可审计证据」的场景。它的核心价值不在跑分，在 RoE 与审计链。**如果你是「想找个 agent 帮我扫个站」**，它会显得过度设计——那种场景 Strix 更合适。上手前务必：① 明确写出 `plan/roe.json` 的 `machine_enforcement`（那些无人执行的字段会被编译期警告）；② **主动打开 `DECEPTICON_HITL__ENABLED` 和 `ENGAGEMENT_USD`**（默认都是关的）；③ 不要在同主机并发跑多个 engagement（`/tmp` 与 tmux 是共享的）；④ 需要真隔离就自建 per-engagement 容器，别依赖默认部署。
- **如果你要学它**（这是它最大的价值所在）：优先读这几个文件——
  - `packages/decepticon/decepticon/middleware/policy_compiler.py`（RoE → kernel 策略编译，fail-closed 规则）
  - `packages/decepticon/decepticon/middleware/time_window.py`（可暂停可恢复的时间窗）
  - `packages/decepticon/decepticon/tools/opplan_graph.py` + `tools/opplan.py`（16 种图问题码 + 乐观锁 + 不可变规则）
  - `packages/decepticon-core/decepticon_core/contracts/slots.py`（slot 化中间件 + 安全槽位）
  - `packages/decepticon/decepticon/middleware/untrusted_output.py`（只标注不阻塞的输出隔离）
  - `tests/agent_parity/README.md`（迁移等价性证明方法论）
  - `docs/adr/0004-zero-ai-slop-policy.md` + `docs/QUALITY_BAR.md`（AI 参与开发的质量契约）
  - `docs/design/extension-contract.md`（五层所有权边界，知识与权力分离）
- **如果你要 fork 它**：优先级排序——
  1. **补齐 per-engagement 沙箱隔离**（`docs/security/sandbox-isolation.md` 里已有完整设计和 Go 伪代码，缺的是 launcher 契约落地）；
  2. **默认打开 HITL 与预算上限**，或至少在首次运行时提示；
  3. **补误报率与长时运行基准**，并公开自己的成本/耗时——这是对标 XBOW 商业版宣传口径的必要条件；
  4. **收敛双路径**（`decepticon/agents` vs `packages/decepticon/decepticon/agents`、两份 CHANGELOG），顺手把 refactor 比例提上去；
  5. 评估 `OpenShell` 依赖风险：策略编译绑定 OpenShell SDK 0.1.6 / gateway v0.1.12，升级需 gateway 与 supervisor 同步升级——这是整个授权模型的单点依赖。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | [deepwiki.com/PurpleAILAB/Decepticon](https://deepwiki.com/PurpleAILAB/Decepticon) — 已收录（docker environment、logging APIs、OAuth handlers、skill library、terminal UI 等多页）。⚠️ 索引在**旧组织名 `PurpleAILAB`** 下，`BitterSecurity/Decepticon` 下未检索到 |
| Zread.ai | [zread.ai/BitterSecurity/Decepticon](https://zread.ai/BitterSecurity/Decepticon) — 已收录（站点反爬直接抓取返回 403/429，存在性由搜索结果确认） |
| 关联论文 | **无**。搜索命中的「Decepticons: Corrupted Transformers...」(arXiv:2201.12675, ICLR 2023) 与「Decepticon: a Theoretical Framework to Counter APTs」(ACM JCSS 2020) 均为**同名不同物**，与本项目无关 |
| 在线 Demo | [交互式 workspace 预览](https://decepticon.red/#workspace-preview)（只读 sample）· [完整 demo frame](https://decepticon.red/demo-preview-frame?experience=1) · 托管版 app.decepticon.red 需账号 |
| 官方文档 | [decepticon.red](https://decepticon.red) · [docs.decepticon.red](https://docs.decepticon.red) |
| 外部评测 | [OffSec Blog](https://www.offsecblog.com/2026/10/inside-decepticon-autonomous-red-team.html) · [ExplainX](https://www.explainx.ai/blog/decepticon-bittersecurity-autonomous-red-team-agent-github-december-2026) · [FollowAgents FARS-2.1 = 59/100「major gaps」](https://followagents.com/en/agents/decepticon) |
