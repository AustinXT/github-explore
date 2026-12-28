# GitHub推荐：9743 星像素编译器：AI 画图，Python 交付可玩游戏

> GitHub: https://github.com/0x0funky/agent-sprite-forge

## 一句话总结

这不是一个「AI 帮你画图」的工具，而是一套把 2D 游戏美术从手工资产变成**可复现流水线**的编译系统——LLM 只负责创意与出图，Python 后端负责抠像、配准、锁调色板、量化像素、导出引擎格式，最终吐出可直接进游戏的 sprite sheet、地图和单文件可玩 HTML。

## 值得关注的理由

1. **护城河在「确定性的那一半」，而这一半是纯代码**。图像模型负责生成，抠像、配准、循环帧挑选、重定时、调色板锁定、引擎导出全部由 Python 确定性完成——这部分不依赖任何模型，可测试、可复现、可审计。这是把「美术质量」从手感转成可数指标的一次典型尝试：模型直出 1254×1254 / 88,410 色 → 经 `pixel_look.py master` 压到 33×55 / **48 色** / 0 软像素 / 2.5KB / 二值 alpha。
2. **它敢把自己的短板写进文档**。`docs/known-limitations.md` 逐条自曝未验证项（抠像阈值只在**一段 Ryo clip** 上标定、绿键/蓝键/快速运动全靠合成测试、编辑器导入仅解析级、只在 Windows 上验证过），每个 QA 结果强制携带 `notProven` 字段声明「这条测试证明不了什么」。在同赛道普遍只发效果图的项目里，这种「测量与审批分离」的纪律相当罕见。
3. **它是「一个订阅就够」这件事的实测样本**。官方对比数据：Codex CLI `image_gen` / Grok CLI / Antigravity `agy` 任一可独立完成整套产出，Claude Code 只能当导演不能当画师；另一篇第三方评测指出真实代价——Claude Code 加一个画师 CLI 是 101 分钟，单一路径只要 13 分钟。这个取舍对任何准备用 AI 做游戏原型的团队都是可复用的决策依据。

## 项目展示

