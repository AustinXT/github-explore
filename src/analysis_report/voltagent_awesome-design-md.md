# GitHub 推荐：134 份品牌设计说明书、13.5 万 star：8 个月填满 Google 的 AI 设计规范

> GitHub: https://github.com/voltagent/awesome-design-md

## 一句话总结

Google 2026 年 4 月把「设计系统」抢回纯文本（DESIGN.md 规范），VoltAgent 用 8 个月**抢占了语料层**——把 134 个知名品牌的设计语言抽成 134 份 AI 编码助手可直接读懂的说明书，顺手建起一条从免费语料到 39 美元/月订阅的**商业漏斗**。

## 值得关注的理由

**一、它抢的是标准，不是内容。** DESIGN.md 规范由 Google Labs 于 2026-04-21 开源（Apache-2.0，npm `@google/design.md`），至今仍标 `alpha`，官方语料只有一个「Heritage」示例。这个仓库创建于 2026-03-31——**比规范开源早三周**，等于在语料真空期抢跑，8 个月后手握 134 份语料、13.5 万 star、1.48 万 fork。规范还没定稿，语料位先被占了。

**二、这是全网唯一被官方工具链验证过的品牌设计库。** 我用 Google 官方 linter 逐个跑完全部 134 份文件：**结构上 133 份通过、1 份（`design-md/monday/`）有 2 处 error 级断链**；并且用官方 `export` 实测能把 stripe 的 token 导出成 Tailwind v4 `@theme` CSS 变量与 W3C DTCG 格式。这不是「随便写写的 markdown」，是真正按规范对齐过的交付物。

**三、它同时也是一份公开的失败案例，值得当反面教材读。** 同一套 linter 也给出了难看的数据：**134 份文件没有一份是零 warning 的**，其中 **87 份（64.9%）至少有一处 WCAG 对比度不达标**（共 317 处失败，约占 4,044 个组件条目的 7.8%）；README 与 CONTRIBUTING.md 都承诺的 `preview.html` / `preview-dark.html` 预览页，**仓库里实际有 0 个**；且 CONTRIBUTING.md 明文写着不接受新品牌的 DESIGN.md PR。这三点叠加，构成了「速度换标准」的完整代价清单。

## 项目展示

