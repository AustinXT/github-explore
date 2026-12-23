# GitHub推荐：先报价再花钱：Scenario 用 200 个 Skill 教 AI 做游戏美术

> GitHub: https://github.com/scenario-labs/skills

## 一句话总结
Scenario 把「用生成式 AI 做生产级创意内容」所需的隐性知识——模型选型、成本护栏、一致性阶梯，以及 Blender / Maya / ZBrush / Unreal / Unity / Godot / Roblox 的自动化脚本——拆成 200 多个可安装、可审计的 Agent Skill，配上 28 万行确定性脚本与近乎 1:1 的文档量，用软件工程的纪律把「写给 AI 读的知识」治成一份持续保持正确的资产。

## 值得关注的理由

1. **在通用 Skill 集合的红海里，Scenario 押了一个没人做的垂直格**。`anthropics/skills` 是 21 万星的格式规范，`sickn33/agentic-awesome-skills` 收了 3,913 个 skill，`ComposioHQ/awesome-claude-skills` 有 8.2 万星——但「创意生产 / 3D / DCC / 游戏引擎」这一格只有 Scenario 一家规模化玩家，4.3 个月做到 5,974 star、skills.sh 上累计 250.1K 次安装。

2. **「先报价再花钱」是所有生成式 Skill 里罕见地硬的一条护栏**。付费步骤必须走 `model_run(..., dry_run=true)` 先拿报价、`recommend` 估价与实际 `cuCost` 三级对账，且每个付费步骤都要求声明「无人值守时会发生什么」。同类的 spend-gate 类 skill 散落在各个小仓库里，Scenario 把它做成了横切全部 72 个云端 skill 的基础设施。

3. **把「写给 AI 读的知识」当软件工程来治，是本仓库最值得抄的部分**。文档 189,164 行 vs 脚本 172,513 行（≈1:1）；规则写在 `AGENTS.md`、证据写在 `docs/decisions.md`，每条规则都标注来源与实测数字；连 Blender retopo 的合格面数参考值都直接取自 Blender Studio 自家生产级资产（Rex head 3,890 faces / 99.9% quads）。这套「让知识不腐烂」的机制本身，比任何一个具体 skill 都更值得研究。

4. **「测试你的检查器」的思路罕见且硬核**：他们预埋带缺陷的测试资产，要求自己的门禁脚本**恰好报出那 4 条 error 且 0 warning**，修复后转全绿；每加一个新 skill，还跑「无 skill 对照组」实验来量化 skill 到底带来多少增益。这套净室应用测试（fresh agent、无对话历史）目前几乎没有同类仓库在做。

## 项目展示

