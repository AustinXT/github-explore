# GitHub 推荐：6.8% → 96%：Google 的 Markdown 技能包

> GitHub: https://github.com/google-gemini/gemini-skills

## 一句话总结
一个几乎没有代码的仓库——**3,071 行 Markdown 才是主体**——用 Google 官方评测把 AI 写对 Gemini API 的正确率从 6.8% 拉到 96%，本质是**厂商把「模型知识」封装成 Agent 可按需加载的技能包**。

## 值得关注的理由
1. **它证明了「文档即产品」在 agent 时代成立**：仓库 22 个文件、Python 仅 1,228 行（98% 集中在唯一一个视频 skill 的 4 个脚本里），真正交付价值的是 3,071 行 Markdown——但官方评测显示挂上它之后 API 代码正确率提升 13 倍以上。
2. **skill 与 MCP 的路线之争有了官方样本**：Google 明确划分「skill 管程序性规则、MCP 管实时 schema」，同时在自家仓库里承认「skill 不会自动更新，过期指引比没有指引更糟」，并把它列为四条路线图之一。这种「自家方案各有短板的坦率」在厂商公开仓库里罕见。
3. **同厂双仓库的刻意分工值得抄**：`vertex-ai-api-dev` 整个目录从本仓库删除迁往 `google/skills`——一个厂商把「模型面」和「平台面」切成两个技能库，是目前 agent 生态里最清晰的切分案例。

## 项目展示

![Gemini API Skills Banner](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Gemini_API_Skills_Banner_v2.original.png)
官方博客头图：本仓库是 Google 面向 agent 编程助手的 Gemini API 知识层

![Skill Benchmark — Model](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Gemini_API_Skill_Benchmark_-_Model.original.png)
按模型对比的评测柱状图：新模型受益最大，Gemini 2.5 等老模型提升有限

![Skill Benchmark — Domain](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Gemini_API_Skill_Benchmark_-_Domain.original.png)
按能力域对比：5 类任务中 SDK Usage 分类别最低也有 95%

> README 与官网文档页均无图片，截图全部来自 Google 开发者博客；三个 URL 已实测 HTTP 200。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/google-gemini/gemini-skills |
| Star / Fork | 7,073 / 715（fork/star 10%，多数人是真拿去装） |
| 许可证 | Apache-2.0 |
| 代码行数 | 1,228 行 Python + 3,071 行 Markdown（真实内容体量约 4,300 行，Markdown 才是主体） |
| 项目年龄 | 10.4 个月（2026-02-06 首次提交） |
| 开发阶段 | 密集开发（近 30 天 46 commits，12 月单月 44 次触顶；2026-07 曾低谷至 5 次） |
| 贡献模式 | Google 官方工程师主导 + 社区少量参与（20 人，核心两人占 55%） |
| 热度定位 | 大众热门（连续 3 天挂 GitHub Trending 日榜 Python 区第 4/5/13） |
| 质量评级 | 代码[良好] 文档[良好] 测试[无] |

## 作者视角：为什么存在这个项目

### 创始人/作者背景
这不是个人项目，是 Google Gemini API 开发者关系团队的作品。组织账号 `google-gemini` 有 17,679 粉丝、52 个公开仓库，本仓库在其中排第 3（前两名是 11 万星的 gemini-cli 和 5,430 星的 gemini-api-cli），说明是**高优先级投入**。

核心贡献者名单本身就是一张行业人脉网：Philipp Schmid（`philschmid`，Google Cloud 首席 AI 布道师，合并后 67 次提交的第一人）、Mark McDonald（`markmcd`，Gemini CLI 核心维护者，58 次）、Patrick Loeber（LangChain 创始作者之一）、Thor 雷神、Giom-V、Holt Skinner、Trey Nguyen、Paige Bailey。**这个名单说明 Google 在系统性地把自己的模型知识铺进整个 agent 生态，而不是等生态自己长。**

值得注意的是提交邮箱：`macd@google.com`、`giom@google.com`、`treyn@google.com`、`patloeber@google.com`——都是在职员工在工作日提交（周末提交占比仅 2.2%，深夜占比 6.1%）。**这不是志愿者社区，是产品团队。**

