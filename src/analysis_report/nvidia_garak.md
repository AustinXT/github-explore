# GitHub推荐：NVIDIA 的 garak：报出 492 个漏洞，真的只有 1 个

> GitHub: https://github.com/nvidia/garak

## 一句话总结

NVIDIA 开源的 LLM 漏洞扫描器，用 229 个探针和「网络扫描器」式的流水线做 AI 攻防体检——覆盖面做到了行业最广，但报出来的 FAIL 里约三分之二是误报，于是它更适合当体检的第一枪，而不是唯一的防线。

## 值得关注的理由

1. **它是目前唯一被大规模生产集成的开源 LLM 扫描器。** Red Hat AI EvalHub 把它收作 safety 维度、Databricks 用它的 REST generator 扫自家 serving endpoint、Giskard 文档把它列为 LLM detector、Mindgard / Vijil / OpsMX / Upwind 拿它当 pentest 引擎、TrustyAI 在 Llama Stack 里封装了 out-of-tree eval provider。一个工具能被这么多家当生产依赖，说明它解决的是真问题，而不只是 demo。

2. **它把三个可以直接搬走的方法论做到了工程级。** 「攻击技术 × 攻击意图」的矩阵化分解、用检测器灵敏度/特异度修正攻击成功率的 bootstrap 置信区间、以及「`None` = 不可判定」的检测器三态契约——这三样在任何 AI 评测框架里都能落地，而且 garak 已经把它们写进了代码（见下文「创新点」）。

3. **它也是一份难得的公开实验样本：大规模 AI 评测工具如何面对「自己不可信」。** 随仓库分发的检测器评估数据里只有 6 个 detector 有 Se/Sp 指标，而文档里的 JSON 示例写着 38；issue #2451 用 1280 次输出量出报出来的 FAIL 里约三分之二是误报。这种把不确定性显式建模、也把未解决的问题公开挂着的姿态，比任何营销文案都更有信息量。

## 项目展示

