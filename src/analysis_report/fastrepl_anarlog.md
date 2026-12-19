# GitHub 推荐：4.4 秒到 248 毫秒：本地会议记录器的 GPUI 重写实录

> GitHub: https://github.com/fastrepl/anarlog

## 一句话总结

一个用 Rust 原生 GUI（GPUI）彻底重写、开源且自带企业版的本地优先 AI 会议记录器——它不派 bot 进会、数据全在本地 SQLite、转写与 LLM 完全解耦，并给 agent 提供只读 + 提案制的本地 MCP 入口。

## 值得关注的理由

1. **一份罕见地诚实的「WebView 壳 → 原生 Rust UI」重写实录**：Tauri 1.4.x 在 5,000 条笔记下冷启动 4,404.8 ms、空闲内存 985.1 MiB；换 GPUI 后是 248.7 ms / 52.2 MiB，搜索在 Windows 上提速 47.6×。更值得抄的是方法论——基准跑在全新 VM 上，官方博客明确披露自家方案的失败面（headless Linux 用 Mesa lavapipe 软件光栅时，连续 resize 的 CPU 反而上升 48.1%），并记录了测试夹具抓出的 GPUI 滚轮卡顿和 Tauri 退出时保存竞态。这种「报喜也报丧」的工程披露在开源项目里极少见。
2. **「本地优先 + AI 可编程」这条路径上少数跑到商业化的样本，而且开源层与商业层的隔离做得比大多数 open-core 项目干净**：MIT 社区层包含完整的 CLI + MCP + 本地 API（不设付费墙），商业能力放在独立的 `enterprise/` Cargo workspace 里，由 CI 脚本强制「MIT 层不得反向依赖 enterprise 层」——任何一条反向引用都会让 PR 失败。这是一个可以直接抄的混合许可 monorepo 方案。
3. **它对「怎么把 AI 接进用户私人文档」给出了一个比业界主流更安全的答案**：agent 拿不到写权限，只能提交带 diff 的 proposal，用户在桌面端审核后 apply；agent 可以查询和撤回，但 MCP instructions 明确禁止它声称提案已被应用。这套「提案—审批」模型比「给 agent 完整写权限 + 靠 undo 兜底」安全得多，也比「只读」有用得多。

## 项目展示