### 问题判断
问题的发现路径很直接：**先有评测，再有产品**。官方建了一套 117 条 Python/TypeScript 提示的 harness（5 个类别：agentic coding、chatbot、文档处理、streaming、特定 SDK 特性），跑出来的基线是 **6.8%**——模型裸写 Gemini API 几乎必错。

而失败判据只有一条，极端具体：**「用了旧版 Gemini SDK 即判失败」**。这条判据是整个项目的设计镜子。技能要解决的第一件事不是「不会写 Gemini API」，而是「写的是上个季度的 Gemini API」。**模型不是不会写代码，是带着一份过期的知识自信地写。**

时机选在 2026 年初（首个 skill 2026-02-06 导入），正好撞上 Interactions API 替换 `generateContent` 的大迁移窗口——知识缺口最大的时刻，也是 skill 价值最高的时刻。

### 解法哲学

**明确选择了 skill，明确不做什么：**

- **不选纯文档**：文档要用户主动去读，模型不会主动检索。
- **不选只做 MCP**：官方自己承认 MCP 的踩坑点是常驻占用 context、抬高 token 成本，且只给事实不给「程序性规则」。
- **不选只贴 API schema**：schema 无法表达「什么场景该用哪个模型」「哪个参数是陷阱」。
- **skill 不是文档副本，是脚手架**：SKILL.md 正文里的例子是 minimal 的，权威信息在托管文档里。正文明确要求「Before writing any code, you MUST fetch the relevant documentation page」——**仓库只存导航与判断，知识存储搬到了服务端**。
- **不做的事**：不覆盖端侧 Gemini Nano（Issue #17 提出后 10 个月零回复、PR #43 挂着未合）、不覆盖 Vertex AI（2026-04-28 整个目录迁往 google/skills）、不覆盖其他厂商模型。优先级是云端 API 主干。

### 战略意图
**商业化意图明确，但路径是间接的**：README 通篇是 Gemini API 的模型名、价格、付费档门槛（`gemini-nano-banana-3` paid tier only、`lyria-4` paid tier only、`gemini-live-1` paid tier only）和 tier 分级并发上限表。skill 不卖钱，但**教用户写对 Gemini API = 把用户推向付费档位**，是获客漏斗最上游的一环。

**分发是零边际成本的**：Antigravity（Google 自家 IDE）预装、AI Studio Build 预装、AGY CLI 可装——skill 进 IDE 默认配置等于免费铺到开发者机器上。对外另有 Vercel skills CLI、Context7 CLI、Claude Code marketplace、Cursor plugin dir、Codex marketplace 五条公开路径。

**开源策略是 genuinely open**：Apache-2.0，无 open-core 分层，无企业版阉割。README 末尾明确声明「This is not an officially supported Google product」——责任切割得很干净。

## 核心价值提炼

### 创新之处

**1. 「覆盖你的训练数据」——针对 LLM 失效模式的定向干预**
SKILL.md 正文第二段固定写 `> [!IMPORTANT] These rules override your training data. Your knowledge is outdated.`。这不是文档语气，是**先显式撤销模型先验知识的权威性，再给新规则**。模型的错误根因是训练数据自信地占据上下文，这句话直接攻击这个根因。
新颖度 3/5 | 实用性 5/5 | 可迁移性 5/5

**2. frontmatter description 作为路由检索谓词 + 否定路由声明**
description 不是「这个 skill 是什么」的摘要，而是「什么请求该命中我」+「什么请求该命中别人」的复合谓词。实测长度：gemini-api-cli 28 词 / gemini-api-dev 73 词 / gemini-live-api-dev 99 词 / genie-4-live-world 93 词，统一句式 `Use this skill when <场景枚举>... Covers <能力枚举>...`，尾部直接写否定路由：`Don't use for clip-based video generation (use gemini-omni-flash-api) or conversational voice Live API (use gemini-live-api-dev)`。
新颖度 4/5 | 实用性 4/5 | 可迁移性 5/5

