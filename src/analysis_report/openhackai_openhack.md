# GitHub推荐：7 个月 5.2k star：OpenHack 用三审陪审团和对照组脚本，把 AI 漏洞报告变成可核对的证据链

> GitHub: https://github.com/openhackai/openhack

## 一句话总结

OpenHack 是一个全本地、零账号的 AI 安全扫描器，它不满足于「模型说这里有漏洞」，而是用三审陪审团裁决 + 逐字证据核对 + 对照组脚本双跑，把每一个漏洞结论都压成可被机器复核的断言。

## 值得关注的理由

1. **它把 LLM 安全工具最致命的两个问题做成了机械机制**。AI 扫描器最大的两个结构性缺陷是「误报不可控」和「边界不可控」——前者因为 finding 的真伪由同一个模型的同一个上下文决定，后者因为 scope 只是 prompt 里的一句话、模型拿着 shell 可以越界。OpenHack 分别用「Advocate / Skeptic / Judge 三审陪审团 + 逐字摘录必须落在被引行号上」和「Docker 无网关内部网络 + 白名单 egress proxy + DNS 首次解析钉死」来回答，前者是代码判定，后者是基础设施强制，都不依赖模型自律。

2. **「对照组脚本」是全项目最值得抄的一个设计**。渗透引擎的 `poc.py:check_script()` 让 harness 自己把模型写的 PoC 跑两遍——无参跑是攻击，必须打印 `POC-CONFIRMED` 并退出 0；带 `control` 参数跑是良性对照，必须退出 1 且不打印该标记。任一不满足就判 `unproven`。这把「这脚本能不能证明漏洞」从模型判断变成了进程退出码判断，源码注释直白地写着 "No model is involved."

3. **工程纪律远超 star 数所暗示的水平**。44,507 行代码只有 11 个运行时依赖，无数据库、无 Web 框架、无 AI SDK、无 Docker SDK；AGENTS.md 是一份带负面清单的架构规约（「不要弱化授权确认」「不要加额外遥测」「不要自动修复」「这些测试不许为了通过而删掉」）；自更新用 Ed25519 签名且「文件名和摘要一起签」，无签名直接拒绝安装；容器镜像只按 digest 拉取、容器内工具按 commit 钉死。同赛道 Strix 有 80k star 而 OpenHack 只有 5.2k，**star 数在 AI 渗透这个赛道几乎完全失效**。

## 项目展示

