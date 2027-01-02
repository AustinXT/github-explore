# GitHub 推荐：抢回被老黄焊死的算力：10k star 的 UEFI 逆向工程

> GitHub: https://github.com/physicsdolphin/nv-uefi-unlocker

## 一句话总结

一个清华学生用 2 个月、17.6 万行 Rust 在显卡驱动加载前的 UEFI 阶段**劫持原厂签名固件自己的指令**，把 NVIDIA 用熔丝和特权门焊死的 Tensor 算力与 SM 核心重新打开——而且它连「我的工具到底有没有罪」都能用**零写负控实验**给出证据级回答。

## 值得关注的理由

- **第一，它回答了一个所有人都在问但没人能量化的问题。** NVIDIA 把消费级 GeForce 的算力单元在硅片引导协议层锁死（TPC/GPC 数量、Tensor 半速、Quadro 图形路径、BAR1 上限），官方驱动加载后**无法**恢复——这些开关要么在熔丝层不可逆，要么受 PLM（Privilege Level Mask）硬件门保护，主机写过去会被静默丢弃。这个项目在 DXE 阶段抢在驱动之前，让**原厂已签名的固件自己**去写这些门，签名从未被骗。GTX 1650 的 TU106 从 14 SM 开到 36 SM（CUDA 核心 +157%），RTX 4080 从 76 SM 开到 80 SM。

- **第二，它把「解锁」从玄学变成了有分类、有读回、有判词的可判定问题。** 很多卡开不了核，是因为被「熔丝型禁用」而不是「可覆盖型禁用」，理论上零收益，但事前谁也不知道。这个项目用 `ssdiag` 的 `[OFF]`（可回收）/ `[DEF]`（熔丝缺陷，不可回收）二分法给出事前判定工具——把不可知的希望变成可知的概率。

- **第三，它真正稀缺的不是代码，是方法论。** 10k star 和 176k 行代码可以抄，但 200+ 份实测证据档案、22KB 的 `AGENTS.md` AI 代理任务书、「读回是唯一成功判据」这条编译进代码结构的宪法、以及一套完整的故障归因实验设计（零写负控 + 单元素消融阶梯 + 复位域金丝雀）——这些是几千小时实机工作换来的知识资产。

## 项目展示

