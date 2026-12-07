# 上游变更分析 + 升级策略（OpenMinis × DSH）

**范围**：只读代码、查资料、写结论。未修改 `src/ios/**`，未 commit，未 push，未 `npm install`。
**数据采集时间**：2026-12-08 00:43 → 01:15 +08:00
**仓库**：`D:\AI\OpenMinis-iOS-dev`（`OpenMinis-iOS26` = `main` = `0905f00`（含本轮文档提交；代码内容仍等同 `33639ca`，`git diff --name-only 33639ca 0905f00 -- src/ios` = 0）；`OpenMinis-iOS15` = `ios15` = `cd2519b`；两者最后提交均为 2026-10-28T18:48:27+08:00）
**行数口径**：文中「行」有**两套**，凡是数字可能被拿来对比的地方都标注了口径 —— **物理行**（`(Get-Content x).Count`，含空行）与**非空行**（`Where-Object { $_.Trim() -ne '' }`）。26 线 `src/ios` 两者分别是 **338,994** 与 **311,454**（差 8.1%）。**跨项目比较（本文件 §4）统一用非空行**，因为 dsh-swift 的空行密度与 mini-dsh 不同，用物理行会夸大差距。

---

## 0. 一句话结论（先给判决）

**两个上游都已经和我们齐平，现在没有任何「必须追」的新代码。**

- **OpenMinis iOS 线自 2026-10-25 的 `1.15` 起，一行 iOS 代码都没再改过。** `upstream26/main`（`1a71df0`，2026-10-26）比 `1.15` 只多 **3 个 commit / 9 个文件 / +542−15 行，且 `src/ios` 命中数为 0**——全部是 Android 与 `src/shared` 的 Go/network 改动。之后 10 个 `0-beta-build39..48` tag（taggerdate 到 2026-12-03）**全部 peel 到同一个 commit `1a71df0`**，subject 全是 `Android 1.16-beta.N`，没有新代码。
- **DSH 我们已经在最新稳定版上。** npm `latest` = `0.2.2-rc.5` = 本机安装版；比它新的只有 `0.2.3-alpha.4`（prerelease，2026-12-05）。
- 所以真正该干的事**不是「追新版」，而是「把 1.14→1.15 里当初没取的那几块补上」**，并且**先修 DSH 0.2.2 已经打断我们桥的三处投影契约**（§5.2，这是唯一一处「现在就是坏的」）。

判决：**走 (A) 跟随 OpenMinis + (C) 有限混合**，不做 (B) 迁移到 dsh-swift。理由与触发条件见 §4。

---

## 1. 上游现状

### 1.1 OpenMinis — iOS 26 线（`upstream26` = https://github.com/OpenMinis/OpenMinis.git）

最后一个 **release tag 是 `1.15`**，它是一个 annotated tag：

```console
$ git -C OpenMinis-iOS26 rev-parse 1.15
ed6dbf3be77b1c70facb28cf41fab935b967ff21          # ← tag 对象
$ git -C OpenMinis-iOS26 rev-parse '1.15^{commit}'
6eda5523a9c14fa8edc4fd9fb72e643fe47f23be          # ← 真正的 commit
$ git -C OpenMinis-iOS26 log -1 --format='%H %ad %s' --date=iso-strict 1.15
6eda5523a9c14fa8edc4fd9fb72e643fe47f23be 2026-10-25T20:27:41+08:00 Merge pull request #491 from OpenMinis/v1.15
$ git -C OpenMinis-iOS26 for-each-ref --format='%(taggerdate:iso-strict) %(taggername)' refs/tags/1.15
2026-10-25T20:49:58+08:00 Ethan
```

`main` 的 HEAD：

```console
$ git -C OpenMinis-iOS26 log -1 --format='%H %ad %s' --date=iso-strict upstream26/main
1a71df0f381cefde80bf912b723de6f9831bc177 2026-10-26T19:16:16+08:00 Merge pull request #495 from OpenMinis/android-1.15-tailscale-fix
```

**fetch 的坑已确认**（与任务描述一致）：不加 `--force` 会因 tag 冲突失败。实测：

```console
$ git -C OpenMinis-iOS26 fetch upstream26 --tags --force
From https://github.com/OpenMinis/OpenMinis
 t [tag update]      0-beta-build33 -> 0-beta-build33
 t [tag update]      0-beta-build34 -> 0-beta-build34
 t [tag update]      0.22-preview   -> 0.22-preview
 t [tag update]      1.12           -> 1.12
 t [tag update]      1.13           -> 1.13
 t [tag update]      1.14           -> 1.14
```

> **注意：`1.12/1.13/1.14` 的 tag 对象被上游改写过**（本地原先是另一批对象）。但 **peel 后的 commit 没变**，所以内容比对不受影响，`b4c0661`（`1.14^{}`）依然是 `2026-09-29T23:13:48+08:00 Merge pull request #408 from OpenMinis/v1.14`。

#### 1.15 → 现在：内容差异（必须做内容比对，不能看 ancestry）

```console
$ git -C OpenMinis-iOS26 diff --stat 1.15 upstream26/main
 ...(9 files changed, 542 insertions(+), 15 deletions(-))
$ git -C OpenMinis-iOS26 diff --name-status 1.15 upstream26/main
A  deps/rclone-mobile/nethub/dial_tailnet_test.go
M  deps/rclone-mobile/nethub/dns.go
M  deps/rclone-mobile/nethub/nethub.go
M  deps/rclone-mobile/nethub/udp.go
M  deps/rclone-mobile/tsnet/proxyview.go
M  deps/rclone-mobile/tsnet/tsnet.go
M  src/android/app/build.gradle.kts
M  src/shared/network/README.md
M  src/shared/network/route_vectors.json
$ git -C OpenMinis-iOS26 diff --name-only 1.15 upstream26/main | Select-String 'src/ios' | Measure-Object | Select Count
Count: 0
$ git -C OpenMinis-iOS26 diff --stat 1.15 upstream26/main -- src/ios
(空)
```

**9 个文件、+542/−15、`src/ios` 零命中。** commit 只有 3 个（2 个非 merge）：

```console
$ git -C OpenMinis-iOS26 log --oneline --no-merges 1.15..upstream26/main
b518a7c chore(android): version 1.15 (versionCode 37), the stable release rebuilt with the Tailscale exit-node fix
ee718c6 fix(network,go): traffic through a Tailscale exit node works - host names dial IPv4 first, ...
```

#### 那些很新的 tag 是什么

```console
$ # 逐个 peel（注意 tag 对象 ≠ commit）
0-beta-build39     tagobj=c8bfb164 commit=1a71df0f date=2026-11-02 :: Android 1.16-beta.1 (build 39)
0-beta-build43     tagobj=84b2f769 commit=1a71df0f date=2026-11-10 :: Android 1.16-beta.5 (build 43)
0-beta-build48     tagobj=c699ba97 commit=1a71df0f date=2026-12-03 :: Android 1.16-beta.10 (build 48)
$ git -C OpenMinis-iOS26 rev-list '0-beta-build48^{commit}' ^upstream26/main | Measure-Object | Select Count
Count: 0        # 没有任何 commit 是 build48 独有而不在 main 里的
```

**结论：截至 2026-12-08，Android 侧在 1.16-beta.10 迭代，iOS 侧停在 1.15，`main` 的 iOS 内容 = `1.15`。** `refs/pull/*` 里也没有更新的 iOS 分支（最新的 `/495/head` = `b518a7c`，即 main 的 Android 修正）。

### 1.2 OpenMinis — iOS 15 线（`upstream` = https://github.com/zhaoxiufei/OpenMinis.git）

```console
$ git -C OpenMinis-iOS26 log -1 --format='%H %ad %s' --date=iso-strict upstream/main
d3cfba6e040f76742b3334b5bc7354d6036b0896 2026-09-06T00:10:04+08:00 fix: correct regex pattern for br tag in markdown renderer and bump build to 3
$ git -C OpenMinis-iOS26 ls-remote --tags upstream
7d7e6c351978c54e075c8fc0cce88b615c9d1f06	refs/tags/v1.13-ios15      # 只有这一个
```

**这是一条沉睡的镜像线：最后提交 2026-09-06，唯一 tag 是 `v1.13-ios15`，此后 3 个月无更新。** 它不构成「上游」，只构成我们 15 线的历史起点。**不需要跟。**

### 1.3 DSH（`@deepseek-ai/dsh`）

```console
$ Get-Content ...\node_modules\@deepseek-ai\dsh\package.json | Select-Object -First 4
{
  "name": "@deepseek-ai/dsh",
  "description": "dsh CLI: profile launch, plugin management, and configuration inspection",
  "version": "0.2.2-rc.5",

$ npm view @deepseek-ai/dsh dist-tags --json
{
  "next":   "0.2.2-rc.5",
  "latest": "0.2.2-rc.5",
  "alpha":  "0.2.3-alpha.4"
}

$ npm view @deepseek-ai/dsh time --json | (尾部)
  "0.2.2-rc.4": "2026-11-17T17:03:03.170Z",
  "0.2.2-rc.5": "2026-11-18T13:17:23.604Z",     ← 本机 = latest
  "0.2.3-alpha.1": "2026-11-22T03:45:26.697Z",
  "0.2.3-alpha.4": "2026-12-05T14:21:08.798Z",  ← 唯一更新的，prerelease
$ npm view @deepseek-ai/dsh versions --json | Measure-Object   # 历史共 50 个版本
Count: 50
```

| 项 | 值 |
|---|---|
| 本机版本 | `0.2.2-rc.5`（发布 2026-11-18 13:17 UTC） |
| npm `latest` | `0.2.2-rc.5` — **相同** |
| npm `next` | `0.2.2-rc.5` — 相同 |
| npm `alpha` | `0.2.3-alpha.4`（2026-12-05） — 领先 **一个 alpha** |
| 隔了多少个版本 | **0 个稳定版，1 个 alpha** |

**活体证据：本机此刻就有一个 0.2.2-rc.5 的 `dsh web` 在跑，并且手机桥是活的。**

```console
$ (Get-CimInstance Win32_Process -Filter "ProcessId=52748").CommandLine
...\node_modules\@deepseek-ai\dsh\lib\bin.js web --no-open
$ Get-NetTCPConnection -LocalPort 18788 -State Listen
LocalAddress LocalPort OwningProcess
127.0.0.1        18788 52748
$ Invoke-WebRequest 'http://127.0.0.1:18788/mobile/v1/info'
status=200
{"protocolVersion":1,"serverId":"5b7c8f40-...","name":"DS Bot","capabilities":{...,"approvals":true,...}}
```

所以 §5 的契约审计可以**不靠读代码**，而是「读代码 + 活体对拍」。

### 1.4 DSH 的官方更新日志

DSH 在发布包里自带**结构化升级指南**，不是 CHANGELOG 而是「从 vT 升到下一版要改什么」：

```console
$ ...\dsh\docs\upgrade-guide\README.md 开头
Generated when @deepseek-ai/dsh is packed. A v<T> section lists what to change when upgrading
from release vT to the release after it; vT is the release being left, not the target.
$ 每版本 guide 数（145 个主题，15 个版本段）
v0.2.1-rc.2    33      v0.2.2-alpha.2  22
v0.2.1-rc.3    13      v0.2.2-alpha.3   5
v0.2.1-rc.4     3      v0.2.2-rc.1     19
                       v0.2.2-rc.3      1
                       v0.2.2-rc.4      1
```

`0.2.1-rc.5 → 0.2.2-rc.5` 累计 **48 条 guide**（上面 5 段之和）。**这个目录本身就是升级检查清单**，不需要去 GitHub 找 release notes（GitHub 仓库只有 README，明确写着 *"THERE WILL BE COMPATIBILITY-BREAKING CHANGES"*）。

