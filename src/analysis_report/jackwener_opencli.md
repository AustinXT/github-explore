# GitHub 推荐：8 个月 32k stars：OpenCLI 把登录态网站变 CLI

> GitHub: https://github.com/jackwener/opencli

## 一句话总结

一个把「已登录的网站」编译成「Agent 可确定性调用的命令行」的开源项目——Chrome 扩展复用登录态、本地 daemon 桥接、编译期生成站点适配器，运行期零 LLM token。

## 值得关注的理由

1. **它不是又一个浏览器 Agent 框架，而是把「网站」变成「命令」的编译器**：171 个站点（微博、小红书、抖音、B 站、知乎、Twitter、LinkedIn……）被封装成 1,226 条确定性命令，AI 编码 Agent 一次调用直接拿到结构化 JSON，不必看截图、不必推理、不烧 token。
2. **作者把数据库查询引擎的方法论整套搬了过来**：列式快照投影、查询计划式 YAML pipeline、单写者租约、连接池 + 令牌桶准入、编译期生成 + manifest 同步门禁——这是全项目最值得抄的部分。
3. **「命令即规格」的自愈协议值得单独研究**：网站改版导致适配器失效时，它导出结构化 trace 证据包、锁定可改文件范围、用 fixture 做验证 oracle、最多重试 3 轮，并明确禁止「为了让测试通过而放宽断言」。

## 项目展示