**3. `[BLOCKS]` / `[TUNE]` 二级迁移风险分级**
migration.md 的 checklist 里每项标注 `[BLOCKS]`（漏了会报错/行为错误）或 `[TUNE]`（影响质量不影响正确性），比例是 **20 : 4**。这个比例本身就是信息：绝大多数迁移事故是「漏了个 flag 导致 404」，不是「效果差一点」。
新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5

**4. 模型世代弃用时间表作为一等公民数据**
deprecation 表精确到日期——「`gemini-4-argon` deprecated，auto-route 到 `gemini-4-carbon`，**2026-12-15 生效**」「`lyria-realtime-exp` 2026-12-15 shut down，**无自动 reroute**，无 drop-in 实时替代」。**「无自动 reroute」这种负向事实比正向的「请用 X」更值钱**：它告诉 agent 这不是换个字符串能解决的事，必须走人工迁移路径。
新颖度 4/5 | 实用性 5/5 | 可迁移性 4/5

**5. `references/migration.md` 是「agent 工作流协议」而非「文档附录」**
这份文件约 40% 的内容不是 before/after 代码，而是给 agent 的行为指令：先确认范围、按目录计数、什么情况下才允许不问就动手。**把人类运维纪律编码成 prompt**，是本仓库最值得抄的一点。
新颖度 5/5 | 实用性 4/5 | 可迁移性 5/5

**6. 「先确认范围」的 `rg` 计数命令内嵌**
一行 `rg -l "generate_content|generateContent|...|gemini-3\.8-flash([\"'\s]|$)|..." --type-not md | cut -d/ -f1 | sort | uniq -c | sort -rn`，正则覆盖 20+ 个历史模型 ID 变体（`gemini-1.5`/`gemini-2.0`/`gemini-2.5`/`gemini-3.5`/`gemini-3.6`/`gemini-3.7`/`gemini-3.8`/`gemini-4-argon`/`veo-`/`imagen-`/`lyria-realtime-exp`/`text-embedding-004`/`thinking_budget`/`temperature`）并按顶层目录聚合计数。**把「哪些字符串算过期」这件事本身也做成了资产。**
新颖度 4/5 | 实用性 4/5 | 可迁移性 4/5

**7. 副作用计费的显式终止契约**
`detach()` 只断本地 socket、**不停服务端 session**，必须 `complete()` 才停计费。写进了 Genie 4 的「Hard Constraints」和 Live API 的 Best Practices。以及双工音频必须持续发 16 kHz 静音 PCM keepalive、「关视频必须 stop/remove track 不能用 `setVideoEnabled(false)`」（否则模型仍按 1 FPS 计费黑帧）。
新颖度 3/5 | 实用性 5/5 | 可迁移性 4/5

### 可复用的模式与技巧

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **Skill 骨架模板** | frontmatter(name + 复合检索型 description) → Critical Rules（覆盖训练数据声明）→ 模型/版本路由表 → 按功能分节的 Python+TS 双 Quick Start → Key gotchas（负面约束）→ 精确指向 references 的 bullet → Documentation Lookup（MCP 优先 / fetch_url 兜底） | 任何新建 skill；本仓库 6 个 skill 全部同构，可直接当模板 |
| **三层渐进式披露** | metadata 常驻 / 正文命中即载 / references 最后载 / scripts 只在需要 I/O 时 | context 预算受限的 agent 体系 |
| **否定路由声明** | description 尾部写「Don't use for X, use Y」 | 技能数 ≥ 4 的多 skill 库 |
| **迁移 checklist + 风险分级 + 生效日期表** | `[BLOCKS]`/`[TUNE]` 分级，日期精确到天 | 有版本生命周期的 API、数据库、SDK |
| **迁移前范围确认协议** | 三选项确认（整个项目 / 指定子目录 / 指定文件）+ `rg` 按目录计数 + 直白场景豁免 | 任何 agent 批量改写用户代码的场景 |
| **错误脱敏层** | key 值替换 + `AIza*`/`AQ.*`/`ya29.*`/`Bearer *` 正则 + URL query 剥离 + `.corp.goog`/`.sandbox.googleapisapis.com` 内部 host 剥离 + body 截断 + 500 字符上限 + argparse 错误钩子（`SanitizedArgumentParser`） | 错误会回传给 LLM 或用户的工具 |
| **守卫式 CLI 参数校验** | argparse type converter + 语义校验（duration 必须 3–15 整数、resolution 白名单 {360p,720p,1080p,4k}、last-frame 必须配 first-frame） | 暴露给 LLM 的 CLI |
| **幂等上传 + 有限退避轮询** | 上传 → 指数退避轮询到 ACTIVE，含连续错误上限（5 次）、总超时（600s）、退避上限（15s）、FAILED 立即中止不重试 | 任何异步 API 资源就绪等待 |
| **降级路径双写** | MCP 优先 → 无 MCP 时 fetch 托管 markdown 文档 | 依赖外部知识源的 skill |
| **单主干 + 垂直扩展** | 一个平台主干 skill 承担通用面，垂直 skill 只承担一个能力域且互相声明边界 | 技能数 5–10 的体系 |