> ⚠️ **一个必须注意的发布顺序异常**：`v0.2.2-alpha.2` 的 guide 段（22 条）在**时间上早于** `0.2.1-rc.5`：
> ```
> "0.2.1-rc.4":    "2026-10-26T15:28:13Z",
> "0.2.2-alpha.2": "2026-10-27T19:10:28Z",   ← alpha 先发
> "0.2.1-rc.5":    "2026-10-29T14:15:23Z",   ← rc 后发
> ```
> 所以「从 `0.2.1-rc.5` 升级」严格说**不该包含 `v0.2.2-alpha.2` 那 22 条**（那是从 `0.2.2-alpha.2` 往后的内容，而 `0.2.1-rc.5` 在时间上晚于它）。
> **但我把 22 条算进来了**，理由：`v<T>` 段描述的是「离开 vT 之后要改什么」，而 `0.2.1-rc.5` 的分支点在 `0.2.2-alpha.2` 之前（`0.2.1-rc.5` 是 rc 线的收尾，不是 feature 线）。**保守取全集 48 条比漏读安全**——多读 22 条的成本是几分钟，漏读一条的成本是一个静默坏掉的契约。
> **对本次结论无影响**：§5.2 真正被打中的三条（`projection-snapshot-scope`、`projection-event-frames`、`prompt.mode`）都能在**源码里当场对拍**，不依赖 guide 计数。

---

## 2. OpenMinis 1.15 → 现在 的变更清单（按类别）

### 2.1 结论：这一段是**空的**

`1.15..upstream26/main` 的 `src/ios` 差异为 0 行（§1.1）。按四类判据：

| 类别 | 条目 | 文件 | 规模 | 对我们影响 |
|---|---|---|---|---|
| **忽略**（不适用 iOS） | Tailscale exit-node 路由修正 | `deps/rclone-mobile/{nethub,tsnet}/*.go` 6 个 | +518/−10 | **零**。iOS 侧 `RcloneBridge.swift` 在 1.14 就已存在，1.15 的 Delta 全在 Go 层且只被 Android 走到 |
| **忽略** | Android 版本号 | `src/android/app/build.gradle.kts` | +2/−2 | 零 |
| **忽略** | 路由向量/文档 | `src/shared/network/*` 2 个 | +22/−4 | 零（我们不含 Android） |

**所以「1.15 → 现在」没有必移植、没有可选、没有 A/B/C 决策。** 下面的 §2.2 是**「1.14 → 1.15」**——那才是我们真正欠的账，也是这份文档的实际内容。

### 2.2 我们真正欠的账：1.14（`b4c0661`）→ 1.15（`6eda552`）

规模（复算，与旧审计一致）：

```console
$ git -C OpenMinis-iOS26 diff --shortstat b4c0661 1.15
 2173 files changed, 376384 insertions(+), 64029 deletions(-)
$ git -C OpenMinis-iOS26 diff --shortstat b4c0661 1.15 -- src/ios
 751 files changed, 206520 insertions(+), 55559 deletions(-)
```

#### 分类一：结构性拆分（这是全部成本所在）

| # | 是什么 | 在哪些文件 | 规模 | 对我们的影响 |
|---|---|---|---|---|
| **R1** | `CollectionViewMessageListV3.swift` 拆成协调器 | `Agent/MessageList/CollectionViewMessageListV3/{Coordinator(15),Cells(6),Search(6),Sheets(2),Support(3),主文件(1)}` | 原文件 **5901 行**（1.14）→ **35 个文件** | 我们的 overlap 补丁（+472/−20）住在这个文件里 |
| **R2** | `AIChatView.swift` 拆 | `Views/Chat/AIChatView/{+11 个 extension, Composer(6), Overlays(4), Sheets(6), Support(5), Toolbar(3), 主文件(1)}` | 原文件 **7008 行** → **37 个文件** | 我们的 +527/−68 要重新安家 |
| **R3** | `SelectableMarkdownView.swift` 拆 | `Views/Chat/Markdown/{Attachments(10),Bridge(5),Media(2),Rendering(1),Support(5),TextKit(7)}` | 原文件 **9681 行** → **33 个文件** | 我们的 +70/−41（AppFont/theme）要重新安家 |
| **R4** | `ContentView.swift` 拆 | `Views/ContentView/*` | 原文件 **8783 行** → **33 个文件** | 我们的 +282/−65（DSH 侧栏/远程路由入口）要重新安家 |
| **R5** | `AIChatViewModel.swift` 掏空 | `Agent/Chat/AIChatViewModel+*.swift` **36 个** | −6414 行（上游） | 我们的 +583/−55 |
| **R6** | `ChatStore.swift` 掏空 | `Agent/Chat/ChatStore+*.swift` **20 个** | −8406 行（上游） | 我们的 +225/−8（DSH 持久化钩子） |

> ⚠️ **旧审计的三个拆分文件数全部偏低**，见 §7.1。实测：MessageList **35**（旧写 33）、AIChatView **37**（旧写 35）、Markdown **33**（旧写 22）；另有一个旧审计没提的 `Views/ContentView/*` **33 个**。

#### 分类二：新能力（自洽、可单独取）

| # | 是什么 | 文件 | 规模 | 影响 |
|---|---|---|---|---|
| N1 | 会话内搜索 | `…/Search/ChatSearch{Controller,Engine,Highlights,MarkdownText,Units,DebugRPC}.swift` + `AIChatView/Overlays/ChatSearchBar.swift` | 7 + 1 | 落在 R1/R2 的地盘里，必须**先完成拆分**才能取 |
| N2 | 工具调用折叠 | `ToolFoldPlanner.swift`、`Cells/BridgedToolGroupV3.swift`、`Coordinator+ToolFolding.swift` | 3 | 新 `MessageListItem.toolGroup` case，两条线都要改 |
| N3 | `user_ask` 卡片 | `Agent/Chat/UserAsk{Core,Center,Settings}.swift`、`AIChatViewModel+UserAsk.swift`、`Views/Chat/UserAskCardView.swift` + 11 个测试 | 5 + 11 | 与 DSH 的 `ask_user_question` **schema 不同**，见 §3.5 |
| N4 | 配置注册表 + 审计 + 确认闸门 | `Shared/Config/**` | 18 个新文件 | 自成体系，可独立取 |
| N5 | 共享/导出 | `ChatShareModel`、`ChatExportRenderer`、`ShareExtension/*`、`Shared/PendingShare.swift`、`InjectedTweakSelectorGuard.m` | ~10 | 含越狱注入防护，见 §3.2 |
| N6 | 备份到目录/rclone remote | `Agent/Backup/**` 7 个 + `deps/rclone-mobile` 52 个 Go | 7 + 52 | iOS 侧 +129/−24；Go 侧不取 |
| N7 | iSH 1.15 / AOJIT | `deps/ish` submodule、`src/ios/AOJITRestore/*`、`deps/build_aot.sh` | 6 + submodule | **本 clone 未 init submodule，无法读 C 侧** |
| N8 | iOS 单测 runner | `scripts/ios-unit-tests.sh`、`MinisTests/**`（286 个文件被改） | 286 | 测试基建 |

#### 分类三：安全 / 诊断（这几条是当初真正该取的）

| # | 是什么 | 证据 | 规模 | 判决 |
|---|---|---|---|---|
| **S1** | `LogRedaction.swift` 日志脱敏 | `git grep -l LogRedaction 1.15 -- src/ios` = **13 个文件**（我们 = **0**）；`LogRedaction.swift` 只 `import Foundation`，**自洽**。文件自己的注释：*"one day of logs was 73 MB with token prefixes in it, and those logs get exported and shared"* | 1 新文件 + 13 处调用 | **必移植 / A** |
| **C1** | `Diagnostics/CrashBreadcrumbs*` + `CrashSignalHandler` + `CrashSignalPolicy` + `CrashReporter` | `git grep -l CrashBreadcrumb 1.15 -- src/ios` = **15 个文件**（我们 = **0**） | ~15 新文件 | **必移植 / A** |
| C2 | `Debug/HangDetector.h/.m` + `Diagnostics/ResourceSampler.swift` | 1.15 新增 | 2 | 可选（我们已有 `StreamingHangLogger`） |
| C3 | `Shared/Config/**` 的审计链（`ConfigAuditLog`、`ConfigConfirmationGate`） | 18 文件 | 18 | 可选 / A |

#### 分类四：明确**不取**的

| # | 是什么 | 为什么 |
|---|---|---|
| X1 | R1/R2/R3/R4 的**整块文件布局迁移** | 见 §4.5：它不修任何我们已知的缺陷，成本是 197 个呈现文件的合并 |
| X2 | `deps/rclone-mobile` 的 52 个 Go 文件（tsnet/nethub/netfs） | iOS 侧无新增调用点：`RcloneBridge.swift` **1.14 就有**，1.15 未改它 |
| X3 | 35 处新 `#available` | 全在 availability 分支内，且 1.15 **没有**抬高 deployment target（见 §7.2） |
| X4 | 5 种新语言（it/nl/hu/cs/fa） | 纯 Android 提交，iOS catalogue 顺带带 key |
| X5 | `user_ask` 卡片（N3） | 与 DSH 的 `ask_user_question` 不是同一套 schema，见 §3.5 |

---

## 3. 三选一决策：每个变更走哪条路

**判据定义**
- **(A) 能直接引入**：文件我们在 `1.14..HEAD` 里**从未改过**，且它不依赖 1.15 的拆分结构 → `git checkout 1.15:<path>` 即可用。证据 = 「该文件在 `1.14..HEAD` 的改动行数 = 0」。
- **(B) 需要手写转接层**：上游改了接口/数据结构，逻辑可复用；或者我们改过这个文件（有重叠）。证据 = 「该文件与 1.14 基线的重合度 < 100%」+「上游对应符号在我们树里存在/缺失」。
- **(C) 只能 Swift 重写**：上游实现引用了我们树里**不存在**的符号。证据 = 具体到 `cannot find 'X' in scope` 的那个 `X` 在我们树里的出现次数 = 0。

### 3.0 两条线的重叠面（A 的可行性边界）

```console
$ # 上游 1.14→1.15 改过的 src/ios 文件
751
$ # 我们 1.14→HEAD 改过的 src/ios 文件
265
$ # 交集（两边都动过）
92
$ # 上游改过、我们从未碰过（纯 A 候选）
659
$ # 在旧 HEAD 4152aa3 上的交集中：74 个 src/ios + 4 个非 src/ios = 78
```

659 个纯 A 候选的分布（大头是上游自己新增的测试与拆分产物，**不是**都能无脑 checkout）：

```
286  src/ios/MinisTests/Standalone      ← 上游新测试
 81  src/ios/Views/Chat                 ← 拆出来的新文件，依赖 Coordinator
 55  src/ios/Agent/Chat                 ← 同上
 36  src/ios/Agent/MessageList          ← 同上
 33  src/ios/Views/ContentView          ← 同上
 18  src/ios/Shared/Config              ← 真·自洽（N4）
  7  src/ios/Agent/Backup               ← 依赖 rclone
  ...
```

> **关键区分**：`Views/Chat` 下那 81 个文件是第 1 次出现在 1.15 里的**拆分产物**，我们当然「没改过」，但它们 `import`/调用 `MessageListV3Coordinator+*`，单独 checkout 会得到 `cannot find type 'MessageListV3Coordinator' in scope`。**「没改过」不等于「能直接引入」**——这正是这份文档要逐条判的原因。

### 3.1 我们的文件与 1.14 基线的重合度（A/B 分界的硬证据）

对每个「两边都动过」的文件，算 `(基线行数 − 我们的改动行数) / 基线行数`：

