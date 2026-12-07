# PROJECT-STATE — mini-dsh 现状总览

> 最后更新：2026-12-08
> 依据：`OpenMinis-iOS26@33639ca`（分支 `main`）、`OpenMinis-iOS15@cd2519b`（分支 `ios15`）、只读参考 `D:\AI\dsh-swift@2c84910`
> 本文只给事实与判断依据，**不替你做产品决策**。

---

## §0 一句话

**mini-dsh = OpenMinis 的成熟 iOS 界面 + 一份移植成 Swift 的 DSH agent 内核 + 一条能用的远程通道（手机连电脑上的 DSH 看输出流）。**
它有两个 worktree 对应两条线（iOS 26 / iOS 15），还有一个**从零重写的姊妹项目** `dsh-swift` 并存 —— 后者架构更干净、测试更多，但**还连不上 host**。

---

## §1 两条产品线

|  | **线 A：mini-dsh** | **线 B：dsh-swift** |
|---|---|---|
| 位置 | 本工作区 `D:\AI\OpenMinis-iOS-dev`（两 worktree） | `D:\AI\dsh-swift`（独立仓库，只读参考） |
| 仓库 | `czy20010112/openminis-dshcore` | `czy20010112/dsh-swift` |
| 分支 / HEAD | `main`=`33639ca`（iOS 16.2+）、`ios15`=`cd2519b`（iOS 15.0+） | `main`=`2c84910` |
| 最后提交 | 2026-10-28 | **2026-11-02** |
| 来源 | OpenMinis 成熟 UI + DSH 内核 Swift 移植 | 从零写的原生 DSH iOS 客户端 |
| bundle id | `com.openminis.minidsh` | `io.github.dshswift.app` |
| **能连真 host** | **是**（远程模式已工作；本机桥 `/info` 返回 200） | **否**（离线回放 `sample-session.json`） |
| 部署目标 | 16.2 / 15.0 | 15.0 |
| 测试 | 26 线 **537** / 15 线 **362**（含存量失败 11 / 9） | **241 全绿**（纯 Swift，Windows 上可 `swift test`） |
| 工程形态 | 手写 `Minis.xcodeproj`（同步文件夹 + `membershipExceptions`） | **XcodeGen**（`project.yml`，`.xcodeproj` 不入库） |
| 代码规模 | `src/ios` 694 文件 / 338,994 行 | `Sources` 18/3,324 + `App` 4/532 + `Tests` 15/2,829 |
| 许可 | GPL-3.0 | GPL-3.0 |

**线 B 缺的四段**（它自己的 `docs/PROGRESS.md` 记着）：`/connect` 传输实现 + Keychain、mux WebSocket + `session.follow`、`$events` 回包、壳层（会话列表/工作区/设置）。
**结论性的不对称**：线 A 是**唯一能跑通真 host 的活样本**（`DSHRemoteClient` 64 KB + `DSHRemoteStore` 63 KB 都是在真机上跑过的代码）；线 B 是**唯一有三层干净抽象 + 241 个测试的**。

---

## §2 目录结构地图（`OpenMinis-iOS26/src/ios`）

```
src/ios/
├── DSH/            66 文件   33,140 行   ← 我们加的（DSH 内核移植 + 远程）
├── Agent/         141 文件  101,521 行   ← OpenMinis 原生（Chat/MessageList/Background/…）
├── Views/         103 文件   78,270 行   ← OpenMinis 原生 UI
├── Providers/      75 文件   37,396 行   ← OpenMinis 原生（各 LLM provider）
├── MinisTests/    193 文件   44,514 行   ← 我们加的 + OpenMinis 测试
├── Debug/          24 文件   14,933 行   ← OpenMinis 原生（debug RPC / 面板）
├── Shared/         47 文件   10,550 行   ← OpenMinis 原生（容器/同步/本地化）
├── NativeOffloads/  8 文件    5,607 行   ← OpenMinis 原生
├── iSH/             8 文件    4,216 行   ← OpenMinis 原生（终端，走 deps/ish 子模块）
├── Diagnostics/     4 文件    2,179 行   ← OpenMinis 原生
├── FileProvider/    6 文件    1,344 行   ← OpenMinis 原生
├── WebApp/          7 文件    1,310 行   ← OpenMinis 原生
├── MinisUITests/    5 文件    1,546 行   ← 我们加的（验收测试）
├── AgentWidget/     2 文件      465 行   ← OpenMinis 原生（Live Activity）
├── ShareExtension/  2 文件      273 行   ← OpenMinis 原生
├── Minis.xcodeproj/                       ← 工程文件（手写 pbxproj）
├── Configs/                               ← 只有 ProviderCustomization.xcconfig.example（真文件 git 不跟踪）
└── *.lproj/ (17 种语言)                    ← 本地化目录（另有 Localizable.xcstrings）
```

