# GitHub 推荐：13.8K 星标、310 个技能：把 AI 的「手感」写成可回归的数值契约

> GitHub: https://github.com/mengto/skills

## 一句话总结
DesignCode 创始人把 310 个「AI 时代的设计 SOP」写成 Agent 可执行的技能包，每个技能都带可运行 demo、精确复现 prompt 和**带具体数值的验收标准**——它不是 prompt 集合，而是「从模糊审美到可运行成品」的中间层。

## 值得关注的理由

1. **Agent Skills 生态里唯一覆盖「可执行实现层」的项目**：anthropics/skills 只有 18 个文档处理技能，ui-ux-pro-max 是 BM25 查表（产出文字建议），impeccable 是反 AI 味检测器（产出判定）。只有它同时做 3D 场景、浏览器游戏、程序化电影、落地页动效这四类**可运行实现配方**，且每个配方配 demo + 复现 prompt。
2. **把「手感」翻译成可回归的数值契约**：一个 Boss 投链被拆成 `windup: 0.98 / tracking: 0.39 / swing: 0.78 / hitAt: 0.23 / distance: 6.5`，全部派生自 `tickAt(seconds) = ceil(seconds*60)`，并由 `replay-rain-hollow.mjs` 断言三种防御的命中 tick 全部收敛于 **tick 73**。这是 prompt 工程做不到的事。
3. **全仓最高工程含量的部分藏在 scripts/（2587 行 Node）**：第三方 HTML 导入管线做了完整 SSRF/XSS 防线——IP 段黑名单、DNS 解析后校验、magic bytes 校验、14 条 CSP、`sandbox="allow-scripts"` 且刻意不给 `allow-same-origin`。这份「agent 时代内容导入安全规范」参考实现可能比技能本身活得久。

## 项目展示