| 文件 | 1.14 基线行数 | 我们 +/− | 与基线相同 | 判 |
|---|---:|---:|---:|---|
| `Views/Chat/ChatInputBar.swift` | 2403 | +46/−14 | **97.5%** | A 可行 |
| `Providers/OpenAI/OpenAIAgentProvider.swift` | 2483 | +47/−5 | **97.9%** | A 可行 |
| `Views/Settings/BackupRestoreView.swift` | 1515 | +20/−20 | **97.4%** | A 可行 |
| `Views/Chat/ToolLiveSheet.swift` | 3403 | +65/−65 | **96.2%** | A 可行 |
| `Providers/ModelsDevAPI.swift` | 1013 | +38/−4 | **95.9%** | A 可行 |
| `Views/Providers/UnifiedModelPicker.swift` | 1546 | +36/−36 | **95.3%** | A 可行 |
| `Agent/Session/SkillStore.swift` | 2548 | +117/−5 | **95.2%** | A 可行 |
| `Views/Chat/ChatMessageViews.swift` | 884 | +29/−14 | **95.1%** | A 可行 |
| `Agent/BrowserUse/BrowserUseManager.swift` | 3054 | +148/−12 | **94.8%** | A 可行 |
| `Views/Providers/ProviderInstanceDetailView.swift` | 1882 | +66/−36 | **94.6%** | A 可行 |
| `Views/Chat/AssistantBlockView.swift` | 1186 | +57/−17 | **93.8%** | A 可行 |
| `Agent/MessageList/MessageListLayout.swift` | 1015 | +72/−8 | **92.1%** | A 可行 |
| `Agent/Chat/AIChatViewModel+Compaction.swift` | 1852 | +189/−1 | **89.7%** | B 轻 |
| `Agent/MessageList/MessageListInfrastructure.swift` | 1189 | +110/−15 | **89.5%** | B 轻 |
| `Providers/OpenAI/OpenAIModelsAPI.swift` | 449 | +66/−1 | **85.1%** | B 轻 |
| `Agent/Chat/AIChatViewModel+Offloading.swift` | 1132 | +137/−49 | **83.6%** | B |
| `Agent/Chat/AIChatViewModel+ConcurrentTools.swift` | 1223 | +195/−14 | **82.9%** | B |
| `Agent/Chat/AIChatViewModel+RequestBudget.swift` | 394 | +59/−13 | **81.7%** | **B**（见 §3.3） |
| `Agent/Chat/AIChatViewModel+FileTools.swift` | 921 | +172/−10 | **80.2%** | B |
| `Agent/ToolLoopDetector.swift` | 371 | +77/−7 | **77.4%** | B |
| `Providers/AgentProvider.swift` | 326 | +136/−0 | **58.3%** | **B 重**（我们几乎重写） |

> **注意**：`AIChatView.swift` / `CollectionViewMessageListV3.swift` / `SelectableMarkdownView.swift` / `ContentView.swift` 四个文件**没有出现在这张表里**，因为它们在 1.15 被**删除**了（100% 拆分），不适用「重合度」这个概念——它们只能走 §4.5 的决策。

### 3.2 逐条决策

#### D-1 ｜ `Shared/LogRedaction.swift`（S1） → **(A)**

- **证据**：1.15 新增；`1.14..HEAD` 中该路径改动 = 0（文件不存在于 1.14，也不存在于我们树）；文件只 `import Foundation`；1.15 里有 13 个文件引用它。
- **做法**：`git checkout 1.15:src/ios/Shared/LogRedaction.swift`，然后逐个把 13 个调用点接上。调用点分两类：
  - `Providers/{Anthropic,OpenAI,Gemini,OpenRouter}/*` —— 这些文件我们**基本没动**（重合度 85–98%），A 可行；
  - `Diagnostics/CrashDiagnosticsExport.swift`、`Views/Settings/CrashDiagnosticsView.swift` —— 属于 C1 的簇，跟 C1 一起取。
- **代价**：0.5 人日。**判据**：`git grep -c 'LogRedaction' HEAD -- src/ios` 从 0 变成 ≥13，且设一个 `ANTHROPIC_API_KEY` 跑一次请求后 `[AIChatVM]`/`[WebSearch]` 行里搜不到该 key 的前 8 位。

#### D-2 ｜ `Diagnostics/CrashBreadcrumbs*` 簇（C1） → **(A)**

- **证据**：1.15 新增 15 个文件（`git grep -l CrashBreadcrumb 1.15` = 15）；我们树 = 0。
- **做法**：整簇 checkout。**唯一依赖**是 `LogRedaction`（`CrashDiagnosticsExport.swift` 引用它）→ 必须与 D-1 同批。
- **代价**：1 人日（要接 `AppDelegate` 的启动钩子）。**判据**：debug build 里人为 `abort()` 一次，`CrashDiagnosticsExport` 能列出一条带 breadcrumb 的文件。

#### D-3 ｜ `AIChatViewModel+RequestBudget.swift` 的 `droppedIds` 修复 → **(B)**

这是**唯一一条「我们确实有 bug、上游确实修了」的条目**，值得单列。

- **我们的代码仍然是错的**（`HEAD:src/ios/Agent/Chat/AIChatViewModel+RequestBudget.swift:51`）：
  ```swift
  let id = ObjectIdentifier(img.data as AnyObject).hashValue
  ```
- 上游 1.15 的注释把后果写得比旧审计更清楚（`1.15:...RequestBudget.swift:28-32`）：
  > `[T-budget-position-ids] They used to be ObjectIdentifier(data as AnyObject) hashes: that boxes the Data in a fresh, short-lived bridge object on every call, the freed address is reused, and every image got the same id - the plan dropped "1" image, the rewrite then matched all of them, and every placeholder named the last path resolved.`
- 上游改成「位置 id」（`droppedIds: Set<Int>` = 时间序的 message index + part index），并顺带加了 `ModelImageGate`（1.15 同文件 :633-936，~300 行）。
- **为什么是 B 不是 A**：该文件我们改过 +59/−13（重合度 81.7%），且我们的 13 行删除是 App Group 根目录访问器，**必须在新版本上重新贴回**。另 `ModelImageGate` 是可选增量，可以先只取 id 语义。
- **代价**：1 人日（只取 id 语义）/ 2 人日（连 `ModelImageGate`）。**判据**：一次带 3 张**内容相同**的图片请求，3 个 placeholder 各自命名自己的路径；或移植 `gatedRequestImages` 单测。

#### D-4 ｜ `Shared/Config/**`（N4） → **(A)**

- **证据**：18 个新文件在 `Shared/Config/`，我们从未碰过该目录（`1.14..HEAD` 该后缀只出现在旧审计的行里，实测该目录的文件在我们树中 0 命中）。自成一体（registry + audit + gate），不被拆分波及。
- **代价**：2 人日（含把我们的设置写入点接上）。**判据**：改任一设置页的一项，`ConfigAuditLog` 出现一条带前后值的记录。

#### D-5 ｜ `Shared/InjectedTweakSelectorGuard.m`（N5 的一半） → **(A)**

- **证据**：1.15 新增单文件；我们树 0 命中。与 `MinisApp-Bridging-Header.h` 一行 `#import` 即可。
- **价值**：我们**装在越狱 iPhone 13 上**（`dsh-swift/docs/PROGRESS.md:80` 记录设备为 iOS 15.3.1 Dopamine rootless），这条闸门与我们的运行方式直接相关。
- **代价**：0.5 人日。**判据**：`nm -gU Minis.app/Minis | grep InjectedTweakSelectorGuard` 有符号；或注入一个已知 tweak 后 App 拒绝加载。

#### D-6 ｜ 会话内搜索（N1） → **(B)，且必须排在 R1 之后**

- **证据**：`Search/ChatSearch*.swift` 6 个 + `AIChatView/Overlays/ChatSearchBar.swift` 都在拆分目录里，依赖 `MessageListV3Coordinator`（我们树 0 命中）与 `SelectableMarkdownTextView+SearchHighlight.swift`（在 Markdown 拆分里）。
- **判决**：**不排在 R1 之前取**，否则会得到一堆 `cannot find type`。

#### D-7 ｜ 工具折叠（N2） → **(B)**

- **证据**：`ToolFoldPlanner.swift` 是**顶层文件**（不在拆分目录里），`1.15:src/ios/Agent/MessageList/ToolFoldPlanner.swift` 存在 → 这一半是 A；但 `BridgedToolGroupV3.swift` 与 `Coordinator+ToolFolding.swift` 在拆分目录里 → 那一半是 C/B。另外它会新增 `MessageListItem.toolGroup` case，**两条线都要改**。
- **判决**：**先只取 `ToolFoldPlanner.swift`**（纯规划器，无 UI 依赖），拿到 `ToggleAnchorMath` 的相关结论；折叠 UI 等 R1。

#### D-8 ｜ `BackgroundKeepAliveManager` 的 1.15 重写 → **(B)，且必须两条线分开做**

- **证据**：两边都重写了它——上游 +1118/−99，我们 +882/−19（`b4c0661..HEAD`）。重合度 = (1.14 基线 − 901) / 基线。
- **为什么必须分开做**：`main` 的 BKA 已有 1.15 的 continued-processing 移植（`ContinuedCardStatus` 命中）；`ios15` 的 BKA **完全没有**（`git grep -c ContinuedCardStatus cd2519b -- src/ios` = 0），且行数 2051 vs main 2475。**这条差异是两条线在 `src/ios/DSH/**` 之外最大的一处偏离。**
- **判决**：`main` 只补 `LocationLAMode` 与 debug RPC（见 §3.4）；`ios15` 不跟进（它没有 iOS 26 API）。

#### D-9 ｜ `Views/ContentView/*` 拆分（R4） → **(C)**（若要做）

- **证据**：1.15 把 `ContentView.swift`（8783 行）拆成 33 个文件；我们树仍是**单文件 9000 行**（`HEAD:src/ios/Views/ContentView.swift`）。我们的 +282/−65 是 DSH 侧栏行与远程页路由。
- **为什么是 C 而不是 A**：`ContentView` 是 SwiftUI 视图树根，拆分后的 33 个文件互相 `@ViewBuilder` 引用，单独 checkout 任何一个都缺上下文。
- **判决**：**不单独做**，与 R1/R2/R3 打包（§4.5）。

### 3.3 为什么 `RequestBudget` 是必取、而 `user_ask` 是可拒

`RequestBudget` 的 bug 是**静默错误数据**：3 张相同图片 → plan 说丢 1 张 → rewrite 匹配全部 3 张 → 3 个 placeholder 指向同一个路径。用户看到的图是对的，但**模型收到的是 3 份同样的说明，且路径全错**。这类缺陷不会崩、不会报错，只会让图片理解悄悄失效。

`user_ask` 则是「上游自己发明的一套交互」，见下。

### 3.4 `verify/PORT-NOTES.md` 的「四项有意未搬」——逐条复核

`PORT-NOTES.md` 记了 iOS 26 后台保活移植时四项未搬。**结论方向对，但四条里有一条的归类和理由都错了。**