四类归属：
- **上游的（OpenMinis 原样或小改）**：`Agent/`、`Views/`、`Providers/`、`Shared/`、`Debug/`、`NativeOffloads/`、`iSH/`、`Diagnostics/`、`FileProvider/`、`WebApp/`、`AgentWidget/`、`ShareExtension/`、`*.lproj/`；
- **我们加的**：`DSH/`（全部 66 个）、`MinisUITests/` 里的 4 个验收测试 + `Tests/` 夹具；
- **我们改了的**：`Minis.xcodeproj/project.pbxproj`（`membershipExceptions` 144 条）、`Info.plist`（iOS 26 后台标识符）、`Agent/Background/BackgroundKeepAliveManager.swift`（+452 行 iOS 26 保活）、`Views/Settings/EnhancedBackgroundSettingsView.swift`（+13 行开关）、`Agent/Chat/AIChatViewModel+BackgroundTask.swift`（+36 行过期策略）；
- **不在 `src/ios` 里的**：`deps/`（`ish`/`proot`/`ffmpeg-patch`/`lame`/`rclone-mobile`/`talloc` 子模块与构建脚本）、`scripts/`、`.github/workflows/build-ipa.yml`。

---

## §3 代码规模（命令可复现）

```powershell
cd D:\AI\OpenMinis-iOS-dev
$f = Get-ChildItem OpenMinis-iOS26\src\ios -Recurse -Filter *.swift -File
"{0} files / {1} lines" -f $f.Count, (($f | ForEach-Object { (Get-Content $_.FullName).Count } | Measure-Object -Sum).Sum)
# → 694 files / 338994 lines
```

| 线 | `src/ios` 合计 | `DSH/` | `Agent/` | `Views/` |
|---|---|---|---|---|
| 26 线（`main`） | **694 文件 / 338,994 行** | 66 / 33,140 | 141 / 101,521 | 103 / 78,270 |
| 15 线（`ios15`） | **510 文件 / 270,970 行** | 66 / 33,120 | 132 / 86,748 | 93 / 69,764 |

**DSH 内核里最重的 10 个文件**（说明它不轻）：
`DSHTurnDriver.swift` 150 KB · `DSHBundledSkills.swift` 100 KB · `DSHContextPanel.swift` 84 KB · `DSHTurnDriverRun.swift` 73 KB · `DSHRemoteClient.swift` 64 KB · `DSHRemoteStore.swift` 63 KB · `DSHWebSearch.swift` 58 KB · `DSHCompaction.swift` 57 KB · `DSHHostSession.swift` 51 KB · `DSHRemoteChatView.swift` 50 KB。

一句话判断：**UI（`Views`+`Agent` ≈ 180k 行）是 DSH 内核（33k 行）的 5.5 倍**。这就是「重写整个 UI」代价远大于「维护内核移植」的原因（另见 `docs/UPSTREAM-DELTA.md` §4 的 275–400 人日估算）。

---

## §4 能做什么 / 不能做什么

### 能
- 本机模式：接自己的 provider 跑完整 agent turn（system prompt、工具调度、循环护栏、压缩、spill、web search、plan/goal/todo）；
- **远程模式**：连一台跑着 DSH 的电脑，看到会话列表、对话、思考块、工具卡、正文流式输出，能发消息、取消、切模型、派生子代理（team spawn/message/interrupt）、批审批；
- 侧栏按工作区分组、搜索、拖拽、角标；
- iSH 终端（本地 shell）；
- 17 种语言的本地化；
- 双线：iOS 15.0+ 与 iOS 16.2+ 各一个包。

### 不能
- **`group fallback`（主模型被限流就静默换下一个成员）没保住** —— `DSHTurnDriver` 只跟构造它的那一个 provider 说话，主模型挂了整个 turn 失败。见 `src/ios/DSH/README.md`；
- **本地偶发的气泡重叠未复现也未洗清**（README Known gaps 有写；探针在四个边沿上都没抓到，但复现需要「含单行截断工具行的长会话且滚到该行」）；
- **iOS 26 后台保活无真机可验**（设备只有 iPhone 13 / 15.3.1）；
- **远程列表页的上下文进度条与侧栏副标题现在是空的**（DSH 0.2.2 摘掉了 projection，见 §5.5）；
- 没有 iOS 26 真机，所有 iOS 26 专属路径（`BGContinuedProcessingTask`、`NavigationStack` 原生形态）都只有模拟器/编译证据。

---

## §5 已知缺陷

**5.1 测试 target 曾整整一个月编不过（2026-09-29 → 2026-12 修复）**
三层原因：131 个 `Standalone/` 顶层脚本被同步文件夹编进 target（3019 条 `expressions are not allowed at the top level`）；`ThinkingLevelTests` 缺 `@testable import Minis` 编不过、于是被加进例外名单；22 个 app 源文件被同时编进测试 bundle，导致两份同名类型。
为什么没被发现：CI 只编 app（`xcodebuild build`），而本地编 tests 会先死在 x86_64 的 FFmpeg 链接错误上，**根本走不到编译阶段**。
现在：26 线 `537 tests / 11 failures`、15 线 `362 / 9`，失败全部是存量，已单列在 `verify/ACCEPTANCE-MATRIX.md`。