![OpenCLI Star History](https://star-history.dera.page/svg?repos=jackwener/opencli&type=Date)

OpenCLI 的 star 增长曲线：3 月底约 9.1k，4 月中 15.6k，8 月初 23.5k，12 月初 32.7k——8 个月从 0 到 32k，是浏览器自动化赛道近一年增长最快的中文项目。

> 本项目几乎没有视觉素材：README 唯一的图片就是上面这张 star 曲线（另有 NiuProxy 赞助商 logo）。这是 CLI 工具的典型调性——所有说服力都放在文字、命令和代码上，官网 [opencli.info](https://opencli.info/) 同样以文本为主。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/jackwener/opencli |
| Star / Fork | 32,740 / 3,295（open issues 370） |
| 代码行数 | 328,902（JavaScript 64.9%, JSON 18.2%, TypeScript 16.3%） |
| 项目年龄 | 8.8 个月（2026-03-14 创建） |
| 开发阶段 | 密集开发（近 30 天 25 commits，近 90 天 121 commits） |
| 贡献模式 | 独立开发为主（321 位贡献者，但 `jackwener` + `jakevin` 是同一人两个身份，实际自产占比约 96%） |
| 热度定位 | 大众热门（browser automation 赛道头部，star 数在 browser-use / agent-browser / playwright-mcp 之后位列第四） |
| 质量评级 | 代码[优秀] 文档[优秀] 测试[充分] |

**代码量的真实构成**（容易被 328,902 这个数字误导）：站点适配器 `clis/` 约 22 万行（占 67%，含 443 个测试文件），真正的手写内核只有约 5.8 万行——`src/` 2.76 万行实现 + 2.23 万行测试、`extension/` 0.4 万行实现 + 0.37 万行测试。**这是一个「宽度」而非「深度」的项目**，评估它该问的是「接一个新站点要多久」，而不是「代码有多少行」。

## 作者视角：为什么存在这个项目

### 创始人/作者背景

jackwener（另一个身份 jakevin），杭州，GitHub 账号 9.4 年，Apache 顶级项目 **Arrow / DataFusion / Doris 的 PMC 与 Committer**——这是一个标准的**列式查询引擎 / 分布式查询引擎**背景。个人主页写着 "AI Agent Engineer"，Twitter 25.9K 粉丝，单条推文报价 $250，产品发布贴拿到过 12 万+自然流量。

更关键的是他的**前作序列**：twitter-cli（3,054 star）→ xiaohongshu-cli（2,769）→ bilibili-cli（1,184）→ opencli（32.7k）。每一个都是「单站点 CLI 封装」，每个都要重写一遍认证、DOM 解析、输出格式化。OpenCLI 本质上是**把这三个脚本的公共部分抽出来，再乘以 174 个站点**——这解释了一切：为什么 `clis/` 有 1,322 个实现文件而内核只有 27,610 行 TS。

### 问题判断

作者看到的是一个被整个行业忽略的错位：**Web 的价值绝大部分沉淀在登录态里**（小红书的个性化推荐、Twitter 的时间线、LinkedIn 的招聘数据），但所有主流工具都假设「操作网站 = 从零登录」。

现有方案的代价被作者写进了 `docs/guide/agent-browser-alternative.md`：

| 现有方案 | 代价 |
|---|---|
| browser-use（123k star） | 每步动作都烧 token，且 LLM-per-action 不确定性让结果无法复现 |
| Playwright MCP（40.8k） | 要么手动导出 `storage_state`，要么把账号密码塞进 MCP server |
| agent-browser（55.9k） | 能浏览，但没有站点知识，每次都要 Agent 现场推理「这个页面哪些字段值得抓」 |
| firecrawl / crawl4ai（218k / 88.7k） | 云端爬取，只能碰公开页，完全触达不到登录态 |

**时机**：三个条件同时成立——Chrome MV3 的 `chrome.debugger` API 稳定了（不必自建 CDP 客户端）；Claude Code / Cursor 这类 Agent 工具让「给 Agent 提供 CLI」成为一个独立品类；作者自带的 25.9K 粉丝渠道提供了冷启动分发。

### 解法哲学

核心一句话：**确定性优于智能**。

`docs/design/browser-agent-runtime.md` 反复强调 "Both browser primitives and adapter commands execute without built-in LLM inference."，以及一条很少有人敢写的原则："Prefer one reliable primitive over three brittle workarounds."

更罕见的是他**明确写下了「不做什么」**，这在同质化竞争中极少见：

- **不抄** Playwright 的 test runner / assertion DSL / trace viewer / route-HAR
- **不抄** agent-browser 的命令泛滥（broad command sprawl）
- **不把**自由文本的自然语言 `act` 作为主接口
- **不做**一次性的 `browser choose` magic 命令（推迟，且要求做成「thin deterministic helper for common combobox/listbox/menu patterns」）

这是**混合模型而非纯 Agent**：已知站点零成本，未知站点有原语兜底。第三方评测也给出同样判断（"混合模型而非纯 agent"）。

### 战略图景

**genuinely open + 边缘变现，不是 open-core 分层。**

- 无付费墙、无企业版、无 API key 体系，npm 包完整 Apache-2.0
- `publishConfig.provenance: true`，v2.0.2 起走 GitHub Actions OIDC 的 **npm Trusted Publishing**，发布流程校验 tarball、签名与 provenance
- 变现方式：README 顶部的 NiuProxy 赞助位、独立的 **OpenCLIApp** 桌面应用（托盘 UI，负责安装/诊断/更新/browser-login keepalive/Web→Markdown）、以及作者个人的流量变现
- 4 个 Agent skill（`npx skills add jackwener/opencli`）随 npm 包一起发布，保证用户装的 CLI 版本与 Agent 读到的 skill 文档永远一致

**一个值得注意的战略回撤**：2026 年 9 月几乎只有 1 个 commit，sitemap 知识库和 CLI Hub 被战略撤回（v2.0.0 changelog 明确列出移除），10 月 v2.0.0 才回归主线，11-12 月落到 25-27 commits/月 的稳定维护。这既说明作者有「砍功能求聚焦」的决断力，也暴露了单人主导项目的规划不确定性。

## 核心价值提炼

### 创新之处

按「新颖度 × 实用性 × 可迁移性」排序：

1. **级联 stale-ref 三级瀑布（exact → stable → reidentified）** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5
   `src/browser/target-resolver.ts`（714 行）把元素指纹拆成**强信号**（tag / id / testId）和**软信号**（role / aria-label / text），走三级匹配瀑布：`EXACT`（所有非空字段全等）→ `STABLE`（至少一个强信号仍在，软信号漂移也接受，返回 `stable` 警告但动作照做）→ `REIDENTIFIED`（原 ref 消失但指纹能**唯一**定位到另一个活元素，重新打上旧 ref 并上报 `match_level`）。三级全败才报 `stale_ref`。
   关键约束是**唯一性是硬性的**——"if two candidates match equally well, we refuse rather than silently pick the wrong one"。命中的层级通过 `match_level` 暴露给调用方，Agent 能知道「页面变了但动作成功了」。
   作者自承这是借鉴 browser-use 并**改进**了它（browser-use 的严格指纹相等会拒掉大量活页面，因为 SPA 重渲染会换文本和 role 却保留 id + testId）。

2. **Self-Repair 协议：命令即规格 + trace 证据通道** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5
   `designs/self-repair-protocol.md` 开篇是全项目方法论价值最高的一段："From first principles, the agent needs five things: 1. The failing command it just ran. 2. The structured error envelope from stderr. 3. The adapter source path. 4. Browser runtime evidence. 5. A verify oracle: re-run the same command. **The command itself is the spec. The trace artifact is the evidence channel.**"
   流程：失败 → `--trace retain-on-failure` 导出证据包 → 读 `summary.md` 的 front matter（带 `adapterSourcePath`）→ 改适配器 → 重跑验证 → 最多 3 轮 → 通过后经人工确认回流上游 issue。
   **范围锁定**：只允许改 `adapterSourcePath` 指向的文件，绝不碰 `src/`、`extension/`、`tests/`、`package.json`。

3. **「静默失败」静态审计 + baseline 增量门禁** — 新颖度 3/5 | 实用性 5/5 | 可迁移性 5/5
   `src/convention-audit.ts`（614 行）用 7 条规则扫适配器源码：`silent-column-drop`（返回了 `columns` 里没声明的字段）、`silent-clamp`（`Math.min(args.limit || 20, 50)` 这类静默截断）、`silent-empty-fallback`、`silent-sentinel`、`write-without-delete-pair`（`like` 没配 `unlike`）等。CI 用 baseline 模式：**只拒绝新增违规**，存量记在 `scripts/typed-error-lint-baseline.json` 里，并提示「Resolved baseline entries detected. Consider shrinking the baseline」。
   这实际上把**数据正确性检查从运行时前移到了静态检查**，成本降一个数量级。

4. **能力清单分页契约（`opencli list`）** — 新颖度 2/5 | 实用性 5/5 | 可迁移性 5/5
   171 个站点、1,226 条命令，怎么让 Agent 知道有什么？答案是把它做成 **API 而不是 CLI 惯例**：`opencli list [query] --site --limit --offset` 返回 `{ commands, total, nextOffset }`，细节用 `opencli <cmd> --help -f json` 单独取。分页游标 + 总数是 MCP / 工具目录设计的标准范式。

5. **跨进程统一 deadline 预算** — 新颖度 4/5 | 实用性 4/5 | 可迁移性 4/5
   `extension/src/protocol.ts`：`deadlineAt`（epoch 毫秒绝对时间）贯穿 CLI → daemon → 扩展三层，每层算自己的剩余预算 `deadlineAt - Date.now()`。注释解释了为什么不用相对 timeout："All hops run on the same machine, so every layer derives its remaining budget as `deadlineAt - Date.now()` — queueing and service-worker wake latency are absorbed instead of silently shrinking the innermost budget." 扩展的 CDP deadline 被刻意设得比 daemon 稍早，让**更具体的错误胜出**。

6. **站点 slot pool：连接池 + 令牌桶用于反风控** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 4/5
   `src/site-slots.ts`：每个站点 N 个**预热 tab**，命令运行期间独占一个 slot（读操作也算占用），admission 时还要满足距上次 grant 的抖动间隔。调度器是**纯状态、无 timer、无 I/O**，注入了 `random` 和 `now` 依赖，因此可完全单测。环境变量形如 `OPENCLI_SITE_SLOTS="xiaohongshu:1:1500-3000,weibo:2"`。

7. **观测双源并存 + 量化晋升门槛** — 新颖度 4/5 | 实用性 4/5 | 可迁移性 4/5
   DOM 剪枝引擎（`dom-snapshot.ts` 936 行，13 层剪枝：可见性剪枝 / SVG 折叠 / Shadow DOM 遍历 / iframe 提取 / bbox 父子去重 / paint-order 遮挡检测 / 属性白名单 / 表格 Markdown 化 / 增量 diff）与 AX 树快照（`ax-snapshot.ts`）并存，`--source dom|ax` 切换。作者不是靠感觉决定谁当默认，而是定义了判据："fixture pass rate, stale-ref recovery rate, manual SaaS results, adapter compatibility, and snapshot token size versus the current DOM snapshot"。

8. **鸭子类型跨副本错误识别** — 新颖度 3/5 | 实用性 4/5 | 可迁移性 4/5
   `src/errors.ts` 的 `toEnvelope` 用三特征鸭子类型判定 CliError-like，而非 `instanceof`："`instanceof` fails when the throwing module resolves a different copy of @jackwener/opencli (e.g. a plugin with its own node_modules) — those errors used to degrade to UNKNOWN and lose `hint`." 同时用 `exitCode` 是否为 number 排除 Node 系统错误（ENOENT 等 string code）。

9. **合成事件 vs 可信事件的默认反转** — 新颖度 3/5 | 实用性 5/5 | 可迁移性 5/5
   `src/browser/base-page.ts`（1,357 行）：默认走 CDP `Input.dispatchMouseEvent`（可信事件），DOM `el.click()` 降级为 fallback。返回值带三个诊断字段——`click_method`（`cdp` / `js` / `ax`，让 Agent 知道是不是不可信的 JS fallback）、`hit`（落点命中检测）、`retargeted`（从 `<svg>` 重定向到包裹 `<div>`）。作者在设计文档里自承了这个反转的来由：`el.click()` 会报成功但 UI 没变。

10. **「Empty ≠ Broken」的反误修判据** — 新颖度 4/5 | 实用性 5/5 | 可迁移性 5/5
    这是 Self-Repair 里最容易被忽略但最关键的一段。`skills/opencli-autofix/SKILL.md` 明确列出「反自动化伪装成 bug」的情形："`EMPTY_RESULT` — and sometimes a structurally-valid `SELECTOR` that returns nothing — is often **not an adapter bug**. Platforms actively degrade results under anti-scrape heuristics…… '0 results' from a search **is an answer**…… Only proceed if the empty result is reproducible across retries and alternative entry points."
    配套铁律："**Never relax `verify/<cmd>.json` fixtures to silence a failure.**…… Tighten the adapter so it produces correct values; do not loosen the fixture to accept the broken values." 唯一合法改 fixture 的理由是**站点自身变了形状**。

### 可复用的模式与技巧

按迁移价值排序（这些都可以直接搬到自己项目里）：

1. **命令即规格（Command as Spec）** — 把「要执行的命令 + 结构化错误 + 运行时证据 + 验证 oracle」四件套作为自愈 Agent 的输入 — 适用：[爬虫自愈， E2E 测试自愈， API 集成自愈， 配置生成器]
2. **有界自愈 + 范围锁定 + 验证不放水** — 最多 N 轮、只改指定文件、禁止为了让测试通过而放宽断言 — 适用：[AI 修代码类系统的安全边界]
3. **级联弱匹配（exact → stable → reidentified）** — 指纹拆强/软信号，多级瀑布 + 唯一性硬约束 + 命中层级对外可见 — 适用：[UI 自动化， 元素引用， RPA, 缓存失效重定位]
4. **纯状态仲裁器 + 依赖注入** — 并发正确性逻辑写成无 I/O 无 timer 的纯类，注入 `now`/`random` 做确定性测试 — 适用：[调度器， 锁， 限流器， 队列]
5. **写操作单写者租约（Single-Writer Lease）** — 按 （context, surface, session） 键的排他租约 + 活动 TTL 自过期 + 快速失败语义（可重试错误码）— 适用：[共享浏览器 tab, 共享文件， 共享外部账号]
6. **预热连接池 + 令牌桶准入** — N 个预热资源独占借用 + grant 间隔抖动 + 纯调度器 — 适用：[反风控 API 调用， 大规模爬取， 共享账号采集]
7. **静默失败静态审计 + Baseline 增量门禁** — 先记录存量，只阻断新增，并主动提示收缩 — 适用：[大规模同构实现， 遗留系统治理]
8. **证据包导出（Trace Artifact）** — 失败时导出「人/LLM 可读的 summary.md + 机器可读的 jsonl + 原始素材」三件套，summary.md 带 front matter 指向可修改的文件 — 适用：[任何自动化失败诊断]
9. **分级脱敏（Redaction by Structure）** — 按 header 名 / 字段名正则 / URL 参数 / 文本模式 / 深度与条目上限多层脱敏，而非单个大正则 — 适用：[日志系统， 调试包导出， LLM 上下文注入]
10. **绝对 deadline 跨跳预算** — 多跳链用绝对时间戳，各层算剩余预算，最内层 deadline 略短以便更具体的错误胜出 — 适用：[多跳 RPC, 事件驱动消费链]
11. **能力清单分页契约** — 目录查询返回 `{items, total, nextOffset}` 而非全量 — 适用：[agent 工具发现， 大型 CLI, MCP server 目录]
12. **两级观察源 + 量化晋升门槛** — 新旧观察实现并存，靠 fixture pass rate / token 成本 / 兼容性等量化指标决定是否切换默认 — 适用：[任何观察/渲染层的替换决策]
13. **可执行配置 + 就地指南（Adapter as Executable Config）** — 站点适配器是约 50 行的 `cli({...})` 声明 + 一个 `func`，注释里写清「为什么是这个选择」而非只写「做了什么」— 适用：[多站点集成， 领域适配层]

### 关键设计决策

#### 1. 三层进程架构：CLI → daemon → Chrome 扩展

- **问题**：Chrome 扩展不能被 CLI 直接调用（MV3 service worker 生命周期不持久、无 socket 能力）；而 Playwright 类工具要接管浏览器就意味着用户交出登录态或导出 cookie
- **方案**：CLI 通过 HTTP POST 到本地 daemon（`127.0.0.1:19825`），daemon 通过 WebSocket 把 `Command` 转发给扩展，扩展用 `chrome.debugger` 在用户的**日常 Chrome** 上执行
- **Trade-off**：牺牲了浏览器隔离（用户真实浏览器会被自动化动作影响，站点风控能识别出非常规浏览）、牺牲了 headless 便利性；换来的是**零凭证导出**——登录态根本没离开过浏览器
- **可迁移性**：**高**。任何「复用用户已有会话」的场景（企业内网 SaaS、银行、后台系统）都适用这套三段式

`src/daemon.ts`（776 行）的头注释里写了一份**五层纵深防御**，这是本仓库安全设计的核心：

```plain
1. Origin check — 拒绝非 chrome-extension:// 来源的 HTTP/WS
2. Custom header — 要求 X-OpenCLI 头（浏览器无法发送，除非走 CORS preflight，而 preflight 被拒）
3. Command 端点不发 CORS 头（只有 /ping 对扩展 origin 可读）
4. Body size limit — 1 MB 上限防 OOM
5. WebSocket verifyClient — 在连接建立前拒绝升级
```

并且绑 `127.0.0.1` 而非 `localhost`——注释点名「IPv6-preferring hosts （notably Windows） 会把 localhost 解析成 ::1，导致 ping 和 WebSocket 都打空（#2690, #2762）」。这种「踩过坑之后写进注释」的知识密度，是项目成熟度的强信号。

#### 2. CDP 方法白名单（21 个）

- **问题**：`chrome.debugger` 给了扩展完整的 CDP 能力。如果 `opencli browser cdp <method>` 透传任意方法，整个浏览器就是一个开放的 RPC
- **方案**：`extension/src/background.ts:2083` 的 `CDP_ALLOWLIST` 显式列出 21 个方法，分五组——Agent DOM context（11 个）、Native input（3 个）、Page metrics（4 个）、`Runtime.enable`（1 个，attach 所需）、Emulation（2 个）。特别注明 **`Runtime.evaluate` 不在白名单**，JS 执行走独立的 `exec` action
- **Trade-off**：新 CDP 能力需要改扩展（已发布扩展不能立即获得），换来可审计的攻击面
- **可迁移性**：**高**。所有「把浏览器自动化包成 CLI」的项目都该有这一层
- **已知技术债（作者自己记在文档里）**："It does not currently allow `DOM.describeNode`; AX subtree/iframe work must add that allowlist entry before depending on it."

#### 3. 统一 JSON 契约 + sysexits.h 退出码

- **成功**：`{ "ok": true, "data": ... }`
- **失败**：`{ "ok": false, "error": { "code", "message", "hint", "exitCode" } }` + 非零退出码
- **退出码遵循 sysexits.h**：`0` 成功 / `66` 空结果 / `69` 服务不可用 / `75` 超时 / `77` 需认证 / `78` 配置错误 / `130` 中断
- 日志走 stderr，stdout 只有机器可读结果（follow 模式用 JSON Lines）；`src/errors.ts` 定义 12 个类型化错误子类
- **一个细节值得学**：「空结果」是一等错误（exit 66），不是「成功但数据为空」——从 Agent 视角这是正确选择，因为「空」通常意味着站点形状变了
- **Trade-off**：牺牲一点人类友好（默认输出是 JSON 不是表格），换来 Agent 零解析成本

#### 4. 依赖选择：为什么只有 9 个运行时依赖

```plain
@mozilla/readability  — 文章正文提取
acorn                 — AST 解析（browser network 的静态端点发现）
cli-table3            — 表格输出
commander             — CLI 框架
js-yaml               — YAML（pipeline / 配置）
turndown + gfm        — HTML → Markdown
undici                — HTTP 客户端（精确 pin 到 7.30.1）
ws                    — WebSocket（daemon ↔ 扩展）
```

没有 puppeteer、没有 playwright、没有 zod、没有 axios、没有 lodash、没有框架。**这不是省依赖洁癖，是架构约束的结果**：不能有 puppeteer/playwright，因为它们会接管浏览器，破坏「复用用户日常 Chrome + 登录态」这一核心前提；不能有 zod，验证逻辑要么手写要么用类型系统。

`undici` 被**精确** pin 到 `7.30.1`（不是 `^7.30.1`），注明 "Updated undici to 7.30.1 for published security advisories"——全仓唯一被精确锁版本的依赖，说明这里踩过安全坑。

`acorn` 值得单说：它用于 `opencli browser network --static` 的 **AST 端点发现**——从 bundle JS 里静态提取 API 端点，与抓到的网络请求交叉验证。这是「源码级发现 + 运行时证据」的双通道设计，比单纯 runtime capture 覆盖更多（尤其页面还没触发那个请求时）。

#### 5. `package.json` 的 14 个子路径 exports 说明什么

三层含义：**插件 API 面**（`/registry` 是适配器作者唯一需要的入口，`src/registry-api.ts` 是专门为动态 import 场景设计的防循环依赖薄 facade）、**能力面**（`/browser/cdp`、`/browser/page` 让第三方能复用底层原语而不必走 CLI 进程）、**内核可拆**（`/pipeline` 单独导出，说明 pipeline 被定位为独立可嵌入的引擎）。

### 作者视角的迁移：数据库背景如何塑造了 OpenCLI

这是整个项目最值得研究的部分——**把列式查询引擎 / 分布式查询引擎的方法论迁移到「把网站变 CLI」问题上**。至少五条明确的迁移：

| 数据库 / 引擎概念 | OpenCLI 的对应物 | 具体位置 |
|---|---|---|
| **查询计划** | YAML pipeline 算子流（`fetch`/`select`/`map`/`filter`/`sort`/`limit`/`intercept`/`tap`/`transform`/`download`） | `src/pipeline/executor.ts` |
| **零拷贝 / 列式投影** | 「一次快照，多次查询」的 13 层剪枝引擎 + `inferShape` 响应形状推断（≈ schema inference） | `src/browser/dom-snapshot.ts`、`shape.ts` |
| **事务隔离 → 单写者租约** | 写命令独占租约，键 `${contextId}␟${surface}␟${session}`，TTL 45s 活动自过期 | `src/session-lease.ts` |
| **连接池 + 令牌桶** | 站点预热 tab 池，admission 检查 slot 空闲 + 距上次 grant 的抖动间隔 | `src/site-slots.ts` |
| **编译期生成 + 零拷贝传输** | build 期生成 1MB / 1,226 条目的 `cli-manifest.json`，CI 有 diff gate 保证同步；运行期不扫描目录，按 manifest 索引 + lazy load | `cli-manifest.json` + `ci.yml` |

`session-lease.ts` 的注释把动机写得很清楚：

> "A long adapter write command (e.g. `chatgpt ask`, 10-20 min) is hundreds of short 'exec' round-trips against ONE persistent site session. When an outer agent times out and retries while the first process is still alive, both processes drive the same Chrome tab, multiplying renderer load"

解法是**单写者 + 租约过期**的数据库锁语义，租约键含 `contextId` 是因为同一站点名在两个 Chrome profile 下是两个不同浏览器，绝不能自我阻塞。第二个并发者快速失败（`SessionBusyError` → exit 75 TEMPFAIL），让脚本「稍后重试」而不是永久失败。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | **OpenCLI** | agent-browser | browser-use | playwright-mcp | firecrawl |
|------|---------|-------------|--------------|---------------|----------|
| Star 数 | 32.7k | 55.9k | 123k | 40.8k | 218k |
| 核心路径 | 站点适配器 + 浏览器原语 | 纯浏览器原语 | LLM-per-action | MCP 原生控制 | 云端异步爬取 |
| 复用登录态 | ✅ 扩展直连日常 Chrome | ⚠️ 需 `storage_state` | ❌ 独立浏览器 | ⚠️ 需自行维护 profile | ❌ 只能公开页 |
| 运行期 LLM 开销 | 零 | 零 | 每步都烧 | 每步都烧 | 零 |
| 站点知识层 | ✅ 171 个站点 / 1,226 命令 | ❌ 无 | ❌ 无 | ❌ 无 | ❌ 无 |
| 输出确定性 | ✅ 固定 JSON + sysexits 退出码 | ✅ | ❌ 非确定性 | ⚠️ | ✅ |
| 协议标准 | CLI + skill（自建） | CLI（自建） | Python API | ✅ MCP | HTTP API |
| 无头 CI | ⚠️ 需配 remote CDP | ✅ | ✅ | ✅ | ✅ |
| 反风控工程 | ✅ slot pool + 租约 + stealth | ✅ stealth | ✅ stealth + 隔离 | ❌ | — |
| 中文平台覆盖 | ✅ 40+ 本土站点 | ❌ | ❌ | ❌ | ❌ |

### 差异化护城河

1. **生态（最强，也最脆）**：171 个注册站点 / 174 个适配器目录、1,322 个实现文件、22 万行站点代码、443 个适配器测试文件。这是**时间和人力堆出来的资产**，不是技术壁垒——agent-browser / playwright-mcp 从零追平需要年级别的社区贡献。反过来说它极脆：核心作者一旦停止投入，站点改版会让它迅速腐坏。**Self-Repair 协议真正的价值就在这里——它把护城河的维护成本摊薄了。**
2. **架构与契约（中等）**：统一 `{ok, data}` 契约、sysexits 退出码、trace 证据系统、纯状态仲裁器、baseline 增量 lint。这些是好工程，但**都不是别人做不出来的**——playwright-mcp 完全可以补上。
3. **信任与安全（弱，且是最明显的短板）**：见下节。

### 竞争风险

- **最可能被替代的方向**：**Playwright MCP 若补上「复用日常 Chrome 登录态」**（Chrome 扩展 + MCP 协议本身不难做），会同时拿走 OpenCLI 的两大卖点，而 MCP 生态的分发能力是 OpenCLI 不具备的
- **agent-browser 若补上站点知识层**：作者已逐行读过其 Rust 源码并明确列了要借鉴的机制（AX 树观察、role/name stale-ref 重查、iframe-aware refs），说明它技术吸收能力很强
- **最不容易被替代的部分**：**中文本土站点覆盖**。小红书 / 抖音 / B 站 / 闲鱼 / 雪球 / 脉脉 / BOSS 直聘 的适配需要本地团队，海外项目不太可能投入
- **结构性风险（无法靠工程解决）**：站点风控。#1024（Boss 直聘调用一次即强制下线）、#610、#2553、#2445 同根因。OpenCLI 的核心前提「复用登录态」与「站点反自动化」是**根本对立**的，只能靠 slot pool + 抖动把触发概率压低

### 生态定位

OpenCLI 在整个技术生态中扮演的是**「Web 的 CLI 化层」**——位于「原始 Web」与「Agent 运行时」之间，把人类长期积累在浏览器里的两类资产（**登录态** 和 **领域知识**）转化成 Agent 可确定性消费的结构化接口。

它同时占据两个位置：**agent-browser 的替代路径**（自述，向下提供通用浏览器原语）和**爬虫的升级形态**（firecrawl + login，向上提供结构化站点命令）。

一句话概括它的位置：**「把人在浏览器里的操作知识，编译成 Agent 可执行的命令」**——这也正好回扣它「编译期生成 adapter、运行期确定性解释执行」的技术叙事。

## 套利机会分析

- **信息差**：star 数已经不是信息差了（32.7k，在赛道内属头部），真正的信息差在**方法论层**——「把查询引擎模式迁移到 CLI 工具」「命令即规格的自愈协议」「静默失败静态审计」这三件事在中文技术圈几乎没人系统讲过，但都有很强的可迁移性
- **技术借鉴**：`target-resolver.ts` 的级联 stale-ref、`session-lease.ts` 的单写者租约、`site-slots.ts` 的连接池 + 令牌桶、`convention-audit.ts` 的 baseline 增量 lint、`errors.ts` 的 sysexits + 三特征鸭子类型——**这五处可以原样搬进任何项目**
- **生态位**：填补了「AI Agent 操作登录态网站」这个空白——MCP 标准管的是「Agent 怎么调工具」，没人解决「Agent 怎么用你已有的登录态且不烧 token」
- **趋势判断**：npm 月下载量从 6 月 76k → 9 月 81k → 10 月 178k → 11 月 188k，**增速在 star 曲线放缓的同时反而在加速**——说明它从「被围观」进入了「被使用」阶段，这是好信号。风险在于作者是单人主导（实际自产占比约 96%），且 2026-09 的路线回撤说明规划存在不确定性

## 风险与不足

1. **安全故事整体缺章（最严重）**：daemon 那部分的纵深防御写得比多数同类项目都好，CDP / Chrome API 都有白名单、插件路径有包含性校验、trace 有结构化脱敏、npm 有 provenance——但**没有把「AI Agent 驱动高权限浏览器」当成独立威胁模型来处理**。具体缺口：
   - `opencli browser eval <任意 JS>`（`src/commands/browser.ts:1979`）**无任何确认门**。它等价于「以你当前全部登录态执行任意代码」——可读其他站点 DOM、发起任意网络请求、修改持久化状态。**这是整个攻击面最大的单点**
   - `opencli browser chrome call` 同样直通（方法在 18 个白名单内，但 `tabs.remove`、`windows.remove` 这类不可逆操作照样执行）
   - **308 个 `access: 'write'` 的适配器命令**（发推、发帖、关注、点赞、删除；按 `cli-manifest.json` 口径，另有 918 个只读命令）没有统一的破坏性操作确认机制
   - 无操作审计日志——trace 是**失败时才导出**的，成功的写操作不留痕
   - 扩展权限是 `debugger` + `tabs` + `cookies` + `host_permissions: <all_urls>`，等价于「这个扩展能读你所有站点的 cookie」，但没有最小权限论证文档；仓库里也**没有 `SECURITY.md`**
   - 没有域名白名单/黑名单机制，无法限制 Agent 只在允许的站点操作

   第三方评测（thetesserapress.com，2026-12-08）的核心批评「the safety story is missing」**在代码层面基本属实**：有防护但没有「故事」。对一个定位为「给 Agent 用的工具」的项目，这个缺口是结构性的——**它的正常使用者就是 Agent，而 Agent 是最容易被 prompt injection 驱动的执行者**。

2. **护城河极脆**：174 个适配器里没有一个是技术壁垒，全是时间堆的。作者一旦转向，站点改版会让它迅速腐坏（#2487、#31、#924 都是同一根因的变体）

3. **单人主导 + 规划不确定性**：321 位贡献者但实际自产约 96%；2026-09 几乎停摆一月、v2.0.0 一次性砍掉三个大 feature

4. **稳定性债后置**：fix 56% / feature 19% / refactor 2.5% / test 2.5%，近 200 条 commit 的 fix:feat ≈ 3.3:1。典型的「广度优先、稳定性债后置」

5. **仓库卫生瑕疵**：`extension/dist/background.js` 被误纳入版本控制（80 次修改）、`cli-manifest.json` 有 1MB 进 git、根目录有 `node_modules` 残留迹象

6. **无 eslint / prettier**：风格靠约定而非工具强制。取而代之的是三个领域特定的自研 lint——取舍本身合理（把 lint 从通用风格检查升级为领域正确性检查），但对外部贡献者是门槛

7. **对 Python 团队不友好**：Node 21+ 依赖 + 纯 CLI 心智模型，第三方评测点名了这个门槛

8. **无头 CI 场景弱**：Playwright MCP 在 CI 里跑 headless browser 是标准姿势，OpenCLI 需要装了扩展的图形 Chrome（虽有 `OPENCLI_CDP_ENDPOINT` 支持 remote/headless Chrome，但需自己配）

## 行动建议

- **如果你要用它**：适合「让 Agent 稳定地跑重复性的站点任务」——尤其是**你已经在那个站点登录了**、且任务需要**可复现的结构化输出**（进 CI 做回归断言）时。对比 browser-use，选 OpenCLI 的理由是成本结构和确定性；对比 playwright-mcp，选它的理由是零凭证接触和开箱即用的 171 个站点命令；对比 firecrawl，选它的理由是**能碰登录态**。
  但要记住它的天花板：**它解决不了站点风控**。#1024 那类「调用一次即强制下线」的问题属于结构性矛盾，slot pool 只是把概率压低。
- **如果你要学它**：重点看这七个文件——
  - `src/browser/target-resolver.ts`（级联 stale-ref 三级瀑布 + 唯一性硬约束）
  - `designs/self-repair-protocol.md` + `skills/opencli-autofix/SKILL.md`（命令即规格 + Empty≠Broken 判据 + fixture 禁放宽铁律）
  - `src/convention-audit.ts` + `scripts/typed-error-lint-baseline.json`（静默失败静态审计 + baseline 增量门禁）
  - `src/session-lease.ts` + `src/site-slots.ts`（纯状态仲裁器 + 依赖注入，可完全单测）
  - `src/errors.ts`（sysexits 退出码 + 三特征鸭子类型跨副本识别）
  - `src/observation/artifact.ts` + `redaction.ts`（证据包导出 + 分级脱敏）
  - `docs/design/browser-agent-runtime.md`（**逐行引用 agent-browser 的 Rust 源码行号**，示范了如何用读别人源码的方式指导自身架构演进）
- **如果你要 fork 它**：优先级最高的三个改进方向是——
  1. **补安全故事**：给 `eval` / `chrome call` / `access:'write'` 命令加统一的破坏性操作确认门 + 域名白名单 + 成功写操作的审计日志 + 一份 `SECURITY.md` 威胁模型
  2. **把适配器生产线开放出去**：现在 174 个适配器全是作者一个人的产物，#1758 暴露了「本地 clis / plugin / adapter eject / sites 四条扩展路径并存且缺统一组织化抽象」的问题——补一个统一的「站点包」抽象层，才能让社区真正接手
  3. **收敛适配器腐坏的维护成本**：Self-Repair 已经解决了一半（Agent 能自愈），另一半是 fixture 的规模化——为 `verify/<cmd>.json` 建立跨站点的公共断言库，让新适配器复用而不是从零手写

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | [deepwiki.com/jackwener/opencli](https://deepwiki.com/jackwener/opencli)（已收录，含 Overview / 安装 / 快速上手多页，基于 4475d4ef 提交，略滞后于 v2.0.3） |
| Zread.ai | 未收录（403 + Cloudflare CAPTCHA） |
| 关联论文 | 无（`site:arxiv.org` 零命中；有趣的反向事实：项目自带 arXiv / dblp / HuggingFace 适配器） |
| 在线 Demo | 无（架构 local-first，依赖本地 Chrome + daemon + 本人登录态，天然无法提供共享沙箱；注意同名干扰：OpenCLI.co 是 Khosla Lab 的 CLI 目录，与本项目无关） |
| 官方文档 | [opencli.info](https://opencli.info/) · [VitePress 文档站](https://opencli.info/docs/) · [llms.txt](https://opencli.info/llms.txt) |
| 竞品迁移指南 | [agent-browser-alternative.md](https://github.com/jackwener/opencli/blob/main/docs/guide/agent-browser-alternative.md)（含逐条命令对照表） |
| 设计文档 | [browser-agent-runtime.md](https://github.com/jackwener/opencli/blob/main/docs/design/browser-agent-runtime.md) · [self-repair-protocol.md](https://github.com/jackwener/opencli/blob/main/designs/self-repair-protocol.md) |
| 独立评测 | [OpenCLI Deep Dive](https://guancyxx.cn/en/blog/opencli-deep-dive-comparison)（2026-05-02）· [the safety story is missing](https://thetesserapress.com/articles/jackweneropencli)（2026-12-08） |
