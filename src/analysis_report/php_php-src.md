# GitHub推荐：31 岁 PHP 统治 67% 网页：解释器如何把自己改造成 IR 编译器

> GitHub: https://github.com/php/php-src

## 一句话总结

PHP 官方源码仓库是全球 67% 网页的运行地基，也是一个把「27 年不破坏你的代码」当成产品特性来经营的语言运行时——它正在用 sea-of-nodes IR 编译器、GCM 全局代码移动和自带的标准库 I/O 抽象，把一个 1995 年的解释器一寸一寸改造成现代编译器的形状。

## 值得关注的理由

**第一，它同时具备「最大存量」和「最激进演进」这两个通常互斥的属性。** 外界印象里的 PHP 是遗产语言，但仓库数据说的是另一回事：2026 年 10 月和 11 月的单月提交量（1,217 / 1,283）**双双打破历史纪录**，2026 年至今 7,373 次提交已经超过 2025 全年的 4,795 次和 2024 全年的 5,371 次。而同期它的 W3Techs 份额是 67.3%。一个统治三分之二 Web 的运行时，正处在它历史上开发强度最高的窗口期。

**第二，这是一个「文档成本大于引擎成本」的罕见样本。** 改得最频繁的十个文件里，`NEWS`(17,753 次) + `ChangeLog`(3,460) + `UPGRADING`(2,489) 合计 23,702 次，是 Zend 编译器 + VM + 执行器核心（9,752 次）的 **2.4 倍**。PHP 真正的工程量不在「执行」，而在「守护一个 27 年不变的契约」。

**第三，2026 年 10 月的 PHP2Shell（RCE，CVE-2026-109619 类）把它的架构缺陷第一次完整暴露在公众面前。** 独立研究者 core-jmp 的复盘指出：根因不是某行代码忘了检查，而是「zval 的值与类型分离」+「HashTable 的 `nNumUsed` 语义」+「分配器不清零」三个设计决策的组合失效。这是全网能找到的、最好的一份「从业务事故反推到数据结构不变量层」的解剖样本。

## 项目展示