| 项 | PORT-NOTES 的判断 | 复核结果 | 修正后的判级 |
|---|---|---|---|
| `LocationLAMode` / `locationLAMode` / `locationKeepAliveUsed` | "属 C：this tree has no location-mode layer; **it arrived with the 1.15 Live Activity work**" | **半错**。我们树里 location 机制**是有的**：`evaluateLocationUpdates` 10 次、`CLBackgroundActivitySession` 13 次、`backgroundLocationArmed` 11 次、`locationTrackingEnabled` 11 次、`continuedReplacesLocation` 3 次。缺的**只是 `LocationLAMode` 这个枚举 + 3 处门控**。而且它**不是 Live Activity 带来的**——它门控的是 `evaluateLocationUpdates()`（:1254）和 `evaluateBackgroundActivitySession()`（:1287），与 ActivityKit 无关（`1.15:…BackgroundKeepAliveManager.swift:2382-2391`） | **B**（新增一个 11 行枚举 + 3 个 `&&` 条件） |
| `laRestartAfterTask` + `willResignActive`/`taskStart` 钩子 | "属 C：they call `AgentLiveActivityManager.restartForIslandPriority`, which this tree does not have" | **对一半**。`restartForIslandPriority` 确实 = 0 命中。但把它抄过来只需要：`currentActivity`(33)、`lastPushedState`(17)、`startTime`(6)、`Activity<AgentActivityAttributes>`(17)、`AgentActivityAttributes`(40) —— **全都在我们树里**。唯一缺的是 `Self.relevanceScore`（0 命中，`1.15:…AgentLiveActivityManager.swift` 里就 6 行 UserDefaults 读取） | **B**（补 6 行 `relevanceScore` + 抄 40 行 `restartForIslandPriority`） |
| debug RPC 块（`debug.bka.setContinuedMode`、`setProfile`） | "属 C：this tree has no `debugProfile`/`setProfile` host at all" | **事实对**（我们 `DebugJSONRPC.swift` 里 `debug.bka.*` = 0 命中，BKA 里 `debugProfile()` = 0 命中）。但这不是「符号不存在」，而是「这个功能没写」——1.15 的 `backgroundKeepAliveManager.debugProfile()` 是**同一个文件里的一个方法**，抄过来即可 | **B**（~50 行） |
| 设置分区 | "belongs to the UI line, and it is in" | 对 | 已做 |

> **净结论**：`PORT-NOTES` 的「四项有意未搬」**没有一项是真正的 C**。把它们记成 C 让它们看起来「不可搬」，实际都是 B，合计约 **2 人日**。而**代价是实的**：没有 debug RPC 就**无法在运行时切模式**，只剩 6 条 `[BKA][Continued]` 日志和 2 秒 tick 可观测（`PORT-NOTES.md:37-38` 自己也这么说）。

另外两条 PORT-NOTES 的判断**是对的**，复核通过：

- `busySessions` vs `activeSessions`：我们树 `busySessions` = **0**，用的是 `activeSessions`。1.15 **新增**了 `busySessions`（1.14 里也没有，命中 0），所以「按我们的字段改写」是必要的。
- `import BackgroundTasks` 只在一行：与 `PORT-NOTES` 一致。

### 3.5 `user_ask`（N3）为什么是「可拒」而不是「可选」

两条 schema 不是一回事：

| | OpenMinis 1.15 `user_ask` | DSH 0.2.2-rc.5 `ask_user_question` |
|---|---|---|
| 工具名 | `user_ask`（`1.15:…AIChatViewModel+UserAsk.swift:14`） | `ask_user_question`（`dsh-tool-ask-user/lib/index.js:67`） |
| 参数根 | `questions: [{type, question, options[]}]`，选项带 `risk` 字段（`UserAskCore.swift:189-223`） | `questions: [{id, question, header, options[{label, description}]}]`，**有 `id`、无 `risk`**（`:78-100`） |
| 回包 | 本地 run 内联 | `user-question-reply` 事件，`answers[{id, selected[], custom}]` |
| 我们已有的通路 | — | 宿主机桥**已经实现了**：`adapter.js:25` 的 `answer-question`/`dismiss-question` action，`projection.js:139` 解 `user-question-reply` |
| 另一条更近的通路 | — | `src/ios/DSH/DSHPlanApproval.swift`（328 行，本地档的计划审批） |

**判决：拒。** 取 1.15 的 `UserAskCardView` 等于在 App 里再造一套与 host 不通的问答协议；而远程档要问问题，现成的 `answer-question` action 已经在跑（活体 `/mobile/v1/info` 的 `actions` 列表里就有 `answer-question`）。**要做也只做「把 bridge 的 question 投影渲染成一张卡」**，那是 1 张视图的事，不需要移植 N3 的 5 个文件 + 11 个测试。

---

## 4. 「要不要全部 Swift 重写」——三条路线的真实对比

### 4.1 先摆事实：这件事已经有人做了一半

| | **mini-dsh**（本仓两棵树） | **dsh-swift**（`D:\AI\dsh-swift`） |
|---|---|---|
| 位置 | `D:\AI\OpenMinis-iOS-dev\{OpenMinis-iOS26,OpenMinis-iOS15}` | `D:\AI\dsh-swift`（仓库 `czy20010112/dsh-swift`） |
| HEAD / 日期 | `33639ca` / `cd2519b`，2026-10-28 | `2c84910`，**2026-11-02** |
| 出身 | OpenMinis 成熟 UI + DSH 内核移植成 Swift | **从零写的原生 DSH iOS 客户端** |
| 代码量 | **694 个 Swift 文件 / 311,454 行（非空行；物理行 338,994）** | **5,897 行（非空行；物理行 6,685）= Sources 2,976 / App 484 / Tests 2,437** |
| 分层 | 单体 iOS app（`src/ios/**` 平铺） | SwiftPM 三层：`DshProtocol` / `DshSession` / `DshPresenter` + `App/`（不在包内） |
| 测试 | `MinisTests` **193 个文件，其中只有 48 个是真 XCTestCase**（其余 144 个是顶层脚本 + 1 个支撑文件）；测的是 app | **241 个测试用例全绿**（27 / 50 / 164），分布在 **15 个文件**里，`swift test` 本机 2 秒 |
| 远程模式 | **能连真 host**（`/mobile/v1`，本机 0.2.2-rc.5 上活着） | **连不上，是离线回放** |
| 呈现层 | 110 个文件 / **82,997 行**（Views + MessageList + Markdown） | `App/Sources/NodeViews.swift` 335 行 + `TranscriptScreen.swift` 70 行 |
| 分布 | 两棵树，`src/ios/DSH/**` 必须逐字节一致 | 单仓库，无这条约束 |

**dsh-swift 的远程链路实测为零代码**：

```console
$ Get-ChildItem D:\AI\dsh-swift\Sources -Recurse -Filter *.swift | Select-String 'URLSession|WebSocket|URLRequest|AsyncStream'
WireConstants.swift:17: /// WebSocket 上，靠 `streamId` 区分。      ← 唯一命中，而且是注释
```

`Pairing.swift:95` 只声明了 `public protocol Transport`（抽象），**没有任何实现**。它自己的 `PROGRESS.md:12` 写得很直白：

> 但它还连不上真 host —— 配对、mux、`session.follow`、`$events` 订阅这四段都还没接。

四段缺口（`PROGRESS.md:104-111`）：P0 配对无传输层 / P1a mux+follow 未开始 / P1c `$events` 未订阅 / P1d 壳层未开始。

### 4.2 路线 (A)：继续跟随 OpenMinis 上游

**成本**：每次 release 的对齐成本。**旧审计说的「40–70 个呈现文件、约 +1000 行」要复核——复核结果是错的。**

实测两个 release 的呈现层（`src/ios/{Views,Agent/MessageList,Agent/Markdown}`）churn：

```console
$ # 方法：git diff --name-only/--numstat <from> <to> -- src/ios/{Views,Agent/MessageList,Agent/Markdown}
1.13 -> 1.14: presentation files=  48  churn +  9964/-   874    (all src/ios files: 406)
1.14 -> 1.15: presentation files= 197  churn + 55992/- 32260    (all src/ios files: 751)
```

| | 旧审计（`docs/SWIFT-DSH-1TO1-DESIGN.md` §0.1） | 实测 |
|---|---|---|
| 1.13→1.14 呈现文件 | 「40–70 个」 | **48**（数量对） |
| 1.13→1.14 新增行 | 「约 +1000 行规则」 | **+9,964**（**低估 10 倍**） |
| 1.14→1.15 呈现文件 | 「40–70 个」 | **197**（**低估 3–5 倍**） |
| 1.14→1.15 新增行 | 「约 +1000 行」 | **+55,992**（**低估 56 倍**） |

> 两版合计：**245 个呈现文件、+65,956 行**。旧审计的「40–70 文件 / +1000 行」只对得上 `1.13→1.14` 的**文件数**，行数和其他全部偏低。**这个结论直接推翻 REJECT 里「成本低估 3–4 倍」——真实低估是 10–56 倍。**
>
> 口径说明：`1.14→1.15` 的 197 个文件里相当一部分是**拆分产物**（一个 5901 行文件变成 35 个）。但这对「跟随者」不构成折扣——**拆分的每一行都要重新落地**。若只算「拆分前后都在的文件」，cost 会小很多，但那不是跟随者看到的形状。

**风险**：中。上游 iOS 线**当前完全静止**（§1.1），所以「现在」的成本是 0；风险在「上游哪天重启 iOS 线」，那时要吞一整批。
**可维护性**：高。我们的补丁面很小（265 个文件 / 与我们 311k 行相比），且重合度普遍 80–98%（§3.1）。
**何时应该切换**：见 §4.6。

### 4.3 路线 (B)：迁移到 dsh-swift

要补完四段，先算清「能抄多少」。**mini-dsh 的远程实现是活的、能连 host 的样本：**

```console
$ # src/ios/DSH/DSHRemote* —— 15 个文件
DSHRemoteClient.swift              1177 行 / 63,049 B   ← 任务描述里的「约 64 KB」确认
DSHRemoteStore.swift               1211 行 / 61,575 B   ← 「约 63 KB」确认
DSHRemoteChatView.swift             949 行 / 48,978 B
DSHRemoteTranscriptWriter.swift     897 行 / 45,252 B
DSHRemoteComposer.swift             690 行 / 34,366 B
DSHRemoteTeamTools.swift            378 行 / 19,908 B
DSHRemoteTypes.swift                514 行 / 22,476 B
DSHRemoteSettingsView.swift         290 行 / 13,400 B
DSHRemoteTranscriptCache.swift      232 行 / 11,344 B
DSHRemoteStatusPanel.swift          227 行 / 11,430 B
DSHRemoteModelPicker.swift          180 行 /  8,034 B
DSHRemoteSidebar.swift               90 行 /  4,045 B
DSHRemoteToolNameMap.swift           68 行 /  2,770 B
DSHRemoteTeamSettings.swift          37 行 /  1,821 B
DSHRemoteSummaryRefresh.swift        30 行 /  1,366 B
总计                               6,970 行
```

这 6,970 行里，**协议相关**（可抄给 dsh-swift 的）大约是第一行 + 第七行 + 第十三行 ≈ **1,759 行**；其余 5,211 行是 SwiftUI 界面（dsh-swift 有自己的 335 行 `NodeViews`，抄界面反而倒退）。

**四段工作量估算**：

| 段 | dsh-swift 现状 | mini-dsh 可抄 | 估 |
|---|---|---|---|
| P0 配对 | `PairingClient` 协议逻辑完成（27 测试），缺 `URLSession` 传输 / Keychain / UI | `DSHRemoteClient.swift` 的 `pair`/`complete`/`refresh` 三个方法（:332-378） | **2–3 人日** |
| P1a mux + `session.follow` | 未开始 | `DSHRemoteClient` 的 SSE/WS 重连骨架 + `DSHRemoteStore` 的窗口合并 | **4–6 人日** |
| P1c `$events` 回包 | 状态机完成（18 测试），流与回包未接 | bridge 侧的 `answer-question` 语义 + `DSHRemoteClient` 的 action 通路 | **2–3 人日** |
| P1d 壳层（会话列表/设置） | 未开始 | `DSHRemoteSidebar`(90) + `DSHRemoteSettingsView`(290) | **2 人日** |
| **合计** | | | **10–14 人日** |