![OpenHack v2 demo：onboarding → 扫描 → 审阅 findings 全流程](https://raw.githubusercontent.com/openhackai/openhack/main/docs/assets/openhack-v2-demo.gif)

*项目官方 v2 演示动图：本地仪表盘完成四步 onboarding（接入 provider → 选模型 → 选项目 → 开始扫描），再到 findings 审阅页。*

[OpenHack 渗透测试发布演示（官方视频）](https://openhack.com/videos/openhack-pentest-launch.mp4)

*渗透测试侧的发布演示：映射目标 → 攻击 → 独立 agent 复现 → harness 亲自跑 PoC。*

[OpenHack Slack 工作流演示（官方视频）](https://openhack.com/videos/openhack-slack-demo.mp4)

*Slack 侧的 triage 工作流演示。*

> 值得说明的短板：README 和官网**都没有产品界面截图，也没有架构图**。这个项目的架构信息几乎全靠 24KB 的 README 和 9KB 的 AGENTS.md 两份文字承载，视觉层表达是其明显弱项。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/openhackai/openhack |
| Star / Fork | 5,263 / 806（Watcher 19） |
| 代码行数 | 44,507（TypeScript 30.0% + TSX 27.8%、Python 22.8%、CSS 17.7%） |
| 项目年龄 | 6.7 个月（2026-05-23 建仓，2026-05-31 首次提交即开源） |
| 开发阶段 | 稳定维护（近 30 天 28 个 commit，近 90 天 31 个；最新 v2.1.1 于 12-18 发布） |
| 贡献模式 | 独立主导（主作者 `ananay` 提交占比 95.5%，组织下仅 2 个公开仓库） |
| 热度定位 | 大众热门（两周内 star 从 ~500 涨到 ~5,100；GitHub Trending 全球 #3、TypeScript 榜 #1 连续 3 天） |
| License | AGPL-3.0-only（v2.0.0 起由 MIT 变更而来） |
| 质量评级 | 代码 良好 / 文档 良好（AGENTS.md 出色但无设计文档与 CHANGELOG）/ 测试 良好（TS 44 文件 5,622 行 + Python 18 文件 3,718 行） |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

创始人兼主程 **Ananay Arora**，GitHub 账号 `ananay`，149 次提交占全仓 95.5%，第二名只有 7 次——**这是一个 1～2 人团队的产物**。背后是真实商业实体 **OpenHack, Inc.（YC Fall 2026）**，有面向企业的 OpenHack Pro 版本（业务影响评估、triage、自动修复、Slack 集成），另有同团队的基准项目 `openhackai/pentestbench`（17 个应用 / 761 个漏洞）。

最能说明团队水平的是 `AGENTS.md`。它不是普通的贡献指南，而是一份**架构规约**，包含明确的负面清单与不可弱化条款：

> 「不要添加账号要求、部署密钥、其他扫描引擎或自动修复。」
> 「不要移除、弱化、绕过或设为可选任何一条 pentest 护栏，也不要添加任何能关掉它们的设置、flag、环境变量或代码路径。」
> 「不要为了让某个改动通过而删除或放松这些测试。」

并且把「源码扫描只读不执行」「容器内引擎拿不到邮箱 token」「凭证不得进入报告」「账户 token 只发给 OpenHack 应用、绝不出现在报告/日志/提示词/engagement 文件/容器里」这些约束写成了物理落点，而不是口号。这是工程级约束写作，不是 prompt 拼装式实现的标志。

### 问题判断

作者看到的是别人没认真处理的两件事：

**其一，AI 扫描器的 finding 不可信**。传统 SAST（Semgrep/Snyk）确定性但检出率数量级落后；LLM agent 扫描器检出率高，但「finding 的真伪由发现它的那个模型、在那个上下文里自己决定」——无法区分「模型很自信」和「漏洞真的存在」。作者的判断是：**发现不稀缺，独立验证才稀缺**（cn-sec 的独立复现实验印证了这点：29 个候选 → 21 个 finding → 只有 7 个通过验证）。

**其二，让 LLM 拿着 shell 时，scope 是纸老虎**。OpenHack 的解法是承认「prompt 里的规则只是建议」，于是把范围下沉到网络层。

**时机为什么是现在**：2026 年底模型的长上下文、结构化输出和工具调用能力刚好跨过「让 agent 做陪审团复核」的门槛。同时一次 arXiv 综述给出了反向警示——成熟 coding-agent 底座（如 Claude Code）拿 101.3 分，自建 agent scaffold 只有 72.0 分，8/20 个框架甚至低于裸工具调用。OpenHack 的对策不是自建更强的底座，而是**把验证做在 harness 层**。

**关键的演化路径**：2026-05-23 建仓，2026-05-31 首次提交就写着 "Initial commit - open-source release"——**产品先做完再开源**。v1 是 Python（5 月至 11 月），2026-11-23 用 TypeScript + Bun **全量重写**为 v2（单提交 317 个文件、删除 47,152 行、新增 13,126 行），版本号从 v0.2.4 直接跳到 **v2.0.0，跳过 v1.0.0**。这是一个刻意的信号：v2 标记的不是「第二个大版本」，而是「换语言栈 + 换产品形态」（托管多 agent 服务 → 本地 CLI + 仪表盘）。Python 引擎的 README 也写明："It was copied from `openhackai/pentest-harness` without the hosted Cloudflare service and the benchmark scripts."——**先有商业托管服务，再抽出开源引擎**。

### 解法哲学

**作者明确不做什么，比做了什么更有信息量**：

| 选择 | 明确放弃的东西 |
|------|--------------|
| 验证优先于发现 | 宁可漏报也不让未经验证的 finding 进 validated；模型三方不一致就落 `uncertain`，不做平均、不让上游赢 |
| 范围靠基础设施强制 | 不用 prompt 管约束，改用无网关 Docker 网络 + 白名单代理 + DNS 钉死 |
| 本地优先、零账号 | 无数据库（状态全是本地 JSON 文件树）、无部署密钥、无账号强制 |
| 遥测自我约束 | 只有「安装」和「更新」两个事件，且源码检出、CI、`DO_NOT_TRACK`、`OPENHACK_TELEMETRY=0` 下自动关闭 |
| 不自动修复 | AGENTS.md 明令禁止；源码扫描侧只读，`inventory()` 用 `O_NOFOLLOW | O_NONBLOCK` 打开文件，工具只有 `list_files / read_file / search` 三个只读入口 |
| 不多给 token | 每条候选 3 次模型调用（advocate + skeptic + judge），但 research 角色只给 1 轮工具预算 |

**性能 vs 易用性**：作者明确偏向可解释性。宁可牺牲检出率也要保证每条 finding 都带（文件、行号、逐字摘录）且被 harness 核对过，因为审计一个误报的成本远高于漏报一条。

**开放 vs 封闭**：`AGPL-3.0-only`（2026-11-23 从 MIT 改来）。AGPL 的网络条款意味着托管 SaaS 必须开源，这与「有商业化意图」存在张力——作者选择放弃「把 AGPL 核心做成闭源 SaaS」这条路，保留 AGPL 允许的企业版口子。这说明**生态控制权的优先级高于企业渗透率**。

### 战略意图

- **定位**：核心产品，不是 demo。开源本地版就是产品本体，README 是完整的产品文档。
- **开源策略**：genuinely open，但受 AGPL 约束。
- **商业化路径**：OpenHack Pro（业务影响评估、triage、自动修复、Slack 集成，明确标注「这些是 Pro 能力，不是本地扫描器已启用的集成」）；另有一条门控中的托管邮箱（`OPENHACK_ACCOUNT=1`）——因为大量应用注册需要邮箱验证码，这是黑盒渗透的真实阻塞点。
- **明确的负向路线图**：不加账号强制、不加部署密钥、不加其他扫描引擎、不做自动修复、不加额外遥测。这份「不做什么」清单本身就是作者的长期承诺，也是这个项目区别于竞品的地方。

## 核心价值提炼

### 创新之处

按「新颖度 × 实用性」排序：

1. **对照组（control run）式的 PoC 机械判定** — 新颖度 5 / 实用性 5 / 可迁移性 5
   `poc.py:check_script()` 让 harness 自己把脚本跑两遍：无参 = 攻击（须打印 `POC-CONFIRMED` 且退出 0），带 `control` = 良性对照（须退出 1 且不打印该标记）。任一不满足即 `unproven`。注释写明 "The mechanical part: run the script both ways and decide. **No model is involved.**" 适用场景：AI 生成 SQL、脚本、测试用例的验收。

2. **消融实验即代码** — 新颖度 5 / 实用性 5 / 可迁移性 5
   `engine/src/ph4/variants.py` 是一份命名配置登记表，16 个 variant 每个是「基线 + 一段提示词增量」，注释里写的是**实测结论**而非猜测。例如：`GENTLE` 记录「17 个应用中有 5 个被 tester 自己的流量打挂」（一次发现脚本并发打出 22,147 个路径）；`AUTHORIZATION_PASS` 记录「60 个授权漏洞每次跑只发现 9 个，只有部分跑能发现 24 个」。这是把 prompt engineering 变成可测量科学的做法，**任何 prompt 驱动的 agent 产品都能直接抄**。

3. **DNS 首次解析钉死 + 通配符只给公网** — 新颖度 5 / 实用性 4 / 可迁移性 5
   `pick_addresses` 用 `PINNED` 字典记录「这个名字第一次解析时是不是内网」，一旦定为公网，后续解析到内网地址一律拒绝；且只有 engagement **精确点名**的 host 才允许解析到内网，`*.example.com` 一律公网——理由是「目标方控制着自己的 DNS」。直接防住 SSRF-through-DNS 这类攻击。

4. **从实际命令反推覆盖率的 ledger** — 新颖度 5 / 实用性 4 / 可迁移性 4
   `engine/src/ph4/coverage.py` 不问 agent「你测了什么」，而是让另一个**无工具的分析师 agent** 去读 tester 实际跑过的 shell 命令日志，反推出（路由 × 攻击类别 × 身份）三元组，把「从未尝试过的攻击类别」回灌进 tester 的下一轮 prompt。覆盖率从「自述」变成「从流量反推」。

5. **机械证据校验 + 唯一匹配重定位** — 新颖度 4 / 实用性 5 / 可迁移性 5
   `checkEvidence()` 要求 finding 携带文件 + 行号 + 逐字摘录，harness 核对摘录是否真的在该行范围内（`lines.slice(line-1, endLine).join("\n").includes(evidence)`）。若内容在文件里**唯一匹配**但行号偏移，`canonicalizeEvidence()` 只重定位行号，且仅当 `matches.length === 1`（有歧义就放弃）。并且注释明确「绝不归一化 token、字符串内容、省略的行或臆造文本」。

6. **在容器内核层面接管 HTTP 客户端以强制标记头** — 新颖度 5 / 实用性 4 / 可迁移性 3
   `marker.py` 生成 `usercustomize.py`，monkey-patch `http.client.HTTPConnection.putrequest/putheader`（这一层同时覆盖 requests / urllib3 / urllib / sqlmap / jwt_tool），并用 `importlib` 的 `MetaPathFinder` 包装 playwright 的 `new_context` / `launch_persistent_context`（同时兼容 `extra_http_headers` 与 `extraHTTPHeaders` 两种命名）。配置完还要**读回验证**（grep 三个文件 + 计数 + import 测试），失败则整个 run 不启动。

7. **订阅型 CLI 的「只当 LLM 用」适配层** — 新颖度 5 / 实用性 4 / 可迁移性 4
   复用 Codex CLI / Claude Code CLI 的登录态，但把它们的**一切执行能力关掉**：Codex 侧 `--disable` 21 个特性（含 shell_tool、code_mode、hooks、plugins、browser_use、multi_agent 等）+ `--sandbox read-only`；Claude Code 侧 `--safe-mode --restricted --tools "" --strict-mcp-config --mcp-config {"mcpServers":{}} --permission-mode dontAsk`。再用 JSON Schema 信封把工具调用拉回 OpenHack 自己执行，并对 CLI 的流式事件**逐行 fail-closed 校验**——出现任何未声明事件或原生 `tool_use` 就抛错停止扫描。

8. **覆盖率的「强制回执 + 恢复 agent」模式** — 新颖度 4 / 实用性 5 / 可迁移性 4
   `coverage.ts` 的 `planSource()` 保证「每个源字符都有归属」（长文件按 16,000 字符切片，切在换行边界，批上限 32,000 字符 / 6 segments）；模型必须为每个 key 返回 `reviews[key]` 回执；缺回执的 segment 判为未完成并派专职恢复 agent，父任务合并后才算 complete；任一 gap → 整个 scan 落 `partial`。

9. **`link()` 实现的崩溃安全进程锁** — 新颖度 4 / 实用性 5 / 可迁移性 5
   `processLock()` 用 `open(tmp, "wx")` + `link(tmp, path)`——link 是原子的且 EEXIST 明确。锁文件带 `pid:token`，释放时只有 token 匹配才 unlink（防误删他人锁）；崩溃恢复用 `.recovery` 门控 + `processAlive(pid)` + 锁内容格式校验，递归深度上限 8。

10. **`link()` 之外的自更新安全基线** — 新颖度 3 / 实用性 5 / 可迁移性 5
    签名消息是 `archive\nsha256\n`（**文件名和摘要一起签**，注释说 "one release cannot stand in for another"）；无签名直接拒绝安装；解压用 `tar -xOzf` **只提取指定成员**而非 `tar -x`（防路径穿越）；换手前先跑 `--version` 自证版本号；临时目录与目标**同文件系统**以保证 rename 原子；扫描进行中拒绝更新。

11. **PoC 静态安全警告** — 新颖度 4 / 实用性 4 / 可迁移性 4
    源码扫描侧从不执行 PoC，但 `pocWarnings()` 静态扫出脚本里硬编码的非 localhost 主机名，以及 `curl | sh` / `eval` / `base64 -d` / `rm -rf` 等模式，作为警告展示在 finding 上方。**承认「prompt 的规则不是保证，所以这里用代码检查」**。

### 可复用的模式与技巧

1. **断言的机械可复核性**：任何 AI 产出的断言都应携带（权威源标识 + 定位符 + 逐字摘录），由 harness 而非模型核对；不通过即**降级而非丢弃**。
2. **对照组验证（control run）**：证明「X 成立」的脚本必须同时能证明「良性版本上 X 不成立」，两者都跑，看退出码。
3. **一致即确认，不一致即 uncertain**：多来源结论冲突时降级并保留全部理由，不取平均、不让上游赢。适用于代码评审、事实核查、风险评级。
4. **第三方结论以 untrusted 数据注入**：把其他 agent 的评估当**数据**而非指令传给裁决者，防提示注入污染裁决。
5. **强制回执 + 恢复 agent**：把工作切成有唯一键的单元，要求模型逐键回执；缺回执派专职恢复；任何未完成 → 上层状态降级为 `partial` 而不是 `complete`。
6. **范围靠基础设施强制**：网络出口用无网关内部网络 + 白名单代理 + DNS 钉死，而不是靠 prompt 说「只测这些主机」。
7. **失败即停（fail closed）的流式协议校验**：逐行校验子进程事件流，出现未声明事件或越权动作立即终止整个任务。
8. **原子 JSON 状态层**：临时文件 + `rename` 原子替换 + `link()` 进程锁 + schema 逐项容错解析（单个设置项坏掉不阻止启动）+ `O_NOFOLLOW` 防符号链接逃逸 + `O_NONBLOCK` 防 FIFO 挂起。
9. **自更新的安全基线**：文件名+摘要一起签名 / 无签名拒绝安装 / 白名单成员解压 / 换手前自证版本 / 同文件系统 rename / 运行中拒绝。
10. **消融即代码**：把每个提示词增量做成命名 variant + 记录实测结论，让 prompt 迭代可测量。
11. **不读登录凭据，只问 CLI**：`codex login status` / `claude auth status --json`，只问 CLI 状态，不复制 token 文件。

### 关键设计决策

**决策 1：三审陪审团（Advocate / Skeptic / Judge）**
- **问题**：单个 agent 自我确认 → 误报率高，且无法区分「模型很自信」与「漏洞真的存在」
- **方案**：`scanner.ts` 的 `runTask()`。三个角色定义在 prompt 里而非不同模型实例；上下文相互隔离（judge 拿到的是候选本身 + 前两者的结论，不共享历史对话）；裁决靠 `confirmationGap()`——必须 advocate 与 validator 都 `validated`、三者 severity 完全一致、且不为 low，否则落 `uncertain`；judge 只在另两方都出结论后才被调度
- **Trade-off**：token 成本 ×3；换来「未经三方一致确认的 finding 一律不进 validated」，且 uncertain 仍然可见不丢弃
- **可迁移性**：**高**

**决策 2：机械证据校验**
- **问题**：LLM 常把行号记错、把代码「美化」后再引用
- **方案**：`checkEvidence()` 在候选入库时立即执行，不通过就不进陪审团；第二道校验在 `onTool` 回调——`read_file` 返回的实际片段必须包含全部 evidence 才置 `readCandidate`，若 advocate/validator 判 validated 但 `!readCandidate` 或触到工具上限，**强制降级为 uncertain**（注释："Agent did not independently read the full cited evidence."）
- **Trade-off**：模型常因行号偏移被误判 → 用唯一匹配重定位补偿；但虚构的 evidence 无法通过
- **可迁移性**：**极高**

**决策 3：PoC 双重判定——以及「不执行代码」承诺的边界**
这是本项目最微妙的设计，源码把矛盾化解得很清楚：
- **源码扫描侧（TS）从不执行代码**。PoC 阶段只是写一段文本给用户自己跑，`proofSchema` 的 status 只有 `written` / `unavailable`，并用 `pocWarnings()` 静态检查危险模式
- **渗透测试侧（Python）才真跑**，而且跑在**容器内**：`shell.py` 强制要求隔离前缀 `["docker", "exec", <container>]`，否则直接抛错
- **所以「不执行代码」在各自世界里都成立**：扫描器不跑被扫代码；渗透器的脚本跑在隔离容器里，只打 in-scope 目标
- **Trade-off**：每个 finding 多两次真实请求 + 一次模型写脚本

**决策 4：egress proxy 强隔离与 scope 强制**
- **问题**：让 LLM 自由调 shell 时，「只测授权目标」必须由基础设施保证
- **方案**：`docker network create --internal`（agent 容器所在网络无网关，唯一出口是 proxy 容器）+ agent 容器 `--read-only --cap-drop ALL --security-opt no-new-privileges:true` + 无 host mount + **无 docker socket**；白名单匹配支持精确 host / host:port / `*.example.com`；**裸通配符被拒**（引擎与 TS 侧各有一份镜像校验）；DNS 解析后用 `ipaddress` 拦内网/link-local（云 metadata!）/保留地址；**首次解析钉死**防 DNS rebinding；HTTP 侧 proxy **替换** agent 自设的 `Host` 头并**丢弃** agent 自设的标记头
- **Trade-off / 护栏的真实强度**：强在网络层（不是 prompt），弱在**只约束出站流量**——若模型把某个 in-scope 主机上的某条路由误判为「目标应用的一部分」，它对该主机可以任意攻击，包括写操作。剩下只有 `guardrails.refuse_damage`（正则黑名单）。README 自己承认：**「非破坏行为是对模型的指令，辅以 replay 与 proxy 日志，不是技术保证」**
- **可迁移性**：**高**（「网络层强制 + DNS 钉死 + 标记头防篡改」三件套）

**决策 5：双语言边界「谁执行代码」**
- **问题**：全用一种语言还是分家
- **方案**：TS 做只读审计与编排，Python 做容器内动态攻击；两者唯一接口是 engagement JSON schema
- **Trade-off**：**两套语言、两套测试、两套构建链**。Python 侧 7,973 行源码 + 18 个 pytest（3,718 行）；TS 侧 44 个 test 文件（5,622 行）。且 `runner.ts` 的 `EngagementInput` 与 `engagement.py` 的 dataclass 是**手工镜像，无生成、无契约测试**——改一个字段要记得改另一侧
- **可迁移性**：**低**（特定历史约束下的选择，不是通用模式）

**决策 6：本地优先 / 零账号 / 无数据库**
- **方案**：状态全是本地 JSON 文件树；`atomicJson()` 用临时文件 + `rename`（POSIX 原子替换）+ 可选 fsync；`processLock()` 用 link 原子性实现进程锁；`getConfiguration()` 对每个设置项**单独 safeParse**，坏配置用默认值并警告，**旧配置文件永远不会阻止程序启动**
- **Trade-off**：无事务、无查询能力；换来零安装、零服务、`rm -rf ~/.openhack` 即可卸载
- **可迁移性**：**高**

**决策 7：confirm 卡片机制**
`src/core/chat-tools.ts` 的 `confirmedTools` 集合把 `create_pentest` / `update_pentest` / `delete_pentest` / `start_pentest_run` / `resume_pentest_run` 五个危险工具变成 UI 上的 Run / Cancel 卡片，人点了才跑。API key 从不经过 chat。**「让 agent 能提议危险动作，但执行权在人」**是通用模式。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | OpenHack | Strix | ARTEX | PentAGI | Semgrep 等确定性 SAST |
|------|---------|--------|--------|---------|---------------------|
| 核心方法 | 三审陪审团 + 逐字证据核对 + 对照组 PoC 双跑 | Agent 图谱 + Docker 沙箱 | MITM 录制代理 | 分层多智能体 + 20+ 工具 | 规则匹配 |
| 验证层 | **有**（三方裁决 + 进程退出码判定） | 依赖模型输出 | 依赖流量录制 | **缺**陪审团与机械校验 | 无运行时验证 |
| Scope 强制 | **网络层强制**（无网关 + 白名单代理 + DNS 钉死） | 沙箱隔离 | 代理录制 | 依赖 agent 自觉 | 不适用 |
| 部署形态 | 全本地、零账号、零遥测（除两个事件） | CLI / Docker | 自托管 Web 控制台 | 本地模型自治 | SaaS / CLI |
| 许可 | AGPL-3.0-only | Apache-2.0 | MIT | — | 商用 |
| Star 量级 | 5,263 | ~80,000 | ~45,000 | — | — |
| 官方基准检出率 | 43.21% catalog F1 | 17.2% / 17.3% | 17.3% / 22.7% | — | 265/768 口径不同 |

### 差异化护城河

1. **机械证据链** —— `checkEvidence` + 三方裁决 + 对照组 PoC，竞品里没有等价物。Strix 与 ARTEX 的 finding 信任模型输出；OpenHack 的每条 validated finding 都带 （file, line, 逐字 evidence） 且被 harness 核对过。
2. **基础设施级 scope 强制** —— Strix/PentAGI 的 sandbox 做不到网络层这一层。
3. **证据与工具的供应链钉死** —— 镜像**只按 digest 拉取**（`images.ts` 注释："a tag can be overwritten by anyone with push access, and the runner image is started with the Docker socket, so a replaced image would control the tester's machine"），容器内 sqlmap/jwt_tool/ffuf/SecLists 全部**按 commit 钉死**（Dockerfile ARG + `git rev-parse HEAD` 校验）。
4. **消融实验即代码** —— 作者的迭代速度来自这个。
5. **AGPL + 零账号 + 无遥测** —— 对纯商业竞品构成合法性优势，「数据不出本地」是被审计场景的硬需求。

### 竞争风险

1. **基准不可比、无第三方复现**（最实的一处短板）。The Terminal 指出：OpenHack 每应用只跑 1 次而对手取 3 次平均，比较不对等；judge 未具名；基准厂商自跑自判；即便照收仍漏 509/761；ARTEX 在三个应用上反超。缓解措施是 `variants.py` 的多 variant 消融与 `review.py` 的四种 merge policy——说明作者自己也意识到「计分口径会改变结论」，但**没有公开的第三方复现**。
2. **星标量级差 15 倍**（5.2k vs Strix 80k），生态、文档、集成度、CI 友好度全面落后；AGPL 进一步劝退企业采用——与「目标用户含大型企业」存在张力。
3. **单人主导，巴士因子 1**（95.5% 提交）。
4. **能力矩阵不对称**（Issue #64）：source scan 支持 6 类 provider，pentest 只支持 OpenAI/Morph/兼容端点——订阅用户在渗透侧根本用不了。
5. **架构风险：guardrails 管命令不管脚本**。`guardrails.refuse_damage` 是正则黑名单，拦得住 `DROP TABLE` / `rm -rf` / 改 `package.json`，但**拦不住 agent 自己写的 PoC 脚本在生产上写数据**——PoC 阶段执行的是模型写的脚本文件，而 guardrails 只检查命令字符串。Sprocket Security 报告的「agent 在验证阶段写入生产库、团队通宵恢复」正是这个缺口的现实版本。这是**当前设计里最尖锐的架构缺口**。

### 生态定位

**「本地优先、可审计的 AI 安全工程工作台」**——不是「又一个扫描器」，而是**证据链生产工具**。最接近的定位对标不是 Strix，而是漏洞管理平台里的 evidence pipeline（Wiz/xsiam 那一侧的输入端）。

赛道是**红海中的技术蓝海**：参与者密集，但「三审对抗验证 + 机械证据校验 + 基础设施级范围强制 + 全本地零账号 + 模型自选」这组组合在竞品中无等价物。赛道整体的信任危机（ARTEX 被 FBI 通报、公网控制台暴露、fork 投毒）反而利好「本地优先 + 默认不破坏 + 有证据链」的合规型项目。

## 套利机会分析

- **信息差**：**star 数在 AI 渗透赛道几乎完全失效**。OpenHack 只有 Strix 的 1/16 star，却在官方基准中检出率反超。更妙的是 Trending 红利已经释放完毕（12-18 单日 +1,196，之后四天每天 +600~1,150），**追 star 的窗口已经关了，但读代码的窗口正开着**——社区认知与实际工程水平不匹配，这才是真正的机会点。
- **技术借鉴**：本项目至少有 6 个可以直接搬走的模式——对照组验证、断言的机械可复核性、第三方结论以 untrusted 数据注入、强制回执 + 恢复 agent、网络层 scope 强制、`link()` 进程锁 + 原子 JSON 状态层。**即便你完全不做安全产品**，第 2、4、8 条适用于任何「LLM 产出断言」的系统（代码审计、文档事实核查、尽调报告、法律证据链）。
- **生态位**：填补了「LLM agent 扫描器有检出率但没有可审计证据」这个空白。这个位置在工具链里是**证据生产端**，天然对接漏洞管理平台、SOC、CI 门禁。
- **趋势判断**：符合两大趋势——AI agent 渗透测试从玩具走向可用工具；以及合规驱动的「数据不出本地」需求。**后发优势明显**：v1 用 Python 探索了半年（`variants.py` 里的消融结论都是那半年攒的），重写后两个月就把工程化补齐。AGPL + YC F26 的组合说明团队还在投入期。
- **额外观察**：官方基准脚本**没有开源**（engine README 明说 "without ... the benchmark scripts"），这既是保护也是遗憾——外部无法复现 43.21% 这个数字。

## 风险与不足

1. **基准不可信是最需要警惕的一点**。厂商自跑自判、比较不对等、judge 未具名、无第三方复现。同赛道已有项目（ARTEX）因类似问题被社区信任危机反噬。
2. **guardrails 的作用域漏洞**（上文已述）：命令级正则黑名单管不住模型自写脚本对生产数据的写入。README 自己承认非破坏行为「是指令而非技术保证」。
3. **scope 只约束出站流量**。Starlog 的批评成立：模型若把 in-scope 主机上的某条路由误判为「应用的一部分」，可对该主机任意攻击。
4. **AGPL 的采用阻力**。v2.0.0 起从 MIT 改 AGPL，且 README 只以「从 license-change commit 起生效」一句带过，未显著提示——这对嵌入式商用是实质影响。
5. **单点风险**：95.5% 提交集中在一人；巴士因子 1。
6. **工程债**：**完全没有 lint / format 配置**（无 ESLint / Prettier / Biome / ruff / pre-commit）。5.8 万行代码完全依赖人工一致性。TypeScript 侧靠 `strict` + `noUncheckedIndexedAccess` 兜住大半，**Python 侧 7,973 行零类型检查**，是全仓最脆弱的部分。
7. **文档缺口**：无设计文档、无 ADR、无 CHANGELOG、无 CONTRIBUTING.md、无 issue/PR 模板（`.github/` 下只有 `workflows/`）。AGENTS.md 是全仓库最有价值的文档，但不能替代变更历史。
8. **自身攻击面**：Issue #110（渗透 finding 证据回吐测试凭证）与 #123（少于 4 个字符的密钥不脱敏，`activity.ts` 里的 `secret.length >= 4`）都直接违背 AGENTS.md 的承诺。凭据还是**明文存 `credentials.json`**（非 keychain）。
9. **HTTPS 隧道内速率限制按连接而非按请求**（README 自陈）。且 `X-OpenHack-Engagement` 自定义头会触发 CORS 预检，改变目标应用行为。
10. **能力矩阵不对称**：订阅型 provider 完全不能跑 pentest。
11. **无浏览器级 E2E 测试**（无 Playwright/Cypress），仪表盘层约 45% 的代码量（TSX 27.8% + CSS 17.7%）没有端到端保护。
12. **平台覆盖**：仅 macOS/Linux glibc，Alpine/musl 不支持，Windows 待 publisher 签名。

## 行动建议

### 如果你要用它

- **适合**：需要「finding 必须可复核」的场景——合规审计、给客户或监管方的证据材料、渗透授权留痕、团队内部深度审计（而非 CI 门禁）。
- **不适合**：CI 强制门禁。确定性 SAST（Semgrep 等）才是那个位置，两者互补而非竞争。OpenHack 每次扫描花 token（默认上限 $50）且结果有概率性。
- **替代方案**：如果你只是要「AI 帮你找漏洞」，本项目未必是当下最优选——同赛道 Strix 生态更大、CI 友好、Apache-2.0 更适合商用。OpenHack 的价值集中在**证据链与授权合规**，用之前先确认你缺的是这个。
- **务实建议**：本地扫描 + 只读审计这条线值得直接用；渗透那条线建议只在**你有 Docker、有授权、有隔离环境**的前提下用，并先读 `engine/README.md` 的 "Limits to know about"。
- **注意**：MIT→AGPL 的实质变更，若要嵌入商用产品，先做法务评估。

### 如果你要学它

**优先读这几个文件**（按性价比排序）：

| 想学什么 | 看哪里 |
|---------|--------|
| 机械证据校验 | `src/harnesses/code-scanning/scanner.ts`（`checkEvidence` / `canonicalizeEvidence` / `confirmationGap`） |
| 对照组验证 | `src/harnesses/pentest/engine/src/ph4/poc.py`（`check_script`） |
| 覆盖率强制回执 | `src/harnesses/code-scanning/coverage.ts`（`planSource`）+ `types.ts` 的 `sourceReviewSchema` |
| 从日志反推覆盖率 | `src/harnesses/pentest/engine/src/ph4/coverage.py` |
| 网络层 scope 强制 | `src/harnesses/pentest/engine/docker/egress_proxy.py` + `ph4/sandbox.py` |
| DNS rebinding 防护 | `ph4/` 中的 `pick_addresses` / `is_internal` / `PINNED` |
| 标记头强制注入 | `ph4/marker.py`（`usercustomize.py` + playwright 的 MetaPathFinder） |
| prompt 消融方法论 | `src/harnesses/pentest/engine/src/ph4/variants.py` |
| 复用订阅 CLI 只当 LLM 用 | `src/providers/subscription.ts` + `cli-protocol.ts` |
| 原子 JSON 状态层 | `src/core/files.ts`（`atomicJson` / `processLock`） |
| 自更新安全基线 | `src/core/updates.ts` |
| 模型输出边界 | `src/providers/bounded-json.ts` |

**还必须读 `AGENTS.md`**——它不是文档，是这个项目的方法论本体：负面清单、不可弱化的护栏、以及「这些测试不许为了通过而删掉」的态度。

**最值得直接抄走的三件事**：对照组验证（control run）、断言的机械可复核性、网络层 scope 强制。这三条在任何「LLM 能动手」的系统里都成立，且与安全领域无关。

### 如果你要 fork 它

- **先修的三个洞**（按优先级）：① `guardrails` 从命令级扩展到**脚本内容级**（当前 PoC 阶段执行的模型自写脚本绕过了命令黑名单，这是最尖锐的缺口）；② Issue #110 凭证回吐 + #123 短密钥不脱敏，顺手把凭据迁到系统 keychain；③ `EngagementInput`（TS）与 `engagement.py`（dataclass）之间加**契约测试或代码生成**，别再手工镜像。
- **补齐工程债**：加 ESLint/Prettier 或 Biome；给 Python 侧加 mypy 或 pyright（7,973 行零类型检查）；补 CHANGELOG（v0.2.4→v2.0.0 这种跳过 v1.0.0 的大版本变更目前完全无记录）。
- **补文档**：ADR（为什么双语言、为什么 AGPL、为什么跳过 v1.0.0）、issue/PR 模板、CONTRIBUTING。
- **如果你想要商业化友好许可**：这是 AGPL，fork 不会让你更好用；但 `variants.py` 里的消融结论是**这个项目真正的资产**，独立复现它们比 fork 更有价值。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | 未收录（直接访问返回 429，搜索亦无该仓库页面） |
| Zread.ai | 未收录（403；可用 `zread submit openhackai/OpenHack` 申请收录） |
| 关联论文 | 无直接关联论文。PentestBench 是基准不是论文；相关的反向警示是一篇 2026-12 的 arXiv 综述（20 个 LLM 渗透框架横向对比，指出成熟 coding-agent 底座 101.3 分 vs 自建 agent 72.0 分） |
| 在线 Demo | 无托管 Demo（**产品设计上就是本地运行**）。本地仪表盘 http://127.0.0.1:6969；官方演示视频 https://openhack.com/videos/openhack-pentest-launch.mp4 |
| 官方博客 | https://openhack.com/blog （11 篇）；重点读 Introducing OpenHack v2、Open-source pentester、Introducing PentestBench |
| 官方基准 | https://openhack.com/benchmarks （注意：基准脚本未随引擎开源，外部无法复现） |
| 外部深度评测 | [The Terminal 的批评](https://theterminal.space/security/openhack-pentest-harness-33-percent-own-benchmark) · [Starlog 的架构分析](https://starlog.is/articles/cybersecurity/openhackai-openhack) · [cn-sec 的实操复现](https://cn-sec.com/archives/5687161.html) |

---

*分析方式：三阶段 repo-miner（网络 / 元 / 内容），全部结论基于 v2.1.1（commit `2789ead`）的源码与 git 历史；竞品数据与基准数字来自官方与第三方来源，已在文中标注来源与可比性限制。*