![Anarlog 2.0 demo](https://raw.githubusercontent.com/fastrepl/anarlog/main/assets/readme/anarlog-2.0-demo.gif)

*官方 2.0 Demo GIF：首页日程、实时会议转写、笔记摘要与转写、AI 设置中 Whisper 转写与 Ollama 模型全部在本机完成*

![Hero meeting participants](https://anarlog.so/_vercel/image?url=%2Fimages%2Fhero-meeting-participants.webp&w=640&q=75)

*官网 Hero 图*

![anarlog icon](https://raw.githubusercontent.com/fastrepl/anarlog/main/apps/desktop-gpui/packaging/icons/stable/128x128@2x.png)

*应用图标（GPUI 打包目录）*

> 官方没有提供架构图或数据流图，一张 Demo GIF 承担了全部「看懂它怎么工作」的功能——这是该项目素材侧的明显短板，配图需自行补一张架构示意。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/fastrepl/anarlog |
| Star / Fork | 10,859 / 893（Watch 36，Open Issue 25） |
| 代码行数 | 1,449,347（Rust 53.0%、JSON 26.4%、TypeScript 6.2%、SQL 5.8%）；**扣除内置数据集后手写约 110 万行，其中 Rust 约 81.5 万行** |
| 项目年龄 | 24.3 个月（2024-12-09 首次提交，2026-12-19 仍在提交） |
| 开发阶段 | 密集开发（近 30 天 760 commit / 近 90 天 1,247 commit，总计 10,761 commit） |
| 贡献模式 | 公司团队主导（YC S25 两人工作室 Fastrepl）+ 社区；68 位贡献者，按邮箱去重后真实人类约 20+，主作者占 35.3%，AI bot 占 9.3% |
| 热度定位 | 大众热门，细分赛道头部（本地优先 AI 会议记录分类第一梯队） |
| 质量评级 | 代码**优秀** 文档**优秀** 测试**优秀**（4,955 个 Rust 测试函数、38 个 CI workflow） |
| 许可证 | MIT（社区层）+ 路径化商业许可（`enterprise/` 目录，源码可见但**不是**开源） |
| 产品线 | `web_v*` / `desktop_v*` / `api_v*` / `cli_v*` / `ai_v*` / `stripe_v*` / `app_v*` 共 7 条独立版本轨，994 个 tag、364 个 Release |

> ⚠️ 一个容易踩的坑：该仓库历史上名为 **Hyprnote**，中间短暂改名 **char**，现名 anarlog。`gh api repos/fastrepl/hyprnote` 会重定向到同一仓库（star 数完全一致），确认是改名而非 fork。选题脚本若用旧名去重会重复生成报告。

## 作者视角：为什么存在这个项目

### 创始人/作者背景

Fastrepl 是一个 Organization 类型的账号，不是个人。自述「位于首尔与旧金山之间的小型软件工作室」，YC S25 出身的两人团队（Yujong Lee、John Jeong 为主要作者）。

这个团队的公开技术史高度一致，且每一条都直接解释了后来的设计选择：

- **维护 Zed fork** → 2.0 有能力把桌面端从 Tauri/WebView 换成 GPUI 原生渲染
- **维护 whisper.rs / whisper.cpp fork** → 「本地跑 Whisper」对他们是既有能力而非新课题
- **Apple 平台工程**（osx-sign、unsigned-char）→ 「不派 bot 进会」靠直接采系统音频实现，而这对熟悉 ScreenCaptureKit / AVFoundation 的团队是顺手的事
- **移动端 Swift**（openbird）→ 后续做 iOS/Android 与 watchOS 伴侣

**这不是一个「看到会议记录赛道热就来做」的团队，他们本来就在做本地优先的桌面原生应用和本地推理。**

### 问题判断

作者的判断有三条，指向的都是别人不太在意的地方：

1. **Bot 参会模式有结构性缺陷。** Otter Notetaker 作为「可见访客」进会，在很多企业要走知情同意流程；在亚太/欧洲合规语境下，「参会者列表里多了一个 bot」本身就是需要额外审批的事实。anarlog 的解法是直接采设备音频——参会者列表里根本没有它。
2. **闭源不可审计。** Granola / Otter 的数据流是黑盒。anarlog 明确说「不声称 SOC 2 / ISO 27001 / HIPAA」，但用 MIT 源码 + 逐行标注的「What runs where」表来替代第三方审计。
3. **Agent 生态有缺口。** 会议记录是 agent 最有价值的私有语料之一，但主流 SaaS 都不给本地可编程访问。anarlog 把本地 SQLite 直接暴露成 MCP server + CLI，且不开端口。

**时机为什么是现在**：2026 年恰好同时打开三扇门——Apple Silicon 让端侧 Whisper/Parakeet-large-v3 达到可用实时性；Rust GUI 生态成熟到 GPUI 能替代 Electron/Tauri 做重交互应用；GDPR / CLOUD Act / HIPAA 的企业合规压力到达临界点，用户开始主动寻找可审计的本地方案。

值得注意的是因果顺序：**GPUI 的存在是 2.0 重写的前置条件，不是重写的原因**。他们先有性能问题，GPUI 恰好是当时的解。

### 解法哲学

**「用户能动性优先」（user agency first）**，具体化为四条不妥协：

**一、转写与 LLM 彻底解耦。** 这是全局最核心的设计判断，代码里体现为 `ProviderKind { Stt, Llm }` 两个枚举值——二者在设置、凭据、模型目录、失败提示上完全独立。你可以「本地 Whisper 转写 + Claude 写摘要」，也可以「Sonnet 转写 + Ollama 写摘要」。这在竞品里几乎没有对等物：Granola 的转写和 AI 绑死在同一个云服务里。

**二、本地优先，云可选，且默认不暗示。** CloudSync 对 Pro 用户默认开启但有明确开关，云 AI 是「Anarlog Cloud (US)」这一条可选项而非默认路径。

**三、不做的事被明确列出。** 不做 bot 参会（Otter 的强项）、不做托管工作区（Granola 的强项）、不做 SOC 2 / ISO 27001 / HIPAA 认证、不做闭源。README 直接写「他们在这些地方比我们强」——这种自曝短板式的竞争叙事在开源项目里少见，可信度加分。

**四、性能优先于易用性。** 宁可牺牲易用性（自建 MLX shader 编译链、要求 Xcode 完整安装而非 Command Line Tools、headless Linux 上软件光栅反而更慢也要如实写出来）也不牺牲资源占用。2.0 砍掉 Tauri/WebView 是这份技术洁癖的集中体现。

### 战略意图

**这是 Fastrepl 的核心产品，但团队注意力已经转移。**

- 一年三次改名（Hyprnote → char → anarlog）说明定位仍在收敛
- 仓库里仍留有 `hyprnote.dev` 路径痕迹（`com.hyprnote.dev/app.db`）、`GgufLlmModel::AnarlogLLM` 的 serde 别名 `"HyprLLM"`，以及发布脚本里「leaving `fastrepl/hyprnote2` untouched as the 1.4.36 bridge release」——**1.4.36 作为旧名仓库的桥接版本继续维护**，作者自己在为迁移期做双轨维护
- 外部评测（zendot.org、nextbigwhat.com）一致指出重心已转向 `char`

**商业化路径是 open-core，但不是「社区版阉割」。** `LICENSING.md` 里有一句关键的话：

> Public availability of enterprise source does not place it under MIT or make it open source.

也就是说 **enterprise/ 源码可见 ≠ 开源**。MIT 社区层必须能独立 build 和 test 而不需要 enterprise/，共享契约（provider-neutral contracts、normalized events、behavior fixtures、ingestion interfaces）必须放在 MIT 层。

**一个容易被忽略的战略点**：企业层的三个 worker（`google-meet-worker` / `zoom-rtms-worker` / `meeting-sdk-bridge-worker`）就是「不派 bot」叙事的技术对偶。社区版靠 OS 音频捕获拿「设备音频」（只能拿到本机扬声器播出的声音），企业版靠平台官方 SDK 拿「每个参会者的独立音轨」（真正的说话人分离）。两者共用同一套 `crates/meeting-capture` 契约——这正是「共享契约必须在 MIT 层」的兑现。

企业层卖的本质是：**让 bot 进会，但部署在客户自己的基础设施上**。

## 核心价值提炼

### 创新之处

按新颖度 × 实用性排序：

#### 1. 用 SQLite 自己的 query planner 做「活查询」依赖分析（新颖度 5/5 · 实用性 5/5 · 可迁移性 5/5）

`crates/db-reactive` 是整个仓库技术含量最高的一块，也是最值得单独学的模式。

**问题**：桌面端是本地优先，UI 订阅了 SQL 查询（如「当前会话列表」），需要在数据变更时自动重算推送。但 SQL 的依赖关系只有运行时才知道——静态分析 SQL 里的表名不可靠（CTE、子查询、视图、虚拟表、shadow table 都会骗过正则）。

**方案**：
- `CatalogStore::analyze_query()` 读 `sqlite_master` + `PRAGMA table_list` 建立 schema catalog，**明确区分 table / view / virtual / shadow 四种 kind**（shadow 表是 FTS5 的 `xxx_content` / `xxx_data`）
- 对查询跑 `EXPLAIN QUERY PLAN`，从 `SCAN xxx` / `SEARCH xxx` 的 detail 里解析依赖表
- `build_alias_map()` 用 token 扫描识别 `FROM` / `JOIN` / `AS` / 隐式别名，并用一个 **stop-word 表**（`ON` / `WHERE` / `SET` / `INNER` / `LEFT`）排除把关键字误当别名
- `crates/db-change/src/notifier.rs` 在 sqlx 的 `after_connect` 里装 SQLite 的 **`set_update_hook`** 记录每次 Insert/Update/Delete，用 **`set_commit_hook`** 在事务提交时 flush 并分配全局单调递增的 `seq`，通过 `tokio::sync::broadcast` 广播 `TableChange{table, kind, seq}`；**`set_rollback_hook` 在回滚时 clear** ——保证只有 committed 变更才触发 UI 刷新
- `DependencyWatchIndex` 维护 forward（watch_id → targets）/ reverse（target → watch_ids）双向哈希表，表变更时 O(命中数) 找到受影响订阅
- `ReactiveLifecycle` 枚举（`Initializing` / `Active { ignore_through_seq }` / `Closing`）+ `ignore_through_seq` 处理「刚注册订阅时避免被自己触发的写入重复刷新」
- 解析失败的查询优雅降级为 `NonReactive`（一次性返回，不自动刷新）

**价值**：零额外 schema 污染——不用为每张表手动维护 trigger 来通知 UI。`ChangeTracker` 同时维护 `latest_by_table`，让「这张表最后变更是第几 seq」成为 O(1) 查询，为增量刷新提供依据。

**脆弱点**：依赖分析依赖 `EXPLAIN QUERY PLAN` 的 detail 字符串格式，这是 SQLite 的实现细节，不同版本可能有差异（代码里对 `SCAN` / `SEARCH` 前缀都做了兼容，但仍是脆点）。

#### 2. 「agent 只提案、不能直写」的编辑权限模型（新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5）

`crates/agent-access/src/proposals.rs`：agent 不能直接改笔记，只能 `propose_summary_edit` / `propose_memo_edit`，产生一条 `pending` 状态的 proposal（含 `base_updated_at`、`current_markdown`、`proposed_markdown`、`diff`）。用户在桌面端审核后 apply；agent 可以 `list_proposals` / `get_proposal` / `decline_proposal`。

MCP instructions 里明确写着：「the result stays pending until a human applies it in the desktop app. Never invent meeting titles, dates, or ids. Never access SQLite directly, or claim a proposal was applied.」

**提案是人机协作的最小安全单元**，比「给 agent 完整写权限 + 靠 undo 兜底」安全，也比「只读」有用。CLI 的 `Command::Proposals { Create | List | Show | Decline }` 与 MCP 共用同一个 `agent-access` crate，避免两套查询逻辑漂移。

#### 3. 域分离 + AAD 绑定的端到端加密同步（新颖度 4/5 · 实用性 4/5 · 可迁移性 3/5）

`crates/e2ee` 用 XChaCha20-Poly1305（24 字节随机 nonce），每个密钥用途一个独立域常量——`RECOVERY_KEY_ID_DOMAIN`、`WORKSPACE_KEY_SALT`、`FIELD_ID_DOMAIN`、`VALUE_TAG_DOMAIN`、`PAYLOAD_AAD_DOMAIN` / `PAYLOAD_AAD_V2_DOMAIN`、`DEVICE_ENROLLMENT_*_DOMAIN`（6 个）。所有 AAD 用**长度前缀拼接**（`part.len() as u64` + bytes）避免歧义注入。

两个细节值得注意：
- **先压缩后加密**（`COMPRESS_FIELD_MIN_BYTES = 256` 以下不压），避免加密后密文膨胀；解压有 `MAX_DECOMPRESSED_FIELD_BYTES = 16MB` 上限防解压炸弹
- **快照 AAD 绑定 `snapshot_sequence` + `key_id`**，阻止跨工作区/跨序列重放

另外 `crates/db-sync/src/witness.rs` 的 `E2eeWitnessClient` 引入一个只能看到密文、看不到内容的**见证服务**，让服务器能证明「这个变更被发布过」。取消语义用 `tokio::select! { biased; ... }` 实现——biased 保证取消分支优先，网络请求不会在取消后还跑一会儿。

#### 4. helper 子进程协议 + 版本协商做 OS 级音频采集（新颖度 4/5 · 实用性 4/5 · 可迁移性 3/5）

`crates/audio-actual/src/native_meeting/` 起一个独立 helper 进程（`anarlog-meeting-capture`），用 **line-delimited JSON over stdin/stdout** 通信（`PROTOCOL_VERSION = "1"`）。启动时先 `probe`（比对协议版本，不匹配明确报错「the meeting helper speaks protocol {other}」），再 `start`。

**四档超时**：`start` 30s / `control` 8s / `stop` 120s / `probe` 5s。stop 给 120s 是因为要等 helper 干净落盘暂存音频。

录音先写 staging 目录，成功后才 `release_staging()` 原子发布，崩溃可从 `StagedJournal` / `RecoveredTracks` 恢复——避免「录了但没保存」。

**把一整套分布式系统的复杂度搬进一个桌面应用**，但对任何需要从其他应用抢系统音频的软件都是可复制的骨架。

#### 5. AEC 参考信号自适应对齐（新颖度 3/5 · 实用性 4/5 · 可迁移性 3/5）

`EchoCanceller` 用自研 `crates/aec` 做声学回声消除，但真正的巧思是 `AecReferenceAligner`：**当检测到扬声器参考信号与麦克风的对齐关系发生变化（`alignment_changed`）时，重置 AEC 滤波器并清空线性回声增益估计**。这解决了播放设备切换、蓝牙耳机延迟漂移等真实场景下 AEC 滤波器失效的问题——这是一个「做过实时音频的人」才会写出的补丁。

#### 6. `CaptureInstant` 用整数帧号而非毫秒（新颖度 3/5 · 实用性 4/5 · 可迁移性 4/5）

`CaptureInstant(pub u64)` 内部是 48kHz 的帧计数，`from_millis` / `as_millis` 做转换。**用整数帧计数避免浮点毫秒在长时间录音中的累积误差**。配套的 `CaptureTimeline` 用 span 数组处理「音频流中途有缺口 / 中断重连」的时间映射，能检测 `Backwards`（音频倒退）和 `OutOfRange`。

#### 7. `CaptureAuthority` 作为多采集源的生命周期仲裁者（新颖度 3/5 · 实用性 4/5 · 可迁移性 3/5）

桌面 app、浏览器扩展、企业 SDK worker 可能同时想控制同一次录音。`CaptureAuthority` trait 提供 `is_current` / `confirmed_call` / `extension_handles_actions`，配合 `MeetingLifecycleEvent::Started { owner: LifecycleOwner }` 保证同一时刻只有一个 owner 能执行 pause/resume/stop。**多个采集源并存时，权威判定必须唯一**，否则用户点一次暂停可能暂停了错误的轨道。

#### 8. CSS 设计 token → Rust 主题的构建期代码生成（新颖度 3/5 · 实用性 4/5 · 可迁移性 4/5）

`build.rs` 解析 `packages/design-system/src/tokens.css` 的 CSS 自定义属性（HSL 三通道），转成 `gpui::hsla()` 字面量生成 `#[derive(Clone, Copy)] pub struct Theme`。**light 和 dark 两套 token 的 key 集合完全相等，否则编译失败**——设计 token 单一来源在 CSS，Rust 端零手写重复。

### 可复用的模式与技巧

1. **「换壳不换数据」的资产分层**：把长期演进的核心资产（数据库 schema）从会被替换的外壳（UI 框架）里彻底隔离。做法是 schema 权威唯一（`db-app`）+ 独立 workspace + 独立 lock 文件 + 独立发布节奏。— 适用场景：所有要重写 UI 层但已有大量存量数据的桌面/移动应用
2. **「用数据库自己的 planner 做活查询依赖分析」** — 适用场景：SQLite + 订阅式 UI 的桌面应用、Electron 应用
3. **「agent 只提案、人审批」的写权限模型** — 适用场景：任何把 LLM 接入用户私有文档的场景（笔记、邮件、CRM）
4. **「同一 vendor 的多能力域共享凭据但可独立降级」**：`ProviderKind` 参数化 secret 槽位，共享只在官方域时生效（`is_openrouter_url()` 要求 https + 无 user/pass + 无 port + host 为官方域），自建中转不会误共享 — 适用场景：多供应商 AI 接入层
5. **「append-only migration + `-- breaking` 兼容地板」**：已发布的 migration 永不修改；破坏性变更用文件头注释声明，老版本读到会拒绝打开数据库并提示升级。**Nightly 和 stable 共享一个数据库，所以 nightly 发出的 breaking migration 会把 stable 锁在门外，直到 stable 也发出去** — 适用场景：所有本地优先应用的双轨发布
6. **「域分离的密钥派生」**：每个用途一个独立域常量 + AAD 长度前缀拼接 + `Zeroize` / `Zeroizing` 全程清理密钥材料 — 适用场景：任何自建端到端加密
7. **「helper 子进程 + 版本协商 + 分级超时」**：把有特权的系统能力隔离到子进程 — 适用场景：需要调用系统级 API 的桌面应用
8. **「CI 强制单向依赖」的混合许可 monorepo**：独立 workspace + 路径化许可 + 脚本扫描所有 manifest 的依赖表（Rust 的 deps/dev-deps/build-deps/`[target.*]` + JS 的四种）检查反向引用 — 适用场景：所有 open-core 项目
9. **「显式状态对象」重构法**：把散落的全局 flag 收敛为单一枚举状态 + 显式迁移，配合穷举 match 查漏 — 适用场景：任何有 3 年以上演进史的代码库
10. **「构建期把设计 token 和文案编译成二进制」**：CSS 变量 → Rust 常量；`.po` → 自定义二进制（magic `ANLG` + version 1 + 共享 msgid 表）→ gzip → `include_bytes!`；运行时只维护一个 `AtomicUsize` locale index — 适用场景：多语言 + 多栈的桌面应用
11. **「本地 MCP over stdio，零端口」** — 适用场景：隐私敏感的本地数据集成
12. **「本地优先 + 可审计」的诚实文档化**：README 主动列出对手领先之处并声明自己**不**声称的认证；文档里的「What runs where」逐行标注每个环节的执行位置；官方博客主动披露自家方案的失败面 — 适用场景：所有做隐私声明的开源产品

### 关键设计决策

#### 决策 1：GPUI 单进程架构，UI 层与后端彻底分离成两套生命周期模型

- **问题**：Tauri 1.4.x 冷启动 4.4 秒、空闲内存 985 MiB（5,000 笔记），根因是每个窗口都带一个 WebView + JavaScriptCore 运行时
- **方案**：2.0 完全删除 Tauri 外壳（`chore: remove remaining Tauri desktop code and consolidate onto GPUI (#8335)`），`apps/desktop-gpui` 变成 **362 个 .rs / 414,375 行纯 Rust，0 行 TypeScript**。但关键取舍在于——**不是「Rust UI 直接调 Rust 数据层」，而是在一个进程里跑两套生命周期模型**：`apps/desktop-gpui/runtime/` 是一个独立的 `desktop_runtime` crate，用 `ractor` actor 系统（`ractor = "0.15.10"`）组织后端；GPUI 的 `ApplicationView` 只通过 `RuntimeHandle`（`submit` / `service` / `observe_document`）与之通信。数据层完全没动：同一个本地 SQLite，98 个 migration 一字未改
- **Trade-off**：赢——冷启动 17.7× 提速、空闲内存 19× 降低、笔记切换中位延迟 13×（911.1 → 70.1 ms）、签名 DMG 反而更小（203.9 → 170.2 MiB）；输——GPUI 生态远小于 Electron/React，团队必须自己写设计系统、i18n 二进制格式、图标导出脚本、可访问性层；headless Linux 软件光栅下 CPU 反升 48.1%
- **可迁移性**：**高**。「重交互本地应用从 WebView 迁到原生渲染」对任何「本地优先 + 大列表 + 需要秒开」的桌面软件都成立

#### 决策 2：142 个 crate 的极端细粒度拆分

- **问题**：超大 Rust 项目里，macOS-only 的 `native_meeting`、Linux-only 的 `notification-linux`、Windows-only 的 `plugins/windows` 会互相污染构建
- **方案**：`crates/audio` 只有 trait 定义，`crates/audio-actual` 才有 rodio/cpal/wasapi 依赖；根 workspace 统一用 `alng-*` 别名指向 `package = "xxx"`，规避 crate 名冲突。`crates/db-{app,core,change,execute,migrate,reactive,sync}` 七个 crate 覆盖一个 SQLite 数据库的全部关注点，每个 crate 单一职责且在各自的 `AGENTS.md` 里写死归属规则
- **Trade-off**：赢——编译期依赖隔离；输——`apps/desktop-gpui` 被根 workspace `exclude`（有独立 `Cargo.lock` 和 `rust-toolchain.toml`），这解耦了发布节奏（桌面端每周发几个版本，142 个共享 crate 的 API 变更不能每次触发全 workspace 验证），**代价是根 `cargo check` 覆盖不到桌面端**，AGENTS.md 明确警告这点
- **可迁移性**：中

#### 决策 3：CLI + MCP 二合一，读同一份 SQLite，开不开端口由 transport 决定

- **问题**：用户想让 agent 读自己的会议记录，可能路径有三条——写 SDK、起 HTTP API、给 agent 一个能读本地 DB 的工具，每条都有代价
- **方案**：`apps/cli` 一个二进制同时是 CLI 和 MCP server（`anarlog mcp`）。本地 MCP 走 **stdio，不开端口**（用 `rmcp` Rust SDK v3.2），server 直接读桌面端留下的本地 SQLite——README 强调「The local server opens no port and sends no meeting data to Anarlog's servers」。托管 MCP 走 Streamable HTTP + OAuth，并**硬编码 host 白名单**（`localhost`、`127.0.0.1`、`::1`、`api.anarlog.so`、两个 fly.dev 域名）防 DNS rebinding。MCP server 可按会议 scope 收窄（`AnarlogMcpServer::scoped(db, meeting_id)` 只暴露 5 个工具，`check_meeting()` 拒绝访问 scope 外的 meeting_id）
- **Trade-off**：赢——零端口是强隐私卖点且真的没有网络代码路径；MCP tool 的 `annotations(read_only_hint, destructive_hint, idempotent_hint, open_world_hint)` 标注属性，tool 描述本身就是 prompt engineering（`DEFAULT_INSTRUCTIONS` 是一份完整操作手册）；输——MCP 是新协议，`rmcp` v3.2 还在演进；本地 MCP 依赖桌面端至少启动过一次来创建数据库；CLI 二进制不在 Mac App Store 版里
- **可迁移性**：**高**。「本地 MCP over stdio + 只读工具 + 写操作走提案待审」可直接搬到任何「把本地私有数据接给 agent」的桌面应用

#### 决策 4：`ProviderKind` 双枚举 + 四个 resolver 闭包，而非一个大 trait

- **问题**：provider 数量爆炸（4 种 wire protocol × 本地/云 × STT/LLM），用大 trait 会导致 trait 层级膨胀
- **方案**：四个独立的 `Arc<dyn Fn>` resolver 类型——`CloudResolver` / `LocalResolver` / `OnDeviceResolver` / `SecretResolver`。注意 `SecretResolver` 的签名带 `ProviderKind`：**同一 provider（openrouter）的 LLM key 和 STT key 是两个独立的 secret 槽位**。协议适配在传输层：`meeting/provider.rs` 定义 `Protocol { OpenAi, Responses, Anthropic, Google }`，统一的 `ChatCompletionRequest`（OpenAI 形状 + `#[serde(flatten)] extra` 兜底未知字段）转各家格式
- **失败也是一等公民**：`Setup` 枚举（`Provider` / `SignIn` / `Plan` / `ApiKey` / `Model`）表示「还没配置好」的 5 种原因，各有专门的 UI 引导文案
- **重试策略有细节**：`retry_delay()` 尊重 `retry-after-ms` / `retry-after`（秒或 HTTP-date），但超过 `MAX_RETRY_AFTER`（60s）直接放弃；`retryable_send_error()` 只对 `ConnectionRefused` / `ConnectionReset` / `ConnectionAborted` 重试，**timeout 不重试**（超时往往是慢模型而非瞬时故障，重试只会浪费配额）
- **Trade-off**：赢——provider 爆炸时不需要膨胀 trait 层级；输——resolver 是 `Arc<dyn Fn>` 而非具名 trait，**编译期无法约束实现契约**，只能靠 runtime 的 `Setup` 枚举兜底；且 `Setup::of` 用**错误消息字符串相等**来反推类型，这是脆弱的耦合——重构 `Setup::message()` 文案会静默破坏这个反推
- **可迁移性**：高

#### 决策 5：i18n 自研二进制目录 + 构建期主题代码生成

- **问题**：109 种语言 + 桌面 GPUI + Web + 移动端，用现成 i18n crate 要么塞不进 GPUI 的渲染模型，要么运行时解析 `.po` 太慢
- **方案**：`.po` → `build.rs` → gzip 压缩的自定义二进制 → `include_bytes!`。自定义格式（`apps/desktop-gpui/src/i18n.rs`）：magic = `b"ANLG"`，version = 1，然后是共享的 msgid 字符串表（避免每语言重复存 key）+ 每语言的 (msgid_index, text) 条目表。用 `checked_add` 做长度溢出检查，用 `data.get(*cursor..end)` 做边界检查。运行时是 `AtomicUsize` 的 locale index，切换语言 = 改一个原子整数
- **Trade-off**：赢——109 语言在桌面端启动开销几乎为零；输——自研格式没有生态工具链，翻译者贡献需要额外流程；`build.rs` 里手写的二进制编解码器是典型的重复造轮子风险区（虽有 magic/version 校验和边界检查兜底）
- **可迁移性**：中

#### 决策 6：TipTap/ProseMirror JSON 为唯一真相 + LCS 块级三方合并

- **问题**：笔记要能被多端编辑、被 agent 提案修改、能导出 Markdown、还要在云同步冲突时合并
- **方案**：TipTap-dialect ProseMirror JSON 是唯一真相（`crates/tiptap`），桌面和移动用同一个 schema。合并（`crates/tiptap/src/merge.rs`）用 **LCS 对齐 base 和各侧的块序列**得到 hunk，把 local/remote 的 hunk 按 base 区间聚类成 cluster，cluster 内冲突按 `prefer` 侧解决，同时把 base/local/remote 三方内容记录成 `BlockConflict` 返回给 UI。冲突 UI（`editor/pane/conflict.rs`）做乐观并发检查，且 `model.composing()`（IME 组字中）时禁止操作——这是很多编辑器会踩的坑
- **一个细节**：合并代码被 vendor 了——上游 `mdast_util_to_markdown` 有 Unicode 转义的 byte-index bug（`chars().nth(byte_offset)`），他们 vendor 了一份修好的版本并在 `Cargo.toml` 注明
- **Trade-off**：赢——块级合并对「以段落/列表项为单位」的会议笔记足够且可解释；输——同一段落内双方各改几个字时会退化成整块冲突；自己实现合并而不是用 CRDT（依赖里有 `yrs = "0.26"`，说明团队评估过 Yjs 但最终没用）
- **可迁移性**：中

#### 决策 7：「显式状态化」重构——把隐式全局状态收敛为单一显式状态对象

这是最值得其他团队直接借鉴的工程实践。长期演进的大型 Rust 应用里，状态散落在多个 `AtomicBool` / `Arc<Mutex<...>>` / `OnceLock` 里，导致「某个状态到底由谁拥有、什么时候迁移到哪个阶段」无法推理。典型症状是「音频 EOF 后 handle 被 drop，但原来的 trailing-message 截止时间要保留，不能再等五秒宽限期」这类难复现的 bug。

连续的规范化 commit 把这件事系统性地做掉了：

- `refactor(ws-client): drive the send loop from one send state (#9020)` — 213 行改动
- `refactor(mobile): track batch transcription jobs in one state machine (#9016)`
- `refactor(stripe): run webhook stages from one stage table (#9012)`
- `refactor(desktop): route automation delivery through one ledger (#9027)`
- `refactor(desktop): make account refresh backoff explicit (#9030)`
- `refactor(desktop): track each upload in one session slot (#9036)`
- `refactor(supabase-auth): hold the JWKS cache in one explicit state`

**Trade-off**：赢——状态机可枚举（穷举 match 覆盖所有阶段，编译器帮你查漏），状态迁移可测，且这类重构往往在过程中发现真 bug（`#9020` 就是在修一个 trailing-message 截止时间被重置的 bug）；输——纯机械收益、不改行为的重构在 142 crate 的仓库里是巨大的 review 负担。**从 commit 密度看，这是团队在有意识地把「每次需求都往全局状态上加一个 flag」的债务一次性还掉。**

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | anarlog | Meetily | Yogurt | Granola | Otter.ai |
|------|---------|--------|--------|--------|-----------|
| Star 数 | 10,859 | 33,577 | 5,082 | 闭源 | 闭源 |
| 开源许可 | MIT（+ enterprise 商业层） | MIT | MIT | 闭源 | 闭源 |
| GUI 技术栈 | GPUI 原生 Rust（0 行 TS） | Electron / Tauri | Electron | Web | Web |
| 冷启动（5,000 笔记） | **248.7 ms** | 未公开 | 未公开 | Web 架构，不可比 | Web 架构，不可比 |
| 空闲内存 | **52.2 MiB** | 未公开 | 未公开 | — | — |
| 端侧实时转写 | 仅 Apple Silicon（Win/Linux 为 beta） | Parakeet 跨平台覆盖更全 | whisper.cpp（Mac/Win/Linux） | 云端 | 云端 |
| 不派 bot 参会 | ✅ | ✅ | ✅ | ✅ | ❌（Notetaker 反而是可见访客） |
| MCP / agent 接入 | ✅ MIT 层（stdio 零端口 + 提案制写权限） | Pro 层 | ✅ 本地 MCP | ❌ | ❌ |
| 企业能力 | SSO/SCIM/审计/客户自托管采集平面 | ❌ | ❌ | SOC 2 Type II | 全球企业渗透 |
| 付费层 | Pro $14/人/月 | Pro $10/人/月 | **完全无付费层** | 订阅制 | 订阅制 |
| 独立托管 Demo | 无 | — | — | 有 | 有 |

### 差异化护城河

**技术护城河（真实但窄）**：GPUI 性能 + 系统音频捕获 + 自研 DSP 栈（aec / vad / voiceprint / resampler）+ 三层许可架构。这个组合很难被快速复制——尤其 GPUI 那部分需要团队有 native UI 的深厚功力，Yogurt 和 Minutes 都没做原生 UI 重写。

**叙事护城河（真实）**：「不派 bot + 数据在本地 + 代码可审计」三件套在合规敏感场景里几乎没有替代品。Otter / Granola 结构上做不到，Meetily 做到了但没有企业层和 agent 集成。

**数据护城河（弱但存在）**：98 个 migration 积累的 schema、TipTap 文档格式、`agent-access` 访问层、109 语言文案、142 个 crate 的边界划分。这些不是护城河，但**是迁移成本**。

### 竞争风险

**一、团队注意力转移是最实在的风险。** 外部观察一致指出重心转向 `char`，一年三次改名说明定位仍在收敛。截至 2026-12-19 anarlog 仍保持日更节奏（当天还有提交），但 bus factor ≈ 2 且其中一个人已经在分心。

**二、隐私叙事比实现更「纯净」。** 第三方实测指出：PostHog 分析与采样脱敏会话回放默认开启、崩溃上报仍会外发；共享笔记与 Cloud API 副本在服务端**仍可读**（非端到端加密存储）；且明确声明未审计网络流量、加密、删除机制。对法律敏感用户这是硬伤。

**三、Yogurt 是最直接的威胁。** 2026-11 出现，同样 YC 背书、同样全本地、同样带 MCP、完全无付费层、零配置。「全本地 AI 会议笔记」这个位置正在变拥挤。

**四、社区体量落后。** Meetily 33.5K vs anarlog 10.8K，接近 3 倍。开源项目的胜负很大程度看社区反馈密度，而 anarlog 关闭了 Issue 只留 Discord——这在「需要公开可检索的问题追踪」的开发者心智里是减分项。

**五、配置复杂度是劝退门槛。** 本地优先意味着用户要自己装模型、配 key、选 provider，对非技术用户是巨大摩擦。

**六、open-core 叙事的持续摩擦。** MIT badge 在 README 顶部很显眼，而 enterprise 的边界要读 `LICENSING.md` 才知道。

### 生态定位

anarlog 在生态里的位置是「**本地优先会议记录的技术标杆 + 企业采集平面的产品化者**」。

它不打算在「易用性」赛道和 Granola/Otter 正面竞争（那需要企业销售团队和 SOC 2 预算），也不打算在「社区体量」赛道和 Meetily 竞争。它押注的是：**当合规压力和 agent 编程需求同时到来时，会有人需要一个可审计、可编程、性能合格的本地会议记录底座**。这个位置目前没人占。

## 套利机会分析

- **信息差**：**不存在 star 层面的套利空间**——10.8K star 已是该细分类目第一梯队，且早已 Product Hunt 首日登顶。真正的信息差在**技术细节层面**：几乎没有中文内容系统拆解过它的 `crates/db-reactive`（SQLite planner 依赖分析）、`crates/agent-access`（提案制 agent 写权限）、`crates/e2ee`（域分离 + witness 见证）这三块。这三块与「AI 会议记录」这个品类标签无关，是可以直接拆解复用的通用工程模式。
- **技术借鉴**：可迁移性最高的三条——(a) **SQLite 活查询依赖分析**，直接替换掉「每张表手动写 trigger 通知 UI」的脏办法，任何本地数据库 + 订阅式 UI 的桌面/移动应用都能用；(b) **append-only migration + `-- breaking` 兼容地板**，解决「nightly 与 stable 共享同一数据库」的发布地狱；(c) **agent 提案待审模型**，任何把 LLM 接入用户私有文档的场景都需要。
- **生态位**：在「把本地私有数据接给 agent」这条 2026 年的新赛道上，anarlog 是目前最完整的开源实现——本地 stdio MCP、零端口、按 meeting scope 收窄、只读工具 + 提案制写权限、配套发布的 `skills/anarlog/` agent skill。**没有第二个项目把这套东西凑齐。**
- **趋势判断**：符合两条明确趋势——(a) **本地优先 AI**（合规压力 + 端侧模型可用性双重驱动）；(b) **Agent 可编程化**（会议记录是 agent 最缺的私有语料）。相比竞品有明确后发优势：GPUI 那套原生性能栈是「先做的人才能拿走」的资产。但窗口正在收窄——Yogurt 在 2026-11 已经站在同一个叙事上。

## 风险与不足

**一、组织风险高于技术风险。** 工程质量处于「小团队能达到的上限」：4,955 个 Rust 测试函数、38 个 CI workflow、14 个 crate `forbid(unsafe_code)`、clippy `-D warnings` + 自定义 deny lint、CI 强制许可边界。真正的短板不在工程，而在于——**这套流程本身需要人来维护，而人正在离开**。142 个 crate + 38 个 workflow 的系统对 2 个核心维护者的依赖度是结构性风险。

**二、Issue 与 Discussions 全部关闭是双刃剑。** 官方把「单一信息入口 + 直接对话用户」看得比「公开可检索的问题追踪」更重要，这是小团队控制支持成本的合理取舍。但代价是反馈不再公开沉淀，第三方无法判断 roadmap 的争议点，社区透明度低于同规模项目。

**三、隐私叙事与实现的差距。** 第三方评测明确指出：PostHog 分析 + 采样脱敏会话回放默认开启、崩溃上报外发、共享笔记服务端可读。对一个把「隐私」写在首页的产品，这是叙事风险。

**四、平台覆盖不均。** 原生系统音频捕获（native meeting engine）是 **macOS-only**（`supported: cfg!(target_os = "macos")`，非 macOS 直接返回 `Unavailable { reason: "the native meeting engine is macOS-only" }`）。Linux/Windows 用户拿不到系统音频，只能用 legacy 引擎或浏览器扩展。实时端侧转写在 Windows/Linux 也仍是 beta。

**五、配置门槛。** 首次使用要自己装 Whisper 模型（Apple Silicon 上跑）或选 provider、建 API key、选 LLM。对非技术用户是巨大摩擦——Granola 装完就能用。

**六、技术上的脆点。** `db-reactive` 依赖 `EXPLAIN QUERY PLAN` 的 detail 字符串格式（SQLite 实现细节，不同版本可能变化）；`Setup::of` 依赖错误消息字符串相等做反推（重构文案会静默破坏）；`Setup` 是 runtime 兜底而非编译期约束（resolver 用 `Arc<dyn Fn>` 而非具名 trait）。

**七、粒度成本。** 142 个 crate 的细粒度拆分带来编译期依赖隔离的好处，但也让 `apps/desktop-gpui` 落在根 workspace 的 `exclude` 之外——根 `cargo check` 覆盖不到桌面端，AGENTS.md 明确警告这点。

**八、无扩展者示例。** 没有 `examples/` 目录，142 个 crate 没有面向扩展者的示例代码。对「怎么用」够（CLI 文档 + MCP JSON 配置示例 + 发布的 agent skill），对「怎么扩展」不够。

## 行动建议

- **如果你要用它**：
    - **适合**：macOS 上做技术型工作、会议合规敏感、希望 agent 读自己会议记录的人；愿意自己配 provider 和模型的人
    - **不适合**：非技术用户（配置门槛）、Linux/Windows 需要系统级音频捕获的用户（native engine 是 macOS-only）、需要 SOC 2 才能采购的企业、需要 SaaS 生态（Slack/Notion/Salesforce）集成的团队
    - **对比选择**：想要零配置和最好输出质量 → Granola；要最大开源社区和跨平台端侧转写 → Meetily；要完全离线无付费层 → Yogurt；要日常听写 → OpenWhispr；只需要一个能替你会中的 bot → Otter Notetaker
    - **上手路径**：先跑 `brew install --cask anarlog` 装好桌面端（本地 MCP 依赖数据库已存在），再从源码 build CLI 跑 `anarlog mcp` 接入 agent；或者直接用 `skills/anarlog/` 发布的 agent skill
    - **注意**：先在 AI 设置里确认「Share usage data」和崩溃上报的开关状态，再决定要不要用于敏感会议

- **如果你要学它**：
    - **必读 1**：`crates/db-reactive/src/explain.rs` + `schema.rs` + `crates/db-change/src/notifier.rs` —— SQLite 活查询依赖分析的完整实现，是全仓库最值得学的一块
    - **必读 2**：`crates/agent-access/src/proposals.rs` + `crates/mcp/` —— agent 提案制写权限模型，以及 MCP tool 描述怎么当 prompt engineering 用
    - **必读 3**：`crates/db-app/AGENTS.md` + `.sql` migration 的 `-- breaking` 标记 —— 本地优先应用的 schema 治理规则
    - **必读 4**：`crates/audio-actual/src/native_meeting/wire.rs` —— helper 子进程协议、版本协商、四档超时
    - **必读 5**：`crates/e2ee/src/lib.rs` —— 域分离 + AAD 长度前缀拼接的标准实现
    - **必读 6**：`apps/desktop-gpui/runtime/` —— 一个进程里跑 GPUI 和 ractor actor 两套生命周期模型的完整样例
    - **工程实践必读**：23KB 的 `AGENTS.md`（分组件验证命令表、归属规则表、注释政策）+ 连续的 `#9020` / `#9016` / `#9012` 显式状态化重构 commit
    - **配套阅读**：官方博客《Rebuilding Anarlog in GPUI》（含完整基准方法论与失败面披露）和《How to Feed Local Meeting Transcripts into Claude Code and Cursor via MCP or CLI》

- **如果你要 fork 它**：
    - **优先改的方向**：补 `examples/` 目录和面向扩展者的 crate 文档；把 `db-reactive` 的 `EXPLAIN QUERY PLAN` 解析改成版本无关的依赖推导（避免绑定 SQLite 实现细节）；给 `Setup` 枚举换成结构化错误类型而非字符串相等反推
    - **绕不开的坑**：`enterprise/` 的边界——fork 后要么删掉（注意 `check_license_boundary.py` 的 CI 门禁需要一并处理），要么保留商业许可。共享契约在 MIT 层的规则意味着你的 fork 需要自己决定哪些 crate 属于「两边都要用」
    - **技术债**：Rust 代码注释率仅 1.4%（`AGENTS.md` 明确政策：「Do not add code comments; they go stale. Keep only comments a tool reads or a license requires」）。如果你团队习惯写注释，这套政策需要先对齐——否则 fork 出来的代码可读性会对你不友好
    - **数据库兼容**：98 个 append-only migration 意味着你的 schema 变更必须同样遵守「additive only + `-- breaking` 标记」规则，不能修改已发布的 SQL
    - **CI 成本**：38 个 workflow + SHA-pinned actions，fork 后需要配好所有签名/发布凭据才有意义，纯本地开发可以只留 `desktop_ci` / `db_ci`

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | [fastrepl/anarlog](https://deepwiki.com/fastrepl/anarlog)（已收录，含 data-layer、supabase-backend 等分册） |
| Zread.ai | 未收录（`https://zread.ai/fastrepl/anarlog` 返回 403） |
| 关联论文 | 无（未找到 arXiv 相关论文） |
| 在线 Demo | 无独立托管 Demo；官方提供 [Demo GIF](https://raw.githubusercontent.com/fastrepl/anarlog/main/assets/readme/anarlog-2.0-demo.gif) 与本地安装即用（`brew install --cask anarlog`） |
| 官方文档 | [docs.anarlog.so](https://docs.anarlog.so) · 官网 [anarlog.so](https://anarlog.so) |
| 官方博客 | https://anarlog.so/blog —— 20+ 篇 SEO 型矩阵内容，技术含量集中在 GPUI 重写与 MCP/CLI 两篇 |
| 社区 | Discord · Reddit r/anarlog · Product Hunt（首日登顶） |

---

> **数据来源与口径说明**：本报告的事实层由 `collect_repo_facts.py` 确定性采集（`tmp/repo-facts-anarlog.json`），分析层经三阶段深度挖掘。中间产物见 `tmp/anarlog-phase{1,2,3}-analysis.md`。
>
> 三处需要注意的口径修正：(1) facts JSON 的 `dependencies` 只读了根 `package.json`，实际为 Rust 327 crate / TS 127 runtime 依赖；(2) `release_count` 记为 100 是采集脚本截断，实际 GitHub Release 为 **364**（已用分页确认）；(3) `version_strategy` 标注「无明显规律」是未识别 `{component}_v{version}` 结构的默认判定，实际为 7 条独立组件版本轨。
>
> 两处无法采集的维度：star 时间序列采样被 GitHub API 403 拒绝（`Resource not accessible by integration`），增长曲线用第三方评测快照反推；GitHub Issues 与 Discussions 被官方主动关闭（`has_issues: false`），故无 issue 列表，改用 17 个开放 PR 与 README 显式声明作为替代信号。