**但这不是全部**：dsh-swift 的 `App/` 只有 335 行渲染层，而 mini-dsh 的呈现层是 **82,997 行**。迁移到 dsh-swift **等于把 82,997 行丢掉重写**——那不是 10–14 人日，那是 `SWIFT-DSH-1TO1-DESIGN.md` §9 里估的 **275–400 人日**。

**成本**：**10–14 人日**（若只补协议、保留 dsh-swift 现有 335 行渲染层）或 **285–414 人日**（275–400 的重写 + 10–14 的协议补齐）。**风险**：高——会把唯一能连 host 的实现删掉。**可维护性**：协议层更好（241 测试、SwiftPM 分层、CI 有 wire-drift 闸门）。

### 4.4 路线 (C)：混合

保留 mini-dsh 作为**可用的那个**，把 dsh-swift 当**协议知识的来源**而非运行时替换：

- 取 `DshPresenter` 的节点模型（1,224 行 / 164 测试）作为 mini-dsh 呈现层的**对拍基准**，而不是替代品；
- 取 `DshSession/EventDecoder.swift`（655 行，三代格式 v0/v3/v4 全支持）作为**会话读取的参考实现**——注意 mini-dsh 走的是远程档，读的是 bridge 的 `/dsh/messages`，格式已由 host 解好，所以这块收益有限；
- **不**取 `App/Sources/NodeViews.swift`（335 行，比 mini-dsh 的 `DSHRemoteChatView` 949 行还薄）。

**成本**：2–3 人日（只做对拍与参考，不动运行时）。**风险**：低。**可维护性**：中——多一份外部参考，但没有新增运行时耦合。

> ⚠️ **若要真把 dsh-swift 的代码搬进 `src/ios/DSH/**`，会撞上两条线的硬规矩**：`src/ios/DSH/**` 除 `DSHTurnDriver.swift`、`DSHTurnDriverBridge.swift` 外必须逐字节一致。复核确认这条规矩**当前成立**：
> ```console
> $ git -C OpenMinis-iOS26 diff --stat HEAD cd2519b -- src/ios/DSH
>  src/ios/DSH/DSHTurnDriver.swift       | 48 +++++-----
>  src/ios/DSH/DSHTurnDriverBridge.swift | 28 +++-----
>  2 files changed, 28 insertions(+), 48 deletions(-)
> $ # 文件清单两边都是 67 个，无增删
> ```
> 新增文件（如移植 `DshPresenter`）**必须同时在两棵树里加**，且逐字节一致；改现有文件同理。**这是 (C) 唯一的结构性代价：所有 DSH 改动的工作量 ×2。**

### 4.5 为什么 R1/R2/R3/R4 的整块拆分不值得做

这是 (A) 路线里最大的单项，必须单独说清。

**1. 它不修我们的任何已知缺陷。** 复核 `UPSTREAM-1.15-REVIEW.md` §4 的四条断论，全部成立：

```console
# ① seed 门控没变
1.15:MessageListLayout.swift:31-33  guard heightCache[index] == nil else { return }
1.15:MessageListLayout.swift:37-39  guard heightCache[index] == nil else { return }
# ③ re-flow 仍然排除流式 cell
1.15:MessageListLayout.swift:672     if abs(delta) > 0.5, !isStreamingCell(index), !pendingFooterReflow {
# ② invalidateHeight 与我们逐字相同（1.14 与 1.15 一字不差，我们也是）
```

`invalidateHeight` 在 1.14 与 1.15 之间**完全一致**（逐行比对无差异），仍然只清 `heightCache` / `geometryReaderConfirmed` / 内容 memo，**不清 `precalcHeights`/`estimatedHeights`**。

**2. 它把我们的补丁从「1 个文件」变成「35 个文件」。** 我们的 `CollectionViewMessageListV3.swift` 补丁是 +472/−20，全在一个文件里。拆分后这些行要重新分配进 `+Snapshot`/`+HeightEstimation`/`+HeightMeasurement`/`ToolFolding` 等文件——**净成本 = 35 次定位 + 1 次整体验证**。

**3. 真正的收益只在 `ToggleAnchorMath`。** 1.15 用 `ToggleAnchorMath` + `remeasureKeepingTop` 修了 toggle 时的滚动漂移（上游自记：展开 −6pt、收起 −142pt，每周期累积）。**这一条可以单独取**，不需要先做拆分：`ToggleAnchorMath` 只依赖 `MessageListLayout`（我们树里的顶层文件，1.15 里也仍是顶层文件）。

**判决**：R1/R2/R3/R4 **不做**。只取 `ToggleAnchorMath`（A）、`ToolFoldPlanner.swift`（A）、`MessageListV3HeightCache.swift`（A，纯搬运）。

### 4.6 明确推荐 + 触发条件

> ## 推荐：(A) 跟随 + (C) 有限混合（只取参考，不动运行时）。**不做 (B)。**

**为什么不是 (B)**：
1. dsh-swift 要补的 10–14 人日**买不到任何 mini-dsh 现在没有的能力**——mini-dsh 的远程模式**已经能连 host**（活体验证：`/mobile/v1/info` = 200，本机 0.2.2-rc.5）。
2. 迁移要丢掉 82,997 行可用的呈现层，重写成本是 275–400 人日，不是 10–14。
3. dsh-swift 的测试优势（241 个）在 mini-dsh 的 `src/ios/DSH/**` 上**无法直接兑现**——那是另一套事件模型（`ChatNode` 8 类 vs mini-dsh 的 DSH 移植）。

**为什么是 (A)+(C) 而不是纯 (A)**：因为 mini-dsh 有一块 311k 行的 app，而 dsh-swift 有一层**带 241 个测试、Windows 上 2 秒跑完**的协议实现。把它当**对拍金标**用，成本 2–3 人日，收益是「DSH 上游协议漂移时，有一份独立实现能立刻指出哪边错了」。这是 (C) 唯一值得买的部分。

**切换触发条件（写死，任何一条成立就改路线）**：

| 触发条件 | 判据 | 切到 |
|---|---|---|
| T1. OpenMinis 上游重启 iOS 线，且单次 release 的呈现层 churn > 300 文件或 > 80,000 行 | `git diff --name-only <prev> <next> -- src/ios/{Views,Agent/MessageList,Agent/Markdown} \| Measure \| Select Count` | 复议 (B)；此时「跟随」的边际成本超过重写 |
| T2. mini-dsh 的 `src/ios/DSH/**` 单次升级改动 > 8,000 行 | `git diff --shortstat <old> <new> -- src/ios/DSH` | 切 (C) 加深：用 `DshPresenter` 的 164 个测试接管节点层 |
| T3. dsh-swift 的 P0+P1a 补齐且真机连上 host | `dsh-swift/docs/PROGRESS.md` 里 P0/P1a 标 ✅ + 一条「真连」验收记录 | 复议 (B)；届时它有 241 测试 + 能连，才具备比较资格 |
| T4. 我们两条线的 `src/ios/DSH/**` 逐字节一致规矩被破坏 > 1 次 | `git diff HEAD cd2519b -- src/ios/DSH \| Measure \| Select Count` > 2 个文件 | 立即停止 (C) 的增量，先修规矩 |

---

## 5. DSH 侧

### 5.1 `0.2.2-rc.5` → 最新：**没有可升的**

§1.3 已经给出：`latest` = 我们装的。所以「升级会不会破桥」这个问题**要倒过来问**：

> **我们从 `0.2.1-rc.5`（dsh-swift 的核对基准）升到 `0.2.2-rc.5` 时，桥已经被破了三处。**

证据：`dsh-swift/Sources/DshProtocol/WireConstants.swift:11` 写的是 *「核对基准：`@deepseek-ai/dsh@0.2.1-rc.5`（2026-11-01 实测）」*，而本机现在跑的是 `0.2.2-rc.5`。

### 5.2 我们的远程协议依赖 DSH 的哪些契约，哪些已经破了

**先说结论：桥不 import 任何 DSH 模块。** 它是纯子进程/服务桥：

```console
$ # src/mobile/*.js 的全部 import
adapter.js:1  import { randomUUID } from 'node:crypto'
adapter.js:6  import { ... } from './projection.js'
auth.js:1     import { createHash, ... } from 'node:crypto'
server.js:8   import { WebSocketServer, WebSocket } from 'ws'
...
$ # 对 @deepseek-ai/* 的 import 数：0
```

所以**升级不会因为 import 断裂而崩**——它靠 `ctx.get(name)` 在运行时**猜服务形状**：

```javascript
// dsh.js:469-483
const service = name => {
  let get
  try { get = ctx?.get } catch { get = undefined }
  if (typeof get === 'function') {
    try { const value = get.call(ctx, name); if (value !== undefined) return value } catch { }
  }
  try { return ctx?.[name] } catch { return undefined }
}
```

它依赖的契约（服务名 + 方法）实测**全部仍在** 0.2.2-rc.5：

| 契约 | 桥里的调用点 | 0.2.2-rc.5 是否还在 | 证据 |
|---|---|---|---|
| `ctx.sessionController.list` | `dsh.js:692` | ✅ | `dsh-api-session-controller/lib/types/index.d.ts:85` |
| `ctx.sessionController.follow` | `dsh.js:748, 1176, 1387` | ✅ | 同上 `:246` |
| `ctx.sessionController.page` | `dsh.js:767` | ⚠️ **仍在，但已 `@deprecated`** | 同上 `:191` — *"@deprecated Use `events`; this entry point remains for existing Web callers."* |
| `ctx.sessionController.prompt` | `dsh.js:841` | ✅ | 同上 `:170` |
| `ctx.sessionController.cancel` | `dsh.js:865` | ✅ | 同上 `:188` |
| `ctx.sessionController.projections` | `dsh.js:1139, 1295`；`adapter.js:812, 823` | ✅ | 同上 `:253` |
| `ctx.sessionController.selectModel` | `dsh.js:1324` | ✅ | 同上 `:106` |
| `ctx.sessionController.modelCatalog` | `dsh.js:1237` | ✅ | 同上 `:116` |
| `ctx.workspaceRegistry.{archivedSessionIds,list}` | `dsh.js:674, 678` | ✅ | `dsh-api-workspace-controller/lib/index.js:49-53` |
| `ctx.agentTeams.{spawnTeammate,listMembers,sendMessage,interrupt}` | `dsh.js:1071, 1032, 1093, 1112` | ✅ | `dsh-agent-team/lib/typert.host.js:21` service `'agentTeams'` |
| 服务注册名 | — | ✅ | `dsh-api-session-controller/lib/index.js:3885` `super(ctx, "sessionController", { namespace: "session" })` |
| follow 帧形状 `snapshot`/`event`/`assistant-stream` | `dsh.js:1395, 1451, 1460` | ✅ | `types.d.ts` `SessionFollowFrame` 联合类型逐字一致 |
| 投影块 `{asOfSeq, values}` | `dsh.js:244, 550` | ✅ | `SessionProjectionBaseline` |

**破的三处（全部是 0.2.2 引入的）**：

#### 破-1 ｜ `session.list` 的投影摘要**不再携带** `contextPressure`（真·当前已坏）

`v0.2.2-alpha.2/projection-snapshot-scope` guide 明文：

> `session.list` summary `projections` no longer carry `contextBreakdown` or `contextPressure`; the `@deepseek-ai/dsh-token-meter` entries are now `SessionProjectionSummaryExcluded`.

源码对拍（`dsh-token-meter/lib/types/usage-projection.js`）：

```
:87    key: 'tokenUsage',   ...  :118  wire: { viewSchema: projectionSchema, view: state => state.totals },   ← 无 summary:false，保留
:142   key: 'contextPressure', ...  :187  summary: false,                                                          ← 被排除
```

