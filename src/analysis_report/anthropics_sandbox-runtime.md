# GitHub推荐：Claude Code 沙箱开源：8.4K star，不用容器把权限弹窗换成边界

> GitHub: https://github.com/anthropics/sandbox-runtime

## 一句话总结

Anthropic 把 Claude Code 的安全基座抽出来开源：用 macOS Seatbelt、Linux bubblewrap+seccomp、Windows Job Object 三套原生原语，在 OS 层给任意进程套上文件与网络边界，不用容器、不用 microVM，代价是隔离强度最低——但策略最好写、启动最快，是目前唯一自带域名级 allowlist 的 Tier-1 agent 沙箱工具。

## 值得关注的理由

1. **这是 agent 安全栈里最被低估的一层**。所有人都在谈 agent 的权限弹窗、模型安全、容器隔离，但真正决定「agent 能不能安全跑 shell」的是进程边界这一层——sandbox-runtime 是 Anthropic 官方对这一层的完整实现，且是三个平台同一套策略模型。
2. **工程纪律高得反常**。自有实现只有 2.2 万行 TypeScript，测试却有 6.6 万行（3 倍于实现）；`unwrap` 出现 0 次、空 catch 出现 0 个、`: any` 仅 7 处；注释密度 46%，大量注释在解释「为什么这样设计」和推演失败模式。这是把安全工程当作长期基础设施在做。
3. **两套「反主流」的技术路线同时成立**。一是 seccomp 过滤器编译期烘焙进二进制（可 diff、可审计、零运行时依赖），二是 AWS SigV4 凭据在代理侧重签（沙箱内永远只拿到假凭据）。这两条都不是社区常见做法，但都解决了真实问题。

## 项目展示