![PHP 官方 logo](https://www.php.net/images/logos/new-php-logo.svg)
> README 中唯一的媒体元素——一个 150px 的 SVG。三十年来 PHP 的门面没变过，这也暗示了它的性格。

![PHP 8.6 版本徽标](https://www.php.net/images/php8/logo_php8_6.svg)
> 当前大版本徽标。PHP 每年 11 月下旬固定发一个大版本，8.6.0 GA 是 2026-11-17。

![PHP 传统 logo](https://www.php.net/images/logos/php-logo.svg)
> 经典象形 logo，2000 年前后随 PHP 4 确立的视觉资产。

![PHP 白色 logo](https://www.php.net/images/logos/php-logo-white.svg)
> 深色版式专用（公众号正文用）。

[PHP 官方手册](https://www.php.net/manual/en/) — 全文检索版，含 What's new in PHP 8.x 与迁移指南。

> 官网除 logo 外几乎没有可用的架构图或演示素材（`/images/` 目录下的产品截图基本 404）。本报告的架构配图需要读者自行对照代码阅读。

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/php/php-src |
| Star / Fork / Watcher | 42,015 / 8,572 / 1,369 |
| 代码行数 | 1,864,041（C 62.0% + C Header 32.1% + PHP 1.7% + INI 1.2% + C++ 0.8%；GitHub linguist 口径 C 68.7% / PHP 28.7%） |
| 注释量 | 502,727 行（27%），代码:注释 = 3.7:1 |
| 文件数量 | 2,979（C 文件 1,101 + 头文件 1,145） |
| 项目年龄 | **31 岁**（PHP 1995 年由 Rasmus Lerdorf 创立）；git 历史 27.7 年（1999-04-07 起，cvs→svn 迁移导入）；GitHub 仓库 15.5 年 |
| 总提交 | 152,113（近 30 天 1,247，近 90 天 3,678，近 365 天 7,528） |
| 最新版本 | php-8.6.1（2026-12-15），8.6.0 GA 于 2026-11-17 |
| 开发阶段 | 密集开发（2026-10/11 单月 1,217 / 1,283，双破历史纪录） |
| 贡献模式 | 社区驱动（1,618 名贡献者，Top 1 仅占 6.7%，Top 7 约占 28%） |
| 热度定位 | 大众热门 + 基础设施级 |
| License | BSD 3-Clause |
| 质量评级 | 代码 B+ 文档 A- 测试 A+ 内存安全 C+ 治理 A |

---

## 作者视角：为什么存在这个项目

### 创始人/作者背景

php-src 的「作者」不是一个创始人，而是 **PHP 基金会 + php 组织 + 1,618 名贡献者**构成的治理结构。这一点在别的仓库很少见——它没有 BDFL，没有公司背书，也没有基金会之外的所有者。

关键背景知识有三层：

**第一层：Rasmus Lerdorf 1995 年的原始动机。** PHP 起点是「用 C 写一个能嵌入 HTML 的表单处理脚本」，不是「一门语言」。这个基因至今还在——`ext/standard` 是全仓改得最多的目录（82,219 次），标准库而非引擎才是维护重心。

**第二层： Andi Gutmans 与 Zeev Suraski 的引擎化（1998-2000）。** Zend Engine 1/2 把 PHP 从「模板脚本」变成「可用的服务端语言」，引入了编译式优化、请求生命周期隔离和 SAPI 抽象。这是 PHP 今天能扛住 67% Web 的架构底座。

**第三层：2015 年之后的 RFC 制度化。** PHP 团队在 PHP 7 时代（PHP 7 的性能重写与语言现代化）建立了一套正式的设计变更流程：wiki.php.net/rfc 提案 → 讨论期 ≥2 周 → 投票期 ≥2 周 → Yes ≥ No×2 的 2/3 多数 → 投票开始后不得改截止 → Accepted 与 Implemented 分离。投票资格限于 PHP VCS 账户持有者及其选出的社区代表。这套制度比 GitHub 本身还早（wiki 版权声明从 2001 年起）。

**核心贡献者的角色分工清晰**：Dmitry Stogov（8,888 次提交）= Zend VM / 编译器作者、PHP 7 重写与 PHP 8 JIT 实现者；Nikita Popov（5,872 次）= PHP 8 首席架构师、JIT 作者，博客重心已转向 LLVM；Ilia Alshanetsky（6,123 次）= FPM 与性能；Anatol Belski（5,054 次）与 Antony Dovgal（4,555 次）= Windows 平台与构建；Marcus Boerger（5,019 次）= 扩展作者。

### 问题判断

PHP 团队看到的核心矛盾是：**它的用户群无法承受破坏性变更，但它的工程能力必须持续吸收现代系统需要的新东西。**

这个矛盾具体化成四个「现有方案不够用」：

1. **纯解释器到顶了。** PHP 7 的 hybrid VM 让「启动快」和「峰值性能」不可兼得——opcode 层的抽象层次仍高于机器码，每个 opcode 的语义仍需运行时检查。Popov 在《The opcache optimizer》里的结论直接催生了 8.4 的 IR 框架：**PHP 的性能收益主要来自编译期，而不是运行时。**
2. **纯 JIT 不够。** JIT 是引擎里唯一**不经过 C 编译器验证**的组件——它生成的机器码不受 gcc/clang 的未定义行为检查保护。Issue [#7817](https://github.com/php/php-src/issues/7817)（JIT segmentation fault in PHP 8.1）**跨越 5 个大版本、经历两次 JIT 架构重写仍然 open**，说明这是结构性问题，不是「再修几个 bug」能解决的。
3. **C 扩展机制不够。** SAPI 层与 Zend 层的生命周期契约是最脆弱的接缝。Issue [#10737](https://github.com/php/php-src/issues/10737)（`sapi_apache2.c` segfault，`Category: TSRM` 说明只在 ZTS 路径爆）直接催生了 2026 年的「SAPI worker mode 生命周期钩子」RFC。
4. **同步模型不够。** PHP 8.1 的 Fiber 是「用户态协作式让出」，**不能等待 I/O**。想用 PHP 写高并发服务器就得引入 Swoole 这类深度 hook 引擎的扩展，而它们会随 PHP 大版本失配。

### 解法哲学

**PHP 明确选择不做什么——这比它做了什么更能说明取舍：**

| 不做什么 | 代价 | 换来 |
|---|---|---|
| **不引入 AOT 编译器** | 用户永远拿不到「编译一次跑十亿次」 | 「改一行即生效」无需与编译产物缓存管理调和 |
| **不改语言范式** | 没有静态类型系统、没有所有权标注、async/await 不是语言原语 | 语义稳定，27 年的代码库不会因为语言升级而碎掉 |
| **不追求 JIT 覆盖率** | `opcache.jit` 默认 disable，多数用户拿不到 JIT 收益 | 默认配置下的内存安全 > 默认快 10% |
| **特性冻结，但支持 3-4 年** | 新特性必须等 4 周 RFC 流程 | 「可以放心升级」——这是 PHP 最硬的护城河 |

最硬的量化证据是提交类型比例：**Fix : Add = 17:1**（补充采样 n=2,000 条非 merge commit：`^Fix` 480 条 / `^Added` 28 条）。PHP 8.x 已进入「特性冻结 + 全生命周期维护」阶段，仓库的主要状态转换是「把已接受的决策传播到 5 个并行分支 + 写迁移说明」，而不是「发明新东西」。**PHP 的「不演进」错觉来自「新特性走 RFC（不在本仓库），落地才是 Added 提交」。**

### 战略图景

php-src 在 php 组织版图里的位置是**物理基础**：

```
php/php-src   ← 运行时本体（本仓库，186 万行 C）
   ↑ 被依赖
php/php-rfcs  ← 语言设计决策（投票在此）
php/pie       ← 扩展安装器
php/frankenphp ← 官方应用服务器（Go + Caddy）
php/doc-* / php/infrastructure
```

**商业化意图：php-src 本身没有。** BSD-3 许可、官方组织、无 vendor 锁定。商业价值在别处：Zend 商业支持（历史遗留，版权头仍在 `Zend/zend_types.h:9-11`）、PHP 基金会（会员制，负责商标与基础设施）、企业 Sponsors（赞助 CI 成本）。

关键判断：**PHP 官方正在把「运行时 + 应用服务器 + 扩展分发」三件事收拢进自己的组织内，但始终不引入商业版引擎。** 这与 Oracle 对 Java 的根本分野——Java 的商业化在 Oracle 手里，PHP 的商业化在宿主厂商手里，官方仓库保持中立。

> 值得单独标记的是 `AGENTS.md`——**552 字节，是写给 AI 编码 agent 的行为边界文件**。内容只有两条：(1) 开 PR 前先搜已有 PR（含 closed），避免重复劳动；(2) **扫描 php-src 找漏洞时必须遵守 `SECURITY.md` 的安全政策**。第二条尤其精妙——它没说「不要找漏洞」（不现实），而是说「找漏洞要走披露流程，不要直接开 issue」。详见下文创新点。

---

## 核心价值提炼

### 创新之处

按新颖度 × 实用性排序：

**1. IR 框架（sea-of-nodes + SCCP + GCM + SSA）内嵌进脚本语言运行时**
- `ext/opcache/jit/ir/` 约 19,900 行 C，是 Stogov 独立项目 `dstogov/ir` 的内嵌副本
- `ir.c:12-18` 文件头直接引用 Cliff Click 1995 年论文 *A Simple Graph-Based Intermediate Representation* 与 LuaJIT 的物理 IR 设计；`ir_gcm.c:8-11` 进一步引用 Click 的 PLDI'95 *Global code motion, global value numbering*
- 完整中端：SCCP（`ir_sccp.c` 4,290 行）、CFG + 支配树（`ir_cfg.c`）、GCM 全局代码移动（`ir_gcm.c` 1,603 行）、寄存器分配（`ir_ra.c` 4,864 行）、sealed SSA phi 节点，外加 x86-64 / i386 / aarch64 三套 DynASM 后端
- 新颖度 4/5 · 实用性 3/5 · 可迁移性 4/5
- **实用性扣分的关键：JIT 默认关闭**，这套框架目前对绝大多数 PHP 用户不可见

**2. `Io\Poll`：把 libuv 的后端抽象搬进标准库**
- 5 个后端（epoll / kqueue / eventport / wsapoll / poll）统一到 `php_poll_backend_ops` vtable，8 个 ops + `supports_et` 能力位
- 用户态暴露为 `Io\Poll\Context` / `Watcher` / `Handle` / `Backend` 四个原生类型，**`Handle` 是接口**——标准库只提供 `StreamPollHandle` 一个实现，扩展可注册自己的 `php_poll_handle_ops`
- **错误被建模为 8 个异常子类**（`FailedContextInitializationException` / `BackendUnavailableException` / `InactiveWatcherException` / `HandleAlreadyWatchedException` 等），而不是返回 false + 查错误码
- 后端能力查询是一等 API：`Backend::getAvailableBackends()` / `isAvailable()` / `supportsEdgeTriggering()`
- 新颖度 4/5 · 实用性 4/5 · 可迁移性 5/5
- **但要说清：它只是原语，不是调度器。** 没有协程、没有抢占、没有事件分发器

**3. `Time\Duration`：把「时长」变成一等类型**
- `ext/date/time_duration.c`，工厂方法 `fromSeconds` / `fromMilliseconds` / `fromMicroseconds` / `fromNanoseconds`，**禁止直接构造**（`__construct` 抛 `Error`）
- 一次消灭「超时参数到底传秒还是毫秒」这一整类 bug，还能表达「无限」（`null`）
- 新颖度 3/5 · 实用性 4/5 · 可迁移性 5/5

**4. `zend_string` 的 interned / persistent / refcounted 三轨字符串**
- `IS_STR_INTERNED` 定义为 `GC_IMMUTABLE`（`Zend/zend_types.h:938`）——**用引用计数的「不可变」标志位来编码「永生」语义，一个位表达两种状态**
- `zend_interned_strings_switch_storage(bool request)` 让同一套 interned 机制在「进程级永久表」和「请求级表」之间切换——解决 opcache 预加载下「同一路径字符串在 master 进程要永久驻留、在 worker 请求期只需请求级驻留」的问题
- 新颖度 3/5 · 实用性 5/5 · 可迁移性 4/5

**5. `zend_hash` 的 packed/hash 双模式 + 单次连续分配**
- `arHash` 指向的哈希表分配在 `arData` **之前**（`Zend/zend_types.h:406-410` 甚至画了 ASCII 内存布局图），**一次 malloc 拿到两块内存**
- packed 模式用纯 `zval[]` 替换 `Bucket[]`（每元素 32 字节 → 16 字节），省一半内存
- 新颖度 3/5 · 实用性 5/5 · 可迁移性 5/5

**6. `AGENTS.md`：写给 AI 编码 agent 的行为边界文件**
- 552 字节，两条规则，精准覆盖「AI agent 重复劳动」和「AI agent 破坏漏洞披露流程」这两个最高频失败模式
- 新颖度 4/5 · 实用性 4/5 · 可迁移性 5/5
- **这是本报告最推荐其他项目直接抄的产物**

**7. `.phpt` 测试体系：24,386 个测试**
- 自定义格式（`--EXTENSIONS--` / `--SKIPIF--` / `--FILE--` / `--EXPECT--`），`run-tests.php` 151,417 字节，支持并行（默认 10 核）、`--repeat`（捕捉「只有第二个请求才出错」的多请求 bug）、`--show-diff`
- **测试里直接带 CVE 编号的用例**（如 `Zend/tests/GHSA-8mjj-2r7p-4hg2.phpt`），说明安全回归测试是一等公民
- 新颖度 3/5 · 实用性 5/5 · 可迁移性 4/5
- **这是全仓最被低估的资产**——它让「每 2-3 年重做一次执行引擎」成为可能

**8. `zend_observer` API：函数级钩子而无需 hook 引擎结构**
- 挂在 `zend_function` 的 extension handler 槽上，任何扩展都能注册
- **PHP 的 APM 生态之所以能长期稳定（不像 Swoole 那样随版本失配），根本原因就是这个 API 的存在**——Xdebug、Blackfire、Datadog、New Relic 全靠它
- 新颖度 3/5 · 实用性 4/5 · 可迁移性 5/5

**9. `php_stream` 的 `poll_watchers` 反向所有权通知**
- `main/php_streams.h:257` 在 `php_stream` 里挂 `HashTable *poll_watchers`，stream 关闭时遍历并通知所有 watcher
- 解决的是「poll 到一个 fd 然后 stream 被 close」这类**必然发生的悬垂指针问题**——裸 fd 的 poll 里这会变成用户代码最常见的 bug
- 新颖度 3/5 · 实用性 4/5 · 可迁移性 4/5

**10. `zend_gc` 的「延迟析构 + possible root 缓冲」双层 GC**
- `gc_possible_root()` 把可能是 GC root 的对象放进固定缓冲，缓冲满时触发 `gc_collect_cycles()`
- `zend_objects_store_call_destructors` 在请求结束时**统一**遍历对象存储调用析构函数，而不是引用计数归零时立即调用
- 延迟析构是 longjmp bailout 能安全工作的前提
- 新颖度 3/5 · 实用性 5/5 · 可迁移性 4/5

### 可复用的模式与技巧

| 模式 | 说明 | 适用场景 |
|---|---|---|
| **生成器驱动的解释器** | 用 PHP 脚本 `zend_vm_gen.php` 从人类可读的 `zend_vm_def.h` 生成 `zend_vm_execute.h`（123,903 行）；人类只写 handler 语义，生成器负责特化、线程模型、dispatch 代码 | 任何需要在可读性与性能间取平衡的解释器（Lua 5.4 同构） |
| **热路径内联 + 冷路径函数化的混合 dispatch** | HYBRID VM 把热 opcode 的 C 代码直接内联进 dispatch 循环，冷 opcode 走函数调用 | opcode 数量在几百量级的 VM |
| **编译期类型特化** | `ZEND_VM_SPEC` 让同一 opcode 按操作数类型生成多版本（`ADD_SPEC_CV_CONST` / `ADD_SPEC_CV_CV`），把类型判断从运行时移到编译时 | 动态语言 VM 优化 |
| **单次连续分配的多结构体** | `arHash` 分配在 `arData` 之前，一次 malloc 拿到哈希桶 + bucket 数组 | 任何需要「索引表 + 数据表」的哈希实现 |
| **packed/hash 双模式容器** | 同一 union 在 packed（纯值数组）和 hash（键值对）间切换 | 列表与字典语义共用的数据结构（Python dict 紧凑化、JS hidden class 在解同一个问题） |
| **类型位与生命周期位打包** | `zval.u1.type_info` 把 type(8b) + flags(8b) + extra(16b) 打包进 32 位字，让「是否需要引用计数」成为一次位运算 | 任何 tagged value 设计 |
| **immortal 标志位复用** | 用 `GC_IMMUTABLE` 同时表达「不可变」和「免引用计数」，零额外字节 | 有大量驻留字符串/常量的运行时 |
| **可切换的驻留存储** | `zend_interned_strings_switch_storage(bool request)` 在进程级永久表和请求级表之间切换 | 有 preloading / 常驻缓存的运行时 |
| **SCCP + GCM + SSA 组合管线** | `ir_build_def_use_lists` → `ir_sccp` → `ir_build_cfg` → `ir_build_dominators_tree` → `ir_gcm` | 从解释器迁移到 JIT 的中间阶段（HotSpot 的标准做法） |
| **能力查询作为一等 API** | `Backend::getAvailableBackends()` / `isAvailable()` / `supportsEdgeTriggering()` | 任何跨平台抽象层 |
| **接口化的句柄 + 扩展可实现** | `Io\Poll\Handle` 是接口，标准库只提供一个实现，扩展可注册自己的 `php_poll_handle_ops` | 需要让第三方扩展融入统一抽象的设计 |
| **类型化的时长对象** | `Time\Duration` 替代 int/float 超时参数 | 任何有超时语义的 API |
| **反向所有权通知** | `php_stream.poll_watchers` 让资源对象主动通知监听者「我没了」 | 资源 + 事件监听组合 |
| **纯观察者钩子** | `zend_observer` 的 begin/end handler，不改引擎内部结构 | APM / profiler / tracer 生态 |
| **显式依赖声明** | `zend_module_dep` 让扩展声明「需要 PHP 8.2+ 且需要 ext/json」，由引擎检查 | 任何有 ABI 版本的插件系统 |
| **默认关闭高风险加速器** | `opcache.jit = "disable"` | 任何无法被编译器验证的动态代码生成组件 |
| **请求级内存池 + 请求结束统一释放** | `emalloc` 的内存全部在请求结束时由池一次性释放（无需逐个 free） | 请求驱动的短生命周期服务（这让 longjmp 的泄漏问题变得可接受） |
| **AI agent 行为边界文件** | `AGENTS.md` 两条规则覆盖「避免重复 PR」+「遵守漏洞披露流程」 | 任何接受 AI agent PR 的开源项目 |

### 关键设计决策

#### 决策 1：zval = 16 字节 tagged union + 槽位复用

**问题**：动态语言的值类型可变（`$x = 1; $x = "s";`），每次赋值都要处理「旧值是什么类型、要不要释放、要不要调析构」。装箱成通用对象会让热路径被指针追逐和 GC 拖死。

**方案**（`Zend/zend_types.h:321-366`）：

```c
typedef union _zend_value {
    zend_long lval; double dval;
    zend_refcounted *counted; zend_string *str; zend_array *arr;
    zend_object *obj; zend_resource *res; zend_reference *ref; ...
} zend_value;                       // 8 字节

struct _zval_struct {
    zend_value value;                // 8 字节
    union { uint32_t type_info; struct {
        uint8_t type; uint8_t type_flags; union { uint16_t extra; } u;
    } v; } u1;                       // 4 字节：类型 + 引用计数标志 + extra
    union { uint32_t next; uint32_t cache_slot; uint32_t lineno; ... } u2;  // 4 字节：复用槽
};                                   // 合计 16 字节
```

三个关键点：

1. **type 与 type_flags 打包进同一个 32 位字**——`type_flags` 承载 `IS_TYPE_REFCOUNTED` / `IS_TYPE_COLLECTABLE` / `IS_TYPE_ALIAS`，使得「这个 zval 是否需要引用计数」成为**一次位运算**而非一次分支
2. **标量内联**——`long`/`double`/`null`/`bool` 完全不分配内存，直接躺在 8 字节 union 里。这是 PHP 相对 CPython（每个 int 都是一个堆对象）最核心的性能优势
3. **`u2` 是槽位复用 union**——同一个 4 字节在 zval 存于数组里时是哈希冲突链的 `next`，存于 AST 里时是源码行号 `lineno`，存于调用帧时是 `cache_slot`

**Trade-off**：
- **牺牲**：zval 固定 16 字节，无法表达「标量也需要堆分配」的场景（PHP 里的 `int` 永远是 64 位整型，即使值是 1）；`u2` 槽位复用让静态分析几乎失效
- **换来**：赋值路径零 GC 压力、赋值即 16 字节 memcpy、引用计数判断退化为一次位测试。整个 PHP 的热路径性能建立在这个 16 字节布局上
- **额外的安全代价**：`type_info` 与 `value` 分离意味着**类型和值可以被分别篡改**——这正是 PHP2Shell 类漏洞的结构性前提

**可迁移性**：高。几乎所有动态语言解释器都面临同样的装箱决策。`docs/source/core/data-structures/zval.rst` 甚至有专门教程——**少见的「为 C 扩展作者写的数据结构教科书」**。

#### 决策 2：HashTable 的 packed/hash 双模式 + Bucket 布局

**问题**：PHP 的数组既要能当有序列表用，又要能当关联数组用，还要混合。绝大多数语言用平衡树或一张哈希表统一处理，但 PHP 的现实是**绝大多数数组是纯列表**（`range()`、`explode()`、`json_decode()` 的结果），为它们付出哈希开销是浪费。

**方案**（`Zend/zend_types.h:394-436` + `Zend/zend_hash.c`）：

```c
struct _zend_array {
    zend_refcounted_h gc;
    uint32_t flags;          // HASH_FLAG_PACKED / UNINITIALIZED / STATIC_KEYS ...
    uint32_t nTableMask;
    union {
        uint32_t     *arHash;   // 哈希表（分配在该指针之前）
        Bucket       *arData;   // Bucket 数组
        zval         *arPacked; // packed 模式的 zval 数组
    };
    uint32_t nNumUsed;        // 已使用的槽位数（不是元素数！）
    uint32_t nNumOfElements;  // 实际元素数
    ...
};
```

三个精妙处：
1. **`arHash` 分配的哈希表在 `arData` 之前**——一次 malloc 两块内存，没有第二次分配和指针间接
2. **packed 模式复用同一块 union**——`arPacked` 指向纯 `zval[]`，比 `Bucket[]`（zval 16B + hash 8B + key 指针 8B = 32B）**省一半内存**
3. **`nNumUsed` 与 `nNumOfElements` 分离**——前者是「曾使用过的槽位上界」，后者是「活着的元素数」。删除元素时 `nNumUsed` 不回收（避免碎片），只在 `nNumOfElements` 归零时整体重置

**Trade-off**：
- **牺牲**：packed→hash 的转换在运行时发生，是不可逆的一次性成本；`nNumUsed` 永不回收意味着「插入 100 万个元素再删掉」的数组会一直占着 100 万个槽位
- **换来**：列表场景 16 字节/元素的极致紧凑；关联数组场景下单次分配 + 缓存友好的连续布局

**可迁移性**：高。Lua、JavaScript 引擎、Redis 的 listpack 都有同构方案。

#### 决策 3：ZendMM 池化分配器不清零已释放内存

**问题**：`malloc`/`free` 太慢太碎（Web 请求的生命周期是「分配几百 MB 然后全部释放」）。

**方案**（`Zend/zend_alloc.c`）：三级结构——小对象（≤3072 字节）走 32 个 bin，每 bin 内是页内的空闲槽位链表；大对象走 chunk 级 `run` 分配器；巨型对象直接 mmap。

**`emalloc()` 不清零，`ecalloc()` 才清零**——证据在 `Zend/zend_alloc.c:3176-3184`：

```c
ZEND_API void* ZEND_FASTCALL _ecalloc(size_t nmemb, size_t size ...) {
    p = _emalloc(actual_size ...);
    memset(p, 0, actual_size);   // ← 只有 ecalloc 做 memset
    return p;
}
```

而 `zend_mm_alloc_small`（`Zend/zend_alloc.c:1635-1655`）直接返回链表上的槽位，**全程无 memset**。

**Trade-off**：
- **换来的性能**：小对象分配退化为「从链表摘一个槽位」，约 3-5 条指令，零系统调用、零 memset。这是 PHP 相对 Ruby/Python 的核心性能优势之一
- **埋的雷**：
  1. **释放后残留字节可被后续分配读到**。PHP2Shell 的一条根因正是：残留字节恰好落在 zval 的 `value` 指针槽位
  2. **类型与值分离让残留可直接被利用**——`zval.value`（8 字节指针）和 `zval.u1.type_info`（4 字节类型）是两个独立字段。攻击路径是：**让残留字节填充 `value` 槽 → 让 `type_info` 声称是 `IS_OBJECT` → 引擎就会把它当对象解引用**。这比「信息泄露」升级为「类型混淆 → 任意读写」
  3. **防护只在 debug build 生效**——`Zend/zend_alloc.c:3605` 的 poison memset 只在 `ZEND_DEBUG` 下生效，生产构建里没有任何残留检测

**诚实评价**：这是**一个正确的性能决策被安全缺陷放大的典型**。清零并非唯一解——更好的解法是在**类型校验层**做防御，或在 `zend_hash.c` 的不变量层维护「Bucket 只能是 IS_UNDEF 或有效类型」的强约束。

**可迁移性**：中。池化分配器通用，但「不清零」这个决定**不应该直接迁移**。可迁移的是**「分配器 + 独立的 debug poison 模式」**这个双层结构。

#### 决策 4：longjmp bailout 做非局部退出

**问题**：C 没有异常。PHP 需要在任意深度抛出 fatal error 并立即终止整个请求，跳过所有 C 栈帧——内存耗尽、编译错误、继承冲突、fiber 中的 bailout。

**方案**（`Zend/zend.h:271-289`）：

```c
#define zend_try {
    JMP_BUF *__orig_bailout = EG(bailout);
    JMP_BUF __bailout;
    EG(bailout) = &__bailout;
    if (SETJMP(__bailout)==0) {
#define zend_catch
    } else {
#define zend_end_try } }
```

`_zend_bailout`（`Zend/zend.c:1270-1286`）先关闭 GC root 保护、清空 `current_execute_data`、置 `unclean_shutdown`，然后 `LONGJMP(*EG(bailout), FAILURE)`。

**Trade-off**：
- **牺牲（三重）**：
  1. **资源泄漏**——LONGJMP 跳过所有中间 C 帧，那些帧持有的 `emalloc` 内存、打开的流、注册的 shutdown handler 全部不会释放。PHP 靠「每请求统一释放整个请求的内存池」兜底，但流/锁/外部资源必须靠 `zend_objects_store_call_destructors` 集中清理
  2. **C 栈与 PHP 栈不一致**——LONGJMP 恢复的是 C 栈，PHP 的执行栈（`zend_execute_data` 链）是堆上数据结构，两者需分别回退
  3. **不可组合**——longjmp 不能穿过 C++ 析构函数、不能穿过持有锁的帧、不能安全地穿过 Rust/Python 边界
- **换来**：在 C 里实现了真正的 finally 语义，且零运行时开销。相比「setjmp + 返回码层层传递」（会把错误处理污染每一个函数签名），这是可接受甚至优雅的取舍

**可迁移性**：低到中。C 项目可用，但**任何想支持 GC/RAII/多语言的运行时不应照搬**。更现代的替代是显式错误传播（Rust 的 `?`、Zig 的 error union）。

#### 决策 5：hybrid VM —— 用生成的 C 换解释器开销，用热路径内联换分发开销

**方案**：

1. **VM 由 PHP 脚本生成**——`Zend/zend_vm_gen.php` 读取 `zend_vm_def.h`（人类可读的 handler 模板）+ `zend_vm_execute.skl`，生成 `zend_vm_execute.h`（**123,903 行**）
2. **五种 threading 模型**：`CALL` / `SWITCH` / `GOTO` / `HYBRID` / `TAILCALL`
3. **运行期自动选择**（`Zend/zend_vm_opcodes.h:40-48`）：

```c
#if 0
/* HYBRID requires support for computed GOTO and global register variables*/
#elif (defined(__GNUC__) && defined(HAVE_GCC_GLOBAL_REGS))
# define ZEND_VM_KIND  ZEND_VM_KIND_HYBRID
#elif defined(HAVE_MUSTTAIL) && defined(HAVE_PRESERVE_NONE) && (defined(__x86_64__) || defined(__aarch64__))
# define ZEND_VM_KIND  ZEND_VM_KIND_TAILCALL
#else
# define ZEND_VM_KIND  ZEND_VM_KIND_CALL
#endif
```

**HYBRID 需要 GCC 的全局寄存器变量扩展，因此只能在 GCC 上启用**；Clang/MSVC 退化到 `CALL`。

4. **HYBRID 的机制**——热 opcode 的 handler 被**内联进主 dispatch 循环**：

```c
HYBRID_CASE(ZEND_ADD_SPEC_CV_CONST_HANDLER):
    VM_TRACE(ZEND_ADD_SPEC_CV_CONST_HANDLER)
    <handler 的 C 代码直接内联在这里>
    VM_TRACE_OP_END(...)
    HYBRID_BREAK();
```

**这是「用 C 编译器做超指令生成」的经典技巧**——把分发开销从「每次 opcode」摊薄到「每次冷路径」。

**「启动快、峰值一般」的根源**：
- **启动快**——AST → opcode 的编译是一次性的、无状态的，不需要为整个函数做寄存器分配或 SSA 构建。函数被调用时才编译（lazy compilation），请求期只编译实际走到的路径
- **峰值一般**——opcode 层的抽象层次仍高于机器码，每个 opcode 的语义仍需运行时检查（类型、溢出、引用计数），JIT 必须把这些检查全部下沉到硬件指令
- **HYBRID VM 是「峰值」侧的补丁**（特化 + 内联减少分发），**IR JIT 是「峰值」的终极补丁**（把检查完全编译掉）

**Trade-off**：
- **牺牲**：`zend_vm_execute.h` 123,903 行**不可读、不可手改**，任何 bug 都要在 `zend_vm_def.h` 里改再重新生成——巨大的调试成本。Issue [#16168](https://github.com/php/php-src/issues/16168)（Xcode 16 clang on macOS 15 crash）就是典型：每逢工具链大版本升级就要重跑一轮未定义行为的考古。另外 HYBRID 依赖 GCC 专有扩展，限制了编译器可移植性
- **换来**：在**不引入运行时编译/JIT 的前提下**拿到了接近 JIT 的热路径性能，且启动开销几乎为零。这是 PHP「无编译器」哲学下的最优解

**可迁移性**：中。「生成器生成 C + 特化 + 热路径内联」是通用技术（LuaJIT 更进一步直接生成机器码），但 GCC 全局寄存器扩展依赖是 PHP 特有的技术债。

#### 决策 6：把不变量放在数据结构层，而不是调用点

这是理解 PHP2Shell 根因的关键。

**问题**：独立研究者（core-jmp.org）判定 RCE 根因是「**数据结构不变量被破坏**」。

**代码证据**：`Zend/zend_hash.c:1271-1398` 的 `_zend_hash_index_add_or_update_i` 末尾：

```c
idx = ht->nNumUsed++;              // ← 分配新槽位，无条件递增
nIndex = h | ht->nTableMask;
p = ht->arData + idx;
Z_NEXT(p->val) = HT_HASH(ht, nIndex);
HT_HASH(ht, nIndex) = HT_IDX_TO_HASH(idx);
...
ht->nNumOfElements++;
p->h = h;
p->key = NULL;
if (flag & HASH_LOOKUP) { ZVAL_NULL(&p->val); }
else { ZVAL_COPY_VALUE(&p->val, pData); }
```

**微妙的不变量在这里**：`idx = ht->nNumUsed++` 分配槽位后**无条件递增 `nNumUsed`**，即使 `idx` 恰好是 0。而 `zend_hash_clean`（`Zend/zend_hash.c:2109+`）在非 packed 模式下遍历 `p = ht->arData; p < ht->arData + ht->nNumUsed`，**对每个非 `IS_UNDEF` 的 bucket 调 `pDestructor`**。

于是：**如果攻击者能让 `nNumUsed` 大于实际已初始化 bucket 数，且让 Bucket 0（或任何未初始化槽位）的残留字节呈现为一个「非 IS_UNDEF 的类型」，那么 `zend_hash_clean` 会对一块未初始化内存调用析构函数——而这个析构函数的指针来自残留字节。这就是从「内存残留」到「代码执行」的跃迁点。**

**所以 what**：PHP2Shell 不是一个「调用点忘了检查」的实现 bug，而是**三个设计决策的组合失效**：
- `zval` 的 value 与 type_info 分离（决策 1）
- HashTable 的 `nNumUsed` 语义不与实际初始化状态严格绑定（决策 2）
- ZendMM 不清零（决策 3）

**正确的修复方向**是在**不变量层**——让 `nNumUsed` 与实际初始化状态严格绑定，或让「未初始化 bucket」有明确哨兵表示（强制 `ZVAL_UNDEF`），使残留字节无法被解释为有效类型。**在调用点堵是治标。**

**可迁移性**：高（作为方法论）。「**把正确性保证放在数据结构的表示层，让残留/未初始化状态在类型上就不可区分**」是所有含 C 代码的系统都该学的。

#### 决策 7：opcache 序列化 AST 而非只缓存 opcode

**问题**：opcache 的目的是「跳过解析和编译」，但 PHP 的**语义分析不能全在编译期完成**——`include` 的路径依赖运行时、`include_once` 的去重依赖运行时状态、类的延迟加载与继承解析依赖执行顺序、**preloading 功能需要在共享内存里放完整的类定义**。

**方案**：`ext/opcache/zend_persist.c:171-227` 的 `zend_persist_ast` 递归遍历 AST 节点，`memdup` 到共享内存（`zend_shared_memdup`），并对 `ZEND_AST_ZVAL` / `ZEND_AST_CONSTANT` 递归持久化其 zval。

**AST 携带了 opcode 里没有的信息**：
- **源码行号**——`zend_ast` 的 `attr` 存 lineno
- **常量表达式**——PHP 8 允许常量表达式里用常量引用，AST 保留了「这是常量引用而非字面量」的信息，opcode 层已经折叠了
- **`ZEND_AST_OP_ARRAY`**——函数体的 AST 也被持久化，因为 **preloading** 需要在共享内存里放完整函数定义

**Trade-off**：
- **牺牲**：共享内存占用翻倍（AST + opcode 两份）、序列化/反序列化成本（每次进程启动要 mmap 并重建指针图）、一致性风险（AST 里的指针跨进程后需手工修补，这就是 `zend_persist.c` 里一堆 `ZEND_MAP_PTR_NEW` / `HT_SET_DATA_ADDR` 的来源）
- **换来**：**preloading 能力**（PHP 8.0+ 最重要的性能特性之一）、更快的 AST 重建、运行时可查询的语法树（`ast` 扩展、`Reflection`、静态分析工具的基础）

**额外一层**：`opcache.file_cache` 把编译产物写到**磁盘**并在重启后加载，`opcache.file_cache_only` 允许「只有 file cache 没有 SHM」的部署形态（容器化场景）。这是把 opcache 从「进程间共享」扩展到「**跨进程、跨容器**共享」。

**可迁移性**：高。「持久化 IR 而非只持久化 bytecode」是通用能力（Lua 5.4 bytecode dump、DuckDB 序列化 plan、Python 的 .pyc 同构）。**关键洞察是：IR 层保留了比 bytecode 更多的信息，因此能在恢复时做更多事。**

#### 决策 8：扩展机制 = `zend_module_entry` + Observer API 的双轨扩展点

**方案**：

1. **`zend_module_entry`**（`Zend/zend_modules.h:110-142`）：包含 `module_startup_func` / `request_startup_func` / `request_shutdown_func` / `post_deactivate_func` / `globals_ctor` / `deps`（模块依赖声明）/ `zend_api`（API 版本号，用于不兼容检查）。**依赖声明让扩展可以声明「我需要 PHP 8.2+ 且需要 ext/json」**，由引擎检查而非人工核对
2. **`zend_observer`**（`Zend/zend_observer.h`）：函数级 begin/end 钩子。**它的价值在于「不 hook 引擎内部结构」**——通过 `zend_function` 的 extension handler 槽工作，任何扩展都能注册
3. **`zend_execute_ex` / `zend_execute_internal`**（`Zend/zend_execute.h:33-34`）：执行器级替换点——历史上 Swoole / uopz / 调试器替换执行器的入口

**Trade-off**：
- **牺牲**：`zend_execute_ex` 这种「可替换整个执行器」的口子是双刃剑——它让第三方能做出 Swoole 这样的创新，但也让「引擎行为」难以统一和验证
- **换来**：**生态的创新速度不受引擎发布节奏限制**。这是 PHP 在「引擎 vs 生态」这个根本张力上的答案：**引擎提供受控的口子，生态在口子里自由发挥**

**可迁移性**：高。「稳定的模块 ABI + 分层钩子 + 一个受控的引擎替换口」是语言运行时的标准做法。

---

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | php-src | FrankenPHP | Swoole | RoadRunner | Node.js |
|------|---------|-----------|--------|------------|---------|
| Stars | 42,015 | 11,604 | 18,933 | 8,524 | 122,621 |
| 定位 | 语言运行时 + 标准库 | Go+Caddy 应用服务器 | PHP 协程并发扩展 | Go 进程管理器 | 跨语言异步运行时 |
| Web 份额 | **67.3%**（W3Techs） | 依托 PHP | 依托 PHP | 依托 PHP | ~4% |
| JIT | 可用（NTS） | **不可用**（worker 需 ZTS，ZTS 不支持 JIT） | **不可用**（需 ZTS） | 不可用 | V8 JIT 成熟 |
| 并发模型 | 同步 + Fiber + `Io\Poll` 原语 | 常驻 worker | 完整协程调度器 | 多进程 | 原生事件循环 |
| 语言兼容性 | 基准本身 | 完全兼容 | 完全兼容 | 完全兼容 | 不兼容 |
| 生命周期隔离 | 请求级隔离（最稳） | worker 跨请求复用（泄漏风险） | 进程级 | 进程级 | 进程级 |
| 扩展 ABI | 官方稳定 ABI | 官方 ABI | **深度 hook 引擎内部**（版本易失配） | 官方 ABI + PSR-7 | 不适用 |
| 迁移成本 | — | 中到高 | 高（需自建调度层） | 中（需写 worker 脚本） | 近乎零价值 |

### 差异化护城河

**信任护城河（最强）——27.7 年不破的语言契约。** PHP 8.x 的每一个 BC Break 都要走 RFC 的 2 周讨论 + 2 周投票 + 2/3 多数；`UPGRADING` 的 2,489 次改动和 `NEWS` 的 17,753 次改动是这个契约的成本证据。**没有第二个语言运行时能提供这种「可以放心升级」的保证**——这就是 WordPress 这类「装了十年不敢动」的 CMS 至今还活着的原因。

**生态护城河（次强）。** 24,386 个测试 + 71 个扩展目录（69 个实际扩展 + `ext/skeleton` 脚手架 + `ext/zend_test` 自测扩展）+ PIE/PECL 的扩展分发 + 全部主流 CMS/框架。**任何新运行时要替换 PHP，必须先替换这些。**

**技术护城河（最弱，但在改善）。** `Io\Poll` + `Time\Duration` + IR JIT 是实打实的投入，但 **JIT 默认关闭**意味着当前的技术优势对多数用户不可见。**PHP 的技术护城河是「在建的」，不是「已建的」。**

### 竞争风险

**最可能的替代者是「收编」而非「打败」。** 如果 8.7 的 `async_scheduler_abi` 落地，FrankenPHP 就变成「官方调度器的参考实现」，Swoole 的「有调度」这一核心卖点被压缩到引擎里。

**但真正的风险来自 PHP 之外。** Node.js 拿走新项目（TypeScript 生态），Go/Rust 拿走云原生新项目。**PHP 的风险不是被某个竞品打败，而是在新增项目中持续缺席**，最终变成一个只有存量维护者的社区。这个风险比任何技术竞品都大。

**Swoole 的具体风险**：如果 `async_scheduler_abi` 最终自带一个足够好用的协程调度器，它唯一的防线是「连接池、RPC、MQ、定时器等周边生态」——**而不是调度本身**。不过 RFC 名字里的「ABI」暗示 PHP 团队的意图是**定义契约让 Swoole 这类实现来填**，而不是取代 Swoole——如果执行得当，这对 Swoole 反而是好消息。

### 生态定位

**PHP 是「Web 存量基础设施的地基 + 新增 Web 项目的低门槛选项」。**

它**不是**「最快的运行时」，**不是**「最现代的语言」，**不是**「云原生的首选」；它**是**「全球 67% Web 的运行地基，一个 27 年承诺不破坏你代码的运行时，以及一个把复杂性外置到扩展和 SAPI 的、把『可替换性』作为核心产品属性的平台」。

在 php 组织版图里的位置是**物理基础**：RFC 决定语言、PIE 分发扩展、FrankenPHP 提供服务器形态，而 php-src 提供这一切赖以存在的那 186 万行 C。

---

## 套利机会分析

- **信息差**：**PHP 的技术前沿在中文圈几乎零曝光。** IR-JIT、`Io\Poll`、异步调度器 ABI 这三条线在中文技术社区里几乎没有讨论，而它们恰恰是 2026 年最值得关注的运行时工程实践。同时 arXiv 上检索「PHP JIT」零命中——**PHP 从无同行评审论文**，它的架构演进只以 RFC / PR / 博客的形式沉淀，这是信息稀缺的另一面。

- **技术借鉴**：
  - `Io\Poll` 的**「后端 vtable + 能力查询 + 扩展可实现句柄」三件套**可以直接搬到任何需要跨平台 I/O 多路复用的运行时（Python 的 `asyncio` 走的是完全一样的路——先有 selectors，再有 asyncio）
  - `Time\Duration` 的**类型化时长对象**可以消灭任何项目里的「超时传秒还是毫秒」类 bug
  - `AGENTS.md` 的**两条规则**可以直接抄到任何接受 AI agent 贡献的开源项目
  - **「默认关闭无法被编译器验证的加速器」**这条工程准则适用于所有动态代码生成组件

- **生态位**：PHP 补上的空白是「**在不破坏存量的前提下持续进化**」。这个位置在语言生态里是獨有的——Rust/Go 要你重写，Node 要你改范式，只有 PHP 承诺「你可以不升级，但升级也不会坏」。

- **趋势判断**：**后发优势明显。** HHVM 当年证明「PHP 引擎层可以被挑战」，直接催化了 PHP 8.0 的 JIT 转正；Swoole 证明了「PHP 可以做高并发」，直接催生了 8.6 的 `Io\Poll` 和 8.7 的调度器 RFC。**生态侧的每一次创新压力，最终都被引擎吸收。** 这是 PHP 30 年来反复上演的模式——而且正在同时发生两次（IR-JIT + 异步调度器）。

---

## 风险与不足

**1. 内存安全是最弱的一环（C+）。** 三个设计决策的组合失效 → 类型混淆 → RCE。缓解措施（debug poison、ASAN、12 个 OSS-Fuzz 目标）**只在 debug build 生效**，生产构建无残留检测。这是当前最重要的问题。

**2. 186 万行 C 的静态质量保证靠人工。** **没有 `.clang-format`，没有任何自动 linter/formatter 配置。** `CODING_STANDARDS.md`（12KB，细则到错误消息措辞）明确承认现状：「The code base does not yet fully follow it, but new features are going in that general direction」。在 C 项目里这可以理解，但在 PHP 的体量下是明显的工程缺口。

**3. `zend_vm_execute.h` 123,903 行不可读。** 任何 VM 层的 bug 都要在 `zend_vm_def.h` 里改再重新生成，调试成本巨大。HYBRID VM 依赖 GCC 专有扩展（全局寄存器变量），Clang/MSVC 退化到 `CALL`——**同一份源码在不同编译器下执行的是不同质量的代码**。

**4. 未定义行为的考古成本。** Issue [#16168](https://github.com/php/php-src/issues/16168) 明确指向「大量依赖未定义行为的 C 性能技巧」，每逢工具链大版本升级就要重跑一轮。2026 年 10 月的 PHP2Shell 之后，这类问题从「稳定性 bug」升级为「安全问题」。

**5. CI 矩阵分裂。** GitHub Actions（13 个 workflow）+ CircleCI（ARM / MySQL 8.4 / PostgreSQL 16）+ 自建基础设施三套并存，**且依赖服务（DB）的测试只在 CircleCI 侧配置**——存在覆盖盲区。

**6. `longjmp` 清理依赖全局假设，在长生命周期 worker 下是真实风险。** `zend_bailout` 的资源释放靠「每请求统一释放」这个前提，FrankenPHP 的 worker 模式（跨请求复用进程）正好打破这个前提。Issue [#8646](https://github.com/php/php-src/issues/8646)（class entry 实例内存泄漏）与 2026-10 的 CVE-2026-109619 **同根因**——**5 年内从 leak 升级到 RCE，是同一架构弱点的两次显形**。

**7. SAPI 生命周期契约在 SAPI 之间不一致。** `main/main.c:1973` 的注释直接写着：*"cgi, fpm and litespeed skip php_request_shutdown() when startup fails"*——**这行注释暴露了一个真实的、跨 SAPI 的生命周期不一致性**，也直接对应 Issue #10737。

**8. 依赖无版本锁定。** 147 个 `--with-*` / `--enable-*` 构建开关（分布在顶层 `configure.ac` 与各扩展的 `config.m4`）+ 35 处 `PKG_CHECK_MODULES` + 大量内嵌第三方库，换来了 tarball 免编译体验，代价是「同一份源码在不同发行版上行为不同」。

**9. 生态层面的单一最大风险：在新增项目中持续缺席。** 这比任何技术竞品都大，且难以用技术手段解决。

---

## 行动建议

### 如果你要用它

**选 PHP 的场景**：有大量存量 PHP 代码需要维护（WordPress/Drupal/Magento/Laravel 生态）；需要「改了行就能生效」的开发迭代；目标是共享主机或托管环境；团队里没有 Rust/Go 的人力；需要 CMS/框架的完整生态。

**别选 PHP 的场景**：新项目的云原生部署；重度并发 I/O 且不想自己搭调度层（先用 `Io\Poll` 或等 8.7）；CPU 密集且需要 JIT 收益（**默认拿不到**）；类型安全是硬需求。

**部署选型**：默认 **php-fpm + opcache**。FrankenPHP 的 worker 模式虽然吞吐更高，但有三个真实代价——**ZTS 意味着放弃 JIT**、静态属性跨请求泄漏、WordPress/MediaWiki 这类有大量全局可变状态的 CMS 经常直接崩。RoadRunner 是更保守的选择（保留标准部署形态，只换进程管理器），但它的 RPS +41.6% / P99 -29% 数字来自自己的 benchmark，需自行验证。

**务必注意的两件事**：
1. **JIT 默认是关的。** 想用得显式设置 `opcache.jit=tracing`（并确保 `opcache.jit_buffer_size` 非 0）。而且要有心理准备：JIT 是引擎里唯一不经 C 编译器验证的组件，Issue #7817 跨 5 个大版本仍 open。
2. **别依赖 `Io\Poll` 做并发。** 它是原语不是调度器（2026-03-15 合并，随 8.6.0 于 2026-11-17 首次发布），生产并发方案目前仍应走 Swoole 或等 8.7 的调度器 ABI。

### 如果你要学它

**按这个顺序读，比通读 186 万行高效得多**：

1. **`docs/source/core/data-structures/`** — zval / zend_string / reference-counting / fci-fcc / zend_constant 五个教程。**这是为 C 扩展作者写的数据结构教科书，全网罕见。** 先读完这五个，比读一万行 C 代码有用
2. **`Zend/zend_types.h`（1,633 行）** — zval / zend_string / zend_array / zend_object 的定义，含 ASCII 内存布局图。核心数据结构的全部取舍都在这里
3. **`Zend/zend_alloc.c`（4,158 行）** — 请求级内存池 + 池化分配器 + debug poison。理解「为什么 PHP 不需要 GC」从这里开始
4. **`Zend/zend_hash.c`（3,628 行）** — packed/hash 双模式 + `zend_hash_clean` 的不变量。**PHP2Shell 的起点**
5. **`Zend/README.md` + `Zend/zend_vm_gen.php`** — 生成器驱动的解释器。理解「可读性与性能如何兼得」
6. **`ext/opcache/jit/ir/ir.c` 的文件头 + `ir_gcm.c`** — sea-of-nodes 的实现。对照 Cliff Click 1995 年的论文读
7. **`main/poll/` + `ext/standard/io_poll.c`** — 跨平台 I/O 抽象的标准库化。**最容易直接迁移到你自己项目的部分**
8. **`AGENTS.md`（552 字节）** — 五分钟读完，收益比读一万行 C 高

**优先读文档，别先读代码。** PHP 的 `docs/` 质量超出同类项目水准（Sphinx 树、`docs/source/introduction/high-level-overview.rst` 甚至用 Haskell 的 `|>` 管道图解释编译流程）。

### 如果你要 fork 它

**不要 fork。** php-src 是全网极少数「fork 之后无法独立维护」的 C 项目：上游 152,113 次提交的速度、581 个 GA tag 的节奏、5 个并行支持分支——你的 fork 会在第一次大版本同步时死掉。

**真正值得 fork 的是模式，不是代码。**

可行的改进方向（按性价比排序）：

1. **给 php-src 提 `.clang-format` + CI lint 检查** — 这是上游 30 年没做、且几乎不可能自己推动的事，但任何下游都能在自己的构建里加。**低风险、高价值**
2. **在类型校验层做防御** — 参照「不变量应在表示层」的方法论，给 `Z_TYPE` 判断加统一的残留检测（而非在每个调用点堵）。上游目前的修复倾向是后者
3. **做 `Io\Poll` 的调度器实现** — RFC 名字叫 `async_scheduler_abi`，说明官方要的是**契约**。按这个契约实现一个调度器（哪怕只是 Swoole 的精简版），正是 8.7 想要的生态贡献形态
4. **写扩展侧的安全审计工具** — 专门检查「释放后残留被当作有效类型」的模式。`ext/opcache/jit/ir/` 和 `Zend/zend_hash.c` 是最值得扫的地方

**最务实的贡献方式**：走 RFC 流程。PHP 的贡献者文档明确写着「PR 面向最低受支持分支、RFC 实现面向 master、绝不能向 `PHP-x.y.z` 分支提 PR」，并且 `AGENTS.md` 要求开 PR 前先搜已有 PR（含 closed）。**在这个仓库里，先搜索、再讨论、最后写代码。**

---

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | https://deepwiki.com/php/php-src （已收录，Published 2026-05-10） |
| Zread.ai | https://zread.ai/php/php-src （未确认收录：直连 504 / Cloudflare 403） |
| 关联论文 | 无 —— arXiv 检索「PHP JIT」零命中。PHP 的 IR-JIT、`Io\Poll`、调度器 ABI 全部只以 RFC / PR / 博客沉淀，**从无同行评审论文** |
| 在线 Demo | https://3v4l.org/ （多版本 PHP 在线执行器）；https://www.php.net/manual/en/ （官方手册） |
| RFC 流程 | https://wiki.php.net/rfc 、投票规则 https://wiki.php.net/rfc/voting |
| I/O 轮询 RFC | https://wiki.php.net/rfc/poll_api （`Io\Poll`，2026-03-15 合并，随 8.6.0 发布） |
| 调度器 RFC | https://wiki.php.net/rfc/async_scheduler_abi （2026-07-23 提案，目标 8.7） |
| 架构阅读 | https://opendeep.wiki/php/php-src/ ；Nikita Popov https://npopov.com/ ；Dmitry Stogov https://www.stogoph.com/ |
| 独立深度分析 | [Picking apart PHP2Shell](https://core-jmp.org/?p=6090)（PHP2Shell 根因解剖 + 6 条架构批评）· [Every Road Around the Zend Engine](https://laravel-news.com/link/19431)（偏离 canonical pipeline 的项目谱系） |

---

## 附：本次分析中最值得记住的 5 个判断

1. **`zend_array` 是 PHP2Shell 的根因容器**——因为它是**唯一**同时具备「类型与值分离的 zval 槽位」「`nNumUsed` 与实际初始化状态不严格绑定」「释放后残留不被清零」三个特征的数据结构。`zend_hash.c:1380` 的 `idx = ht->nNumUsed++` 无条件递增计数，是这个链条的起点。

2. **ZendMM 不清零是一个正确的性能决策，被安全缺陷放大**——换来的是小对象分配的 3-5 条指令路径，付出的是「释放后残留可被解释为有效类型」的系统性风险。正确的修复方向是**在类型校验层 / 不变量层**，不是在调用点。

3. **一个被广泛误传的事实：PHP 的 JIT 从未真正默认开启过。** 8.0–8.3 的配置是 `opcache.jit=tracing` + `opcache.jit_buffer_size=0`——**0 字节的缓冲区意味着 JIT 从未运行**。PHP 8.4 的 UPGRADING 写得明明白白：*"This does not affect the default behavior, the JIT is still disabled by default. However, it is now disabled through the opcache.jit setting, rather than opcache.jit_buffer_size."* 8.4 同时把 buffer 提到 64M，让「手动开启」真正可用。所以 8.4 不是「关掉了 JIT」，而是**把一个一直误导人的配置说清楚了**。而 `opcache.jit=disable` 之所以是**长期架构定位而非临时措施**，理由有三：8.4 的 IR JIT 与 8.0–8.3 的 tracing JIT 是完全不同的实现（19,900 行 C，复杂度高一个数量级）；JIT 是引擎里唯一不经 C 编译器验证的组件；Issue #7817 跨 5 个大版本、两次 JIT 架构重写仍 open，证明正确性问题是结构性的。

4. **`Io\Poll` 的意义不在于它现在能做什么，而在于它宣告了 php-src 的路线**——2026-03-15 合并 `Io\Poll`（RFC: wiki.php.net/rfc/poll_api）+ `Time\Duration`，2026-07 提出 `async_scheduler_abi` RFC 指向 8.7。**PHP 正在把「异步」从生态侧（Swoole）收归到引擎侧（标准库原语 + ABI 契约）**，而且路线是「先提供原语和契约，不强行内置完整调度器」——**这个克制本身值得学习**。

5. **`AGENTS.md` 是这个仓库最值得其他项目抄的东西**——552 字节，两条规则，精准覆盖「AI agent 重复劳动」和「AI agent 破坏漏洞披露流程」这两个最高频失败模式。**在一个 186 万行 C 的项目里承认 AI agent 会来，并且提前定义它们的边界，比假装它们不存在要成熟得多。**