桥在列表行里读它：

```javascript
// dsh.js:711
contextPressure: projection(values, 'contextPressure') ?? null,
```

**根因链（读源码确认，不是猜）**：

```javascript
// dsh-api-session-controller/lib/types/list.js:283-293  ← 列表行唯一的数据来源
projectionsFor(header, session) {
    // "The registry derives the summary key set from its registrations and hands back
    //  one stable set ... both faces below serve only those keys, so a list row cannot
    //  carry a unit that declares itself summary-excluded."
    const keys = this.ctx.sessionProjections.summaryKeys()          // ← 只有 summary 允许的 key
    if (session !== undefined) return hintsOf('sequenced', this.ctx.sessionProjections.snapshot(session, keys))
    ...
}
// dsh-session-projection/lib/index.js:289-296  ← summaryKeys() 怎么筛的
deriveSummaryKeys() {
    for (const registration of this.registrations.values()) {
        if (registration.def.wire === undefined || !registration.def.wire.summary) continue   // ← 没有 summary:true 就剔除
        keys.add(registration.def.key)
    }
}
```

`contextPressure` 的 wire 块是 `summary: false`（`usage-projection.js:187`），所以 **`session.list` 的行里根本不会有这个 key**。

**对照：打开后的读取拿的是全量。** `sessionController.projections()` 与 `follow()` 的 baseline 都调 `snapshot(session)` **不带 keys**：

```javascript
// dsh-api-session-controller/lib/index.js:1931   （Remote `projections` 方法）
const snapshot = this.ctx.sessionProjections.snapshot(live);   // ← 无 keys = 所有定义了 wire 的 unit
// dsh-api-session-controller/lib/types/history/controller.js:125 （follow 的 snapshot 帧）
const snapshot = this.ctx.sessionProjections.snapshot(live);
```

与 guide 里那句对得上：*"without `keys` it computes every unit that defines `wire`"*。

**后果**：列表行的 `contextPressure` 现在**恒为 null**。桥是防御式写法不会崩，但 mini-dsh 侧 `contextPressure` 命中 **13 次**（`DSHRemoteTypes.swift`/`DSHRemoteStore.swift`/`DSHRemoteSidebar.swift`），**列表页的上下文占用条会静默消失**。

**修法（改 bridge，不动 iOS）**：列表行只保留 `title`（**未被排除**——`dsh-session-title` 的 wire 块没有 `summary: false`）和 `sessionListMetadata`（`blank`/`lastPromptAt`，同样未排除）。三个被排除的字段改成「按需读」：进入某个会话时用 `follow()` 的 snapshot，或直接调桥里**已有的** `service.projections({sessionId})`（`dsh.js:1139`）——那条路径本来就是全量。

#### 破-2 ｜ 同一条规则连带打死 `preview` 和 `turns`

```javascript
// dsh.js:650  previewOf() 读 turnOutline
const outline = projection(values, 'turnOutline')
// dsh.js:663  turnsOf() 读 sessionStats
const total = Number(projection(values, 'sessionStats')?.turns)
```

两者都标了 `summary: false`：

```
dsh-session-turn-outline/lib/types/projection.js:133   summary: false,
dsh-session-stats/lib/types/projection.js:166          summary: false,
dsh-tool-todo/lib/index.js:99                          summary: false,   (todos)
```

**后果**：`DSHRemoteClient.swift:121` 的 `DSHHostSessionRow` 解 `preview`/`turns` 为 `Int?`/`String?` → 静默变 nil。**侧栏副标题与「N turns」消失**。这正是 `dsh-swift/docs/PITFALLS.md:396-411` 第 38 条描述的模式：*"某类信息没显示"和"这类信息不存在"在界面上长得一样*。

> **修法（不需要动 iOS）**：这三项从「打开后的 Session 快照」读，不从列表行读。guide 的 migration 第 3 条就是这么说的：
> > Read `contextBreakdown` and `contextPressure` from an opened Session, for example the Session projection snapshot or follow baseline, instead of from `session.list` rows.
>
> 桥里已经有这个通路：`dsh.js:1395-1448` 的 `follow` snapshot 分支就读 `frame.projections.values`（follow 的 baseline **不受 summary 排除影响**，`SessionProjectionBaseline.values` 是 `SessionProjectionValues` 全量）。**改 3 行：把那三个字段的取值来源从 `list()` 换成 `follow()` 的 snapshot。**

#### 破-3 ｜ `SessionPromptRequest.mode` 变成**必填**

```typescript
// dsh-api-session-controller/lib/types/types.d.ts
export interface SessionPromptRequest {
    readonly requestId: SessionRequestId;
    readonly sessionId: SessionId;
    readonly mode: 'queue' | 'steer';        // ← 必填
    ...
}
```

桥没传（`dsh.js:841-846` 只传 `sessionId/content/requestId/clientTimeZone`）。运行时为什么没炸：

```javascript
// commands.js:351-354
if (request.mode === 'steer') agent.steer(message)
else                         agent.followup(message)      // → undefined 落到这里，等价于 queue
```

**当前无害**，但有两个隐患：
1. 空 content 的 continuation 分支会误判：`commands.js:311` `if (request.mode !== 'queue' || ...)` → `undefined !== 'queue'` = true → 抛 `session/agent-busy`。桥的 `textOf()`（`dsh.js:98-104`）拒绝空白文本，所以**今天走不到**；一旦有人加「空 prompt 继续失败的一轮」，立刻 409。
2. 类型层面已经违规，`dsh` 下次把这个字段变成真校验就断。

**修法**：`dsh.js:841` 加一行 `mode: 'queue'`。**1 行。**

#### 未破但要留意的（已核对，无影响）

| 变更 | guide | 为什么没影响 |
|---|---|---|
| 投影帧从 `{key,value,seq}` 变 `{changes:[{key,val}]}` | `v0.2.2-alpha.2/projection-event-frames` | 桥**不消费** `session/control` 与 `observeProjections`（`git grep projection` 无该帧处理），只用 follow snapshot |
| `SessionProjectionsValue` 变 tagged union（`kind:'sequenced'|'migration-required'|null`） | 同上 | 桥取 `baseline?.values` / `baseline?.asOfSeq`，两个成员都带 `values`，✅ |
| `register()` 从同步 disposer 变 `Promise<ProjectionHandle>` | `v0.2.1-rc.2/session-projection-handles` | 桥不注册投影，只读 |
| DeepSeek 拒答码 `MALFORMED_RESPONSE → CONTENT_REFUSED` | `v0.2.2-rc.3/deepseek-refusal-code` | 桥不解析该码 |

### 5.3 DSH 的 agent 内核移植成 Swift（`src/ios/DSH/**`）——跟随成本

**规模**：66 个 Swift 文件 / **30,230 行**（`Measure -Line` 口径），1,592,389 字节。前 10 大：

```
DSHTurnDriver.swift              2,688 行 / 147.0 KB    ← 单文件最大
DSHContextPanel.swift            1,469 行 /  81.9 KB
DSHTurnDriverRun.swift           1,254 行 /  71.3 KB
DSHWebSearch.swift               1,225 行 /  56.8 KB
DSHRemoteStore.swift             1,211 行 /  61.4 KB
DSHRemoteClient.swift            1,177 行 /  62.8 KB
DSHCompaction.swift              1,108 行 /  55.2 KB
DSHHostSession.swift             1,080 行 /  49.4 KB
DSHRemoteChatView.swift            949 行 /  48.8 KB
DSHBundledSkills.swift             898 行 /  97.8 KB
```

**跟随成本判断**：

| 子集 | 行数 | 依赖 DSH 内部契约吗 | 跟随成本 |
|---|---|---|---|
| **远程档**（`DSHRemote*`，15 文件） | 6,970 | **否**——只依赖 bridge 的 `/mobile/v1` JSON，而 bridge 是我们自己的 | **低**。DSH 升级只通过 bridge 传导，改 bridge 即可，Swift 一行不动（§5.2 三处全在 bridge） |
| **本地档内核**（`DSHTurnDriver*`、`DSHCompaction`、`DSHPlanMode`、`DSHToolScheduler` 等） | ~15,000 | **是**——重实现了 DSH 的 turn/step、compaction、工具调度、系统提示 | **高**。DSH 每次改 agent loop 语义都要重读 48 条 guide 里的相关项。但注意：**本地档在当前产品里不是主路径**（远程模式是） |
| **UI 面板**（`DSHContextPanel`、`DSHStatusPanelView`、`DSHTodoPanelView` 等） | ~5,000 | 否 | 低 |

**结论**：**跟随 DSH 上游的成本，几乎全部落在 bridge（JS，好改）和本地档内核（Swift，难改）上；远程档的 6,970 行是免疫的。** 而 `0.2.2-rc.5 → 0.2.3-alpha.4` 的 delta 目前只有 4 个 alpha，且**我们已经在 latest 稳定版上**——没有升级动作。

**若要跟到 alpha**：`npm view @deepseek-ai/dsh@0.2.3-alpha.4` 可以看元数据，但 **alpha 不保证 API 稳定**，且升级会触发 `dsh plugin` 的 `engines.dsh` 校验（`apps/cli` README 明确写 *"Installation and profile startup enforce the declared `engines.dsh` range"*）。**判决：不跟 alpha。**

---

## 6. 升级行动清单（按优先级）

优先级 = 「现在坏不坏」× 「不做会不会更坏」。**每条都给了明确的 A/B/C 与判据，没有「视情况」。**

### P0 — 现在就坏着，本周做

| # | 做什么 | 线 | 路 | 判据（怎么算做完） | 估 |
|---|---|---|---|---|---|
| **P0-1** | 修桥的三处投影摘要退化。**不是改取数来源，是改数据通路**：`list()` 行已拿不到 `contextPressure`/`turnOutline`/`sessionStats`（`list.js:293` 只传 `summaryKeys()`）。做法：`list()` 只给 `title`+`blank`+`lastPromptAt`；三个被排除的字段改为**进入会话时**用 `follow()` snapshot（`history/controller.js:125`，全量）或 `service.projections({sessionId})`（`dsh.js:1139`，全量）取，并在 `DSHRemoteSidebar` 上按「会话行先出、占用条后补」渲染 | 宿主桥 + `src/ios/DSH/DSHRemoteSidebar.swift`（**这条会动 `src/ios/DSH/**`，见下方警告**） | **B**（不是 A：需要新增一条「列表后再补」的数据流，不是换字段来源） | 列表行 `preview`/`turns` 恢复；点进会话后上下文条出现。判据：一条 12 轮的会话，行上 `turns=12`，进会话后 `contextPressure.projectedTokens > 0` | 1.5 人日 |
| **P0-2** | `dsh.js:841` 的 `prompt({...})` 补 `mode: 'queue'` | 宿主桥 | **A**（1 行） | 源码 grep 到 `mode: 'queue'`；且一条普通提交仍返回 `{accepted:true}` | 0.1 人日 |
| **P0-3** | `sessionController.page()` → `events()`（`dsh.js:767`；另 `:586` 的 `trimToBoundary` 走同一入口） | 宿主桥 | **A**（同签名，`SessionPageRequest`/`SessionEventsPage` 不变） | `git grep -c 'service.page(' src/mobile/dsh.js` = 0；`/dsh/messages?beforeSeq=` 分页仍返回同一页 | 0.5 人日 |

