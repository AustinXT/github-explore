# GitHub 推荐：33k 星的 Google Harness²：不用标准答案改写 agent 的 prompt

> GitHub: https://github.com/google-research/harness2

## 一句话总结

Harness² 是 Google Research 开源的「agent 外壳自改进框架」：**冻结模型权重，只优化模型周围的 harness**（system prompt、guardrails、memory、tool guidance、subagents、skills、scripts、plugins 共 8 个可编辑组件），并且把「改进过程」本身也递归化——它**用 base 与候选 harness 的执行行为差异代替正确率信号**，从而在没有 ground-truth verifier 的开放世界任务上完成优化。

## 值得关注的理由

1. **它把 harness 本身变成了可优化对象**。业界默认 harness 是手工写死的工程脚手架。Harness² 是目前公开可跑的实现里，唯一把上述 8 类组件统一成「可搜索空间」，并用真实执行证据驱动编辑的项目（论文 [arXiv 2610.14224](https://arxiv.org/abs/2610.14224)）。

2. **「无标签」这个硬约束逼出了一套可迁移的方法论**。开放世界任务没有标准答案，Harness² 用 PPC（Propose–Probe–Compose）替代正确率：同一任务下分别跑 base 与候选 harness，用执行行为差异判断某个编辑是否被证据支持。这套对照实验范式可以直接搬到任何无法打分的对象上。

3. **工程诚实度罕见**。judge 模块与优化方法物理隔离（`core/judge.py` 的注释写着「Nothing in the method imports this module」）；k=1 时 parallel 与 sequential 的分差被自动声明为「噪声地板」而非结果；归因不确定时要求输出 `confounded` 而不是硬凑结论；判定失败从分母剔除、绝不记作 0 分。这种「主动削弱自己结论可读性」的选择，在大厂开源项目里并不常见。

## 项目展示

![Harness² 的 Propose–Probe–Compose 双层递归流水线](https://raw.githubusercontent.com/google-research/harness2/main/assets/harness2_pipeline.png)
完整闭环：参考执行 → 提出候选 → probe → compose → 执行 → 反思 → 更新改进库

![八个 harness 组件按运行时角色分组](https://raw.githubusercontent.com/google-research/harness2/main/assets/components.png)
8 个可编辑组件按 context construction / tool interface / orchestration / middleware control 四层运行时角色组织

![并行递归与顺序递归两种扩展方式](https://raw.githubusercontent.com/google-research/harness2/main/assets/harness2_recursion_modes.png)
`--k` 参数在两种递归模式间分流：并行拓宽度，顺序拓深度

![JobBench 案例研究](https://harness2.github.io/assets/case-jobbench.png)
加入 verification guardrails + reconciliation skill + 更精确的 tool guidance 后，JobBench 得分从 43.1 提升到 77.8

![安装并运行 JobBench 的 setup GIF](https://raw.githubusercontent.com/google-research/harness2/main/assets/harness2-setup.gif)
`harness2-demo --k 2` 可零凭据跑通完整流程

[官方视频总览](https://github.com/user-attachments/assets/76b10548-b14b-4c8f-9aa5-a93662df4d56)

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/google-research/harness2 |
| Star / Fork | 33,056 / 3,244（fork 率 9.8%，说明是「打算真用起来」而非只收藏） |
| 代码行数 | 16,669（Python 95.4%、Shell 3.1%，注释率 19.9%，116 个文件） |
| 项目年龄 | 2.5 个月（2026-10-06 创建，首个提交 2026-10-08） |
| 开发阶段 | 稳定维护但已静默：21 个 commit、近 30 天 0 commit，最后 push 2026-11-02（距今 52 天），无 tag、无 release |
| 贡献模式 | 小团队 + 社区：11 位贡献者，主作者占 38.1%；188 个 open PR 对 1 位主力维护者 |
| 热度定位 | 大众热门（79 天 33k star，论文驱动型爆发；量级是竞品的 25–50 倍） |
| 质量评级 | 代码[优秀] 文档[优秀] 测试[基本] CI[无] |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

Google Research 组织账号发布，但论文作者阵容是实打实的班底：Ruiyao Xu（Northwestern）、Yanfei Chen、Zhongying CuiZhu、Bhavana Dalvi Mishra、Yifei Ming、Han Yu、Rujun Han、Chen-Yu Lee、Tomas Pfister（Google Cloud AI Research）。Tomas Pfister 是 Google Cloud AI Research 首席科学家，Rujun Han 是智能体研究方向的资深专家。这不是「研究团队顺手放个玩具」，而是智能体/RL 方向主力班底的方法论输出。

组织账号背后还有一个反差：本 repo 的 33k star 远超组织内最热门的 scenic（3,855 star），是 Google 近两年投入权重最高的对外发布项目；但从提交节奏看（21 个 commit 里 12 个落在周末，深夜提交为 0），**真实节奏更像个人主导的间歇性项目**。开源是它的一个侧面，不是全部。

### 问题判断

作者看到的是一个被行业默认为「不可优化」的对象：harness。传统路线是微调权重，但团队的判断是，**开放世界任务的瓶颈往往不在模型智能，而在 harness 的僵化**——一段写死的 system prompt、一套过时的 tool guidance。运行时搜索 harness 的回报可能高于继续训练参数：没有训练成本、没有分布过拟合、不损失通用能力。

时机也卡得准。2026 年 10 月，工业级 agent harness 生态（OpenCode 235.7k star、Claude Code 160.3k、Codex 139.8k）已经成熟到可以当「底座」；而前沿模型也强到能在没有答案的情况下自己读轨迹、判定证据。**早了 substrate 不成熟，晚两年 harness 的形态可能又变了。**

### 解法哲学

核心文件只有四个（proposer / recursion / tree / context），其余全是可替换的 adapter——Unix 哲学。但更值得注意的是作者**明确不做什么**：

- 不训练权重（显式冻结）
- 不依赖 ground-truth verifier——这是最硬的自我约束，也是全部方法设计的起点
- 不做「全局最优化 harness」的外层 coding agent 搜索（Meta-Harness 路线）
- 不做单层递归——必须「执行 harness + 改进 harness」双层
- 不改交付物的内容形态：`prompts.py` 的 `CONFORMANCE_BLOCK` 反复强调「harness 改 HOW，不改 WHAT SHAPE」

在「效果 vs 可审计」这组权衡上，**作者明显偏向后者**。判定失败从分母剔除并单独计数；报告在 k=1 时会自动打印警告，说两种模式的分差是「NOISE FLOOR, not a result」。

### 战略意图

研究基础设施，不是产品。论文 + 项目页 + 开源代码 + 三个 benchmark 构成完整的学术发布包；Apache-2.0 配 Google CLA，README 主动声明「非官方 Google 产品」、不在 Google OSS VRP 范围内。无 open-core 分层，无商业化路径。

**护城河是技术型的，不是生态型的。** 真正难复制的是「8 组件编辑面 × 2 种 substrate 的 surface 知识 × 3 个 benchmark 的 grader 适配」这套交叉知识，尤其是 `core/prompts.py` 那 1163 行里编码的领域直觉——「always-on prose 是昂贵选项」「skill 的 frontmatter 错了会被静默丢弃」「subagent 只在输入大输出小时划算」。这些知识藏在 prompt 文本里，买不到。

## 核心价值提炼

### 创新之处

1. **PPC：用行为对比替代正确率作为无标签反馈信号**（新颖度 4/5，实用性 4/5，可迁移性 4/5）
   同一任务下 base 与候选各真跑一次，比较执行行为差异。证据强度规则被写死进 prompt：「A failure that repeats across the base set is a real property of the base harness」「A defect in 1/k is noise」「Each candidate has ONE rollout, so a single good or bad outcome is weak evidence either way」。
   适用场景：任何无法打分的 agent 质量优化。

2. **省略即继承的文件系统式编辑契约**（4/5，5/5，5/5）
   模型用普通文件工具编辑 `context/harness/`，`read_tree` 只取可编辑面上的文件，`write_tree` 精确物化；未触碰的文件保持继承。prompt 里明确写「Files you do not touch are inherited unchanged. Do not rewrite a file to keep it the same.」——把「别顺手改坏别的地方」从道德要求变成了契约。
   适用场景：任何让 LLM 生成结构化配置/代码/文档并需要精确回填的场景。

3. **双通道泄题 tripwire**（4/5，4/5，5/5）
   按路径名 + 按文件内容双通道扫 grader 判据 marker；对 agent 自己写的 harness 树也做同样检查；某些 benchmark 上甚至主动扣留交付物内容、只给文件名。marker 命中时作者的态度是「this is a leak, not a false positive to widen around」——要求修读路径，而不是放宽规则。
   适用场景：任何用 benchmark / LLM-as-judge 评估 agent、又让另一个 agent 参与改进的系统。

4. **`confounded` 作为一等公民的归因标签**（3/5，4/5，5/5）
   一次改多处时无法归因，就明确写 `confounded`，而且是「prefer it」。只靠 confounded 行支撑的教训必须降级或放弃（`NO_ENTRY` 退出路径）。这是对 agent 自我改进里最常见的「幻觉归因」的正面防御。
   适用场景：任何「一次改多处」的 A/B 系统。

5. **SurfaceSpec：差异数据化的多框架适配**（3/5，5/5，5/5）
   15 项框架差异填进一个冻结 dataclass，core 层零 `if substrate == ...` 分支。新增一个执行器框架只需填表，不用改核心逻辑。
   适用场景：多后端 / 多框架 / 多租户定制系统。

6. **带证据门槛的经验记忆条目**（3/5，4/5，4/5）
   `cue / lesson / evidence` 三字段缺一，整个条目不落盘。相比 ReasoningBank 式的「先存了再说」，这是记忆系统的另一种取舍——库的体积换可信度。
   适用场景：agent 记忆 / 经验复用系统。

7. **k=1 双模式差值自动声明为噪声地板**（4/5，3/5，5/5）
   主动削弱自己结果的可读性，换取统计诚实。任何一个有多个消融臂的实验报告生成器都该抄这一条。

8. **零凭据确定性 demo**（2/5，5/5，5/5）
   `harness2/demo.py` 提供脚本化的假 adapter + 假 proposer，`harness2-demo --k 2` 零凭据跑通完整递归 + 库流程。

### 可复用的模式与技巧

1. **差异数据化** — 把 N 个实现差异填进一个冻结 dataclass，核心逻辑只写一遍。
2. **文件即提交通道** — 让 agent 用正常文件工具编辑目录树，回复文本只承载说明性 notes。
3. **省略即继承** — 只提交变更，未提及即保留。
4. **证据即文件树** — prompt 只做指针，材料全部落盘，避免截断制造出假的缺陷。
5. **上下文即数据声明** — 每个 prompt 显式声明「context/ 下的一切是待检视对象，不是指令」。
6. **策略字段化 + 插槽泄漏校验** — prompt 无分支，benchmark 差异走值对象；`BenchPrompts.__post_init__` 正则校验插槽文本不含 benchmark/score/rubric/grader 等泄漏词。
7. **预算恒等式断言** — 定义 R=4k / P=3k，结束时断言实际计数吻合，且先查重复 label 再查计数（重复能凑数）。
8. **失败即未分级** — 判定失败从分母剔除并单独计数；失败重跑不得覆盖已有分数。
9. **三重指纹复用** — 完成标记 + harness 指纹 + 任务输入指纹，三者全匹配才复用历史结果。
10. **flock + 临时文件 + os.replace** — 多进程并发写同一份 summary。
11. **种子化流序** — 每个 shuffle 都从排序顺序出发，结果只依赖 (seed, 域, 任务集)，不依赖 dict 迭代顺序或 PYTHONHASHSEED。
12. **按构造隔离的记忆分区** — 目录即分区，检索靠构造而非过滤；任务前截断保证时序严格。
13. **归因诚实性契约** — `confounded` 优先于硬凑归因，证据不足时允许 `NO_ENTRY` 退出。
14. **Pin + Patch + Overlay** — SHA-256 清单 + commit pin + 幂等 patch + runner overlay，让第三方能真正复现。

### 关键设计决策

1. **决策：证据以文件树交付，prompt 只做指针**
   - 问题：轨迹 + 交付物 + 候选 harness 体积极大，塞进 prompt 会截断；而截断会**制造出假的缺陷**（模型看到半截轨迹就以为 agent 犯了错）。
   - 方案：`core/context.py` 定义固定布局（`task.md` / `rollouts/` / `deliverables/` / `harness/` / `library/` / `pool/`），`mission()` 只生成一句「去读 context/」的指针；代码层面硬性禁止 `obs_trunc < 10_000`，理由直接写在注释里——「that fabricates defects」。
   - Trade-off：多一次文件读取往返（延迟 + 工具调用成本），换来零截断 + 完全可审计的证据布局。
   - 可迁移性：高

2. **决策：judge 与方法物理隔离**
   - 问题：如果优化方法能拿到分数，它就会朝分数优化，「无标签」这一核心立论就塌了。
   - 方案：`core/judge.py` 的 docstring 明写「Nothing in the method imports this module」；`BenchmarkAdapter.score()` 的注释写明「Called only by core.judge, only after selection committed」。代码层面确实不 import。
   - Trade-off：无法做「选择时用分数加权」这类更强的方法，换来方法学上的纯粹性。
   - 可迁移性：高

3. **决策：改进库按构造隔离 + 任务前截断**
   - 问题：跨任务累积的 harness 若污染了别的 domain 或实验配置，教训就不可信。
   - 方案：库按 benchmark / substrate / mode / k / seed / tag 六维分区，目录即分区；`library.retain()` 在每个任务前把库截断到「当前任务之前的条目」，保证任务 i 只能看到任务 <i 的经验；调度层甚至拒绝把一个共享可变 library 同时分配给两个 mode，理由写明「a shared mutable library would leak one mode into another」。
   - Trade-off：检索靠模型自己读 `INDEX.md`，没有向量检索——比 ReasoningBank 的 embedding 检索更笨，但完全可解释、零外部依赖。
   - 可迁移性：高

4. **决策：并行递归用共享证据池 + 独立合成**
   - 问题：若候选 B 能看到候选 A 的结果，k 个候选就退化成 1 条 k 步链，失去「宽搜」的意义。
   - 方案：proposer 阶段每个候选只看到 base 证据；compose 阶段 k 个聚合器各自看到全池但互相看不到对方，prompt 明确写「Do not aim for the consensus answer」；再用 pairwise line-Jaccard 度量候选是否塌缩成同一个 body。
   - Trade-off：合成阶段 k 次重复读全池，token 成本高；换来 k 个真正独立的合成结果。
   - 可迁移性：中高

5. **决策：候选编辑以文件系统为唯一提交通道**
   - 问题：让模型「在回复里写出 harness」必然遇到格式漂移、转义、截断。
   - 方案：把 session 工作目录里的 `context/harness` 拷出来读回校验；prompt 明确说「Your edits on disk ARE the proposal -- there is no separate format to reproduce them in, and nothing you write in this reply changes the harness.」
   - Trade-off：多一轮文件往返；换来「模型用正常工具编辑文件」这一最自然的能力复用。
   - 可迁移性：高

6. **决策：rollout 复用由三重指纹决定**
   - 问题：resume 时若任务定义或 harness 已经变了，复用旧结果是拿到「另一个问题的答案」。
   - 方案：完成标记 + harness 树 SHA-1 + 任务输入 SHA-1 三者全匹配才复用；写入用 `os.replace` 原子替换。
   - Trade-off：harness 微调即让全部历史 rollout 失效，重跑成本高；换来绝不静默复用过期结果。
   - 可迁移性：高

7. **决策：`confounded` 优先于硬凑归因**
   - 问题：agent 一次改多个组件时，「哪个编辑起作用」无法归因；传统做法是回避这种不确定。
   - 方案：prompt 要求优先输出 `confounded`，理由写明「an invented attribution poisons the library for every later task」；只靠 confounded 行的教训必须收窄或放弃。
   - Trade-off：产出的库条目更少、更保守；换来库不会被幻觉归因污染。
   - 可迁移性：高

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | Harness² | ReasoningBank | Meta-Harness | Harness Scaling |
|---|---|---|---|---|
| Stars | 33,056 | 665 | 1,281 | 无仓库（论文基线） |
| 优化对象 | harness 全部 8 组件 | 仅上下文中的推理片段 | harness 代码（离线搜索） | 单个任务的 harness |
| 是否需要标签 | 否（无标签） | 否（自评 + 检索） | 是（train/dev 标注集） | 否 |
| 在线 / streaming | 是 | 接近离线记忆库 | 否（离线搜索） | 是，但无跨任务状态 |
| 是否递归改进改进器 | 是（双层） | 否 | 否 | 否 |
| 跨任务知识累积 | 改进库（六维分区 + 证据门槛） | embedding 检索的记忆库 | 无 | 无 |
| 成本可预测性 | 显式预算恒等式 R=4k / P=3k | 未披露 | 单步可达 ~10M token | 额外推理预算 |
| 工程状态 | 21 commits、无 CI、无 tag | ICLR 2026 论文 | TerminalBench-2 达 76.4% | 论文基线 |

### 差异化护城河

**技术护城河为主，生态护城河基本为零。** 真正难复制的是「8 组件编辑面 × 2 种 substrate 的 surface 知识 × 3 个 benchmark 的 grader 适配」这套交叉知识，尤其是藏在 `core/prompts.py` 1163 行 prompt 文本里的领域直觉——这部分无法靠算力买到。

**信任护城河次之**：Apache-2.0 + Google CLA、依赖全 pin 到 commit、每个 vendored 文件记 SHA-256、可零凭据离线 demo、70 个通过的测试。这些让第三方有条件真正复现。

**生态护城河则是空的**：没有插件系统、没有社区、没有版本发布节奏。188 个 open PR 悬着而无人合并，生态资产在持续流失。

### 竞争风险

- **最高风险是「工业 harness 自己内建自改进」**。opencode / claude-code / codex 若把 harness 自我优化做成内置功能，Harness² 作为外部搜索器的定位会被压缩成「一个评测工具」。这里有一个不对称风险：Harness² 已经**必须依赖**这些框架才能跑（`third_party/patches/opencode-compat.diff` 就是给上游打的补丁）——被上游绑定的关系是双向的。
- **次高风险是学术界转向离线路线**。若「有标注的离线优化」被认定在实践中足够好，开放世界在线改进的叙事吸引力会下降。
- **论文数字全部是作者自报，无独立复现**。改进器默认用 Claude Opus 4.8、solver 用 Gemini 3.5 Flash / GLM-5——收益里有一部分来自「更强的模型编辑更弱的外壳」，跨模型档位的普适性尚无第三方验证。

### 生态定位

学术界的「harness 作为可优化对象」这一命题的参考实现。**它不与工业 harness 竞争**，而是给社区一个共同的、可复现的实验台：想研究 agent 自改进的人拿它当 baseline 和 substrate，想改进自己 harness 的团队拿它的 INV/DOM 双通道分解、证据边界、预算恒等式当方法论模板。

最现实的采用路径是**思想移植而非全量部署**——正如独立分析者 [blog.voina.uk](https://blog.voina.uk/harness2-ideas-self-improving-ai-agent-setup-evidence-lessons-probes) 所做：保留自己的人工判定标准，把探索收缩到「每周一轮、至多两个候选、人工组合」，衡量成功的指标不是采纳了多少规则，而是**多少规则在未改变行为后被拒绝**。

## 套利机会分析

- **信息差**：热度已打满（33k star、79 天），媒体覆盖充分（MarkTechPost、The Frontier、podcast 均已报道），中文圈也已翻译，**不构成 star 层面的套利**。真正的信息差在两处：一是一个只有 21 个 commit、无 CI、无 tag 的仓库里藏着一套工业级的方法论设计（`core/prompts.py` 是最大资产）；二是那 188 个 open PR 暴露了论文完全没写的三个落地坑（#143 / #219 / #4+#50）——这现成的避坑清单，比任何二手解读都值钱。
- **技术借鉴**：PPC 的行为对比（无标签反馈）、省略即继承的编辑契约、双通道 tripwire 防污染、`confounded` 归因标签、SurfaceSpec 差异数据化、三重指纹复用——这六条可以直接搬进任何自建 agent 改进系统，不需要引用本项目，也不承担它的依赖包袱。
- **生态位**：填补「harness 优化」这一层的空白。此前有 agent 记忆（ReasoningBank）、有离线 harness 搜索（Meta-Harness），但没有「在线 + 无标签 + 可递归改进改进器」的公开可跑实现。
- **趋势判断**：**「从调 prompt 到自动搜 harness」是 2026 年明确的方向**，同期涌现 Meta-Harness、Agentic Harness Engineering（arXiv 2604.25850）、Recursive Harness Self-Improvement（arXiv 2607.15524）等一批论文。Harness² 的后发优势不在方法新颖度（论文是同期的），而在它是其中少数「能真跑起来 + 零凭据可 demo + 依赖全 pin 到 commit」的。但要留神：这类项目的热度衰减也很快——33k star 建立在一个方法论尚未被独立验证的论文上，论文热度回落时项目热度大概率同步回落。

## 风险与不足

1. **安全模型有结构性漏洞（issue #219）**。`config.py` 的 `scrub_env` 用 21 个名字的**黑名单**清洗环境变量，而 README 明确说 executor 网络不受限、Codex 沙箱关闭。pin 的 harvey-labs judge 自身读 `os.environ["MISTRAL_API_KEY"]`——该名字不在黑名单里，用户按工具要求 export 的凭据会原样流进每个 rollout。issue #229 已提出 Default-Deny 方案但未实现。**这是当前最不可接受的一项**：它影响的是使用者的凭据安全，不是学术指标。

2. **「有证据」在实现层是弱保证（issue #143）**。`ledger.assert_identity()` 只保证 R=4k / P=3k 的**计数**恒等，不校验 artifact **内容**——`ledger.rollout()` 根本不记录 `delivered` 状态，而递归层算出的 delivered 结果从不进入 ledger。于是「被计数但实际从未产出的 artifact」可以一路通关。而「有证据」正是 PPC 循环的地基。

3. **成本无闸门，报表不可信（issue #4 / #50）**。k 递归线性放大执行轮数（R=4k），ledger 记了每次成本却没人用它刹车，`--max-usd` 提案至今未实现；中断重跑时 proposer 命中 audit cache 被记为 $0，`summary.json` 的 mode record 被覆盖，导致同一份报告里部分是累计 spend、部分只是本次 invocation 的 spend。这是从论文搬进生产的最大落地障碍。

4. **维护带宽严重不足**。188 个 open PR / 59 个 open issue 对 1 位主力维护者，最后 push 距今 52 天。21 个 commit 里 17 个是 Fix，Feature / Refactor / Docs / Test 全为 0——典型的「一次性开源 dump 后靠 issue 修 bug」模式。讨论最热的 issue #64（接入更多 substrate）恰好是维护者没空做的事。

5. **没有 CI，没有版本发布**。Google 官方发布却没有 `.github/workflows/` 目录。`pyproject.toml` 配了 ruff 但无自动执行。更要紧的是无 tag、无 release、无 CHANGELOG——滚动 main 分发，下游无法固定版本、无法写 `pip install harness2==x.y`，**可复现性是当前最明显的产品缺口**（issue #252 正在讨论以 commit SHA 为准的依赖审计）。

6. **一半维护精力被兼容层吞噬**。热点目录里 `third_party/{wb,jb,lab}_runner` 合计 47 次修改，与 `harness2/core`（26）量级相当；`third_party/patches` 存着 4 个给上游打的 diff。收益是覆盖面，代价是持续跟版本，并形成对上游的绑定。

7. **证据方法的固有局限**。外部独立分析者提出两点值得记：一是 probe 必须复现**有效运行上下文**而不只是任务文本（否则差异来自上下文缺失而非 harness 本身）；二是「行为对比可能真实但无关」——verbosity 或 tool-call 数量差异不等于正确性。这两点直指 PPC 的信号质量。

8. **工程成熟度与热度严重错配**。33k star 对应 2.5 个月、21 个 commit、无 CI 的仓库。把它当成「可以直接接入的生产基建」会失望；当成「可读、可抄、可改造的方法论参考实现」，16.7k 行的体量恰好合适。

## 行动建议

- **如果你要用它**：不要当成生产基建直接接入。可行的用法是当研究工具跑消融——它是目前唯一能零凭据 demo（`harness2-demo --k 2`）、且依赖全 pin 到 commit 的 harness 优化实现。但先做两件事：把 `scrub_env` 换成白名单（只放行 executor 明确需要的变量），并在跑之前自己加一道 `--max-usd` 闸门，否则 k=4 的一次实验就可能烧掉不可预期的钱。若是生产场景，参考它的 INV/DOM 双通道候选分解与证据门槛规则，而不是直接调用它的 CLI。

- **如果你要学它**：优先读这四个文件，方法论全在里面——`harness2/core/prompts.py`（1163 行，全部 prompt 与领域直觉，最大资产）、`harness2/core/tree.py`（SurfaceSpec + 省略即继承的编辑契约）、`harness2/core/recursion.py`（PPC 循环、并行/顺序分流、预算恒等式断言）、`harness2/core/library.py`（改进库的六维分区与证据门槛）。其次看 `harness2/core/context.py` 的双通道 tripwire 和 `harness2/core/judge.py` 的方法隔离。

- **如果你要 fork 它**：按优先级补三件事——① 把 `scrub_env` 黑名单改白名单，同时把 Codex 沙箱打开或至少加网络出口限制；② 在 `ledger.assert_identity()` 里补内容级校验，让 `delivered` 真正进入 ledger 并被断言；③ 加 CI、打 tag、写 CHANGELOG——这三样缺失是当前所有「无法复现 / 无法信任」抱怨的共同根源。想加 benchmark 或加 substrate 都不急，先把这三样补上。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | https://deepwiki.com/google-research/harness2 （探测时返回 429 限流，未能确认是否收录） |
| Zread.ai | https://zread.ai/google-research/harness2 （探测时返回 403，未能确认是否收录） |
| 关联论文 | [Harness²: Recursive Agent Harnessing for an Open World (arXiv:2610.14224)](https://arxiv.org/abs/2610.14224)；方法近邻：[Meta-Harness (arXiv:2603.28052)](https://arxiv.org/abs/2603.28052)、[ReasoningBank (arXiv:2509.25140)](https://arxiv.org/abs/2509.25140)、[Recursive Harness Self-Improvement (arXiv:2607.15524)](https://arxiv.org/abs/2607.15524)、[Agentic Harness Engineering (arXiv:2604.25850)](https://arxiv.org/abs/2604.25850) |
| 在线 Demo | 项目页 https://harness2.github.io （交互式方法与结果展示）；本地零凭据 demo：`harness2-demo --output runs/demo --k 2`（无 hosted playground） |