![Awesome DESIGN.md 主视觉](https://cdn.voltagent.dev/awesome-repo/logo.json.svg)
*仓库主视觉 banner。仓库本身零图片文件，所有视觉资产都托管在作者自有的 `cdn.voltagent.dev` 上——这本身就是「开源语料 + 自有 CDN 商业位」分工的一个缩影。*

![Website Starter Kit 引流横幅](https://cdn.voltagent.dev/awesome-repo/website-starter-kit-banner-dark-0315e5f9c1.png)
*README 中部最大的引流位，指向 `getdesign.md/website-starter-kit`——为 vibecoder 提供的带鉴权、支付、App 流程的完整落地页脚手架，标价 249 美元一次性。*

![DESIGN.md Pro 模板预览 · 模块化落地页](https://getdesign.md/designer/templates/modular-landing-v2/previews/card-trio.webp)
*从 DESIGN.md token 约束到可交付页面的形态示例：同一套 token 驱动出的三个页面变体。Pro 档共 100 套网页模板 + 22 套 App 模板 + 36 套幻灯片模板。*

![DESIGN.md Pro 模板预览 · 品牌工作室](https://getdesign.md/designer/templates/brand-studio-v2/previews/card-trio.webp)
*品牌工作室方向模板。免费档只有 2 套网页模板——免费与付费之间的产品落差，正是这个漏斗成立的前提。*

![Linear 品牌设计预览](https://cdn.getdesign.md/catalog/linear/thumb.webp)
*商业站目录里按品牌渲染的实际效果。注意：这类可视化预览在开源仓库里没有对应物——仓库只交付纯文本，效果必须靠站内渲染或 agent 生成才能看到。*

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/voltagent/awesome-design-md |
| Star / Fork | 134,910 / 14,836（fork 率 11.0%，异常高）/ Watcher 490 |
| 代码行数 | 0 行可执行代码；内容体量 **81,344 行** Markdown（134 份 DESIGN.md，平均 607 行/份，4.2 MB） |
| 文件数量 | 134 份 `DESIGN.md` + 83 份品牌目录引流桩 README + 根 README（300 行） |
| 项目年龄 | 8.2 个月（2026-03-31 建仓，2026-12-03 仍在提交） |
| 开发阶段 | 低维护（71 commits；4–5 月贡献 74.6%；8 月、11 月零提交；近 30 天仅 2 次） |
| 贡献模式 | 单人主导（`necatiozmen` / `Necati Özmen` 合计 60/71 = 84.5%） |
| 热度定位 | 大众热门（GitHub 全球 #84–#150 量级；2026-12-05 仍在 Trending 日榜 #13、周榜 #5） |
| 开放 Issue / PR | 303 / **0**（PR 通道实质关闭） |
| License | MIT（Pro 版另附 `getdesign.md License` 与免责注释行） |
| 质量评级 | 结构一致性 **优秀** / 规范符合度 **优秀** / 可追溯性 **较差**（仅 43/134 带来源标注）/ 无障碍 **较差** / CI **无** / 测试 **无** |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

作者是 **VoltAgent**——一家做 AI Agent 工程平台的公司，2025-02 建号，4,393 关注者，24 个公开仓库，旗下有开源 TypeScript Agent 框架 `VoltAgent/voltagent`（11,066 star）与商业可观测性控制台 VoltOps。

这个仓库的主维护者是 Necati Özmen（两个拼写账号 `necatiozmen` / `Necati Özmen` 合计 84.5% 的提交），另有 Omer Aplak（VoltAgent 创始人）、Doan Bac Tam、Doyup Lee 零星参与。需要指出的是：仓库里残留的 `origin/add-50-design-md`、`origin/update-links`、`origin/docs/readd-launchkit-banner` 等分支，经核验作者全部是 VoltAgent 内部成员——**不是社区尝试走 PR 未果，而是维护者自己的工作分支**。

### 问题判断

作者看到的是一个**真空窗口**。Google 2026-03-18 在 Stitch 里引入 DESIGN.md 概念，4 月 21 日才把规范与 CLI 开源，且至今标 `alpha`。规范刚发布、官方无语料、社区无共识——**谁先把语料填满，谁就在事实上定义了这个格式的标准**。

时机判断的精准度可以直接从时间线读出来：仓库创建于 2026-03-31，比规范开源早 3 周；而 Google 的官方 linter 是在 4 月之后才有的，仓库却已经能把 134 份文件全部对齐到规范——这意味着维护者是**倒着规范做的**：先抓取、先结构化，再对着官方 linter 反复收敛。

### 解法哲学

**「Markdown 是 LLM 最读的格式」——这是整个项目的技术论点。** README 的原话是：「It's just a markdown file. No Figma exports, no JSON schemas, no special tooling.」设计系统长期由 Figma + Style Dictionary + JSON schema 主导，那套体系需要工具链、需要 CI、需要解析器，agent 读不动。本项目把载体换成 Markdown，让 agent 用最自然的方式消费。

在此之上有三条明确的取舍：

1. **简单优于完整**：刻意不做 Figma 集成、不做 JSON schema、不自建 linter（直接用 Google 的 `npx @google/design.md`）。
2. **Git-native 优于导出物**：交付物就是仓库里的 `.md` 文件本身，可 diff、可 PR review、可版本化，`git clone` 即可用。
3. **开放语料 + 封闭体验**：134 份文件本体 MIT 全开源，但 83 个品牌目录附带的 README 是 5 行引流桩——「Design system details have been moved to: getdesign.md/{brand}/design-md / You can also view previews, dark mode examples, and download options on getdesign.md.」预览、暗色模式、下载全部留在付费站内。

### 战略意图

这是 VoltAgent 商业矩阵的**顶层漏斗**，不是核心产品。同组织的仓库矩阵高度一致：`awesome-openclaw-skills`（54,124）、`awesome-agent-skills`（37,841）、`awesome-claude-code-subagents`（26,959）、`awesome-codex-subagents`（6,596）、`awesome-claude-design`（4,795）、`official-design-md`（541）。本仓库以 134,910 star 断层居首。

完整漏斗（价格已实测确认）：

| 层级 | 内容 | 价格 |
|---|---|---|
| 开源仓库 | 134 份 DESIGN.md，MIT | $0 |
| getdesign.md Free | **135 份** DESIGN.md（几乎就是仓库镜像）+ 2 套网页模板 | $0/月，1 席位 |
| Private DESIGN.md | 为任意网站生成专属说明书，含明暗双主题 + 浏览器预览，邮件交付 | **$39 一次性**（原价 $59） |
| Pro Individual | **513 份** DESIGN.md + 100 网页模板 + 22 App 模板 + 36 幻灯片模板 + 254 启动视频 + 46 动态背景 + Canvas 实时编辑 + MCP + 发布 + 商用许可 + 3,000 AI credits | **$39/月** |
| Pro Team | 同上 + 共享工作区 + 角色权限 + 每席位 4,000 credits | $39/席位/月 |
| Starter Kit | 私有 DESIGN.md + 带鉴权/社交登录/角色的生产级代码库 | **$249 一次性**（原价 $299） |

年付 38% off、季付 15% off、另有一次性买断的 lifetime 档；AI credits 额外包从 10 美元起。

**最关键的一环是 $39 一次的私有定制**——因为仓库拒收新品牌 PR，社区最想要的那些品牌（Cloudflare、Ant Design、shadcn/ui）恰恰补不上，于是需求被导流成付费定制订单。这是「守门人悖论」的直接变现。

另有一个容易被忽略的细节：getdesign.md 部署了 `/.well-known/search?q=` 端点，页面 `<meta name="agent:instructions">` 明确写着「Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.」——**商业站已经为 AI 代理检索做了架构适配**，这不是 2024 年那种「SEO 给爬虫看」的思路。

## 核心价值提炼

### 创新之处

**1. 纯文本设计系统的双层结构：YAML frontmatter（机器层）+ Markdown prose（语境层）**

只有散文则 token 不可被工具消费；只有 YAML 则丢失「为什么这样用」的语境，agent 无法判断边界（何时该用 pill 按钮、何时不该加阴影）。双写让**一份文件同时喂给官方 linter 和 LLM**，不需要维护 `.md` + `.json` 两套——避免了双份文件必然的漂移。

实测可消费性（用官方 CLI）：

```bash
npx @google/design.md export design-md/stripe/DESIGN.md --format css-tailwind
# → --color-primary: #533afd; --color-ink: #0d253d; ...

npx @google/design.md export design-md/stripe/DESIGN.md --format dtcg
# → $schema: https://www.designtokens.org/schemas/2025.10/format.json
```

**新颖度 4/5 | 实用性 5/5 | 可迁移性 4/5**

**2. token 引用语法 + 「never inline hex」契约**

全仓库的引用统计（实测）：`{colors.*}` 19,049 次、`{typography.*}` 8,101 次、`{rounded.*}` 6,764 次、`{spacing.*}` 3,455 次、`{component.*}` 396 次，合计 **37,765 次 token 引用**。124 份有 components 块的文件中，只有 3 份在 components 内残留内联 hex。

换来的是单一事实源：agent 改一处品牌色即全局生效，且 token 本身可被 diff、可被 PR review。代价有三——agent 需多跳解析（先读定义再解析引用）；token 名一旦改名等于破坏所有引用；而**自造 token 名跨品牌不可通用**（第三方审计实测中位合规度只有 7 个推荐名里的 1 个，大量 `ink` / `canvas` 这类品牌私有命名）。

**新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5**

**3. 「Known Gaps」把提取不确定性写进交付物**

44 份文件带 `## Known Gaps` 章节，逐条写明没抓到什么、为什么没抓。airbnb 那份写得很具体：

> **Hover state colors:** intentionally not documented per the global no-hover policy — Airbnb's actual `:hover` styling for property cards is a subtle elevation lift, but precise extraction is unreliable.
>
> **Loading states / skeleton screens:** not visible on the extracted surfaces.
>
> **Map view styling:** the search-results map uses Mapbox-tinted tiles with custom Rausch markers; not captured here.
>
> **Sub-brand palettes:** Luxe (`{colors.luxe}`) and Plus (`{colors.plus}`) are documented as tokens, but their full sub-system lives on separate sub-domains and is not captured here.

绝大多数同类项目只输出「看起来完整」的内容。让 agent 明确知道哪些是**观测到的**、哪些是**推测的**，是罕见的工程诚实，也是这套交付物最值得继承的一条。

**新颖度 4/5 | 实用性 4/5 | 可迁移性 5/5**

**4. Iteration Guide = 一份写给 agent 的使用契约**

不是给人看的 changelog，而是行为规约。apple 那份：

> 1\. Focus on ONE component at a time. Reference its YAML key directly (`{component.product-tile-dark}`).
>
> 3\. Use `{token.refs}` everywhere — never inline hex.
>
> 4\. Never document hover. Default and Active/Pressed states only.
>
> 6\. The single drop-shadow (`rgba(0, 0, 0, 0.22) 3px 5px 30px`) is reserved for product photography only.

这本质是把 prompt engineering **文档化、产品化**，比任何自然语言描述都更可执行。

**新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5**

**5. 三段式法律风险对冲：Inspired 措辞 + 化名 + 免责注释行**

命名策略三档并存：真名（`Figma-design-analysis`、`Notion-design-analysis`、`Anthropic Analysis`）、加后缀（`Chase Inspired`、`Deloitte Inspired`、`Dell 1996 Inspired`）、完全化名（`Stripi`=Stripe、`Supabaze`=Supabase）。24 份文件的描述以「An inspired interpretation of X's design language」开头。50 份 Pro 文件全部额外携带：

```yaml
analyzedBy: getdesign.md
license: "getdesign.md License — https://getdesign.md/license"
# Third-party analysis, not affiliated with Anthropic. Keep the analyzedBy and license lines when copying or sharing this file.
```

README License 段亦声明「We do not claim ownership of any site's visual identity」。**新颖度 3/5 | 实用性 4/5 | 可迁移性 5/5**

### 可复用的模式与技巧

| 模式 | 说明 | 适用场景 |
|---|---|---|
| **Token 引用 + 禁止内联契约** | 单一事实源、diff 友好、改一处全局生效 | API 契约、组件库文档、prompt 模板库、多语言文案 |
| **机器层 + 语境层双写** | 同一文件同时满足 linter 与 LLM | 任何「既要人读又要机读」的规范 |
| **Known Gaps 自曝章节** | 把生成式交付的不确定性显式化，防止下游把推测当观测 | 逆向工程、自动摘要、自动代码迁移、数据抽取管道 |
| **Iteration Guide 作 agent 契约** | 把 prompt engineering 固化为文档规范 | AI 生成 UI、代码生成、内容生产 |
| **负向声明（no-hover）** | 主动划定「不记录什么」，比穷举「记录什么」更抗噪 | 从静态快照反推动态系统 |
| **Inspired + 化名 + 免责三件套** | 无授权提取第三方品牌风格的合规结构 | 风格库、素材库、爬虫归档 |
| **开源语料 + 站内体验 + 付费生成三级漏斗** | 用语料做流量、用体验留站、用定制生成收费 | 「内容可开源、体验不可开源」的平台 |
| **扁平命名空间目录 + 外部 linter 兜底** | 不自建 schema 文件，用权威外部工具保证合规 | 规范语料库、规则集、提示词库 |

### 关键设计决策

**决策 1：用 token 引用而非内联 hex**
- 问题：agent 生成 UI 时若内联 hex，改一次品牌色需全文替换；散文与 token 双写必然漂移。
- 方案：frontmatter 定义 token，其余一律 `{colors.primary}` 引用，Iteration Guide 明文禁止内联。
- Trade-off：换来单一事实源与可 review 性；代价是 agent 需多跳解析、token 名必须稳定、跨品牌 token 名不合规（1/7）导致自动化断点。
- 可迁移性：**高**

**决策 2：YAML frontmatter + Markdown prose 双写**
- 问题：只写散文不可被工具消费，只写 YAML 则丢失语境。
- 方案：frontmatter 承载 colors / typography / rounded / spacing / components 五段机器层；正文承载 Overview / Do's and Don'ts / Responsive Behavior / Known Gaps 语境层。
- Trade-off：换来同源双读；代价是双写漂移风险无人校验，且 frontmatter 复杂度膨胀（nuxt 单份即 27 色 / 19 字号 / 61 组件）。
- 可迁移性：**高**

**决策 3：`version: alpha` 与 `DESIGN.md Pro` 双轨**
- 问题：一次提交 50 份文件不可能质量齐平，统一版本号会掩盖分层。
- 方案：74 份 `alpha`（3–10 月产出，含 Known Gaps）+ 50 份 `DESIGN.md Pro`（**全部来自 2026-12-03 的单个 PR #482**，均值 692 行 vs alpha 556 行，+24%）。
- Trade-off：换来明确的质量与商业分层；代价是仓库内两套互不兼容的正文骨架——10 份用官方编号式标题（`1. Visual Theme & Atmosphere` …… `9. Agent Prompt Guide`），124 份用改名版——**README 描述的 9 段表格其实只对应那 10 份，与 97% 的实际内容不符**。
- 可迁移性：**中**（同一仓库双轨需要极强维护纪律，本仓库已产生漂移）

**决策 4：「Known Gaps」自曝缺口**
- 问题：从公开 CSS 反推的提取天然不完整（作者自己在 Issue #42 承认首版只覆盖桌面端）。
- 方案：44 份文件逐条列出未覆盖部分。
- Trade-off：换来显式的置信度边界；代价是分布不均（44 份有、90 份没有，读者无法判断「没有 Known Gaps」意味着「无缺口」还是「未做自审」）。
- 可迁移性：**高**

**决策 5：「An inspired interpretation」+ 化名策略**
- 问题：直接用真名声称「这是 XX 的设计规范」有商标与虚假背书风险。
- 方案：三分命名 + 24 份 inspired 措辞 + 50 份 Pro 版免责注释行 + README 免责声明。
- Trade-off：换来法律风险对冲；代价是**同一语料库里三种策略并存**，用户搜「Stripe」搜不到 `Stripi`，README 用真名、文件名用别名，检索体验割裂。
- 可迁移性：**高**

**决策 6：93% 品牌目录 README 仅为引流桩**
- 问题：真正的产品体验（预览、暗色、下载、编辑）必须在站内。
- 方案：83 个品牌目录附 5 行 README 指向 `getdesign.md/{brand}/design-md`；README 主清单中 83 个品牌链接指向 getdesign.md、仅 50 个指向仓库内文件，另有 1 个指向 `getdesign.md/request` 的下单入口。
- Trade-off：换来**漏斗闭合**；代价是 GitHub 上的「可自助使用」属性被削弱，用户 clone 仓库得不到 README 承诺的预览体验。
- 可迁移性：**中**

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | awesome-design-md | google-labs-code/design.md | oh-my-design | design-md-chrome | awesome-ios-design-md |
|------|---|---|---|---|---|
| 角色 | **语料库 + 商业漏斗** | 规范本体 + 官方 CLI | 语料 + CLI 分发 + 质量分级 | 自动抽取扩展 | 移动端语料 |
| Star | **134,910** | 29,566 | 651 | 3,250 | 660 |
| Fork 率 | **11.0%** | 8.1% | 7.7% | 10.7% | 6.7% |
| 语料量 | 134 份 | 1 份示例 | 500+ 份 | 无限（按需） | 200 份 |
| 生产方式 | 人工策展（AI 辅助） | — | 人工策展 | **浏览器自动抽取** | 人工策展 |
| 质量分级 | alpha / Pro 两档 | — | **有分级评分** | — | — |
| 质量可验证性 | **官方 linter 可复现** | 官方 linter | 自评，不可验证 | 不可验证 | 不可验证 |
| 场景 | Web 品牌 | 格式规范 | 任意 agent 安装 | 任意站点即时 | 移动 App |
| 商业化 | MIT 免费 → $39/月 | 无 | 免费 | 无 | 无 |

### 差异化护城河

**生态护城河，没有技术护城河。** YAML + Markdown + 引用语法这三件套任何人都能一周内复制；真正的壁垒是三样已经建好的东西：

1. **134,910 star + 4,393 组织关注者**构成的获客漏斗；
2. **8.2 个月建立的先发位置**——规范仍标 alpha，语料位一旦占住，后来者要重建同样的规模极难；
3. **133/134 通过官方 linter** 带来的第三方可复现合规背书，这是新玩家拿不出来的信任资产。

11.0% 的 fork 率（同赛道第二名 10.7%，普通 awesome-list 通常 2–4%）说明语料被**真实复制进项目**，而不是只被收藏。

### 竞争风险

三条路径，且最危险的是前两条同时发生：

1. **自动抽取路线**（`design-md-chrome` 3,250 star、Tailkits DESIGN.md Studio）：成本更低、覆盖任意站点。人工策展的优势是能写出「hover 的微妙抬升不可靠」这类自动管线写不出的判断；劣势是 134 份耗时 8 个月，而自动抽取能覆盖长尾。
2. **工具化 + 质量分级**（`oh-my-design`）：500+ 份带质量评分 + 一条命令装到 Claude Code / Codex / Cursor / OpenCode。本仓库的「分级」只有 alpha / Pro 两档，且 Pro 档全部来自单一 PR、**没有逐份质量评分**——这正是本仓库最大的短板。
3. **Google 官方推出语料库**：直接占据规范权威位，本仓库退回「第三方精选集」。

### 生态定位

「Agent 时代 `.md` 协议层」的一环——与 `AGENTS.md`（怎么构建）、`CLAUDE.md`（agent 指令）、`SKILL.md`（能力包）、`SOUL.md` 并列，把「界面应该长什么样」这一维补齐为**可分发的纯文本契约**。

在整个生态里，它的位置是**规范消费端的最大语料库 + 商业漏斗顶端**，而不是规范制定者（那是 Google Labs）。

## 套利机会分析

- **信息差**：**不存在被低估**——它已是这个细分赛道的绝对第一，star 溢价充分反映。但存在一个**反向信息差**：真正的价值不在 star，而在它作为「刚发布 alpha 规范的语料抢占战」的完整样本。8 个月 134 份、单 PR 灌 50 份、11% fork 率、MIT 免费 → $39/月漏斗——这套打法可被复制者以更高质量打败。
- **技术借鉴**：最该抄的三样是**格式契约**（frontmatter 五段 + `{token.refs}` 引用 + Known Gaps + Iteration Guide）、**审计轨迹**（Source pages 来源标注与抓取时间戳）、**Agent 契约**（Iteration Guide）。最该补的三样是：**接 CI 跑 linter**、**每份文件保留来源与时间戳**（让语料可老化管理）、**跨品牌 token 名映射表**（解决 1/7 合规度导致的自动化断点）。
- **生态位**：占据「规范消费端 + 商业化闭环」，避开与 Google 的工具层正面竞争，做互补层。
- **趋势判断**：仍在增长但已明显减速。星标轨迹（star-history 采样）：4 月约 0 → 5 月约 15K → 6 月约 50K → 7 月约 85K → 8 月约 105K → 12 月约 130K→134,910。项目自身 trending 快照也印证了三次回捞：2026-07-09 日榜 #4（99,136 star）、2026-09-01 日榜 #12（112,405）、**2026-12-05 日榜 #13（134,529）**。最后一次回捞恰好发生在 2026-12-03 单 PR 加入 50 份 Pro 版之后两天——**内容投放 → 回流量**的因果链可以直接观测到。技术趋势成立（Google 亲自下场 + 8 个月内挤进 15+ 个有意义的仓库），但赛道已从蓝海转红海，语料规模不再是差异点，质量可验证性才是。

## 风险与不足

**一、对比度缺陷会诚实地被 agent 复现。** 用 Google 官方 linter 全量实测：**87/134 份（64.9%）至少有一处 WCAG AA 对比度失败**，共 317 处，占 4,044 个组件条目的 7.8%；47 份完全无对比度问题。另有 2 份文件存在某个组件的 `textColor` 与 `backgroundColor` 解析为同一个 token 的情况——**agent 会忠实复现这个错误**。最严重的是 `mintlify`（18 处）、`airbnb`（15 处）、`minimax`（13 处）。

第三方独立审计（agentcraft，2026-11，84 份文件 + 1,438 组对比）给出了同向结论：77 组（5%）低于 4.5:1，33/71 文件（46.5%）至少一处失败，3 份文件文字色背景色同 token。**值得注意的分歧**：官方 linter 在我这次全量实测中的失败率（64.9%）高于第三方审计（46.5%）——因为官方 linter 检查的是所有声明了 `textColor` + `backgroundColor` 的组件对，口径更全。

**二、最新的一批文件质量并未改善，反而更差。** 按 `version` 分组实测：

| 批次 | 份数 | 平均 findings/份 | 有对比度失败的文件 | 有 broken-ref 的文件 | 有孤儿 token 的文件 |
|---|---|---|---|---|---|
| alpha（3–10 月） | 84 | 20.5 | 49 (58.3%) | 30 (35.7%) | 70 (83.3%) |
| **Pro（2026-12-03 单 PR）** | 50 | **14.3** | **38 (76.0%)** | 10 (20.0%) | **49 (98.0%)** |

Pro 批平均 findings 少了 30%、断链少了近一半，但**对比度失败的文件比例反而从 58.3% 升到 76.0%，孤儿 token 从 83.3% 升到 98.0%**。第三方审计只覆盖了 3–10 月的旧批次——**新批次从未被独立审计过，而它的问题更集中**。

**三、治理缺口。** `.github/` 下只有 `FUNDING.yml` 和一个 issue 模板，**没有 workflows 目录**——官方 linter 从未接入任何 CI。仓库内**不存在任何抽取脚本**，也没有 `schema.json` 或格式定义文件，格式契约完全靠「134 份文件彼此对齐」加外部权威维持。而 CONTRIBUTING.md 却要求社区「Fix incorrect hex values, missing tokens, or weak descriptions」——**要求社区修正一个没有任何机制能判定对错的东西**。

**四、PR 通道实质关闭引发的守门人悖论。** CONTRIBUTING.md 明写：「We cannot accept DESIGN.md pull requests to maintain the quality of the existing collection.」303 个 open issue 绝大多数是求补品牌的请求单，社区又无法自行填补。社区最想要的恰好是有官方规范可查、最容易做到高保真的品牌（Cloudflare #131、shadcn/ui #247、Ant Design #376）——需求被完整地导向了 $39 一次的私有定制。

**五、文档承诺跑在实况前面。** README 的「Each site includes」表格承诺 `preview.html` + `preview-dark.html`，CONTRIBUTING.md 甚至要求「Update the `preview.html` and `preview-dark.html` if your changes affect displayed tokens」——**仓库内 `preview*.html` 数量为 0**。134 个目录中 51 个只有 `DESIGN.md`，83 个是 `DESIGN.md` + 5 行 README 引流桩。索引本身也漏了一份：`design-md/slack/DESIGN.md`（482 行，frontmatter 名为「Slacc-Inspired-design-analysis」）在仓库里存在，**但 README 全文没有出现 Slack**——24 KB 的品牌文件在索引中完全不可见。

**六、单点维护 + 批量投放的脆弱性。** 84.5% 的提交集中在一个人两个账号名下；无 tag、无 Release、无 CHANGELOG；11 月零提交；2026-12-03 一个 PR 一次灌入 50 份文件，无分批校验。**若 curator 精力转移，仓库将进入零更新但 star 数持续的僵尸化状态**——考虑到它已是 13.5 万 star 的头部资产，这是最现实的长期风险。

**七、法律与信任风险。** 提取自 134 个真实品牌的视觉身份，虽有 inspired 措辞与免责行，但命名策略三档并存、README 一律用真名，仍存在商标与虚假背书争议。Issue #388 记录了 getdesign.md 域名被 DNS 污染的事件——**开源语料的可信度最终绑定在一个商业域名的安全上**，而 DNS 层社区毫无控制力。

**八、生成式交付的固有缺陷。** 库中没有任何一份文件是品牌方发布的官方设计系统（对比：VoltAgent 另有 `official-design-md` 仓库，明确只收公司自己发布的官方 DESIGN.md）。这些是从公开 CSS 反推的**观察性提取**，覆盖度受限于当时抓取的页面类型（作者在 #42 中自己承认首版只覆盖桌面端）。任何「像素级匹配」的说法都需要打这个折扣。

## 行动建议

**如果你要用它：**
- **适合**：给 AI 编码助手一个「品牌基调」起点，尤其是 greenfield 项目——第三方审计的 A/B 实验显示，给 DESIGN.md 后 agent 生成的调色板命中率从无品牌时的 9%、仅给品牌名时的 25%，跃升到 **100%**，品牌字体 18/18 全中。
- **不适合**：已有成熟组件库/MCP 的团队。Atlassian 生产实测显示 DESIGN.md 是**最贵**的选项（7.21M token vs MCP 3.75M）且**上下文覆盖最低**（~30% vs ~80%），agent 还会重造已有组件。
- **用之前先跑一遍官方 linter**，别把有对比度问题的 token 直接喂给 agent：先跑 `npx @google/design.md lint design-md/<brand>/DESIGN.md`，至少要确认没有 `contrast-ratio` 级别的 warning。
- **记住它是快照不是活连接**。需要最新设计规范，走 MCP / Figma Code Connect；需要零配置、可版本化、能进 prompt 的静态约束，用 DESIGN.md。两者并存是正解，不是二选一。
- **成本提醒**：中位文件约 7,050 token，会让每次生成多花约 2.8 倍（实测 18 次运行 $0.147 vs 无品牌条件 $0.052）。

**如果你要学它：**
- **优先读**：`design-md/apple/DESIGN.md`（最完整的 Known Gaps + Iteration Guide 范例）、`design-md/airbnb/DESIGN.md`（Known Gaps 写得最细，列出了 hover / loading / 地图 / 子品牌四类未捕获项）、`design-md/stripe/DESIGN.md`（frontmatter 里带完整渐变网格与 `tnum` 表格数字排版细节）。
- **抄格式，不抄组织方式**。真正值得继承的是：frontmatter 五段骨架、`{token.refs}` 引用语法、Known Gaps 章节、Iteration Guide 契约、Source pages 溯源。134 个平铺目录 + 单 README 的组织方式不值得抄——它的一致性只靠复制粘贴维持。
- **补上它没做的三件事**：CI 跑 linter、每份文件保留 Source pages 与抓取时间戳（让语料可老化管理）、提供跨品牌 token 名映射表（解决中位合规度 1/7 导致的自动化断点）。

**如果你要 fork 它：**
- **最值得做的是加质量闸**。接 CI 跑 `npx @google/design.md lint`，把 `contrast-ratio` 设为 error——这一条就能把 64.9% 的失败率压到 0，而且成本几乎为零。
- **其次是补齐追溯链**。目前只有 43/134 份带来源标注，Pro 批次里只有 19 份带 `source:` URL。加上抓取时间戳，这份语料就能支持「品牌改版后哪些 token 过期了」这类真实需求。
- **可以做跨品牌 token 名映射层**。中位合规度 1/7 意味着跨品牌自动化不可靠——但这恰恰是它目前没占的位置，而它比「再收集 100 个品牌」值钱得多。
- **不要做的是**：再堆品牌。除 `google-labs-code/design.md`（规范与工具）、`kwakseongjae/oh-my-design`（工具化与质量分级）、`bergside/design-md-chrome`（自动抽取）之外，目前没有人同时占住「多语料 + 高质量可验证 + 工具化」三格——而这个空位靠的不是数量。

### 知识入口

| 资源 | 链接 |
|------|------|
| 规范本体 | [google-labs-code/design.md](https://github.com/google-labs-code/design.md)（29,566 star，Apache-2.0） |
| 官方 CLI | [npm `@google/design.md`](https://www.npmjs.com/package/@google/design.md) v0.4.0（lint / diff / export / spec） |
| 规范文档 | [stitch.withgoogle.com/docs/design-md/specification](https://stitch.withgoogle.com/docs/design-md/specification/) |
| DeepWiki | [deepwiki.com/VoltAgent/awesome-design-md](https://deepwiki.com/VoltAgent/awesome-design-md)（持续返回 429，无法确认是否收录） |
| Zread.ai | [zread.ai/VoltAgent/awesome-design-md](https://zread.ai/VoltAgent/awesome-design-md)（已收录） |
| 关联论文 | 无——这是工程实践协议，不产出研究成果 |
| 在线 Demo | 无独立 demo；等效入口为 [getdesign.md/design-md-pro](https://getdesign.md/design-md-pro)（Pro 建造器，98 套模板）、[getdesign.md/{brand}/design-md](https://getdesign.md/stripe/design-md)（逐品牌页）、[getdesign.md/.well-known/search?q=](https://getdesign.md/.well-known/search?q=stripe)（给 agent 用的检索 API） |
| 独立第三方审计 | [agentcraft.dev：84 份文件对照 Google 规范 + 54 次 Claude Code A/B](https://agentcraft.dev/en/blog/design-md-files-2026-11) |
| 批判性评测 | [MNM Review: awesome-design-md — Your AI's mood board](https://make-no-mistakes.outpost.ninja/t/mnm-review-awesome-design-md-your-ais-mood-board) |
| 官方 linter 实测 | `npx @google/design.md lint <file>` — 本文全部对比度与断链数据均由此产出，可复现 |