**5.2 两线测试集不同**
26 线独有的 17 个测试类、15 线独有的 1 个（`SharedContainerStoreFallback`）、同类但用例数不同的 2 个（`ContextPolicyTests` 44/37、`ThinkingRulesRegressionTests` 32/26）。**「两棵树跑同一套测试」这句话是假的。**

**5.3 iOS 26 后台保活：已移植、默认关闭、无真机验证**
`BGContinuedProcessingTask`；四项显式未搬（`LocationLAMode`、`laRestartAfterTask`、调试 RPC、设置 UI 已补），见 `verify/PORT-NOTES.md`。

**5.4 本地偶发重叠：未复现，不清洗**
三个报告过的重叠症状里，前两个（发送后压正文、切思考块错位）已有探针证据结案；第三个（普通本地聊天偶发）**未复现也未证明不存在**。

**5.5 远程投影摘要退化（P0）**
DSH 0.2.2 把 `contextPressure`/`turnOutline`/`sessionStats` 标成 `SessionProjectionSummaryExcluded`（`usage-projection.js:187` `summary: false`；`list.js:293` 只传 `summaryKeys()`）。**后果：`/dsh/sessions` 列表的上下文条、侧栏副标题全空。** 修法两选一，见 `docs/UPSTREAM-DELTA.md` §3 P0-1（推荐桥侧补，Swift 一行不改）。

**5.6 构建机迁移留下的悬空引用**
文档与脚本里大量 `m2` / `~/om-ios26` / `~/openminis-dshcore` 已作废（现在是对 `m5` 的 SSH 隧道，且 m5 上还没有镜像目录）。`_tools/m2-build.ps1` 名字与路径都需要更新或标注。

---

## §6 发布与版本策略

- 两条线各发一个包，tag 形式 `build-NNN`；
- `ipa/` 只留最新构建；投放点 `F:\smb\ipa`（附带 `BUILD.txt`：sha256 / 字节 / commit / 已验证-未验证清单）；
- CI `.github/workflows/build-ipa.yml`：15 线 job `ref: ios15`，26 线 job `ref: main` 且存在性探测测 `main`；
- **CI artifact ≠ release artifact**：release 包是对 tag 本地构建的，CI artifact 来自触发那次的 commit，字节数接近只是同构建设置的巧合；
- 灰度方式：手机上用 `ios-mcp` 装 ad-hoc 签名的 IPA（设备已越狱）。

---

## §7 许可

GPL-3.0。上游 OpenMinis 也是 GPL-3.0。对外发布 IPA 时保留 §5(a) 声明（源码可得）。
`deps/ish`（GPL-2.0-or-later，且链入 GPL-2.0-only 的 Linux 内核）与主程序的 GPL-3.0 相容性已被调研过，结论见 `docs/LINUX-ON-DEVICE-STUDY.md`。

---

## §8 两条线怎么选（只摆事实）

| 维度 | 线 A：mini-dsh | 线 B：dsh-swift |
|---|---|---|
| 现在能连真 host？ | **能** | 不能 |
| 测试覆盖核心逻辑？ | 537 / 362（含 11 / 9 存量失败），核心靠自测脚本 + 门禁 26 项 | **241 全绿**，纯 SwiftPM，Windows 可跑 |
| 架构干净度 | 与 OpenMinis 深度耦合（`ChatMessage`/`ChatStore`/UIKit 生命周期） | 三层分离，核心不碰 UIKit |
| 补完剩余工作 | 已可用，剩下的是移植上游 | 缺四段（配对传输 / mux+follow / `$events` 回包 / 壳层），`docs/UPSTREAM-DELTA.md` §4 估算 **10–14 人日** |
| 丢掉的成本 | — | 丢掉 `Views`+`Agent` ≈ 180k 行的成熟呈现层，重写估算 **275–400 人日** |
| 跟随上游的负担 | 每 release 要移植（实测 `1.14→1.15`：197 文件 / +55,992 行） | 不跟随 OpenMinis，只跟随 DSH 协议 |

`docs/UPSTREAM-DELTA.md` §4 的推荐是 **(A) 跟随 + (C) 有限混合**（把线 B 的协议层当对拍金标，不动运行时），并给了 4 条写死的切换触发条件。**这是那份文档的判断，不是本文的**；本文只提供上表。

---

## §9 相关文档

| 文档 | 讲什么 |
|---|---|
| `docs/ARCHITECTURE.md` | 两条执行路径怎么在同一个 UI 汇合；9 条不变量 |
| `docs/REMOTE-STREAMING.md` | 远程链路全解：25 个端点、SSE、鉴权/吊销三段判据、游标、调试 |
| `docs/DEVELOPMENT-GUIDE.md` | 操作手册：闸、构建、常见故障 |
| `docs/UPSTREAM-DELTA.md` | 上游最新版本、A/B/C 决策、16 条旧文档矛盾 |
| `docs/LINUX-ON-DEVICE-STUDY.md` | 设备上跑真 Linux 跑 DSH 的可行性 |
| `verify/ACCEPTANCE-MATRIX.md` | 验收矩阵（52+ 条 claim） |
| `verify/PORT-NOTES.md` | iOS 26 后台保活移植笔记 |
