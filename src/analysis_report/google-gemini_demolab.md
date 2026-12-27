# GitHub推荐：2 个月 11K star：Google 把 AI 品味写成可移植的硬规则

> GitHub: https://github.com/google-gemini/demolab
> 社交卡片兜底：`https://opengraph.githubassets.com/1/google-gemini/demolab`

## 一句话总结
Google Gemini 团队开源的 Agent Skills 集合，用 4 个「提示词 + 少量确定性脚本」把模型的审美品味和研究方法论，压缩成**可判定、可移植、附带公开盲测数据**的硬约束——它不是软件，是一份把「不可言说的品味」翻译成可执行规则的范本。

## 值得关注的理由
1. **它是 2026 年 rare 的「敢公布评测口径」的官方仓库**：README 直接写「40 选题 × 位置互换配对，78/80 胜（97.5%），互换对 38-0-2」「DeepSearchQA 5/5」「纯文本提示下 0 视觉输出（正确弃权）」——包括失败口径和弃权行为都披露。整个 Agent Skills 生态里，能写出这种数字的仓库凤毛麟角，其余大多只有 README 口号。
2. **真正的技术含量在提示词工程，不在代码**：2,272 行代码里 JSON 占一半（多平台插件清单），JS/Python 只占 1,130 行。真正的主体是 **9,891 词 Markdown**——四个 skill 用可计数的硬上限（≤2 字体家族、≤3 正文字号、3-5 子问题、8-12 次搜索、每节 ≤1 主 CTA）替代一切形容词。
3. **「代码管文字精度，图像模型管视觉」的路由思想可迁移到任何 AI 出图场景**：图像模型永远不接触文字、数字、箭头和刻度；定量图表一律 HTML/SVG 渲染。附带的 `check-contrast` 把 WCAG 对比度从单一比值扩展成**五重统计判据**（中位数 + 最差 15% 分位 + 3×2 空间子格 + 底部 30% 的 P20 + 背景亮度标准差），专治「人眼扫视会漏掉的小字号低对比度文本」——这是通用 skill 作者不会写的东西。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/google-gemini/demolab |
| Star / Fork | 10,984 / 679（watcher 33） |
| 代码行数 | 2,272（JSON 50.3% / JavaScript 43.5% / Python 6.2%）；**真正的主体是 1,238 行 / 9,891 词 Markdown 提示词** |
| 项目年龄 | 2.2 个月（2026-10-20 创建 → 2026-12-24 最后提交） |
| 开发阶段 | 低维护（12 commits、近 30 天 8 个、最后提交在 3 天前；实为「刚起步的高频铺设期」） |
| 贡献模式 | 核心少数 + 社区（3 名作者、4 名贡献者，Top 贡献者占 41.7%，**bus factor 仅 2**） |
| 热度定位 | 大众热门（Agent Skills 赛道新晋爆款，star/代码行比约 4.8K per 1K 行） |
| 质量评级 | 代码[良好] 文档[优秀] 测试[无] CI[无] |

## 作者视角：为什么存在这个项目

### 创始人/作者背景
主体是 Google 官方组织账号 `google-gemini`（创建于 2024-02，18,111 粉丝，52 个公开仓库），但实际拍板的只有两个人，且两人都是重量级 DevRel：

- **Philipp Schmid（`philschmid`）**——Google DeepMind DevEx/DevRel Staff Engineer，此前是 Hugging Face 云与硬件合作的技术负责人（AWS ML Hero 出身，IGEL、deep-learning-pytorch-huggingface 的作者）。他的职业轨迹始终是「模型能力 → 可交付产物」之间的胶水层：不写模型，写「怎么把模型接到真实工作流里」。
- **Genevieve H（`genevieve-h`）**——Google AI Studio / Gemini API DevRel，常驻伦敦，日常工作就是回答「为什么我调出来的 Gemini 前端页这么丑」。

组织定位写在 README 第一行：*"Skills, prompts, and scripts used to build and reproduce Gemini model demos"*——**一个做给开发者看的 Gemini 演示实验室**。

需要注意的免责声明：README 明写 *"This is not an officially supported Google product"*，且不入选 Google OSS 漏洞奖励计划。**它是官方出品，但不是官方承诺 SLA 的产品**——这个双重身份决定了它的全部定位。

