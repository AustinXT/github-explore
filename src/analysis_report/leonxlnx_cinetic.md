# GitHub推荐：AI 视频一眼假：8473 星的 cinetic 用 23 条禁令治审美

> GitHub: https://github.com/Leonxlnx/cinetic

## 一句话总结

cinetic 是慕尼黑一位 17 岁高中生（Leon Lin）用 2.8 个月、1209 个 commit 做出来的「AI 导演技能包」：它把电影镜头语言、192 个可组合的动效原语、23 条硬禁令（hard rules）和一套数值化质检闸门写成 coding agent 能执行的规则，让 agent 交出的不再是一段生成式视频，而是一份**可修改、可复现、可验收**的影片工程。

## 值得关注的理由

1. **它把「品味」这种说不清的东西做成了可执行的数字。** 大多数 AI 视频工具解决的是「能不能生成」，cinetic 解决的是「怎么不让它一眼假」——作者用 34 条 tells（生成感识别特征）、23 条硬禁令、9 条品质准则，以及一个 1416 行的 `frames.mjs` 逐帧质检器，把「什么叫不土」变成了覆盖率、静止占比、空帧率、弹出节奏这些**可计算的量**。这套「否定式审美规则 + 数值闸门」的组合，是本轮 AI 内容工具里少见的工程化尝试。
2. **它敢把自己的失败写进文档。** `docs/evaluation.md` 里，作者公开盲评战绩：中性评委 **7 胜 23 负**，成本是 baseline 的约 **3 倍**（95 分钟 / 626k tokens vs 33 分钟 / 231k tokens），并列出 7 条自陈的方法论局限。在一个所有人都在吹 AI 产出效果的年代，这种坦白本身就是稀缺信号。
3. **一个 17 岁、账号年龄仅 1.5 年的作者，2.8 个月产出 8473 star + 12 个 release + 192 个动效原语 + 28 篇规则手册。** 他的兄弟项目 taste-skill 拿到 **13.2 万 star**，两个项目同路径分发，差了 15.8 倍——这个对照本身就是一堂「skill 该选什么品类」的公开课。

## 项目展示

![Cinetic v3 发布影片](https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.gif)

60 秒 1080p60 的 v3 发布短片，由 Cinetic Studio 制作（片中的分镜本身就是 skill 的产物）。

[▶ 带声音观看（mp4）](https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4) · [英文字幕](https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.en.vtt) · [制作人员](https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.credits.md)