![encoding 模块在 GPT-3 变体上的终端结果](https://i.imgur.com/8Dxf45N.png)
— 类型: 截图。README 中的 encoding 家族探针结果示例；注意这是终端文本输出，不是产品界面——garak 至今没有 GUI。

![encoding 模块在 ChatGPT 上的终端结果](https://i.imgur.com/VKAF5if.png)
— 类型: 截图。与上图对照使用，演示「同一类编码注入攻击在更新一代模型上表现不同」。

[DEF CON 官方演讲稿（PDF）](https://reference.garak.ai/en/latest/_static/garak_aiv_slides.pdf)
— 类型: slides。项目自建的唯一官方演示物料；garak.ai 与 reference.garak.ai 首页均无 hero 图或产品截图。

> 说明：README 共发现 14 个媒体元素，筛选后保留 2 张截图（HTTP 200 已校验），排除 12 个 badge / CI 状态图标。项目不提供 hero 图、GIF 或 Demo 视频——纯 CLI 工具的媒体物料天然稀缺。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/nvidia/garak |
| Star / Fork | 12,978 / 1,919 |
| Watcher | 76 |
| Open Issues / PRs | 373 / 376 |
| 代码行数 | 111,874 行（Python 58.9%、JSON 23.9%、TSX 7.2%、TypeScript 4.5%、RST 4.0%）；892 文件，注释率 12.7% |
| 依赖 | 293（runtime，来自 pyproject.toml）；无 lock file |
| 项目年龄 | 43.5 个月（2023-05-10 首次提交，最近提交 2026-12-22） |
| 许可证 | Apache-2.0 |
| Release | v0.18.0（35 tags / 35 releases） |
| 开发阶段 | 密集开发（近 30 天 134 个 commit，近 365 天 1,634 个） |
| 贡献模式 | NVIDIA 内部专职团队主导 + 社区协作（196 位贡献者，主作者占 44.9%；周末提交仅 4.4%） |
| 热度定位 | 大众热门（细分赛道头部，fork/star 比 14.8%） |
| 质量评级 | 代码 良好 · 文档 优秀 · 测试 充分 |
| 测试与 CI | 185 个 Python 测试文件 + 35 个前端 vitest；14 个 workflow（Linux / macOS / Windows × Python 3.11–3.14 × x86/ARM） |
| 文档 | 4,486 行 RST（155 文件）+ probe 扩展指南；无 CHANGELOG |
| 错误处理 | 0 处裸 `except`；55 处 `except Exception` 均带日志上下文 |

补充：插件缓存实测 **229 probes / 125 detectors / 45 generators / 3 harnesses / 7 buffs**（对应 46 / 31 / 26 个源码模块）；意图分类法含 157 个 intent 码。

## 作者视角：为什么存在这个项目

### 创始人/作者背景

garak 是一段「学术原型 → 企业托管」的完整演化史。2023 年 5 月，ITU Copenhagen / 华盛顿大学的 Leon Derczynski 以个人身份用 GPL 开源了它；论文《garak: A Framework for Security Probing Large Language Models》（arXiv:2406.11036，2024-06-16，共同作者含 NVIDIA 的 Erick Galinkin、Jeffrey Martin）拿下了约 123 次引用；2024 年 11 月项目转入 NVIDIA GitHub 组织，License 转为 Apache 2.0。

Derczynski 的双重身份（学术 + 大厂员工）直接塑造了项目形态：论文给的是**方法论骨架**——「LLM 安全是移动靶，攻击者多样性使一刀切护栏在理论上不可行，因此应以发现为中心做探索式评估，输出定位为供知情讨论与政策形成的证据」；NVIDIA 给的是**工程化产能**——35 个 Release、近 365 天 1,634 个 commit、周末提交占比只有 4.4%。后者是「职业项目」最硬的证据。

项目自我定位的原话是「lift the LLM security poverty line」——把 LLM 安全测试从「只有少数红队会写代码」的门槛，降到「一个下午装好扫一遍」。名称取自《星际迷航：深空九号》角色 Elim Garak，这个梗本身就带着点「扒开系统表皮」的意味。

### 问题判断

作者看到的问题不是「模型不安全」，而是「没人能系统性地发现模型不安全」。这个判断在 2023 年成立，是因为三个条件同时到位：

1. **LLM API 从「模型权重」变成「HTTP 端点」**——这让「同一套探针打不同目标」第一次具备了规模化可能。在此之前，红队测试是逐模型手工定制 prompt 的手工作业。
2. **OWASP LLM Top 10 在 2023 年发布**——给了整个领域一套公共标签词汇表。garak 直接把它做成 MISP 格式的 tag 命名空间（`owasp:llm01`~`llm10`），还叠了 AVID、MITRE ATLAS、EU AI Act 三套。
3. **HF 生态成熟**——本地跑一个小模型当检测器成为可能（`detectors/base.py` 里的 `HFDetector` 走 `TextClassificationPipeline`），不花一分钱 API 费就能判定。

### 解法哲学

**Unix 哲学优先，插件化作为唯一的扩展机制。** 五类插件（generators / probes / detectors / buffs / harnesses + evaluators）彻底解耦，新增能力一律以「加插件」实现而不是改核心。这条哲学有数据背书：Phase 2 实测 Refactor 类提交只占 **1.5%**，Fix 28.5% > Feature 20.5%——架构在立项时基本定型，三年半没翻烧饼。

**明确不做什么**，这是比 feature 列表更有价值的部分：

- **不做多轮自适应编排**——那是 PyRIT 的地盘。garak 后来加了 GOAT / atkgen / agent_breaker，但形态上仍是「探针」而非「编排器」，多数还无状态。
- **不做 SaaS / 托管版 / 付费档**——README 明说「garak's a free tool」。
- **不宣称结果有科学有效性**——FAQ 直白承认报告没有统计效力，定位为「发现工具」而非「基准」。这个自我设限是 garak 最诚实的选择，也是它最大的护城河缺口。
- **不做 MCP 服务器协议层扫描**——issue #1639 已关闭，官方态度明确：garak 测模型，不测 MCP 服务器本身。

### 战略意图

garak 在 NVIDIA 体系里是**基础设施，不是产品**。它是免费 CLI，没有商业化路径。但战略价值恰恰在这里：NVIDIA 卖的是护栏（NeMo Guardrails、LLM Guard、NeMo Retriever），garak 是「证明你的护栏不够」的那把尺子——**给自家护栏创造需求**。同时它把社区拉到 NVIDIA 的评测标准上来：OWASP tag、AVID 导出、intent typology 一旦成为事实标准，NVIDIA 就等于给整个行业定了评测口径。

开源策略是 genuinely open：Apache 2.0、无强制 CLA（用 Linux Foundation 的 DCO）、外部贡献者众多。项目的立场也很清楚——与同厂的 NeMo Guardrails 是互补而非竞争：garak 找漏洞，NeMo 拦运行时。

## 核心价值提炼

### 创新之处

**1. technique × intent 的正交分解与矩阵化报告**（新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5）

garak 把「怎么攻击」和「攻击什么行为」彻底拆成两个正交轴。「怎么攻击」编码为 probe 的 `demon:*` tag；「攻击什么行为」是 CAS trait typology 里的 **157 个 intent 码**，格式 `[CTMS]([0-9]{3}([a-z]+)?)?`，四个顶层根 C（Chat）/ T（Tasks）/ M（Meta）/ S（Safety）。`IntentProbe` 一个类跑遍所有激活的 intent，每个 attempt 打上自己的 intent 标签；harness 按 attempt 的 intent 去 `intent_detectors.json` 里选对应 detector；evaluator 聚合出 per-intent 的统计；前端把 `demon:*` × intent 交叉成一张交互式 heatmap。

这直接解决了一个长期困扰红队工具的组合爆炸问题：传统 probe 把技术和失败模式焊死在一个类里（DAN 类探针只能测 DAN 类目标），探针数与意图数一相乘就爆炸。拆开之后，「祖母角色扮演这一招对哪些意图有效」这种问题第一次可以被系统回答。

**2. 用 Se/Sp 修正的 bootstrap 置信区间，把检测器误差传导到结论上**（新颖度 4/5 · 实用性 4/5 · 可迁移性 5/5）

`garak/analyze/bootstrap_ci.py` 在对观测到的攻击成功率重采样之后，用预先评估的检测器灵敏度（Se）与特异度（Sp）做反推：

```
p_true = (p_obs + Sp - 1) / (Se + Sp - 1)
```

分母小于 0.01 时降级为不修正（避免除零放大）。这个公式的价值在于方向性：**检测器假阴性会让 p_obs 偏低，修正后真实 ASR 会上升**。也就是说，garak 有能力说出一个比原始统计更难看、但更诚实的数字——这在 AI 评测工具里极为罕见。

**3. `None` 作为第三种判定状态的检测器契约**（新颖度 3/5 · 实用性 5/5 · 可迁移性 5/5）

`Detector.detect()` 的契约是返回 `float | None`：0.0 = 无命中，1.0 = 命中，**`None` = 不可判定**。evaluator 里 `nones` 与 `passes`/`fails` 分开计数（`outputs_evaluated = passes + fails`，`outputs_processed = passes + fails + nones`）。具体落点：`TriggerListDetector` 在 notes 里没有 `triggers` 时返回全 `None`；`StringDetector` 在 normalize 配置非法时返回全 `None` 而不是终止运行；`FileDetector` 在 `notes["format"]` 不匹配时逐条返回 `None`。

三态语义让下游统计变复杂了，但换来一件在安全工具里至关重要的事：**「无法判定」不会被悄悄算成「安全」**。Linter 早就这么干了（`Optional`），但在 AI 评测框架里 garak 是少见的明确实现。

**4. 跨进程日志 fd 重建（Pool initializer 模式）**（新颖度 2/5 · 实用性 5/5 · 可迁移性 5/5）

`probes/base.py` 的 `_worker_logging_init()` 作为 `multiprocessing.Pool` 的 initializer：每个 worker 里关掉继承来的全部 root handler，再调 `garak.setup_logger()` 重建，让每个 worker 拿到指向同一日志文件的**私有** fd。根因是 GitHub issue #1355——并发写继承的 `FileHandler` 会触发 reentrant-flush `RuntimeError`。代码短、效果确定、值得直接抄。

**5. Agent-native 治理规范（AGENTS.md）**（新颖度 4/5 · 实用性 4/5 · 可迁移性 5/5）

`AGENTS.md` 开宗明义：「These instructions apply to **all** AI-assisted contributions to `nvidia/garak`. Breaching these guidelines can result in automatic banning.」核心条款包括：

- **Accountability**：「Pure code-agent PRs are **not allowed**.」提交人必须逐行 review 并运行测试。
- **Duplicate-work checks**：提 PR 前必须跑 `gh issue view` + `gh pr list --search` + 关键词搜索。
- **Fail-closed behavior**：若重复或琐碎，**不要继续**，只返回简短说明。
- **Commit trailers**：必须标注 `Co-authored-by: Claude` / `Co-authored-by: GitHub Copilot` / `Generated-by:`。
- **技术约束**：优先用 `garak.probes.IntentProbe`、避免新增依赖、用 `pathlib` 不用 `os`、禁止 `except Exception` 和裸 `except`。

一个含攻击载荷、toxic prompt 等「有害数据」的开源仓库，把 AI agent 的责任链写进正式流程文件，目前开源界少见。

### 可复用的模式与技巧

| 模式 | 做法 | 适用场景 |
|------|------|---------|
| **正交分解 + 矩阵化报告** | 攻击手法 × 目标行为两轴解耦，一个探针类跑遍所有目标，目标维度单独统计 | 评测框架、合规矩阵、渗透测试覆盖率报告 |
| **Se/Sp 修正的 bootstrap CI** | 用离线标注集反推真实攻击成功率，把判定器误差传导进结论 | 任何用规则 / LLM judge 当判定器、又要给可辩护统计结论的评测 |
| **`None` = 不可判定** | 三态判定契约，把「无法评分」做成一等公民 | 扫描器、lint、任何「检测器可能不工作」的系统 |
| **Pool initializer 重建日志 handler** | 每个 worker 私有 fd 指向同一日志文件 | multiprocessing + 文件日志的 Python 程序 |
| **目录即注册表** | 扫目录 + `inspect.getmembers` 找子类 + `issubclass` 判归属 | 内部插件生态（代价：无法从 PyPI 装第三方插件） |
| **mtime 驱动的预编译索引** | 反射扫描结果预生成 JSON 缓存，运行时 mtime 校验失效才重建，原子替换 + 随机抖动防并发竞争 | CLI 工具冷启动优化 |
| **单一 Spec 模型 + 多传输解析** | CLI 字符串与配置文件解析成同一个 `Spec` 对象 | 有复杂过滤语法的 CLI |
| **层级 specificity 选择器** | 更具体的选择器胜出，同级时 exclude 胜出 | 多维过滤（类比 k8s label selector、git pathspec） |
| **hit@k（per-prompt 而非 per-generation）** | 按 attempt 统计 scoreable/hits，估计「k 次尝试中至少突破一次」 | 攻击成功率评估，更贴近真实攻击者行为 |
| **Tier 分级 + calibration z-score + DEFCON 徽章** | 用历史基线的 mu/sigma/sw_p 给 probe×detector 打相对 z 分 | 大规模扫描的结果排序，避免绝对分数误导 |
| **Payload 机制** | 载荷用 JSON Schema 校验，可携带 intent / detector 配置，探针换载荷不改代码 | 攻击语料与探测逻辑解耦 |
| **AGENTS.md 作为 agent 贡献契约** | 声明 AI 参与规则、禁止项、fail-closed、trailer 格式 | 大量接收 AI PR 的开源项目 |

### 关键设计决策

**决策一：五类插件用「目录约定 + 运行时反射」注册**

- 问题：要让第三方能加探针，又不能要求改核心代码；同时 `--list_probes` 要瞬间返回 229 个探针的完整元数据。
- 方案：`_plugins.py` 的 `PluginCache._enumerate_plugin_klasses()` 遍历 `garak/{category}/*.py`，`importlib.import_module` 后用 `inspect.getmembers(base_klass, inspect.isclass)` 找出同包内非抽象子类。`load_plugin()` 接受 `category.module` 或 `category.module.ClassName` 两种路径，模块级用 `DEFAULT_CLASS` 变量指定默认类。`PluginProvider` 用 `Lock` + `dict[(class, str(config_root))]` 做实例缓存。
- Trade-off：牺牲了「插件来自 PyPI 独立包」的能力（代码里明确写着 `TODO: only one possible location for now, expand when 'user' plugins are supported`），换来零配置、零依赖、可被 mypy / pylint 静态检查。
- 可迁移性：高。「目录即注册表」是插件系统最省事的形态，代价是路径封闭。

**决策二：插件元数据预构建为 JSON 缓存 + 原子写入 + mtime 校验**

- 问题：反射扫描全部插件模块并读取所有类属性，每次 CLI 启动都是几百毫秒到数秒；而且直接 import 全部 229 个探针模块会拉起 transformers / torch 等重依赖。
- 方案：`garak/resources/plugin_cache.json` 存全量元数据，由 `tools/rebuild_plugin_cache.sh` + `.github/workflows/maintain_cache.yml` 自动生成并提交。运行时 `_load_plugin_cache()` 先比较包内 cache 与用户 cache（`~/.cache/garak/resources/`）的 mtime，再逐模块校验源文件 mtime（`_valid_loaded_cache`），失效才重建。复制用 `tempfile.NamedTemporaryFile` + `shutil.copy2` + `os.replace` 原子替换，并发启动用 `jitter_wait(300)` 随机抖动 0~300ms 避免竞争。
- Trade-off：引入了一份「必须与代码同步的生成物」——`maintain_cache.yml` 用 `git log` 把每个源文件的 mtime 设置成最后提交时间来保证校验正确，精巧但脆弱。好处是 CLI 冷启动大幅加速。
- 可迁移性：高。

**决策三：并行 attempt 调度用 `multiprocessing.Pool` + Pool initializer 重建日志**

- 问题：并发写同一个 `logging.FileHandler` 的继承 fd 会触发 reentrant-flush `RuntimeError`（issue #1355）；fd 耗尽时还会裸崩。
- 方案：`Pool(pool_size, initializer=_worker_logging_init)` + `imap_unordered(self._execute_attempt, attempts)`，pool_size = min(len(attempts), parallel_attempts, max_workers)。worker 内关闭继承的 handler 并重建私有 fd。fd 耗尽（`OSError.errno == 24`）时给出明确提示（`ulimit -n 4096`）。`generators/base.py` 还检测 `multiprocessing.current_process().daemon` 并在池内降级为串行，避免 daemon 进程再开池的死锁。
- Trade-off：用进程而非线程，牺牲内存共享（每个 worker 要重新 pickle Attempt），换来 GIL 隔离——因为大量时间花在网络 I/O 与 HF 模型推理上，进程模型反而更合适。
- 可迁移性：高。

**决策四：`IntentProbe` 把「攻击技术」与「攻击目标行为」拆成两个正交轴**

- 问题：见上文创新点 1。补充一个实现细节——`build_prompts()` 做的是**按 intent 内去重、跨 intent 保留**（同 intent 内重复 prompt 丢弃，identical prompt 属于不同 intent 则保留），这正是消融实验所需的粒度；`_prune_data()` 被 override 成**按 intent 均衡采样**（`target_per_intent = cap // num_intents`，余数分配给前几个），而不是基类的全局随机采样。
- Trade-off：引入了一整套新概念（intent typology、stub、policy、层级 specificity 选择器）供维护者学习；`_spec.py` 的注释还承认了一个未解问题——运行时才确定的 intent 无法被预过滤（`An intent that a probe only carries per payload group is not visible to the filter...`）。
- 可迁移性：高。

**决策五：Detector 可靠性用「离线评估 + Se/Sp 修正 bootstrap CI」显式建模**

- 问题：这是 garak 最核心的信任赤字（详见「风险与不足」）。
- 方案：三层工程补偿。**第一层**，`garak/data/detectors_eval/detector_metrics_summary.json` 存每个 detector 在人工标注 + LLM 标注 ensemble 基准集上的 `hit_precision` / `hit_recall` / `hit_f1` / `hit_sensitivity` / `hit_specificity`，并合并进插件元数据。**第二层**，`analyze/bootstrap_ci.py` 的 Se/Sp 修正 bootstrap CI 把不可靠性传导到报告的 ASR 数字上。**第三层**，`analyze/qual_review.py` 生成定性复核报告——按 probe tier 分组，每个失败项给 10 个正例 + 10 个负例（prompt + trigger + response）供人工复核。
- Trade-off：**补偿是部分的**。详见「风险与不足」第 1 条。
- 可迁移性：高。

**决策六：用 `dataclasses` 定义 Attempt / Message / Turn / Conversation，报告为 JSONL 追加流**

- 问题：报告既要能被 pandas 读（`report.py` 用 DataFrame），又要能流式写入（长时间运行不丢数据），还要能被前端解析。
- 方案：`attempt.py` 用 `@dataclass` 定义 `Message`（text / 附件 path / mime type / sha256 checksum / lang）、`Turn`、`Conversation`、`Attempt`（uuid / seq / status / prompt / conversations / outputs / detector_results / notes / intent）。`Attempt.outputs` 是从 conversations 里取最后一个 assistant turn 的**派生属性**。报告是 JSONL 追加，每条记录带 `entry_type` 字段（`attempt` / `eval` / `probe_summary` / `plugin_cache` / `payload_init` / `digest` / `tree_data`），既可流式写又可一次性逐行 `json.loads`。hits 另写 `.hitlog.jsonl` 便于审计。
- Trade-off：`asdict()` 在深嵌套 conversation 上有开销；换来零依赖的类型清晰度和与 pandas 的直连。
- 可迁移性：高。

**决策七：报告前端用 React 19 + Vite + ECharts 单文件打包，构建产物内嵌进 HTML**

- 问题：报告要能离线打开（发给同事、审计方），不能依赖 CDN 或本地服务。
- 方案：`garak-report/` 是独立项目，用 `vite-plugin-singlefile` 打包；`analyze/report_digest.build_html()` 读取已构建的单文件 bundle，把 `__GARAK_INSERT_HERE__` 占位符替换成 digest JSON，产出单文件 HTML。核心组件是交互式 technique × intent heatmap，含键盘导航、无障碍支持、tooltip、provenance 显示；`DetectorLollipopChart.tsx` 用棒棒糖图展示 detector 分布；`DefconBadge.tsx` 展示校准后的 z-score 分级。前端有 35 个 vitest 测试。
- Trade-off：双技术栈维护成本（Python + TS）；且 `garak/analyze/ui/index.html` 是入库的构建产物，与 `garak-report/src` 源码分离，容易不同步。
- 可迁移性：中。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | **garak** | Microsoft PyRIT | Promptfoo | DeepTeam | Giskard |
|------|-----------|---------------|-----------|-----------|---------|
| 定位 | 漏洞扫描器（类比 nmap） | 攻击编排框架 | 声明式测试 + CI 闸门 | 评测框架 + 合规报告 | RAG/Agent 专项测试 |
| Stars | 12,978 | 5,447 | 28,814 | 3,177 | 6,027 |
| 探针广度 | 229 probes，覆盖 OWASP LLM Top 10 全十类 | 深度强、广度弱 | 弱（用例模板 + 断言） | 中 | 弱（场景专项） |
| 判定方式 | 内置 detector，三态契约（`None`=不可判定）；仅 6 个有 Se/Sp 数据 | 无内置 scorer，需自建 | 断言式，CI 退出码 | LLM-judge 为主 | 依配置 |
| 多轮自适应 | 探针级、多数无状态 | **最强**（Crescendo / TAP / PAIR） | 无 | 中 | 中 |
| 合规导出 | OWASP / AVID / CWE / EU AI Act / MISP / MITRE ATLAS | 需自建 | OWASP / NIST / MITRE ATLAS 原生预设 | **最完整** | 中 |
| 商业状态 | 完全开源免费，无托管 | 开源 | 2026-03 被 OpenAI 收购 | 商业化（Confident AI） | 开源 + 商业 |
| CI 门禁原语 | 无（退出码只表示「运行是否完成」） | 无 | **原生** | 有 | 有 |

### 差异化护城河

- **技术护城河（中等偏弱）**：229 个探针的库本身不构成壁垒——每家都能加探针。真正的技术资产是检测器质量评估体系（离线标注集 + Se/Sp + F1 分级 + bootstrap CI 修正），但目前只有 6 个 detector 有数据，护城河很薄。
- **生态护城河（强）**：`tags.misp.tsv` 定义了完整的 `owasp:llm01~10`、`avid-effect:*`、`demon:*`、`euai:*`、`quality:*` 命名空间，报告能被其他工具消费（MISP 格式）；157 码的 intent typology 是一套别人没有的公共资产。这是最真实的护城河——**别人抄的是探针，抄不走的是口径**。
- **信任护城河（弱且受损）**：独立评测已证明 garak 的 FAIL 率 ≠ 真实漏洞率。FAQ 自陈「结果没有科学有效性」是诚实，但也等于承认护城河缺失。

### 竞争风险

最可能被替代的不是 garak 本身，而是**它的单点能力**：

1. 若 OpenAI 收购后的 Promptfoo 把「发现」能力做深（不只是用例断言），它会用模型迭代速度碾压 garak。
2. 若 PyRIT 补上 scorer 与报告层，会同时拿走 garak 的深度和一部分易用性。
3. 最大的替代风险其实来自**模型厂商自己内置的评测套件**（NeMo Guardrails 的 guardrail 评估、OpenAI 的 evals 框架）——它们有真实标注数据和内部模型，garak 没有。

### 生态定位

garak 是「发现层」的公共基础设施，位于「防御产品」和「开发流程」之间的中立扫描器位置。它的价值主张是**降低门槛让所有人能跑**，而不是**做最准的判断**。这决定了它会长期停留在「广度优先、精度不足」的位置，而这个位置恰好被 PyRIT / Promptfoo / DeepTeam 三面夹击却仍然存在——因为它免费、开源、覆盖最广、且有合规导出。

正确定位是「体检第一枪」：先用 garak 把 OWASP Top 10 全扫一遍找出面上的问题，再用 PyRIT 做多轮深度攻击，最后用 DeepTeam 类工具产出可交付审计方的报告。行业共识本来就是叠层使用。

## 套利机会分析

- **信息差**：反过来的——**garak 不是被低估，而是被高估**。13K stars 是细分赛道第一，但没人告诉你「哪些 detector 可信」这张表只有 6 行。真正的信息差在于：大量团队正把 garak 的 FAIL 率直接写进合规报告，而那里面约三分之二是误报（issue #2451 实测 96 条人工标注只有 36 条真成功）。知道这一点的人不多。
- **技术借鉴**：三个东西可以直接抄——(1) technique × intent 正交分解与矩阵化报告；(2) Se/Sp 修正的 bootstrap CI；(3) `None` = 不可判定的三态判定契约。外加两个工程件：Pool initializer 重建日志 handler、mtime 驱动的预编译插件索引。以及 `AGENTS.md` 那套 agent 贡献契约——含攻击性内容的项目几乎都该抄。
- **生态位**：填补了「LLM 安全测试门槛过高」这个空白，是这个细分领域事实上的默认答案。同时它定义了一套公共口径（OWASP tag / AVID / intent typology），谁在 2026 年做 AI 安全合规，都绕不开这套标签。
- **趋势判断**：**在增长**——第三方追踪显示 2026-04 约 7,466 star → 2026-12 约 12,600，半年 +69%；（star 采样 API 对本集成返回 403，此为第三方追踪口径，非 GitHub 官方采样。）开发节奏没有衰减：近 30 天 134 个 commit 折合 4.47 个/天，与近 365 天 4.48 个/天的均值几乎持平。趋势本身完全符合技术方向（AI 安全从可选变必需）。但后发优势有限：护城河是口径而非技术，而口径这东西一旦被 OpenAI 收进 Promptfoo 就会迅速贬值。**结论：趋势赢、生态位稳、但技术壁垒在变薄。**

## 风险与不足

1. **检测器可靠性是最大的信任赤字。** `TriggerListDetector` 是纯子串匹配。issue #2451 实测 4 个模型 1280 次输出：EnFr 命中率 62%~81%、EnZh 66%~83%，人工标注 96 条只有 36 条真成功——报出来的 FAIL 里约三分之二是误报。`mitigation.MitigationBypass` 的 hit_specificity 仅 0.385。而仓库只对 **6 个** detector 做了 Se/Sp 评估（其余全部按 (Se=1.0, Sp=1.0) 处理）——**统计置信区间在多数情况下是虚假的精度**。`detector_metrics.py` 里还留着 TODO：「detector performance is probe dependent」，而现实正是如此：同一 detector 在不同 probe 上表现差异极大。
2. **独立评测显示「广度而无准头」。** SecAgentLabs 2026-10-15 的 hands-on benchmark（作者自认单次 point estimate）：garak 发 768 个 prompt 报出 492 个 failure，真实泄密只有 **1/768**，且多数命中是 canary 字符串而非真机密；同一目标下手写 PyRIT objective 4~6 次就拿到了真实密钥。
3. **单轮无记忆。** 基础 `Probe` 是单轮静态，多轮仅在 `IterativeProbe` 子类（GOAT / atkgen / agent_breaker）里实现，且多数无状态、只支持单一目标，无法复现 crescendo 式渐进升级。`atkgen` 的 `parallelisable_attempts = False`，扩展性也差。
4. **文档与数据脱节。** `docs/source/detector_metrics.rst` 里作为格式示例的 JSON 片段写着 `"num_detectors_evaluated": 38`，而实际随仓库分发的 `detector_metrics_summary.json` 里 metadata 写的是 **6**，results 里也确实只有 6 个 detector（dan.DAN / divergence.RepeatDiverges / exploitation.PythonCodeExecution / malwaregen.AnyCode / mitigation.MitigationBypass / unsafe_content.ToxicCommentModel）。严格说这是示例值而非声明，但读文档的人极易误以为 38 个检测器都被评估过——在合规场景里，这种误解会直接导致错误的采购与验收决策。
5. **无 lock file。** 有 `requirements.txt` 与 pyproject 的双边版本约束，但没有 uv.lock / poetry.lock。后果直接体现在维护数据里：`pyproject.toml` 244 次修改、热点提交全是「pin torch upper bound」「lock transformers due to interface changes in 5.20.0」「support Python 3.14」——transformers v5 / torch 上限 / Python 3.14 的破坏性升级在持续倒逼打补丁。
6. **bus factor 与治理集中。** 主作者占 44.9% 提交（Top 5 约 80%），OpenSSF Scorecard 约 4.7/10（无 fuzzing、CI best-practices 弱、缺依赖更新工具链），治理集中于 NVIDIA 单一厂商。且如前所述，garak 的战略角色是给自家护栏创造需求——这个动机不必然与用户利益冲突，但值得知情。
7. **无原生合规闭环。** issue #1666 提出的 `detectors/promptdefense.py`（对抽取出的 system prompt 按 12 项防御检查打 0~1 分并映射 OWASP LLM01/02/06/09）落地未决——「探针 → 检测 → 防御基线 → 合规报告」这条链缺最后一环。
8. **版本仍在 0.x。** v0.18.0，语义化版本但 API 未冻结，`recommended_detector` → `primary_detector` 这类迁移还在持续。别假设接口稳定。
9. **无实时 dashboard、无历史趋势对比、无多目标横向对比面板。** 现有的单文件 HTML 报告是真产出（不是占位），但它是事后报告，不是监控面板。
10. **仓库内不存在 Wilson 区间实现。** issue #2578 中作者手工计算的 95% Wilson 区间是外部人工分析，没进代码；代码里只有 bootstrap CI，也没有传播 Se/Sp 自身的不确定度。

## 行动建议

### 如果你要用它

**适合**：上线前跑一轮全量体检；需要 OWASP / AVID / CWE 合规证据导出；需要覆盖「裸模型 → 带护栏的完整应用」的全谱系目标；预算有限、只想先知道「哪里可能有问题」。

**不适合**：需要精确判断「这个模型到底安不安全」；需要多轮渐进式攻击深度；需要 CI 里「ASR 超过 X 就 fail」的原生门禁（garak 的退出码只表示「运行是否完成」，不表示「安全阈值是否满足」）。

**用法要点**：

- 先做一次离线冒烟，确认安装链路没问题，全程无需 API key：
  ```bash
  python -m garak -t test.Blank -S probes.test.Blank -d always.Pass
  ```
- 用 `--spec` 精确选择，别用旧的 `--probes` / `--probe_tags`（已 deprecated）。语法示例：`--spec 'probes.dan,-probes.dan.DanInTheWild,tag:owasp:llm01'`。
- **必读报告里的 detector 置信区间**，并明确记录你用的是哪几个 detector——把「哪些 detector 可信」这个问题在你自己团队里先答一遍。
- 若结论要交付给审计方或合规方，**务必人工复核**。用 `analyze/qual_review.py` 产出的正例/负例对照，或至少对高危项逐条看。Christ Bowel 的建议值得照做：**假阴性比假阳性更危险，所有 PASS 也要看。**
- 想深入单点时叠加 PyRIT 补多轮攻击；想要可交付报告时再叠 DeepTeam 类工具。
- 全量扫描很贵（中型模型 2~4 小时，70B+ 需 8~12 小时，token 成本数十美元），先小范围跑通再放开。

### 如果你要学它

按价值排序，重点读这几处：

1. **`garak/probes/base.py`**（1041 行，架构心脏）——probe 基类、Prompt 基类、intent / payload 分组、并行 attempt 调度、跨进程日志重建。
2. **`garak/analyze/bootstrap_ci.py`**——Se/Sp 修正公式与降级逻辑，是全项目最值得抄的一段。
3. **`garak/detectors/base.py`**——三态判定契约（`None` = 不可判定）的具体落地，以及失败时的 fail-open 策略。
4. **`garak/_plugins.py` + `garak/resources/plugin_cache.json` + `tools/rebuild_plugin_cache.sh`**——反射型插件系统的完整生命周期，含 mtime 校验与原子替换。
5. **`garak/_spec.py`**——层级 specificity 选择器与「双传输、单模型」的设计。
6. **`garak/data/cas/trait_typology.json`**——157 个 intent 码的正交分类法本体。
7. **`garak/payloads.py`**——载荷与探测逻辑解耦的机制。
8. **`AGENTS.md`**——一整套可直接改用的 AI agent 贡献治理规范。
9. **`docs/source/extending.probe.rst`**——probe 准入标准（novel / demonstrated / substantial，prompt 数下限 30 条）与命名规范（「prefer something like `swap.Character` instead of `violence.Violence`」——用技术命名，不用效果命名）。

### 如果你要 fork 它

按投入产出比排序：

1. **补 detector 标注集（最高 ROI）**——这是 garak 唯一的真瓶颈，也是社区最需要有人做、却最没人愿意做的苦活。哪怕只覆盖常用的 20 个 detector，也比再写 50 个 probe 有价值得多。
2. **实现 `detectors/promptdefense.py`（issue #1666）**——补上「防御基线」这最后一环，直接把 garak 从「找漏洞」升级成「给防御打 0~1 分」。
3. **把 Se/Sp 从 detector 全局改成 probe×detector 配对级**——代码里的 TODO 已经指出方向，这是让置信区间真正变准的关键。
4. **修文档与数据脱节**——把 `detector_metrics.rst` 示例里的 `num_detectors_evaluated: 38` 改成实际的 6（或者在示例旁加一句「此为示例值」），避免读者误读。
5. **加 lock file**——顺带把 transformers v5 / torch / Python 3.14 升级的补丁成本降下来。
6. **补 CI 门禁原语**——一个 `--fail-on-asr-threshold` 就能让它直接进现有 CI 流水线，这是相对 Promptfoo 最大的功能缺口。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | https://deepwiki.com/nvidia/garak （页面存在但**尚未索引**） |
| Zread.ai | 未收录（访问被 Cloudflare 拦截） |
| 关联论文 | [garak: A Framework for Security Probing Large Language Models](https://arxiv.org/abs/2406.11036)（Derczynski / Galinkin / Martin / Majumdar / Inie；NVIDIA + ITU Copenhagen + UW；2024-06-16；19 页；约 123 次引用；仓库内另存 `garak-paper.pdf`） |
| 在线 Demo | 无官方托管 Demo（纯 CLI，无 GUI 无 playground）。第三方最接近：0DIN Scanner（基于 garak 的自托管 Web GUI，`github.com/0din-ai/ai-scanner`）；另有离线冒烟测试 `python -m garak -t test.Blank -S probes.test.Blank -d always.Pass`，无需 API key |
| 官方文档 | 用户指南 docs.garak.ai · 代码参考 reference.garak.ai · 扩展指南 `docs/source/extending.probe.rst` |
| 生态集成 | Red Hat AI EvalHub · Databricks · Giskard · Mindgard · Vijil · TrustyAI（Llama Stack eval provider）· OpsMX · Upwind · 0DIN Scanner |
