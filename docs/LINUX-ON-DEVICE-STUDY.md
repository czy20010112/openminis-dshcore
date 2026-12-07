# 设备上跑「完整 Linux」跑 DSH —— 可行性调研

> **最后更新：2026-12-08**
>
> **调研依据（查了什么、读了什么）**
>
> | 类别 | 来源 |
> |---|---|
> | 外部 · Kernarium 官方仓库 | `https://github.com/imxieyi/Kernarium`（GitHub API 元数据 + `README.md`、`Kernarium/README.md`、`AGENTS.md`、`docs/README.md`、`docs/architecture.md`、`docs/testing.md`、`docs/optimization-history.md`、`darwin/README.md`、`darwin/cpu/arm64/{gadgets,jit}/README.md`、`LICENSES/README.md`、`tests/perf/README.md`、`tools/rootfs/starter/README.md`、`Kernarium/Kernarium.xcodeproj/project.pbxproj`、`Kernarium/Info.plist`、`Kernarium/Kernarium/Kernarium.entitlements`、`Andarium/Config/{Info.plist,Andarium.entitlements}`、`GuestHost/Config/Signing.xcconfig`、releases / commits API） |
> | 外部 · 第三方报道 | ainotes.us（GitHub Trending 摘要）、LavX News、LockerGnome、OpenToolsHub、StackWhiz/Instagram —— 仅用于交叉印证 README 说法，未采信其独有数据 |
> | 外部 · 平台事实 | Apple 文档 `com.apple.developer.kernel.increased-memory-limit` / `extended-virtual-addressing`、TN3179；TrollStore README；StikDebug README / SideStore 文档；Alpine `pkgs.alpinelinux.org`（v3.21 / v3.23 / edge 的 aarch64 `nodejs`）；npm registry（`@koromix/koffi-linux-arm64@3.1.1`、`@deepseek-ai/node-addon-system-linux-arm64@0.1.2`）；`j0shua-SYSON/node-ios`（越狱 iOS 上的 Node 22 交叉编译） |
> | 内部 · 本仓（只读） | `OpenMinis-iOS15/`、`OpenMinis-iOS26/` 全树：`src/ios/{DSH,Agent,iSH,Views}/**`、`src/ios/Minis.entitlements`、`deps/{ish,proot}` 子模块、`deps/prepare_alpine_rootfs.sh`、`deps/build_ish.sh`、`docs/*.md`、`verify/*.md`、`.github/{scripts/adhoc-sign.sh,workflows/build-ipa.yml}` |
> | 内部 · 姊妹仓（只读） | `D:\AI\dsh-swift\docs\{PITFALLS.md,PROGRESS.md}`、`D:\AI\dsh-swift\README.md` |
> | 内部 · 本机已装 DSH | `C:\Users\CZY098\AppData\Roaming\fnm\node-versions\v24.13.0\installation\node_modules\@deepseek-ai\dsh`（`0.2.2-rc.5`，`package.json`、`node_modules/**`、`lib/*.js`） |
>
> **标注约定**：`[一手]` = 本仓代码/文档/本机实测；`[官方]` = 上游项目文档原文；`[外链]` = 公开第三方来源；`[推断]` = 本文作者结论，无直接证据；`[未查到]` = 检索过但无可靠结果。
>
> **本文不动任何产品代码，不提交，不操作设备。**

---

## 1. 结论先行

> **一句话：不能。** 在 **iPhone 13 / iOS 15.3.1 / 现有 ad-hoc 签名链** 这个具体约束下，「把 iSH 换成完整 Linux 从而直接跑 DSH」这条路走不通；而「不重写 Swift」这个真实痛点，**远程模式已经解决**，不需要动内核。

三条最关键的理由：

1. **Kernarium 在本机上线不了。** 它的 App 工程 `IPHONEOS_DEPLOYMENT_TARGET = 26.0`，README 明写「iOS 26 or later is required」；本机是 **15.3.1**，差 11 个大版本。而且它的 Linux 前端自己说「still at an early stage of development and **isn't ready for release yet**」——**没有可装的 Linux app，只有源码**。许可证是 GPL-2.0-or-later 且把 **GPL-2.0-only 的 Linux 内核链进同一二进制**，与本仓 GPL-3.0 的主程序直接冲突（见 §4 路线 (b)）。

2. **不换层、留在现有 iSH-ARM64 里跑 DSH，实测下来是「两个必改 flag + 三个功能缺口」。** 本项目 vendored 的 fork 对 `node` 硬注入 V8 flag，注入点**分散在 4 处**（其中 2 处在宿主 ObjC，不在 submodule 里）。**本次实测挖出两条硬失败**：①`--no-expose-wasm` 在 Node 24 上已是 `bad option`，`node` 当场 exit 9、一行日志都打不出来（而 DSH 的 `engines` 是 `>=24.9.0`）；②`--jitless` 会让 `typeof WebAssembly === 'undefined'`，导致 **Node 的 `fetch()` 每次调用都失败**（实测 `cause=WebAssembly is not defined`）——DSH 的 LLM、MCP、web_search 全部走 `fetch`，**所以这一条直接判死「跑一轮」**。功能缺口则是：iSH 的 **inotify 是空实现**（`kernel/inotify.c:31` 返回假 wd、`:46` 永不产生事件）而 DSH 的 `chokidar` 默认走 `fs.watch`；`node-pty` 的 `linux-arm64` 预编译是 **glibc**，Alpine/musl 加载不了；Alpine 3.21 的 aarch64 `nodejs` 只有 **22.23.5**，低于 `engines >=24.9.0`。

3. **修好也不划算，因为它要解决的目标已经被更便宜的方案占住了。** 真正「每次上游更新都要重写 Swift」的是**内核**（`src/ios/DSH/**` 66 个文件 / **30,230 行**，逐行对标上游 TypeScript）。远程模式把内核留在 PC 上，**内核重写量直接归零**；设备本地跑 DSH 只是把这部分从「远程」搬到「本地」，**并不减少任何重写**——它减少的是网络依赖。两条路解决的不是同一个问题（见 §6）。

**分路线判决**

| 路线 | 判决 | 一句话 |
|---|---|---|
| (a) 保持 iSH，把 Node/DSH 装进 rootfs | **有条件能**（2 个必改 flag + 3 个功能缺口；且收益不覆盖痛点） | 唯一在 15.3.1 上成立的路；**实测：flag 修对就能起 `dsh web`，但 `--jitless` 下 `fetch()` 全废 → 跑不了一轮**（§5.3） |
| (b) 换成 Kernarium / 别的更强的 Linux 层 | **不能**（本机、本代硬件、本许可证下） | iOS 26+ 是硬门槛 |
| (c) 设备只做客户端，DSH 留在 PC（远程模式） | **已经在做，且它才是答案** | 见 §6 |

---

## 2. Kernarium 是什么

### 2.1 存在性与基本盘（全部核实）

| 项 | 值 | 来源 |
|---|---|---|
| 仓库 | `https://github.com/imxieyi/Kernarium` | GitHub API `GET /repos/imxieyi/Kernarium` |
| 描述 | `Run Android with real Linux kernel natively on iOS.` | 同上 |
| Star / Fork / Open issues | **3,508** / 379 / 20 | 同上（采集于 2026-12-07T16:35Z 的 `updated_at`，查询时间 2026-12-08） |
| 创建时间 | 2026-11-07T14:15:03Z（**一个月大的新项目**） | 同上 |
| 最近 push | 2026-12-01T15:02:32Z | 同上 |
| 主语言 / 规模 | C++ / 仓库 ~85.7 MB、7,844 个文件 | 同上 + `git/trees/main?recursive=1` |
| 许可证 | README：「**GPL-2.0-or-later**, except where a file's SPDX header says otherwise」；GitHub API 归一为 `GPL-2.0` | `README.md` §License；`LICENSES/README.md` |
| Topics | android, emulator, ios, linux, linux-kernel, user-mode-linux, virtualization | GitHub API |
| Releases | `andarium-1.2`(2026-12-01)、`andarium-1.1`、`1.0b15-release`、`1.0b9-beta` —— **全部是 Andarium（Android）的 IPA，没有任何 Linux 前端 IPA** | `releases?per_page=5` |

> **一处第三方数据冲突（如实记录）**：OpenToolsHub 的抓取页显示「1,129 stars / Last commit 4 days ago / **GPL-3.0**」，与本仓 API 与 README 都不一致。以**仓库自己的 README + GitHub API** 为准（3,508 stars、GPL-2.0-or-later、push 于 2026-12-01）。第三方聚合站的数据不可用于法律判断。

**核心结论：Kernarium 存在，是真的，但「Kernarium」这个 Linux app 还没有可安装产物；已经发出去的是它的 Android 兄弟 Andarium。**

### 2.2 它解决什么问题、怎么做的

`[官方]` 顶层 README 原文：