![Cinetic 品牌标识](https://raw.githubusercontent.com/Leonxlnx/cinetic/main/docs/brand/lockup-dark.png)

这个 logo 是**用 skill 自己做的**，并走了 skill 自己规定的九方向一版 + 64px 盲读误判测试（`docs/brand/README.md`）。

| Cobalt | Coral | Lagoon |
|---|---|---|
| ![](https://raw.githubusercontent.com/Leonxlnx/cinetic/main/examples/jump/cobalt.webp) | ![](https://raw.githubusercontent.com/Leonxlnx/cinetic/main/examples/jump/coral.webp) | ![](https://raw.githubusercontent.com/Leonxlnx/cinetic/main/examples/jump/lagoon.webp) |

`examples/jump` 示例：改源码里的一行 `ink = "Cobalt"` 换成 `"Coral"` 重渲即可得到同构不同色的成片——这就是「You get the film **and the code to change it**」的最小演示。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/Leonxlnx/cinetic |
| Star / Fork | 8,473 / 547（watcher 仅 12） |
| 代码行数 | 68,134 行（TypeScript 41.2% = TSX 36.5% + TS 4.7%、JSON 36.0%、Python 11.9%、JavaScript 9.0%、SVG 1.6%），428 文件，注释率 23.6% |
| 项目年龄 | 2.8 个月（2026-09-28 → 2026-12-19） |
| 许可证 | MIT |
| 开发阶段 | 密集开发（10 月峰值 773 commit，12 月骤降至 27） |
| 贡献模式 | 单人主导（4 位贡献者，主作者 99.5%） |
| 热度定位 | 大众热门（3 天涨 5849 star，事件脉冲型爆红而非复利增长） |
| 质量评级 | 代码[良好] 文档[优秀] 测试[以 rubric 评测替代] 错误处理[一般] |

> 注：JSON 占 36% 不是「数据文件撑出来的代码量」。其中约 2 万行是手工策展的**知识资产**——音效库（52 条）、音乐库（39 首）、品牌 logo 库（102 个品牌）、镜头配方库，每条都带来源、授权原文和实测值（如 `bpm_measured`、`first_beat_s`、字体指纹）。用 tokei 的「代码行」衡量这个项目会严重低估它。

## 作者视角：为什么存在这个项目

### 创始人/作者背景

Leon Lin，GitHub ID `Leonxlnx`，定居慕尼黑，个人简介自述高中生，官网 leonlin.de。账号创建于 2025-07-03（1.5 年），4105 粉丝，**102 个公开仓库**——平均每 5 天一个仓库。

真正的画像藏在星数分布里：`taste-skill`（网页品味规则）**132,007 star**，占他全部公开 star 的约 90%；其余 `earshot`（音效）7,604、`cinetic` 8,473、`unlazy`（任务深度）4,728、`cook`（参考匹配）1,244、`tastecode`（桌面端产品）737。他不是「有一个产品的人」，而是**一个把作品反向抽象成 skill 的流水线**：先做作品（athenaion、escapement、open-water），再把作品里学到的东西抽象成规则包，最后装进产品。

商业模式上：全 MIT、GitHub Sponsors（目标 $1000/月，现 43%，12 位赞助）、Vercel 开源计划、Google Labs Stitch 集成、skills.sh 520 万安装——**没有任何付费产品**。北极星是影响力，不是收入。

### 问题判断

作者看到的是一个具体到能被吐槽的缺口：所有用 coding agent 的人都能生成视频，但**生成的东西一眼假**。taste.md 第 3 行的原话：

> A generated or template film is recognisable in two seconds, even muted, even as a contact sheet. The tells are not exotic; they are defaults.

关键洞察在于「tells are defaults」——生成感的来源不是能力不足，而是**默认值**：紫渐变、eyebrow 小标签、800 字重、全大写、屏幕抖动、卡片式标题页、铃铛音效。作者认为这些默认值可以被逐条列出来、逐条禁掉。

时机也是算过的：2026 年 agent 能力已经足够写出像样的动效代码，但**没人把「别做成 AI slop」这件事写下来**。而 taste-skill 已经证明了这类「审美规则包」在网页领域有 13 万 star 的需求——作者把同一套方法论平移到时间轴上，是矩阵里唯一空着的一格（taste-skill 管静态网页、earshot 管声音，**时间轴上的运动一直空缺**）。

### 解法哲学

作者的选择非常清晰：

- **否定式而非肯定式**：LLM 的失败模式是**默认**而非无知。写 34 条「要做 X」不如写 23 条「永远不许 Y」——`Never a screen shake, a screen flash, text that fades out while rising, a handwriting font by default, a beat too fast to follow...`
- **分层而非堆叠**：契约层（SKILL.md）→ 知识层（28 篇 references，10,492 行）→ 能力层（192 原语 + 12 个 Python 合成工具）→ 度量层（`frames.mjs`）→ 验证层（`evals/`）。每层可独立演进。
- **可测量优于可感觉**：把「这个转场好不好看」换成「静止帧占比 15% 以上会不会 FAIL」「空帧率 0.006」「拥挤度 0.27」。
- **不做的事**：不生成图片、不做通用编辑器、不做付费产品、不承诺非开发者可用。

有一条例外机制尤其聪明：`SKILL.md` 第 12 行写着 **「A supplied brand wins」**——用户提供的品牌规范**覆盖**硬禁令。这让禁令不会退化成教条。

### 战略意图

**基础设施，不是核心产品。** 全部 MIT + Sponsors 的策略是典型 open-source-as-marketing：让方法论成为事实标准，模型裸能力再强也得经过这一层。

作者对「自己可能失败」有清醒认知——`docs/evaluation.md` 里他公开了 7 胜 23 负的战绩和 3 倍成本，并写明七条局限（单次运行没测方差、评委全是 LLM、expectations 与 skill 同源所以只是 upper bound、Round 2 因 harness 故障作废、release 略超前于被评版本、只有 4 个 brief 被评、没有 UI walkthrough / >25s / 社交切片）。

## 核心价值提炼

### 创新之处

按新颖度 × 实用性排序：

**1. 否定式审美规则写进 agent 契约（新颖 4 / 实用 5 / 可迁移 5）**
把 9 条带量化条件的品质准则 + 23 条硬禁令直接写进 SKILL.md（233 行），把 34 条 tells 与 15 条 never 写进 `references/taste.md`（363 行），且每条都链到 references 里「拥有那个数字」的一节。这套「负面清单 + 例外机制 + 量化品质」的组合，可以原样搬到任何有审美判断的生成任务上（PPT、落地页、报告封面）。

**2. 数值闸门代替人眼判断，且三级输出分离（新颖 4 / 实用 5 / 可迁移 4）**
`frames.mjs`（1416 行）用 ffmpeg 低分辨率解码 + 像素差分算出 coverage / pace / empty / ending / stillness / pops / tails 七个维度。精髓在三级输出：**FAIL**（挡交付）、**LOOK**（去看，但不挡）、**FIX**（具体 bug）。而且所有阈值都能用环境变量覆盖（`CINETIC_CHECK_STILL_RUN=15`、`_STILL_SHARE=0.15`、`_EMPTY=0.006`、`_CROWD=0.27`、`_BUSY=0.25`、`_CUT=0.25`、`_PICTURE=0.4`），用户可以自行重标定而不必 fork。

更狠的是作者主动**降级自己的测量**（`frames.mjs:1056`）：

> coverage is no gate: it rises with clutter, and it did not tell a calm film from a crowded one.

以及把参考片测量值明确标为**参考而非阈值**（`frames.mjs:38`）：

> median tail about 9.5 f at 30 fps, still share about 6.9 %, about 46.5 pop candidates/minute. These are typical measurements, **not pass/fail limits**.

这种「标定数据 vs 判定阈值」的严格区分，在开源项目里极少见到。

**3. 用 HarfBuzz + Skia 把排版从「猜」变成「度量」（新颖 4 / 实用 4 / 可迁移 5）**
`skills/cinetic-studio/scripts/lettering.py` 走真实 shaping cluster（「A ligature or marked letter stays one piece」）、提取轮廓、用 OS/2 `sFamilyClass` + PANOSE 做字体分类、**从真实 outline 量 stem 宽度**（不信字体自称的 weight）、找不到字形直接报错、且切分时**不允许劈开一个 cluster**。

这同时暴露了 v2 kit 的致命短板：`RiseLine.tsx:49`、`CaretFollow.tsx:81`、`type.tsx:212` 全是 `split(/\s+/)`——整套排版模型是拉丁文字中心的，中日泰直接崩（issue #25，社区已给修法但仍是 Backlog）。v3 用 Python 重写排版层顺带把这个坑填了一半，但 `kinetic.py` 的 `Phrase` 仍用 `\S+` 找词边界，只在 cluster 层做了安全网，**未彻底修复**。

**4. 策展数据带来源、授权原文与实测值（新颖 4 / 实用 4 / 可迁移 4）**
音效条目带 `onset_ms` / `peak_db` / `lufs` / `centroid_hz` + earshot 强制选择结果 + **双侧约束** `heard_as` / `not_heard_as`；音乐带 `bpm_measured` / `first_beat_s`（onset comb 算出）/ `energy_4s` 曲线；logo 带 `since`（改版月份）/ 指纹 `fp` / 取源优先级 / 逐集合 current-unknown 状态。授权段直接存法务原文：

```json
"mixkit-sfx": { "read": "2026-11-04",
  "quote": "Items under the Mixkit Sound Effects Free License can be used in your commercial and non-commercial projects for free.",
  "limits": "use inside a larger work (a film); never redistribute the file on its own, as a stock, in a tool or template..." }
```

**合规变成了数据而不是散文**——这是最难被复制的那部分。

**5. 用 AI 评测 AI 并公开失败（新颖 4 / 实用 4 / 可迁移 5）**
7 个 brief × 4 类评委的盲评体系。盲评技术保障做得扎实：随机 A/B、两个评委看同样标签、只看成片 + contact sheet + 同样方式测的 stats、**看不到代码 / 笔记 / 来源**。

最值钱的是「taste vs craft」的分离判断（`evaluation.md:154-158`）：

> Often the judge preferred exactly what the hard bans remove… **That is a real disagreement about taste, not a scoring error.** … separate taste from craft, turn the craft findings into rules.

评委打低分的**原因**被分类为「品味分歧」还是「工艺缺陷」——只有后者被转成规则写回 SKILL.md。这构成完整闭环：

| 轮次 | 发现 | 落到哪条规则 |
|---|---|---|
| round 1 | 具体性不足 | 0.2.0 加具体性测试 |
| round 3 | 64px 下认错字 | 0.4.0 加 64px 误读测试 |
| round 4 | hero 占比失衡 | 0.5.0 加 hero 占 40–70% |
| round 5 | 静段过长 | 1.0.0-beta 加静段警示 |
| round 6 | 技法堆砌 | 加「draws sized to film's length」 |
| round 7 | 音效盖过画面 | 加「sounds on the frame an arrival becomes readable」 |

**6. 验证必须基于交付物（新颖 3 / 实用 5 / 可迁移 5）**
`taste.md:352-354` 明确要求：拼接校验行必须从**最终导出的 mp4** 切帧，**绝不能只用 composition 的画面**——「which is what the code meant and not what the encode shipped」。`frames.mjs joins --file out/main.mp4` 就是这么做的。**验证交付物而非验证中间态**，这条规则适用于任何 AI 生成流水线。

**7. 192 个原语的「五件套」可扩展设计（新颖 3 / 实用 5 / 可迁移 5）**
一个目录 + 一份 catalog + 一条 reel + 一篇 doc + 两个 CI 检查器。`library-docs.mjs --check` 校验 catalog ↔ export ↔ reel ↔ doc 四方一致；`library-props.mjs --check` 用 **TypeScript 类型检查器**读真实 props 来校验文档里的用法示例——**用类型系统做文档校验**，非常罕见。

### 可复用的模式与技巧

1. **否定式规则清单 + 例外机制**：把「别做什么」写死，同时留一个「用户提供的规范优先」的逃生阀。适用场景：任何生成质量靠默认值拖累的场景。
2. **标定值与阈值分离**：把「参考片实测数据」和「判定阈值」在文档和代码里显式分开（作者原话：`not pass/fail limits`）。适用场景：任何有主观标准的自动化验收。
3. **FAIL / LOOK / FIX 三级输出**：把检查结果分成「阻断交付」「需要人看」「具体可修的 bug」。适用场景：CI 检查、lint、验收脚本。
4. **阈值全部可外置**：所有数值走环境变量，默认值只是「某人某片的标定」。适用场景：跨环境部署、多客户定制。
5. **验证交付物而非中间态**：最终 mp4 而不是 composition 截图。适用场景：编码 / 导出 / 编译类流水线。
6. **用类型系统校验文档**：`tsc` 读真实类型去核对文档示例是否还能编译。适用场景：任何有 API 文档的库。
7. **策展数据带法务原文 + 阅读日期 + 退役标记**：把「素材库」从链接列表升级为可审计资产。适用场景：任何引用第三方素材的项目。
8. **把随机性收敛到 seed**：`motion.ts` 里所有随机都走 `seed`，**never `Math.random()`** —— 可 seek、可 diff、可复现。适用场景：任何生成式渲染。
9. **盲评 + 公布自己的败仗**：把「质量声明」变成可复核的实验。适用场景：AI 质量宣称。
10. **作者先跑自己的工具**：logo 是用 skill 自己做的，且走了 skill 自己的验收流程。

### 关键设计决策

**决策 1：SKILL.md 作为 agent 行为契约**
- 问题：LLM 需要知道「好片子长什么样」，但散文描述无效
- 方案：9 条品质准则（每条带量化条件，如「A new beat every 0.8–2.2 s」「50–78 px, weight 400–550」「The focal line keeps 8 % from every edge」「accent on a tenth of the frame or less」）+ 11 步固定流程 + 23 条硬禁令 + kit API 表，每条链接到 references 中拥有其数字的那一节
- Trade-off：牺牲了自由度（agent 不能自由发挥），换来可复现性
- 可迁移性：高

**决策 2：11 步流程把创作变成可检查的工件序列**
- 问题：agent 做视频最容易在「想到什么做什么」
- 方案：Project → `BRIEF.md`（10 行）→ Story → Concept → Devices+Beats（`BEATS.md`）→ World → Build → Look → Polish → Sound → Final。每步有落点文件，第 8 步能回头改第 5 步。强制句式 `Concept: <name>, because <story fact>; rejected: <a>, <b>`、「Never the concept of a worked example you just read」、每个 Devices 条目必须点名背后的 library piece 或写明为何不需要
- Trade-off：流程感重，agent 需要更多 token；但每一步都可审查
- 可迁移性：高

**决策 3：192 个原语 = 参数化 schema + 统一时间接口**
- 问题：动效库如果每个都是独立实现，无法组合也无法扩充
- 方案：目录即分类（type 43 / ui 35 / object 26 / turn 23 / fx 21 / design 14 / ground 12 / camera 11 / host 7 = **192**），catalog 是**纯数据**（`scripts/library-catalog.mjs` 不经过 TypeScript 就能读）；三层可组合性——时间统一（`motion.ts` 三族曲线：out 到达 / inOut 行程 / in 离开，`expo(k)` 是真指数 `(1 - Math.exp(-k*t)) / (1 - Math.exp(-k))`，注释里直接给工程指标「k 6: 最后 10% 距离吃最后 ~62% 时间」）、随机性收敛到 seed、尺寸自适应（「never 1920 x 1080 written in」）
- Trade-off：抽象层限制了个性化表达
- 可迁移性：高

**决策 4：v3 把栈从 Node 换成 Python，Remotion 从必需降级为可选**
- 问题：Remotion 引擎**不是 OSI 开源**——个人和 3 人以下公司免费，更大的公司需要 Remotion 公司 license（`docs/setup.md:6`）；且 v2 依赖要重复下载 300MB Chromium
- 方案：`grep -rn "remotion" skills/cinetic-studio/` 零命中——v3 Studio 完全用 Python（numpy / scipy / skia-python / uharfbuzz / opencv）实现八种合成工具，Remotion 保留为 v2 kit 的可选路径（`README.md:40`）
- Trade-off：失去了 React 组件生态和浏览器渲染的便利，换来零授权风险和轻量部署
- 可迁移性：高（**任何依赖非 OSI 引擎的项目都该重新算这笔账**）

**决策 5：11 步流程中 Build 步采用「单一时间轴对象 T」**
- 问题：多场景动画最常见的技术债是各场景各写各的时间
- 方案：`SKILL.md:92` 要求写成一个 timeline 对象 `T`，**每个场景和音效 cue 都从它读帧数**，从结构上消除时间不同步
- Trade-off：前期抽象成本
- 可迁移性：高

**决策 6：评测用 rubric + 盲评替代单元测试（并如实说明替代得不完整）**
- 问题：192 个纯视觉 React 原语的「正确性」本质上不可单元测试——「这个转场好不好看」没有断言可写
- 方案：`evals/studio.py`（44.8KB，1000+ assert）做集成层验证（检查 `row_offsets` 数值、cluster 边界、`assert (out[..., :3] <= out[..., 3:]).all()`、`fx.split(a,b,1e-6)` 幂等），20 分 contact-sheet rubric 做审美层，盲评做终审
- Trade-off：TSX 侧**没有渲染断言**——CI 只跑 `tsc --noEmit` + `node --check`，**不真渲染一个 film**；`examples/` 里零 TSX
- 可迁移性：中（这个判断本身很有价值，但要清醒）

**决策 7：CI 里最严格的一条是保护用户，不是保护项目**
- 问题：素材授权、系统依赖、agent 上下文预算是实际的失败源
- 方案：CI 358 行 / 3 job / 13 step，包括 release zip 与 tested artifact **逐字节 `cmp`**、禁止音视频入库、LF 行尾校验、`SKILL.md` 25KB 上限、素材库**只给链接与许可不给文件**、用自写的 YAML 子集解析器校验 manifest frontmatter（防 BOM、name 与目录一致、marketplace source 必须为 `"./"`）、甚至跑 `npx skills@1.7.0 add . --list` 验证真的能列出两个 skill
- Trade-off：CI 成本高
- 可迁移性：高

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | cinetic | heygen-com/hyperframes | remotion-dev/skills | video-shotcraft | haidrrrry/claude-remotion-skill |
|------|---------|---------------------|-------------------|-----------------|----------------------------|
| Star | 8,473 | 111,489 | 9,929 | 28,248 | 1,922 |
| License | MIT | Apache-2.0 | 官方（Remotion 本体非 OSI） | Apache-2.0 | MIT |
| 导演方法论 | 9 品质 + 11 步 + 28 篇手册 | 无 | 无 | 静态配方卡 | 10 条规则 |
| 量化质检工具 | `frames.mjs` 七维度 | 无 | 无 | **无** | render→inspect→fix |
| 自我评测 | 盲评 7 brief × 4 评委，公开 7 胜 23 负 | 无 | 无 | **无** | 无 |
| 策展数据资产 | 音效 52 / 音乐 39 / logo 102 品牌 | 无 | 无 | 124 张配方 | 无 |
| 交付形态 | Remotion 工程 + 源码 + 品牌规范 | Studio app，可编辑实拍素材 | skill 指令 | 知识卡 | skill 指令 |
| 目标用户 | coding agent | 人 + agent | agent | 人 | agent |

### 差异化护城河

**技术护城河：中等。** 192 个原语 + 1416 行质检器都不算难复制——hyperframes 团队若愿意做，同样能做出来。

**生态护城河：几乎没有。** 4 位贡献者对 1209 个 commit 是 0.26% 的贡献率，生态基本等于单点。skills.sh 520 万安装是分发数据，不是社区数据。

**数据护城河：强。** 音效的 `lufs` / `centroid_hz`、音乐的 `bpm_measured` / `first_beat_s`、logo 的改版月份与指纹、授权原文——这些**必须靠人工 audition + 测量 + 逐品牌重验**，LLM 的通用知识补不齐。数据还自带失效机制（logo 改版后指纹不匹配 → 提示换源）。

**信任护城河：强，且稀缺。** 敢公开自己打不过 baseline、敢自陈七条方法论局限、敢把评分规则和被评版本之间的差距写在纸上——在一个所有人都在吹效果的领域，这是最直接的差异化。

### 竞争风险

1. **最可能的替代者：Remotion 官方 skills。** 它已有 9,929 star 和生态位上游位置。**触发条件**：官方在 14 个 skill 里加上「美学约束」章节。cinetic 的核心差异（不告诉你不要紫渐变 / 不要 eyebrow / 不要 800 字重）在官方语境下只是文档补充。
2. **最可能的降维打击者：hyperframes（111k star）。** 它有 Apache-2.0 零授权、有成熟 Studio app、能编辑实拍素材。**触发条件**：它引入方法论 + eval。cinetic 赢不了它的分发和 app。
3. **真正的竞争对手不是工具，是模型裸能力。** 外部评论的核心质疑就是这个：当模型足够强、能直接产出 80 分的片子时，中间这层方法论还有存在理由吗？作者的答案写在了 `docs/evaluation.md`——他自己 7 胜 23 负、成本 3 倍，说明**这层现在也没完全赢**。
4. **作者精力转移风险（最实在）。** 他有 102 个仓库，taste-skill 已经证明了他随时能把下一个项目做到 13 万 star。cinetic 12 月的 commit 数从 773 掉到 27，v3.0.0 发布至今仅 4 天。

### 生态定位

**「agent 制片流水线层」**——夹在 LLM 与专业动效软件（After Effects / Cavalry）之间。它不是编辑器（对标 hyperframes），不是引擎（对标 Remotion），不是素材库（对标 shotcraft），而是**把 agent 从「会写代码」教成「会导片」的那一层**。

作者自己的项目矩阵恰好画出了这条产业链：taste-skill（网页品味）→ cook（参考匹配）→ unlazy（任务深度）→ earshot（音效）→ **cinetic（时间轴上的运动）**→ tastecode（桌面端产品）。cinetic 站在整条链的中间，前端是理解，后端是产品。

## 套利机会分析

- **信息差**：中等偏小。8473 star 已经不算低关注度了。但**真正的信息差在方法论层**——绝大多数做 AI 视频的团队不知道「taste 应该写成禁令」「阈值应该可外置」「验证要基于交付物」这三条。它们在别的领域（AI 写代码、AI 做 PPT、AI 生成图片）完全没被普及，搬过去就是降维。
- **技术借鉴**：极高。「否定式审美规则 + 量化闸门 + 盲评闭环 + 数据资产带法务原文」这套组合可以整体搬到任何 AI 生成质量的场景。**只学规则层（SKILL.md + references，28 篇 10,492 行）就值回票价**，运行时那套 Remotion 组件库可以不要。
- **生态位**：填补了「coding agent 生态里有代码 review（gstack）、有前端品味（taste-skill）、但没有视频导演」的空缺。这个空缺本身说明**视频是 agent 能力输出里最不成熟的一环**。
- **趋势判断**：符合两个趋势——coding agent 的输出从「文本」扩展到「多媒体」；AI 内容工具从「能生成」转向「能交付」。但**后发优势不成立**：cinetic 比 Remotion 官方 skill 晚、比 hyperframes 晚、比 shotcraft 晚。它赢在深度，不赢在时间。它的位置更像是「方法论的先行样本」——先证明这套做法可行，等模型能力上来后，这套规则会变成每个 agent 的默认配置。

## 风险与不足

1. **单点作者，无第二维护者。** 4 位贡献者、主作者 99.5%、**31 个 open PR vs 4 个 open issue**。外部贡献速度远超作者合并带宽，且 v3.0.0 发布至今仅 4 天。这个项目的持续性完全系于一个 17 岁高中生的课余时间。
2. **提交节奏已从探索期转入维护期。** 月度 commit：9 月 59 → 10 月 773 → 11 月 350 → 12 月 27（统计窗口截断，实际近 30 天有 131 个，其中 104 个在 12 月）。10 月 773 → 12 月 27 的落差，暗示 v3 之后进入了「做完就不动」的状态。
3. **v3 的架构迁移太新，未经检验。** v1 → v2 是一次删掉约 **23.9 万行**、1309 个文件变更的大重构；v2 → v3 又换了整套栈（Node → Python）。2.8 个月两次断代，v3 只活了 5 天。**样本量不足以证明 v3 优于 v2**——而 `docs/evaluation.md` 的评测恰恰「适用于更早的版本」，v3 的影片由「无上下文的新 agent」另行测试，**尚未有盲评数据**。
4. **QA 工具会毁掉它本该保护的东西（issue #31）。** `review.py` 的 `inspect()` 在第 911 行 mkdir、第 918 行写 `delta.csv`，**早于**第 929 行的解码；`player()` 在第 736 行直接写 `index.html` 且**没有** marker 校验。作者自己的文档写着「Keep the last good export」，工具没做到。
5. **排版模型仍是拉丁文字中心的（issue #25）。** v3 的 Python 侧用 HarfBuzz shaping cluster 修了一半，但 v2 kit 的 TSX 侧三处 `split(/\s+/)` 还在，`kinetic.py` 的 `Phrase` 仍用 `\S+` 找词边界。**中日泰整行会退化成一个 group**——对一个面向全球开源社区的项目，这是可用性硬伤，且社区已给修法但仍在 Backlog。
6. **CFF 字体轮廓丢失（issue #40）。** `Font.getPaths` 会丢掉无轮廓 glyph，`.otf` 字体在文字后方重叠。
7. **README 缺系统依赖。** 外部评测（andrew.ooo）在 CPU-only Linux 上实测通过，但 README 未列 `libgl1` / `libegl1` / `fontconfig1`，只在 field guide 里提。这正是 Studio 侧**没有 requirements.txt / pyproject.toml** 的下游症状——用户手抄 README 且无版本锁定（Node 侧有 `package-lock.json`，Python 依赖全部精确 pin 在 CI 里，但**不随包分发**）。
8. **无 linter / formatter。** 没有 eslint / prettier / ruff / biome，替代物是 `tsc` 严格类型 + `node --check` + 手写 `_check()`。
9. **Python 包结构不规范。** Studio 侧 12 个 `.py` 没有 `__init__.py`，靠 `sys.path.insert` 互导（`examples/jump/ink.py:57-59`），非标准路径下脆弱。
10. **成本高。** 一次 cinetic 跑动约 95 分钟 / 626k tokens，是 baseline 的 3 倍。对「先看看效果」的尝鲜场景是劝退。
11. **审美偏窄。** 外部评测指出默认审美过于排他；作者自陈「没有 UI walkthrough / >25s / 社交切片」被评过。
12. **星数是脉冲不是复利。** 三天涨 5849 star，但 watcher 只有 12——典型的「一次性围观型工具爆款」。用 star 推断忠实度会严重误判。

## 行动建议

### 如果你要用它

- **什么时候选它**：你已经有 Claude Code 或 Codex，团队技术能力足够，需要为**发布片 / 特性演示 / 更新短片**产出可编辑、可复现的工程，并且愿意为此付出约 95 分钟 / 626k tokens 的成本和一次人工导演把关。
- **什么时候别选**：只是要一段社交切片（成本不划算）；团队没有能读 TSX / 调 FFmpeg 的人（它明确假定非开发者不是目标用户）；素材全靠实拍（hyperframes 才是对手）；只在 Windows 上跑（大量 bash / ffmpeg / Chromium 依赖，issue #2 已记录过 macOS bash 3.2 与 BSD wc 的坑）。
- **先看什么**：直接读 `skills/cinetic/SKILL.md`（145 行出头，9 品质 + 11 步 + 23 禁令，是整个项目的灵魂）和 `references/taste.md`（363 行，34 条 tells + 15 条 never + 20 分 rubric）。**不读这两个文件就用不起来**，因为它们定义了什么叫合格。
- **注意**：v3 需要 Python 3.10+ / ffmpeg（带 libx264 和 ffprobe）/ Chromium，且**目前没有依赖锁文件**——自己把 `numpy==2.2.6 scipy==1.15.3 skia-python==144.1 uharfbuzz==0.57.0 opencv-python-headless==4.12.0.88` 这组版本 pin 住（CI 里就是这么 pin 的）。
- **先跑 `examples/jump`**：改一行 `ink = "Cobalt"` → `"Coral"`，五分钟内就能判断这套东西的品味是不是你想要的。

### 如果你要学它

- **优先级 1：`skills/cinetic/SKILL.md` 的「Hard rules」段落**（全文 233 行，「Hard rules」在第 169–223 行）。23 条否定式规则 + 「A supplied brand wins」例外机制——这套写法可以今晚就搬到你的任何生成任务上。
- **优先级 2：`skills/cinetic/kit/scripts/frames.mjs`**（1416 行）。重点看三件事：FAIL / LOOK / FIX 三级输出分离、阈值全部走 `CINETIC_CHECK_*` 环境变量、以及作者把参考片测量值明确标注为 `not pass/fail limits` 的那段注释。**这是把主观标准工程化的范本**。
- **优先级 3：`docs/evaluation.md`（238 行）**。重点看「taste vs craft」的分离判断和那张「轮次 → 规则」闭环表。**用 AI 评测 AI 并公布自己输的样本**，是这份文档最该被抄走的东西。
- **优先级 4：`references/taste.md` 的「Never」和「The tells」**。34 条 tells 是一份现成的「AI 生成感识别清单」，可以直接拿去当图片 / PPT / 网页 / 视频的评审表。
- **优先级 5：`skills/cinetic-studio/scripts/lettering.py`**。看它怎么用 uharfbuzz + skia-python 做字体分类、轮廓提取、stem 宽度实测。**「不信字体自称的 weight，去量真实 outline」**这一招可以直接用在任何排版需求上。
- **不推荐学**：`skills/cinetic/kit/` 的 192 个 TSX 原语（体量大、与具体审美绑定），以及 v1/v2 的历史包袱。

### 如果你要 fork 它

- **最该先补的三件事**（按性价比）：
  1. **Studio 侧的 `requirements.txt` / `pyproject.toml`**（含 `libgl1` / `libegl1` / `fontconfig1` 等系统依赖提示）——零成本，直接消除 issue #2 与外部评测的安装踩坑。
  2. **`review.py` 的原子写 + 路径冲突校验**——写临时文件、成功后 `os.replace`；`player()` 复用 `write_script_page` 的 marker 校验。这是 issue #31，也是全项目唯一的**数据丢失级**缺陷。
  3. **至少一个 TSX 端到端渲染断言**——把 kit 从「类型正确」提升到「渲染正确」。当前 CI 只 `tsc` 不渲染，等于 192 个原语的运行时行为完全没有回归保护。
- **值得加的东西**：CJK 分词（issue #25 的社区修法优先，HarfBuzz cluster 方案优于 `\S+`）；把 `docs/evaluation.md` 的盲评 harness 接到 CI 上跑 v3 的片子（目前 v3 **完全没有盲评数据**）。
- **fork 之后要立刻处理的现实问题**：31 个 open PR 说明社区已经在排队，但你得先想清楚要不要一个人维护两条线。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | 未收录（探测时持续 429，无法确认） |
| Zread.ai | https://zread.ai/Leonxlnx/cinetic |
| 关联论文 | 无 |
| 在线 Demo | https://leonlin.de/demos（作者自托管的 139 个 demo，含 Cinetic v1.5 / v2 / v3 影片） |
| 官方文档 | 仓库内 `docs/`（`studio.md`、`setup.md`、`evaluation.md`、`brand/`）+ `CHANGELOG.md`（97KB，逐版本 Changed/Added/Removed） |
| 发行版 | https://github.com/Leonxlnx/cinetic/releases（v3.0.0 含 ZIP 与 `.skill` 文件） |
| 第三方评测 | [VirtualUncle 评述](https://virtualuncle.com/cinetic-motion-design-claude-code) · [andrew.ooo 实测](https://andrew.ooo/posts/cinetic-review-motion-design-skill-coding-agents) |