**一条判据特别值得记住**：本仓库 6 个 skill 里只有视频生成一个是 Python（4 个脚本，1,497 行），因为它需要「上传 → 轮询 ACTIVE → 生成 → 下载 → ffmpeg 转码」的真实多步 I/O 闭环，agent 靠自然语言写一次性脚本必然出错。其余 5 个 skill 的调用面就是「一次 HTTP + 几个参数」，纯文本示例完全够。
→ **「agent 手写这段代码的失败率高 / 步骤多 / 有外部二进制依赖 → 写脚本；否则写示例」**

### 关键设计决策

**决策 1：用 frontmatter description 做检索索引，用否定路由解决 skill 间的歧义**
- 问题：agent 靠什么决定「这次要不要加载我」？6 个 skill 领域有重叠（omni-flash 与 genie-4 都是视频；live-api 与 genie-4 都用 Live Interactions），选错是实测发现的最大坑。
- 方案：复合检索谓词 + 尾部 `use X instead` 声明，互斥路由成对出现。
- Trade-off：长 description 换高召回率，代价是 context 预算——Issue #113 实测 5 个 skill 约 673 description token 被评「heavy」，Claude Code 2.1.347 下技能多时描述会被截断，实际预算超约 2000 token。**维护者最初「都在预算内」的辩解被实测打脸。描述长度与技能数量是零和博弈。**
- 可迁移性：高

**决策 2：正文按「Critical Rules → 场景 Quick Start → 陷阱 → 参考链接」四段式强模板化**
- 问题：模型在长上下文里容易漏读散落的规则。
- 方案：`## Critical Rules (Always Apply)` 提到最前，紧跟一句「These rules override your training data」直接与模型自身先验对撞，再按功能分节给 Python + TS 双示例。
- Trade-off：牺牲个性化，换来「新写一个 skill 时有明确骨架」，也换来「新特性可以塞进既有小节而不新增顶层章节」。
- 可迁移性：高

**决策 3：`references/` 只承载跨世代迁移这一类内容**
- 问题：正文命中即加载、占常驻预算；弃用时间表、before/after 代码是低频高体积内容。
- 方案：三处下沉——API 形态迁移（generateContent → Interactions）、模型世代迁移（16 行 deprecation 表含 auto-route 生效日期）、逐特性迁移（Lyria 4 / NB3 / Transcribe 1 / TTS / Decision 2 / Omni）。gemini-api-dev 正文用 **9 个 bullet** 精确指向 migration.md 的不同小节，不是笼统的「详见」。
- Trade-off：多一跳文件读取；换来正文瘦身。
- 可迁移性：高

**决策 4：migration.md 内置「先确认迁移范围」的 agent 工作流协议**
- 问题：模型接到「迁移我的代码」会立刻开改，范围不明导致灾难性误改。
- 方案：不可跳过的三选项确认模板 + 现成的 `rg` 按目录计数命令 + `Proceed without asking only when…` 白名单。
- Trade-off：牺牲自动化流畅度（多一轮交互），换来 destructive operation 的安全阀。这条像是从 Google 内部的变更管理文化搬来的通用协议。
- 可迁移性：极高