![Agent Sprite Forge banner](https://raw.githubusercontent.com/0x0funky/agent-sprite-forge/main/src/banner.png)

项目主视觉 — 一次请求产出角色、动作、地图到可玩 HTML 的完整链路

![同一请求四种 AI 组合产出对比](https://raw.githubusercontent.com/0x0funky/agent-sprite-forge/main/src/which-ai/fighters.webp)

信息量最高的一张图 — 同一 prompt 在 Codex / Grok / Claude 等不同画师下的产出对照，也是本项目「宿主 CLI 是不可控外部变量」这一架构前提的直接证据

![Aria 跑过生成的草地](https://raw.githubusercontent.com/0x0funky/agent-sprite-forge/main/src/v040/aria-in-scene.gif)

v0.4 时期唯一 GIF — 角色在生成场景中的行走动画

![雨夜港口街横版关卡](https://raw.githubusercontent.com/0x0funky/agent-sprite-forge/main/src/playable/street.webp)

v1.0 三型可玩游戏之一 — 横版关卡，最终产物是单个 HTML 文件

![狐耳剑客跳跃关键帧与慢动作](https://raw.githubusercontent.com/0x0funky/agent-sprite-forge/main/src/motion/fox.webp)

v1.1 的动作分解 — 关键帧序列与慢动作

演示视频（GitHub Release 附件）：

- [what is new in v1.1（75 秒）](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.0)
- [what each AI can do（66 秒）](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.2)
- [the three games above（1 分 43 秒）](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.0.0)

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/0x0funky/agent-sprite-forge |
| Star / Fork | 9,743 / 869（Watcher 仅 29） |
| 代码行数 | 222,049 行原始统计（Python 75.2% / JSON 21.7% / JS 3.0%，891 文件）；**扣除 vendored 副本后自有代码约 7–9 万行，冗余 4–5 倍** |
| 项目年龄 | 8.2 个月（创建 2026-04-23，最近推送 2026-12-27） |
| 开发阶段 | 密集开发（309 commits，其中 2026-10 单月 204 个占全部历史 66%） |
| 贡献模式 | 独立开发（单一贡献者 0x0funky 占 100% commit） |
| 热度定位 | 大众热门（12/25–27 连续 3 天 GitHub Trending 全球 #2 / Python #2） |
| 质量评级 | 代码[良好] 文档[优秀] 测试[充分但无 CI] |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

作者 0xfunky 在 GitHub 上是个人账号，但 README 留的是 `hello@suixu.ai`，官网把项目列为 **SUIXU**（台北 AI-native 软件公司）产品线之一——本质上是一位公司主理人的个人号。账号 3.2 年、25 个公开仓库、243 粉丝，此前连续做过 AI agent 工具线：`audioghost-ai`（855★，音频分离）、`Agentinel`（53★）、`TermHive`（72★）。账号里还 fork 了 4 个 awesome 列表，是典型的「用雷达选题」型开发者。

值得注意的信号是投入权重：本 repo 在其最近活跃仓库中排第 1（`repo_rank=1`），远超第二名。一个 3 万行的自制 Claude Code plugin 拿不到 1 万 star，而一个 22 万行的多 skill 系统拿到了——这说明**分发形态的选择比代码量重要得多**。

### 问题判断

作者看到的不是「AI 画不出像素图」，而是更上游的一件事：**生成能力从来不稀缺，交付纪律才稀缺**。

图像模型 2026 年已经能画出很不错的角色原画，但把它变成能进引擎的资产，中间横着一道谁都不愿意做的脏活：去背要处理边缘残色、动作要有循环相位、地图要连通、像素要有调色板、导出要对上引擎格式。这活儿今天全靠人肉在 Photoshop 里干，或靠一次性的脚本干——**没有可复现的流水线**。

时机来自两个条件的交汇：其一，Agent Skills 这套分发协议成熟了（Claude Code plugin marketplace + Codex + Antigravity + Grok 多宿主并存），让「一份能力多处装」成为可能；其二，图像模型刚好在 v1.1 前后具备「自己设计 6 张关键帧再插值」的能力——**不再需要视频片段，也不再需要骨骼**，这条技术路线把上游依赖砍掉了一半，让纯代码后处理第一次能独立闭环。

### 解法哲学

作者明确划了一条线：**脚本不是创意大脑，数字 QA 永远不会单独批准解剖结构或动作质量**。这不是谦辞，是架构边界——整套系统被拆成「LLM 决策层」与「Python 确定性层」，机器负责测量与修补（「Tools measure and mend」，只重画坏的那张），人保留最终审批权。

配套的三条设计哲学同样鲜明：

- **路由降级链**：API（有 key）→ 本地已登录 CLI（用订阅额度）→ `codeart2d`（纯代码兜底）。「key 即授权」所以无逐次询问。
- **成本控制权交给用户**：花费上限**默认关闭**（`--budget-usd` / `--max-calls` / `FORGE_MAX_PAID_REQUESTS` 全为 opt-in）。多数同类工具默认设限以防烧钱，作者反过来。
- **一切输出可审计**：`.forge/ledger.jsonl` 记录费用估算、供应商 job id、产物 sha256。

对比竞品，作者**明确选择不做的**事情同样清楚：不做通用绘图工具、不做在线编辑器、不做 3D、不做插画级精修、不做用户社区与账号体系（托管版还在排队）。

### 战略图景

这是 SUIXU 更大版图中的一块**上游供应链**，不是终点。同公司的 **Agent Game Forge**（local-first 2D 游戏 IDE）是下游：ASF 负责美术资产，AGF 负责编辑与运行，asf.suixu.ai 的浏览器托管版则是把两者接上云。

商业化路径已经打开但尚未变现：托管版排队中 + SUIXU 商业化集成。开源策略目前看是 **genuinely open**（MIT 许可、13 篇文档 + 5 语言 README、主动披露 60+ 条已知限制），但正把 OSS 往 SaaS 引。需要注意的信号是 README 顶部挂了 Trendshift badge，且有外部机器人发来 Issue #26「`[phantomstars]` Automated fake-engagement analysis」——**star 真实性已有外部质疑**，这在评估社区健康度时应计入。

## 核心价值提炼

### 创新之处

按「新颖度 × 实用性」排序：

1. **把美术质量转成可数指标**（新颖度 3/5，实用性 5/5，可迁移性 5/5）
   这是整个项目的思想内核。传统像素美术的验收标准是「看着对不对」，作者把它拆成「尺寸 / 色数 / 软像素数 / alpha 二值性 / 文件体积」等可测量项，并让流水线围绕这些指标收敛。它直接催生了「pass 状态下不得有 fail check」这种 schema 级约束。
   *适用场景*：任何「上游模型产出、下游程序消费」的流水线——不限于像素画。

2. **加权 YCbCr 软抠像**（新颖度 4/5，实用性 4/5，可迁移性 3/5）
   在色度平面上分别设定「颜色带宽」与「alpha 带宽」两个独立阈值，让接近键色的浅紫不被误抠，同时把窄缝里残留的亮键辉光也压到不透明像素。其动机来自 Issue #3「透明通道部分老是有紫色残留」——这是把一个具体的用户抱怨反向驱动成算法设计的典型。
   *适用场景*：任何需要从生成图/视频帧提取带透明通道素材的场景。

3. **FFT + 梳状精修从生成图反推像素格线**（新颖度 4/5，实用性 3/5，可迁移性 3/5）
   生成图不知道原型的格子是多少，FFT 找主频、梳状滤波精修出格线，再按格线重采样。这招的价值在于「模型画的是高清图，但产物必须是低分辨率精灵图」这个必然矛盾。
   *诚实评价*：精度仍有限——5.6px 的格子还原出来仍是 5.6，不是整数像素，边界情况会退化成软像素。

4. **用体素 3D 引擎解决 2D 的「转面 / 受光 / 碎裂」**（新颖度 5/5，实用性 2/5，可迁移性 2/5）
   v1.1 的 `solid_forms.py` 生成可转面、可碎裂的物件并附法线贴图。思路非常巧——在 2D 里假装有 3D 光照。但这是为具体游戏类型定制的，迁移面窄。

5. **跨语言逐位契约**（新颖度 4/5，实用性 4/5，可迁移性 4/5）
   `shared/forge_nav.py` 把导航规则编号为 N1–N15，Python 与 JS 两端**无容差对拍**，连 libm 带来的 1 ulp 浮点差异都被显式标注并排除出测试范围。这是把「两份实现必须给出同一个答案」这件事工程化的漂亮做法。

6. **`notProven` 作为 schema 强制字段**（新颖度 4/5，实用性 5/5，可迁移性 5/5）
   每个 QA envelope 必须声明它证明不了什么——不是写在文档里的免责声明，而是**机器可校验的必填字段**。这条约束把「诚实」从团队文化变成了 schema 契约。

7. **schema 变异式非法 fixture**（新颖度 3/5，实用性 4/5，可迁移性 4/5）
   418 份契约测试，含 legacy 兼容集，且断言**具体的错误消息**而非仅断言失败。

### 可复用的模式与技巧

1. **清单驱动的 vendoring + `--check` 门禁**：canonical 文件 + `shared/VENDORED.json` 目标清单 + `tools/vendor_sync.py --write` / `--check`，配合 CRLF 归一化。适用于所有「需要把同一份代码塞进多个可独立分发目录」的场景。
2. **能力门禁前置到花钱之前**：`route_media.py:325` 在调用任何付费供应商之前先判断本机是否具备对应能力；降级按**错误类别**区分（账号问题才换路由，参数问题不换）；API 侧要求确认 `job.json` 是干净失败才换供应商——**因为视频一旦被接受，轮询失败仍可能计费**。这是可直接照抄的容错设计。
3. **「无替换」原子发布**：`forge_core.py:672` 用 ctypes 直调 `renameat2(RENAME_NOREPLACE)` / `renamex_np`，降级路径的 docstring 里明说「不是原子的」——把保证等级写进代码而不是靠运气。
4. **沙箱感知降级**：进程池失败自动降线程池。起因是 Codex 在 Windows 沙箱里开不出第二个进程。
5. **数字验收与人工审批分离**：机器给指标和 `notProven`，人做审美判断。适合所有「自动生成 + 人工把关」的创作工具。
6. **成本上限默认关闭**：把预算控制权默认交还用户，作为付费工具的差异化姿态。

### 关键设计决策

**决策 1：vendoring —— 把 `shared/` 逐字节复制进每个 skill**
- **问题**：Claude Code 的 skill 分发模型要求每个 skill 目录自包含，skill 之间不能互相 import（`shared/VENDORED.json` 的描述里写得很直白）。
- **方案**：维护 canonical 副本 + 目标清单 + `vendor_sync.py --check` 门禁，防止副本漂移。
- **Trade-off**：牺牲 4–5 倍代码冗余（`skills/*/scripts/` 共 120,797 Python 行，其中绝大部分是副本；JSON Schema 各自重复 2–5 份；`shared/` 本体仅 10,702 行），换来每个 skill 的 hermetic 单元。换来的是「拷走一个目录就能用」，代价是同步机制本身成了单点风险——`shared/schemas` 以 35 次修改进入热点目录，正说明漂移风险真实存在。
- **可迁移性**：**高**。任何做「多形态分发」的作者都会撞上同一个问题，这套清单+校验的解法可以直接搬。

**决策 2：三级路由降级链**
- **问题**：不同用户的可用能力天差地别——有 API key 的、有订阅但只有 CLI 的、什么都没有的。
- **方案**：API → 本地已登录 CLI → `codeart2d` 纯代码兜底；「key 即授权」免除逐次询问。
- **Trade-off**：牺牲了「一条路径跑到黑」的一致性，换来近乎零门槛的上手。代价是用户难以预测自己实际走的是哪条路，也因此产生了 Issue #3 / #4 那一整类「宿主 CLI 行为不可控」的 bug。
- **可迁移性**：**高**，但降级链越长，每一级的边界条件都要单独测。

**决策 3：把宿主 CLI 当作不可控的外部变量**
- **问题**：既然走「让 Codex CLI 帮你画」，图片从模型到磁盘要经过 Codex 工具层，它改一次输出路径命名，整条 approve→抠像→配准→导出就断。
- **方案**：不做适配层，而是防御性兜底——v1.0 修复「两个 Antigravity 并发运行互换图片」的办法是记录 conversation id 并报 `ARTIFACT_COUNT`，而不是靠猜。
- **Trade-off**：牺牲了一部分「可控性」的假象，换来在不可控上游上仍能跑的韧性。
- **可迁移性**：**中高**——「把第三方 CLI 当作会随时变坏的依赖」是所有 AI agent 工具链的共同处境。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | agent-sprite-forge | aldegad/sprite-gen | xikhar/pixelcore | nb3-pixel-character-craft | Microsprite MCP |
|------|-------------------|--------------------|------------------|--------------------------|-------------------|
| Star | 9,743 | 4,891 | 3,853 | ~1,900 | 未公开 |
| 产物范围 | 角色+动作+地图+可玩 HTML | 角色动画 sprite sheet | 实时合成的像素场景 | 一致像素角色表 | 单张 PNG/GIF |
| 确定性后处理 | **抠像/配准/格线/调色板/引擎导出全链路** | 抠像→抽帧→图集 | 图元实时渲染 | 2-Bone IK 灰模 clean-room | 无（人工逐像素） |
| 引擎导出深度 | Godot / Aseprite / LDtk / Phaser / PixiJS / Unity | Aseprite / Phaser / Flame | 自带 Web 引擎 | 无 | 无 |
| 资产契约 | **JSON Schema 7 类 + 418 契约测试** | `manifest.json.frame_layout` | 无 | 无 | 无 |
| 许可 | MIT（代码；素材另计） | Apache-2.0 | — | NOASSERTION（README 称 MIT/CC0） | — |
| 成本模型 | 一个 AI 订阅即可；CLI/API 可降级 | 需画师路线 | 约 45 分钟静帧 / 90 分钟循环，额度消耗极重 | 极省（只生成规范方向 1–5 次调用） | 远程服务账号额度 |
| 已知局限披露 | **60+ 条 `known-limitations` + `notProven` 强制字段** | 未系统披露 | 未系统披露 | 自报未验证 | 未系统披露 |

### 差异化护城河

- **技术护城河：中等偏强，但来自组合而非单点**。FFT 格线检测、加权 YCbCr 抠像、调色板量化、跨语言 parity 对拍、schema 驱动 golden-file 测试——**任何单项都不算独创，但把它们串成一条可复现流水线是集成难题**，而这恰好是竞品（多为 2–4 周龄的新项目）还没来得及做的。
- **信任护城河：强，且最难抄**。`known-limitations.md` 里「抠像阈值只在某一段 Ryo clip 上标定」「只在 Windows 验证过」这种自曝，配上 `notProven` 这种机器强制的自曝机制，形成了一种**可验证的诚实**。竞品可以抄功能，抄不走这种契约文化——这也解释了为什么第三方评测会愿意花 12 分钟跑出「3,432 项通过 / 172 环境跳过」的结果。
- **生态护城河：弱**。MIT 许可、无插件生态、无社区贡献沉淀（15 个 open PR 积压，issue 关闭率约 13%），Claude Code marketplace 是唯一实质分发渠道。

### 竞争风险

**最可能的替代者不是上述竞品，而是上游。** 如果图像模型厂商自己推出引擎级输出（原生吐 sprite sheet / 原生吐游戏项目），ASF 占据的「确定性后处理」真空位置会瞬间消失——这是最深层的风险。

短期替代者则是同期的 `pixelcore` 与 `nb3-pixel-character-craft`：两者都在 2026-12 一个月内从 0 做到 2K–4K star，「AI 出像素」这一粗粒度赛道正在快速拥挤。ASF 尚未被替代的直接原因是它占的生态位很窄（端到端 + 引擎级导出 + 局限披露三者同时具备），但这个护城河的每一项单独看都不算不可攻破。

### 生态定位

**「AI 出图」与「游戏引擎」之间的编译层。** 上游是模型（OpenAI gpt-image / Gemini nano-banana / Grok / BytePlus / fal.ai 聚合），下游是引擎（Godot / Unity / Phaser / PixiJS / LDtk / Aseprite）与宿主 agent（Claude Code / Codex / Antigravity / Grok CLI）。ASF 填的空白是：**没有工具负责把「一张好看的图」变成「一个能被引擎吃下的资产」**。传统像素编辑器（Pixelorama ~40K、Aseprite ~42K）在这个维度上是**互补而非替代**——它们精度可控但完全依赖人工。

格局判断：**粗赛道红海，细分位蓝海**。

## 套利机会分析

- **信息差**：**低**。它已经连续 3 天占据 GitHub Trending 全球 #2，9,743 star 且 12/26 单日 +556，是当下曝光度最高的项目之一。指望「低关注度高质量」的套利窗口已经关闭。但有一个反向信息差值得注意——**star 与实际依赖严重脱节：9,743 star 对应仅 29 个 subscriber（0.3%）**，说明绝大多数收藏者从未实际跑通过它。而跑通门槛（Python + ffmpeg + Blender + 一个画师 CLI 或 API key）不低。**真正的套利不在 star 差，而在「看文档不跑代码」的收藏者与「真跑通了的人」之间的巨大体验差**。
- **技术借鉴**：可迁移性最高的三样东西——① **`notProven` 强制字段**：任何「AI 生成 + 自动校验」的管线都该抄；② **能力门禁前置 + 按错误类别降级 + 确认未计费才换供应商**：任何多后端调用链都该抄；③ **清单驱动 vendoring + `--check` 门禁**：任何多形态分发都该抄。此外，**用可数指标替代手感验收**（尺寸/色数/软像素/体积）这套思路可以搬进任何生成式资产的验收体系。
- **生态位**：填补了「模型直出图」与「引擎可吃资产」之间的断层。同生态位还有 SUIXU 自家的 Agent Game Forge（下游 IDE）与 asf.suixu.ai（托管版），作者正在把这条链做成垂直闭环——**这既是护城河也是风险：一旦闭环成立，OSS 部分的独立性就被削弱了**。
- **趋势判断**：**增长在加速但不是复利，是 release 驱动的 spike**。5–7 月高速起量（0→3.5K）后进入约 20 star/day 的平台期，12/23 起二次陡增（+110 → +205 → 12/26 单日 +556），7 日 +1,139~1,365、环比 +702%。后发优势体现在两处：其一，它比同期竞品早 8 个月占住了「端到端 + 契约化」的位置；其二，v1.0/v1.1 带来的「可玩 HTML」把受众从「做美术的」扩展到了「想玩 Demo 的」，这才是这轮二次陡增的真正燃料——**可玩性 > 素材质量，这是 AI 生成内容产品化的通用规律**。

## 风险与不足

1. **没有 CI**（已核实：仓库内不存在 `.github/` 目录，无 workflow、无 Makefile、无 justfile）。19 万行代码、跨 Python/JS 逐位对拍测试、418 份契约快照，全部靠本地手动跑。这直接解释了 15 个 open PR 积压和约 13% 的 issue 关闭率——**外部贡献者提交后无法自动验证，等于社区通道被事实性关闭**。
2. **代码规模被 vendoring 放大 4–5 倍**。222,049 行的原始统计里，自有代码约 7–9 万行；`skills/*/scripts/` 的 120,797 行中绝大部分是 `shared/` 的副本。真实的复杂度是 7–9 万行，不是 22 万行——但**维护成本确实按副本数增长**，`shared/schemas` 的 35 次修改就是同步机制持续存在的证据。
3. **抠像阈值只在单一素材上标定**。`known-limitations.md` 明说阈值只在**一段 Ryo clip（洋红键 + 黑描边 + H.264 4:2:0）**上标定；贴近洋红键的浅紫会被误抠（需 `--protect-color` 手工救）；窄缝残留亮键辉光每帧约 170 个键色像素仍不透明；深色描边覆盖低于 1/3 的边缘会腐蚀。绿键、蓝键、无描边、其他编码、快速运动**全部只有合成测试，无真实素材验证**。这是「确定性后处理」护城河自身的可靠性边界。
4. **平台验证单一**。只在 Windows 上验证过，Linux / macOS 明说未跑——而目标用户大概率在 macOS 上开发。另有代码引用 `# noqa: BLE001` 却**没有任何 linter 配置文件**（无 ruff.toml / pyproject.toml / setup.cfg），也没有依赖 lock 文件（只有下限约束）。
5. **宿主 CLI 是不可控外部变量**。Issue #4（Codex 的 `image_gen` 没有把生成图落到可读的本地 PNG 路径）说明整条链路在宿主工具层有一个单点故障；作者的对策是下游防御性兜底而非上游适配，这能扛住小改动，扛不住大改。
6. **单点作者风险**。309 个 commit、100% 由 0x0funky 贡献，无 CI 兜底。同时作者正在把 OSS 引向 SUIXU 商业化，**未来若托管版成为主入口，OSS 侧的功能取舍可能服务于商业闭环而非社区**。
7. **star 真实性存疑**。Issue #26 是外部机器人自发发来的假流量分析；README 顶部挂 Trendshift badge。这类项目的 star 数与真实用户规模脱节，评估价值时应以 subscriber 数（29）、PR 参与度为准。
8. **社区治理薄弱**。15 个 open PR 积压、issue 关闭率约 13%、无 PR/Issue 模板（因为没有 `.github/`）、无 CONTRIBUTING（仅有 4 语 README + 一份社区补 README 的 Issue #22）。社区贡献意愿是真实的（Issue #1 有人主动提交 demo PR），但通道堵着。

## 行动建议

- **如果你要用它**：先确认三件事——① 你有可用的画师路线（Codex CLI `image_gen` / Grok CLI / Antigravity `agy` / 或任一图像 API key），否则只能落到 `codeart2d` 的纯代码兜底，质量差距巨大；② 你的目标平台在 Windows 之外（macOS / Linux）**未经验证**，先用低成本的 `codeart2d` 跑通管线再接真画师；③ 抠像相关资产**先用你已有的真实素材验证**再上生产，那段 Ryo clip 标定出的阈值不会对你的素材成立。上手路径建议从一个角色 + 一个动作 + **显式设 `--budget-usd` 上限**开始（注意：上限默认是关闭的），而不是直接跑「整个游戏」。若你只需静帧产出，Pixelorama / Aseprite 仍是更优选择；若你已有 sprite pipeline，ASF 更适合作为**后处理参考实现**而非替代品。
- **如果你要学它**：优先级最高的四个文件——① `shared/forge_matte.py`（加权 YCbCr 软抠像，整套护城河里最硬的一块算法）；② `shared/forge_pixelgrid.py`（FFT + 梳状精修反推格线，思路最可迁移）；③ `shared/forge_nav.py`（N1–N15 规则编号化 + 跨语言无容差对拍，**跨语言逐位契约这个模式本身可以搬到你任何双语言项目里**）；④ `shared/schemas/*.json`（7 类资产契约 + `notProven` 强制字段）。工程实践层面，重点看 `shared/VENDORED.json` + `tools/vendor_sync.py`（多形态分发的完整解法）和 `route_media.py:325` 附近（能力门禁前置 + 按错误类别降级 + 确认未计费才换供应商）。**别学它的规模，只学它的契约纪律。**
- **如果你要 fork 它**：三件事按优先级——① **先补 CI**（pytest + `vendor_sync --check` + 跨语言 parity 测试 + 契约快照），这是 fork 后第一个应该做的事，也是上游最该接受 PR 的方向；② **把 vendoring 换成构建期生成**（保留 `shared/` 为唯一真源，发布时复制而非手写副本），用 CI 强制同步，消掉 4–5 倍冗余与漂移风险；③ **补 ruff/格式化配置与依赖 lock**，并把抠像阈值从「单 clip 标定」改为**多素材标定集 + 阈值报告**，让 `--protect-color` 从手工救火变成自动建议。另外注意 MIT 许可**仅覆盖代码与文档，不覆盖生成素材**——若要商用，素材授权需单独确认。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | [deepwiki.com/0x0funky/agent-sprite-forge](https://deepwiki.com/0x0funky/agent-sprite-forge)（已收录，含混合模型与 Plan→Generate→Process→Assemble 架构说明） |
| Zread.ai | 未收录 |
| 关联论文 | 无——工具型项目，非研究型，无 arXiv 条目 |
| 在线 Demo | 无官方托管 Demo（asf.suixu.ai 为排队页）；最接近的是 [README 内 release 影片](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.0) 与源码内 `src/playable/*.webp` 单文件 HTML |
| 官方文档站 | [asf.suixu.ai](https://asf.suixu.ai) / 母公司 [suixu.ai](https://suixu.ai) / 仓库内 `docs/` 13 篇 + 5 语言 README |
| 第三方复现 | [geeyo 实测（3,432 项测试全绿）](https://www1.geeyo.com/agent-sprite-forge-%e5%ae%9e%e6%b5%8b%ef%bc%9a7385-star-%e7%9a%84-2d-%e6%b8%b8%e6%88%8f%e7%be%8e%e6%9c%af%e6%8a%80%e8%83%bd%ef%bc%8c3432-%e9%a1%b9%e6%b5%8b%e8%af%95%e5%85%a8%e7%bb%bf%ef%bc%8c/) · [aicoreupdates 评测](https://aicoreupdates.com/article/agent-sprite-forge-review-free-2d-game-art-painter-catch) |
