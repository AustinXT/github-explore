# GitHub推荐：28K star 端侧全模态底座：MiniCPM-o 5.5 的核心创新全在仓库外

> GitHub: https://github.com/openbmb/minicpm-o

## 一句话总结

MiniCPM-o 是 OpenBMB（清华 THUNLP + 面壁智能）的旗舰全模态 Agent 底座：35B-A3B MoE，原生全双工——边看视频、边听音频、边思考、边说话、边调工具，是目前**唯一同时满足「原生全双工 + 视觉输入 + 工具调用 + 端侧可跑」四项的开源模型**。28.2K star、Apache-2.0 代码与权重全开。但有个必须先知道的事实：当前旗舰 5.5 的全部核心创新（TDM 时间片、OmniAgent-Flow、DuFlex、LES 2.0）**在本仓库没有任何实现代码**，只有文档——这是「模型门户」而非「实现仓」，只读代码会严重误判它的技术含量。

## 值得关注的理由

1. **四要素唯一的开源位**：Qwen3-Omni 有视觉无全双工、Moshi 有全双工无视觉无工具、闭源 Gemini Live Duplex 有全双工有视觉但不可私有化。MiniCPM-o 是唯一把四件事凑齐且权重可下载的开源方案。已被蚂蚁集团+清华（Realtime-Venus，arXiv:2609.13814）、腾讯混元语音团队（Gander）、上海 AI Lab（Sage-Interaction）三家一线团队选为底座——**架构价值被外部验证过**，这是最硬的信号。
2. **TDM 时间线对齐是一套可迁移的范式**：不把视频/音频/工具简单拼成一条 prompt，而是建模成同一时间轴上的并发事件流；每个 1 秒时间片优先保障语音生成，剩余算力预算再分给思考与工具调用，工具结果以异步事件回注。这个「时间片协议」的思路可以直接搬到任何多模态实时系统。
3. **一个反差极强的事实（也是最大的坑）**：28.2K star、35 个月、756 个 commit 的仓库里，`grep` 全仓 Python/JS/Vue 源码，**TDM / OmniAgent-Flow / DuFlex / LES 2.0 零命中**。官方文档自陈 DuFlex 仍是「first steps toward putting this paradigm into practice」，而文档声称存在的 `eval_mm/OmniLiveAct` 评测目录**在仓库里根本不存在**。想研究它的旗舰架构，必须去 HF `trust_remote_code`、PyPI `minicpmo-utils` 和 `llama.cpp-omni` 里挖。
4. **知识封装的范本**：`docs/SKILL.md` 把「怎么把 MiniCPM-o 跑起来」写成了 Agent 可执行的 SOP——实测调参（首音色延迟 2.1s→0.9s、专家命中率 77%→93%）、隐性契约（目录必须叫 `token2wav-gguf/`、`prompt_cache` 必须 5 步、worker 单会话）、错误码→根因对照表。这是「把运维经验封装成 Coding Agent 能吃的 SOP」的完整示范。

## 项目展示

