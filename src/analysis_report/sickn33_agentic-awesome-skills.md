# GitHub推荐：5.3 万 star 的技能库：Claude 装越多越笨，装前先审计划

> GitHub: https://github.com/sickn33/agentic-awesome-skills

## 一句话总结

它把 3,882 个 Agent Skill 做成了一个「可审计的包管理器」：Agent 负责挑，Core 负责验、pin 版本、生成一份自证明的安装计划，人只比对一个 sha256 就完成审批——本质是给「装一堆 Markdown 给 AI 看」这件小事，装上了分布式系统的事务语义。

## 值得关注的理由

- **它踩中了一个反直觉的痛点**：SkillsBench 量化表明 skill shadowing 会让 agent 通过率最多下降 21 个百分点——**装得越多越笨**。这直接挑战了「skill 库越大越好」的朴素假设，也是全套 AAS Core 设计的起点。
- **它把「选择」当成一等公民来工程化**。市面上同类项目（VoltAgent、anthropics/skills、obra/superpowers）都停在「人已挑好的清单」，AAS 是唯一同时具备万级目录 + 机器可读索引 + 安装前计划预览的高规模玩家。
- **工程密度远高于内容型仓库的常态**。69 个核心 JS 文件（12,397 行）+ 156 个 Python 脚本（29,385 行）+ 17 条 workflow，全部 action 固定 SHA、含 CodeQL 与依赖审查；11 个月 3,945 个 commit、284 个 tag、100 个 Release——这是一套用软件工程流水线运营的内容仓库。

## 项目展示