> Run a real Linux kernel natively on iOS, through the magic of **User-mode Linux**.
> The User-mode Linux kernel is compiled to native arm64 code, then linked to an iOS runtime framework. **The kernel runs natively without emulation.** Userspace programs are **emulated using an iSH-style threaded interpreter**, with SMP support.
> This emulator architecture sits **between a full system emulator (like UTM) and a full userspace emulator (like iSH)**.

技术路径拆开看（这决定了它对我们的可用性）：

| 维度 | 做法 | 对我们的含义 |
|---|---|---|
| 内核 | **mainline 6.18 LTS**，编成 arm64 原生代码链进 iOS runtime framework，**不模拟**。内核 ELF 放在签名 Mach-O 的 `__TEXT,__uml_elf` | 内核是真 Linux 内核，`namespaces` / `SELinux` / `loop device` / `FUSE` / 任意 Linux 文件系统都在 |
| 用户态 | **iSH 式 threaded interpreter**（Asbestos 路线），支持 `arm64` / `arm32` / `x86_64` 指令，有 interpreter 和 JIT 两种模式 | **用户态程序仍然是解释执行**——这一点和 iSH 同源，不是「原生速度」 |
| GPU | Vulkan 1.4 via **KosmicKrisp**（Vulkan→Metal）、OpenGL 4.6/GLES 3.2 via **Zink** | 对 DSH 无用 |
| 网络 | 完整 Linux 网络栈 + **libslirp** 用户态网络；**`The user network gives the guest no path to the host's loopback or to any address of the host`** | **关键**：guest 里的 `dsh web` 监听 127.0.0.1，宿主 App 的 `URLSession` **连不进去**，必须走 `KERNARIUM_HOST_FORWARD` 端口转发。而本项目 iSH 是 socket 直通宿主（见 §3.3） |
| 存储 | UBD 虚拟盘 + 任意 Linux 文件系统 | 无影响 |

### 2.3 对越狱 / entitlement / 机型 / iOS 版本的要求

这是决定性的一节。