![Scenario](https://raw.githubusercontent.com/scenario-labs/skills/main/resources/scenario-logo.png) — 官方 logo（仓库内唯一的品牌图片）

![Scenario 官网 Hero：从前视预演到成片](https://www.scenario.com/_next/image?url=%2Fhome%2Fhero-reel%2F26-previs-to-picture.webp&w=3840&q=75) — 官网 hero reel，对应仓库主张的「previs 到 picture」闭环

![Ubisoft 客户案例](https://www.scenario.com/_next/image?url=%2Fhome%2Fcase-studies%2Fubisoft.webp&w=3840&q=75) — 客户案例：Ubisoft

![Million Victories 客户案例](https://www.scenario.com/_next/image?url=%2Fhome%2Fcase-studies%2Fmillion-victories.webp&w=3840&q=75) — 客户案例：Million Victories

> **一个值得注意的展示短板**：本仓库 README 里几乎只有 logo 和 badges，**没有任何产品截图或 Demo GIF**——「200 多个 skill 到底长什么样、产出什么」在仓库内没有视觉证据。这也是第三方评测普遍要跑去 skills.sh 和官网取证的原因。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/scenario-labs/skills |
| Star / Fork | 5,974 / 551（fork 率 9.2%） |
| 代码行数 | 281,951（Python 65.4%、C# 12.5%、GDScript 6.1%、JavaScript 5.4%、TypeScript 4.1%） |
| 项目年龄 | 4.3 个月（2026-08-12 创建，最近推送 2026-12-22） |
| 开发阶段 | 密集开发（446 commits，近 30 天 69 次，近 90 天 310 次） |
| 贡献模式 | 商业团队主导（25 位 git 身份，主作者占 57.6%，组织型账号非独立开发者） |
| 热度定位 | 大众热门（4.3 个月 5,974★，skills.sh 累计安装 250.1K 次） |
| 质量评级 | 代码[优秀] 文档[卓越] 测试[优秀（有盲区）] |

补充事实：约 200 个 skill、25 个分组、89 个 skill 目录；288 个可执行脚本 / 172,513 行；943 个 Markdown / 189,164 行；运行时依赖 0（纯文本分发范式）；OpenSSF Scorecard 7.9（Maintained / Dangerous-Workflow / Token-Permissions / Pinned-Dependencies / License 全满分，Vulnerabilities 仅 2 分、8 个已知漏洞、无签名 release）。

## 作者视角：为什么存在这个项目

### 创始人/作者背景

Scenario 是一家做「生成式 AI 游戏与影视素材」的商业公司（800+ 模型、50+ 提供商、自训练品牌一致性、MCP Server、REST API），产品矩阵包括 Blender / Maya / Unity / Unreal / Godot / Photoshop / After Effects 的插件。组织下 `blender-plugin` 有 2,041 star，其余插件从 4 到 92 star 不等。

关键信号有两个。第一，**skills 仓库是该公司 star 榜首，且在组织最近活跃仓库中排名第 1**——这不是边角料项目，是官方开源侧翼的主线。第二，**skills 仓库与插件矩阵共用同一批核心成员**（joanbanbury / edemaistre / sara-scenario / antoine-scenario / michel-scenario 同时出现在两个仓库）——这说明它是把产品团队内部原本只存在于「资深美术的脑子里」和「内部 wiki」里的知识，转译成 Agent 可执行形式的产品化动作，而非顺手做的开源项目。

作者画像里最反常的一点：**一家商业 SaaS 反常地把几乎全部提示词知识 MIT 公开**。`AGENTS.md` 里有一条约 20 行的硬约束——「Public content only」：每个写进 skill 的事实必须能从公开面验证，否则就留在内部不发。

### 问题判断

作者真正的问题不是「写不出 skill」，而是**「写出来的 skill 里的事实在几个月后就会错」**。

Agent Skill 是一种极特殊的软件：它的「运行时」是 LLM，它的内容是自然语言指令，事实会随着模型 API、宿主软件版本、行业最佳实践一起漂移。一个三个月前正确的 model id、prompt cap 上限或 Blender modifier 用法，今天就是错的，而且**错得悄无声息**——agent 照着做，不报错，只是产出垃圾。

`docs/decisions.md` 里能看到这个焦虑的具体形状。他们不是写「一条规则」，而是写「一条规则 + 它凭什么这么写」：

- 字数预算不是拍脑袋定的 1,000 词 / 2,500 词硬上限，依据是 Claude Code 上下文压缩后重挂的 **25,000 token 共享池**（该池从最近调用的 skill 开始填，溢出的越早调用的 skill 会被整段丢弃）——并且顺手**反驳了外部流传的「5000 words」说法和 Anthropic 的「500 行」说法**；
- 不用 `search` 选模型，因为 `search` 返回 318 条无从下手的结果，改用 `recommend`；
- 一律用 `dry_run` 精确报价，因为 `recommend` 报 48.2 CU 而实际收 55 CU；
- 删掉 `--skill "*"` 全量安装，因为 agent 启动时会把所有 skill 描述塞进上下文——当时一个**从不打开 DCC 的用户要背 57 条 expert 描述**。

这些数字（318、48.2/55、57、64 个模型里 61 个 provider）不是修辞，是可追溯的实测证据。

### 解法哲学

**能力与判断分离 + 成本/质量可审计**。

作者极其明确地写下了「不做什么」：

- **不装全部**：宁可牺牲安装便利，也要控制进入上下文的描述总量；
- **skill 内不放安装命令**：市场扫描把「skill 内嵌 `npx skills add`」标记为可能从可变源加载代码，于是**把安装命令从 skill 里删掉、只留在 README**，并改写成 pinned 形式 `npx skills@1.7.4 add scenario-labs/skills#<commit>`（2026-10 容器验证）。理由写得很妙：一个 skill 无法声明它自己随哪个 commit 发布；
- **不重复 `scenario` 主 skill 已有的内容**，兄弟依赖用 byte-identical 的自然语言 + `skill_get` 表达；
- **不替 MCP 兜底**：原话是「A capability the MCP server does not expose is a gap to report, not one to bridge with an API call」——MCP 缺能力就让 agent 撞墙并上报，而不是偷偷用 API 绕过去；
- **生成走 MCP、验证走脚本**：脚本是确定性附属，SDK 不能成为「正文里教的路」。

Glossary 表把整个概念空间切得很细：skill ≠ workflow ≠ tool ≠ tool model ≠ member ≠ job ≠ asset ≠ plugin。这种「先把词定义清楚再动手」的做法，本身就是他们处理「知识会腐烂」的第一道防线。

### 战略意图

内容层/基础设施层，**genuinely open，不是 open-core**——MIT 覆盖全部 skill 文件，唯一的 Enterprise 加购点是 Quality Gate（企业未启用时 fail-closed 优雅降级为 `asset_analyze`）。

这不是善意的开源，而是**用 MIT 提示词库换分发与生态占位**：Scenario 云端负责算力和模型供给，Skill 层负责成为 agent 世界里的默认入口，让「生成素材」这件事的默认路径经过 Scenario 的 MCP。插件矩阵（`blender-plugin` 2,041★）与 skills 仓库构成闭环——插件提供能力，skills 教会 AI 怎么用。

从提交热度能看出资源投向的三条线：**(1) 可组合 skill 的可移植可审计发布**（issue #570）；**(2) 安装体验分组化**（issue #192 的 `--group`、#50 的 skills.sh packs，绕开上游 CLI 不支持 group flag 的限制 vercel-labs/skills#992）；**(3) DCC / 引擎覆盖扩张**（`skills/game-engines` 变更 1,412 次、`skills/dcc` 842 次，远超核心 `skills/scenario` 的 81 次）。

## 核心价值提炼

### 创新之处

按「新颖度 × 实用性 × 可迁移性」排序：

1. **上下文扇出预算（Context Fan-out Budget）** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5
   市面上谈 skill 长度基本只算「单个 SKILL.md 有多少字」，Scenario 算的是**一个 skill 触发后会连带加载多少**——自己引用的兄弟 skill、脚本、reference 文档，agent 启动时还有多少条描述常驻上下文。词数预算是「词预算而非行预算」，还要对照 25,000 token 重挂池换算。

   支撑机制写得很精确，值得原样引用其洞察：**Claude Code 的压缩后重挂（post-compaction re-attach）只保留每个被调用 skill 的前 5,000 token，取自一个 25,000 token 的共享池；池子从最近调用的 skill 开始填，溢出的越早调用的 skill 会被整段丢弃**。由此得出的结论是：决定预算的是**均值**（均值保护共享池），不是硬上限（硬上限只约束少数几个 skill）；而均值恰恰只能靠 fan-out 估算来守。

   **这是本仓库最该被直接抄走的一条**——它的推论是「一个 skill 引用多少兄弟 skill」比「一个 skill 自己多长」更要命，而绝大多数人只盯后者。

2. **净室应用测试（Clean-room Application Test）** — 新颖度 5/5 | 实用性 4/5 | 可迁移性 5/5
   验证一个 skill 是否真的教会了 AI，方法不是读它的文本，而是**用一个没有对话历史的 fresh agent 去跑真实任务**，对照现取的工具参考打分；失败即判定为 skill 文本缺陷而非模型问题，重跑时换新 agent；每加一个新 skill，还跑「无 skill 对照组」实验来量化增益。这把 skill 从「写完就交付的文档」变成了「需要做 A/B 的产品」。

3. **规则/证据分离的双文档体系** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5
   `AGENTS.md` 只说规则（30.6 KB skill 编写规范），`docs/decisions.md` 只说证据（决策史）。原文：「a settled question is reopened only with new evidence」。规约和论证分开写，意味着规则变更时能精确回答「凭什么」。

4. **三级成本护栏 + fail-closed 降级** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5
   `recommend` 估价 → `dry_run` 精确报价 → `jobs_wait`/`job_get` 拿实际 `cuCost` 对账；而质量闸门在 Enterprise 未启用时是 **fail-closed**（宁可不通过，也不静默放行），降级路径明确写成 `asset_analyze`。

5. **门禁的双向夹逼测试** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5
   预埋带缺陷的测试资产，要求自研检查脚本**恰好报出那 4 条 error 且 0 warning**（不能多报、不能少报），修复后全绿；glTF 往返 parts==5，碎片错误串精确到 `nearest 0.775 from the rest`。**把自研检查器当产品测**，这在本仓库的垂直同类里几乎没人做。

6. **交付门禁的自适应尺度 + 分级 profile** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 4/5
   不用固定包围盒尺寸判断交付可用性，而是用**包围盒对角线比例阈值**（eps=1e-4 / tol=2e-3 / gap=1e-2）配合 game / render / print 三档 profile——同一份资产在「能进引擎」和「能进印刷」下的合格标准本就不同。

7. **「可验证技能 vs 可安装技能」双轨分发** — 新颖度 3/5 | 实用性 4/5 | 可迁移性 4/5
   能被外部独立验证的 skill 与只能内部运行的 skill 走两条发布轨，避免把未验证能力打包给用户。

8. **agent 并行的机器资源治理** — 新颖度 3/5 | 实用性 5/5 | 可迁移性 4/5
   `godot_slot()` 用 flock 槽位池（GD_MAX=6）+ per-project sha1 独占锁；**锁随进程消失，所以不存在陈旧锁**（这是 flock 相对手写 lockfile 的真实优势）；同时扫描进程表，拒绝在用户正开着 GUI 编辑器时启动。

9. **元数据单一真源 + 生成物 + CI 漂移检测** — 新颖度 3/5 | 实用性 5/5 | 可迁移性 5/5
   `skills.sh.json` 是唯一真源，`marketplace.json` / `skills-manifest.json` / `.agents/skills` / `.claude/skills` / README 索引全是生成物；pre-commit 从**暂存区版本**重新生成，`check-readme.mjs` 做双向校验（含安装命令白名单和「N skills.」计数）。

10. **供应链卫生写进 Agent 指令** — 新颖度 3/5 | 实用性 5/5 | 可迁移性 5/5
    全 SHA 锁、`skills-lock.json` 带 computedHash、checkpoint SHA-256 + 原子 rename + **校验失败即删**、Python 依赖 `--require-hashes --only-binary=:all:`、二进制资源独立 SHA-256。Vercel 官方发布的 skills.sh 恶意 skill 安全公告里，**scenario-labs/skills 不在受影响名单**——这不是运气，是上面这些机制的产出。

### 可复用的模式与技巧

1. **规则/证据分离双文档** — 规约文档与决策史文档分开写，规则变更可溯源 — 适用场景：任何有「规则会过时」问题的知识库
2. **上下文扇出预算** — 不算单文档字数，算触发后的连带加载量 — 适用场景：任何需要控制 agent 上下文占用的项目
3. **付费前置三问** — 每次付费操作前必须回答：报价多少？无人值守会怎样？失败怎么退 — 适用场景：任何 agent 调用计费 API
4. **能力边界显式声明** — 明确写「MCP 没暴露的能力是缺口，不是让你绕过的口子」 — 适用场景：多工具编排的 agent 项目
5. **事实归属唯一仓库** — 每个事实只在一个地方维护，其他地方用自然语言引用 — 适用场景：多包/多仓库的文档体系
6. **净室对照实验** — 用无历史 agent + 无 skill 对照组量化增益 — 适用场景：任何 prompt/规则调优
7. **预埋缺陷夹逼测试** — 往测试资产里埋已知缺陷，要求检查器恰好报出指定条数 — 适用场景：自研 lint / 校验器
8. **自适应几何阈值** — 用比例与相对量纲代替绝对数值阈值 — 适用场景：跨尺度资产的自动化门禁
9. **原子下载 + 哈希 fail-closed** — `.part` 临时文件 + SHA-256 校验 + 原子 rename，校验失败立即删除 — 适用场景：任何从网络拉取可执行资源的场景
10. **槽位池 + 独占锁** — flock 槽位池限并发 + per-project 锁，锁随进程消亡 — 适用场景：agent 并行驱动桌面软件
11. **打包溯源 stamp** — 产物内嵌 build stamp + 占位符清单 + 来源清单三件套 — 适用场景：需要事后审计的交付物
12. **生成物 + `--check` 漂移检测 + 暂存区重生成** — 单一真源生成多目标分发物，CI 比对漂移 — 适用场景：多平台分发的元数据体系
13. **读取上限即硬约束** — 脚本自己限制读取量，而不是指望 agent 自觉 — 适用场景：处理大文件的 agent 脚本
14. **分级评审规范 + 生成副本** — `REVIEW.md` 定义分级（Critical/Important…）并由工具生成副本 — 适用场景：任何有人工评审环节的开源项目
15. **免费探测优先** — 先用免费手段判断（能否本地解析、能否离线验证），再考虑付费

### 关键设计决策

**决策 1：skill 长度按词预算 + 上下文扇出估算管，不按行数**
- 问题：skill 是给 LLM 读的文档，但 agent 上下文窗口是全局共享资源——单个 skill 便宜，200 个 skill 的描述加起来能吃掉整个窗口
- 方案：1,000 词目标 / 2,500 词硬上限，**且由 `pnpm style` 在 CI 里强制**（`AGENTS.md`：「Body: 1000 words is the target; the build fails past 2500」）；同时用上下文扇出估算（自己引用的兄弟 skill + 脚本 + reference + 常驻描述）对照 25,000 token 重挂池反推
- Trade-off：持续产生「事实分层」的摩擦——每个 skill 只能持有一部分事实，跨 skill 的知识必须显式引用
- 可迁移性：**高**。几乎所有做 agent 知识库的团队都能直接用

**决策 2：生成走 MCP、验证走脚本，SDK 不得成为正文教的路**
- 问题：agent 很容易绕过 MCP 直接调 SDK/API，既丢掉成本护栏也丢掉审计链路
- 方案：agent 的每一步必须走 MCP；Python 脚本只做确定性附属（几何测量、贴图打包、导出校验）；文档正文不教 SDK 路径
- Trade-off：MCP 未暴露的能力会让 agent 撞墙而不是绕过——牺牲「总能跑通」，换「永远可审计」
- 可迁移性：高。适用于任何需要「所有副作用都经过同一道闸」的 agent 系统

**决策 3：元数据单一真源 + 生成物 + CI 漂移检测**
- 问题：一个 skill 要登记到 10+ 处（manifest / lock / skills.sh / marketplace / README 索引 / 词典 / `.agents/skills` / `.claude/skills` / version / CHANGELOG），手工维护必然漂移
- 方案：`skills.sh.json` 为唯一真源，其余全部是生成物；pre-commit 从**暂存区版本**重新生成；`check-readme.mjs` 双向校验
- Trade-off：仓库里 Top 10 最常改的文件有 8 个是元数据/生成物，**膨胀速度被元数据登记拖住**；15 步 `pnpm validate` 流水线是为此付出的固定成本
- 可迁移性：**高**。任何多目标分发的项目都会遇到同一个问题

**决策 4：插件独占型 skill 迁回插件仓库（One home per plugin）**
- 问题：同一能力的知识散在两个仓库会立刻腐化
- 方案：`scenario-blender` 于 2026-12 迁出 skills 仓库，回到 `blender-plugin`；skills 仓库只保留跨工具的编排能力
- Trade-off：用户在 skills.sh 上少看到一些条目，但事实不重复
- 可迁移性：高

**决策 5：哈希锁 + `.part` 临时文件 + 原子 rename，校验失败即删**
- 问题：从可变源加载代码是 agent 生态的真实攻击面
- 方案：全 SHA 锁 + `skills-lock.json` computedHash + checkpoint SHA-256 + 二进制独立 SHA-256 + 原子 rename + 失败即删
- Trade-off：升级需要重新生成锁文件，多一道手续
- 可迁移性：**高**，几乎照抄即可

**决策 6：交付门禁用包围盒对角线比例 + 三档 profile**
- 问题：固定尺寸阈值对不同规格资产要么过松要么过死
- 方案：eps=1e-4 / tol=2e-3 / gap=1e-2 的相对阈值，配合 game / render / print 三档 profile
- Trade-off：阈值需要针对每个资产族调参
- 可迁移性：中（跨领域需重新标定）

**决策 7：门禁本身作为被测产品**
- 问题：自研校验器很容易「永远通过」或「永远误报」
- 方案：预埋缺陷 crate，要求**恰好报出那 4 条 error 且 0 warning**；修复后全绿；glTF 往返 parts==5；错误串精确到 `nearest 0.775 from the rest`
- Trade-off：需要人工构造缺陷资产，初始投入不小
- 可迁移性：**高**

**决策 8：净室应用测试 + 无 skill 对照组**
- 问题：skill 写完不等于 agent 学得会；而且没人知道 skill 到底贡献了多少
- 方案：fresh agent 无对话历史跑真实任务，对照现取的工具参考评分；失败判为 skill 文本缺陷；换新 agent 重跑；每个新 skill 额外做无 skill 对照组
- Trade-off：**验证成本高**，用穷举验证换质量的速度会被拖慢
- 可迁移性：高

**决策 9：规则与证据分离，写在两个文件里**
- 问题：规则和它的论证混在一起，改规则时容易连带删掉依据
- 方案：`AGENTS.md` 只放规则，`docs/decisions.md` 只放证据；「a settled question is reopened only with new evidence」
- Trade-off：两份文档需要同步维护
- 可迁移性：**高**

**决策 10：agent 并行驱动的资源治理（槽位池 + 独占锁 + 进程表扫描）**
- 问题：多个 agent 同时开 Blender/Godot 会互相踩资源，甚至在用户正编辑工程时启动
- 方案：flock 槽位池（GD_MAX=6）+ per-project sha1 独占锁；锁随进程消失故无陈旧锁；扫描进程表，用户开着 GUI 编辑器时拒绝运行
- Trade-off：单机并发上限写死，多机协同无解
- 可迁移性：中高（模式通用，参数需重调）

**决策 11：`.part` + rename 的原子写入模型贯穿所有缓存**
- 问题：agent 并发 + 进程崩溃会产生半截缓存文件
- 方案：写入临时文件 → 校验 → 原子 rename；失败即删
- Trade-off：多一次 IO
- 可迁移性：**高**

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | scenario-labs/skills | anthropics/skills | K-Dense-AI/scientific-agent-skills | sickn33/agentic-awesome-skills | wshobson/agents |
|------|---------------------|------------------|-----------------------------------|---------------------------|------------------|
| Stars | 5,974 | 210,954 | 61,401 | 54,225 | 44,046 |
| 定位 | 创意生产 / 3D / DCC / 游戏垂直 | 格式规范 + 文档技能参考实现 | 科学研究垂直（177 skill + 100+ 数据库） | 通用巨型集合（3,913+ skill） | 多工具适配层 + eval |
| 可执行实现 | 288 脚本 / 172K 行 | 少量脚本 | 声称可运行 | 有 CLI / MCP 基建 | 生成器 + evals |
| 成本护栏 | 三级（recommend/dry_run/cuCost） | 无 | 无 | 无 | 无 |
| 质量闸门 | 有（fail-closed 降级） | 无 | 声称已验证 | 无 | eval 有但非内容质量 |
| 外部可核验性 | 高（规则带实测证据） | 中（自述仅供教学） | 低（验证声明难外核） | 低 | 中 |
| 账号依赖 | 仅 72 个云端 skill 需要 | 无 | 无 | 无 | 无 |
| 广度 | 约 200 skill | 少 | 177（但极窄领域） | 3,913（压倒性） | 广（跨工具非跨领域） |

### 差异化护城河

**护城河分三层，强度递减但都很实：**

1. **Expert tools 层（113 个 skill / 9 个家族，Blender / Maya / ZBrush / 3ds Max / Unreal / Unity / Godot / Roblox / After Effects）**——这是**最硬也最被低估的一层**。它不依赖 Scenario 账号、不消耗额度、纯本地跑，而且几乎没人做同样的事。250.1K 安装量几乎全部由走云端的 `scenario-*` 层贡献，这层 skill 的真实价值被安装数严重低估了。
2. **成本与质量的语义层**——把「先报价再花钱」「pass/warn/fail + 0–100 分 + 维度级 reasons/suggestions」做成横切全部 skill 的基础设施。竞品给的是「技能说明书」，这里给的是**带护栏的生产流水线**。
3. **可核验的基建**——自研评审分级规范、净室应用测试、OpenSSF Scorecard 7.9、全 SHA 锁、预埋缺陷夹逼测试。

### 竞争风险

**最可能的替代路径有三条，风险都不小：**

1. **通用清单型 skill 的注意力分流**。8.2 万星的 `ComposioHQ/awesome-claude-skills` 零实现却握着分发入口，用户「先搜 awesome list」的肌肉记忆很难改。本仓库 20 个 watcher 对 5,974 star 的比例（0.3%）说明绝大多数人是「装完就走」，不会沉淀成社区。
2. **企业内部自建提示词库**。大厂的美术团队完全可以把内部规范写成私有 skill，成本更低、没有 vendor lock-in、不用跟上游更新。**这才是真正的竞争对手**——不是另一个 GitHub 仓库。
3. **格式定义权不在手**。Agent Skills 规范、MCP 工具签名、model id 形态都在快速演进。第三方评测已经指出「MCP 子进程未必继承认证配置」「模型 id 不应硬编码」——这意味着 Scenario 精心维护的 `docs/decisions.md` 证据链可能被上游变更一次性作废。同时分发依赖单一平台（skills.sh），每个分发动作都要等上游。

### 生态定位

**垂直身位的内容方 + 事实治理基础设施**。

「通用 Agent Skills 集合」这一层已被 Anthropic 官方和几个 50K★ 巨型清单占满，红海。Scenario 主动放弃通用、押垂直——在「创意生产 + 3D/DCC + 游戏引擎」这一格上，它目前是**定义者兼唯一规模化玩家**。

有意思的是它同时是生态的**被依赖方**：`blender-plugin`（2,041★）提供能力，skills 仓库教会 AI 怎么用，skills.sh 提供分发。三者构成闭环，也构成了 risk——分发管道（Vercel skills.sh）的控制权不在自己手上。

## 套利机会分析

- **信息差**：**这个仓库真正的「错杀区」是 expert tools 层**。250.1K 次安装量几乎全部来自走云端的 `scenario-*` skill，而 113 个本地 DCC/引擎 skill 因为「不依赖 Scenario 账号、没有云端光环」，在安装数和外部关注度上都远低于其实际价值。一个 Blender TA 或 Unity 程序如果知道这一层，完全可以零成本拿到 9 个专业软件的操作知识包 + 确定性脚本。更极端的例子：Blender retopo 的合格面数参考值（Rex head 3,890 faces / 99.9% quads）直接来自 Blender Studio 自家生产级资产——这类「行业默认值」在任何提示词书里都找不到。

- **技术借鉴**：可以直接抄走三件事——(1) **上下文扇出预算**（别人只算单文档字数，你算连带加载量）；(2) **预埋缺陷夹逼测试**（把自研检查器当产品测，要求恰好报出 N 条 error 且 0 warning）；(3) **规则/证据分离双文档**（`AGENTS.md` 管规则、`docs/decisions.md` 管证据，改规则必须附新证据）。这三条与业务无关，任何做 agent 知识库/规则库的团队都能用。

- **生态位**：它填的空白是「**可核验的垂直领域知识包**」。注意 `K-Dense-AI/scientific-agent-skills` 是同构的另一个格子（科学领域，177 skill，声称 25 万科学家使用）——**这说明「垂直 + 可运行 + 已验证」是一个正在成型的品类**，Scenario 是其中体量最大且商业化最完整的一个。未来大概率出现更多格子：法律、医疗、教育、CAD、嵌入式。

- **趋势判断**：**增长明确，但涨的是注意力不是深度**。4.3 个月 5,974 star，第三方评测记录 2026-11 约 2,931★ → 2026-12 约 5,053★ → 当前 5,974★，12 月单月净增 2,000+，仍在 GitHub daily trending。符合 AI Agent 技能化的大趋势；后发优势在「选型 → 定价 → 一致性」这层商业语义上——通用 skill 会越来越多，能把计费、质量、合规说清楚的很少。**但 33 个 tag 全是 v0.x、平均 3.7 天一版、tag 语义化版本号已退化为发布序号**，意味着**不能 pin tag，必须 pin commit SHA**——这是趋势里最需要警惕的部分：迭代速度换来的不是稳定性，而是「每个 commit 都可能是破坏性变更」。

## 风险与不足

1. **可复现性叙事在最底层仍在漏**。仓库最值钱的主张是「把生成式素材接入可核验的确定性工作流」，而 issue #473 恰恰打在这里：贴图打包后再编辑，导出的 FBX 里嵌的仍是旧像素——**中间产物缓存与源资产后续编辑之间没有失效传播机制**。这不是边缘 bug，这是核心矛盾。

2. **refactor 提交严格为 0**。446 次提交里 feature 22.5%、fix 40.5%、**refactor 0%**——每个新功能带来近 2 个修复，28 万行规模上零重构。加上 `chore`+`ci`+`other` 合计 27.5%（含两个 bot 的 63 次提交），**超过 28% 的提交无人类思考成本**。架构债只增未清，且缺少系统性修复机制。

3. **元数据登记点过多，拖住扩张速度**。加一个 skill 要登记到 10+ 处，Top 10 最常改文件里 8 个是生成物。这是它最真实的工程负担。

4. **格式定义权与分发渠道都不在手里**。规范、MCP 签名、model id 形态受制于上游；分发依赖单一平台 skills.sh，每个动作都要等上游（#50 的 packs 就是被上游卡住的证据）。

5. **验证深度不均，且作者自己承认**。Blender 12 套件在 5.2.1 headless 通过，Unity/Godot 实机跑过，但 **ZBrush 仍待全面测试**；`.coveragerc` 故意 omit 了 `skills/dcc/*` 与 `skills/game-engines/*`——**113 个 expert skill 的覆盖率没有任何数字**。作者在每个 family README 里诚实记录「建到哪一步、验证到哪一步」，这是加分项，但也说明验证覆盖有真空。

6. **「轻包装不等于低门槛」**。第三方评测（52okp）指出接入是**四层协同**（宿主软件 / 插件或 MCP 客户端 / Scenario 账号 / skill 文件），任一层失效都变成难懂报错；MCP 子进程未必继承认证配置。还有轴向与色彩空间陷阱：Blender Z-up vs Unity/Maya Y-up，baseColor 须 sRGB、法线粗糙度须 Non-Color。**许可也是分层的**：skill MIT / Blender 插件 GPL-3.0-or-later / Unity MIT——「开源」不等于「生成免费或商用无限制」。

7. **质量闸门的 pass 不等于可商业交付**。第三方实测指出 quality gate 的 `pass` **不保证包装文字正确、授权合规或品牌达标**；且 `asset_quality_gate_run` 在**无缓存 verdict 时会静默转为计费分析**——这是隐藏在「fail-closed 优雅降级」叙事里的一处计费陷阱。

8. **单点依赖作者 + vendor lock-in**。主作者占 57.6%（Phase 1 口径 Top 贡献者 67.5%），17 位 GitHub 贡献者中前 3 名真人约 64%，Scorecard Contributors 仅 6 分。核心 `scenario-*` skill 依赖 Scenario 云端服务，MIT 覆盖的是 skill 文件、不覆盖生成服务——**开源的是「技能层」，生产资产仍留在 Scenario 平台**。

9. **安全缺口**：OpenSSF Scorecard 8 个已知漏洞（Vulnerabilities 得 2 分）、无签名 release、Code-Review 仅 7 分（19/25 approved changesets）。虽然不在 Vercel 恶意 skill 名单里，但「不在名单」不等于「已审计」。

10. **一个容易被忽视的元风险**：这个仓库自己就是「用 AI 生成的代码库」的样本。它演示了如何给 AI 写的代码加护栏，但也因此值得警惕——**28 万行里有多少是人写的、多少是 agent 写的、多少是 agent 写完没人真正读过**，仓库没有给出答案。而 refactor 为 0，恰恰是「没人重读」的典型症状。

## 行动建议

- **如果你要用它**：
  - **分层选，别整包装**。先只装 expert tools 层（Blender / Unity / Godot / Roblox 等 9 个家族）——这部分零账号、零额度、本地跑，是净收益；云端 `scenario-*` 层需要 Scenario 账号和额度，且是 vendor lock-in，**接进去之前先算清楚创意单元（CU）的消耗单价**。
  - **一定要用 `dry_run`**，并且在无人值守场景下显式声明「agent 会自己下单」的后果。`recommend` 的报价不准（48.2 CU 报出来实收 55）。
  - **pin commit SHA，不要 pin tag**（全部 v0.x，tag 语义已退化为发布序号）。
  - **预期验证深度**：Blender / Unity / Godot 有实机验证，ZBrush 还是「待全面测试」，113 个 expert skill 的覆盖率没有数字。用在生产交付上之前，自己跑一遍你要依赖的那条路径。
  - **注意计费陷阱**：`asset_quality_gate_run` 在无缓存 verdict 时会静默转成计费分析。
  - **不要假设 pass = 可商用**：包装文字、授权合规、品牌达标都不在 quality gate 的保证范围内。
  - 对比竞品：想要「随便找一个能干活的 skill」→ `sickn33/agentic-awesome-skills`（门槛低一个量级）；想要科学领域 → `K-Dense-AI/scientific-agent-skills`；想要多工具适配和 eval 工程 → `wshobson/agents`；想要创意/游戏/3D 且要成本护栏 → **只有 Scenario**。

- **如果你要学它**（按性价比排序，这是本仓库最值得读的部分）：
  1. **`docs/decisions.md`** — 规则与证据分离的范本，每条规则都带实测数字和来源。这份文件本身就是「如何让知识不腐烂」的方法论。
  2. **`AGENTS.md`**（30.6 KB）— skill 编写规范 + 上下文扇出预算算法。**任何做 agent 规则库的团队都该读一遍。**
  3. **`REVIEW.md`** — 分级评审规范（把「两个文件对同一事实表述不一致」列为 Important 级问题，见 issue #446）。
  4. **`skills/scenario/SKILL.md`** 与 `skills/scenario-3d/SKILL.md` — 通用主 skill 与 3D 入口的指令结构，200 个 skill 的骨架都在这。
  5. **`tests/` 目录** — 尤其 `tests/scenario-roblox-expert/lune/`：**自建一个 Luau 运行时来做无 Roblox 验证**，是「把测试环境也当成产品做」的极端版本。
  6. **Blender 侧的确定性脚本分层** — `measure_set.py → trace_hulls.py → build_scene.py`，以及 SHA-256 命名空间缓存键、离线 MCP 快照隔离（第三方评测点名表扬的三点）。
  7. **`.github/workflows/` + 15 步 `pnpm validate`** — 多目标分发不失同步的 CI 实现。
  8. **元数据 schema 设计** — `skills-manifest.json` / `scenario-agent.json` / `skills-lock.json` / `skills.sh.json` 的分工与单一真源关系。

- **如果你要 fork 它**：**别 fork 整包**（30 万行 + 200 个 skill，个性化成本极高），挑一层。真正值得改的三个点：(1) **修缓存失效传播**（#473）——在打包步骤记录源资产的内容哈希，导出前比对，不一致就重新打包；(2) **补系统性重构机制**——refactor 为 0 不是优点；(3) **把元数据登记点从 10+ 收敛**——用一个生成器 + 单一 manifest 派生所有分发目标，别让每个新 skill 都要人肉改 10 个文件。**最不建议做的事**：自己再写一套提示词库替代它——内部自建才是它真正的竞争对手。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | https://deepwiki.com/scenario-labs/skills — 探测受限（两次返回 HTTP 429 限流而非 404，无法确认是否收录） |
| Zread.ai | https://zread.ai/scenario-labs/skills — 已收录（含分章节深度文档） |
| 关联论文 | 无（`site:arxiv.org` 无命中；SkillSandbox arXiv:2610.10088、Skill Graphs arXiv:2604.25727、Skill-3D arXiv:2606.07436 主题相邻但为独立工作） |
| 在线 Demo | 无独立 playground；可用路径为 Scenario 网页应用 https://www.scenario.com （线上生产环境即 demo）、skills.sh 仓库页 https://www.skills.sh/scenario-labs/skills 、或本地 MCP `claude mcp add --transport http scenario https://mcp.scenario.com/mcp`（需 Scenario 账号 OAuth 或 API key） |
| 官方文档 | https://www.skills.sh/scenario-labs/skills · https://docs.scenario.com · https://www.scenario.com/blog |
| 仓库内架构文档 | `docs/decisions.md`（决策证据链）· `docs/expert-tools.md` · `docs/skills-manifest.md` · `docs/ci-and-releases.md` · `docs/validation-evidence.md` · `docs/listing-and-install.md` · `AGENTS.md`（30.6 KB skill 编写规范）· `REVIEW.md`（评审分级规范） |