![Exuvia 雨中机身 + Folvra 硬币交接 + Saltmere 海岸地图 + Cloud Pass 摩托骑行](https://raw.githubusercontent.com/MengTo/Skills/main/assets/landing-page-skills.gif)
README 首图：四个旗舰项目的成品合集（Three.js 场景 / 3D 交互 / 落地页动效）

![Aura Build superprompt 流程演示](https://raw.githubusercontent.com/MengTo/Skills/main/assets/aura-build-superprompt.gif)
「Video to Super Prompt」工作流：从一段视频反推出可复用的生成 prompt

![SCREENSHOTS 画廊封面](https://raw.githubusercontent.com/MengTo/Skills/main/SCREENSHOTS-preview.jpg)
160 个 demo 的缩略图墙入口（零构建、零 CDN，全部可本地跑）

![The Keywarden's hook against five defenses and distances](https://raw.githubusercontent.com/MengTo/Skills/main/agent-skills/game-development/game-bosses/assets/answers.svg)
最关键的一张图：五种防御 × 距离的**量化答案表**——把「手感」写成了规格

![Five poses and the correspondence between source frames and playable seconds](https://raw.githubusercontent.com/MengTo/Skills/main/agent-skills/game-development/video-to-animations/assets/retiming.svg)
源视频帧 → 可玩秒数的重定时对照表，解释「为什么不能整体等比加速」

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/mengto/skills |
| Star / Fork | 13,806 / 1,436（watcher 55） |
| 代码行数 | 126,833 行（JavaScript 52.0%、CSS 12.8%、HTML 11.7%、JSON 7.8%、Python 6.9%、SVG 6.6%）+ 62,233 行 Markdown |
| 项目年龄 | 10.7 个月（2026-02-03 创建，首个提交 2026-02-01） |
| 开发阶段 | 密集开发（270 commits，近 30 天 87 次，近 90 天 139 次） |
| 贡献模式 | 独立开发（主作者两个 Git 身份合计 99.2%，外部贡献仅 codex 2 commits） |
| 热度定位 | 大众热门（曾登顶 GitHub Trending HTML 类目 daily + monthly 双榜） |
| 许可证 | MIT |
| 质量评级 | 代码[优秀] 文档[优秀] 测试[不足] |

> 注：GitHub 官方语言统计显示 HTML 83.4%（被 `SCREENSHOTS.html` 284KB 与 160 个 demo 的 `index.html` 撑起），按行数计（tokei）实为 JavaScript 52.0% 主导。技能正文本身是 Markdown——**接近一半的代码行是自然语言指令**，这是「AI 技能内容仓库」而非应用工程的直接指纹。

## 作者视角：为什么存在这个项目

### 创始人/作者背景

Meng To，DesignCode 创始人与首席讲师（85 门课、122,975 学员），15.3 年 GitHub 账号历史，29 个公开仓库。仓库矩阵高度一致：Skills（13,806★）、threeui（7,897★）、complete-shelf（734★）、sylva（371★）、towers、sublevel-studio、seijaku——**清一色 HTML / Three.js / GSAP**。bio、company、location 全空，签名式地「只交付作品不写履历」。

这条路径决定了他的设计选择：他是**从「我刚做完的项目」里反向提取技能**的。README 的组织方式本身就是证据——每个技能都挂在具体作品名下（「Exuvia 的五个技能」「Rain Hollow 的三个技能」「Saltmere」），而不是挂在抽象分类下。技能来源是「我做的项目」，不是「我想象的技能」。

### 问题判断

作者判断的核心矛盾是：**AI 编程工具能写出「像样」的页面，但写不出「好」的设计与交互。**

好设计存在于设计师脑中的隐性知识——是 0.7s 还是 0.9s 的动效时长、追踪截断在 39% 还是 50%、钩索射程 6.5m 还是 5m。这些数字无法用提示词表达，模型只能给出「做得高级一点」这种**无法验收**的描述。

时机是 2026 年初，**三个条件同时成立**：（1） 编码 agent 已能稳定产出可运行前端；（2） 模型不再需要被教怎么写代码，只缺「写什么」——作者自建 `codex/html-to-interaction-prompts` 把「已有 HTML 拆成可复用交互 prompt」，说明这阶段已经过了「教语法」；（3） 已有 DesignCode 付费闭环 + 122,975 学员池，技能库是课程的前置免费层。

### 解法哲学

README 明写四条 Philosophy，每一条都是**排他性选择**——每个都对应着一条竞品路线，作者主动拒绝了：

| Philosophy | 含义 | 明确不做 |
|---|---|---|
| Prompts are assets | 提示词要像代码一样被版本化、分发 | 不做一次性 chat 答案 |
| Specs beat vibes | 用具体数值替代形容词 | 不做风格推荐/查表（拒 ui-ux-pro-max 路线） |
| References beat paragraphs | 长解释外流，SKILL.md 只留可执行步骤 | 不写百科全书式技能 |
| Skills are operating procedures | 技能是 SOP（何时用/先做什么/默认参数/常见坑/验收检查） | 不做检测器（拒 impeccable 路线） |

关键判断在于他选了「做」而非「查」或「判」。理由很硬：查表和检测的产出都是**描述性**的——「用冷暖对比」没法变成代码；而他的产出是**参数化配方**（`yPercent: 110 → 0`、`duration 0.7s–0.9s`、`stagger 0.025s–0.045s`），可以直接粘进 agent。

另一个值得学的取舍是**Token 分层协议**：`SKILL.md` 均值 93 行，只留可执行步骤；长文外流到 `ARTICLE.md`（仅 3 个）或 `references/`；`REFERENCES.md` 强制 links-only 且带验证日期戳（「Checked 29 Nov 2026.」）。牺牲自包含性，换来 SKILL.md 能直接进任何 agent 的 prompt 窗口而不被截断。

### 战略意图

**开源即课程引流，是漏斗的最上层。** README 开篇即「At DesignCode, I teach courses on using AI tools to build apps and games」，末尾 commit 直接加课程链接。链条是：技能库 → 学员用 Codex 做项目 → 课程教授完整工作流 → 需要时回技能库查配方。

MIT license + 183 个 `agents/openai.yaml`（含 `default_prompt` 直接写「Use $rain-on-controls to...」）说明目标是**被 Codex 插件市场/CLI 自动发现**，而不是靠人读 README。

目前是 genuinely open（MIT、完整内容、无付费墙），但 Issue #14「官方 Claude Code / Codex plugin」暴露了商业化意图——作者想做官方 plugin 入口。而 superpowers、impeccable、ui-ux-pro-max 全都抢占了 plugin marketplace，**#14 是这个项目最紧迫的战略缺口**。

## 核心价值提炼

### 创新之处

按新颖度 × 实用性排序：

1. **时序契约的可执行化**（新颖度 5/5，实用性 4/5，可迁移性 4/5）
   把「投链手感」拆成三层可验证的定量契约：（a） 追踪只锁前摇的 39%（0.98s），之后玩家可跨越判定线——即「commit 早于 contact」的游戏数值原则；（b） 源视频 frame 60@24fps = 2.5s，若压到攻击长度接触点会晚 17 帧，正确做法是先钉住关键 pose（0.98 + 0.23 = 1.21s）再让前摇与回弹各自变速；（c） 三种防御（5m / 6.5m / 2m）但**命中 tick 全部收敛于 73**。`replay-rain-hollow.mjs` 用 hold/step/gate 三种输入跑同一场景并断言三种 outcome。README 里那句「A passing example is evidence about the example. Verify the real encounter separately.」是全仓最诚实的一句话。

2. **像素级锚点 rubric + 消融实验的审美 CI 闸门**（新颖度 5/5，实用性 3/5，可迁移性 4/5）
   `3d-wood-lighting-scorecard` 定义 8 个评分项 × 26 个**带三点锚点的子指标**（`grainContrast: 0.006 / 0.022 / 0.05` = 3 分/6 分/9 分，线性插值 + clamp）；`scorecard.mjs` 用 playwright-core headless 截图 → `metrics.js` 像素分析 → **消融实验**（`setAll(false)` 测 flat baseline，再逐层打开测 drop，drop < 0.5 的层不标记为 hurt）→ 低于 `--target` 则 exit 1。把「这个技能真的能被复现」变成客观判据。

3. **第三方 HTML 的沙箱化导入管线**（新颖度 4/5，实用性 5/5，可迁移性 5/5）
   `sync-neuform-skill-demos.mjs`（944 行）从第三方站点批量抓 HTML 导入为 demo——这是把不受信任的外部内容直接送进 agent 上下文并提交进仓库。四层硬化：`isBlockedIp()` 拦 127/10/192.168/169.254 元数据端点/::1/fd00::；`assertSafeRemoteUrl` 强制 HTTPS + DNS 解析后校验 IP + host 白名单；`manifestUrl()` 剥离 query/fragment 防 token 泄漏；`hasExpectedMagic()` 校验 magic bytes 防扩展名伪装；`hardenImportedHtml()` 剥 `<base>`/`<iframe>`/`javascript:` 并注入 14 条 CSP；`buildSandboxedDemo()` 用 `<iframe sandbox="allow-scripts">` + srcdoc 且**刻意不含 `allow-same-origin`**；资产经 `postMessage` + base64 → Blob → createObjectURL 注入并在 `pagehide` 回收；`source.json` 存 provider/ranking/html sha256/security_profile。

4. **内容寻址的 vendored runtime 去重**（新颖度 4/5，实用性 4/5，可迁移性 5/5）
   runtime 文件名是 `runtime-${sha256(url).slice(0,12)}-${name}.js`——**哈希的是 URL 不是内容**，因此同一 CDN URL 在全仓只落地一份（实测 9 个 runtime 文件服务 38 个 demo，同一 three-min.js 被 24 个技能共享）；manifest 内另存 `sha256(bytes)` 做内容完整性。「用 URL 哈希做去重、用内容哈希做完整性」是通用 vendor 策略。

5. **PROMPT.md 三段式复现契约**（新颖度 3/5，实用性 5/5，可迁移性 5/5）
   172 个 demo 统一 `## Minimal prompt` / `## Recreate the demo` / `## Remix prompt` 三段结构；校验器断言 prompt ≥120 词、必须含 `$<slug>` 触发词、三个标题齐全。自由格式的 prompt 无法自动校验，模板化才有可机器消费的复现资产。

6. **程序化生成的拓扑验证 + 验证器自测**（新颖度 3/5，实用性 4/5，可迁移性 5/5）
   `floor.test.mjs` 对 5 主题 × 8–42 房间 × 4 seed 序列做属性测试（700 个生成楼层），且**故意注入缺陷**（孤立 tile、窄化路径、断裂采样、重复边、坏房间）验证 verifier 确实会抛错——即测试 validator 本身。

7. **两套互斥的可验证性范式并存**（新颖度 4/5，实用性 4/5，可迁移性 4/5）
   同一仓库按领域选验证策略而非强行统一：web-design（117 技能 / 100 demo）走「浏览器成品 + 截图 + 复现 prompt」；game-development（52 技能 / **1** demo）走「纯 Node 逻辑模型 + `node --test`」；illustration（15 技能）走 `lint.mjs` SVG 契约校验；procedural-film / video-editing / workflow（29 技能）**零验证**。

### 可复用的模式与技巧

1. **Prompt 分层外流协议** — SKILL.md 只留可执行步骤 + 长文外流 + REFERENCES 强制 links-only + 验证日期戳 → 适用：任何需要控制 token 预算的 agent 知识库
2. **零构建零 CDN 单文件 demo 作为测试夹具** — HTML 全内联 + 零外部引用（实测 153/160）+ 本地引用存在性校验 + 逃逸目录检测 → 适用：需要确定性验证的 agent 产出回归
3. **URL 哈希去重 + 内容哈希校验的 vendor 策略** → 适用：vendored 第三方依赖
4. **第三方内容导入前的四层硬化**（URL 白名单 + IP 段黑名单 + magic bytes + CSP/sandbox/剥离）→ 适用：任何 agent 抓取网页 → 转为仓库产物的流程
5. **领域参数冻结为常量 + 固定步长模拟 + 输入表驱动断言** — `Object.freeze` 参数集 + `tickAt()` 派生时钟 + hold/step/gate 三输入 → 适用：时序敏感的动画/战斗/音视频
6. **三点锚点 rubric + 消融实验的客观评分** — `[v@3, v@6, v@9]` 线性插值 + 逐层 ablation 测 drop → 适用：视觉/渲染/音频质量的 CI 化
7. **手写二进制头解析替代第三方依赖** — 20 行 JPEG SOF 解析器替代 image-size 库 → 适用：零依赖工具链
8. **规格即提交信息** — commit message 写成规格变更陈述（如「Protect shifted dialogue and route each proposed cut as a single decision」）而非「fix bug」→ 适用：内容/规则型仓库，可让 git log 直接当 changelog
9. **生成器 + 校验器配对的自验证测试** — 故意注入缺陷断言 verifier 抛错 → 适用：任何程序化内容生成器（地图/关卡/UI 布局）
10. **软契约 + 可选载荷的资产单元** — 必需文件极少，可选载荷按需挂载 → 适用：大规模资产库（但要接受 39 种目录变体的治理成本）

### 关键设计决策

1. **决策：demo 即测试夹具（零构建 + 零 CDN + 单文件）**
   - 问题：agent 的产出是代码，代码需要回归；但 demo 一旦依赖 npm/CDN 就无法被确定性验证
   - 方案：每个 demo 是单文件 HTML，CSS/JS 全内联，无框架无构建无 node_modules；实测 160 个中 153 个零外部引用、**0 个带远程 `<script src>`**；`validate-skill-demos.mjs` 用 Node 内置 `vm.Script` 做语法检查，用正则做语义检查（doctype/viewport/恰好一个 h1/main landmark/reduced-motion 回退），并断言所有本地引用目标真实存在且不逃逸 demo 目录
   - Trade-off：单文件限制了大 demo 的可维护性（最大 demo 达 2.4MB）；换来的「确定性」是**静态确定性**（不执行浏览器），运行时正确性靠不上它
   - 可迁移性：**高**

2. **决策：preview.jpg 作为「视觉一致性闸门」**
   - 问题：demo 能跑不代表截图与设计意图一致
   - 方案：校验器**手写 JPEG SOF 解析器**（`readJpegDimensions`，零图像库依赖）读取尺寸，强制 ≥1200×700、≤2MB，且与全仓首个 preview 的宽高**漂移不得超过 2%**
   - Trade-off：2% 阈值意味着不同浏览器/DPR 下重截会误报（实测 3 个 threejs-* demo 因 2400×1371 失败）；换来批量视觉产物的一致性
   - 可迁移性：**中高**

3. **决策：导入即加固（供应链安全管线）**
   - 问题：从第三方站点批量导入 HTML 是把不受信任内容直接送进 agent 上下文
   - 方案：见上文创新点 3 的完整四层防线 + sha256 溯源清单
   - Trade-off：沙箱化改变了原页面语义（部分第三方页面在 sandbox 下行为不同）；换来导入的第三方 HTML 可以安全进入 agent 上下文
   - 可迁移性：**高**

4. **决策：数值契约替代形容词**
   - 问题：「手感好」无法验收，agent 也不知道是否达标
   - 方案：见上文创新点 1
   - Trade-off：这些数字是从作者自己的游戏里提取的，**换场景必须重标定**；换来可被 replay 脚本复现的时序契约
   - 可迁移性：**高**

5. **决策：软契约而非强制模板（39 种目录组成）**
   - 问题：310 个技能 × 强制统一模板 = 巨大维护面；模板化又容易诱导灌水
   - 方案：契约只写在 `CLAUDE.md` 的「Folder contract」，硬性要求极少——`SKILL.md` 必需（310/310，frontmatter 仅 name + description，license 只有 5 个）；`agents/openai.yaml` 183/310；`demo/` 160；`references/` 87；`scripts/` 79；`assets/` 133；`style.json` 14；`ARTICLE.md` 仅 3
   - Trade-off：结果是一软契约 + 310 种退化实现，**39 种不同的目录组成**，无法用统一 lint 覆盖；换来内容多样性不被模板压死
   - 可迁移性：**中**

6. **决策：按领域选验证范式，而非统一测试**
   - 问题：浏览器 demo 和纯逻辑模型无法用同一套测试表达
   - 方案：web-design 用「看得见的成品」，game-development 用「跑得通的模型」，illustration 用 lint 契约
   - Trade-off：`validate-skill-demos.mjs` 只索引 `demo/index.html` 存在的技能——**52 个 game-development 技能完全在质量闸门视野之外**；换来的是每个领域都能有真正贴身的验证
   - 可迁移性：**中高**

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | MengTo/Skills | anthropics/skills | ui-ux-pro-max-skill | pbakaus/impeccable | obra/superpowers |
|------|---------|--------|--------|--------|
| Stars | 13,806 | 211,470 | 169,044 | 130,364 | 343,084 |
| 核心形态 | 可执行实现配方库 | 格式标准 + 插件入口 | BM25 检索引擎 | 反 slop 检测器 | 工程方法论框架 |
| 产出形态 | 可运行代码 + demo | 指令 / 文档处理 | 风格建议文字 | 判定结果 | 工作流框架 |
| 覆盖领域 | 3D / 游戏 / 程序化电影 / 落地页动效 | pdf/docx/pptx | 通用 UI 情报 | 通用前端 | 通用软件工程 |
| 验证机制 | demo + 复现 prompt + 数值契约 + 像素 rubric | 无 | 无 | 61 条确定性检测器 | 无 |
| 依赖形态 | 零构建零 CDN，全本地 vendored | 依赖多 | 纯 Python stdlib | Node 22.18+ native binary | Node plugin |
| License | MIT | 混合（各 skill 多为 Apache-2.0） | MIT | MIT | MIT |
| 分发入口 | `npx skills add`（**无 plugin，#14 未实现**） | 官方 plugin marketplace | 有 plugin | 有 plugin | 有 plugin |

### 差异化护城河

- **技术护城河（最强）**：「定量契约 + replay 断言」「像素 rubric 消融验证」「导入硬化管线」三样竞品都没有，且都不是靠写 prompt 能补的——需要真实工程项目能力。**导入硬化管线尤其稀缺**：它把「从外部站点批量导入 HTML」这个高危操作做成了可审计流程。
- **内容护城河**：310 个技能来自作者的**真实商业项目**（threeui.com 六个作品 + DesignCode 课程），每条配方都有真实落地背书，不是凭空编的 prompt。
- **生态护城河（弱）**：几乎没有。#14 官方 plugin 未实现，无 marketplace 入口，无签名/校验机制，310 技能 × 各自依赖 = 无版本管理的维护债。
- **信任护城河（弱-中）**：MIT + 内容寻址 runtime + sha256 溯源清单 + sandbox 导入是加分项，但整体**无 CI、无版本锁定、无 skill 签名**，无法像官方仓库那样被放心批量安装。

### 竞争风险

1. **最可能被替代的是「提示词质量」这一维度**——一旦模型本身在视觉实现上大幅提升（视频到页面的直出质量），「写配方」的价值会被压缩。此时本库剩下的护城河**只有 demo + 数值契约 + 安全管线**。
2. **最可能的替代者是 Anthropic 官方**——如果官方把 plugin marketplace 做起来并纳入视觉/3D 技能，格式标准 + 入口 + 背书三重优势会直接压制本库。#14 的紧迫性正来自此。
3. **内部风险是维护债**——Issue #17 演示了一个依赖漂移就静默失效的模式（cobe 0.6 API 在 2.x 上 `globe.toggle is not a function`）。310 技能各带依赖且无 lock file，规模再涨一倍时质量闸门（本来就已有 47 个失败）会先崩。

### 生态定位

**「设计-前端垂直领域的可执行配方市场 + agent 时代的内容供应链样板」**。

它在生态中的独特位置是**内容生产者而非工具开发者**——不提供检索引擎、不提供检测器、不提供方法论框架，而是提供「从模糊审美到可运行成品」的中间层。同时 `sync-neuform-skill-demos.mjs` 事实上是一份**「agent 时代内容导入安全规范」的参考实现**，这个副产品可能比技能本身活得久。

### 生态网络：上游与反向依赖

- **上游**：Anthropic Agent Skills 标准（`agentskills.io` 跨 agent 格式）之下游，是被消费方；向下依赖 Claude Code / Codex / Cursor / Gemini CLI 作为宿主；底层依赖 Three.js / GSAP / ScrollTrigger / Iconify（以 `assets/runtime/*.min.js` 本地 vendored 方式内嵌）。
- **反向依赖（信号）**：Firecrawl 团队主动来提 PR（#13）为其技能加参考站抓取步骤——说明这些 SKILL.md 已经具备被外部 SaaS 当作**集成契约**的规格质量。

## 套利机会分析

- **信息差**：**总体未被低估**（13.8K star + Trending 双榜 + 第三方统计 450K+ 安装量，热度已充分定价），但**内部存在结构性低估**。多数人只把本库看成「又一个 prompt 集合」，忽略了三件很少被同时做到的事：可运行 demo + 精确复现 prompt 的闭环、定量验收标准（tick 73 / 39% tracking / 0.98s 前摇 / 6.5m 距离）、以及长解释外流到 `ARTICLE.md` 的 token 分层设计。第三方普遍只统计到 118→157→217→296→310 的技能数口径漂移，说明**内容深度被 star 数掩盖**。
- **技术借鉴**：`scripts/` 2587 行是最值得抄的部分——尤其 `sync-neuform-skill-demos.mjs` 的 SSRF/XSS 硬化管线（任何 agent 消费网页内容并生成可提交产物的流程都该抄）、`validate-skill-demos.mjs` 的零依赖契约校验思路、`encounter.mjs` 的「参数冻结 + 固定步长 + 表驱动断言」范式、`scorecard.mjs` 的锚点 rubric + 消融验证。
- **生态位**：填补了「Agent Skills 生态只有查表和判定、没有可执行实现层」的空白。3D / 浏览器游戏 / 程序化电影这个象限几乎无人占——所有竞品都在做设计品味判定、检索数据库或工程方法论。
- **趋势判断**：增长确定（10.7 个月从 0 到 13,806，12 月中下旬连续跳档）。后发优势在于它把「demo + 复现 prompt + 数值验收」做成了**可被脚本消费的资产形态**，这在模型能力继续提升后仍然有效——模型再强，也需要知道「这个 boss 的命中窗口是 tick 73」。但**没有 plugin 入口 = 没有分发复利**，这是最需要补的短板。

## 风险与不足

1. **无 CI 是最严重的问题**：`.github/` 目录**不存在**，没有任何 workflow。直接后果是自建质量闸门在 HEAD 上报 **47 个违规**（remote URL / missing main landmark / missing reduced-motion / preview 尺寸漂移 / 引用逃逸 demo 目录）而无人拦截；`test-sync-neuform-security.mjs` 也是手动跑。
2. **依赖版本完全失控**：无 package.json、无 lock file。Issue #17 直接演示了 cobe 0.6 → 2.x 的崩溃；Issue #16 演示了 CSS `transform: translateY(110%)` 被 GSAP 解析成像素 y 值、tween 结束后文字仍卡在遮罩下方——**技能写了步骤但没有端到端跑通验收**，说明 README 里的「acceptance checks」目前更多是约定而非强制。
3. **分发入口缺失**：#14 未实现，13806 star 的转化率天花板压在「手工复制文件夹」上，而 superpowers / impeccable / ui-ux-pro-max 全都抢占了 plugin marketplace。
4. **供应链暴露无缓解**：技能文本可指挥 agent 行为，仓库无签名、无校验、无版本锁定。第三方分析（explainx.ai）明确指出应 pin 版本 + 限制写权限；头像/声音克隆类工作流还带来同意与身份安全问题。
5. **质量不均**：52 个 game-development 技能完全不在 demo 质量闸门视野内；procedural-film / video-editing / workflow 共 29 个技能零验证载体。
6. **作者硬编码本地路径**：`CLAUDE.md` 里写着 `/Users/mengto/clawd/...`，暴露内部工作流结构。
7. **口径漂移**：README 自称 310 个技能，但分类统计和为 300（外部分析已指出）——说明索引维护也是手工的。
8. **单人主导 + 极长尾**：主作者两个 Git 身份合计 99.2% 提交，外部贡献仅 2 commits。310 个技能 × 各自依赖的长尾维护，对单人项目是结构性风险。
9. **无评测证明有效性**：没有 eval / benchmark 证明「模型真的遵守了这些技能」。作者自述「原型 30 分钟、成品四天约 20 小时 agent 时间」属单方报告——若这个 80 倍效率差是真的，是最有说服力的价值证据；但目前无人复现。

## 行动建议

- **如果你要用它**：**别整库加载**。用 `npx skills add MengTo/Skills --skill <slug>` 精确选装，先拿 2-4 个窄技能读透。优先 web-design 的动效类（`yPercent` / `stagger` / `duration` 参数直接可抄）和 game-development 的数值型规格类（`game-bosses` 的 `encounter.mjs` 是全仓最硬的一份资产）。**动手前先跑一遍 `node scripts/validate-skill-demos.mjs`** 看你要用的技能是否在 47 个违规名单里；用之前 pin commit 而不是追 main。
- **如果你要学它**：重点四个文件——`scripts/sync-neuform-skill-demos.mjs`（944 行，工程含量最高，SSRF/XSS 硬化管线）；`scripts/validate-skill-demos.mjs`（零依赖契约校验 + 手写 JPEG SOF 解析器）；`agent-skills/game-development/game-bosses/scripts/encounter.mjs`（冻结常量 + `tickAt()` 派生时钟）；`agent-skills/3d/3d-wood-lighting-scorecard/references/{rubric.md, scorecard.mjs}`（锚点 rubric + 消融实验）。再加一份 `RAIN-HOLLOW.md`——它是「一份设计的完整定量契约长什么样」的范本。
- **如果你要 fork 它**：按 ROI 排序补三件事：(1) **加一个 GitHub Actions workflow** 跑 `validate-skill-demos.mjs` + `test-sync-neuform-security.mjs` + `node --test`——这会立刻暴露并冻结当前 47 个违规，把「闸门」从意图变成事实；(2) **给技能引入依赖版本声明**（哪怕 SKILL.md frontmatter 加一个 `deps:` 字段），直接回应 #17 的漂移问题；(3) **实现 #14 的官方 plugin 分发**，这是唯一能把 13.8K star 转成安装量的杠杆。另外值得补的是 `no-ai-design-slop` 技能 + impeccable 的判定器对接——前者有「怎么做好」，后者有「怎么判定不差」，组合起来是完整的质量闭环。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | 未确认收录（deepwiki.com 返回 429，无法验证） |
| Zread.ai | 未收录（返回 403 Cloudflare 拦截） |
| 关联论文 | 无（最近邻：[Memento-Skills (arXiv:2603.18743)](https://arxiv.org/abs/2603.18743)，同为 SKILL.md-as-procedure 范式但走 agent 自演化路线） |
| 在线 Demo | 仓库内 160 个 `demo/index.html`（零构建零 CDN，本地 `python3 -m http.server 4173 -d agent-skills/<category>/<skill>/demo` 即可运行）；[SCREENSHOTS.html 画廊](https://github.com/MengTo/Skills/blob/main/SCREENSHOTS.html)；线上成品 [threeui.com](https://threeui.com)（/exuvia、/folvra、/saltmere、/cloud-pass、/cinder-flight）、[mengto.com](https://mengto.com/)（Room 07 互动 3D 房间） |
| 作者课程 | [designcode.io](https://designcode.io) |
| 安装方式 | `npx skills add MengTo/Skills --skill <slug>` |
| 外部深度视角 | [MengTo/Skills: 310 Agent Skills for 3D Sites, Games and Video](https://explainx.ai/blog/mengto-skills-github-trending-310-agent-skills-three-js-games-landing-pages-codex-claude-cursor-december-2026) — 指出数量口径矛盾、供应链暴露、身份安全风险；[Skills：给 AI 编码 Agent 的设计百科全书](https://www.xmsumi.com/detail/4862) — 强调五件套结构，建议精确选装而非整库加载 |