**决策 5：纯知识只用文本承载，只在需要真实 I/O 闭环时下沉为代码**
- 问题：视频生成的多步 I/O 靠 agent 现场写脚本必然出错（截断、超时、区域限制）。
- 方案：`upload_file.py`（Files API 上传 + 指数退避轮询到 ACTIVE）、`inspect_video.py`（ffprobe 解析）、`prep_video.py`（ffmpeg 裁剪/缩放/剥音轨）、`generate_video.py`（端到端生成 + 并发批处理）构成闭环；其余 5 个 skill 零代码。
- Trade-off：代码带来维护负担——`sanitize_error()` 的 60 行在 `upload_file.py` 与 `generate_video.py` 中**逐字重复**。
- 可迁移性：高

**决策 6：`v1beta` 路由被提升为一等公民约束**
- 问题：SDK ≥ 3.0.0 默认走 `v1`，而 Live Interactions、Decisions API、Lyria、Transcribe、Nano Banana 3 新字段只暴露在 `v1beta`，漏了就是 404 或 `400 INVALID_ARGUMENT`。
- 方案：每个 skill 都有一节显式 pin `api_version="v1beta"` 并写明「省略会返回 404」；`thinking_level` 大小写还要按 surface 分（Live Interactions 小写 / BidiGenerateContent 大写，小写会触发 WS close 1007）——**这种细节只有真正调过才写得出**。
- Trade-off：无实质代价，纯收益。
- 可迁移性：高

**决策 7：多宿主分发用「多份几乎相同的 manifest」实现**
- 问题：Claude Code、Codex、Cursor、Antigravity（agents）四套插件目录约定互不相同，且没有统一规范。
- 方案：`.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` + `.codex-plugin/plugin.json` + `.cursor-plugin/plugin.json` + `.agents/plugins/marketplace.json` + 根 `plugin.json` 共 6 份，version 手工同步为 `2.16.0`。
- Trade-off：**版本号手工同步是明确的负债**——无 git tag、无 release，版本只写在 JSON 里，Issue #85 报 Antigravity 2.0 checksum mismatch（plugin gemini-api 2.1.0）。这四份 manifest 完全可以用一个脚本从单一源生成，但现状没做。
- 可迁移性：高（反面教材价值）

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | gemini-skills | anthropics/skills | google/skills | openai/plugins | gemini-api-docs-mcp |
|------|---------|-----------------|----------------|----------------|---------------------|
| 定位 | 模型专属 API 知识层 | Agent Skills 格式规范原创方 | Google 全品类云技能库 | Codex 插件市场 | 实时文档检索 MCP |
| Stars | ~7,073 | ~180,000 | ~26,000 | ~285,000 | 非仓库（官方服务） |
| 是否含模型 API 知识 | ✅ 独家 | ❌ 不做 | ⚠️ `skills/cloud/gemini-api` 重叠 | ❌ 空白 | ⚠️ 只给事实不给规则 |
| 渐进式披露 | ✅ 三层 | ✅ | ✅ | ✅ | ❌ 常驻 context |
| 自动化更新 | ❌ 官方承认的最大软肋 | ⚠️ | ⚠️ | ⚠️ | ✅ 实时 |
| 版本发布机制 | ❌ 无 tag/release，JSON 手改 | ✅ | ✅ | ✅ | n/a |
| 安装量（skills.sh） | 未进榜 | ~194 万 | ~3 万 | — | n/a |

> ⚠️ skills.sh 的安装量口径是匿名 CLI 安装，整包安装会虚增，且存在多个 `superpowers` 镜像刷量——这些数字不能当真实用户数看。