![Claude Code 沙箱架构：OS 原语 + 代理双层边界](https://assets.claude.com/0d1c612947c798aef48e6ab4beb7e8544da9d41a.png)
*Claude Code 沙箱的架构示意：文件边界（OS 原语）+ 网络边界（宿主代理）双层，两层缺一不可*

![Claude Code 云端架构：gVisor + Git 代理](https://assets.claude.com/e8f66bcf73d9d23cae67e67776b2d31373c13050.png)
*对比参考：Claude Code 云端跑的是 gVisor 用户态内核沙箱，而不是 srt——本地用 srt、云端用 gVisor，是 Anthropic 有意为之的分工*

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/anthropics/sandbox-runtime |
| Star / Fork | 8,394 / 758（fork/star 比 9%，大量企业内 fork 改造） |
| 代码行数 | 127,054 行（含 vendor）/ 自有 88,638 行；语言分布：TypeScript 93.7%、Rust 21.2%（全在 vendor）、PowerShell 3.6%（vendor）、C 0.8%（vendor）、Java 0.3% |
| 项目年龄 | 14 个月（2025-10-20 创建，原在 anthropic-experimental 组织，现已转入 anthropics） |
| 开发阶段 | 密集开发但近期断崖放缓（2026-06 单月 211 commits → 2026-11/12 连续两月 <15 commits） |
| 贡献模式 | 小团队协作：10 名 Anthropic 内部工程师贡献 91% 的提交，主贡献者仅占 17.8%；总贡献者 50 人 |
| 热度定位 | 大众热门 + 官方旗舰级开源（8.4K star / 758 fork / 30 watcher） |
| 质量评级 | 代码[优秀] 文档[优秀但缺 CHANGELOG/SECURITY.md] 测试[充分] 工程治理[不足：无 SECURITY.md、无 CONTRIBUTING.md、227 个 PR 积压、topics 为空] |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

这是一个**组织账号下的项目**，但真正的作者信息藏在贡献者列表里：主力开发者 `ig-ant`(160 commits)、`elhajjj`(143)、`ronleizrowice-ant`(125)、`shawnm-anthropic`(115)、`ollie-anthropic`(92)、`ddworken`(85)、`dylan-conway`(49)，全部是 Anthropic 员工。

其中两位身份可考：David Dworken 与 Oliver Weller-Davies 正是 Anthropic 官方博客《[Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing)》（2025-10-20）的作者——**博客作者就是仓库主要提交者**。这说明项目不是事后补开源的公关品，而是「内部先落地、写完再开放」的自然结果。

### 问题判断

作者看到的是一个**审批疲劳**问题。Anthropic 自己的数据：Claude Code 用户对权限提示的批准率高达 97%；在 1,053 名付费测试者的研究中，受试者只以 13.6% 的概率发现一条刻意构造的危险命令——且在会话初期高达约 17%。也就是说，弹窗机制本身已经失效：用户会习惯性点「允许」。

传统方案（容器 / microVM）对 agent 不适用：启动开销高（每次命令一个容器不可接受）、需要特权、agent 一次任务跑几十条命令。而且纯弹窗式方案有个致命漏洞——它管住了 agent 的**意图**，管不住 agent **自己写的文件**。

作者的判断是：**把弹窗换成边界**。文件隔离和网络隔离必须同时存在——只有文件隔离，恶意代码可通过网络把 `~/.ssh/id_rsa` 传出去；只有网络隔离，可读密钥可以等日后泄露。

**时机**：2025 年下半年，agent 从「对话」转向「自主执行」。Claude Code 自己的产品节奏把这个问题推到了必须解决的临界点。

### 解法哲学

作者明确选择的是 **secure-by-default + 拒绝静默降级**，而且这是可审计的代码契约，不是口号。`src/cli.ts:47-58` 里有一段注释值得逐字读：

> The defaults are not a weaker version of any settings file — they are a different config, so falling back to them drops rules rather than relaxing them.

翻译过来是：内置默认值**不是**任何配置文件的弱化版本，它们是**另一份配置**，回落到默认值等于**丢掉规则**而不是放松规则。所以配置文件一旦存在但解析失败，进程直接 `exit(1)` 并告诉你丢了什么，不跑。

这条不变式在代码里有 25+ 处可查的落点：

| 场景 | 行为 | 出处 |
|------|------|------|
| 配置文件存在但解析失败 | 拒绝运行，列出将丢失的规则 | `src/cli.ts:47-58` `refuseSettings()` |
| 策略回调抛异常 | 视为拒绝（fail closed） | `src/sandbox/request-filter.ts:82-85` |
| seccomp 命名空间建立失败 | 非零退出，绝不无隔离运行 | `vendor/seccomp-src/apply-seccomp.c:33-35` |
| glob 展开超出上限 | 不截断（截断 = 静默 un-deny） | `src/sandbox/read-deny-glob.ts` |
| mxc 后端不可用 | 无后端回落，直接失败 | `src/sandbox/mxc-sandbox-utils.ts` |

**明确不做的事**：不做容器、不做审计系统、不做语言级 agent hook 集成、不做内容审计。策略上刻意停在 **0.0.x 预发布轨道**——14 个月发了 47 个 release，却从 v0.0.1 走到 v0.0.84 **从未发布 0.1.0**。按 SemVer，`0.0.x` 不承载任何兼容性保证，但项目里 v0.0.83 → v0.0.84 却包含破坏性配置语义变更。作者的取舍很明白：**把演进成本留给自己，换取不被稳定版承诺绑架的 freedom**。

### 战略图景

基础设施，不是核心产品。证据：无托管服务、无遥测、Apache-2.0、唯一的商业化插槽是一个可选 peerDependency `@microsoft/mxc-sdk`（微软的沙箱 SDK）。

对 Anthropic 而言，srt 的价值在于**把内部基础设施变成生态标准**：让所有做 agent 工具的人用同一套边界语义，Claude Code 的安全模型就成了事实标准。Claude Code 云端用的是 gVisor 而不是 srt，说明 Anthropic 并不强推单一方案，而是按场景分工：本地低延迟高频用 srt，云端跑不受信任代码用 gVisor。

## 核心价值提炼

### 创新之处

按新颖度 × 实用性排序：

1. **假凭据 + 代理侧 AWS SigV4 重签**（新颖度 5/5，实用性 4/5，可迁移性 5/5）
   沙箱内不注入真凭据，而是注入一个**长度对齐真值的哨兵值** `fake_value_<uuid4>`（长度必须对齐，否则代理会改 chunked 编码，Content-Length 对不上）。每个哨兵**按名字**注册而非按值注册，且每个哨兵有独立的 `injectHosts`——防止「凭据 A 经 B 的 host 洗出去」。代理侧识别出 SigV4 后，用真凭据重签请求转发给真实 AWS。SigV4 分四种形态，只有 header 形态可重签，streaming / presigned / sigv4a **明确拒绝**。schema 层强制「masked 必须有 TLS 终止」——没有终止点就没法重签，配置直接被拒。
2. **语义级 schema 交叉校验**（4/5，5/5，5/5）
   用 zod 的 `superRefine` 做**配置逻辑矛盾**的加载期拒绝：injectHosts 必须被 allowedDomains 覆盖、mask 指向目录直接拒绝、maskClaims 无 decode 能力则拒绝、glob 语法不合法直接拒绝。这类校验的价值在于——**策略写错时在加载那一刻就炸，而不是在生产环境静默少一条规则**。对「拒绝静默降级」这条哲学来说，这是最直接的落地形式。
3. **Windows 纯规划 / 纯执行分离 + disk-is-truth 不变式**（4/5，5/5，4/5）
   `vendor/srt-win-src/src/profile_plan.rs` 是**纯函数、零 Windows API 调用**，把「什么可读、什么永不可读」与「怎么落到 NTFS」彻底分开，于是整个策略规划层可以在非 Windows CI 上单测。配套的 `state_db.rs` 维持一条 **disk-is-truth 不变式**：行是引用计数边 + file_id，**从不断言磁盘状态**，所有变更走 `recompose_at` 收敛到 live 行集合——崩溃中毒只会退化成「多一条可手删的 ACE」，**绝不会是攻击者选定的权限**。写入顺序是 record-first（先 upsert 行再 `SetNamedSecurityInfoW`），每路径独立提交，Y 失败不回滚 X。
4. **跨进程策略注入 `--control-fd`**（4/5，4/5，4/5）
   通过 fd 把新策略注入运行中的沙箱。关键设计：**每行是一份完整配置而不是补丁**，沙箱内拿不到这个 fd，所以沙箱内的进程无法给自己加规则。
5. **结构化 + 深度消毒的违规通道**（4/5，4/5，5/5）
   三处生产者（Seatbelt 日志 / seccomp observer / 代理拒绝）统一 funnel 到 violation store，在**一处**做深度消毒：折叠 C0/DEL/C1 控制符、bidi 控制符（embedding/override/isolate/U+061C）、零宽字符与 Tags 块，**删掉 `<>` 防 envelope 注入**，按代理对边界切到 500 UTF-16 单位。消毒函数的注释诚实承认「这不是 Unicode 能做的完整清单」。违规以结构化 `<sandbox_violations>` 输出，让 agent 能自我纠正——**这是沙箱第一次有了「回话」能力**。
6. **DNS rebinding 防护 + 解析一次直连该地址**（3/5，5/5，4/5）
   域名解析一次后直接连那个 IP，并内置 8 个云厂商 metadata 端点（169.254.169.254 等）的拒绝列表，堵住 SSRF 打云元数据的路。
7. **路径拼写三层归一化**（4/5，4/5，4/5）
   区分「你叫它什么」「它是什么名字」「它真实在哪」三层——分别对应路径别名、大小写/Unicode 归一、以及真实路径解析。这解决了跨平台路径匹配的经典难题。
8. **不可枚举目录整体 deny**（4/5，4/5，3/5）
   宁可多 deny 也不漏：无法枚举的目录一律整体拒绝，而不是猜。
9. **工具自曝自身攻击面**（4/5，3/5，4/5）
   `src/sandbox/own-files.ts` 主动声明自己的文件可能被沙箱篡改，而不是假装自己可信。
10. **首字节无歧义判别的协议多路复用**（3/5，4/5，4/5）
    单端口同时跑 HTTP / SOCKS5 / h2 / TLS 终止，用**首字节**做无歧义判别（省掉每个协议一个端口的运维负担）。

### 可复用的模式与技巧

| 模式 | 简述 | 适用场景 |
|------|------|----------|
| **Schema 语义交叉校验** | 用 `superRefine` 在配置加载期拒绝逻辑矛盾 | 任何「策略即配置」的系统 |
| **纯规划 / 纯执行分离** | 策略计算层零平台 API 调用，可跨平台单测 | 多后端适配层（数据库驱动、多云 SDK） |
| **disk-is-truth 不变式** | 从不断言磁盘状态，变更收敛到 live 集合，崩溃只降级不留权限洞 | 任何需要崩溃安全的权限/配置系统 |
| **record-first 两阶段提交** | 先落元数据再改真实资源，每资源独立提交 | 文件写入、ACL 变更、注册表操作 |
| **单一消毒点** | 所有不可信文本汇聚到一处做折叠/截断/删字符 | 日志、错误通道、LLM 上下文注入面 |
| **失败即拒绝的扩展点契约** | 策略回调异常 = 拒绝，不是 = 放行 | 插件系统、hook 机制、策略引擎 |
| **完整配置而非补丁** | 跨进程注入的每行是完整配置 | 热更新协议、配置下发 |
| **编译期固化 + 架构断言** | 过滤器编译进二进制 + `#error` 防跨架构误用 | 需要「策略可 diff 可审计」的安全组件 |
| **工具自曝攻击面** | 主动声明自己可能被篡改的文件 | 安全工具、信任边界敏感组件 |
| **解析一次直连该地址** | 解析后固定 IP，防 DNS rebinding | 所有出网代理 |
| **正交限制结构** | deny-then-allow 与 allow-only 两套独立结构，而非一套加标志位 | 权限/规则引擎 |

### 关键设计决策

**决策 1：一个语义，三套完全不同的 OS 原语**
- **问题**：SBPL 是声明式规则语言、bwrap 是挂载点列表、NTFS ACE 是继承式条目，三者表达能力交集极小。
- **方案**：两层中介。`src/sandbox/sandbox-schemas.ts` 定义三种正交结构（deny-then-allow / allow-only / allow-only），下层再各自落到平台实现。**读和写的优先级在三平台上故意相反**（POSIX ACL 与 NTFS 的继承语义天然相反，硬要统一就会失真）。
- **Trade-off**：三平台语义**近似而非相同**——Linux 的 bwrap 不会 glob（故有 `literal*` 双轨 + `unlistableDenyDirs` 兜底）；**凭据 mask 在 Windows 上退化为 deny**（ACL 无法重定向读，Linux 上「替换成假值」在 Windows 上变成「读不到」）；文件隔离与网络隔离**不可拆分**（issue #253 暴露了这一点——这是实现耦合，不是安全必需）。
- **可迁移性**：高。任何「一份语义 → N 个表达力不同的后端」的系统都能套这个两层中介结构。

**决策 2：seccomp 过滤器编译期烘焙**
- **问题**：libseccomp 的运行时 API 需要 libseccomp 动态库，部署环境不一定有。
- **方案**：用 libseccomp 生成器按**构建机架构**产出 BPF 字节数组 → 写成 C 头 → 静态编译 `apply-seccomp` → strip。过滤器因此成为**构建期常量**，可审计可 diff，运行时零依赖。附加巧思：生成器能按 syscall 号硬塞 libseccomp 命名不了的调用，所以必须**按架构分别生成**，并用 `#error` 防止跨架构误用。
- **Trade-off**：过滤器不能按配置动态调整；构建矩阵复杂度上升（每个架构一套产物）。
- **可迁移性**：中高。同样的思路可用于其他「策略必须是可审计常量」的场景。

**决策 3：嵌套 namespace 双保险防逃逸**
两层嵌套的 user + PID + mount namespace，使 `/proc` 里只有自己的进程树；两半都在**首次 fork 之前**设 `PR_SET_DUMPABLE=0`，即使宿主机 `ptrace_scope=0` 也无法 ptrace。防嵌套逃逸是**双保险**：seccomp filter 拦系统调用，同时 `user.max_user_namespaces=0` 掐掉新建 namespace 的能力。

**决策 4：代理不持有任何策略**
`srt proxy` 把 egress 策略决策**完全外移**给外部 decider，协议是长度前缀 JSON frame。这是本项目最接近产品的形态——策略不在沙箱侧，就不会被沙箱侧的妥协影响。断协议的条件明确列了 7 条。

**决策 5：Windows 从多模式收敛为 sandbox-user 唯一模式**（2026-06 的 211 commit 重写）
- **问题**：多模式（多用户 / 多会话 / 虚拟账号）带来的状态空间爆炸，测试覆盖追不上。
- **方案**：只保留独立本地账号 SID 一条路径。三道防线：①独立本地账号 SID——**结构性关闭 surrogate-spawn 逃逸**（这是 Windows 上最阴的一类逃逸）；②WFP egress fence 用 `ALE_USER_ID` + AccessCheck 匹配**用户 SID**，任何 spawn 机制都绕不过；③restricted token 的 restricting-SID 列表含沙箱账号 + Everyone + RESTRICTED + 每个 allowWrite root 的唯一标识。
- **Trade-off**：用复杂度换正确性。诚实局限也写在了代码里：匿名 token 不 fence、deny-only SID 不 fence、系统服务承载的流量不匹配、DNS 不 fence。**最刺眼的一条**：Schannel 客户端全挂——`curl.exe` / `Invoke-WebRequest` / .NET HttpClient / `winget` / schannel-git 全部无法完成 HTTPS 握手。
- **可迁移性**：中。Windows 特有的 SID/WFP 知识不可迁移，但「多模式砍成单模式 + 结构性消除逃逸面」这个思路通用。

**决策 6：Rust 做「必须在内核态做对」的事，TS 做策略与编排**
- **方案**：`vendor/srt-win-src/` 里 Rust 负责 ACL（3,042 行）、profile（5,930）、profile_plan（4,604）、state_db（2,797）、WFP（1,224）；TypeScript 负责策略语义、CLI、代理编排。
- **Trade-off**：双语言 + Rust toolchain 固定 1.98.1 + 跨目标编译时 clippy 需要 stub CC/AR。
- **可迁移性**：中。**Rust 代码量（26,948）比自有 TS 实现（22,148）还多 22%**——Windows 原生后端才是最大的实现部分，只是不在 npm 主逻辑里。

**决策 7：性能代价的归因**（115–155ms 的包裹开销）
代码里没有专门文档，但可以逐项归因：Linux 的 `denyRead` glob 必须在**包裹时同步遍历文件系统**展开成具体挂载点（超过 256 个会 warn，「每个都是独立的 bwrap mount」）；ripgrep 扫危险文件（默认深度 3）；**一个 git 仓库要 4 个挂载，730 个仓库就会打满 bwrap 的 9000 个参数上限**；超长 profile 走 `O_TMPFILE` 无名文件 + `--args 9`（设计意图很明确：「profile 从来不具名，所以没有任何东西能把它换掉」）；`apply-seccomp` 每次多一次 fork + namespace 建立。
作者的态度很清楚：**牺牲性能换精确性**——glob 不截断、deny 不近似。优化空间明显（glob 展开没有跨 wrap 缓存），但作者选择不做。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | sandbox-runtime | nono | NVIDIA OpenShell | gVisor / Firecracker / E2B |
|------|----------------|------|------------------|----------------------------|
| 隔离机制 | OS 原语进程级（Seatbelt / bwrap+seccomp / Job Object） | 进程级 + 审计链 | 进程级 + 形式化验证 | 用户态内核 / 硬件虚拟化 |
| 启动开销 | 115–155ms（实测） | 低 | 低 | 中–高（microVM 数百 ms–秒） |
| 域名级 allowlist | **唯一自带** | 无对位 | 部分 | 无对位 |
| 策略可写性 | 高（三种形态：CLI / TS 库 / 独立代理） | 中 | 低（Z3 表达力受限） | 极低（配置的是镜像不是策略） |
| 审计证据能力 | **弱**（只记违规不记成功操作；store 是 100 条内存环形缓冲） | **强**（tamper-evident 审计链，记成功+失败） | 中 | 强（宿主侧全量可见） |
| 跨平台 | macOS / Linux / Windows（Windows 最不成熟） | Linux 为主 | Linux 为主 | Linux 为主 |
| 形态 | 本地进程 | 本地进程 | 企业控制面 + 多租户 | 远端 microVM |
| Stars | 8,394 | 5,598 | 22,740 | 20,402 / 38,701 / 15,363 |

> bubblewrap（10,082 star）是 srt 的 Linux **底层引擎**而非竞品；Claude Code 云端用的是 gVisor，属于有意分工。

### 差异化护城河

- **技术护城河：中等偏强**。跨三套 OS 原语的统一抽象 + 凭据脱敏重签 + 极深的边界正确性处理，908 次提交 / 9 万行自有料沉淀，抄不动。
- **信任护城河：强**。这是 Claude Code 实际在用的安全基线，博客作者就是仓库主力提交者。竞品可以用工程追上功能，但追不上「我用的就是 Claude Code 用的那个」这个信号。
- **生态护城河：弱**。无插件生态、topics 为空（agent-sandbox 议题下几乎不可发现）、无 SECURITY.md、无 CONTRIBUTING.md、227 个开放 PR 积压对 47 个 release。

### 竞争风险

1. **nono 补齐审计后占住真空位**——最可能的替代路径。srt 的真空位是「好写 + 能出证据」，nono 已经占住后一半；nono 是 Rust 单语言、有防篡改审计链、单一策略模型，srt 的 Windows/凭据/proxy 三个差异化能力在合规场景里反而是复杂度和不成熟度的来源。
2. **Anthropic 自己转向 gVisor**——云端已经在用 gVisor。若 Anthropic 判断 srt 的进程级隔离强度不够，把 srt 降格为参考实现，生态会瞬间收缩。
3. **微软原生化 Windows 沙箱**——Windows 后端是全项目最重、最不成熟的部分（32.8k 行 Rust 换来一长串「不要依赖它」的警告）。
4. **上游投入放缓**——2026-11/12 连续两月 <15 commits，配合 227 个 PR 积压，是外部采用者会注意到的双重负面信号。

### 生态定位

agent 安全栈里的**进程边界层**——位于 LLM 决策与 OS 之间。它不是 agent 框架、不做审计平台、不做容器运行时，是一块「中间件地基」。最有潜力的第二形态是 `srt proxy` + 外部 decider（egress 策略决策完全外移，最接近产品），但其成熟度明显低于本地沙箱（协议文档只有 367 行）。

## 套利机会分析

- **信息差**：**不是「被低估的潜力股」，而是「高热度 + 高期望 + 高风险」**。8.4K star 配 30 watcher（0.36%）说明关注是围观型；fork/star 比 9% 说明真实工程采用在发生；227 个 PR vs 47 个 release 说明合入吞吐跟不上外部贡献热情。真正的信息差在**成熟度**——0.0.x 版本号、无 SECURITY.md/CONTRIBUTING.md、zod 高危 CVE 挂着未修（issue #778），这些信号说明它「能用」但不是「可放心依赖的稳定件」。
- **技术借鉴**：**如果只借一件事，借「拒绝静默降级」作为可执行不变式**（25+ 处可查的落点），或者借 schema 语义交叉校验。其次是纯规划/纯执行分离与 disk-is-truth 不变式——这两个与安全无关，任何多后端适配系统都能用。
- **生态位**：填补的是「容器太重、microVM 太慢、纯弹窗太软」之间的缝隙。Agent 安全栈里这一层此前是空的。
- **趋势判断**：符合技术趋势——agent 从对话转向自主执行，进程边界从「加分项」变成「必答题」。srt 有明显后发优势（继承了 Claude Code 的生产验证），但没有生态先发优势（topics 空、无插件生态、社区规范缺失）。**竞争位置更接近「先占住了格子，但没占住社区」**。

## 风险与不足

诚实列出（含外部独立视角）：

1. **作用域只覆盖部分工具链**。外部批评指出沙箱只覆盖 Bash / PowerShell / Monitor，**Read / Edit / Write / MCP 全在沙箱外**；域名判定不解密 TLS，域名前置可绕。对「让 agent 读写文件」这个核心场景，文件边界并不覆盖 agent 的编辑工具。
2. **是限制器，不是审计器**。issue #783 直指这一点：只记违规、不记成功操作，violation store 是 100 条内存环形缓冲，没有证据链。合规场景下这是硬伤——而这正是 nono 的主场。
3. **策略表达不直观**。issue #160 显示多人实测：单条 Seatbelt 规则堵不住「读他人进程 env/args」，必须同时显式 `deny process-info* (target others)`。OS 级沙箱对内核进程元数据接口存在结构性盲区。
4. **双隔离不可拆是实现耦合**（issue #253）。用户想要「只要文件沙箱不要网络隔离」需要走特殊路径，而这条路径的存在本身说明抽象层被三套 OS 原语的表达力锁死了。
5. **凭据 mask 在 Windows 上静默语义降级**。Linux 上「替换成假值」在 Windows 上变成「读不到」——schema 层没有像 `default: "allow"` 只支持 macOS 那样明确拒绝或警告。这是本项目最实质的一致性缺陷。
6. **性能悬崖是静默的**。Linux denyRead glob 的性能代价只在 `SRT_DEBUG` 下可见，没有耗时估算，用户无法预判「730 个仓库会打满 bwrap 的 9000 参数上限」这类崩溃。
7. **工程治理缺口**。无 CHANGELOG、无 SECURITY.md（对安全工具而言这是实质缺陷，private vulnerability reporting 依赖它）、无 CONTRIBUTING.md（与 README 的「欢迎贡献」表态不一致）、无 Issue/PR 模板、topics 为空。
8. **README 已 174KB 且继续膨胀**，兼做用户指南、安全模型、参考手册三种职责；而 `.github/workflows/release.yml` 单文件 119KB、`integration-tests.yml` 44KB。
9. **上游节奏放缓**。2026-11/12 连续两月 <15 commits + 227 个 PR 积压，是外部采用者会注意到的双重负面信号。

## 行动建议

- **如果你要用它**：
  - **macOS / Linux 本地场景**：值得用，它守的就是「启动最快、策略最好写」这一格，且是唯一自带域名级 allowlist 的。核心用法是给 agent 的 shell 工具加边界，两层边界（文件 + 网络）必须同时开。
  - **Windows 场景**：谨慎。Rust 后端虽然代码量最大，但 Schannel 客户端全挂、匿名 token 不 fence、DNS 不 fence 都是已知缺口，且作者自己标注 alpha。建议只在明确知道自己在做什么时用。
  - **合规 / 审计场景**：**不要选它**。只记违规不记成功操作 + 100 条内存缓冲 + 无 SECURITY.md，等于没有证据链。要证据链去看 nono，要企业控制面去看 OpenShell，要不可抵赖的隔离强度去看 gVisor / Firecracker。
  - **要跑不受信任的第三方代码 / 长生命周期服务**：不要选它。进程级隔离的强度量级低于硬件隔离；srt 适合「本地发起、参数由 LLM 决定的高频短命命令」，不适合「跑别人写的服务」。
  - **srt 可以作 microVM 内的第一道纵深防御，反之不成立**。
- **如果你要学它**：
  - `src/sandbox/sandbox-schemas.ts` — 语义级 schema 交叉校验（`superRefine` 那一套），**最值得抄的通用模式**
  - `src/cli.ts:40-62` — 「拒绝静默降级」的完整表述与实现
  - `src/sandbox/sandbox-violation-store.ts:114-160` — 单一消毒点（控制符 / bidi / 零宽 / Tags / `<>` 剥离 + 500 单位截断）
  - `vendor/srt-win-src/src/profile_plan.rs` — 纯函数规划层，零 Windows 调用
  - `vendor/srt-win-src/src/state_db.rs` — disk-is-truth 不变式与 `recompose_at`
  - `src/sandbox/aws-sigv4.ts` + `src/sandbox/credential-mask-files.ts` — 假凭据 + 代理侧重签
  - `src/sandbox/sandbox-utils.ts` — 三平台抽象的公共外壳
  - `docs/srt-proxy.md` — 长度前缀 JSON frame 协议，外部 decider 的接入方式
- **如果你要 fork 它**：
  - 补 **审计链**（现在只记违规不记成功操作）——这是最大的功能缺口，也是 nono 已经占住的位
  - 补 **CHANGELOG / SECURITY.md / CONTRIBUTING.md / Issue 模板 / topics**——投入极低，回报极高，目前 227 个 PR 积压和「不可发现」都是这五条的代价
  - 修 **Windows 凭据 mask 的静默降级**——在 schema 层明确拒绝 Windows 上的 mask 配置，而不是悄悄降级
  - 给 **Linux denyRead glob 展开加缓存 + 耗时预估**——730 仓库打满 bwrap 参数上限是个真实的生产事故形态
  - 拆分 **174KB README** 与两个超长 workflow 文件，把知识搬到 `docs/`
  - **收敛 `windows-sandbox-utils.ts`（175KB）与 `sandbox-manager.ts`（160KB）**——单文件过大的可维护性隐患

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | https://deepwiki.com/anthropics/sandbox-runtime |
| Zread.ai | https://zread.ai/anthropics/sandbox-runtime |
| 关联论文 | 无（相关但非本项目：Crab、SideKernel、Agent Approval Laundering） |
| 在线 Demo | 无官方 playground（`srt "curl example.com"` 即最小 demo） |
| 官方博客 | [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing)（作者即仓库主力提交者，84% 这个数字出自此文） |
| 外部深度分析 | [源码级 teardown](https://ai.satyajit.si/articles/sandbox-runtime) · [沙箱作用域批评](https://ambientauthority.com/agent-security/claude-code-sandbox-scope) |

---

### 数据来源与口径说明

- Star / Fork / 语言分布 / 提交节奏 / 代码行数由 `gh api` + `tokei` 直接采集（采集于 2026-12-25），tokei 统计已剔除 `node_modules`；`vendor/` 单独统计以免污染项目自有规模。
- 代码规模口径：**自有实现 22,148 行 TS**（`src/`，注释 10,258 行，注释率 46%）/ **自有测试 66,490 行**（`test/`）/ **vendor 原生组件 33,152 行**（Rust 26,948 + PowerShell 4,597 + Java 354 + TS 198 + TOML 56）。测试是实现的 3.0 倍。
- 「84% 减少权限提示」出自 Anthropic 官方博客，**属厂商自报的内部测量，未被独立复现**；同一篇文章给出的对照数据是「用户批准 97% 的权限提示」「1,053 名测试者只以 13.6% 的概率发现一条刻意构造的危险命令」。
- 仓库已由 `anthropic-experimental` 组织转入 `anthropics`，旧地址 301 跳转至新地址。
