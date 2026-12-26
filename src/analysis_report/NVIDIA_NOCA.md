# GitHub推荐：1.3 万星的 NVIDIA NOCA：五道控制，模型提议而代码定夺

> GitHub: https://github.com/NVIDIA/NOCA
>
> 规范仓库名 `NVIDIA/NOCA`（`nvidia/noca` 会 301 到它）

## 一句话总结

NVIDIA 把「AI agent 操作真实桌面」这件事的安全控制权，从模型手里收回给确定性代码——模型只提议动作，完成判定、精确审批、证据核验全由沙箱外的运行时说了算。

## 值得关注的理由

1. **一个反直觉的安全命题，而且在代码里逐条兑现**：市面上的 computer-use 框架默认「模型既是被约束的对象，也是宣布任务完成的裁判」。NOCA 把这两者拆开——planner / executor / assessor 三个角色，但 assessor 的结论必须穿过确定性代码的证据门（`agent/src/noca_agent/orchestrator.py:48`）才被承认。22 万行一手代码里，这套控制可以逐条落到函数，不是架构图上的方框。
2. **把分布式系统与 OS 安全的语汇搬进了 agent 世界**：epoch 乐观并发绑定外部状态、副作用状态不确定时降级为 `unknown` 绝不重放、capability 式的 resource claim、admission integrity hash 的密码学验收——这套词汇表在 agent 圈子里罕见，但每一个都对应一个真实发生过的失败模式。
3. **正好卡在一个流量窗口上**：2026-12-16 v0.0.1、12-17 论文、12-18 博客、12-21 README benchmark 表上线、12-23 v0.0.2，五天内 star 从约 800 冲到 13,025，登顶 GitHub Trending 总榜 #1。热度已经充分定价，但它作为「安全架构参考实现」的信息价值远高于星数所反映的产品成熟度。

## 项目展示