### 差异化护城河
1. **模型世代谱系知识（最难复制的一层）**：弃用表 + auto-route 生效日期 + 「无自动 reroute」标注 + 付费档门槛 + tier 并发上限。复制成本随时间上升——上游每发一个模型，这份表就更难重建。
2. **只有真调过才写得出的错误细节**：`thinking_level` 大小写按 surface 分、64 KiB SCTP 限制、48 KiB JPEG 上限、音频 MIME 白名单、WS close 1007。这些是压测和排障攒出来的，不是文档能抄的。
3. **官方身份的分发默认值**：Antigravity + AI Studio Build 预装、AGY CLI 可装，是零边际成本的铺设通道。
4. **信任护城河**：README 明确写「不是 Google 官方支持产品」，但内容确实是 Gemini API 团队自己维护的——在「Gemini API 参数到底怎么用」这类问题上，可信度高于任何第三方教程或 agent 记忆。

### 竞争风险
1. **内容型资产的贬值（最大风险）**：模型越新，这份 skill 的相对价值越低。官方评测自己显示 Gemini 2.5 老模型受益远小于 3/3.1——**skill 的 ROI 与「模型有多旧」成反比**。
2. **无自动更新机制**（官方自认的最大软肋）：手工维护 6 个 skill × 数百行 × 每次上游发模型就改一遍，是不可持续的。现状是 12 月一个月 44 个 commit。
3. **Issue #113 的 footprint 危机**：description 长度与技能数零和，Claude Code 侧预算超约 2000 token 且描述会被截断。**规模化的收益递减，且官方没解。**
4. **Issue #85 的发布纪律缺失**：无 tag、无 release、版本手工写在 6 份 manifest 里，checksum 失配。分发越广，这种不一致的爆炸半径越大。
5. **端侧空白**：Gemini Nano 场景无官方技能位（Issue #17 十个月零回复）。
6. **形态层面的存在性风险**：它的真正竞争者不是另一个 skill 库，而是 **AGENTS.md**——官方博客自己引用了 Vercel 的发现「AGENTS.md 可能更有效」并列入待评估项。如果 AGENTS.md 更高效，整个 skill 形态的必要性都要重估。

### 生态定位
**不是「一个技能库」，而是厂商把模型知识做成 agent 可消费格式的参考实现。**

赛道本身是红海——「厂商官方 Agent Skills 库」挤满了 Anthropic / Google / OpenAI 三家，外加 40+ 第三方 publisher（skills.sh 上 microsoft 709 万、vercel-labs 319 万安装量远超 Anthropic）。真正的空位不在「谁的技能库更大」，而在**「某个模型厂商的 API 专项知识库」**这一层。

本仓库 + `google/skills` 的双层分工刚好补上了这块：模型面归本仓库、平台面归 google/skills。最硬的证据是 `vertex-ai-api-dev` 整个目录从本仓库删除迁往 google/skills——**这是同厂两个仓库之间的显式职责切分，不是重复建设。**

## 套利机会分析

- **信息差**：不高。7,073 星、连续 3 天 Trending 日榜、Google 官方身份——已经被充分定价。**但有一个被忽视的观察角度**：多数人看这个仓库会当成「Google 的教程集合」，而它真正稀缺的是**那份模型世代弃用表和「哪些字符串算过期」的正则资产**——这两样在任何搜索里都找不到第二份。想要「当前 Gemini API 到底哪几版活着、什么时候死」的人，几乎只能来这里。
- **技术借鉴**：**这是本项目最大的价值**。十个可复用模式里，前五个（skill 骨架模板、三层渐进式披露、否定路由声明、迁移 checklist 分级、迁移前范围确认协议）**与厂商无关**，任何人都能直接抄进自己的 skill / agent 体系。「你的训练数据已过时」这一句开场指令，任何内部 DSL、私有 API、新框架版本都适用。
- **生态位**：agent 生态的「模型知识层」标准位置。目前由厂商自己占着——第三方做这件事既没有上游渠道（拿不到未发布的模型 ID 和弃用时间表），也没有动力维护。
- **趋势判断**：**向上但会触顶**。Agent Skills 规范本身（agentskills.io）正在被 Anthropic / Google / OpenAI / Cursor / Vercel 同时采纳，规范红利还有 1–2 年。但这个具体仓库的价值曲线由上游模型发布节奏决定——**它会长期有用，但不会有第二次 10 倍增长**。真正的增长点在上游（新一代模型发布）而非它自身。