![MiniCPM-o 5.5 · 原生全双工全模态 Agent 模型](https://raw.githubusercontent.com/OpenBMB/MiniCPM-o/main/assets/minicpmo5dot5/minicpm-o-5_5.png)

全双工能力雷达图（五个维度的基准表现，仓库里信息密度最高的一张图）：

![全双工基准雷达图](https://raw.githubusercontent.com/OpenBMB/MiniCPM-o/main/assets/minicpmo5dot5/duplex_radar.png)

单工多模态基础能力雷达图：

![单工能力雷达图](https://raw.githubusercontent.com/OpenBMB/MiniCPM-o/main/assets/minicpmo5dot5/simplex_radar.png)

六项全双工基准与 GPT-Live-1 / Qwen3.8-Omni / Doubao-Seed-Realtime-1.0 / Gemini 4 Live 的正面对比表：

![全双工基准对比表](https://raw.githubusercontent.com/OpenBMB/MiniCPM-o/main/assets/minicpmo5dot5/duplex_table.png)

官方演示视频（含 VAD 打断与工具调用的完整交互演示）：

[YouTube: MiniCPM-o 5.5 演示](https://youtu.be/VZRT1rIzvOo)

![演示视频封面](https://raw.githubusercontent.com/OpenBMB/MiniCPM-o/main/assets/minicpmo5dot5/video_cover.png)

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/openbmb/minicpm-o |
| Star / Fork | 28,202 / 2,219（watcher 169；51 open issues + 36 open PR） |
| 代码行数 | 31,877 行（Python 79.2% / YAML 9.0% / SVG 7.5%，261 文件）——扣掉 `assets/` 约 2,400 行 SVG 演示物料后，实际自研代码仅约 3,400 行 |
| 项目年龄 | 35 个月（2024-01-29 建仓，2024-02-01 首提） |
| 开发阶段 | 密集开发，但属**事件驱动型**：2024-05 单月 149 commit 为历史峰值，2025 年全年仅 146 commit 且 4 个月近乎空转，2026-12（28）冲高对应 5.5 发布冲刺 |
| 贡献模式 | 核心少数 + 社区（57 人，Top 贡献者 yiranyyu 占 38.3% 的 GitHub 贡献 / 30.2% 的 git commit；周末占比 12.3%、深夜 19.7% → 严格作息的工作日开发，判定为职业项目） |
| 热度定位 | 大众热门（28.2K star，2025-01-19 曾登 GitHub Trending 第一 + HF Trending 第二） |
| 质量评级 | 代码「一般」 文档「优秀」 测试「无」 CI/CD「无」 依赖管理「一般」 LICENSE「优秀」 |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

owner 是组织 **OpenBMB**（Open Lab for Big Model Base，7,784 followers，2021-09 注册，95 个公开仓库），README 署名 **THUNLP（清华 NLP）+ ModelBest（面壁智能）** 双主体——研究机构出方法、商业公司出托管服务，是国内大模型开源的顶级配置。组织矩阵横跨语音（VoxCPM，47K star）、视觉（MiniCPM-V）、全模态（MiniCPM-o）、RAG（UltraRAG）、Agent 桌面端（CPM-o Desktop）、推理引擎（llama.cpp-omni），构成「模型 + 工具链 + 端侧应用」的完整闭环。

贡献结构上，**主作者 yiranyyu 占 38.3% 的 GitHub 贡献（按 git commit 统计为 30.2%，Top 2 是 iceflame89 70 次）**，且贡献分散在文档与资源而非代码——**代码层面的 bus factor 比数字显示的更低**。

### 问题判断

他们看到的是**「全双工交互被云端闭源锁定」**这个结构性问题：轮次式半双工是主流（Gemini Live 转静默中位 1.11s、无手动 VAD、静默也按 $0.09/min 全价计费），纯全双工开源模型（Moshi/PersonaPlex）又缺视觉和工具，端侧算力墙则卡死了「能本地跑」这个选项。

**时机判断很准**：2 年前端侧装不下全模态；闭源实时 API 按连接时长计费的结构在未来也不可能跑；现在 MoE + LES 把 35B 压进 7.58 GiB，端侧窗口才刚打开。

更值得注意的是他们的**「先造尺子」路径**：自建 OmniLiveAct 基准，填补「实时音画事件触发的端到端工具调用」这一评测空白（既不是离线视频问答、也不是静态工具调用、也不是纯语音全双工）。**没有现成尺子就自己造尺子**——这是学术型团队推动工程标准化的典型路径。

### 解法哲学

核心价值观一句话：**「时间线对齐优先于串行拼接」**。不把视频/音频/工具拼成一条长 prompt，而是建模成同一条毫秒级时间轴上的并发事件流。

配套三条明确的取舍：
- **大而全，但分层交付**：每层能力拆到不同仓库（模型权重在 HF/ModelScope，推理在 `llama.cpp-omni`，Agent 在 CPM-o Desktop）
- **性能优先，但有降级开关兜底**：`--disable-fc` 显式关掉功能调用，因为 FC 需约 1.25s/s 算力超出预算 25%，而 duplex 只需约 0.8s/s——**把「做不到」写成一个可配置的开关，而不是假装没这回事**
- **明确不做什么**：5.5 **不做**端到端 CUA（README 直接坦承），把长程任务外包给后台 agent；DuFlex **不引入**外部状态机

### 战略意图

MiniCPM-o 是 OpenBMB 的**旗舰与门面**，同时是整个模型矩阵的技术锚点与流量入口（README 三件套合计 781 次修改，占 Top 10 修改量的 63%——这个仓库把「对外表述」当一等工程目标经营）。

商业化在 **ModelBest 托管 API**（modelbest.ai 海外站 / modelbest.cn 国内站），但**不是 open-core**：代码、权重、量化文件、基准、数据集全部 Apache-2.0 或 CC 标注开源。组织愿景也从「AGI for Lives」改成了 **「AI for Lives」**，并提出「密度定律」——单位参数最大智能约每 3.5 个月翻倍。

生态策略一句话概括：**把「谁能跑起来」当首要竞争力**——多后端 Day-0（vLLM / SGLang-Omni / llama.cpp / Ollama）、多硬件 Day-0（昇腾 / Intel / AMD / 沐曦 / 后摩 / 原粒 + FlagOS 打通平头哥、海光、摩尔线程、昆仑芯）、双权重分发（HF + ModelScope）。

## 核心价值提炼

### 创新之处

1. **时间片协议 + 异步工具事件回注**（新颖度 4/5 | 实用性 4/5 | 可迁移性 高）
   仓内可验证的痕迹在 `web_demos/minicpm-o_2.6/model_server.py:459`：`cnts = ["<unit>", self.image_prefill, audio_np]`——每秒视频帧配一秒音频组成一个 `<unit>`，这就是 TDM 的协议层残留。而 5.5 的文档给出了完整的四段式调用序列（观察 → 开口 → 静默 → 工具 → 结果回注）。
   **可迁移性最高的一条**：任何「多输入流实时交互」的系统都能用这套时间片协议。

2. **双层打断机制：外层声学 VAD（粗）+ 内层语义 listen/speak 决策（细）**（新颖度 3/5 | 实用性 4/5 | 可迁移性 高）
   关键设计：VAD **不是降噪器，而是 turn 边界判定器**。`web_demos/minicpm-o_2.6/vad_utils.py` 用双阈值迟滞（0.7 触发 / 0.55 释放）、`temp_end` 静音容忍回滚、**padding 平分给前后段而非各自截断**（避免吃掉对方语音）、VAD 窗口（5 chunk）与 prefill 窗口（200 样本）解耦。
   **这三条参数化技巧（迟滞 + 回滚 + padding 平分）可以直接抄到任何流式对话产品。**

3. **context mask 统一 loss 位置的跨 LLM 族 SFT 数据层**（新颖度 2/5 | 实用性 4/5 | 可迁移性 高）
   `finetune/dataset.py` 让 minicpm / llama3 / qwen 三种 LLM 族产出统一的 `(input_ids, context, raw_msg)` 中间表示，用 context mask 决定哪一段算 loss。**把「序列拼装」和「loss 对齐」解耦**——是训多模态 SFT 时最容易踩坑的地方，值得直接复用。

4. **对数宽高比选网格的图像切片**（新颖度 3/5 | 实用性 4/5 | 可迁移性 高）
   `omnilmm/model/resampler.py` 不按固定分辨率切图，而是按对数宽高比选网格，避免宽高比极端时浪费 token 或拉伸。

5. **Agent-native 运维手册范式（SKILL.md）**（新颖度 4/5 | 实用性 5/5 | 可迁移性 高）
   把「怎么部署、怎么调参、哪里会踩坑」写成 Agent 可执行的 SOP。**这是本仓库最值得抄的东西**，且与模型版本无关。

6. **基于自建基准反推模型设计的闭环**（新颖度 4/5 | 实用性 4/5 | 可迁移性 中高）
   OmniLiveAct 把「实时性」与「正确性」拆成独立子指标后，暴露出 MiniCPM-o 35.0 vs Gemini 4 Live 6.3 的差距**主要不在参数语义**（75.0 vs 61-73），而在**触发时机命中率**（54.6 vs 19-22）与**工具名准确率**（59.8 vs 23-27）。指标拆解方式本身就是方法论。

7. **「不实现、只做消费方」的边界纪律**（新颖度 2/5 | 实用性 4/5 | 可迁移性 高）
   仓库明确不实现推理引擎、不实现模型本体、不实现 DuFlex 框架，专注部署与评测资产。**边界清晰是优点，但需要读者主动去别的仓库补齐拼图。**

### 可复用的模式与技巧

1. **时间片协议**：把并发多流建模成统一时间轴上的原子单元 — 适用场景：[实时多模态系统、语音助手、IoT 设备交互]
2. **双层打断**：声学层判边界 + 语义层判意图 — 适用场景：[任何流式语音对话产品]
3. **VAD 后处理参数化**：双阈值迟滞 + 静音容忍回滚 + padding 平分 — 适用场景：[打断体验优化、字幕切分]
4. **context mask 统一 loss 位置** — 适用场景：[多模型族的多模态 SFT 数据管线]
5. **对数宽高比选网格切片** — 适用场景：[任意分辨率 VLM 的图像预处理]
6. **Agent-native 运维手册**：把隐性契约与错误码→根因表写进 SKILL.md — 适用场景：[任何需要让 Coding Agent 接管运维的项目]
7. **显式化「不做的事」**：用 `--disable-fc` 这类降级开关把能力边界写成可配置项 — 适用场景：[算力受限的端侧部署]
8. **双轨分发模型权重**：HF + ModelScope 双站（兼顾海外与国内） — 适用场景：[国内开源模型]
9. **端侧三层链路 + 能力协商注册**：端侧模型 + worker + 前端三层，前端通过注册表协商能力 — 适用场景：[端侧 Agent 应用架构]
10. **「前台薄、后台厚」的 Agent 分层**：前台只做双工交互，长程任务交给后台 agent — 适用场景：[任何 Agent 产品的前后台拆分]

### 关键设计决策

**决策 1：TDM 用「内容数组 + 特殊 token」而非结构化多流对象**
- 问题：视频、音频、思考、语音输出、工具调用五路并发，要塞进一个 LLM 的输入序列
- 方案：拍平成内容数组，用 `<unit>` / `<image_prefill>` 等特殊 token 标记时间片边界
- Trade-off：**牺牲表达力换取实现极简**——代价直接体现在 #848：vLLM 路径需要交错占位符、分段输入、音频专用 chat template 三个额外机制才能对齐，用户反馈「经常只总结视觉流、忽略音频」
- 可迁移性：**高**（序列化策略可移植，但必须配套规划多模态 placeholder 体系）

**决策 2：模型权重与推理实现外置，仓库收敛为「门户 + 训练栈 + 评测资产」**
- 问题：一个仓库同时装模型代码、训练代码、推理代码、评测代码会立刻失控
- 方案：模型走 `transformers>=5.27.0` + PyPI `minicpmo-utils` + HF `trust_remote_code`；推理走 `llama.cpp-omni`；本仓只留 `omnilmm/`（2.6 时代 Mistral 骨干封装）+ `finetune/` + `eval_mm/` + `docs/`
- Trade-off：**换来清晰的边界与低维护成本，代价是「读代码理解旗舰架构」这条路彻底走不通**——本仓 `omnilmm/` 与 5.5 的 Qwen3.5 MoE **没有任何代码关系**
- 可迁移性：**高**（多模型组织普遍采用「门户仓 + 实现仓」分层）

**决策 3：评测框架 vendored 魔改而非 submodule**
- 问题：通用评测框架不支持 omni 音视频输入与特殊 chat template
- 方案：把 VLMEvalKit 整份拷进 `eval_mm/vlmevalkit`（172 次修改，全仓最热目录）并侵入式改造
- Trade-off：换来「能跑通自家模型的特殊接口」，代价是**上游升级冲突与长期维护负担**，且 `eval_mm/vqaeval` 与 `eval_mm/vlmevalkit` 两套评测栈并存
- 可迁移性：**中**（短期高效，长期会付利息）

**决策 4：Trainer 显式 CrossEntropy + PEFT 前向钩子**
- 问题：PEFT 的 LoRA 包装默认不吐 loss，训练脚本拿不到 loss 就得手动算
- 方案：`trainer.py` 里显式算 CrossEntropy，并用 `_enable_peft_forward_hooks` 把 loss 钩进前向
- Trade-off：侵入式、耦合 PEFT 内部实现，升级易碎；换来对 loss 位置与缩放的完全控制
- 可迁移性：**中**（懂 PEFT 内部机制的人才用得上）

**决策 5：显式化「不做的事」并配降级开关**
- 问题：功能调用需要约 1.25s/s 算力，端侧预算超 25%
- 方案：不假装能做，提供 `--disable-fc` 开关；README 直陈「5.5 尚未独立支持端到端 CUA」
- Trade-off：**牺牲开箱即用的全功能，换来诚实的成本账本和可预期的部署体验**
- 可迁移性：**高**（端侧项目通用）

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | MiniCPM-o 5.5 | Qwen3-Omni-30B-A3B | Moshi | Gemini Live Duplex 1 |
|------|---------------|------------------|-------|-------------------|
| 全双工 | ✅ 原生（Omni-Flow + TDM） | ❌ 本质半双工 | ✅ 原生（仅英语） | ✅ 原生（2026-12 v1beta） |
| 视觉输入 | ✅ 视频流 | ✅ 视频 | ❌ | ✅（1 FPS JPEG） |
| 工具调用 | ✅ Agent 原生 | ⚠️ 有工具但非全双工内 | ❌ | ✅ |
| 端侧可跑 | ✅ 7.58 GiB（厂商值） | ❌ bf16 15s 视频约需 78.85 GB VRAM | ⚠️ PyTorch 需 24 GB GPU | ❌ 纯 API |
| 权重可得 | ✅ Apache-2.0 | ✅ Apache-2.0 | ✅ CC-BY 4.0 | ❌ 闭源 |
| 延迟 | P95 帧级决策 0.88s（厂商值） | — | ✅ 理论 160ms / L4 约 200ms | 转静默中位 1.11s |
| 成本 | 自托管，一次性硬件投入 | 自托管 | 自托管 | **按连接时长计费**（音频 $0.09/min、带视频 $0.105/min，静默全价） |
| 论文 | ❌ 5.5 无 arXiv | ✅ | ✅ | ✅ LiveAV-Bench Index 72.8 |

### 差异化护城河

- **生态护城河最强**：多后端 Day-0 + 多硬件 Day-0（昇腾/Intel/AMD/沐曦/后摩/原粒 + FlagOS 打通平头哥、海光、摩尔线程、昆仑芯）+ HF/ModelScope 双分发 + Ollama 收录。**在端侧模型这条赛道上，「部署渠道覆盖度」就是模型价值的一半**——而这是最难被快速复制的，因为它是长期积累的适配工作量，不是算法。
- **信任护城河**：清华 + 面壁双背书、3 篇 arXiv 技术报告、Apache-2.0 全量开源权重（第三方能逐层比对权重直方图——这在 #196 抄袭指控事件中被实战验证）、自建公开基准、学术归属零容忍（#196 维护者「深感震惊」，置顶并分配 6 人专门调查、承诺公开结果）。
- **技术护城河中等且在收窄**：本质是**系统整合力**而非独占算法。TDM 思想可被任何人复现，MoE 主干来自 Qwen3.5，评测框架是改的 VLMEvalKit。真正难复现的是「四要素同时成立」的整合结果。
- **裂痕**：5.5 核心创新无论文、无仓内实现、无复现步骤。

### 竞争风险

按可能性排序：
1. **Gemini Live Duplex 持续降价 + 体验追平**（最危险）——它的成本结构（按连接时长、静默全价）对「常驻监听」场景是致命的，MiniCPM-o 的端侧方案会持续承压
2. **NVIDIA 补全模态**——PersonaPlex / Haru 已经在做全双工，只差视觉与工具调用，一旦补齐，MiniCPM-o 唯一的「四合一」优势立刻蒸发
3. **芯片原厂自研端侧 omni**（高通、苹果、端侧模型厂商自研语音+视觉栈）——它们有硬件入口优势，且不需要背负「下载 25 GB 权重」的负担
4. **Qwen 开源版**——可能性低：阿里 2026 年已把下一代 omni（3.5-Omni / 3.8-Omni-Realtime）转为 API-only，开源前沿主动让出

### 生态定位

位于模型层与应用层之间的**「可自托管端侧全模态 Agent 底座」**。它不与闭源正面竞争服务市场（拼不了规模与并发），而是抢占**「可私有化 + 可定制行为」**这个未满足的生态位——数据不出本地、行为可由 DuFlex 配置、权重可二次训练。

下游的继承关系已经形成：Realtime-Venus（蚂蚁+清华）保留了 Qwen3.5 主干 + SigLIP2 视觉编码器 + Whisper 音频编码器 + S3 语音 token 的组合，把 MiniCPM-o 4.5/5.5 架构继续训练并演化出「异步委派」；腾讯混元 Gander、上海 AI Lab Sage-Interaction 同样以它为底座。**这个仓库的价值有相当一部分体现在下游继承者的架构选择上。**

## 套利机会分析

- **信息差**：**存在，且位置很具体**。MiniCPM-o 本身 28.2K star 不是套利标的（流量红利早被吃完），但**「5.5 版本刚开源三天、第三方独立实测仍是空白」是真空地带**。已知缺口：7.58 GiB / 0.88s 的压缩级别与上下文长度未披露、无可复现步骤、托管 API 定价页至今只有 4.5 没有 5.5、一个第三方实测给出 BF16 全精度约 72 GB（16 个权重文件）/ GGUF Q4_K_M 约 21.2 GB / RTX PRO 6000 上占 25.5 GB 显存 / 冷启约 25 秒 / 打断后约 1 秒内停止说话。**谁先补齐「5.5 的独立复现报告」，谁就吃到这波内容红利。**
- **技术借鉴**：TDM 时间片协议、VAD 的三条后处理参数（迟滞/回滚/padding 平分）、context mask 统一 loss 位置、对数宽高比切片——**这四条与具体模型无关，全部可以直接搬进自己的项目**。
- **生态位**：中文开源全模态 Agent 生态的**事实底座**。想找「能本地跑、能接工具、能听能说能看」的开源模型，绕不开它。
- **趋势判断**：**符合趋势且有先发优势，但窗口在收窄**。全双工 + 多模态 + 端侧是明确方向（芯片原厂、闭源厂商全在往这走），MiniCPM-o 的先发优势在**部署渠道覆盖度**上——这部分不会因为对手变强而消失。风险在于对手（尤其 NVIDIA）一旦进场会同时带来更好的模型和更好的部署适配。

## 风险与不足

1. **旗舰实现不在仓库里**（最严重）。只看 `omnilmm/` 会得到完全错误的结论——那是 2.6 时代的 Mistral 骨干封装，与 5.5 无代码关系。核心创新零命中，文档承诺的 `eval_mm/OmniLiveAct` 目录不存在，DuFlex 自陈尚未落地。
2. **零测试、零 CI**。全仓 0 个测试文件，commit 类型分布里 Test = 0.0%，`.github/` 只有 6 个 Issue 模板、**没有任何 workflow**。评测脚本事实上承担了回归测试的职责。
3. **依赖树冻结在 2024 上半年且与实际需求矛盾**。`requirements.txt` 钉在 `torch==2.1.2` / `transformers==4.40.0` / `gradio==4.41.0`，而 5.5 实际要求 `transformers>=5.27.0`；还含内网 OSS 直链 wheel（第三方部署必 404）。无 lock file、无 dev 依赖分组。
4. **模型版本与 Git tag 脱钩**。全仓仅 1 个 tag `20250527`、1 个 Release，但模型已迭代 5 代——**想追溯「某模型版本对应哪段代码」在 git 层面几乎不可能**，这是下游复现的实质障碍。
5. **量化文件异步发布导致过期**（#447，30 条评论）。官方 demo 读出 3,902.10、本地 GGUF 读出 5,902.10；维护者承认大量 GGUF 已过期，且问题并非量化本身（F16 也能复现）。最终归因之一是**官方 demo 用 beam search、本地用采样**，即使极低温度也不等价。
6. **代码质量硬伤**。`except Exception` 73 处、裸 `except:` 11 处；`finetune/dataset.py:82` **随机重取样本会永久隐藏坏数据且无告警**；`omnilmm/model/utils.py` 里 `auto_upgrade` 完整定义两遍；`self.vision_config = lambda x: None` 伪装成属性；`resampler.py` 保留 Alibaba Cloud 版权头。
7. **目录与版本脱节**。`web_demos/minicpm-o_2.6/` 改了 94 次仍是全仓第二热目录，但**目录名停在 2.6 而当前模型是 5.5**——这是新人最容易踩的坑。
8. **文档有两处硬伤**：近 4 次发布未完整收录进 CHANGELOG；5.5 的文档全是「用法说明书」，**没有 TDM 时序图 / DuFlex schema / LES 算法细节**——旗舰创新恰恰没有设计文档。
9. **benchmark 全为厂商自报**，且 5.5 无 arXiv 论文、无可复现步骤、托管 API 无定价表。

## 行动建议

- **如果你要用它**：**先确定你的场景是否真的需要「全双工 + 视觉 + 工具」三合一**——这是它唯一无可替代的地方。如果只是语音对话，Moshi / Haru 更轻更快；只是图文问答，MiniCPM-V 4.7 的 SRFT 路线更省心。选它的理由只有一个：**你要在端侧同时做「看屏幕 + 听人说话 + 回答 + 动手」**。部署上建议直接用 `llama.cpp-omni`（已实测 Q4_K_M 约 25.5 GB 显存 / 16K 上下文 / 冷启约 25 秒），并**务必自己跑一遍 demo 与本地的一致性对比**——官方 demo 默认 beam search，本地是采样，别相信「官方 demo 的输出」。
- **如果你要学它**：重点看四处——① `web_demos/minicpm-o_2.6/vad_utils.py`（VAD 迟滞 + 回滚 + padding 平分）、② `web_demos/minicpm-o_2.6/model_server.py:459` 的 `<unit>` 时间片协议、③ `finetune/dataset.py` 的 context mask 统一 loss 位置、④ `docs/SKILL.md`（Agent-native 运维手册范本）。**不要**试图从 `omnilmm/` 读出 5.5 的架构——读不到。
- **如果你要 fork 它**：① **补 CI 和最小测试**（哪怕只锁住 demo 的冒烟行为），这是全仓最大的价值洼地；② **把量化文件发布与代码发布对齐**（#447 的根因），并把 beam search / 采样的差异写进文档；③ **打上语义化 tag 并与模型版本绑定**，解决复现性断层；④ **修 `dataset.py:82` 的静默丢数据逻辑**，至少加一条告警；⑤ 升级依赖树并修 `transformers` 版本矛盾。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | https://deepwiki.com/OpenBMB/MiniCPM-o （已收录，含 MiniCPM-o Series 章节） |
| Zread.ai | 未能验证（返回 403，探测受限，非确定性的「未收录」） |
| 关联论文 | [MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction](https://arxiv.org/abs/2604.27393)（36 作者，2026-04-30） |
| 关联论文 | [MiniCPM-V 4.5: Cooking Efficient MLLMs via Architecture, Data, and Training Recipe](https://arxiv.org/abs/2509.18154) |
| 关联论文 | [MiniCPM-V: A GPT-4V Level MLLM on Your Phone](https://arxiv.org/abs/2408.01800) · [RLAIF-V 对齐方法](https://arxiv.org/abs/2405.17220) |
| 下游继承者 | [Realtime-Venus（蚂蚁 + 清华）](https://arxiv.org/abs/2609.13814) |
| 在线 Demo | [海外 playground](https://platform.modelbest.ai/playground/duplex) · [国内 playground](https://platform.modelbest.cn/playground/duplex) |
| API 文档 | https://platform.modelbest.ai/console/docs/api/o5_5 |
| 文档站 | https://minicpm-o.readthedocs.io （302 → [MiniCPM-V-CookBook](https://opensqz.github.io/MiniCPM-V-CookBook/)） |
| 官方模型页 | https://openbmb.cn/en/model/minicpm-o-5-5 |
| 桌面端应用 | https://openbmb.cn/en/application/cpm-o-desktop |