> P0-1 是**唯一一条「用户现在就能看见」的**：列表页上下文条与侧栏副标题已经空了。P0-3 是预防性的（`page` 已标 deprecated）。
>
> ⚠️ **P0-1 的硬规矩冲突，必须明说**：它要动 `DSHRemoteSidebar.swift` / `DSHRemoteStore.swift`，而这两个文件在 `src/ios/DSH/**` 里——**必须两棵树同批改、逐字节一致**。若只想改 bridge 不动 Swift，则「列表行恢复 `preview`/`turns`」做不到，因为 `list()` 那份数据里**真的没有** `turnOutline`/`sessionStats` 了。**折中方案**：bridge 在 `list()` 之后对「最近 N 条」逐个补一次 `service.projections()`（N≤20，每条约 1 次本地调用），把三个字段合进行里——Swift 侧一行不动。**推荐这个折中**，判据不变。剩下的 `contextPressure` 实时性差一点（列表刷新时更新，不是流式更新），可接受。

### P1 — 1.14→1.15 欠账里真正该取的，两周内

| # | 做什么 | 线 | 路 | 判据 | 估 |
|---|---|---|---|---|---|
| **P1-1** | `Shared/LogRedaction.swift` + 13 处调用 | 两条线 | **A** | `git grep -c 'LogRedaction' -- src/ios` 从 0 → ≥13；设 `ANTHROPIC_API_KEY` 跑一次，日志里搜不到前 8 位 | 0.5 人日 |
| **P1-2** | `Diagnostics/CrashBreadcrumbs*` 簇（15 文件）+ `AppDelegate` 钩子 | 两条线 | **A**（依赖 P1-1） | debug build 人为 `abort()` → `CrashDiagnosticsExport` 列出带 breadcrumb 的文件 | 1 人日 |
| **P1-3** | `RequestBudget` 的 `droppedIds` 位置语义（先不取 `ModelImageGate`） | 两条线 | **B**（重合度 81.7%，须重贴我们的 App Group 访问器） | 3 张**内容相同**的图片请求 → 3 个 placeholder 各自命名自己的路径 | 1 人日 |
| **P1-4** | `ToggleAnchorMath` + `remeasureKeepingTop`（修 toggle 滚动漂移：上游自记 −6pt/−142pt） | 两条线 | **A**（`ToggleAnchorMath` 只依赖顶层 `MessageListLayout.swift`，**不需要先做 R1**） | 展开/收起 300pt thinking 块两次，列表不动；`ToggleAnchorMathTests`（1.15 自带）通过 | 1 人日 |
| **P1-5** | `ToolFoldPlanner.swift`（纯规划器，无 UI） | 两条线 | **A** | typecheck；`ToolFoldPlanner` 单元测试（1.15 自带）通过 | 0.5 人日 |
| **P1-6** | `Shared/InjectedTweakSelectorGuard.m` + 一行 `#import` | 两条线 | **A** | `nm -gU Minis.app/Minis \| grep InjectedTweakSelectorGuard` 有符号 | 0.5 人日 |
| **P1-7** | 把 `PORT-NOTES` 的「四项 C」改判：`LocationLAMode`（B）、`laRestartAfterTask`+`relevanceScore`（B）、debug RPC（B）、设置（已做）→ 并在 `ios15` 上确认不适用 | `main` | **B** | `git grep -c 'LocationLAMode\|restartForIslandPriority\|debugProfile' HEAD -- src/ios` ≥ 3；运行时能用 `debug.bka.setContinuedMode` 切模式 | 2 人日 |
| **P1-8** | `Shared/Config/**`（18 文件）+ 设置写入点接审计 | 两条线 | **A** | 改任一设置项 → `ConfigAuditLog` 出现带前后值的记录 | 2 人日 |

### P2 — 结构债，明确**排在 P1 之后**，且**只在 TRIGGER 成立时做**

| # | 做什么 | 线 | 路 | 判据 | 估 |
|---|---|---|---|---|---|
| P2-1 | `MessageListV3HeightCache.swift` 纯搬运（113 行，我们已有同名类型） | 两条线 | **A** | `HeightCacheKeyTests` 逐字符仍匹配 | 0.2 人日 |
| P2-2 | R1 文件布局迁移（`CollectionViewMessageListV3` → 35 文件），以我们的补丁为 spec | 两条线 | **C**（拆分后的 35 个文件互相引用，不能单独 checkout） | `_tools/message-list-height-invalidation-selftest.cjs` 绿 **且** 稳定屏幕上 `[FrameMismatch]` 1Hz 行静默 | 8–12 人日 |
| P2-3 | R2/R3/R4（AIChatView 37 / Markdown 33 / ContentView 33） | 两条线 | **C** | 同 P2-2 + `KeyboardAcceptanceTests` | 12–18 人日 |
| P2-4 | 会话内搜索（N1） | 两条线 | **B**，**必须在 P2-2 之后** | 搜到一条消息并高亮跳转 | 3 人日 |

### P3 — 明确**拒绝**（写了理由，不要再拿出来讨论）

| # | 拒绝什么 | 为什么 |
|---|---|---|
| **R-1** | 跟 OpenMinis Android 1.16-beta 线（`0-beta-build39..48`） | 全部 peel 到 `1a71df0`，`src/ios` 零改动。没有「iOS 1.16」这个东西 |
| **R-2** | 跟 `upstream`（zhaoxiufei，iOS 15 线） | 最后提交 2026-09-06，唯一 tag `v1.13-ios15`，沉睡 3 个月。它是我线的**起点**，不是上游 |
| **R-3** | 升 DSH 到 `0.2.3-alpha.4` | 我们是 `latest`；alpha 不保证 API 稳定，且 `engines.dsh` 校验会用上。**没有任何功能缺口需要它** |
| **R-4** | 取 `user_ask`（N3，5 文件 + 11 测试） | 与 DSH 的 `ask_user_question` schema 不同（`user_ask` 有 `risk` 无 `id`；DSH 有 `id`/`header` 无 `risk`）。而 bridge 的 `answer-question` action **已经能用**。要做只做「渲染 bridge 的 question 投影」这一张卡 |
| **R-5** | 取 `deps/rclone-mobile` 的 52 个 Go 文件 | iOS 侧无新增调用点：`RcloneBridge.swift` 在 **1.14 就有**（`git grep librclone 1.14` 命中同一文件），1.15 未改它。取它等于给 IPA 加一个 Tailscale |
| **R-6** | 迁移到 dsh-swift (B) | §4.6：补 10–14 人日买不到新能力；丢掉 82,997 行呈现层的重写成本是 275–400 人日 |
| **R-7** | 把 dsh-swift 的 `DshSession`/`DshPresenter` 搬进 `src/ios/DSH/**` 替换内核 | **会破坏两条线 `src/ios/DSH/**` 逐字节一致的硬规矩**（当前仅 2 文件例外，已复核）。若坚持要做，必须两棵树同批、逐字节同步，工作量 ×2 |
| **R-8** | 取 35 处新 `#available` / 5 种新语言 | 全在 availability 分支内；1.15 **没抬** deployment target（16.0/16.2/26.2 三个值在 1.14/1.15/HEAD 完全一致）。**1.15 不改变 15 线的活** |

---

## 7. 与旧文档的矛盾（复核清单）

### 7.1 与 `verify/UPSTREAM-1.15-REVIEW.md` 的矛盾

| # | 旧文档说 | 实测 | 命令 |
|---|---|---|---|
| **M1** | 拆分后 **MessageList 33 文件 / AIChatView 35 / Markdown 22** | **35 / 37 / 33** | `git ls-tree -r --name-only 1.15 -- src/ios/Agent/MessageList/CollectionViewMessageListV3 \| Measure` → 35；`…/Views/Chat/AIChatView` → 37；`…/Views/Chat/Markdown` → 33 |
| **M2** | 遗漏了 `Views/ContentView.swift`（8783 行）也被拆成 **33 个文件** | 存在，**33 个** | `git ls-tree -r --name-only 1.15 -- src/ios/Views/ContentView \| Measure` → 33 |
| **M3** | §6「**83 paths**（79 in `src/ios`）both sides changed」 | 在旧 HEAD `4152aa3` 实测 **78**（74 `src/ios` + 4 外部）；在现 HEAD `33639ca` 实测 **92**。**两个数都不是 83** | `$u \| Where { $o -contains $_ } \| Measure` |
| **M4** | D1「`git grep -l 'librclone' 1.15 -- src/ios` **is empty**」→ 据此判「忽略」 | **非空**：`1.15:src/ios/Agent/Backup/Remote/RcloneBridge.swift:11`、`1.15:src/ios/MinisApp-Bridging-Header.h:68`。且这两个文件 **1.14 就有**（`git grep librclone 1.14` 同样命中）→ 「1.15 没让 iOS 侧新增 librclone 调用」的结论仍成立，但**给出的证据是错的** | `git grep -n librclone 1.15 -- src/ios` |
| **M5** | P5「我们的 `BGTaskSchedulerPermittedIdentifiers` 仍列 `com.openminis.app.minisbak`」 | **不成立**。HEAD 的该数组**只有两项**：`com.openminis.app.liveactivity-refresh`、`com.openminis.app.continued.*`。`minisbak` 只在 `CFBundleDocumentTypes` 与 UTType 里（`Info.plist:282,287,291`）。**1.15 新增的 `continued.*` 我们已经取了** | `git show HEAD:src/ios/Info.plist \| Select-String BGTaskScheduler -Context 0,4` |
| **M6** | P3「CI **half fixed**：probe 仍测 `ios26`、`build-ios15` 无 `ref:`」 | **已全部修好**。workflow 262-263 探 `main`；274 `ref: main`；**80 `ref: ios15`**；296-297 helper 存在性检查 + `::error::missing` | `git show main:.github/workflows/build-ipa.yml \| Select-String 'ref:\|ls-remote'` |
| **M7** | `BackgroundKeepAliveManager.swift` 我们 **+436/−13** | 现 HEAD **+882/−19**（旧数是在 `4152aa3` 上量的；continued-processing 移植在那之后落的） | `git diff --numstat b4c0661 HEAD -- …/BackgroundKeepAliveManager.swift` |
| **M8** | `EnhancedBackgroundSettingsView.swift` 我们 **+291/0** | 现 HEAD **+304/0** | 同上 |
| **M9** | `AssistantBlockView.swift` 我们 +55/−15 | 现 HEAD **+57/−17** | 同上 |
| **M10** | §0「`b4c0661..1.15` = **16 commits**」 | **18** | `git rev-list 1.15 ^b4c0661 \| Measure` |

**复核通过、不需要改的**（逐条验证过，给下次省时间）：
- §0 的 `2173 files, +376384/−64029` 与 `src/ios 751 files, +206520/−55559`：**逐字一致**。
- §4 的四条断论（seed 门控未变 / `invalidateHeight` 逐字相同 / re-flow 仍排除流式 cell / 自测高 fallback 未变）：**全部成立**。
- V1「deployment target 未变」：**成立**（16.0/16.2/26.2 三个值三处相同）。
- §3.5「1.15 没动 `.github` 也没动 `*.entitlements`」：**成立**（两处 diff 均为空）。
- §6.1/6.2 的逐文件 churn（`AIChatView` 527/68、`ChatStore` 225/8、`AIChatViewModel` 583/55、`ContentView` 282/65、`SelectableMarkdownView` 70/41、`RequestBudget` 59/13、`Persistence` 324/173、`MessageListLayout` 72/8、`ChatInputBar` 46/14）：**逐字一致**。

### 7.2 与 `docs/SWIFT-DSH-1TO1-DESIGN.md` 的矛盾

> ⚠️ **引用边界**：`OpenMinis-iOS-dev/docs/` 下那 5 篇（10-31 → 11-02：`ios26-dsh-host-selection.md`、`SWIFT-UI-ON-DEVICE-DSH.md`、`SWIFT-DSH-1TO1-DESIGN.md`、`REVIEW-AND-PLAN-v3.md`、`UI-DESIGN-FROM-DATA.md`）是**为 dsh-swift 写的设计与评审**，不是 mini-dsh 的现状文档。下面只在与 mini-dsh 事实冲突时才引用。