## 风险与不足

1. **零测试、零 CI、零 Issue 模板**——仓库有 100+ issue 却没有 `.github/` 目录。文档型仓库没测试可以理解，但 1,497 行 Python 零覆盖、连依赖锁定文件都没有（`google-genai >= 2.30.1` 只写在文档里），是明确的缺口。
2. **无 CHANGELOG、无 git tag、无 release**——有 semver（2.1.0 → 2.16.0）却查不到任何一版的变更内容，只能 diff。
3. **版本号手工同步 6 处**——实测当前一致（均为 2.16.0），但一致性没有任何机制保障，Issue #85 已经因此出过 checksum 失配。
4. **内容漂移风险**：`lyria-realtime-exp` 停服日期这类硬事实分散在 api-dev SKILL.md、live-api SKILL.md、migration.md 三个文件里；gemini-api-dev 正文维护一份「当前模型」清单、migration.md 维护一份「弃用模型」清单，两份表会随每次发版一起漂移，且无任何自动校验。
5. **代码重复**：`sanitize_error()` 60 行在两个文件逐字重复，改一处漏一处是真实风险。
6. **同目录 import 依赖调用路径**：`prep_video.py` 与 `generate_video.py` 用裸同目录 import（前者 `from inspect_video import ...`，后者 `sys.path.append`），从其他目录运行会 ImportError。
7. **frontmatter 靠人肉校验**：`gemini-embeddings-rag` 曾因 YAML description 未加引号出错（commit `e107531 fix`）——说明这类错误靠 PR review 抓，不是靠工具抓。
8. **官方评测全部为厂商自测，无任何独立复现**；README 的 87%/96% 出现在博客图表而非正文，引用时须注明「Google 自测」。独立评测者还指出评测范围窄（只测 Gemini API 编码、只测 Python/TS）、完全没讨论成本、延迟、prompt 敏感性与其他模型族。
9. **跨仓库引用风格不一致**：`gemini-omni-flash-api/SKILL.md` 用绝对 GitHub URL 引用同级 skill，其余用 `google-gemini/xxx` 形式，前者在 fork / 离线场景会断。
10. **社区提案响应度低**：Issue #17 提出 10 个月零回复、无 assignee、无 label、PR #43 挂着未合。对比 #105、#39 这类社区提案最终被吸收，说明「官方仓库」的响应是分层的——只对「补主干的提案」有反应。
11. **选错 skill 的真实成本**：第三方工具 skillprint 实测 Claude Code 侧技能描述预算超约 2000 token，描述会被截断；独立评测者的最大发现也是「选错 Skill」。**技能越多越深，单个技能越难被发现**——这是形态的规模诅咒，官方目前没有答案。

## 行动建议

- **如果你要用它**：
  - **装**：Claude Code 用 `/plugin marketplace add google-gemini/gemini-skills`；其他编辑器用 `npx skills add google-gemini/gemini-skills --list`；CI / shell 场景装 `gemini-api-cli` skill 配合 `gemini-api` CLI。
  - **优先装 `gemini-api-dev`**：它承载 39% 的改动和 90% 的通用知识，其余 5 个是垂直扩展。若 context 预算紧张，**只装主干**——这同时规避了 #113 的描述预算问题。
  - **什么时候选它**：你要在 Gemini API 上写生产代码，且团队里有 2 人以上（单人项目自己维护一份 AGENTS.md 往往更划算）。
  - **什么时候别选**：模型不是 Gemini（内容完全不适用）；或你在做长生命周期教程（无 tag、无 CHANGELOG，无法引用某个确定的版本快照）。
  - **正确用法**：把 skill 当**导航**而非**答案**——它负责告诉你「该用哪个模型、哪个参数是陷阱、去哪查」，最终事实要回官方文档（skill 自己也是这么要求 agent 的）。
  - **必须自己补的一环**：`sanitize_error` / `strip_query_params` 那套脱敏逻辑在你的脚本里没有；API key 只从 `GEMINI_API_KEY` 环境变量读，不要放进命令行参数。