![GitHub Trending 全球 #3（2026-12-20）](https://raw.githubusercontent.com/sickn33/agentic-awesome-skills/main/assets/trending-global-light.svg)

*AAS 在 2026-12-20 冲上 GitHub Trending 全球第 3，同时也是 Python 榜第 2、`skill-library` 话题第 1。*

![AAS Core plan 预览插画「Your skills. Ready to review.」](https://raw.githubusercontent.com/sickn33/agentic-awesome-skills/main/apps/web-app/public/illustrations/aas-core.png)

*AAS Core 的核心界面：不是「推荐安装」，而是给出一份可核对的计划。*

![Workbench SKILL.md 审查界面](https://raw.githubusercontent.com/sickn33/agentic-awesome-skills/main/apps/web-app/public/workflow-demo/poster.png)

*Workbench——一个没有文件系统权限的浏览器审查面，人在这里复核、勾选、比对。*

![AAS 霓虹 wordmark](https://raw.githubusercontent.com/sickn33/agentic-awesome-skills/main/apps/web-app/public/aas-wordmark-hero.png)

*项目品牌视觉。*

[AAS 产品介绍片 v3](https://raw.githubusercontent.com/sickn33/agentic-awesome-skills/main/apps/web-app/public/videos/aas-introduction-v3.mp4) — 产品介绍录屏

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/sickn33/agentic-awesome-skills |
| Star / Fork | 53,044 / 7,712 |
| 许可证 | MIT（代码）/ CC BY 4.0（原创内容），导入技能保留上游许可 |
| 代码行数 | 1,778,424（JSON 42.7%、Python 27.0%、JavaScript 15.6%）— 内容型仓库，真实规模单位是 3,882 个 skill、12,273 个 SKILL.md |
| 项目年龄 | 11.2 个月（2026-01-14 首次提交，2026-12-21 仍在提交） |
| 开发阶段 | 密集开发（近 30 天 382 commit，约 12.7 个/天） |
| 贡献模式 | 核心少数 + 社区（613 位贡献者，主作者 Nick 占 26.9%，Top 贡献者占比 44.7%） |
| 热度定位 | 大众热门（Trending 全球 #3、Python #2、`skill-library` 话题 #1） |
| 质量评级 | 代码[优秀] 文档[优秀] 测试[充分] |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

Nick（sickn33），意大利，独立开发者，账号年龄 2.2 年、49 个公开仓库、919 粉丝。bio 写的是「chaos is order yet undeciphered」，company 字段填的就是项目品牌本身——**没有大厂或机构背书，是典型的单项目独立开发者**。

但工程背景藏在代码里：仓库把**分布式系统的事务语义**（WAL、幂等、乐观并发、漂移检测、recovery plan）和**密码学可验证发布**（内容寻址缓存、SRI、canonical JSON、摘要链）搬进了「安装一批 Markdown 文件」这个看似平庸的场景。这不是一般 skill 库作者会有的工程直觉，更像做过基础设施或供应链安全的人。

此仓库在其 49 个公开仓库中投入权重排第 1（其余仓库 0–23 stars），是绝对的主线项目。

### 问题判断

作者看到的是一个别人没当回事的问题：**skill 生态的瓶颈在「选择」，不在「阅读」**。

他自己踩到了坑才形成这个判断。Issue #269 记录了整目录拷贝加全量 SKILL.md 注入后，agent 连一句「hi」都处理不了的上下文溢出事故。事后他产出了 `agent-overload-recovery` 和 `windows-truncation-recovery` 两份专门文档——**故障即需求发现**。

时机也讲得通：2025–2026 年 SKILL.md 格式成为事实标准，Claude Code / Cursor / Gemini CLI 等宿主规模化采用，但没有任何一个项目提供「装之前先看看会发生什么」的控制面。

### 解法哲学

**「Agent 组合，人控制」（L'agente compone. Tu controlli.）**。Core 的设计文档里写死了一句反直觉的声明：不 rank、不 recommend、不 promote、不 demote、不 exclude、不 abstain on skills。

作者**主动放弃**了做一个「AI 推荐器」的机会，理由是推荐质量无法客观验证，而结构有效性与目录身份一致性可以。这条约束被写进了数据模型层，等于从根上取消了「质量分作为门禁」的可能性。

第二条哲学是**元数据的可信度必须分级**。`buildOperationalCard()` 把 provenance 拆成两个字段：`author-declared`（运行时依赖、凭据、声明的风险）与 `catalog-verified`（可用性、bundle 清单），并明写 operational 字段「未经验证」。**「什么是被验证过的」被做成了数据结构的一部分，而不是文档里的一句话**——这是全项目最值得抄的一处设计。

第三条是**供应链保守主义**：npm 永久禁用，只走 GitHub Releases 加插件镜像，`prepack` 阶段强制 verify。

### 战略图景

AAS Core 是**基础设施而非产品终点**。README 的措辞很克制：Core 是产品，`aas-stack.json` 与 plan 才是持久工件。

商业模式是赞助 + 托管 catalog（aaskills.tech 加 ChatGPT 插件市场），但 **open-core 味很淡**：本地 Core 完全可用、代码 MIT、没有企业版、没有账号系统、没有遥测（明确声明默认不上传仓库画像、源文件、密钥或原始路径）。

不过有一个可观察的落差：npm 发布链路已断档——npm latest 还停在 18.8.0 / 2026-11-03，而 GitHub 已是 v22.9.0。这既印证了 npm 禁用策略，也说明分发纪律尚未完全贯彻。

## 核心价值提炼

### 创新之处

**1. Plan 信封的自证明校验（self-proving envelope）** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5

计划不是「一份 JSON」，而是「payload + canonical digest + 可重算性」的组合。`validatePlanEnvelope()` 不信任摘要，而是用合成 manifest **重新构建整个 payload** 再逐字节比对 canonicalJson（`tools/lib/aas-v1/stack/plan.js:299-346`）。同时 `stateCommit.nextDigest` 必须等于 `expectedNextStateDigest(installedState, operations, catalog.integrity)`——**计划执行后的世界状态是推导出来的，不是声明出来的**。

代价是每次校验都要重算（牺牲性能），换来的是「计划文件本身就是自证明的」，人只需比对一个 sha256。

**2. 浏览器端的手写重复键检测** — 新颖度 4/5 · 实用性 4/5 · 可迁移性 5/5

`apps/web-app/src/utils/workbenchReview.ts` 里的 `rejectDuplicateJsonProperties()` 用正则 tokenizer 扫 JSON 字符串，追踪每个 object scope 内已见的 key。原因是 `JSON.parse` 遵循 last-wins 会**静默丢弃**重复键——`{"a":1,"a":2}` 变成 `{"a":2}`。审查界面绝不能掩盖被覆盖的数据，所以必须自己查。配合 `FORBIDDEN_KEYS`（拦 `__proto__`/`prototype`/`constructor`）与深度上限 24 层，构成一套「粘贴即敌意输入」的输入面。

**3. 位打包的字段权重倒排索引** — 新颖度 4/5 · 实用性 4/5 · 可迁移性 4/5

`topic-index.js` 用 `position << 4 | fieldMask` 把「命中位置」和「命中在哪个字段」压进一个 float，高 4 bit 再累加非元数据区重复次数标记 `repeated`；`compactKey(first, second, joined) = first * 2^20 + second + joined * 2^40` 把「词 + 相邻词 + 是否跨标点拼接」编码进一个 key。稀疏 hash 用 Uint32Array 存槽位、Float64Array 存键，每文档一行 dense posting 做二分查找。中文按 2–4 字 span 索引并复用短词 ID。

意义不只是快——它给出「命中了 metadata 还是 headings 还是 body」的可解释信号，这对 agent 检索是刚需。

**4. 「作者声明」与「目录验证」的类型级分离** — 新颖度 3/5 · 实用性 5/5 · 可迁移性 5/5

任何聚合第三方内容并要给出可信度分级的产品（插件市场、模板市场、skill 商店）都能直接抄这个模型。

**5. 证据摘要排除运行时观测** — 新颖度 3/5 · 实用性 3/5 · 可迁移性 4/5

`runtimeObservations.digestScope: 'excluded-from-evidence-digest'`——把不确定的运行时数据显式排除在证据摘要之外，但仍保留在证据文件里，避免了「同一次选择两次导出摘要不同」的不可复现问题。这是划定审计日志确定性边界的通用手法。

**6. 「Agent 拥有选择权，Core 只做校验」的显式非目标** — 新颖度 4/5 · 实用性 4/5 · 可迁移性 中

设计文档规定「缺失、不完整、被人工复核过的元数据绝不能让某条 canonical skill 变得不可搜索或不可选」。这在数据模型层就取消了「质量分」作为门禁的可能性——**把判断还给模型，把校验留给确定性代码**，是 agent 中间件设计的通用范式。

### 可复用的模式与技巧

1. **Canonical JSON + 内容寻址摘要** — 所有跨进程传递的结构化工件（manifest / plan / evidence / journal record / lock record）统一递归键排序后取 sha256，保证 digest 可跨语言复算。适用：签名、幂等键、缓存键、审计链。
2. **Operation 不变式模型** — 每个操作 kind 声明自己的前置/后置条件（digest 组合 + `backupRequired` 标志），执行序由 kind 决定而非调用方决定（`removeManaged:0 → replaceManaged:1 → install:2`）。适用：批量文件变更、包管理、配置同步。
3. **先预览后落地的双阶段** — `plan`（只读，产出不可变工件）→ `approve --digest` → `apply`（消费已绑定的 plan，绝不重算）。适用：任何需要人审批的自动化。
4. **链式哈希 WAL + torn-tail 修复** — 每条记录含 `previousRecordDigest`，启动时检测并截断撕裂尾部。适用：本地事务日志、离线任务队列、审计日志。
5. **内存 inventory + 漂移检测 + 原子目录替换** — `mkdtemp` staging → `os.replace(dest, backup)` → `os.replace(staging, dest)` → 异常回滚 → finally 清 staging。内容没变就零 IO。适用：多格式导出、monorepo 内部包、文档站点多语言镜像。
6. **零告警预算 + 漂移基线** — `tools/config/validation-budget.json` 写死 `{"maxWarnings": 0}`，CI 直接比对。适用：大规模内容仓库的 lint 债务管理。
7. **可比对的一致性清单** — 输出里固定带一个 `checks: [{id, label, status}]` 数组，让人一眼看到哪里对不上。适用：多工件审批界面、迁移报告。
8. **显式实验性开关** — `stack apply` 需要 `--experimental-apply`，`recover` 需要 `--experimental-recovery`，公开支持面止于 plan。适用：未完成但需要提前暴露的能力。

### 关键设计决策

**决策 1：三种 operation kind 各自携带严格的不变式**

- 问题：「装一堆 skill」本质是批量文件写，破坏性覆盖是主要事故源
- 方案：`install` 强制 `expectedTreeDigest === null && backupRequired === false`（不可预期替换）；`replaceManaged` 强制三个 digest 非空且 `backupRequired === true`（必须备份）；`removeManaged` 强制 source/result digest 为 null。事务 runtime 用 `O_CREAT | O_EXCL | O_NOFOLLOW` 的锁文件 + `fsync` 目录项 + 链式哈希 WAL
- Trade-off：牺牲「一键全量安装」的便利，换来 apply/recover 有确定语义；代价是 `apply`/`recover` 至今仍是 experimental（需显式 flag）
- 可迁移性：**高**——这套模型对任何「多条目批量变更」场景通用

**决策 2：目录身份与运行时身份分离，且两者都要 pin**

- 问题：用户说「装 fastapi 那套」时，指的是哪个 catalog 版本的哪套文件
- 方案：manifest 里 `catalog: {package, version, integrity}` 与 `runtime: {package, version, integrity, closureDigest}` 分离；缓存按 `runtimes/<pkg-version>/<fs-safe-integrity-key>/` 与 `catalogs/<pkg-version>/<catalog-digest>/` 分开内容寻址；plan 里 `catalogRelease` 带 `sourceCommit`（40 hex）+ `runtimeMajor` + `minimumRuntime`
- Trade-off：用户要维护「用哪个 release」的心智负担；换来 catalog 与 runtime 可独立升级，且 plan 在 release 层面可复现
- 可迁移性：**高**

**决策 3：证据（evidence）强制包含「compose → inspect」可追溯轨迹**

- 问题：「AI 选的这套 skill 合不合理」需要一个可事后审计的答案，而不是一个结果
- 方案：`evidence.js` 定义 10 维能力账本，每条 capability 必须挂项目文件引用（path + sha256，且文件必须在 project.files 里且摘要匹配）；`processTrace.calls` 必须包含一次成功的 `compose_stack`（manifestDigest 与 selectedSkillIds 三方一致）**及其之后**一次成功的 `inspect_stack`
- Trade-off：证据格式复杂（用户要自己算项目指纹和能力账本）；换来「选择过程」和「选择结果」同样可验证
- 可迁移性：**高**

**决策 4：托管面与本地面显式不对等**

- 问题：远程服务要能发现 skill，但不能泄漏未审核内容
- 方案：`apps/core-remote/worker.mjs` 建 `fullCatalog` 与 `reviewedCatalog` 两套，`skillIndex.lockSkillIds()` 保证私有查找不回落到未审核 ID；Durable Object `QuotaGuard` 用 SQL 账本做日/分钟/IP 三级窗口限流
- Trade-off：托管体验弱于本地（用户会感到「搜得到读不了」）；换来审查边界清晰
- 可迁移性：**中**

**决策 5：Quality gate 用「零告警预算」而非「有错误就失败」**

- 问题：3,884 份内容规模下一次性清零不现实，但也不能任其恶化
- 方案：`validation-budget.json` 强制 `maxWarnings: 0`；`audit-skills-strict-budget.json` 进一步要求 `description_truncated`、`missing_examples`、`skill_too_long` 三个 top finding code 也为 0，并记录 `lastReviewed` 与 rationale；`detect_drift.py` 用归一化 SHA-256 算内容漂移基线（排除 `date_added`/`author` 元数据噪声避免误报）
- Trade-off：治理成本高（每次改动要重算基线）；换来质量不退化
- 可迁移性：**高**

## 套利机会分析

- **信息差**: 不属于被低估——热度已被充分定价（Trending 全球 #3、5.3 万 star）。真正的 α 缺口在**治理与许可卫生**：外部评测指出 1,836 条索引无 license 字段、1,166 条不标上游仓库、风险标签纯属自我声明、SkillSpector 仅 advisory 不阻断合并；而本项目最近一次提交恰好是 `fix: restore 1,692 skill license declarations`——**问题真实存在，作者正在修，但修的速度追不上规模扩张**。
- **技术借鉴**: AAS Core 的三件事可直接抄进任何项目——① plan 信封自证明校验（生成-审批-执行流水线）；② 浏览器端粘贴审查 + 重复键检测（human-in-the-loop 审批界面）；③ 「作者声明 / 目录验证」双层 provenance（第三方内容聚合产品）。
- **生态位**: 填补了「skill 生态的包管理器 + 审计层」这个空位。类比 Rust 生态的 `Cargo.lock` + `cargo plan`——**但目前只有 lock 和 plan，没有 build**（apply/recover 仍是 experimental）。
- **趋势判断**: 增长仍在加速。fork 月度分布从 2026-09 低点 225 回升到 10 月 307、11 月 321、12 月 375，12-21 单日新增 6 个 fork。符合 agent 工具链从「写 prompt」转向「管资产」的必然趋势。相比竞品有后发优势——它是唯一同时具备规模 + 机器可读索引 + 计划预览的玩家。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | agentic-awesome-skills | VoltAgent/awesome-agent-skills | anthropics/skills | obra/superpowers | wshobson/agents |
|------|---------|--------|--------|--------|--------|
| Star 数 | 53,044 | 38,374 | 210,353 | 341,478 | 43,996 |
| 技能规模 | 3,882 条 / 12,273 个 SKILL.md | 数百条（策展克制） | 数十条（文档类） | 少量方法论 | 185 skills / 202 agents |
| 选择方式 | Agent 自主选择 + 机器可读索引 | 人已挑好的清单 | 第一方官方 | 单点深度打磨 | 生成器 + 目标适配 |
| 安装前预览 | ✅ 不可变 plan + sha256 自证明 | ❌ | ❌ | ❌ | ❌ |
| 版本锁定 | ✅ catalog / runtime 双 pin | ❌ | ❌ | ❌ | ❌ |
| 回滚/恢复 | ⚠️ WAL + recovery（experimental） | ❌ | ❌ | ❌ | ❌ |
| 跨宿主分发 | ✅ 66 个 bundle / 10+ 宿主 | ❌ | 部分 | ❌ | ✅ |
| 许可清晰度 | ⚠️ MIT+CC BY，约 426 条缺声明 | 较好 | ✅ Apache-2.0 | ✅ | ✅ |
| 质量评估 | ⚠️ 人工 review + 静态审计 | ✅ 人工策展 | ✅ 第一方 | ✅ | ✅ 有 evals |

### 差异化护城河

三层强弱分明：

- **技术护城河：中等** — 自研事务层、位打包索引、浏览器审查面都是真功夫，但都可被复刻。
- **生态护城河：强** — 3,882 条内容 + 613 位贡献者 + 5.3 万 star + 66 个发行 bundle，这是复刻不来的时间成本。
- **信任护城河：最弱** — 许可不全、risk 标签纯自我声明、SkillSpector 仅 advisory 不阻断合并、外部评测只给 3.4/5（ReviewRamble 措辞是「worth searching and not worth installing whole」）。**这是项目最大的短板，也是最容易出事的短板。**

### 竞争风险

- **最可能被 VoltAgent 吞掉**：如果对方加上 plan 预览机制，AAS 的技术差异化就只剩规模。反过来，AAS 的 66 镜像 + 多宿主分发是 VoltAgent 短期做不到的。
- **也可能被 Anthropic 官方生态收编**：anthropics/skills 一旦提供 plan/审计能力，AAS 的存在理由会被官方化——这是更长期也更危险的风险。
- **内部风险**：Issue #269 的上下文溢出是结构性的，目录再大一倍还会复现；Issue #332 暴露了生态边界（依赖闭源 Jetski/Cortex，重装无效）。

### 生态定位

**「skill 生态的包管理器 + 审计层」，而不是又一个 awesome-list**。

还有一个值得注意的外部佐证：[The Downsides of Agentic Skills](https://newsletter.jorgecastillo.dev/p/the-downside-of-agentic-skills) 用 SkillsBench 量化出 skill shadowing 会让通过率最多降 21 个百分点，并得出「大库失败在选择而非阅读」的结论——**这几乎逐字命中了 AAS Core 的核心叙事**。作者押注的方向有独立数据背书。

## 风险与不足

1. **许可与归属仍是硬伤**。外部评测统计 1,836 条索引无 license 字段、1,166 条不标上游仓库；仓库自评也有 LicenseRef-Treg 7 项、NOASSERTION 2 项、约 426 条无声明。虽然作者正在修（最近一次提交就恢复了 1,692 条声明），但**在这个问题彻底闭环前，把这个仓库当作「可安全商用分发的技能源」风险很高**。
2. **风险标签不可信**。`declaredRisk` 属于 `author-declared` 那一侧——由内容作者自己填、自己声明，没有独立审计。把它当安全信号用是误读。
3. **apply/recover 尚未解禁**。核心事务路径仍需 `--experimental-apply` / `--experimental-recovery` 显式 flag，公开支持面止于 plan。**能用 ≠ 可放心用**。
4. **上下文溢出问题会随规模加剧**。3,882 条已经让 agent 处理不了「hi」，目录再翻倍只会更糟。作者的答案是让用户少装，但**目录本身仍在增长**，剪刀差正在打开。
5. **命名空间污染只做了目录侧兜底**。`pptx` vs `pptx-official`、`gsd-` 前缀这类冲突，靠 `generate_index.py` 里的硬编码映射表解决——不是根治，上游一改就得跟。
6. **git 历史被镜像变更淹没**。约 80% 的提交量是把已有 skill 同步到 4 个发行渠道镜像，真实产能指标不是 commit 数而是 skill 净增数。作者为此专门写了 `consolidate_batch_pr.cjs`（18 个已审核 PR 合成 1 个）来降低贡献者门槛——**这既是工程智慧，也是治理债务的信号**。
7. **版本号语义漂移**。11 个月涨了 13 个主版本（v9 → v22），284 个 tag 中只有 100 个有正式 Release。**不能拿「v22」推断「22 次破坏性变更」**。
8. **npm 链路断档**。npm latest 停在 18.8.0（2026-11-03），GitHub 已 v22.9.0。可能是供应链保守主义的刻意选择，但目前看更像疏漏。
9. **巨型派生物入 git**。`skills_index.json` 3 MB、`CATALOG.md` 1.3 MB、`CHANGELOG.md` 798 KB 全部进版本库，克隆成本 4.3 万文件。

## 行动建议

- **如果你要用它**:
    - 首选 **21 个 `aasb-*` 策展 bundle**（每个 5–20 skill）而不是全量 3,882 条——策展 bundle 的价值密度显著高于社区导入的散装 skill，这也符合项目自己的路线图方向。
    - **务必用 `aas-stack.json` pin 住 catalog 与 runtime**，别直接拷目录。目录版本漂移是这类仓库的头号事故源。
    - **先跑 `plan` 看清会改哪些文件，再 `apply`**。这一步是整个项目存在的理由，不用等于白用。
    - **把 license 与 risk 标签当未验证信息处理**，逐条核对上游仓库再纳入团队分发。
    - 对比选型：如果你的场景只需要 20 个精选技能，VoltAgent 或 addyosmani/agent-skills 更省心；如果需要的是官方权威，anthropics/skills 无竞品。
- **如果你要学它**:
    - `tools/lib/aas-v1/stack/plan.js:299-346` — plan 信封自证明校验，**最值得抄的一段**
    - `tools/lib/aas-v1/transaction/runtime.js` — 事务 apply/recovery（1,388 行），锁文件 + fsync + 链式 WAL
    - `tools/lib/aas-v1/evidence.js` — 10 维审计式选择证据，「compose → inspect」轨迹强制
    - `apps/web-app/src/utils/workbenchReview.ts` — 浏览器端摘要校验与重复键检测
    - `tools/lib/aas-v1/topic-index.js` — 位打包倒排索引（想理解「可解释检索」怎么实现就读这个）
    - `tools/scripts/sync_editorial_bundles.py` — 66 镜像的原子同步与漂移检测
    - `apps/core-remote/worker.mjs` — 托管面与本地面的显式不对等
    - `docs/maintainers/aas-agent-first-control-plane-preview-profile.md` — 当前生效的产品边界契约
- **如果你要 fork 它**:
    - **补齐许可与 provenance**：把 `author-declared` 与 `catalog-verified` 的分离做成硬门禁（当前只是标注），并接上真正的许可证扫描器替代人工核对。
    - **让 SkillSpector 从 advisory 变成 blocking**——这是外部评测点名的核心漏洞。
    - **把 `apply`/`recover` 移出 experimental**，或至少补齐 e2e 测试与文档说明。
    - **引入命名空间治理的根治方案**：skill ID 用 `namespace/name` 全局唯一格式，从源头消除 `pptx` vs `pptx-official` 这类碰撞。
    - **给 plan 加一层 `plan diff`**：让人能直接看到「这次和上次装的不一样在哪」，而不是只能比对 sha256。
    - **把 `aasb-*` 策展 bundle 做成主线**——顺着作者自己的路线图走，比跟社区散装 skill 竞赛更有胜算。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | https://deepwiki.com/sickn33/agentic-awesome-skills （已收录，按 Core / Skill Library / Distribution 三层组织） |
| Zread.ai | 未确认收录（直连 403 反爬，无搜索命中） |
| 关联论文 | 无 arXiv 关联；仓库 `docs/research/` 为引用整理 |
| 在线 Demo | https://aaskills.tech/ 的 Workbench；仓库内置 `apps/web-app/public/core-demo/`、`workflow-demo/` 可交互 HTML demo + 3 个 mp4 |

---

### 外部深度视角

- [ReviewRamble 评测](https://www.reviewramble.com/github-repos/agentic-awesome-skills) — 3.4/5，「worth searching and not worth installing whole」。独立观点：1,836 条无 license、1,166 条不标上游仓库、风险标签纯自我声明、SkillSpector 仅 advisory 不阻断合并。
- [The Downsides of Agentic Skills](https://newsletter.jorgecastillo.dev/p/the-downside-of-agentic-skills) — 用 SkillsBench 量化 skill shadowing 使通过率最多降 21 个百分点，得出**大库失败在「选择」而非「阅读」**。这条独立数据恰好正面印证了 AAS Core 的核心设计取向。