![NVIDIA Open Computer Agent (NOCA)](https://raw.githubusercontent.com/NVIDIA/NOCA/main/docs/readme/noca-light.svg)

> NOCA 官方主视觉——项目自我定位是「experimental toolkit for researchers studying secure computer use」。

![NOCA 架构图：operator 驱动 CLI，CLI 创建 OpenShell 沙箱跑 agent，agent 通过 HTTPS 工具服务控制目标 VM](https://raw.githubusercontent.com/NVIDIA/NOCA/main/docs/architecture.svg)

> 四层信任域的核心架构图：host 持凭据与 router / OpenShell 沙箱跑 agent / target 机跑三个认证过的 controller。**这是整个项目的骨架**，后面所有设计决策都挂在这张图上。

- 主视觉视频（8 台 VM / 8 个沙箱 / 8 个任务并行，从一条终端脚本驱动）：<https://github.com/user-attachments/assets/e2138b01-bcf1-4cb4-9120-080ea8edf0b7>
- 示例任务录屏（KiCad 心率监测电路板修复）：<https://raw.githubusercontent.com/NVIDIA/NOCA/main/docs/demos/circuit-board.mp4>
- 示例任务录屏（从视频重建 3D 零件）：<https://raw.githubusercontent.com/NVIDIA/NOCA/main/docs/demos/spiders.mp4>
- 真实轨迹数据集（受限访问）：<https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces>

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/NVIDIA/NOCA |
| Star / Fork | 13,025 / 1,125（53 watcher） |
| 代码行数 | 仓库总口径 510,086 行；**一手核心代码约 22.4 万行**（Go 11.07 万 + Python 11.31 万）。GitHub 语言分布 Python 50.4% / Go 37.6% / MDX 10.0% / Shell 1.4% |
| 项目年龄 | 5.2 个月（首次提交 2026-07-21，仓库创建 2026-07-21，最后推送 2026-12-23） |
| 开发阶段 | 密集开发（近 30 天 105 commits / 近 90 天 136 commits，共 139 commits） |
| 贡献模式 | NVIDIA Labs 内部小团队 + 少量社区（真实人类贡献者约 5–6 人，Top 1 占 49.8%） |
| 热度定位 | 大众热门（12 月五天内爆发，登顶 Trending 总榜 #1） |
| 质量评级 | 代码 优秀 / 文档 优秀 / 测试 充分（187 个 Go 测试文件 + 56 个 Python 测试文件，Python 测试行数 17,940 > 源码 11,192） |
| 许可证 | Apache-2.0 |
| 交付形态 | 纯开源，非 open-core；agent 镜像公开在 `ghcr.io/nvidia/noca`，默认 Cosign 验签 |

> **口径提醒**：`third_party/` 下的 JSON 独占约 16.5 万行（SBOM、许可证清单、发行包索引），不是开发代码。引用「51 万行」会严重高估这个项目的实际体量。

### 关键 Issue 信号

1. [#120 `input` / `select_dropdown` 传错 element index（404/422）导致整个任务以 unknown outcome 停止](https://github.com/NVIDIA/NOCA/issues/120) — 评论最多的 issue（11 条）。揭示「未解决动作结果」是硬边界：观测一旦解析失败，整条任务级联停摆而不是明确失败。这正是「调和而非重放」控制的失败面——模型选错观测 → 动作被拒 → 结果悬空 → 拒绝重放 → 只能等人。
2. [#86 Windows BYOVM：SSH 部署后 interactive launcher 访问不到 `Global\NOCAServiceMutation`](https://github.com/NVIDIA/NOCA/issues/86) + [#182 WSL2 quickstart 无法配置 credential backend](https://github.com/NVIDIA/NOCA/issues/182) + [#103 `noca vm add local` 在 Ubuntu 24.04 arm64 上凭据输入失败](https://github.com/NVIDIA/NOCA/issues/103) — 三条聚成全仓最集中的痛点簇（16 条评论）。揭示一个尴尬的事实：「凭据留在沙箱外」虽然是 NOCA 的第一道控制，但**把凭据安全放进 host 侧存储本身在多平台上很脆**——安全叙事的落地点成了整条链上最脆的一环。
3. [#73 feat: stable event export or hook for external audit consumers](https://github.com/NVIDIA/NOCA/issues/73) — 揭示「可审计」目前只是 UI 级、不是数据管道级：事件只能靠 CLI 手工读或 `noca task events --after` 增量轮询，没有稳定导出或 hook 给 SIEM 等外部消费者。结构性缺口——**控制机制自己没有被自己的可观测性覆盖**。
4. [#150 Router 在响应超过上限时返回 HTTP 200 但 JSON 不完整](https://github.com/NVIDIA/NOCA/issues/150) — host 侧 router 既是安全枢纽（独占全部 provider 凭据），又是可用性单点。
5. [#71 macOS 上 app 卡死 AX 根枚举后 `GET /screenshot/` 10 秒后 HTTP 500](https://github.com/NVIDIA/NOCA/issues/71) — 用可访问性 API 而非纯像素的代价：AX 树枚举卡死，整条截图链路挂掉。

## 作者视角：为什么存在这个项目

### 创始人/作者背景

NOCA 不是个人项目，是 NVIDIA 公司运营的研究项目。论文 arXiv:2612.29645 的 9 位作者（Li Xuelin / Pillai Abhishek / Nayak Samir Kumar / Chen Yuan / Shrimali Samyak / Somayajula Sanjana / Fu Michael / Murphy Kris / Sessions Nicola）与 GitHub 贡献者一一对应——samsat701 = Samyak Shrimali、abhipi = Abhishek Pillai、ljoenvidia = Joe Li、samirn-dev = Samir Kumar、sanjsomayajula = Sanjana Somayajula。典型的企业内部小组 + 论文发布节奏，不是社区众包。

代码与论文的一致性可以逐项核对：五道控制在 README、55 页论文、NVIDIA Research 博客三处口径一致；论文没有用「five controls」这个命名，是博客的归纳；代码里的实现与博客描述能对上（后面逐条给证据）。

### 问题判断

NVIDIA Labs 看到的是 computer-use agent 的**失败模式**——不是「模型不够强」，而是「模型越强，越需要一个它管不到的裁判」。

现有方案不够用的原因很具体：主流 computer-use 框架把「提议动作」和「判定完成、执行动作」都交给模型自己。于是模型既是被约束的对象又是裁判，它自己说「任务完成」就算完成；prompt injection 攻陷模型时，攻击面同时覆盖了「能力」和「权限」两件事。

时机为什么是 2026 年底？三个条件同时到位：(a) Claude / OpenAI 的 computer-use 能力成熟到值得研究其失败模式；(b) NVIDIA 自家的 OpenShell v0.1.4 提供了可直接复用的沙箱 substrate，NOCA 因此不必自造隔离层；(c) 2026-10-15 项目以 `NemoCUA` 之名由 Joe Li 提交 596 个文件起步，12 月才改名为 NOCA——**这次改名本身就是定位声明**：从「一个模型」变成「一套控制」。

### 解法哲学

真正的架构选择不在 feature 列表里，而在「明确不做什么」的清单里：

- **不用模型做完成判定**——模型提议 assessment，orchestrator 用确定性代码校验（`orchestrator.py:48-57`）
- **不在沙箱里放模型权重**——README 明说 "No model weights are bundled"，agent 只发 model alias
- **不把凭据给沙箱**——provider key 永不出 host，host 侧 router 做协议翻译
- **不用纯像素**——用平台原生可访问性 API（Windows UIA / Linux AT-SPI / macOS AX），因为纯像素既点不准也扛不住缩放
- **不自己训模型、不做数据生成**——这是 Cua 覆盖而 NOCA 完全空白的一侧

runtime 的三分（Native / Codex / Lite）同样是哲学的表达：Lite 干脆没有模型循环，调用方自己解释观测并提交下一个显式请求。这让 NOCA 既能跑完整 agent，也能跑「无模型对照」——这是研究工具才需要的选项，生产产品不会做。

### 战略图景

NOCA 是 NVIDIA AI 安全叙事中的**可执行载体**：站在 OpenShell（沙箱 substrate）之上，与 NeMo Guardrails（输入轨）、MXC（企业集成）、NeMo 生态形成一条链。纯 Apache-2.0，非 open-core；agent 镜像公开托管在 ghcr.io 并默认 Cosign 验签。

商业化路径目前不清晰，但作者主动选择了研究优先——README 第一句就把「experimental toolkit for researchers」写明，代码里的注释也直接写「a research framework, not a supported product」的同款定调。定位是「研究基座」而非「产品」，因此社区增长、issue 响应、文档漂移的容忍度都比生产级项目宽松——这也解释了下面 Phase 2 观察到的现象：Top 10 最常修改的文件全是文档、合规清单和 CI，没有一个是业务逻辑。

## 核心价值提炼

### 创新之处

1. **观测绑定动作：用 epoch 乐观并发而非 nonce 比对**
   观测携带 `root_generation` / `resource_epoch` / `service_instance_id`（`controllers/computer_controller/contracts/states.py:41-50`），动作携带 `expected_epoch`，授权时二次校验（`controllers/computer_controller/core/reconciler.py:651` 的 `_validate_state_binding`）。模型基于旧截图点了旧位置——动作会被拒，而不是误点。
   *新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5*

2. **`admission_integrity_hash`：把「已接受的执行计划」变成可密码学验证的对象**
   `AdmissionIntegrityProjection` 只投影授权相关的最小充分集（contract_version / context / transaction_id / base_state_header / actions / aggregate_resource_claims），`TransactionExecutionPlan` 的 model_validator 重算并比对（`controllers/computer_controller/contracts/execution.py:341-353`）。代码注释写得很直白：结构相似的字典不等于绕过 admission 的许可。
   *新颖度 4/5 · 实用性 4/5 · 可迁移性 4/5*

3. **副作用状态不确定时降级为 `unknown`，绝不重放**
   四层联动：relay 的 `Claim` 遇 `dispatching`/`unknown` 拒绝（`internal/relay/dispatch.go`）；崩溃后 `RecoverDispatches` 把 `dispatching → unknown`（`internal/relay/lease.go:38`）；agent 层阻断重规划并要求人工裁决（`agent/src/noca_agent/orchestrator.py:317-321`，注释：「Replanning can replace ordinary input, but never bypass unresolved crash reconciliation or authorize replay of an uncertain action」）；controller 层明确回报「native execution may have started」（`controllers/computer_controller/services/idempotency.py:126`）。
   *新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5*

4. **显式坐标系 + 换观测即失效**
   模型看到的截图像素（`capture_px`）与执行时的桌面像素（`desktop_px`）是两个枚举值，转换规则集中化；`capture_px` 坐标必须绑定到特定 state_id 的几何，缺几何直接 `ModelRetry`。审批记录里还额外带 `coordinate_scale`——同一组参数在另一个网格上指向不同像素，旧审批自动作废（`agent/src/noca_agent/executor.py:708-729`）。
   *新颖度 5/5 · 实用性 5/5 · 可迁移性 5/5*

5. **证据资格用否定式排除清单**
   `eligible_evidence`（`orchestrator.py:48-57`）要求步骤 completed、无 uncertain_call_id、无 error、无未结算 operation、无未回请求，且工具不在 `NON_EVIDENCE_TOOLS`（step_details / load_capability / search_tools，`executor.py:124`），且所有 artifact 是真实存在的文件。模型把「读到的历史」当「自己完成的证据」——不算数。
   *新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5*

6. **评估错误二分：可纠正引用 vs 须重做工作**
   `CORRECTABLE_GAPS = {requirement_coverage, missing_evidence, unsupported_evidence}` 走最多 2 次纠正循环；`unmet_requirement` 直接触发 replan；纠正后仍错则 attended 暂停、unattended 失败（`orchestrator.py:41`、`orchestrator.py:934`）。不因引用错误浪费已完成的工作。
   *新颖度 4/5 · 实用性 4/5 · 可迁移性 5/5*

7. **纯 stdlib ctypes 的 Landlock + seccomp 写守卫**
   `agent/src/noca_agent/_write_guard.py` 无第三方依赖：Landlock ABI 3 探测 → 14 个写相关 bit 的 ruleset → 三条 PathRule（task root / `/dev/null` / `/dev/shm`）→ `PR_SET_NO_NEW_PRIVS` → `restrict_self`；再叠 seccomp 挡 `ptrace` / `process_vm_writev` / `pidfd_getfd` / `open_by_handle_at` / `setsid` / `setpgid` 与 ioctl FIONCLEX 窗口；非 Linux AMD64/ARM64 返回 125 拒绝执行。边界诚实标注——Landlock 管不了元数据变更（权限、时间戳）。
   *新颖度 4/5 · 实用性 4/5 · 可迁移性 3/5*

8. **凭据引用 `ncu1:<ns>:<family>:<hash>:<generation>`**
   引用既不含密文也不含资源名（`internal/credentials/store.go:37` 的正则、`:165` 的构造），密文在 OS keyring（Secret Service / systemd-creds），运行时物化到 `/run/user/<uid>` 内存文件系统。generation 参与 MCP 授权绑定——凭据轮换会让旧授权自动失效。
   *新颖度 3/5 · 实用性 5/5 · 可迁移性 4/5*

9. **`UnsetType` 区分「未设置」与「显式 null」**
   `controllers/computer_controller/contracts/base.py:21,40,42` 的 `UnsetType` + `Omittable[...]` 让「字段缺失」与「显式 null 是合法值」在 strict Pydantic 模型里共存。幂等键因此不会把「没传」和「传了 null」当成同一个请求。
   *新颖度 3/5 · 实用性 4/5 · 可迁移性 4/5*

### 可复用的模式与技巧

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| 提议—判定分离 | 模型输出永远是「建议」，落到状态机的一定是确定性代码校验 | 任何 LLM agent 框架 |
| Unknown-outcome 三态 | 副作用不确定时不重放不猜测，标记 unknown 并要求外部裁决 | 支付、发布、删除、设备控制 |
| Epoch 乐观并发绑定外部状态 | 观测带 epoch，动作带 expected_epoch，授权时二次检查 | RPA、浏览器自动化、远程 shell |
| 显式坐标系 + 换观测即失效 | 模型坐标空间与执行坐标空间分离并绑定到具体观测 | 所有 GUI / 多模态 agent |
| 证据资格否定式排除清单 | 排除「历史」「说明」「他人结果」作为完成证据 | 带完成判定的 agent |
| 纠正引用 vs 重做工作二分 | 评估错误分两类，前者有界循环后者触发重规划 | 评估器架构设计 |
| 批准绑定完整参数快照 | approval = (call_id, tool, args, step_id, profile, coordinate_scale)，恢复时校验一致性 | human-in-the-loop 审批 |
| Fail-closed 能力白名单 | 只读工具走白名单，未知一律按「可能写」处理 | 工具权限系统 |
| 凭据引用 + OS 加密后端 + tmpfs 物化 | 配置只存引用，密文在 OS keyring | 本地 agent 工具的 secret 管理 |
| 原子凭据快照 + 最后可用快照兜底 | 后端短暂故障不中断服务（`internal/router/proxy.go:75` 的 `publishCredentials`） | 依赖外部 secret store 的服务 |
| 文件系统即数据库 | durable temp + rename + fsync + 目录 fsync 持久化进行中操作（`internal/operationjournal/store.go:151` 的 `durableCreate`） | 小型可审计状态 |
| Operation journal 记录进行中副作用 | 崩溃后可判定哪些副作用状态未知 | 任务型 CLI |

### 关键设计决策

**决策 1：runtime 三分靠「共享 Store + 共享序列化器」实现一致，而不是共享代码路径**
- 问题：Codex harness 如何与 native agent 共享任务状态而不产生 schema 漂移？
- 方案：Codex 直接 import native 的 `noca_agent.store.Store`——`HARNESS_PARITY_SPEC.md` 写明「No schema is copied or maintained in this harness」，共用 `tasks.sqlite3` schema v1 与同一套状态机。resume 时起全新 `codex exec`，**不重放 Codex 对话**。
- Trade-off：Codex 内部规划不受 native 调度器管（parallel 模式只是上下文提示），换来零 schema 漂移。
- 可迁移性：高

**决策 2：凭据用「版本化引用 + OS 加密后端 + tmpfs 物化」，且 router 做原子快照切换**
- 问题：凭据既要离开沙箱，又不能让后端短暂故障打断推理。
- 方案：引用格式不含密文也不含资源名；密文在 Secret Service / systemd-creds；运行时物化到 `/run/user/<uid>` 内存文件系统（非 tmpfs 直接 `ErrUnsupported`）；`publishCredentials` 保留最后可用快照 + 后台有界重试。
- Trade-off：明知旧凭据可能已吊销还继续用一小段时间，换来凭据轮换零中断。
- 可迁移性：高

**决策 3：目标变更时原子作废旧审批**
- 问题：审批之后目标环境变了，之前批过的动作不再对应。
- 方案：`orchestrator.py:352-366` 检测到 target 变化后，**先原子作废旧审批再让控制流保存新 target**——代码注释明说「This is bookkeeping, not authorization to execute」。
- Trade-off：参数微调就要重新批准，换来「批准的就是执行的」。
- 可迁移性：高

**决策 4：host 侧收口凭据路由与 provider 协议翻译**
- 问题：沙箱内 agent 需要调多家 provider（Anthropic / OpenAI / Responses API），但凭据不能进沙箱。
- 方案：`internal/router/` 的 `translator_anthropic.go`（约 20KB，完整处理 tool_use / tool_result / image / stop_reason / token usage）与 `translator_openai.go`；沙箱只见 alias（`noca/planning` / `noca/general` / `noca/parser`）。
- Trade-off：router 成为单点（issue #150：HTTP 200 但 JSON 不完整），换来凭据与协议转换都在信任域内。
- 可迁移性：中高

**决策 5：钉死 OpenShell 版本与镜像 digest**
- 问题：沙箱语义的可复现性依赖上游版本。
- 方案：`internal/openshell/compatibility.json` 固定 `openshell_version: v0.1.4` + supervisor 镜像 digest + 三平台 checksum URL。
- Trade-off：OpenShell 升级对 NOCA 是破坏性变更，换来可复现的沙箱语义。
- 可迁移性：高

**决策 6：用平台可访问性 API，并严格区分「可读」与「可操作」**
- 问题：纯像素无法稳定点击、易受缩放影响。
- 方案：`controllers/platforms/{windows,macos}/semantic.py`（各 2200+ 行），`native_element_token` 精确定位 + `provider_node_identity` 唯一性校验；语义快照在 native 对象失效后**仍可读**（供事后审计）但**不能授权变更**（`actionable` 需 native look / worker generation / epoch 同时有效）。文档明确写「Successful lookup alone is insufficient for action admission」。
- Trade-off：AX 根枚举卡死会导致截图 500（issue #71）；可访问性树质量差的 app 直接不可用。
- 可迁移性：中（思路可迁移，实现不可）

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | NOCA | Cua | BrowserGym + AgentLab | OpenHands | OSWorld |
|------|------|-----|----------------------|-----------|---------|
| 定位 | 受控执行 + 可审计实验平台 | computer-use 全栈（驱动+沙箱+训练/评测/数据生成） | Gymnasium 式 web 实验环境 | 编程域 agent 框架 | 全计算机 benchmark |
| Stars | 13,025 | 37,102 | 1,467 | 96,383 | 3,339 |
| 覆盖域 | 桌面 GUI + 浏览器 + 终端（三合一） | 桌面为主 | **仅浏览器** | 仅编程 | 桌面（被测对象） |
| 安全控制模型 | **五道控制**，代码可验证 | 有沙箱，无同等显式控制模型 | **无** | 有权限层，非跨信任域 | 无（只评测） |
| 凭据隔离 | 沙箱外 + OS keyring + 版本化引用 | 未突出 | 无 | 部分 | 无 |
| 证据门控完成 | 有（否定式排除清单 + 8 项硬门槛） | 无 | 无 | 无 | 依赖 evaluator |
| 训练 / 数据生成 | **不做** | **做** | 部分（轨迹） | 不做 | 提供标注 |
| 与本项目关系 | — | 最直接竞品 | 邻居层（编排） | 错位（场景不同） | **被测对象，非竞品** |

### 差异化护城河

- **技术护城河**：最硬的是「观测绑定 + unknown-outcome + 证据门控」三者的组合。它不是叙事，是可以在 22 万行代码里逐条验证的实现——而竞品（Cua、BrowserGym、OpenHands）都停留在「沙箱隔离」这一层，隔离回答不了「模型自己宣布完成怎么办」。
- **信任护城河**：NVIDIA Labs 的学术信誉 + 55 页 arXiv 论文 + Apache-2.0 + 公开签名镜像 + 完整第三方 license 归档（2.9MB `THIRD-PARTY.txt`，`third_party/licenses/` 按 go/python/npm/native/ubuntu/vendor 分目录，含 go-stdlib 源码级归档）。
- **生态护城河**：与 OpenShell 深度绑定（钉死 v0.1.4 + 镜像 digest），站在 NVIDIA AI 安全栈的中间位置。

### 竞争风险

1. **可比性陷阱（最现实的风险）**：所有 benchmark 分数都来自托管的 Claude Opus 5.5 / 4.8 与 GPT-5.6-sol——**NOCA 不带模型**。模型一迭代，这套数字就过期。且 OSWorld 1.0 与 2.1 互不可比，README 没有画出这条线；更保守的读法是 44.4%（OSWorld 2.1 full）而非 88.1% 才接近真实桌面工作的难度。这是 harness 对比，不是模型对比。
2. **控制模型的最大内部裂缝：browser controller 没有 epoch / state_id**。computer controller 有严格的 epoch 绑定与 staleness 检测，browser controller 没有——同一个控制体系里两种强度并存。
3. **控制机制自己没有被可观测性覆盖**（issue #73）：审计事件没有稳定导出 hook，SIEM 接不上。
4. **host 侧 router 是安全枢纽兼可用性单点**（issue #150）。
5. **「第一道控制」自己的实现很脆**（issue #86/#182/#103）：凭据留在 host 侧的做法在 WSL2 / arm64 / Windows BYOVM 上接连出问题。
6. **三种 runtime 保证不一致**：Codex 与 Lite 模式只有沙箱隔离 + 凭据分离 + controller 预检，缺 reconciliation / approvals / evidence gate。任何「NOCA 有五道控制」的说法都必须限定 runtime。

### 生态定位

NOCA 是 NVIDIA AI 安全栈的**可执行研究载体**——站在 OpenShell（隔离 substrate）之上、NeMo Guardrails（输入轨）之侧、MXC（企业集成）之下。真正的竞争者不是 Cua，而是 Anthropic / OpenAI 的托管 computer-use 产品：它们用「模型自己守规矩」的叙事对冲 NOCA 的「确定性代码守规矩」叙事。这场对赌目前没有定论——外部批评者 [flowtivity.ai](https://flowtivity.ai/blog/noca-computer-use-agent-controls) 的定性是准的：「a research framework, not a supported product」，建议偷架构、别上生产。

## 套利机会分析

- **信息差**：热度已经打满（Trending 总榜 #1、13K stars），但「五道控制」这个概念本身在国内几乎没有中文解读——大部分人对 agent 安全的认知还停留在 Claude Code 内置 permissions 与 E2B 商业 sandbox。这是一个「产品成熟度 ≠ 架构价值」的典型窗口。
- **技术借鉴**：12 个可复用模式里最有价值的是 **unknown-outcome 三态**、**epoch 绑定外部状态**、**显式坐标系 + 换观测即失效**、**证据资格否定式排除**——这四个可以直接搬进任何自研 GUI agent、浏览器自动化或 RPA 系统，成本极低、收益极高。
- **生态位**：填补「computer-use 运行时 + 安全控制模型 + 实验可观测性」的交叉象限。computer-use agent 层是红海（OpenHands 9.6 万★、Cua 3.7 万★），但「把 computer controller 当安全边界」这一层几乎无人占位。
- **趋势判断**：代码静默开发 5 个月，12 月五天内引爆——**曲线形状比绝对值更有信息量**：它说明这类「论文 + benchmark 表」组合的传播模式是脉冲式的，不是线性的。后续值得关注的是脉冲之后能否留下真实用户（当前 issue 池 111 条里绝大多数是平台类 bug，讨论度低）。同时，Claude computer-use 能力越强、Nemo/NeMo 生态越完整，这套控制层的价值越大——**后发优势稳定，但需要模型能力持续领先才有说服力**。

## 风险与不足

- **v0.0.x 的真实成熟度**：139 commits、2 个 release（v0.0.1 → v0.0.2 只隔 7 天）、fix 是 feature 的 2.3–6.4 倍、refactor 仅仅 1 次。**Top 10 最常修改的文件没有一个是业务逻辑**——文档 5 个、合规清单 3 个、CI 2 个。核心逻辑尚未进入反复打磨期，架构可能还会变。
- **通道旁路是本质缺陷，不是 bug**：agent 继承 target 账号权限，禁掉终端接口仍可以从桌面敲开终端、复制剪贴板、用浏览器。多通道冗余让单接口管控形同虚设——这一条无法靠加控制解决，只能靠更细的 OS 级策略（如只读挂载的独立桌面）。
- **证据门控可能表面合规**：只验「引用的观测是否合格」，不验「该观测是否真的证明了需求」。一个形式上合规但语义无关的截图能通过门控。
- **实用性摩擦很重**：目标机必须 Ubuntu 24.04 + X11（Wayland 不支持）、Safari 不支持、Windows 只能走 WSL2 + systemd + Linux Docker（无原生 Windows 部署）、需 Docker / Multipass / cosign 三件套齐全。issue 池里的 Windows / macOS / arm64 bug 基本都源自这里。
- **可审计性的结构性缺口**：控制机制自己没有被自己的可观测性覆盖（issue #73）。对一个把「可审计」当卖点的项目，这是最尴尬的一处。
- **CHANGELOG 未按 release 记录**：只有 Unreleased 一段，v0.0.2 没有逐版说明。
- **仓库体积虚高**：`third_party/` 的 16.5 万行 JSON 让 51 万这个数字失真，也增加了 clone 与检索成本。
- **同名干扰**：`noca.ai` 是一家无关的 no-code AI agent 公司，与 NVIDIA 项目毫无关系——检索时极易混淆。

## 行动建议

- **如果你要用它**：研究 agent 安全、做 computer-use benchmark 对比、或需要一条终端并行驱动多台目标机——这三种场景直接用。**生产环境不要用**：三个 runtime 的保证不一致、多通道旁路无法靠配置消除、host 侧凭据在多平台上仍在修 bug。真要上生产，至少先自己补上 browser controller 的 epoch 绑定和审计事件导出。
- **如果你要学它**：重点看 8 个文件：
  1. `agent/src/noca_agent/orchestrator.py:48-57`（`eligible_evidence`）+ `:41`（`CORRECTABLE_GAPS`）——理解「完成判定不交给模型」怎么落地
  2. `controllers/computer_controller/contracts/execution.py:341-353`（`admission_integrity_hash`）——理解「已接受的计划」如何可密码学验证
  3. `controllers/computer_controller/core/reconciler.py:651`（`_validate_state_binding`）+ `contracts/states.py:41-50`（`StateHeader`）——理解观测绑定的数据结构
  4. `internal/relay/lease.go:38`（`RecoverDispatches`）+ `internal/operationjournal/store.go:151`（`durableCreate`）——理解 unknown-outcome 与崩溃恢复
  5. `agent/src/noca_agent/executor.py:708-729`（`pending_approvals`）——理解审批快照与坐标缩放失效
  6. `agent/src/noca_agent/_write_guard.py`——理解纯 ctypes 的 Landlock + seccomp 写守卫
  7. `internal/credentials/store.go:37,165` + `internal/router/proxy.go:75`——理解凭据引用格式与原子快照切换
  8. `controllers/computer_controller/contracts/base.py:21-42`（`UnsetType` / `Omittable`）——理解 strict schema 里「缺失 vs 显式 null」
- **如果你要 fork 它**：可以从这几个角度补全：
  1. **给 browser controller 补 epoch / state_id 绑定**——这是控制模型内部最大的裂缝，补上之后五道控制才真正名副其实
  2. **审计事件稳定导出 + webhook hook**（回应 issue #73）——让「可审计」从 UI 级升到管道级，顺带接上 SIEM
  3. **把 router 的单点做成可降级**——多 provider 故障转移，或让 router 状态外置可恢复
  4. **跨通道能力收敛**——把「禁用终端」真正做成 OS 级能力限制，而不是接口级开关
  5. **把 51 万行的仓库瘦身**——`third_party/` 的 SBOM 与许可证清单拆到独立 release 或独立仓库

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | 探测受限（429 / JINA 401），未确证是否收录 |
| Zread.ai | [已收录](https://zread.ai/NVIDIA/NOCA)（canonical 名大写 NOCA 才有页面，含四组件表与 `host.openshell.internal:8090` router 机制说明） |
| 关联论文 | [NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use](https://arxiv.org/abs/2612.29645)（55 页白皮书，BibTeX key `li2026noca`） |
| 在线 Demo | 无独立 playground；仓库内 6 支录屏 `docs/demos/*.mp4`，真实轨迹数据集 [OSWorld-NOCA-Traces](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces)（受限访问） |
| 官方文档 | [docs.nvidia.com/noca](https://docs.nvidia.com/noca/docs/overview) · [Quick Start](https://docs.nvidia.com/noca/docs/quickstart) · [CLI Reference](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md) |
| 官方博客 | [Five Controls Help Keep Computer-Use Agents Within Scope](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope)（NVIDIA Research） |
| 外部深度分析 | [NVIDIA Just Published Five Controls for Computer-Use Agents, and Their Limits](https://flowtivity.ai/blog/noca-computer-use-agent-controls)（最值得读的批评文）· [NVIDIA NOCA and Strata: Is the AI Stack Really Local Now?](https://ibl.ai/blog/nvidia-noca-strata-local-agent-stack-what-was-measured)（指出可比性陷阱） |