![开核能力表 — 全系显卡理论解锁能力对照](https://raw.githubusercontent.com/physicsdolphin/nv-uefi-unlocker/main/docs/tools/unlock-capability.png)

*开核能力总表：哪张卡能开、开多少，是全项目最核心的「这是什么」图*

![理论解锁上限天梯图 — GTX 9 至 RTX 50 各代算力上限阶梯](https://raw.githubusercontent.com/physicsdolphin/nv-uefi-unlocker/main/docs/tools/tflops-ceiling.svg)

*官方 GitHub Pages 的「天梯图」：把每一代卡的出厂算力与理论解锁上限并排列出*

![GTX 1650 社区复现截图 — 14→36 SM / Tensor 从死到活](https://raw.githubusercontent.com/physicsdolphin/nv-uefi-unlocker/main/docs/evidence/bilibili-2026-11-02/322392362704-2.png)

*GTX 1650 解锁成满血 TU106 的终端读回记录*

![RTX 3080 10GB UNLOCKED 社区复现截图](https://raw.githubusercontent.com/physicsdolphin/nv-uefi-unlocker/main/docs/evidence/bilibili-2026-11-02/318661261937-1.png)

*社区报告的 RTX 3060 12GB FP16/BF16 解锁前后对比，附带生图吞吐 +62~75%*

- [项目演示视频 BV1d6xN66ECM](https://www.bilibili.com/video/BV1d6xN66ECM/) — 社区反馈的主要来源，22 张复现截图均采集自该视频评论区
- [理论解锁上限天梯图（交互版）](https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html) — 覆盖 GTX 9–RTX 50 桌面/笔记本/pro/数据中心，中英可切换

## 项目画像

| 维度 | 数据 |
|------|------|
| GitHub | https://github.com/physicsdolphin/nv-uefi-unlocker |
| Star / Fork | 10,054 / 667（订阅者 53） |
| 代码行数 | 176,084 行（Rust 65.1%、Python 17.5%、JSON 13.9%、PowerShell 1.6%、Shell 1.5%）；注释 239,741 行，代码/注释比 1:1.36 |
| 项目年龄 | 2.2 个月（2026-10-26 首次提交，2027-01-02 仍在提交） |
| 开发阶段 | 密集开发（68 天 1,678 次 commit，日均约 25 次；58 个 tag、56 个 release） |
| 贡献模式 | 独立开发为主（48 位贡献者，主作者 1,437 次提交、占比 89.3%，第二名仅 23 次） |
| 热度定位 | 大众热门（10k star / 667 fork / 2.2 月龄，硬件工具类项目的异常增速） |
| 质量评级 | 代码[优秀] 文档[优秀] 测试[充分] |

## 作者视角：为什么存在这个项目

### 创始人/作者背景

作者 physicsdolphin（Dolphin's Aquarium），公司挂 Tsinghua University，位置北京，账号年龄 5.2 年。README 自述「本项目是与同学一起进行的学生兴趣研究」——**这是个学生项目，但作者不是新手**：他自述经手过累计超过数百块 NVIDIA 显卡的魔改、超频、维修与运维（含大量矿卡与魔改卡），个人博客 `aquarium.skyw.top` 的内容是服务器拓扑、NVIDIA GPU 超频、Hyper-V GPU-PV 虚拟化——与本项目的技术栈严丝合缝。

最关键的信号是他的**仓库结构**：13 个公开仓库里有 9 个是 fork 或同赛道派生工具（OmniProg-rs、nvapi-rs fork、E5V3-TurboEdge-unlocker、gpu-unlock-ada fork、turing-unlock fork 等）。这说明他的日常工作流是「clone 上游 → 读源码 → **行为级重实现**」，而不是从零造轮子——这与 `docs/credits.md` 里逐仓逐人致谢、精确说明「取了什么方法学、没复制什么代码」的写法一脉相承。

### 问题判断

**技术判断的精准度是这门手艺的核心。** 作者没有选择「改装 BIOS」或「刷 VBIOS」这类一次性、不可逆、失败即砖的路线，而是精确地识别出唯一的时窗与唯一的权限路径：

- **时窗**：解锁必须在驱动加载**之前**完成，否则 NVIDIA 驱动初始化会重写状态。这就是 Linux kmod 路线（gpu-unlock 系）永远做不到核心回收的根本原因——kmod 必须等驱动加载后才能绑定。
- **权限**：越过 PLM 门的唯一路径是**复用原厂签名镜像自己的指令**（ROP：让 booter 的 DMEM 栈被溢出覆盖后，用 booter 自己的 gadget 链替我们写 PLM）。签名从未被骗——被签名搬运的是**长度**而非代码，被溢出的是数据而非代码区。

**时机为什么是现在**：**两个独立的技术前提在 2026 年底同时成熟**。一是 Ada（AD102/AD107）的 PLM 门机制第一次有了社区验证的解锁载具（gpu-unlock-ada 打通 40 系），使「Windows 侧复刻」从不可能变为可能；二是 Turing 的 fuse-shadow 路径被实机证明（TU106 40HX 34→36 SM），把「开核」从理论变成可复制目标。

### 解法哲学

作者在 `AGENTS.md` 里写了一份**不可协商的「安全宪法」10 条**，其中三条直接决定了架构：

1. **读回是唯一成功判据**——状态码 0、返回 SUCCESS、自检输出**一律不算执行证明**。这条不是写在文档里让人自觉，而是编译进代码结构：唯一的写入口 `gpu_write_verified(gpu, off, v)` 写完立刻读，不一致直接 `Err("write did not stick")`。
2. **STOP/异常后同会话绝不重试**——失败后必须完全断电正常引导。代码里所有失败路径统一收敛到一条「canonical failure unwind」，错误信息显式写着「power off completely to retry, do NOT retry in this session」。
3. **先 mock 后真机**——行为级模拟器是宪法强制的前置门，不是可选的测试设施。

**对比竞品，作者明确选择了不做什么**：不做 Linux kmod、不做常驻引导项（不动 NVRAM BootOrder）、永不覆写 ESP 任何文件、不做 BIOS/UEFI 修改、**不支持 Blackwell**（引导链没有 SEC2 阶段，Ada/Ampere 的「签名 booter 栈溢出→ROP」载具不存在；解 FMC 的 MD5-IV 置换族 `16!` 全搜 × 两种容器 × 五种模式**零命中**，已穷尽一条路线后明确放弃并写成只读面）、不支持 Pascal 及更早 / GA100 / Hopper。

还有一条极其克制的方法论值得单独拎出来：**「AI 产出不享受任何默认信任」**——「与所有代码相同，AI 产出不享受任何默认信任……这条规则对人类与 AI 写的每一行代码一视同仁」。在一个 AI 辅助编程泛滥的当下，这条自我约束相当罕见。

### 战略意图

**这是基础设施，不是消费产品。** 项目本体是研究/工具载体，真正的「产品」是证据库（`docs/evidence/` 下 200+ 归档目录，每条结论挂 issue 号可交叉验证）与四语言 README 构成的社群传播面。

**商业化意图基本没有**。唯一露出的商业触点是面向 maker 的一键安装 offer 与 README 的「让 Agent 帮忙部署」（`AGENTS.deploy.md`）——本质是降低部署门槛以扩大用户基数，不是变现。GPL-2.0-only 也排除了闭源 SaaS 路径。

**但它刻意分权**：`tools/{ssdiag, falcgen, pe-sbat}` 三个 crate 从根 workspace 脱离（各自空 `[workspace]` 表、独立 `Cargo.lock`、独立版本号 ssdiag v0.9.16 / falcgen v0.3.4 / pe-sbat v0.1.0）。理由很实在——它们的用户群（Windows 运维者 vs 固件研究者）和发布阻塞关系不同，用同一把锁会互相拖累。

## 核心价值提炼

### 创新之处

按新颖度 × 实用性排序：

**1. 零写负控 + 单元素消融阶梯（新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5）**

这是整个项目**方法论成熟度的最高点**。背景：交棒挂起在多台无关主板上复现，唯一共同嫌疑是工具本身——但既有的所有「零写」对照（只读构建、ESC 中止、dry-run 文件）都**整段跳过**了外科流程，压根无法区分「被解锁的 GPU 活状态毒化了交棒」和「我们的 UEFI 外科毒化了交棒」。

作者的做法是设计 `tx-agitate-only`：**完整跑一遍外科流程**（同顺序、同尺寸、同控制台动作），但对 GPU 一个字节都不写。连错误路径上的紧急 FLR 都禁止（「an FLR here would violate the control's own contract」），但**配置空间手术照跑**（「config-space surgery still runs: that is the point, it is part of the surgery」）。再配上六档 `AgitateStage` 消融阶梯（Full / NoBridgeBme / NoEndpointCommand / NoDma / DisconnectOnly / NoDisconnect），每档**只拿掉一个元素**，档位名即被拿掉的元素。

最精妙的一处推论在 `NoDisconnect` 档：native-GOP 重建必须**与断连一起拿掉**——「a rebuild StartImage would tear bindings back down, silently reintroducing the call path the arm holds out」（重建会重新拆掉绑定，反而把被测路径偷偷放回来）。

**2. 第一性原理 ROP 载荷生成器 falcgen（新颖度 5/5 · 实用性 4/5 · 可迁移性 3/5）**

社区流传的 V67 载荷是黑盒 blob，每换一颗 die 就要重做一遍逆向。falcgen 把它降级成**参数化的语法生成器**，三层解耦：

- **解码层**：位置无关的 fuc5 解码器（envytools 语义的 Rust 转写），关键性质是「解码结果只取决于该偏移处的字节和绝对位置，**从不取决于周围的指令**」——位置无关覆盖了 mid-entry 偏移，这正是原 Python 原型漏掉编码的地方。
- **扫描层**：gadget 扫描器不是找「像 gadget 的字节序列」，而是找**语义等价物**——沿控制流路径累积语义标签（`MmioWrite` / `DmemStore` / `DmemLoad` / `ParkSelf` / `Ret`），要求「MMIO 写 + DMEM 存 + 弹出返回」同时成立。
- **合成层**：V67 帧语法被还原成显式参数表（`Geometry`），每颗 die 一套。`synth` 是纯函数，所以 golden 用**载荷摘要**钉——TU102 `b0ec9029…` / GA102 `2a0aa1f8…` / AD102 `44c36b2d…` 三个金标可逐字节复现，而载荷本体**永不入库**。

意义在于：「砸哪扇门」从此从逆向工程变成了**参数化问题**（`docs/gate-inventory.md` 逐门列收益与「砸烂边界」八条）。

**3. 复位域金丝雀（新颖度 4/5 · 实用性 5/5 · 可迁移性 4/5）**

交棒挂起时要区分「全芯片复位（rail-off）」「FLR/SBR 级复位」「只是一次普通寄存器写」——三者责任方完全不同。作者在**最后一次有意复位之后、控制台重建之前**，往 PBUS 软件暂存块写两个带 issue 号的魔数（`0x0164c0de` / `0x0165cafe`，注释明说「so a value found in a report is unmistakably ours and not a VBIOS leftover」）。选址讲究：避开开源驱动写入的索引 `0x1E`、避开 Blackwell 的 `0x2D/0x37`，且必须落在复位域内。

后续读回用五态判定归因：**AON（FEAT） 死 = rail-off 全芯片复位；暂存死而 AON 完好 = FLR/SBR 级复位；两者都活 = 没有复位，写者只是一次普通寄存器写。** 时序是关键——金丝雀必须布设在最后复位**之后**、控制台重建**之前**，这样 POST-GOP 和 OS 内的读回测的是**我们没做的**那些 actor。

**4. 跨阶段判词防分叉（新颖度 3/5 · 实用性 4/5 · 可迁移性 4/5）**

ReBAR 的成败取决于平台窗口，而如果 EFI 侧和 Windows 侧各算各的，就会出现「预检说行，进了 Windows 才 Code 43」。作者的做法是让 `reswin` 这个 no_std + `forbid(unsafe_code)` 的纯函数规划器**同时**跑在预启动（`loader/src/platform.rs`）和运行中（`tools/ssdiag/main.rs`，注释明写「ReBAR ceiling computed by the **same** `reswin` planner the loader runs」）。收敛的是「怎么判」，不是「读什么」。

**5. 可失败的清理路径（新颖度 4/5 · 实用性 5/5 · 可迁移性 5/5）**

模拟器里 DMA 释放**可以失败**，注释写明了原因：「makes the unwind phase genuinely fallible (issue #22: the drain loop previously could not fail, so the 'unwind' phase error was **unproducible** and t18 was a **tautology**）」——即测试断言一个不可达的路径等于无效测试。作者识别并修掉了这个同义反复测试。

**6. 坏值分桶（新颖度 3/5 · 实用性 4/5 · 可迁移性 4/5）**

读回 NVIDIA 寄存器得到垃圾值时，不是笼统报「不可读」，而是分桶：`0xBADF5040` = 特权违规（PLM 挡了）、`0xBADF1100` = 未解码、`0xBADF20xx` = floorswept（物理不存在）。更妙的是显式豁免——secure 页面 NS 读回返回 scrub 模式是**观察**不是**判决**（「field-proven on success machines - not a verdict」），因为已知成功机器也这样。

### 可复用的模式与技巧

以下 14 条与显卡、固件、逆向**完全无关**，是通用工程方法论：

1. **零写负控**：完整执行可疑流程但对目标设备零写，用以证明「是环境还是工具」。适用：固件事务、驱动加载、数据库迁移、浏览器渲染管线。
2. **单元素消融阶梯**：每档实验只拿掉一个元素，档位名即被拿掉的元素；拿掉 A 时必须同时拿掉依赖 A 的 B。适用：黑盒故障归因、性能瓶颈定位。
3. **写后读回为唯一判据**：写完立刻读、不一致即失败，并用唯一入口函数强制，杜绝「忘了读回」的分支。适用：任何对不可靠设备/介质的写操作。
4. **编译期能力门控**：把危险路径用 feature flag 物理切除，默认发行二进制**不可能**触发。CI 用退出码编码期望（只读=2 / diag=3 / tx=0）。适用：固件、CLI 工具、库的分级发布。
5. **坏值分桶**：把读回的垃圾值按来源分类，而不是一律报「不可读」。
6. **复位域金丝雀**：在故意复位之后写标记，用谁清掉了标记来归因复位级别。
7. **可回收/不可回收二分 + 未知落入保守侧**：硬件禁用按「能否回收」分类，保护信息不可读时不计入候选（fail-closed）。
8. **跨阶段共用决策内核**：预启动与运行时跑同一份纯函数规划器，避免判词分叉。
9. **可失败的清理路径**：让 rollback/unwind 本身可失败并被测试，否则相关测试是同义反复。
10. **纯逻辑文件 `#[path]` 直引入测试**：loader 只能编到 `x86_64-unknown-uefi` 没有测试环境，于是把纯逻辑文件用 `#[path]` 逐字 include 进测试——保证**被测的就是设备上跑的那份字节**。
11. **资产纪律**：产物不入库、只入**摘要**；输入钉 SHA-256 从官方源本地再生；**容器可换但内容哈希不可换**。
12. **证据即提交**：每条结论挂 issue 号、原始日志与 dump 以 `-text` 逐字节归档进 git。
13. **任务书式 Agent 文档**：AGENTS.md 写角色、宪法、事实库、里程碑验收判据、已知坑，而不是写设计。
14. **行为移植而非代码复制**：跨语言复用时头注释注明来源与「取了什么方法学、没复制什么代码」，保留 quirk 1:1 但独立实现。

### 关键设计决策

**决策 1：把「读回是唯一成功判据」编译进代码结构，而不是写进文档让人自觉**
- 问题：固件事务里状态码 0 / 返回 SUCCESS / 自检输出都可能骗人，靠代码评审守不住。
- 方案：唯一写入口 `gpu_write_verified()` 写完立刻读，不一致直接 `Err`。
- Trade-off：每个写点都要手写读回断言，`tx.rs` 6,098 行里大量是 readback 打印，代码冗长。
- 收益：失败点可归因——出问题时日志里第一个 readback mismatch 就是现场。
- 可迁移性：**高**。

**决策 2：用编译期 feature gate 把写路径从默认发行二进制里物理切除**
- 问题：宪法要求「M1 前零写」「写操作分级门控」，若写路径默认编入，一个只读采样构建就可能意外写卡。
- 方案：`tx.rs` 全部内容包在 `#[cfg(feature = "tx")]` 下，三个构建别名（只读 / diag / tx），CI 用 `check_efi.py` 的退出码守门。
- Trade-off：三个变体要分别验证，CI 多几道门。
- 收益：**默认制品在物理上无法写 GPU**。
- 可迁移性：**高**。

**决策 3：失败路径统一收敛到一条可失败、可测的 unwind**
- 问题：固件事务有 40+ 个失败点（`TxError` 15+ 变体），每条路径各自写回滚必然漏。
- 方案：所有失败收敛到同一 unwind（恢复 stock 签名 → 释放 DMA → 恢复桥 BME → 决定是否 FLR），并区分三种终局：`EWarm`（未写即止，「nothing to undo」）、`EClaimFailed`（skip-class，禁 FLR 与 native-GOP 恢复）、`ESpinTolerated`（booter 卡住但读回证明 PLM 写已落地 → **跳过紧急 FLR**，让解锁状态活过交棒）。
- Trade-off：统一 unwind 牺牲了针对单一故障的精细恢复。
- 收益：**任何失败都留下同样可诊断的状态**。
- 可迁移性：**高**。

**决策 4：三个共享库零依赖 + no_std**
- 问题：`romcore` / `txini` / `reswin` 要同时在 EFI 侧（无文件系统、无 `std::time`）和主机测试侧跑，且字节级一致。
- 方案：三个 crate 的 `[dependencies]` **完全为空**，`reswin` 额外 `#![forbid(unsafe_code)]`（「平台窗口规划算错就是 Code 43/Code 12，用类型系统保证没有 UB」）。`deny.toml` 配合 `[bans] multiple-versions = "deny"`（禁止同一 crate 多版本共存）与 `[sources] unknown-git = "deny"` + `allow-git = []`（**完全禁止非 crates.io 的 git 依赖**）。
- Trade-off：手写实现有 bug 风险。
- 收益：**依赖树为空**（供应链攻击面为零）+ **主机与设备走同一条代码路径**。
- 可迁移性：**高**。

**决策 5：资产纪律的代码落地**
- 问题：NVIDIA 固件不能进 Git（版权 + 体积 + 分发风险），但不能因此降低可复现性。
- 方案：`assets/src/manifest.rs` 钉死官方源包 `NVIDIA-kernel-module-source-610.43.03.tar.xz` 的 SHA-256、GSP 镜像哈希、派生产物哈希、V67 载荷哈希；宪法原话是「当一个钉住的下载失败时**不得**换用其他版本」。更有意思的是 issue #212 的处理：CachyOS 只保留 3 版本滚动窗口，于是引入官方回滚归档作为「永久级」传输，但**接受条件是容器解出的内层 ELF 哈希对得上，而不是容器哈希对上**。
- Trade-off：断网/包下架时工具不可用（#212 就是这么发生的）。
- 收益：**任何人都能逐字节复现载荷，且仓库里没有一个字节的 NVIDIA 固件**。
- 可迁移性：**高**。

**决策 6：身份钉死用 PROM 窗口 SHA-256，且两次独立读必须一致**
- 方案：测 BAR0+0x300000 处 1 MiB PROM 窗口的 SHA-256。默认不启用（实测 >128 KiB 走读在 TU106 上净负），走可选注册；`stable_digest` 做**两次独立读**，`(first == second).then_some(first)`，严格两次不循环。代码注释还诚实地划清了强度边界：「a matching PCI id + byte-identical PROM on a different physical card is indistinguishable by this scheme - it pins 'this exact ROM image', **nothing stronger**」。
- 可迁移性：**高**。

**决策 7：`.gitattributes` 标 `-text` 让证据文件跨平台逐字节一致**
- 问题：Git 默认文本处理会在 Windows 上把 CRLF 转换，改变哈希——而证据归档是本项目的核心资产。
- 方案：`docs/evidence/** -text`、`*.log -text`、`*.dump -text`、`*.jsonl -text`；`-text` 告诉 Git「把这个文件当二进制，不做任何行尾转换」；同时 `*.sh text eol=lf` 显式把 shell 脚本钉成 LF。
- 收益：**跨平台逐字节一致，证据哈希可比**。
- 可迁移性：**高**。

**决策 8：`tools/pe-sbat` —— 原生 PE 补节，零外部依赖**
- 问题：Secure Boot 路线要求 loader 带合法 `.sbat` 节，而原链路是「Windows → 原生解析 PE → **WSL: objdump/objcopy 补 .sbat** → Windows: signtool 签名」——**Windows 用户只为补一个 PE 节就要装 WSL + binutils**。
- 方案：纯 Rust CLI 做 PE32/PE32+ 只读解析、只追加一个 `.sbat` 节、输出自校验、确定性输出（不写时间戳不写随机数）。
- 收益：跨平台零依赖 + 把「PE 头改写」这种安全敏感操作**集中到一个可审计、可测试、可拒绝坏输入的小工具**。
- 可迁移性：**高**。

**决策 9：`AGENTS.md` 作为给 AI 开发代理的任务书**
- 22KB，§0 角色与使命、§1 安全宪法 10 条、§2 为何是 UEFI 的技术论证、§3 硬件目标档案 + 寄存器速查表（BAR0 偏移级，如 `FEAT_OVR_PLM 0x00823804`）、§4 参考仓库地图 + 必读顺序（「预计 2–3 天，**别跳**」）、§5 技术栈定稿（「**勿另起炉灶**」）、§6 里程碑 M0–M5（每步含工期/验收判据/风险/回滚）、§7 关键事实库、§8 环境自检、§9 已知坑 8 条（「**前人踩过，别重蹈**」）、§10 工作节奏与门控、§11 交付物定义。另有 `AGENTS.deploy.md` 第一句就划边界：「Deploy the existing tool for the user's GPU; **do not turn deployment into firmware development**」。
- 收益：**任何代理/人都能按同一套判据干活**。
- 可迁移性：**高**。

## 竞品格局与定位

### 竞品对比矩阵

| 维度 | nv-uefi-unlocker | gpu-unlock (Zagitta) | gpu-unlock-ada | AD103_win_unlocker | windows-GPU-UNLOCK |
|------|-----------------|---------------------|-----------------|---------------------|---------------------|
| 形态 | UEFI EFI 应用（Windows/Linux/Hackintosh 通吃） | Linux 内核模块 | Linux 内核模块 | Windows UEFI loader（HuggingFace 分发） | Windows UEFI 三引导路 |
| 解锁时机 | 驱动加载**前**（DXE 阶段） | 驱动加载后绑定 | 驱动加载后绑定 | 驱动加载前 | 驱动加载前 |
| TPC/GPC 核心回收 | ✅ TU106 14→36 SM、4080 76→80 SM | ❌ | ❌ | ❌ | ❌ |
| 芯片族覆盖 | TU10x/TU11x/GA10x/AD10x + CMP 40HX/50HX + Pascal 研究线 | GA10x | AD10x | AD103 单卡 | GA10x 多 SKU |
| 笔记本支持 | ✅ AD107/GA107/28e0/28e3 | ❌ | ❌ | ❌ | ❌ |
| 资产策略 | 固件绝不入库，钉 SHA-256 本地再生 | 源码 kmod | 源码 kmod | ❌ 分发 EFI + 载荷二进制 | 部分分发 |
| 证据归档 | ✅ 200+ evidence 目录，逐条挂 issue 号 | 无归档体系 | 无 | 文档少 | 兼容流水线 |
| 上手成本 | 高（做 U 盘 + 每次冷启动重放 + 配置体系） | 低（装包重启） | 低 | 低（下载即用） | 中 |
| 免 U 盘 | ❌ | ✅ | ✅ | ❌ | ✅（内置 ESP F8 headless） |
| 多卡 | 部分（竞品 KohakUnlock 有 NCCL 实证） | ✅ | ✅ | ❌ | ❌ |
| Star | 10,054 | 数千级 | 千级 | 非 GitHub | ~1,465 |

### 差异化护城河

**技术护城河 + 信任护城河**为主，**生态护城河最弱**。

- **技术护城河**在资产可复现性（钉 SHA-256 从官方包再生，别人做不到或不敢做）、载荷生成的第一性原理化（falcgen 把黑盒 blob 变成参数化语法）、证据归档规模（200+ 目录）、失败归因工具链（金丝雀 + 零写负控 + 消融阶梯）。
- **信任护城河是本项目最独特的一张牌**：「固件绝不入库、绝不分发」+ GPL-2.0-only + 「AI 产出不享受默认信任」（对人类与 AI 一视同仁）+ 每条结论挂 issue 可交叉验证。这在「分发 EFI 二进制的竞品」面前是**结构性优势**——竞品没法在不改资产政策的情况下追平。
- **生态护城河最弱**：Discord 社区、发行版打包、Wiki 导航都不如竞品；贡献者高度集中（主作者 89.3%），巴士因子约等于 1。

### 竞争风险

- **最可能被替代的路径**：若某个 Linux 发行版或社区把「pre-driver 时窗」做成内核侧的通用机制（Linux 有 initramfs 天然时窗，可通过 `initcall` 抢占把解锁提前），gpu-unlock 路线会吃掉大部分非硬核用户——毕竟它的上手成本是「装个包重启」。
- **windows-GPU-UNLOCK 若补上多卡 + 文档 + 开核**，会拿走「最省事」的塔基。
- **gpu-unlock-ada 若扩到多代际**，会拿走「40 系」这一格。
- **Blackwell 若被后续 PL3 执行原语打开**（当前被判定「等待 PL3 执行原语」），本仓的 50 系只读面需要重估——这属于技术路线风险而非竞品风险。
- 反过来，**本仓最难被替代的部分恰好是最难被抄袭的部分**：资产纪律 + 证据库 + 负控方法论都需要几千小时的实机工作才能积累，不是功能对照能追平的。

### 生态定位

**细分市场，但正在快速收敛。** 四条路线（Linux kmod / Windows UEFI / CMP 矿卡链 / 平台侧 BAR1）此前各有领地，本仓通过统一 GPL-2.0-only 事务框架 + TPC/GPC 核心回收这一独家能力，正在做整合者角色。**但真正的第一名还没有**——每个竞品都守着一块自留地（多卡 NCCL / 免 U 盘 / 特定 SKU）。

它真正的生态位不是「又一个 unlocker」，而是**NVIDIA 硬件能力边界的公共知识库**。同时扮演三个角色：①可执行工具（U 盘 EFI）；②只读诊断平台（`ssdiag` 已被社区当作通用 GPU 状态读取器，`ssdiag --ovr-race` 是 40 系唯一的系统内 OVR 路径）；③文档与证据仓库（`docs/evidence/` 与逐仓逐人致谢的 `docs/credits.md` 使它在社区中扮演**方法论仲裁者**的角色）。

本仓自己维护了一份 **28 仓同行全景对照**（`docs/archive/peer-landscape-2026-11.md`），逐仓记录载具类型、实机 ID、证据等级、冷态守卫、多卡/笔记本支持、文档与分发方式——它把「同类竞品」当成一个需要持续维护的知识库而非静态列表，这份文档本身的价值可能高于代码。

## 套利机会分析

- **信息差**：**关注度层面已无套利空间**——10k star 意味着关注度已被充分定价。但真正的信息富矿在 star 之外：`docs/` 里的 60+ 篇逆向笔记与 `docs/evidence/` 的 200+ 份实测档案极少有人读；`docs/open-questions.md`（按关闭成本排序的开放问题清单，每条附「关闭路径」）和 `docs/gate-inventory.md`（除 SS0/SS1 外还有哪些 PLM 门可砸、收益与砸烂边界八条）是全项目最高密度的可操作信息。
- **技术借鉴**：本报告列出的 14 条模式中至少 8 条与硬件无关，可直接迁移到任意「对不可靠目标做写操作」或「黑盒故障归因」场景。最值得先看的是零写负控与消融阶梯（对应 issue #286）、可失败的 unwind 路径、跨阶段共用决策内核。
- **生态位**：填补了「Windows/UEFI 侧 + 核心回收 + 证据归档」三点的空白——竞品要么只有前两点、要么只有后两点。
- **趋势判断**：项目年龄仅 2.2 个月、仍处密集开发期（近 30 天 576 次 commit），Pascal 研究线刚开辟（11 篇 `pascal-gp104-*.md`），Blackwell 被明确放弃但留了 PL3 接口。**在硬件工具类项目里，2.2 个月 10k star 属于异常值**，说明它精准命中了「AI 算力焦虑 + 存量卡改造」这个需求窗口。窗口会随 Blackwell 全面铺开而收窄——**后发优势在于文档深度与证据密度，而不在于功能数量**。

## 风险与不足

**对用户而言的实质风险：**

1. **上手成本与易用性是硬伤**。做 U 盘、每次冷启动重放事务、几十个 marker 配置文件体系——对比 gpu-unlock 的「装个包重启」，门槛差了一个数量级。
2. **开核收益因 SKU 而异且事前不完全可知**。熔丝型禁用者零收益；`ssdiag` 只能对可读的保护掩码给出判定，不可读时 fail-closed（显示为 OFF 但不计入候选）。
3. **微基准 ≠ 端到端收益**（外部评测的一致结论）。作者口径 2.6× FP16/BF16 与社区实测（4060 Laptop +65%、2070 +67~75%）都是合成峰值；小矩阵收益远大于大矩阵，因为解锁释放的是算力不是带宽。ComfyUI SDXL 实际只有 +28.8%，LLM decode 仅约 +5%。
4. **跨主机侧生命周期的脆弱性**。#242（RTX 4080 Laptop，事务读回全绿但交棒给 OS 时软挂起）连同 #279/#331/#461/#286 构成一整条「交棒失败」问题链，涉及 PCIe 交棒、RTD3、混合显卡切换、Thunderbolt 重隧道、S3 唤醒。**解锁（硅片层）其实是简单的一半，难的一半是让解锁状态活过这一整串主机侧生命周期。**
5. **经济性存疑**（外部独立评测）：按 RunPod 挂牌价估算，**只有累计使用约 1000 小时以上，专为这张卡买硬件才比租划算**；对偶发重负载，租用更划算。另外 NVIDIA 条款从未提及「解锁」，保修状态不明。
6. **合规与安全性质**：非竞技场景（Secure Boot 反作弊）、BitLocker 依赖的生产机、工作机都被明确排除。

**对项目本身的评估：**

1. **巴士因子约等于 1**。主作者 89.3% 的提交占比，第二名只有 23 次。`SECURITY.md` 明说「业余时间维护，无法承诺固定响应时限」。
2. **重构为零是个信号**。68 天 1,678 次提交中 Refactor 精确为 0，Fix（31.5%） 高于 Feature(26.0%)——走的是「小步快跑、补丁叠加」而非「重构收敛」路线。对固件/硬件 hack 这是合理的谨慎，但 `tx.rs` 6,098 行、`cmp_fuse_core.rs` 5,123 行、`tools/ssdiag/main.rs` 25,852 行已属超大单文件。
3. **测试的短板是真机 E2E**。仓库里有 1,130 个 `#[test]`、60+ 故障注入开关、QEMU/OVMF 冒烟测试，但**没有真机自动化测试**——E2E 完全依赖实机 + issue 人工归档。这是证据链的来源，也是证据链的瓶颈。
4. **文档规模带来的维护压力**。主 README 92KB 滚动战报板 + 四语言 + 30+ 双语 docs + 200+ evidence 目录，在 2.2 个月年龄下已经是很重的维护负担。
5. **Blackwell 是明确的能力空白**，且作者已判定短期无解。

## 行动建议

- **如果你要用它**：先跑 `ssdiag` 读一次 `[OFF]` / `[DEF]` 二分，**确认你的卡属于可覆盖型禁用再动手**——这一步能省掉 90% 的失望（熔丝型禁用零收益）。如果只是想让 Stable Diffusion / ComfyUI 跑快一点，先算经济性：偶发重负载租 GPU 更划算，重度使用再考虑自购解锁。其次确认你的卡不在排除名单里（竞技、BitLocker、工作机）。如果只是想「装个包重启就解锁」，`gpu-unlock` 更适合你——尽管它没有核心回收、也不支持笔记本。
- **如果你要学它**：优先级从高到低——
  1. `loader/src/tx.rs`（6,098 行，代码第一热点）：事务状态机、统一 unwind、三态终局（`EWarm` / `EClaimFailed` / `ESpinTolerated`）的区分逻辑；
  2. `loader/src/tx.rs:4245-4520` + `txini/src/lib.rs:253`：零写负控 `run_agitate_only` 与 `AgitateStage` 六档消融阶梯——**方法论价值最高的一段**；
  3. `sim/src/transaction.rs`：`gpu_write_verified` 唯一写入口、`Faults` 60+ 故障注入、`run_agitate` 同构仿真镜像；
  4. `tools/falcgen/src/{decode,scan,synth}.rs`：位置无关解码 + 语义标签扫描 + 帧语法参数化；
  5. `AGENTS.md` 全文：如果你在用 AI 辅助开发，这是目前最完整的「如何让代理安全接手一个高风险项目」的规格书样本；
  6. `assets/src/manifest.rs` + `loader/src/identity.rs`：资产纪律与身份钉死的具体落地。
- **如果你要 fork 它**：先想清楚你的目标是什么——
  - 想要**易用性**？最大缺口是配置体系（`\tx.ini` + 数十个 marker 文件）和「每次冷启动重放」这两个体验点，做一个一键生成 + 自动重放的包装层价值最大；
  - 想要**多卡 / NCCL**？竞品 KohakUnlock 有 64MiB 36.77GB/s 的双卡实证，本仓在这块有明确空白；
  - 想要**Blackwell**？作者已判定需等 PL3 执行原语，建议不要重复投入 `16!` 全搜这类已被穷尽的路线；
  - 想要**Pascal（GTX 9 系及更早）**？作者刚开辟的 `pascal-gp104-*.md` 系列只有 11 篇文档，是最开阔的空白；
  - 无论哪种，**别动 `docs/evidence/` 与资产纪律**——那是这个项目真正的护城河，也是它与竞品唯一无法互相追平的地方。

### 知识入口

| 资源 | 链接 |
|------|------|
| DeepWiki | 未能确认收录（探测返回 HTTP 429 限流；10k star 项目通常不会被遗漏，倾向已收录但本次探测失败） |
| Zread.ai | 未能确认收录（探测返回 HTTP 403，同样无法区分未收录与反爬） |
| 关联论文 | 无——这是纯工程的逆向项目，其「学术等价物」是仓库内 60+ 篇自产研究文档 |
| 在线 Demo | 无官方在线 Demo（硬件工具）；替代性入口：[理论解锁上限天梯图（交互版）](https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html) |
| 官方 Wiki | 仓库自建 Wiki 作导航入口，GPU-Lookup 表由 `tools/gen_wiki_gpu_lookup.py` 从兼容性矩阵自动生成（不手工维护） |
| 部署手册 | `AGENTS.deploy.md`（17.5KB）——README 第一节即写「让 Agent 帮忙部署」并给出可复制 prompt |

---

### 数据说明

- 仓库元数据、代码统计、提交节奏等确定性数据由 `collect_repo_facts.py` 采集（`_warnings` 为空，无降级项）。
- `recent_stars` 时间分布采样因 GitHub API 返回 403（`Resource not accessible by integration`）**完全失败**，因此热度趋势结论基于 star 总量、fork 比与外部媒体时间线交叉推定，非确定性采样。
- `ecosystem.competitor_candidates` 按 topic + 语言搜出的候选**全部不相关**（topic「ada」指 NVIDIA Ada 架构，与 Ada 编程语言撞名）。本报告的竞品清单改由 WebSearch + 仓库自建的 `docs/archive/peer-landscape-2026-11.md`（28 仓同行普查）重建。
- 外部观点引用：[nv-uefi-unlocker vs Cloud GPU in 2026](https://weshallneversurrender.com/nv-uefi-unlocker-gpu-vs-cloud-gpu-cost-2026)（经济性视角）、[深度分析：评测、风险、安全与争议](https://www.bytenote.net/article/nv-uefi-unlocker-geforce-tensor-unlock)（微基准 vs 端到端收益）。