| # | 旧文档说 | 实测 | 影响 |
|---|---|---|---|
| **M11** | §0.1「1:1 的对齐成本实测为**每 release 40–70 个呈现文件、约 +1000 行规则**」 | `1.13→1.14`：**48 文件 / +9,964 行**（文件数对，行数低估 10 倍）；`1.14→1.15`：**197 文件 / +55,992 行**（文件数低估 3–5 倍，行数低估 56 倍） | **REJECT 的支柱③方向对、数字大幅偏低。** 用它做「成本低估 3–4 倍」的论证是保守的，真实低估 10–56 倍 |
| **M12** | §1「现有远程 DSH 客户端 = 66 文件 / **30,213 行**；协议层复用度 **0**」 | 66 文件 / **30,230 行**（差 17 行，可忽略）。但「协议层复用度 0」**只在「对话真 DSH `/api/remote.mux`」这个前提下成立**——我们对话的是自家 bridge 的 `/mobile/v1`，而 **bridge 是活的**（`/mobile/v1/info` = 200） | 结论方向仍成立（`DSHRemote*` 不能直接对接真 host），但**「活的样本」这个价值被低估了**：6,970 行里约 1,759 行是可直接抄给 dsh-swift 的传输代码 |
| **M13** | §1「列表基础设施 `Agent/MessageList/**` **7,634 行**（V3 5,446 / Infra 1,211 / Layout 977）」 | 我们树 `Agent/MessageList/**` 现在是 **单文件 9000 行** 级的 V3 + `MessageListInfrastructure`(1189 行) + `MessageListLayout`(1015 行)，合计远超 7,634——因为 1.15 的 `ToolFoldPlanner` 等还没进来 | 数字已过时，不影响结论 |

### 7.3 与 `verify/PORT-NOTES.md` 的矛盾

见 §3.4 的完整复核。摘要：

| # | PORT-NOTES 说 | 实测 |
|---|---|---|
| **M14** | `LocationLAMode` 「属 C，**arrived with the 1.15 Live Activity work**」 | 我们树 **有** location 机制（`evaluateLocationUpdates` 10 / `CLBackgroundActivitySession` 13 / `backgroundLocationArmed` 11 / `locationTrackingEnabled` 11）；缺的只是 `LocationLAMode` 枚举 + 3 处门控。且它门控的是**位置更新**（`1.15:…:1254, 1287`），**与 ActivityKit 无关**。判级应为 **B** |
| **M15** | `laRestartAfterTask` 「属 C，调 `restartForIslandPriority`，本树没有」 | `restartForIslandPriority` 确实 0 命中，但它需要的 `currentActivity`(33)/`lastPushedState`(17)/`startTime`(6)/`Activity<AgentActivityAttributes>`(17) **全在**。唯一真缺的是 `relevanceScore`（0 命中，**6 行**）。判级应为 **B** |
| **M16** | debug RPC 块「属 C，本树没有 `debugProfile`/`setProfile` host at all」 | 事实对（`debug.bka.*` 0 命中、`debugProfile()` 0 命中），但那是**没写**，不是**搬不动**——1.15 的 `debugProfile()` 就在同一个文件里。判级应为 **B** |

---

## 8. 复现命令（全部可重跑）

```powershell
$r='D:\AI\OpenMinis-iOS-dev\OpenMinis-iOS26'

# ── 上游现状 ────────────────────────────────────────────────
git -C $r fetch upstream26 --tags --force          # 不加 --force 会 tag 冲突
git -C $r rev-parse '1.15^{commit}'                # 6eda552…
git -C $r log -1 --format='%H %ad %s' --date=iso-strict upstream26/main   # 1a71df0 2026-10-26
git -C $r diff --name-only 1.15 upstream26/main | Select-String 'src/ios' | Measure   # Count: 0
git -C $r diff --shortstat 1.15 upstream26/main    # 9 files, +542/-15
# tag 对象 ≠ commit：必须 peel
foreach($t in (git -C $r tag | ? { $_ -like '0-beta*' })) { git -C $r rev-parse "$t^{commit}" }

# ── 我们欠的账（1.14 → 1.15）────────────────────────────────
git -C $r diff --shortstat b4c0661 1.15                       # 2173 / +376384 / -64029
git -C $r diff --shortstat b4c0661 1.15 -- src/ios             # 751 / +206520 / -55559
git -C $r diff --numstat b4c0661 HEAD -- src/ios               # 我们这边 265 个文件

# ── A/B 边界：文件集合 + 重合度 ─────────────────────────────
$u = git -C $r diff --name-only 1.14 1.15 -- src/ios           # 751
$o = git -C $r diff --name-only 1.14 HEAD -- src/ios           # 265
($u | ? { $o -contains $_ }).Count                              # 92（交集）
($u | ? { $o -notcontains $_ }).Count                           # 659（纯 A 候选）
# 单文件重合度
$base = ((git -C $r show "1.14:$p" | Out-String) -split "`n").Count
$ns   = (git -C $r diff --numstat 1.14 HEAD -- $p) -split "`t"
# identical% = (base - ($ns[0]+$ns[1])) / base

# ── 拆分实况（不是 33/35/22）────────────────────────────────
git -C $r ls-tree -r --name-only 1.15 -- src/ios/Agent/MessageList/CollectionViewMessageListV3 | Measure  # 35
git -C $r ls-tree -r --name-only 1.15 -- src/ios/Views/Chat/AIChatView                     | Measure  # 37
git -C $r ls-tree -r --name-only 1.15 -- src/ios/Views/Chat/Markdown                        | Measure  # 33
git -C $r ls-tree -r --name-only 1.15 -- src/ios/Views/ContentView                          | Measure  # 33

# ── 每 release 呈现层 churn（推翻「40–70 文件 / +1000 行」）──
foreach($pair in @(,@('1.13','1.14')),@(,@('1.14','1.15')))){ }
$f = git -C $r diff --name-only $from $to -- src/ios | ? { $_ -match '^src/ios/(Views/|Agent/MessageList/|Agent/Markdown/)' }
$f.Count   # 48 / 197

# ── 我们的两条线是否仍逐字节一致（规矩复核）──────────────────
git -C $r diff --stat HEAD cd2519b -- src/ios/DSH    # 只有 DSHTurnDriver*.swift 两个文件

# ── DSH ────────────────────────────────────────────────────
(Get-Content "$env:APPDATA\npm\node_modules\@deepseek-ai\dsh\package.json").version   # 或用 CI 里的绝对路径
npm view @deepseek-ai/dsh dist-tags --json          # latest = 0.2.2-rc.5
npm view @deepseek-ai/dsh time --json               # 0.2.3-alpha.4 = 2026-12-05
# 官方升级指南（48 条 = 0.2.1-rc.5 → 0.2.2-rc.5）
Get-ChildItem <dsh>\docs\upgrade-guide -Directory | % { "$($_.Name): $((Get-ChildItem $_.FullName -Directory | ? { Test-Path (Join-Path $_.FullName 'guide.md') }).Count)" }

# ── 桥的活体验证 ────────────────────────────────────────────
Get-NetTCPConnection -LocalPort 18788 -State Listen       # 桥活着（0.2.2-rc.5）
Invoke-WebRequest 'http://127.0.0.1:18788/mobile/v1/info' # 200 + capabilities
# 破-1 的证据：投影键的 summary 标记
Select-String <dsh>\node_modules\@deepseek-ai\dsh-token-meter\lib\types\usage-projection.js -Pattern 'summary'
```

---

## 9. 未确认项（显式标注「推断」）

| # | 未确认 | 为什么不确定 | 怎么settle |
|---|---|---|---|
| U1 | `deps/ish` submodule 的 1.15 C 侧 delta | 本 clone **未 init submodule**，`git submodule status` 无法解析 | 在 Mac（`m5`）上 `git -C deps/ish log --oneline <old>..<new>` |
| U2 | 桥的 `list()` 三个字段退化，在**真机**上的可见程度 | 我只验证了「bridge 读到 null」，没验证「Swift 侧渲染确实少了」——因为手上没有连着的 iPhone | 手机连 `https://dsh.czy111.xyz`，看列表页有没有上下文条 |
| U3 | `user_ask` 与 DSH `ask_user_question` 的**语义**差（不只是 schema 差） | 我读了双方参数表，没读 `UserAskCore` 的完整校验逻辑（1,000+ 行） | 若要接，先写一份两边的字段映射表 |
| U4 | 1.14→1.15 的 197 个呈现文件里，**多少是纯拆分产物**（即 `git diff --find-renames` 能把它们认成 move） | 未做 rename 检测；若做，真实「新增逻辑」的行数会显著低于 55,992 | `git diff --find-renames=20% --stat b4c0661 1.15 -- src/ios` |
| U5 | `dsh-swift` 的 241 个测试能否在 mini-dsh 的事件模型上复用 | 我只跑了行数统计，没跑 `swift test`（Windows 上有 Swift 6.4.1，但未在本任务范围内执行） | `cd D:\AI\dsh-swift; swift test` |

> **明确声明为「推断」的两处**：
> 1. §4.3 的「P0/P1a/P1c/P1d = 10–14 人日」——按 mini-dsh 现有 6,970 行远程实现的行数与结构**外推**，不是实测。
> 2. §4.6 的触发条件 T1/T2 的阈值（300 文件 / 80,000 行 / 8,000 行）——按「一次 release 的成本超过 P2-2+P2-3 的 20–30 人日」**反推**，不是实测。

---

## 10. 附录：本次复核用到的关键文件行号

| 文件 | 行 | 内容 |
|---|---|---|
| `HEAD:src/ios/Agent/Chat/AIChatViewModel+RequestBudget.swift` | 51 | `ObjectIdentifier(img.data as AnyObject).hashValue`（仍是 bug） |
| `1.15:src/ios/Agent/Chat/AIChatViewModel+RequestBudget.swift` | 25-32 | 位置 id 的修复注释 |
| `1.15:src/ios/Agent/Chat/AIChatViewModel+RequestBudget.swift` | 633-936 | `ModelImageGate`（~300 行，可选） |
| `1.15:src/ios/Agent/Background/BackgroundKeepAliveManager.swift` | 2382-2391 | `LocationLAMode`（11 行） |
| `1.15:src/ios/Agent/Background/BackgroundKeepAliveManager.swift` | 1254-1262, 1287-1301 | `LocationLAMode` 的 3 处门控 |
| `1.15:src/ios/Agent/Background/AgentLiveActivityManager.swift` | 862-905 | `restartForIslandPriority` |
| `1.15:src/ios/Agent/MessageList/MessageListLayout.swift` | 31-39 | seed 门控（未变） |
| `1.15:src/ios/Agent/MessageList/MessageListLayout.swift` | 672 | re-flow 仍排除流式 cell |
| `1.15:src/ios/Shared/LogRedaction.swift` | 1-30 | 唯一 import 是 Foundation；注释说明日志曾达 73MB/天且带 token 前缀 |
| `dsh.js`（宿主桥） | 469-483 | `service()` 非抛出解析器 |
| `dsh.js` | 650, 663, 711 | 三个被 summary 排除打死的字段 |
| `dsh.js` | 767 | `service.page(`（已 deprecated） |
| `dsh.js` | 841-846 | `prompt()` 缺 `mode` |
| `dsh.js` | 1395/1451/1460 | follow 帧三分支（形状未变） |
| `dsh-token-meter/lib/types/usage-projection.js` | 87/118/142/187 | `tokenUsage` 保留、`contextPressure` 排除 |
| `dsh-api-session-controller/lib/types/index.d.ts` | 191/203/246/253 | `page` deprecated、`events`/`follow`/`projections` |