### 问题判断
作者看到的是一个**同时存在的三重缺口**：

1. **提示词工程的「全量注入」困境**。要让模型输出好，必须挂一大段提示词；但挂着就会污染每一个无关任务，不挂就指望用户记得手动粘贴。
2. **技能生态的「未测试 AI 产物」困境**。2026 年 4 月一项针对 170,226 个 skill 的研究发现 3.1% 存在凭据泄露；绝大多数第三方 skill 是 AI 生成的、未经测试的、只靠 README 口号说服人。
3. **品味不可迁移**。Gemini 4 的设计偏好住在模型权重里，**不可提取、不可导出**。你想在 Claude Code 或 Cursor 里得到同样的审美，必须有人把这套偏好**显式写出来**。

更关键的是**时机判断**：2026 年底是 Agent Skills 规范刚落地、厂商集体下场的窗口——Anthropic 定下 SKILL.md + YAML frontmatter + 渐进式披露的契约，Vercel skills.sh、Context7、Codex plugin、Cursor plugin 四五条分发通道同时成型。仓库里 6 份 manifest 文件精确对应这套多宿主分发契约。**这是「规范刚定、抢生态位」的产品动作，不是学术产物。**

### 解法哲学
Google 没有写「让模型更有品味」，而是写了**四条可执行的工程原则**：

| 原则 | 具体化 |
|------|--------|
| **约束优先** | 所有形容词替换成可计数的硬上限：≤2 字体家族、≤3 正文字号、每节 ≤1 主 CTA、零 eyebrow、零装饰 chip、零 `01/02` 前缀、禁 `transition: all`、禁 `<13px` 首屏文字、3-5 子问题、8-12 次搜索预算 |
| **职责分离** | **代码管文字精度、图像模型管视觉**。表格永远 native Markdown/HTML，绝不 PNG；定量图表永远 HTML/SVG 渲染，绝不交给图像模型；图像模型只负责插画、切面、地图、创意形态，且**永不接触文字、数字、箭头、刻度** |
| **异常可收敛** | 每条路径都有明确降级阶梯：`deep-research` 允许「返回部分已验证结果 + 剩余缺口」而非继续循环；`research-visuals` 的策略是「fix once → 退回 HTML/SVG → 干脆不做」；`nano-banana-parallax` 提供 `--cover-allow-busy-bg` 分级豁免。**任何环节失败都有出路，不允许无限等待** |
| **输出可验证** | `deep-research` 强制 inline 一手引用 + 2 句摘要 + `Unresolved` 章节，明确「禁止把搜索摘要当证据」；`gemini-frontend-design` 有交付前 checklist；`nano-banana-parallax` 有 Playwright 像素级审计，**失败即 `process.exit(1)`** |

**明确不做**（这份「不做什么」清单比 feature 列表更有信息量）：不做框架、不做组件库、不做 CLI、不做模型评测框架、不做运行时抽象层、不做 skill 编排器、不做 API key 管理、不提供版本兼容矩阵。**整个仓库没有一行是「产品代码」——只有提示词和少量确定性脚本。**

### 战略意图
README 主动把 API 用户分流到姊妹项目 `google-gemini/gemini-skills`（事实性文档：怎么调对 API），自己专注 **craft**（方法论与品味）。这个分工是刻意的，也解释了两者的评测口径不可比——**一个测「品味」，一个测「API 正确率」**。

商业化意图：无。没有任何 skill 引导用户「用 Gemini API 写后端」。唯一的利益连接点是图像模型调用（`gemini-nano-banana-3`），但那本质是「该模型只有 Google 有」，而非刻意导流。

一个耐人寻味的信号：**Google 官方的 `aistudio.google.com/docs/coding-agents` 文档完全没有提到 demolab，只提 gemini-skills**。这意味着 demolab 目前是**尚未被官方文档化的实验性资产**，随时可能被收编，也随时可能被弃置。

## 核心价值提炼

### 创新之处