| 要求 | 事实 | 来源 |
|---|---|---|
| **最低 iOS** | App 工程 **10 个 build config 全部** `IPHONEOS_DEPLOYMENT_TARGET = 26.0`；README「**iOS 26 or later is required**」 | `Kernarium/Kernarium.xcodeproj/project.pbxproj:510,572,613,661,687,722,756,779,802,825`；`README.md` §Sideloading |
| （易误读项）`LSMinimumSystemVersion = 27.0` | 这不是 iOS 下限，是 **macOS** 下限：`Kernarium/README.md` 说「its slice also runs on an Apple silicon Mac in Designed for iPad mode (**macOS 27.0 and later**: `LSMinimumSystemVersion`)」 | `Kernarium/Info.plist` + `Kernarium/README.md` |
| **越狱** | **不需要**。设计目标就是 App Store / 侧载可分发（Andarium 曾上架，后因 Guideline 2.5.2 & 1.1 被下架）。它靠「解释器 + AOT/调试器授权」绕开 W^X，不靠越狱 | `README.md` §Andarium；`docs/architecture.md` §Executable code |
| **entitlement** | 两个，都是**内核内存类**而非越狱类：<br>`com.apple.developer.kernel.extended-virtual-addressing` = true<br>`com.apple.developer.kernel.increased-memory-limit` = true | `Kernarium/Kernarium/Kernarium.entitlements`、`Andarium/Config/Andarium.entitlements`（两份逐字节相同，335 字节） |
| 这两个 entitlement 对 ad-hoc 签名意味着什么 | `[官方]` Apple 文档：两者都是**项目能力（Additional Capability）开关**，`increased-memory-limit` 自 **iOS 15.0+**、`extended-virtual-addressing` 自 **iOS 14.0+** 可用；在正常开发者签名下由 App ID 能力 + provisioning profile 授权。`[推断]` 在本项目这种 `codesign -s -`（ad-hoc）/ ldid / TrollStore 链路上**不做 profile 校验**——TrollStore README 明说 IPA 内二进制「can have **arbitrary entitlements**」，用 `ldid -S<plist>` 伪签名后 TrollStore 重签会保留。**所以签名环节对我们不是障碍，真正的障碍是 iOS 版本号。** | Apple 文档 [increased-memory-limit](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.kernel.increased-memory-limit) / [extended-virtual-addressing](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.kernel.extended-virtual-addressing)；[TrollStore README](https://github.com/opa334/TrollStore) |
| **JIT** | 「**An iOS device has no `MAP_JIT` for a process that no debugger launched**」——设备上的可执行内存只能来自「调试器 bless 过一次的区域」（`brk #0xf00d` 协议，`prepare_debugger_region`）。**拿不到 JIT 就退到 gadget 引擎**（`A start that cannot have the JIT runs on gadgets and says why; it never fails`） | `docs/architecture.md` §Executable code |
| **iOS 26 才有 JIT 助手** | Andarium 的 JIT 走 **StikDebug**；而 StikDebug 官方支持范围是 **iOS 17.4+**，且 iOS 26 上 A15+ 设备需要逐 app 的 JIT script | `README.md` §Sideloading（"assign the universal script … in StikDebug"）；[StikDebug README](https://github.com/StikDebug/StikDebug)（"1.0 – 17.3.X: Not supported"） |
| 机型 | 面向 arm64 iOS 设备（`UIRequiredDeviceCapabilities: arm64`），x86-64 用户态只存在于 macOS 产品 | `Andarium/Config/Info.plist`；`docs/architecture.md` |

### 2.4 成熟度与性能

- **可安装产物**：Linux 前端 **无 IPA**。README 原文：「A generic Linux emulator app capable of running various Linux distributions. **It's still at an early stage of development and isn't ready for release yet.**」`[官方]`
- **发布的只有 Andarium**（Android），4 个 release，全部 2026-11 ~ 12。
- **性能数据**：`[未查到]` 官方未给出「整机相对原生的百分比」。`docs/optimization-history.md` 里全是**单项微基准**（如 "On the iPhone 15 Pro Max each family's bound probe ran 24 to 38% faster"、"G295 … On the A15 a dispatch with one successor costs 1.9 cycles against 3.5 with three"），`tests/perf/README.md` 明确说「Every ratio is a workload **ceiling**」。第三方报道只说 "at decent speed on modern iOS devices"（转述 README）。
- **我们自己能锚定的对照**：Kernarium 的用户态解释器是「iSH-style」，而本项目 fork 的同代解释器在 iPhone 上的 Node 性能是 `Node.js 7-25x slower than native / 0.5-1.3x vs x86`（`deps/ish/README_arm64.md:240`）。**`[推断]` Kernarium 跑 Node 大概率与 iSH-ARM64 同量级**——因为真正的差别在内核（真内核 vs 模拟内核），而 Node 的瓶颈在 V8 的 CPU 时间。

### 2.5 已知限制（官方明说的）

| 限制 | 原文/位置 |
|---|---|
| 一次运行只能跑一个 guest，退出后要重启 App | `Kernarium/README.md`「Kernarium makes one run per launch … never starts a second run in the same process」 |
| guest **不能**访问宿主 loopback | `darwin/README.md` §User network；`Kernarium/README.md`「The user network gives the guest no path to the host's loopback」 |
| 无 JIT 时降级为 gadget 引擎 | `docs/architecture.md` |
| 内存受进程 jetsam + entitlement 双重约束，guest RAM 只能取 512 MiB 起的 64 MiB 步进值 | `docs/architecture.md` §Memory and executable code |
| Linux app 未发布 | `README.md` |

### 2.6 有先例吗：iOS 上用 Kernarium 跑 Node / Docker？

- 跑 **Docker**：README 自己把 Docker 列进目标场景（`It's capable of running advanced workloads including Docker containers, Linux desktops, Wine/Proton and a full Android system`）。**但这是目标陈述，不是实测记录**——仓库里没有任何 Linux-guest + Docker 的 CI/证据文件，`tests/integration/` 只有 Android 的用例。
- 跑 **Node.js**：`[未查到]` 仓库内**没有** Node.js 的用例、issue 或文档（我 grep 了 `docs/`、`tests/`、`tools/rootfs/` 下全部 `.md`）。第三方报道同样没有。
- **结论：`[未查到]` 没有 iOS 上 Kernarium 跑 Node/Docker 的公开实证。**

---

## 3. 我们的现实约束清单（逐条给证据）

### 3.1 设备与签名

| 事实 | 证据 |
|---|---|
| 设备 iPhone 13 / **iOS 15.3.1** / **Dopamine rootless** 越狱 | `D:\AI\dsh-swift\docs\PROGRESS.md:80`：「设备 iPhone 13 / iOS 15.3.1（Dopamine rootless），走 ios-mcp 安装启动」 |
| iPhone 13 = A15 / **4 GB RAM** | 公开规格（A15 Bionic，128/256/512 GB 版本均为 4 GB RAM） |
| Ad-hoc 签名，面向 AppSync/TrollStore 设备 | `OpenMinis-iOS26/.github/scripts/adhoc-sign.sh` 头注释：「Ad-hoc sign an unsigned .app bundle so dyld will load it on a jailbroken device with **AppSync Unified**」；`build-ipa.yml:550` 提到 TrollStore / Sideloadly |
| 签名实际动作 | 同文件：`codesign --force --sign - --timestamp=none --entitlements "$APP_ENT" "$APP"`（`-` = ad-hoc），逐层签 framework / appex / app |
| 两棵树的部署目标 | `build-ipa.yml:5`「ios15 — … app deployment target **15.0**, Swift 5」；`:8`「ios26 — … app deployment target **16.0**」 |

### 3.2 app 现在的 entitlement（关键：**没有任何 kernel 类**）

`OpenMinis-iOS15/src/ios/Minis.entitlements`（31 行）与 `OpenMinis-iOS26/src/ios/Minis.entitlements`（39 行）的全部内容：

| key | iOS15 | iOS26 | 用途 |
|---|---|---|---|
| `com.apple.developer.homekit` | ✅ | ✅ | HomeKit |
| `com.apple.developer.icloud-container-identifiers` / `icloud-services` / `ubiquity-container-identifiers` | ✅ | ✅ | iCloud/CloudKit |
| `com.apple.developer.nfc.readersession.formats` (TAG/PACE) | ✅ | ✅ | NFC |
| `com.apple.developer.weatherkit` | ✅ | ✅ | WeatherKit |
| `com.apple.security.application-groups` = `group.com.openminis.minidsh` | ✅ | ✅ | App Group |
| `aps-environment = development` | — | ✅ | 推送 |
| `com.apple.developer.healthkit` (+`health-records`) | — | ✅ | HealthKit |
| **`com.apple.developer.kernel.*`** | **无** | **无** | —— |

`OpenMinis-iOS15/deps/ish/app/iSH.entitlements`（子模块里 iSH 自己的 App 条目）也只有 `com.apple.developer.user-fonts` + App Group。

**`[推断]` 含义**：Kernarium 的两个 kernel entitlement 我们**一个都没有**。在 ad-hoc / TrollStore 链路上加它们**在技术上可行**（不做 profile 校验），但会引入一个副作用：`platform-application` 一类私有 entitlement 会收紧部分沙箱（TrollStore README 明说「causes side effects such as some parts of the sandbox becoming tighter」）。这一条在本机 **未验证**。

### 3.3 iSH 现在怎么被使用、跑什么、多快

**先纠正一个前提**：本项目 vendored 的**不是**上游 iSH-x86。`deps/ish` 指向 `https://github.com/OpenMinis/ish-arm64.git`（`.gitmodules`），是 **aarch64 guest 的 fork**。`deps/ish/README_arm64.md:45` 明写：

| 限制 | x86（原版） | ARM64（本 fork） |
|---|---|---|
| Node.js / V8 | **无法运行**（需要 >4 GB 虚拟地址） | **支持** |
| 计算开销 | 15-100x native | 3-30x native |

**也纠正第二个前提**：它**不走 ptrace 模拟 syscall**。ptrace 只出现在开发工具 `ptraceomatic` 里（`deps/ish/README.md:86`：「You can replace `ish` with `tools/ptraceomatic` to run the program in a real process and single step」）。真实机制是**在进程内重新实现 Linux 系统调用**：`deps/ish/kernel/` 下 **1,257 个 `.c/.h`** 文件，逐个实现 `sys_*`。这解释了为什么 `fork`/线程/`epoll` 都是真的（见 §5）。

**它现在跑什么**

| 组件 | 事实 | 证据 |
|---|---|---|
| rootfs | Alpine **3.21** aarch64 minirootfs → `fakefs` 格式 → 打包成 `alpine-rootfs.zip` 随 App 分发 | `deps/prepare_alpine_rootfs.sh:30`（`ALPINE_VERSION="${1:-3.21}"`）、`:32`（`aarch64`）；`src/ios/iSH/RootfsManager.swift:180`（`alpine-rootfs.zip`）、`:45`（`currentArch = "aarch64"`） |
| 启动 | `ISHKernel` 单例，一个进程只 boot 一次并成为 PID 1 | `RootfsManager.swift:21-31` 注释 |
| 工具执行 | `ISHExecutionCoordinator`：**按 session 串行排队**、`preemptTimeout = 600`（10 分钟）、kill 走单独的 `killQueue` 串行队列 | `src/ios/Agent/ISH/ISHExecutionCoordinator.swift:112`、`:57`、`:96` |
| 按需装包 | `apk add bash`，带 5s 网络预检 + 24h/3 次退避 | `src/ios/Agent/Shell/OnDemandBash.swift:85`、`:29-31` |
| 终端 UI | `ISHTerminalView` + `TerminalCanvasView` | `src/ios/Views/Rootfs/ISHTerminalView.swift` |
| 网络 | **socket 直通宿主**：`sys_socket` 直接创建宿主 fd、`sys_bind` 直接调宿主 `bind()` | `deps/ish/fs/sock.c:38`（`sys_socket` → `sock_fd_create(sock_fd…)`）、`:333`（`err = bind(sock->real_fd, …)`） |

**性能**

| 指标 | 值 | 证据 |
|---|---|---|
| 兼容性回归 | ARM64 **227 / 0 = 100%**（x86 212/15 = 93%），其中 Node.js 18 项全 PASS | `deps/ish/benchmark/BENCHMARK_COMPAT.md:16`、`:159` |
| Node.js 相对原生 | **7-25x slower**（vs x86 是 0.5-1.3x） | `deps/ish/README_arm64.md:240` |
| shell `seq+awk 100K` | ARM64 828 ms vs x86 3447 ms | `deps/ish/README_arm64.md:244` |
| **node 启动（设备）** | **1008 ms（解释器）/ 423 ms（运行时 JIT）/ 108 ms（原生 Mac）** | `docs/SWIFT-UI-ON-DEVICE-DSH.md:107` 转述 fork 自测 |
| `node -e 0` | 2.3 s → **0.35 s**（`UV_THREADPOOL_SIZE=1` 的效果） | `deps/ish/kernel/exec.c:877-881`（注入表注释，标注 2026-05-05 实测） |

### 3.4 后台保活现状

| 腿 | 事实 | 证据 |
|---|---|---|
| 静音音频 | `UIBackgroundModes: audio` + `AVAudioEngine` 静音播放；受 `backgroundSpeakEnabled` 闸门 | `src/ios/Info.plist:264-266`；`BackgroundKeepAliveManager.swift:280-300` |
| location | `.extended(location:audio:)` 的第二条腿 | 同文件 `:33-44` |
| **`BGContinuedProcessingTask`** | **仅 iOS 26+**：`guard #available(iOS 26.0, *) else { return }`；注释称它是 "the FALLBACK keep-alive" | 同文件 `:2258`、`:2134`、`:102` |
| iOS 15 上的现实 | BKA 2051 行（iOS15）/ 2475 行（iOS26）；**iOS 15 没有 `BGContinuedProcessingTask`**，只有静音音频 + `beginBackgroundTask` | 两树文件行数实测；`:2258` 的 `#available` 门槛 |
| 后台 CPU 预算（实测 IPS） | **前台 90 CPU-s / 180 s（仅告警）；后台 48 CPU-s / 60 s → 直接 kill** | `OpenMinis-iOS15/docs/ish-bg-cpu-governor-design.md:16`、`:24`、`:39`；governor 把上限压到 38 CPU-s 才稳定（`:113`、`:271`） |
| iOS 15 真机后台存活 | 实测 **210.6 s 未被杀**（`[BKA][Lifecycle] → Active (was background for 210.6s)`），但那一次**没有 Agent 任务在跑** | `verify/HANDOVER.md:143`、`:200-201` |

---

## 4. 如果要做完整 Linux：三条路线逐条评估

### (a) 保持 iSH，把 Node.js / DSH 装进 rootfs

| 维度 | 评估 |
|---|---|
| **技术可行性** | **架构上成立**。aarch64 guest + 48-bit VA + **真 `fork`/`clone(CLONE_THREAD)`/`epoll`/`futex`**（`deps/ish/kernel/fork.c:35,51,170`；`kernel/epoll.c`；`kernel/futex.c` 24 KB），socket 直通宿主（`fs/sock.c:38,333`），`procfs` 有（`fs/proc.c`）。fork 官方 benchmark 里 Node 18 项全过。 |
| **但两个必改 flag + 三个缺口** | 必改：①**宿主两处注入的 `--no-expose-wasm` 在 Node 24 上是非法 flag**（实测 `bad option`，node exit 9）；②`--jitless` 会关掉 WebAssembly，而 **`fetch()` 依赖它**（实测每次调用 `cause=WebAssembly is not defined`），必须换上游 master 的 default 档。三个缺口：③`inotify` 空实现；④`node-pty` 无 musl 预编译；⑤Landlock 必然不可用。另有 Node 版本问题（Alpine 3.21 给 22.23.5 < 24.9.0）。详见 §5。 |
| **需要的权限/环境** | **无新增**。零 entitlement、零越狱依赖变化、零签名变化。这是它唯一的压倒性优势。 |
| **性能预期** | node 启动 0.4–1.0 s（设备）；吞吐 7–25x 慢于原生；AOT 映像是唯一大杠杆（**1.4x–3.9x**，`D:\AI\dsh-swift\docs\PITFALLS.md:244`）。**本次实测（PC，Node 24.13）**：`dsh web` 冷启到打出 URL **5.1 s（`--jitless` 档）/ 5.6 s（default 档）**，常驻 RSS **479 MB / 563 MB**——比 `docs/SWIFT-UI-ON-DEVICE-DSH.md:105` 记录的 3.1 s / 322 MB 更高（那是更早的版本组合）。设备侧按 7–25x 慢推算仍是 **15–60 s** 量级，且 512 MB 堆**装不下** 563 MB 的常驻。 |
| **维护成本** | 高：要维护一个 iSH fork（当前 pin **落后 master 146 个提交**，见 §4.4）+ 一份 DSH runtime overlay + AOT 录制流水线（iOS objects **306 MB**，ABI 一变全重录）。 |
| **许可证风险** | 低。本仓已是 GPL-3.0（`LICENSE` 首行）+ iSH GPL-3.0（`deps/ish/LICENSE.md`，含 App Store 例外 `LICENSE.IOS`）。**再加东西不改变许可证结构**。 |
| **iOS 15.3.1 + ad-hoc 下是否成立** | ✅ **唯一成立的一条**。 |

### (b) 换一个更强的 Linux 运行层

候选逐个判：

| 候选 | 在 iPhone 13 / iOS 15.3.1 / ad-hoc 下 | 依据 |
|---|---|---|
| **Kernarium** | ❌ **不可行**。①iOS 26 起；②Linux 前端未发布；③许可证结构性冲突（见下方注）；④guest 无法访问宿主 loopback（要改用 `KERNARIUM_HOST_FORWARD` 端口转发） | §2.2、§2.3、`LICENSES/README.md`：「the runtime links the **GPL-2.0-only** Linux kernel into the same binary, so host code must be **GPL-2.0-compatible**」；`darwin/README.md` §User network |
| **UTM SE**（App Store，无 JIT，TCG 解释器） | ⚠️ 能装但**比 iSH 更慢**（整机模拟 + 无 AOT 层）；iOS 14+ 满足版本要求；要另装一个 App，与本 App 无进程内 IPC | `docs/ios26-dsh-host-selection.md:33`；[UTM 文档](https://docs.getutm.app/installation/ios) |
| **UTM.ipa + StikDebug JIT** | ❌ **本机不成立**：StikDebug 官方「1.0 – 17.3.X: **Not supported**」，需 iOS 17.4+ | [StikDebug README](https://github.com/StikDebug/StikDebug) |
| **hv_vcpu / Virtualization.framework** | ❌ 仅 M 系列 iPad 可用，iPhone 无 Hypervisor | `docs/ios26-dsh-host-selection.md:292` |
| **越狱原生 node（Procursus/Dopamine）** | ⚠️ **理论上本机可行**（Dopamine rootless 覆盖 A15 的 15.0–16.5；社区已有 iOS 15 的 Node 22 交叉编译 `.deb`），但**这是「装一个越狱包」，不是「换 Linux 层」**，且仍是 `--jitless`，还需要自己解决 `spawn`/pty 与 DSH 的 `ctx.subprocess` 语义 | [j0shua-SYSON/node-ios](https://github.com/j0shua-SYSON/node-ios)（iPhone 6s / iOS 15.8.5 / Dopamine，`--jitless` 实测通过）；Dopamine 机型表 |
| **内嵌 libnode / nodejs-mobile** | ❌ 只能「进程内 Node」，**没有 `child_process`**，而 DSH 的 bash/pwsh 工具、持久终端、job 全靠它 | `docs/ios26-dsh-host-selection.md:31`；`docs/SWIFT-UI-ON-DEVICE-DSH.md:86` |

> **注 · Kernarium 的许可证为什么对我们是「结构性」而不是「麻烦」**：
> Kernarium 的 `LICENSES/README.md` 原文：「The project is GPL-2.0-or-later; ... The runtime **links the GPL-2.0-only Linux kernel into the same binary**, so **host code must be GPL-2.0-compatible**」。
> 本仓主程序是 **GPL-3.0**（`LICENSE` 第 1–3 行：`GNU GENERAL PUBLIC LICENSE / Version 3, 29 June 2007`）。
> **`[推断]`** GPL-2.0-**only** 与 GPL-3.0 在「合并成一个作品」这个方向上互不兼容（GPL-2.0-only 不给「or later」选项，`kernel.org/doc/linux/COPYING` 明写 "Being under the terms of the GNU General Public License version 2 **only**"）。所以「把 Kernarium 的 runtime framework 链进 mini-dsh」不是「照 GPL 开源就行」，而是**两个许可证体系不能合流**。
> 真要走这条路，只能做成**两个独立进程 / 两个独立 App**（Kernarium 的 Linux app + mini-dsh 当客户端），而那**恰好退化成路线 (c)**。

**结论：本机没有任何「更强的 Linux 层」可用。iSH-ARM64 已经是 iOS 15 上这条谱系的天花板。**

### (c) 不在设备上跑 DSH，设备当纯客户端（远程模式）

| 维度 | 评估 |
|---|---|
| **技术可行性** | ✅ **已经在做**，且是仓库里优先度最高的一条线（`D:\AI\dsh-swift\docs\PROGRESS.md:31`：「**远程档先行，设备内核在后**。理由：远程档每一步只依赖一台跑着 `dsh web` 的机器，零环境风险」）。 |
| **现状** | 协议/窗口/装配三层 241 个测试全绿；真机已渲染真实会话（但是离线夹具）。**P0 配对传输、mux、`session.follow`、`$events` 订阅四段尚未实现**（`PROGRESS.md:105-111`）。 |
| **权限/环境** | 零新增。 |
| **性能预期** | 设备侧只剩网络 I/O + 渲染。`dsh web` 全在 PC 上跑：本次实测 5.1–5.6 s 冷启 / 479–563 MB 常驻（PC 侧），**设备侧零负担**。（`docs/SWIFT-UI-ON-DEVICE-DSH.md:105` 记的 3.1 s / 322 MB 是更早的版本组合，已被本次实测取代。） |
| **维护成本** | **内核重写量归零**；只剩呈现层（工具卡/节点装配），且可用通用卡 + 三级降级兜底。 |
| **许可证风险** | 无。 |
| **iOS 15.3.1 + ad-hoc 下是否成立** | ✅ 成立，且**已经在跑**。 |
| **但它现在接的是哪个 host？** | ⚠️ **重要**：`src/ios/DSH/DSHRemote*.swift`（15 文件 / 6,970 行）对的是**本仓自造的 `/mobile/v1` 桥**（`DSHRemoteClient.swift:149`「HTTP client for the DSH mobile bridge (`/mobile/v1`)」、`:211` `"/mobile/v1/events"`），**不是**真 `dsh web`。`docs/REVIEW-AND-PLAN-v3.md:16` 已确认这点，并给出真 dsh 的 `/connect?token=&interactions=answer` 换发路径（`:61-83`）。**远程模式的「方向」是对的，但「接真 host」这件事本身还没做。** |

### 4.4 顺带核实：`PITFALLS.md` 第 18–22 条今天还成立吗

| 条目 | 结论 | 复核证据 |
|---|---|---|
| 18「flag 注入有 4 处」 | ✅ **仍成立**，且行号已变 | `OpenMinis-iOS15/deps/ish/kernel/exec.c:925`；`OpenMinis-iOS15/src/ios/iSH/ISHKernel.m:1025`、`ISHShellExecutor.m:475`；`OpenMinis-iOS26/src/ios/iSH/ISHKernel.m:1267`、`ISHShellExecutor.m:475`。（`PITFALLS` 写的 `xX_main_Xx.h` 是 Mac/Linux CLI 路径，App 不走，判断正确） |
| 19「只删 `--jitless` 会打开 Sparkplug/Maglev/TurboFan」 | ✅ **仍成立**，且上游已把解法写出来了 | 上游 master `kernel/exec.c` 的 `inject_args_default[]` 是 `--no-sparkplug --no-maglev --no-opt --regexp-interpret-all …`，并保留 `inject_args_jitless[]` + `ISH_NODE_MODE=jitless` 开关 |
| 20「堆放到 1GB 会把 OOM 变成整 App 被 jetsam 杀」 | ✅ **方向仍成立**（本仓 pin 的内核匿名页上限未收紧） | `PITFALLS.md:227-237`；实际 jetsam 事件在 `verify/HANDOVER.md:507` 有记录 |
| 21「上游 3.6x 不能套用；真正杠杆是 AOT」 | ✅ **仍成立** | `PITFALLS.md:239-249` |
| 22「submodule 落后 master **62** 个提交」 | ⚠️ **数字已过时，结论不变** | 实测：iOS15 pin `3f6384c7`（v2.0.0-95）**落后 master 146 个提交**；iOS26 pin `e6521d9c`（2026-09-29）**落后 84 个**。当时的「62」= `3f6384c7..e6521d9c` 的提交数，也就是「两棵树之间的差」。 |

> **`[一手]` 这句话今天仍然完全有效**（`docs/SWIFT-DSH-1TO1-DESIGN.md:16`，审计原文）：
> 「②本仓 vendored iSH 对 node 硬注入 `--max-old-space-size=512` + `--jitless`，**『真内核』的稳定/性能账不成立**」。

---

## 5. 如果走 (a)/(b)：DSH 能不能真的跑起来

### 5.1 DSH 的硬要求（本机 `0.2.2-rc.5` 实测）

| 要求 | 值 | 证据 |
|---|---|---|
| **Node 版本** | **`>=24.9.0`** | `…\@deepseek-ai\dsh\package.json:183-184` |
| 包结构 | 91 个直接依赖（无 `optionalDependencies`）；`node_modules` 里 **338 个 `@deepseek-ai/*` 包**、`lib/` 下 **1,190 个 js 文件 / 59.8 MB**；整个树 **95,405 文件 / 1,146 MB** | 本机实测 |
| `node:` 内建依赖 | `assert/buffer/crypto/events/fs/fs-promises/http/https/inspector/module/net/os/path/readline/repl/stream/stream-promises/timers-promises/url/util/util-types/vm/zlib` + **`node:sqlite`**。落到具体包：`node:inspector`→`dsh-experimental-inspector/lib/worker.js`；`node:repl`/`node:vm`→`dsh-ptc-runtime-node`、`dsh-cordis-host-runner`；`node:sqlite`→`dsh-session-query-sqlite` | 全库 `from "node:…"` 扫描（逐包定位） |
| **原生模块（`.node`）** | `@img/sharp`、`@koromix/koffi`、`node-addon-require-builtin`、**`node-pty`**、`sherpa-onnx`、`@deepseek-ai/libreoffice-kit`、`@deepseek-ai/node-addon-system` | 本机 `node_modules` 扫描 |
| 文件监视 | `dsh-fs-local`、`dsh-hmr`、`dsh-skill-filesystem`、`dsh-credentials-local` 全部用 **`chokidar@5.0.0`**，默认 `usePolling: false` → 走 `fs.watch()` | `chokidar/index.js:267`；`dsh-fs-local/lib/index.js:762` |
| 子进程/终端 | `dsh-subprocess-local` 依赖 **`koffi` + `node-pty`** | `dsh-subprocess-local/package.json` |
| 沙盒 | `dsh-sandbox-local` 依赖 `@deepseek-ai/node-addon-system`（**Landlock**） | 同上 |
| 持久化 | `dsh-session-persistence-jsonl` 依赖 `node-addon-system` + `koffi`；会话搜索走 `node:sqlite`（`dsh-session-query-sqlite/lib/index.js:50`） | 同上 |
| **运行时是否强制校验 node 版本** | **没有**。`lib/` 下无 `engines`/`process.versions` 的门禁（只有 `cordis-plugin-loader` 在 `major < 22` 时放弃一条 ESM loader 优化）。**`engines` 是声明，不是运行时闸门**——这意味着「装上就能跑，但可能在任何地方炸」 | 本机 grep |

### 5.2 逐项落到 iSH 上：哪些会**直接失败**

| # | DSH 需要的东西 | iSH-ARM64 现状 | 判决 |
|---|---|---|---|
| 1 | **V8 的 WebAssembly**（DSH 的 `fetch()` 靠它） | 本仓 pin 的 fork 在**宿主两处**注入 `--no-expose-wasm`（`OpenMinis-iOS15/src/ios/iSH/ISHKernel.m:1027`、`ISHShellExecutor.m:477`），且这两处**不注入** wasm polyfill（polyfill 只在 `exec.c:939-943` 按文件存在与否注入）。**实测：Node 24 上 `--no-expose-wasm` 是 `bad option`，进程直接 exit 9**；即使去掉它，`--jitless` 也会让 `typeof WebAssembly === 'undefined'` | ❌❌ **双重失败**：①flag 本身在新 Node 上非法 → **node 根本不起**；②`--jitless` 下 **`fetch()` 每次失败**（实测 `cause=WebAssembly is not defined`）——DSH 的 LLM/MCP/web_search 全走 `fetch`，**这一条就让「跑一轮」不可能**（比 `PITFALLS.md:221` 说的「加载期就炸」更隐蔽：加载不炸，每次请求炸） |
| 2 | **V8 堆 ≥ 1 GB**（长会话 + 大工具结果；DSH 工具结果 p99 27 KB、max 128 KB） | 硬注入 `--max-old-space-size=512`（4 处）；放宽到 1 GB 会撞 jetsam（`PITFALLS.md:227`），iPhone 13 只有 4 GB 物理内存。**实测参照：`dsh web` 在 jitless 档常驻 RSS 479 MB、default 档 563 MB**（PC 侧，未含工具执行） | ⚠️ **能跑，但 512 MB 只够「刚起来」**。改 1 GB 的代价是「V8 abort」变成「整 App 被杀 + 会话丢失」 |
| 3 | **`fs.watch` / inotify 真事件** | `kernel/inotify.c:31`「**Return a dummy watch descriptor. We don't actually monitor anything.**」；`:46`「**No events are ever generated**」；`:49`「Block forever」 | ❌ **直接失败**（功能静默失效，不报错）。`chokidar` 默认 `usePolling:false`，不会自己降级。**可用 `CHOKIDAR_USEPOLLING=1` 绕过**（`chokidar/index.js:283+` 读该环境变量）→ 代价是轮询耗 CPU，而后台预算只有 48 CPU-s/60 s |
| 4 | **`node-pty`（终端/子进程）** | ①`node-pty@1.2.0-beta.15` 的 `prebuilds/linux-arm64/pty.node` 实测含 **`GLIBC_` 符号、无 musl**；②Alpine 是 **musl**；③iSH 的 pty 本身残缺（`PITFALLS`/设计文档提到 fork PR #20：tmux/screen 起不来） | ❌ **直接失败**（要么触发 `node-gyp rebuild` 要工具链，要么加载报错）。退路是「非 pty 管道 + Swift 侧渲染」，但 DSH 的 `terminal` RPC 语义会走样 |
| 5 | **`node:sqlite`** | 需要 Node ≥22.13（去 flag）；`node:sqlite` 是纯内建无 `.node` | ✅ 可用（前提是 node 版本够） |
| 6 | **`@deepseek-ai/node-addon-system` 的 Landlock** | iSH 是**用户态 syscall 模拟**，没有 LSM | ❌ **必然 probe 不可用**（`docs/SWIFT-UI-ON-DEVICE-DSH.md:100` 已指出）。DSH 必须关 bash-sandbox，隔离只剩 fakefs |
| 7 | **`@koromix/koffi`** | 实测 `@koromix/koffi-linux-arm64@3.1.1` 同时带 `linux_arm64/koffi.node`（glibc）和 **`musl_arm64/koffi.node`（musl）** | ✅ **可用**（这条推翻了 `docs/SWIFT-UI-ON-DEVICE-DSH.md:100` 里「musl-arm64 是否有预编译未核」的疑问——**有**） |
| 8 | **`@deepseek-ai/node-addon-system` 的 `system.node`** | 实测 `node-addon-system-linux-arm64@0.1.2` 带 `bin/glibc/system.node` **和 `bin/musl/system.node`** | ✅ **可用** |
| 9 | **`@img/sharp`**（附件/图片） | `@img/sharp-linuxmusl-arm64@0.35.6` 存在（`os=linux cpu=arm64 libc=musl`） | ✅ 可用（需显式装 musl 变体） |
| 10 | **`epoll` / `futex` / 线程** | 真实现：`kernel/epoll.c`（含「拒绝普通文件，返回 EPERM，与 Linux 一致」的细节，`:55-60`）、`kernel/futex.c`（24 KB）、`kernel/fork.c:35,51,170`（`CLONE_THREAD` 支持） | ✅ 可用 |
| 11 | **`io_uring`** | syscall **425/426/427 是 silent stub，返回 `-ENOSYS`**（`kernel/arch/arm64/calls.c:296-298`），注释写明「Node fallback to epoll」；`epoll_pwait2`(441) 同为 stub（`:307`） | ✅ 可用（libuv 自动回退） |
| 12 | **`memfd_create` / `signalfd4` / `userfaultfd`** | 三者都是 stub，返回 `-ENOSYS`：`memfd_create`=silent stub(279)、`userfaultfd`=stub(282)、**`signalfd4`=stub(74)**（`kernel/arch/arm64/calls.c:87`）。`timerfd` 有真实现（`kernel/*.c` 命中 31 处） | ⚠️ 未验证 DSH 是否用到；`fs.watch` / `child_process` 走的不是这几条 |
| 13 | **本地 HTTP 监听** | socket **直通宿主**（`fs/sock.c:38,333`） | ✅ 可用，且比 Kernarium 好（Kernarium 的 guest 到不了宿主 loopback） |
| 14 | **Node 版本 ≥ 24.9.0** | Alpine **3.21** 的 aarch64 `nodejs` = **22.23.5-r0**；**3.23** = **24.22.3-r0**；**edge** = 26.13.1 | ❌ **本项目 rootfs 直接装出来的 node 不够**。要换 Alpine 3.23/edge，或用 [unofficial-builds](https://unofficial-builds.nodejs.org/) 的 linux-arm64-musl 包 |
| 15 | **`fork()`/`exec()` 真的存在** | 是（iSH 进程内实现） | ✅ 这是 iSH 相对 nodejs-mobile 的决定性优势 |

### 5.3 实测补充：我在本机跑掉了两个实验（新增证据，不是推断）

> 下面四条是本次调研**实际执行**的结果（Node 24.13.0 / Windows / `dsh 0.2.2-rc.5`，`DSH_HOME` 指向临时空目录，只用 loopback 端口，跑完即杀进程）。它们**修正**了本文几处基于文档的推测。

**实验 A1 · 逐个 flag 打表**

| flag | Node 24.13 结果 |
|---|---|
| `--jitless` / `--no-lazy` / `--max-old-space-size=512` / `--predictable` / `--no-concurrent-marking` / `--no-concurrent-recompilation` / `--no-lazy-compile-dispatcher` / `--single-generation` / `--no-sparkplug` / `--no-maglev` / `--no-opt` / `--regexp-interpret-all` | **全部被接受** |
| **`--no-expose-wasm`** | **`node.exe: bad option: --no-expose-wasm`** —— Node 24 里**这个 flag 已经不存在了** |

**实验 A2 · `--jitless` 档能不能起 DSH**

```
node --jitless lib/bin.js web --port 3099 --no-open
→ 5.1 s 打出 http://127.0.0.1:3099/?token=…
→ GET /?token=… 得 303 + Set-Cookie: dsh-auth-…
→ POST /api/session/list 得 200 {"type":"server-response", …}
→ 常驻 RSS 479 MB
```

**结论：`--jitless` 本身**并不能**挡住 DSH。** wasm 才是变量：本机实测 `node --jitless -e "typeof WebAssembly"` → **`undefined`**（`--wasm-jitless` 也一样），也就是说 **`--jitless` 会连 WebAssembly 一起关掉**。

**实验 A2b · 决定性一击：`--jitless` 下 `fetch()` 全废**

```
node --jitless -e "fetch('https://api.deepseek.com').then(...)"
→ FAIL fetch failed | cause=WebAssembly is not defined

node -e "fetch('https://api.deepseek.com').then(...)"        # 不加 flag
→ OK 401     （401 = 网络通了，只是没带 key）

node --no-sparkplug --no-maglev --no-opt --regexp-interpret-all -e "fetch(...)"
→ OK 401     （上游 iSH default 档，wasm 可用）
```

> **`[一手]` 这是整份调研里最关键的一条实测结果**：`--jitless` 不只让 JS 变慢，它**让 `fetch()` 彻底不可用**（Node 的 fetch 走 undici，undici 加载时要 `WebAssembly.compile()`）。DSH 的每一次 LLM 调用、每一次 MCP 请求、`web_search`、`credentials` 刷新，全部走 `fetch`。**所以 `--jitless` 档的 `dsh web` 只是「能起、能服务 HTTP」，一旦真的发一轮对话就会失败。** 这比 `PITFALLS.md:221` 当时写得更严重：那条写的是「undici 在**加载时**调 `WebAssembly.compile()` 会炸」，实测是**加载不炸、每次 fetch 炸**——更隐蔽，更符合「出错时不报错」的收录标准。
>
> 换句话说：**本仓 pin 的 iSH 对 node 注入的 flag，恰好把 DSH 唯一的对外网络路径掐死了。**

**实验 A3 · 上游 iSH master 的 `inject_args_default[]` 能不能起 DSH**

```
node --no-sparkplug --no-maglev --no-opt --regexp-interpret-all \
     --max-old-space-size=512 --no-concurrent-marking --no-concurrent-recompilation \
     --no-lazy-compile-dispatcher --single-generation lib/bin.js web --port 3098 --no-open
→ 5.6 s 打出 URL（比 --jitless 档还慢一点点）
→ 常驻 RSS 563 MB
```

**这一条把结论钉死了**：

| 谁注入的 flag | 在 Node 24 上是否可用 | 起 DSH | 能不能真的发一轮对话 |
|---|---|---|---|
| 本仓 pin 的 **宿主** 两处（`ISHKernel.m:1027` / `ISHShellExecutor.m:477`）：`--jitless --no-lazy --no-expose-wasm --max-old-space-size=512` | ❌ **`--no-expose-wasm` 是 bad option** | **进程当场退出（exit 9），一行日志都打不出来** | — |
| 本仓 pin 的 **submodule** `exec.c:925`：`--jitless --no-lazy --max-old-space-size=512 --no-concurrent-marking --no-concurrent-recompilation --no-lazy-compile-dispatcher --predictable` | ✅ 全部可用 | ✅ 能起（5.1 s / 479 MB） | ❌ **`fetch()` 全废**（`cause=WebAssembly is not defined`） |
| **上游 master** 的 default 档：`--no-sparkplug --no-maglev --no-opt --regexp-interpret-all …` | ✅ 全部可用 | ✅ 能起（5.6 s / 563 MB） | ✅ `fetch` 正常（`api.deepseek.com` → 401，即网络通） |

> **`[一手]` 最重要的新事实**：**在 Node 24 上，本仓 vendored iSH 的宿主侧注入会让 `node` 直接以 `bad option` 退出**——不是「慢」或「OOM」，是**根本起不来**。这比 `PITFALLS.md` 当时描述的（512 MB + jitless 的性能/稳定账）更严重一档，因为它是**硬失败**。而且它在**两条宿主路径上都会触发**（`ISHKernel.m` 的 PTY 路径 + `ISHShellExecutor.m` 的 ShellExecutor 路径），所以「只改 `exec.c`」的老坑依然存在，只是失败方式从「看起来没生效」变成了「node 根本不起」。
>
> **修正后的必改项排序**（决定性程度降序）：
> 1. **`--no-expose-wasm` 在 Node 24 上已不存在** → 宿主侧两处注入必改（否则 node 直接退出）；
> 2. **`--jitless` 会杀掉 WebAssembly，从而杀掉 `fetch()`** → 必须换成 master 的 default 档（`--no-sparkplug --no-maglev --no-opt --regexp-interpret-all`），也就是**必须升级 submodule 到含该改动之后的提交**；
> 3. **`inotify` 空实现** → `CHOKIDAR_USEPOLLING=1` 可绕；
> 4. **`node-pty` 无 musl-arm64 预编译 + Alpine 3.21 的 node 版本不够** → 装包/编包层面的事。

### 5.4 小结

> **`[一手]` 修正后的判决：DSH 在 iSH 里「能起来」，但本仓现状下「跑不了一轮」。**
>
> - **能起**：`--jitless` 档和上游 default 档都能在 5 秒级把 `dsh web` 拉起来并服务 HTTP/RPC（实测）。
> - **跑不了**：本仓宿主侧注入的 `--no-expose-wasm` 在 Node 24 上让 node **exit 9**；submodule 注入的 `--jitless` 让 `fetch()` **每次都失败**——DSH 的全部对外网络（LLM、MCP、web_search）都走 `fetch`。
> - **必修的两条都在 flag 层，不在内核层**：删宿主两处的 `--no-expose-wasm`，把 submodule 升到含 master default 档的提交。
> - **然后是功能缺口**：`inotify`（→ 轮询）、`node-pty`（→ musl 自编或非 pty 降级）、Landlock（→ 必然不可用，关 bash-sandbox）。这三项决定的是**功能覆盖**，不是启动成败。
>
> **一句话：iSH 上跑 DSH 是「有条件能」，条件全部在 flag 与打包层，没有一项需要新写内核功能；但这个「能」的收益，仍然小于远程模式省下的 30,230 行 Swift 内核重写。**

---

## 6. 「不用每次重写 Swift」这个目标，还有哪些别的解法

### 6.1 先把「重写」拆成两半

| 层 | 是什么 | 现状规模 | 上游更新时要不要跟进 |
|---|---|---|---|
| **内核层** | 系统提示词、工具 schema、工具调度、循环守卫、会话模型、压缩、spill、plan mode、turn driver | `src/ios/DSH/**` **66 文件 / 30,230 行**（两树只有 2 个文件不同：`DSHTurnDriver.swift`、`DSHTurnDriverBridge.swift`，与 `verify/HANDOVER.md:110` 一致） | **要**，逐行对标 TypeScript |
| **呈现层** | 事件 → 节点 → SwiftUI，工具卡 | 上游客户端 `packages/client/*` 约 **113,875 行**（`docs/SWIFT-UI-ON-DEVICE-DSH.md:36`）；本仓只想覆盖其中一部分 | **要**，但可以用「通用卡 + 三级降级」把成本压到常数 |

**关键判断：用户说的「每次把 DSH 的新功能用 Swift 重新实现一遍」，99% 痛在内核层。**

### 6.2 四种解法对比

| 方案 | 成本 | 功能覆盖 | 离线可用 | 维护负担 | 风险 |
|---|---|---|---|---|---|
| **① 远程模式**（设备只做客户端，DSH 留 PC） | **中**：协议层 + 呈现层。协议是纯逻辑，已有 241 个测试打底 | **内核 100%**（就是真的 DSH，插件/MCP/skill/preset 全部原生可用）；**呈现**需移植，但有降级 | ❌ 依赖 host 常开（局域网/VPS/Tailscale） | **极低**：上游升级 = 换 `dsh` 版本 + 检查线协议常量（已有 `Tools/check-wire-drift.mjs` 这类闸门）。**内核 Swift 重写量 = 0** | host 没开就啥也没有；`trustedHosts`/token 安全面（`REVIEW-AND-PLAN-v3.md:116-130`） |
| **② 设备上跑真 DSH**（本文调研的路） | **极高**：iSH fork 升级 + 4 处 flag 注入 + AOT 录制进 CI + runtime overlay 打包 + 内存/后台调优 | **内核 100%**（同上），**但 featur 受 §5.2 的 4 项硬伤限制**（无 wasm、无 inotify、无真 pty、无 Landlock） | ✅ 完全离线 | **极高**：fork 维护（当前落后 146 提交）+ AOT 映像 306 MB 随 ABI 重录 + Alpine/Node/原生模块三方版本矩阵 | jetsam（4 GB 机器）、后台 48 CPU-s 硬杀、GPL 传染面扩大 |
| **③ 继续维护 Swift 移植**（现状） | **极高**：M5 Embedded 里程碑估 **30–50 人日**，全案 **273–386 人日**（`docs/SWIFT-DSH-1TO1-DESIGN.md:441-444`） | 内核「语义等价」可做到；**客户端 UI 插件（JS/React）架构上不可能兼容** | ✅ 离线 | **极高且是永续的**：每个 release 40–70 个呈现文件变动（`:16`），设计里写死了止损线「连续 2 个 release 对齐 > 5 人日 → 停」 | 永远追不上；C5 承诺（每 release ≤1 人日）本身就是风险信号 |
| **④ 混合：设备跑最小本地 agent，复杂工具转给 PC** | **中高** | 内核 = 一个**子集**（模型调用 + 少量本地工具）+ 远程派发 | ✅ 部分 | 中：要维护两套工具语义 + 一个派发策略 | 语义分叉（哪些工具本地、哪些远程）会长期折磨人；`remote_team_*` 这条已经有雏形（`verify/DSH-REMOTE-TEAM-CONTRACT.md`） |

### 6.3 正面回答

> **远程模式（①）已经解决了「不用每次重写 Swift」这个痛点。**
>
> 因为被重写的是**内核**，而远程模式里内核**根本不在设备上**——它在 PC 上跑真的 `@deepseek-ai/dsh`，上游发什么版本就是什么版本，Swift 一行都不用动。
>
> **设备本地跑 DSH（②）解决的是另一个问题**：**离线**、**隐私**（会话不出设备）、**延迟**（不用过网络）。它的代价是 §5.2 的 4 项功能缺口 + 4 GB 内存 + 48 CPU-s 后台预算。
>
> 换句话说：**用户想要的「省掉重写」，①已经给了；②额外买到的是「断网也能用」，而这个交换在 iPhone 13 上非常贵。**

---

## 7. 建议

### 7.1 推荐路线

> **推荐：走 ①（远程模式），并把「设备本地跑 DSH」明确记为「不投入」。**
>
> 理由按权重：
> 1. 它已经在做，且是仓库自己写的优先级第一（`PROGRESS.md:31`）。
> 2. 它是唯一「内核重写量 = 0」的方案。
> 3. 剩下的呈现层成本，可以用设计里已经写好的止损线管住（`SWIFT-DSH-1TO1-DESIGN.md:36-40`）。

### 7.2 触发条件（什么时候才回头考虑 ②）

同时满足以下**全部**三条，才值得重新评估「设备上跑真 DSH」：

1. **有第二台设备**：iOS ≥17.4（能用 StikDebug），最好是 8 GB 机型 —— 否则内存/后台两条线永远验不了（`PROGRESS.md:143` 已把「只有 iOS 15.3.1」列为卡点）。
2. **§5.2 的必改项与缺口在上游被关掉**：iSH-ARM64 master 的 default flags 已经在我们的 pin 里、宿主两处的 `--no-expose-wasm` 已删、Alpine rootfs 升到 ≥3.23、`CHOKIDAR_USEPOLLING=1` 被验证能替代 inotify、`node-pty` 有 musl-arm64 预编译。
3. **远程模式撞到天花板**：出现「必须离线」「会话数据不许出设备」这类硬需求。

### 7.3 第一个最小实验（30 分钟内出结论）

**实验 A（已在本次调研中做完，结论见 §5.3）：在 PC 上验证「iSH 注入的 flag 档 DSH 到底能不能启动」。**

> 结论回顾：`--jitless` 档**能起**（5.1 s / 479 MB），`--no-expose-wasm` 才是那个让 node **当场 exit 9** 的坏 flag。下面是复现命令，留作回归基线。

```powershell
# 在 Windows 上，用已装的 dsh 0.2.2-rc.5，复现 iSH 宿主侧的注入
cd C:\Users\CZY098\AppData\Roaming\fnm\node-versions\v24.13.0\installation\node_modules\@deepseek-ai\dsh
node --jitless --no-expose-wasm lib/bin.js web --port 3099 --no-open   # 实测：bad option，exit 9
node --jitless                      lib/bin.js web --port 3099 --no-open   # 实测：5.1 s 起，479 MB
```

| 判据（回归基线，本次已实测） | 结论 |
|---|---|
| `node --jitless --no-expose-wasm …` → `node.exe: bad option: --no-expose-wasm`，exit 9 | **这就是本仓宿主侧注入的现状**：Node 24 上 node 根本不起 |
| `node --jitless …` → 5.1 s 打出 `http://127.0.0.1:3099/?token=…`，`GET` 得 303 + cookie，`POST /api/session/list` 得 200，RSS 479 MB | `--jitless` **不是**拦路虎；wasm 才是（`typeof WebAssembly === 'undefined'`） |
| 上游 master default 档 → 5.6 s 打出 URL，RSS 563 MB | 升级 submodule 是最正的路 |

**预计耗时：5 分钟**（含起停）。**副作用：无**（只监听 loopback，不写任何仓库文件；如需彻底干净，用 `--port 3099` 而不是默认端口，跑完 `Ctrl-C`）。

**实验 B（已在本次调研中跑完一半，剩下的一半需要设备）。**

> ⚠️ **更新的建议**：原来的「实验 A（PC 上跑 `--jitless`）」**本次已经做完了**，结论见 §5.3——`--jitless` 档**能**起 `dsh web`（5.1 s / 479 MB），`--no-expose-wasm` 才是那个会当场 exit 9 的坏 flag。所以**第一个该做的实验已经变成下面这个设备侧的最小探针**，它决定的是「功能覆盖」而不是「能不能起」。

**第一个最小实验（设备侧，30 分钟内出结论）**

```sh
# 设备 iSH 终端里
apk add nodejs
node -v                                                    # 判据 1：>=24.9.0 ?
echo "wasm=$(node -e 'console.log(typeof WebAssembly)')"    # 判据 2
node -e "require('node:sqlite')" ; echo "sqlite=$?"         # 判据 3
node -e "require('fs').watch('/tmp', ()=>{console.log('EV')}); setTimeout(()=>{},3000)" &
sleep 1; touch /tmp/probe; sleep 3                          # 判据 4：3 s 内打印 EV ?
node -e "require('child_process').execSync('echo ok')" ; echo "spawn=$?"   # 判据 5
node -e "require('net').createServer().listen(3099,'127.0.0.1',()=>{console.log('LISTEN');process.exit(0)})"  # 判据 6
```

| # | 判据 | 通过 | 不通过意味着 |
|---|---|---|---|
| 1 | node 版本 ≥ 24.9.0 | 直接可用 | 必须换 Alpine ≥3.23 rootfs 或 unofficial musl tarball |
| 2 | `typeof WebAssembly` = `object` | 不用升级 iSH | 必须升级 submodule 到含 master default flags 的版本，否则 DSH 的 undici 起不来 |
| 3 | `node:sqlite` 无异常 | 会话搜索可用 | 该功能降级 |
| 4 | 3 s 内打印 `EV` | inotify 可用 | **inotify 空实现**，必须 `export CHOKIDAR_USEPOLLING=1`（吃后台 CPU） |
| 5 | `spawn=0` | shell 工具可用 | DSH 的 shell/pwsh 工具全线失效 → 这条路**直接终止** |
| 6 | `LISTEN` | guest→宿主 socket 直通成立 | 地基塌了（但按 `fs/sock.c:38,333` 应该通过） |

**通过判据（全部 6 项）**：可以在 iSH 里继续做「预打包 DSH runtime + `dsh web --port 3080`」的下一步。
**失败判据**：第 5 或第 6 项不过 → **终止 (a) 路线，收敛到远程模式**；仅第 4 项不过 → 加 `CHOKIDAR_USEPOLLING=1` 继续，但要额外测后台 CPU 预算。

**预计耗时**：30 分钟（含 `apk add`）。**风险**：只往 guest 的 rootfs 里装一个包，不动 App、不动仓库。

### 7.4 最大的一个「未知」，以及最低成本把它变成已知

| | |
|---|---|
| **未知** | **在 iPhone 13（4 GB）上，iSH 里跑真 DSH 的一轮 20 分钟真实回合（含工具调用）能不能活下来** —— 不是「能不能启动」（本次已实测：能），是「**能不能持续**」。它同时压三条线：V8 堆（512 MB 硬顶 vs 实测 479–563 MB 常驻）→ jetsam（每进程预算）、后台 48 CPU-s/60 s 的硬杀、以及 iSH 的 fork guard 天花板。 |
| **为什么它是最大的** | 其余几项（wasm / inotify / node 版本 / pty）都是**二值**的，跑一次就知道；只有「持续性」是概率的，而它恰恰决定了这个功能是「能演示」还是「能日常用」。仓库里已经踩过一次：`verify/HANDOVER.md:507-509` 记录到 `JetsamEvent-*.ips` **每约 10 秒一个**。 |
| **最低成本变成已知** | **不需要先做 (a) 的任何改造**。用现有的 App + 现有 iSH，跑一个**内存压力等价物**：<br>`node -e "const a=[];for(let i=0;i<40;i++){a.push(Buffer.alloc(50*1024*1024,1));console.log(i, Math.round(process.memoryUsage().rss/1048576)+'MB')}"`（在设备 iSH 里，前台跑一次、后台再跑一次）。<br>**判据**：打印到第几轮被杀 / 是否打印 `Killed` / 前后台阈值差多少。**这一个数字就能把「实测 479–563 MB 常驻」换算成「512 MB 堆够不够、能撑几个回合」。**<br>**耗时：10 分钟；成本：0 行代码。** |

---

## 附录 A：检索记录（含「未查到」项）

| 检索词 / 来源 | 结果 |
|---|---|
| `Kernarium iOS Linux open source project` / `Kernarium github iOS virtualization Linux` / `Kernarium iOS Linux container` | ✅ 命中，指向 `github.com/imxieyi/Kernarium` |
| GitHub API `GET /repos/imxieyi/Kernarium` | ✅ star 3,508 / fork 379 / GPL-2.0 / 创建 2026-11-07 |
| `raw.githubusercontent.com/imxieyi/Kernarium/main/{README.md,docs/*.md,darwin/**,Kernarium/**,Andarium/**}` | ✅ 全部取到并本地 grep |
| `Kernarium 在 iOS 上跑 Node.js / Docker 的先例` | ❌ **未查到**。仓库 `docs/`、`tests/`、`tools/rootfs/` 下无 Node 用例；Docker 只是 README 的目标陈述 |
| `Kernarium 整体相对原生的性能百分比` | ❌ **未查到**。只有单项微基准；`tests/perf/README.md` 明说比值是 workload ceiling |
| `Alpine 3.21 / 3.23 / edge 的 aarch64 nodejs 版本` | ✅ 22.23.5-r0 / 24.22.3-r0 / 26.13.1-r1（`pkgs.alpinelinux.org`） |
| `koffi linux-arm64 musl 预编译` | ✅ **有**（`@koromix/koffi-linux-arm64@3.1.1` 内含 `musl_arm64/koffi.node`，实测无 `GLIBC_` 符号） |
| `node-addon-system linux-arm64 musl` | ✅ **有**（tarball 内含 `bin/musl/system.node`） |
| `node-pty linux-arm64 musl` | ❌ **没有**（`prebuilds/linux-arm64/pty.node` 含 `GLIBC_`、无 musl） |
| `com.apple.developer.kernel.increased-memory-limit 是否要 Apple 审批` | ✅ 自服务能力（Apple DTS 确认走 Multicast 同流程），iOS 15.0+ |
| `StikDebug 最低 iOS` | ✅ **17.4**（官方 README：「1.0 – 17.3.X: Not supported」） |
| `Dopamine 支持 iPhone 13 / iOS 15.3.1` | ✅ 支持（A12–A15，15.0–16.5） |
| `TrollStore 能不能携带任意 entitlement` | ✅ 能（ldid 伪签名 + 重签保留） |
| `iOS 上跑 Node 的公开先例（越狱路线）` | ✅ `j0shua-SYSON/node-ios`（Node 22 / iOS 15 / Dopamine / `--jitless`）、`imcynic/nodejs-ios`（Node 18）、Procursus 的 nodejs 包 |
| **本次本地实测（非检索）** | 见 §5.3：13 个 V8 flag 逐个打表、`--jitless` 档起 `dsh web`（5.1 s / 479 MB / RPC 200）、上游 default 档起 `dsh web`（5.6 s / 563 MB）、`--jitless` 下 `typeof WebAssembly === 'undefined'`、musl 版 `koffi` / `node-addon-system` / `sharp` 的存在性 |

## 附录 B：本文引用的本仓文件与行号索引

| 主题 | 位置 |
|---|---|
| iSH 的 node flag 注入（4 处） | `OpenMinis-iOS15/deps/ish/kernel/exec.c:925`、`OpenMinis-iOS15/src/ios/iSH/ISHKernel.m:1025`、`OpenMinis-iOS15/src/ios/iSH/ISHShellExecutor.m:475`、`OpenMinis-iOS26/src/ios/iSH/ISHKernel.m:1267`、`OpenMinis-iOS26/src/ios/iSH/ISHShellExecutor.m:475` |
| inotify 空实现 | `OpenMinis-iOS15/deps/ish/kernel/inotify.c:31,46,49` |
| io_uring / epoll_pwait2 stub | `OpenMinis-iOS15/deps/ish/kernel/arch/arm64/calls.c:296-298,307` |
| epoll 拒绝普通文件（与 Linux 一致） | `OpenMinis-iOS15/deps/ish/kernel/epoll.c:55-60` |
| 线程 / clone | `OpenMinis-iOS15/deps/ish/kernel/fork.c:35,51,170` |
| socket 直通宿主 | `OpenMinis-iOS15/deps/ish/fs/sock.c:38,333` |
| Node 兼容性回归 227/0 | `OpenMinis-iOS15/deps/ish/benchmark/BENCHMARK_COMPAT.md:16,159` |
| ARM64 相对性能表 | `OpenMinis-iOS15/deps/ish/README_arm64.md:45,122,240` |
| Alpine rootfs 3.21 / aarch64 | `OpenMinis-iOS15/deps/prepare_alpine_rootfs.sh:30,32`；`OpenMinis-iOS26/src/ios/iSH/RootfsManager.swift:45,180` |
| 执行串行化 / 10 min 抢占 | `OpenMinis-iOS26/src/ios/Agent/ISH/ISHExecutionCoordinator.swift:57,96,112` |
| 按需 `apk add bash` | `OpenMinis-iOS26/src/ios/Agent/Shell/OnDemandBash.swift:85` |
| 后台保活 / `BGContinuedProcessingTask` | `OpenMinis-iOS26/src/ios/Agent/Background/BackgroundKeepAliveManager.swift:2134,2258`；`OpenMinis-iOS26/src/ios/Info.plist:264-266` |
| 后台 CPU 48 CPU-s 硬杀 | `OpenMinis-iOS15/docs/ish-bg-cpu-governor-design.md:16,24,39,113,271` |
| entitlement 全表 | `OpenMinis-iOS15/src/ios/Minis.entitlements`（31 行）、`OpenMinis-iOS26/src/ios/Minis.entitlements`（39 行） |
| ad-hoc 签名实现 | `OpenMinis-iOS26/.github/scripts/adhoc-sign.sh` |
| 部署目标 / 分发语境 | `OpenMinis-iOS26/.github/workflows/build-ipa.yml:5,8,550` |
| 远程客户端对的是 `/mobile/v1` 桥 | `OpenMinis-iOS26/src/ios/DSH/DSHRemoteClient.swift:149,203,211` |
| DSH 移植规模与两树差异 | `verify/HANDOVER.md:110`；本仓实测 66 文件 / 30,230 行，2 个文件不同 |
| PITFALLS 18–22 / PROGRESS P2 | `D:\AI\dsh-swift\docs\PITFALLS.md:198,227,239,250`；`D:\AI\dsh-swift\docs\PROGRESS.md:31,44,80` |
| 审计 REJECT 原文 | `docs/SWIFT-DSH-1TO1-DESIGN.md:16,382-401,411` |
| 宿主选型表 | `docs/ios26-dsh-host-selection.md:29-36` |
| 设备侧推算基线 | `docs/SWIFT-UI-ON-DEVICE-DSH.md:103-125,390-397` |
| DSH 的 `engines` | `…\@deepseek-ai\dsh\package.json:183-184` |