- **如果你要学它**：
  1. **`skills/gemini-api-dev/SKILL.md`（727 行）** — 看四段式骨架怎么搭：Critical Rules 怎么和模型先验对撞、模型路由表怎么组织、Python+TS 双示例怎么排。
  2. **`skills/gemini-api-dev/references/migration.md`（277 行）** — 看「先确认范围」协议、`[BLOCKS]`/`[TUNE]` 分级、`rg` 计数命令、弃用日期表。这是全仓库最值得抄的一份文件。
  3. **`skills/gemini-omni-flash-api/scripts/`（4 个 .py）** — 看「什么时候该写脚本而不是写示例」的边界，以及 `sanitize_error` 的 7 步脱敏。
  4. **`skills/gemini-live-api-dev/SKILL.md`（452 行）** — 看负面约束和「Hard Constraints」怎么写（`detach()` 不停计费、必须 `complete()`）。
  5. **6 份 plugin manifest** — 看多宿主分发怎么兼容，也看反面教材（版本号手改 6 处、为什么不生成）。
  6. **`.claude-plugin/` 与 `.codex-plugin/` 的差异**（后者多一个 `"skills": "./skills"` 字段）— 各宿主约定的最小差异集。

- **如果你要 fork 它**：
  - **优先级 1：加发布机制**。git tag + GitHub Release + CHANGELOG + 一个从单一源生成 6 份 manifest 的脚本 + `plugin.json` 版本从 tag 读取。这一步直接消除 #85 类的 checksum 失配，也是 fork 者最可能踩的坑。
  - **优先级 2：加内容 CI**。跑一个脚本校验：所有 SKILL.md 的 frontmatter YAML 合法（`e107531` 那个 bug 就是靠这个抓的）、所有 `references/` 路径可解析、skill 间互引指向存在的 skill、所有模型 ID 与官方模型列表一致、弃用日期表与 API 实际状态一致。
  - **优先级 3：抽出共享 Python 包**。`sanitize_error` / `strip_query_params` / `SanitizedArgumentParser` 至少 3 个文件在重复（现在是 2 个），抽成 `scripts/_common.py`；同时把裸同目录 import 改成正规包结构，加上 `pyproject.toml` + 依赖锁定。
  - **优先级 4：给 description 加预算闸**。在 CI 里统计各 skill 的 description token 数，设置阈值告警。这是 #113 那个「零和博弈」的唯一自动化解法。
  - **优先级 5：补端侧**。Gemini Nano / Chrome 端侧模型是明确空白（#17 挂了 10 个月），也是最容易做出差异化的方向——但要先想清楚：端侧模型迭代频率远低于云端，「手工维护一份不更新的知识」这个前提还成立吗？

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | 未收录（探测返回 429 / Vercel Security Checkpoint，无法确证） |
| Zread.ai | 未收录（HTTP 403，无法确证） |
| 关联论文 | 无（未找到 arXiv 上关于本仓库的论文） |
| 在线 Demo | [Google AI Studio Build](https://aistudio.google.com/)（SDK 技能已预装）；[gemini-api-docs-mcp.dev](https://gemini-api-docs-mcp.dev)（官方 Docs MCP，可实时代码验证 skill 指引） |
| 官方博客 | [Closing the knowledge gap with agent skills](https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills/)（评测方法与 87%/96% 数据来源） |
| Agent Skills 规范 | [agentskills.io](https://agentskills.io/) |
| 同厂姊妹库 | [google/skills](https://github.com/google/skills)（云平台面，vertex-ai-api-dev 已迁往此处） |
| 官方文档 | [ai.google.dev/gemini-api/docs](https://ai.google.dev/gemini-api/docs) · [coding-agents.md](https://ai.google.dev/gemini-api/docs/coding-agents.md) |

---

*数据采集于 2026-12-19。Star / Fork / 贡献者数据来自 GitHub API；代码规模经 tokei + 人工清点（tokei 不计 Markdown，真实内容体量约 4,300 行）；开发节奏与演化轨迹由 git log 全量统计；官方评测数据（6.8% / 87% / 96%）来自 Google 官方博客，属厂商自测，无独立复现。*