1. **可判定的反模式目录（Judgeable Anti-Pattern Catalog）** — 新颖度 3/5 · 实用性 5/5 · 可迁移性 5/5
   `gemini-frontend-design` 的 245 行不是「skill」，而是一份**带禁令清单的验收检查表**：零 eyebrow/kicker、零装饰 chip/badge（胶囊形和方框形都禁）、零 `01/02` 编号前缀、零假 "LIVE" 点、每节最多 1 个主 CTA、零嵌套卡片、文案禁 em-dash、`font-variant-numeric: tabular-nums` 替代第三等宽字体。**不是「要现代」，是「这 14 条一条都不能破」**——这套清单可以直接当作 code review checklist 用，与 skill 格式无关。

2. **「描述即路由协议」：description 内嵌反向触发条件** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5
   第三方复现（[Sulat, 2026-11-28](https://news.sulat.com/2026/11/28/gemini-deep-research-skill)）实测：未点名时 10 次研究任务只加载 3 次、5 次简单查询 **0 次**；显式点名后 5/5 模型 10/10 全部加载。**`description` 是唯一常驻字段，写不好等于没写。** demolab 的应对是把「什么时候**不要**用我」写进 description：`deep-research` 写「Do not use for simple factual lookups」，`research-visuals` 写「skip visuals on text-only asks or when prose suffices」（`gemini-frontend-design` 和 `nano-banana-parallax` 未写反向条件，属部分应用）。

3. **像素级 WCAG 审计的五重判据** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 4/5
   `layer_pipeline.mjs` 的 `check-contrast` 把 WCAG 的「单一对比度比」扩展成五个统计量的联合判据：① 中位比达标（正文 4.5:1 / 大字 3.0:1）；② **worst-15% 分位 ≥ 阈值 × 0.85**（容忍长文本中个别像素）；③ **3×2 空间子格各自的中位数**（捕捉「平均值不差但局部压线」）；④ **底部 30% 区域的 P20**（专治「最后一行文字撞上树线」）；⑤ **背景亮度标准差 `bg_std` > 0.2 即判定「文字横跨杂乱边缘」**。另含半透明前景的**中位背景重建**，用来算出 alpha 混合后的真实字色。

4. **「代码管文字精度，图像模型管视觉」的信息类型路由表** — 新颖度 3/5 · 实用性 5/5 · 可迁移性 5/5
   `research-visuals` 按**信息类型**（表格 / 定量 / 布局 / 切面 / 地图 / 创意）而非视觉形式分六路路由。图像模型生成的「布局草稿」**只作参考、不入稿**，最终必须用 HTML/SVG 重建；透明切图配 HTML 引线标注，且明确「Never label over an opaque raster image」。

5. **RGBA 前景的「锚定边缘」契约 + 积分图去噪** — 新颖度 4/5 · 实用性 4/5 · 可迁移性 4/5
   `inspect-alpha` 把「前景切图必须锚定在画布外缘，否则视差时露缝」变成可执行断言：统计 4 条边的 4px 高 alpha 占比，>6% 视为锚定，否则输出 `floating island!` 警告。`clean-rgba` 用 **O(N) 积分图**统计每像素的半透明邻居数，邻居数 < 80 的孤立像素 alpha 归零（去碎片），全透明像素的 RGB 写成 `--bleed` 保护色防色度渗染。

6. **确定性 QA 钩子：把 AI 生成的页面变成可自动化测试的产物** — 新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5
   生成的站点被要求暴露一组 URL 参数驱动的确定性状态入口：`?p=0.42` 精确设定滚动进度、`?screenshot=1` 关闭滚动平滑并隐藏 loader、在 `document.fonts.ready` + 2 个 rAF 后设置 `document.body.id="screenshot-ready"`、`?reducedMotion=1` 模拟减弱动效；页面还可主动填充 `window.__QA_TEXT_BOXES__` 告诉 QA「哪些文本框该被审计」。

7. **「固定预算 + 显式缺口披露」的研究收敛协议** — 新颖度 3/5 · 实用性 5/5 · 可迁移性 5/5
   `deep-research` 只有 21 行，却把多代理研究的收敛写成了完整协议：窄题 ≤2 子代理、宽题 3-5 个不重叠子问题（**慢模型/高思考模型降到 2-3 个**）→ 每代理 8-12 步工具预算（**工具缺失时直接自己跑**）→ **预算耗尽返回「部分已验证结果 + 剩余缺口」而非继续循环** → **大部分完成后单个轨道卡死就 cancel**（straggler 剪枝）→ 仅高风险/数据密集报告才追加验证代理 → 输出必带 `Unresolved` 章节。

8. **纯标准库 API 客户端作为 skill 的分发契约** — 新颖度 3/5 · 实用性 4/5 · 可迁移性 5/5
   `nb3.py` 161 行、**零第三方依赖**，只用 `urllib` 直连 Gemini API，自己实现 HTTP 429/500/502/503/504 的指数退避重试（3 次，`2**(attempt+1)` 秒）、`Api-Revision` header、比例白名单校验、mask 双图协议。配合 `references/nano-banana-3.md` 给出**四级降级阶梯**（内置工具 → nb3.py → gemini-api CLI → curl）和全部 gotcha。

### 可复用的模式与技巧

1. **约束优先（Constraint-over-Description）**：把模糊形容词换成可计数上限 — 适用场景：所有 prompt 设计、code review checklist
2. **描述即路由协议（Description as Routing Contract）**：元数据同时声明正向用途与反向排除条件 — 适用场景：skill 元数据、MCP 工具描述、工具选择分类器
3. **渐进式披露三层（Contract / Instruction / Execution）**：frontmatter 常驻 → SKILL.md 激活加载 → references/scripts 按需读 — 适用场景：上下文预算管理、大型 agent 知识库
4. **降级阶梯（Graceful Degradation Ladder）**：每条路径都有 fallback，最终兜底到纯代码渲染 — 适用场景：跨环境工具、需要 API key 的能力
5. **预算化收敛（Budgeted Convergence）**：硬预算 + 预算耗尽时的「部分交付 + 缺口声明」出口 — 适用场景：多代理编排、成本控制
6. **缺口披露（Explicit Gap Disclosure）**：报告必须有 `Unresolved` 章节，禁止把搜索摘要当证据 — 适用场景：研究、尽调、审计类输出
7. **可判定反模式目录**：用「零 X / 至少一个 Y」的禁令清单替代「要有 X 感」 — 适用场景：设计规范、内容规范、lint 规则
8. **图像后处理即工程**：把模型输出的噪点、光晕、碎片当成算法问题 — 适用场景：生成式图像管线、透明素材生产
9. **像素级验收闭环**：DOM 抽 bbox → 渲染截图 → 像素统计 → 多重判据 → `exit(1)` 进 CI — 适用场景：AI 生成 UI 验收、视觉回归、无障碍检查
10. **确定性 QA 钩子**：用查询参数把连续状态离散化，使截图可复现 — 适用场景：视觉回归、并行测试、CI 截图门禁
11. **多宿主单内容源**：一份 `skills/`，多份宿主 manifest 用 `"skills": "./skills"` 指向目录 — 适用场景：插件多平台分发
12. **版本号即内容计数器**：`1.0.0` → 每加一个 skill minor +1，patch 从未动 — 适用场景：内容型仓库

### 关键设计决策

**决策 1：用 `description` 承载路由语义，而不是靠名字和标题**
- 问题：skill 的触发率是价值的先决条件，而实测触发率极低
- 方案：frontmatter description 同时写「做什么」和「什么时候不要用」，把召回率当第一性指标
- Trade-off：牺牲描述简洁性（明显更长），换路由判定的确定性
- 可迁移性：**高** — 任何 skill / 工具 / 子命令集合都适用

**决策 2：21 行的 `deep-research`——用硬预算压缩一切冗余**
- 问题：长提示词既贵又稀释注意力；模型的行为不确定性不能靠「请认真一点」掩盖
- 方案：5 步 workflow，每步都带可执行上限与降级分支（见创新点 7）
- Trade-off：**牺牲研究广度**（固定子问题数与搜索预算），明确允许带缺口交付；对「穷尽性调研」需求不合适，换来尾延迟可控、输出可预测、可审计
- 可迁移性：**高** — 「预算 + 降级 + 缺口披露」三件套可直接搬到任何多代理编排场景

**决策 3：`gemini-frontend-design` 的 245 行常驻是值得的**
- 问题：模型的审美缺陷是系统性、可枚举的（「Models often reach automatically for warm beige or cream paired with rust/terracotta」）
- 方案：5 章结构——视觉方向定向 → 开屏格式匹配（**用页面类型白名单决定要不要 hero**：news/blog/dashboard/docs/tool/resume 直接进内容，brand/product/storefront/event/portfolio 才用 hero）+ 4 种 hero 空间范式 → 图像与动效（`140ms-240ms` + `cubic-bezier(0.22, 1, 0.36, 1)` + 禁 `ease-in`）→ 反模式清单 → 交付前 checklist 与跨视口截图自检
- Trade-off：245 行常驻是昂贵内容；但它只在被激活时加载，**长度的代价被「按需加载」抵消**——这正是 README 主打的 context economics
- 可迁移性：**高** — 与 skill 格式无关，是纯文本规范

**决策 4：`research-visuals` 的减法路由**
- 问题：图像模型是**低保真文字渲染器**（拼写、单位、箭头方向、刻度会错）。让模型画定量图表 = 制造事实错误
- 方案：六路信息类型路由，图像模型永不接触文字与几何；HTML 路径用 `google-chrome --headless=new --force-device-scale-factor=2 --window-size=960,640 --screenshot` 做 2x 渲染，且**这就是「没有图像工具或 API key 时的 fallback」**
- Trade-off：牺牲「一键出图」的便利，需要写 HTML/SVG；换来每个数字都正确
- 可迁移性：**高**

**决策 5：`qa_capture.mjs` 用 Playwright + DOM 抽取 + 像素审计做闭环**
- 问题：对比度必须基于**渲染后的真实像素**，不是 CSS 里写的 `color` 值
- 方案：三视口（1440×900 / 1366×768 / 390×844，**只在两个桌面视口做对比度审计**）→ 走 `?screenshot=1&p=<0..1>` 确定性滚动 → 等 `#screenshot-ready` + `document.fonts.ready` + 2 rAF → **用 1×1 canvas 把任意 CSS 颜色（含 `oklch()` / `lab()` / `color(display-p3 ...)`）解析成 rgba**（两次哨兵色绕过 canvas 对未知颜色语法的静默 fallback）→ 从 DOM 抽可见文本 bbox + computed color + fontSize + fontWeight → **继承链上累积 opacity** → 跳过 `dialog:not([open])` 与 opacity < 0.25 的元素 → 主动检测 broken visible image → 转场边界在 `start-0.001 / start / 25% / 50% / 95%` 采样以抓「边界前闪现」→ `page.on('pageerror')` 收集运行时错误 → 产出 `qa_report.json`，失败 `exit(1)`
- Trade-off：强依赖 Playwright（需 `npx playwright install chromium`）；换来「提示词写了要求」升级为「渲染结果被机器证明满足要求」
- 可迁移性：**中-高**

**决策 6：6 份 manifest 手写同步版本号**
- 问题：多宿主分发要求每个宿主各有清单
- 方案：`plugin.json` / `.claude-plugin/{plugin,marketplace}.json` / `.codex-plugin/plugin.json` / `.cursor-plugin/plugin.json` / `.agents/plugins/marketplace.json` 各写一份 `version: "1.3.0"`
- Trade-off：**手工同步 = 必然漂移风险（无 CI 校验）**，换来零构建步骤。`.cursor-plugin`/`.codex-plugin` 用 `"skills": "./skills"` 指向目录而非枚举，是正确的「新增 skill 自动生效」设计；但 `keywords` 数组是枚举式的，新 skill 需手动补 keyword——**半自动**
- 可迁移性：**高**

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | demolab | gemini-skills（同厂） | anthropics/skills | openai/plugins |
|------|---------|------------------|----------------|--------------|
| Star | 10,984 | ~8,126 | ~212,000 | ~12,000 |
| 核心内容 | **方法论与品味**（研究、视觉、审美） | **事实性文档**（API 怎么调对） | 通用生产力工具箱（docx/pdf/pptx/xlsx） | Codex 插件目录，文档/用法导向 |
| 与规范的关系 | **采纳者** | 采纳者 | **制定者**（SKILL.md + frontmatter + 渐进式披露） | 采纳者 |
| 一手评测数据 | **有**（78/80、38-0-2、5/5、>90%、67%/75%） | 无（宣称 87%/96% API 正确率，指标不可比） | 无（212K star 但无需自证） | 无 |
| 内容体量 | 4 个垂直 skill，9,891 词 | 4 个 API 面 skill | 数十个通用 skill + `skill-creator` / `mcp-builder` / `webapp-testing` | 数十个，含 trust tier 分层 |
| 模型绑定 | **强**（Gemini 4 / Nano Banana 3） | 强（Gemini API） | 弱（模型中立） | 中（Codex） |

> 补充：真正空的赛道是「**有支付 rails 的 marketplace 层级**」——Anthropic、OpenAI、Google、Vercel 全都不给创作者付费；真正的竞品因此是「另一个官方 skills 仓库」而非「另一个 skill 市场」。

### 差异化护城河
1. **一手、可复现的盲测数据（最强）**——整个 skill 生态里最稀缺的东西。绝大多数仓库只有 README 口号，demolab 敢写「78/80 对比 38-0-2」「5/5」「0 视觉输出（正确弃权）」，**包括失败口径和弃权行为都披露**。
2. **领域工艺的细度**——RGBA 积分图去噪、WCAG 五重判据、边缘锚定检测、2x 无头浏览器渲染。这些通用 skill 作者不会写，也不值得写。
3. **Google 官方出品的信任背书 + 5 宿主分发覆盖**（Claude Code / Codex / Cursor / Antigravity / Context7）。

### 竞争风险
1. **生命周期风险最高**——skill 是模型行为的快照，模型进步即 skill 贬值。维护者 Philipp Schmid 自己的原则是「模型进步后就退役 skill」，并主张 **"don't ship a skill without evals"**。这意味着 repo 里最值钱的内容**可能恰恰是最短命的**：`deep-research` 与 `gemini-frontend-design` 编码的是 Gemini 4 当期的具体怪癖（米色/赤陶配色偏好、霓虹紫倾向）。
2. **模型绑定**——`gemini-frontend-design` 是针对 Gemini 4 的定向矫正，在 Claude Code / Cursor 里效果打折，「跨运行时」叙事因此打了折扣。
3. **触发率风险**——第三方复现已证实 skill「很少自动触发」，而 demolab 除了 description 里的反向条件外没有任何机制解决它。
4. **零散落、零评测基础设施**——没有 eval 目录、没有 CI、没有 versioned eval 集，README 的数字全部是手工维护的叙述，**无法复跑**。且已被指出「75% 胜率无公开测试方法」（[Sulat, 2026-11-25](https://news.sulat.com/2026/11/25/gemini-frontend-design-skill)）。
5. **生态污染**——ClawHub / skills.sh 上大量 AI 生成的未测试复刻（含 3.1% 凭据泄露风险）会稀释「官方 skill」的信号价值。
6. **官方文档不承认它**——coding-agents 文档只提 gemini-skills，意味着它随时可能被收编或弃置。

### 生态定位
**「厂商赞助的 craft 样板间」**。它不是基础设施（不是规范、不是注册表、不是 marketplace），不是产品（没有 API、没有 SDK、没有运行时），而是**「给你看专业工艺应该长什么样」的参考实现**——用 4 个 skill 展示「约束优先 / 职责分离 / 异常可收敛 / 输出可验证」四种方法论，附带公开的效果数据。

它的真正读者有两个：**用 skill 的开发者**（拿现成约束）和**写 skill 的作者**（拿范本）。其价值不完全在代码里，而在「**把不可言说的品味写成可判定的规则**」这个动作本身。

## 套利机会分析

- **信息差**：star 层面的套利空间**基本消失**——10.9K star / 2.2 个月，涨幅已发生且大部分被消化；且这是一次由官方账号 + 高影响力 DevRel 博主导流驱动的单次事件流量，不是自然口碑复利。**但存在一个反向判断**：`deep-research` 的方法论被大量中文技术博客独立拆解、翻译、再创作（如[这篇 97.5% 胜率的深度拆解](https://paooo.com/ai-tool/46165)），说明**「方法论复用价值」远大于「repo 本身的 star 价值」**——想抄作业的人不会从 10.9K star 里退却。
- **技术借鉴**：最值得抄的三样东西——① `gemini-frontend-design` 的反模式清单（可直接当团队前端评审 checklist）；② `check-contrast` 的五重判据（尤其「底部 30% 的 P20」和「bg_std」两条，通用 skill 作者写不出来）；③ `description` 内嵌反向触发条件（meta 层面的元数据设计法）。
- **生态位**：填补的是「**厂商模型品味的可移植封装**」这块目前无人认真做的地——`gemini-skills` 管事实、`anthropics/skills` 管通用生产力，中间这块「让 Agent 有品味」是空的。
- **趋势判断**：**Agent Skills 规范刚刚落地、多宿主分发通道同时成型、模型能力逼近「不写提示词也能用」的分水岭**——符合趋势。但 demolab 自身的护城河建立在「Gemini 4 的具体行为特征」上，**后发优势有限**：Gemini 5 发布时这些 skill 大概率要重写。它是「规范刚定」窗口的受益者，不是「模型换代」窗口的赢家。

## 风险与不足

1. **它不是软件，是提示词**——没有搜索后端、没有爬虫、没有证据库、没有引用校验器。所有预算与取消指令都是**建议性（advisory）**的，模型未必遵守。所有性能数字衡量的是「评委更喜欢这个文本」，**不是「事实更准确」**。第三方复现明确指出：skill **未提升简单事实准确率**，反而出现遗漏（DeepSeek 的图表漏掉了 Carbon 后续涨价）。
2. **并行 ≠ 独立**——多条研究轨经常引用同一篇上游新闻稿，reviewer 反复指出这一点。**这是 skill 方法论的结构性盲区**：而 Gemini 官方托管的 Deep Research Agent（66.09% F1 on DeepSearchQA）走的正是相反路线——受控、串行、可验证。
3. **零测试、零 CI**——`.github/` 下只有 CODEOWNERS（`@philschmid @osanseviero @fofr @markmcd`），**没有 workflows 目录**。`check-contrast` 的 WCAG 亮度 LUT、积分图去噪、alpha 混合重建都是纯函数、本可零成本测试，但 0 个 test/spec 文件。无 lint 配置、无 CHANGELOG、无 git tag（版本号只写在 manifest 里）、无 examples 目录（4 个 skill 均无 demo/复现入口）。
4. **11 处版本号手工同步无校验**——6 份 manifest 的 7 处 `version` 字段 + 4 个 skill 的 `metadata.version`，且语义不一致（manifest 版本是 skill 数量计数器，skill 版本恒为 "1.0.0" 从未随内容更新）。
5. **README 未区分 skill 的依赖档位**（正是开放 issue [#14](https://github.com/google-gemini/demolab/issues/14) 指出的）：`deep-research` 零依赖；`research-visuals` 需 Python 3 + GEMINI_API_KEY；`nano-banana-parallax` 需 Node ≥ 22 + `npm install` + `playwright install chromium` + GEMINI_API_KEY + API 配额。**「skill」这个统一抽象掩盖了从「零依赖提示词」到「需要 API key + 原生运行时 + 密钥」的全谱系依赖**，而 Agent Skills 规范本身目前不表达依赖信息。
6. **issue 维护力度与影响力严重不匹配**——对 11K star 的仓库只有 3 个开放 issue，其中命名冲突的 [#4](https://github.com/google-gemini/demolab/issues/4) 至今只有一条回复「OK」，无 label、无 milestone、无关联 PR。**README 里的评测数据是精心维护的，issue 区是被冷落的。**
7. **bus factor = 2**，无 roadmap、无维护承诺文档、无 SECURITY.md（尽管声明「not eligible for Google OSS VRP」）。
8. **有独立复核的反向证据**——盲测基线只测了「纯 Mermaid 输出」，因此 78/80 证明的是「**HTML/SVG + 无头浏览器 2x 渲染 + 透明图层**的组合管线优于纯 Mermaid」，**而非 Mermaid 普遍不行**；且「100% 准确率」只对应 5 个样本，小样本满分不可外推。取消卡死任务能降低尾延迟，但也可能遗漏关键分支。

## 行动建议

- **如果你要用它**：**只在你的主模型是 Gemini 4 时用 `gemini-frontend-design`**（它的规范是针对 Gemini 4 的行为特征定向矫正出来的，在别的模型上会打折甚至负迁移——Genevieve H 公开表示「Gemini 4 不加流行第三方设计 skill 时反而比加了更好」）。**`deep-research` 和 `research-visuals` 的方法论可以跨模型用**，因为预算控制、一手信源优先、异常收敛、代码/图像职责分工这四条原则不依赖特定模型——但要接受「它改善的是结构化与引用，不是准确率」。**务必在 `description` 里显式点名**（「Use the deep-research skill」），否则大概率不会自动触发。
- **如果你要学它**：重点看四个文件——① `skills/gemini-frontend-design/SKILL.md`（245 行反模式清单，可直接抄成团队规范）；② `skills/nano-banana-parallax/scripts/layer_pipeline.mjs` 的 `check-contrast` 与 `clean-rgba`（五重 WCAG 判据 + O(N) 积分图去噪，**最硬的技术内容在这里**）；③ `skills/nano-banana-parallax/scripts/qa_capture.mjs`（确定性 QA 钩子 + canvas 解析任意 CSS 颜色 + opacity 继承累积）；④ `skills/research-visuals/scripts/nb3.py`（零依赖 API 客户端 + 四级降级阶梯）。**不要学它的 CI/测试缺失**——`check-contrast` 的数学判据完全可测却零断言，是这个项目最可惜的地方。
- **如果你要 fork 它**：**先补三样东西**——① 抽出 `check-contrast` / `clean-rgba` / `nb3.py` 的 payload 构造做单元测试（都是纯函数，成本极低，收益极高）；② 加一个 CI workflow 做三件事：校验 11 处版本号一致、校验 skill frontmatter schema（`description` 非空 + 含排除条件 + 长度上限）、校验 `references/` 相对链接有效性；③ 把 README 的评测数字外置成 versioned eval 集 + 可复跑脚本，**否则「78/80」会随时间变成无法验证的传说**。更彻底的方案是把它改造成一个「skill 质量门禁」工具链，而不只是 skill 集合。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | [deepwiki.com/google-gemini/demolab](https://deepwiki.com/google-gemini/demolab)（访问返回 429，未确认收录） |
| Zread.ai | [zread.ai/google-gemini/demolab](https://zread.ai/google-gemini/demolab)（已收录，含贡献者传记页） |
| 关联论文 | [DeepSearchQA: Bridging the Comprehensiveness Gap for Deep Research Agents](https://arxiv.org/abs/2601.20975)（Google DeepMind / Google Search / Kaggle，2026-01-28）——`research-visuals` README 直接引用其 5/5 子集成绩；该论文诊断的三种失败模式（定量估算误差、工具调用限制、**停止条件判断失败**）恰好一一对应 `deep-research` 的三个设计点 |
| 在线 Demo | 无官方 playground。第三方免安装试用：Skillselion（`claude mcp add --transport http skillselion https://mcp.skillselion.com/mcp`）、[skillsplayground.com](https://skillsplayground.com)、[skills.sh 页面](https://skills.sh/google-gemini/demolab/deep-research)、`npx skills use "https://github.com/google-gemini/demolab" --skill "deep-research"` |

> **安装提示**（README 未写清，正是 issue #14）：`deep-research` 零依赖；`research-visuals` 需 Python 3 + `GEMINI_API_KEY`；`nano-banana-parallax` 需 Node ≥ 22 + `npm install` + `npx playwright install chromium` + `GEMINI_API_KEY`。

---

### 参考来源

- [Google Gemini team open-sources DemoLab agent skills — Zhidaily](https://zhidaily.com/en/issues/2026-12-26/8ce43c5a1e76)
- [盲测 40 个选题 97.5% 碾压 Mermaid！深拆 deep-research 与 research-visuals 工程架构](https://paooo.com/ai-tool/46165)
- [Gemini's deep research skill gives coding agents a research team — Sulat](https://news.sulat.com/2026/11/28/gemini-deep-research-skill)
- [Google's Gemini frontend design skill dates from 10 November, and its 75% win rate has no published test — Sulat](https://news.sulat.com/2026/11/25/gemini-frontend-design-skill)
- [Coding agents setup guide — Google AI Studio](https://aistudio.google.com/docs/coding-agents)（只提 gemini-skills，不提 demolab）
- [Agent Skills Directory: Every 2026 Registry Compared](https://fuseintelligence.org/agent-skills-directory)
- [About Contributors — zread.ai/google-gemini/demolab](https://zread.ai/google-gemini/demolab/6-about-contributors)
- [Philipp Schmid — personal site](https://www.philschmid.de/philipp-schmid)
