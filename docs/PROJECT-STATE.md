# PROJECT-STATE — mini-dsh 现状总览

> 最后更新：2026-12-08 · 依据 commit `33639ca`(main) / `cd2519b`(ios15)
>
> **HEAD 会走，代码事实不会。** 本文写完之后 `main` 前进到了 `0905f00`（2026-12-08 01:58:46
> "Document the project as it is, and archive what no longer describes it"）——
> 那是一个**纯文档提交**：`git diff --name-only 33639ca 0905f00 -- src/ios` = **0 个文件**。
> 所以全文所有代码规模、测试数、目录结构的数字仍然以 `33639ca` 为准，一字不变。
> 若要复核，先跑一次：
>
> ```powershell
> git -C OpenMinis-iOS26 diff --name-only 33639ca main -- src/ios | Measure-Object   # Count: 0 即本文件仍成立
> ```
>
> 本文只写**现在的事实**，不写计划、不写承诺。每个数字都附了可重跑的命令；
> 命令在 `pwsh 7` 下、工作目录 `D:\AI\OpenMinis-iOS-dev` 执行。
> 两种行数口径贯穿全文，务必分清：**物理行**（含空行，`(Get-Content f).Count`）
> 与**非空行**（`Where-Object { $_.Trim() -ne '' }`）。两者差 5–9%，旧的数字混用过，
> 本文一律标注是哪一种。

---

## 1. 一句话说清这是什么

**两条并存的产线，都在做"把 DSH 装进 iPhone"这件事，但走的是相反的路：**

- **线 A（mini-dsh）**：拿 OpenMinis 这个成熟的 iOS Agent app（33.9 万行 Swift），
  把它的**决策内核**换成移植成 Swift 的 DSH agent 框架，其余（UI、持久化、工具实现）
  全部原样留着。它**已经能连真 host**——手机连 PC 上跑的 DSH，渲染真实输出流。
- **线 B（dsh-swift）**：从零写的原生 DSH iOS 客户端，6690 行，三层干净的 SwiftPM 包
  + 241 个测试。它**还连不上 host**——只渲染一份打包好的 `sample-session.json`。

一句话的差别：线 A 是"**一个能用的 app，内核是新的**"；线 B 是"**一个新内核，还没有 app**"。

### 1.1 两条产线对照表

| 维度 | 线 A：mini-dsh | 线 B：dsh-swift |
|---|---|---|
| 位置 | `D:\AI\OpenMinis-iOS-dev\{OpenMinis-iOS26,OpenMinis-iOS15}` | `D:\AI\dsh-swift`（只读参考） |
| 仓库 / 分支 | `czy20010112/openminis-dshcore`，`main` + `ios15` 两个 worktree | `czy20010112/dsh-swift`，`main` 单分支 |
| HEAD | `33639ca`(main) / `cd2519b`(ios15)，2026-10-28 18:48 | `2c84910`，2026-11-02 09:50 |
| 出身 | OpenMinis 成熟 UI + DSH 内核移植成 Swift | 从零写的原生 DSH 客户端 |
| 产品名 / bundle | mini-dsh / `com.openminis.minidsh` | DshApp / `io.github.dshswift.app` |
| 部署目标 | 15 线 15.0，26 线 16.0 | 15.0 |
| **能连真 host** | **是**（远程模式，实测 `/mobile/v1/info` = 200，protocolVersion 1） | **否**（离线回放 `App/Resources/sample-session.json`） |
| **测试** | `MinisTests`：26 线 **537** 用例 / 11 失败；15 线 **362** / 9 失败 | **241** 用例 / 0 失败，`swift test` 本机约 2 秒 |
| 测试性质 | 测的是 **app**（产品行为），有 9–11 个存量失败 | 测的是**协议与装配**（纯逻辑），全绿 |
| 规模（Swift） | 26 线 694 文件 / **338,994** 物理行；15 线 510 / **270,970** | 37 文件 / **6,685** 物理行（Sources 3324 + App 532 + Tests 2829） |
| 呈现层 | 110 文件 / 89,016 物理行（**82,997 非空行**） | `App/Sources` 4 文件 532 行 |
| 架构干净度 | 单体 iOS app，`src/ios/**` 平铺；两条线共用一套代码，靠归并维持 | SwiftPM 三层（Protocol / Session / Presenter），核心不碰 UIKit |
| 维护负担 | 高：两棵树 + 一条"DSH 目录逐字节一致"的硬规矩 + 每次上游 release 的对齐 | 低：单仓库单分支，241 测试 2 秒跑完 |
| 成熟度 | 已装机实测（iPhone 13 / iOS 15.3.1），远程模式与本地模式都在跑 | 已装机验收渲染层，网络链路零代码 |
| 许可 | GPL-3.0（fork 自 OpenMinis） | 见仓库 `LICENSE` |

复现命令：

```powershell
# HEAD 与日期
git -C OpenMinis-iOS26 log -1 --format='%H %ad %s' --date=iso main
git -C OpenMinis-iOS15 log -1 --format='%H %ad %s' --date=iso ios15
git -C D:\AI\dsh-swift log -1 --format='%H %ad %s' --date=iso main
```

---

## 2. 目录结构地图

### 2.1 工作区根（`D:\AI\OpenMinis-iOS-dev`）

```powershell
Get-ChildItem -Force | Select-Object Mode,Name
```

| 条目 | 是什么 | 归类 |
|---|---|---|
| `OpenMinis-iOS26\` | 仓库工作树，分支 `main` = iOS 26 线 | 我们的 |
| `OpenMinis-iOS15\` | 同一仓库的第二个 worktree，分支 `ios15` = iOS 15 线 | 我们的 |
| `src/ios/` | 全部 iOS 源码（两条线各自一份） | 上游 + 移植 + 我们加的，见 §2.2 |
| `docs\` | 本工作区的设计/评审/现状文档（8 篇 md） | 我们的 |
| `verify\` | 验证 harness：39 篇 md、脚本、证据 json/jpg（262 文件，8.2 MB） | 我们的 |
| `_tools\` | 378 个文件，其中 232 个 `.ps1` + 49 个 `.cjs`：构建、探针、selftest、发布 | 我们的 |
| `ipa\` | 59 个本地产物，4.33 GB。**不入库**（`.gitignore:52` 是 `*.ipa`） | 我们的 |
| `shots\` | 712 张设备截图 | 我们的 |
| `_ref\` | 上游参考：`zhaoxiufei-build-ipa.yml`、`Minis-iOS15-unsigned.ipa` | 上游的 |
| `recon-iosr\`、`_audit\`、`_tmp\`、`_testdata\`、`data\`、`logs\` | 侦察、审计、临时件、日志（`_tmp` 2617 文件 3.0 GB） | 我们的（垃圾场） |
| `README.md` | 本工作区说明 —— **已严重过期**，见附录 A | 我们的 |

`_ref` 只有 2 个文件；`data\api-keys.json` 是**密钥文件**，不要提交、不要外传。

### 2.2 `src/ios/` 一级目录（两条线实测列出）

```powershell
Get-ChildItem OpenMinis-iOS26\src\ios -Directory | Select-Object -ExpandProperty Name
Get-ChildItem OpenMinis-iOS15\src\ios -Directory | Select-Object -ExpandProperty Name
```

**26 线 40 个目录 + 10 个文件；15 线 31 个目录 + 9 个文件**（15 线少 9 个本地化目录，也少根目录的 `LOCALIZATION_STYLE.md`）。

```powershell
foreach ($t in @('OpenMinis-iOS26','OpenMinis-iOS15')) {
  "{0}: dirs={1} files={2} lproj={3}" -f $t,
    (Get-ChildItem "$t\src\ios" -Directory | Measure-Object).Count,
    (Get-ChildItem "$t\src\ios" -File | Measure-Object).Count,
    (Get-ChildItem "$t\src\ios" -Directory | Where-Object { $_.Name -like '*.lproj' } | Measure-Object).Count
}
# OpenMinis-iOS26: dirs=40 files=10 lproj=18
# OpenMinis-iOS15: dirs=31 files=9  lproj=9
```

四类标注（判定依据见下方的机械分类命令）：

| 目录 / 文件 | 归类 | 说明 |
|---|---|---|
| `DSH/` | **我们加的** | 66 个 .swift + 1 个 `README.md`。DSH 内核的 Swift 移植 + 远程模式 + 字体子系统。**这是整条线 A 的核心**，两线除 2 文件外逐字节一致 |
| `Views/` (103 文件 / 78,270 行) | **上游的 + 我们改的** | 上游 OpenMinis 的界面。26 线我们动过 73 个文件 |
| `Agent/` (141 / 101,521) | **上游的 + 我们改的** | 上游 agent 层：Chat / MessageList / Backup / Sync / BrowserUse / Speech / Session / Markdown / Jobs / Intents / ISH / Shell / Offload / Background。我们动过 42 个 |
| `Providers/` (75 / 37,396) | **上游的** | 模型供应商适配：Anthropic / OpenAI / Gemini / xAI / Kimi / Copilot / OpenRouter / Antigravity / Thinking / Voice。我们动过 6 个 |
| `Shared/` (47 / 10,550) | **上游的** | 跨模块共享：Config(19 文件) / Environment |
| `MinisTests/` (193 / 44,514) | **上游的 + 我们加的** | 单测。26 线 48 个 XCTestCase 文件 + 144 个 `Standalone/` 顶层脚本（不在测试 target 里） |
| `MinisUITests/` (5 / 1,546) | **上游的 + 我们加的** | 26 线 7 个文件里有 **4 个**是我们新增（`DSHRemoteAcceptance`、`DSHRemoteScreens`、`KeyboardAcceptanceTests`、`MessageOverlapRegressionTests`），上游只有 `MessageListV3UITests`；15 线只有那一个 |
| `Debug/` (24 / 14,933) | **上游的** | 调试面板 |
| `Diagnostics/` (4 / 2,179) | **上游的** | 崩溃/诊断导出 |
| `iSH/` (8 / 4,216) | **上游的** | 设备上的 Linux 沙箱（aarch64 guest） |
| `NativeOffloads/` (8 / 5,607) | **上游的** | C/ObjC 侧的本地卸载 |
| `WebApp/` (7 / 1,310) | **上游的** | 内嵌 web 资源 |
| `FileProvider/` (6 / 1,344) / `ShareExtension/` (2 / 273) / `AgentWidget/` (2 / 465) | **上游的** | 三个扩展。15 线打包时把 AgentWidget / MinisShare 剔除 |
| `Vendor/`、`Resources/`、`Assets.xcassets`、`Configs`、`default_mount`、`Preview Content` | **上游的** | 资源与第三方。`Resources/` 里我们新增了 25 个文件（21 个字体 + 4 个词典/模型表） |
| `*.lproj/`（26 线 **18** 个，15 线 **9** 个） | **上游的** | 本地化。26 线多 de/es/fil/fr/hr/id/ms/pl/pt-BR/ro/th/tr 等；字符串本体在根目录的 `Localizable.xcstrings`（两线都有，是主载体） |
| `Minis.xcodeproj/` | **上游的 + 我们改的** | 两线各自维护，不能跨线复制 |
| `Info.plist`、`Minis.entitlements`、`MinisApp.swift`、`AppDelegate.swift`、`MinisApp-Bridging-Header.h` | **上游的 + 我们改的** | 按线各自维护 |

机械分类命令（对每个一级条目与上游基线做 diff；26 线基线 `b4c0661` = upstream `1.14`，
15 线基线 `v1.13-ios15`）：

```powershell
# 26 线：相对 upstream v1.14 (b4c0661) 每个一级条目的 A/M 计数
$all = git -C OpenMinis-iOS26 ls-tree --name-only HEAD:src/ios
foreach ($e in $all) {
  $st = git -C OpenMinis-iOS26 diff --name-status b4c0661 HEAD -- "src/ios/$e"
  if (-not $st) { "$e`t未改" } else {
    $g = $st | ForEach-Object { $_.Split("`t")[0] } | Group-Object | ForEach-Object { "$($_.Name)=$($_.Count)" }
    "$e`t$($g -join ' ')"
  }
}

# 15 线：相对 v1.13-ios15
$all = git -C OpenMinis-iOS15 ls-tree --name-only HEAD:src/ios
foreach ($e in $all) {
  $st = git -C OpenMinis-iOS15 diff --name-status v1.13-ios15 HEAD -- "src/ios/$e"
  ...
}
```

实测结论：**26 线相对 `b4c0661` 是 `A=100 / M=165`**（新增 67 在 `DSH/`、25 在
`Resources/`、6 在 `MinisUITests/`、2 在 `MinisTests/`）；**15 线相对 `v1.13-ios15` 是
`A=92 / M=151`**。也就是说，**我们在这两个上游之上"改"的部分是 150–165 个文件，
"加"的部分基本就是 `DSH/` 那 66 个 .swift**。

```powershell
# 复现这两个数
(git -C OpenMinis-iOS26 diff --name-status b4c0661 HEAD -- src/ios | Group-Object { $_.Split("`t")[0] } | ForEach-Object { "$($_.Name)=$($_.Count)" }) -join ' '
(git -C OpenMinis-iOS15 diff --name-status v1.13-ios15 HEAD -- src/ios | Group-Object { $_.Split("`t")[0] } | ForEach-Object { "$($_.Name)=$($_.Count)" }) -join ' '
```

### 2.3 `src/ios/DSH/` —— 内核本体

66 个 .swift 文件，31,153 物理行（去掉 `AppFont*` 那 5 个文件 1,987 行之后；字体是与
DSH 无关的独立子系统，但住在同一个目录）。按体量排前 14（字节数）：

```powershell
Get-ChildItem OpenMinis-iOS26\src\ios\DSH -Filter *.swift -File |
  Sort-Object Length -Descending | Select-Object -First 14 |
  ForEach-Object { "{0,9} B  {1}" -f $_.Length, $_.Name }
```

| 文件 | 字节 | 它是什么 |
|---|---:|---|
| `DSHTurnDriver.swift` | 150,579 | 回合驱动的主循环（移植自 DSH `agent.ts`）。**两线允许不同的 2 文件之一** |
| `DSHBundledSkills.swift` | 100,108 | 内置 skill 目录（生成物） |
| `DSHContextPanel.swift` | 83,883 | 上下文面板 UI + 计量 |
| `DSHTurnDriverRun.swift` | 72,974 | 回合内单轮执行 |
| `DSHRemoteClient.swift` | 64,334 | 远程 host 的 HTTP/SSE/WS 客户端（1285 行） |
| `DSHRemoteStore.swift` | 62,887 | 远程会话窗口/游标/本地镜像（1312 行） |
| `DSHWebSearch.swift` | 58,213 | web 搜索 + Keychain 迁移 |
| `DSHCompaction.swift` | 56,543 | 压缩（选区规则 + 影子替换） |
| `DSHPlanMode.swift` | 50,898 | plan 模式与审批 |
| `DSHHostSession.swift` | 50,548 | host 会话模型 |
| `DSHRemoteChatView.swift` | 49,980 | 远程会话页（1002 行） |
| `DSHSpill.swift` | 47,730 | 工具结果溢出策略 |
| `DSHRemoteTranscriptWriter.swift` | 46,232 | 远程转录渲染委托 |
| `DSHTurnDriverAdapter.swift` | 43,166 | 驱动与 app 的适配层 |

**判断**：这是个**重内核**。单个 `DSHTurnDriver.swift` 就有 2688 非空行，
比线 B 整个 `DshPresenter`（1620 行）还大。DSH 目录里还住着一个完整的远程客户端
（15 个 `DSHRemote*` 文件 / 7,567 物理行 / 6,970 非空行），这是线 B 完全没有的东西。

```powershell
# DSHRemote* 规模
$r = Get-ChildItem OpenMinis-iOS26\src\ios\DSH -Filter 'DSHRemote*.swift' -File
"{0} files / {1} lines (non-blank {2})" -f $r.Count,
  (($r | ForEach-Object { (Get-Content $_.FullName).Count } | Measure-Object -Sum).Sum),
  (($r | ForEach-Object { (Get-Content $_.FullName | Where-Object { $_.Trim() -ne '' }).Count } | Measure-Object -Sum).Sum)
```

### 2.4 两线的硬规矩：`src/ios/DSH/**` 逐字节一致

```powershell
pwsh -NoProfile -File _tools\verify-dsh-parity.ps1
```

实测输出（本次运行）：

```
files: ios15=67 ios26=67
differing: DSHTurnDriverBridge.swift, DSHTurnDriver.swift
PASS: DSH parity holds (only DSHTurnDriver.swift and DSHTurnDriverBridge.swift may differ)
```

两个例外各自的字节数：`DSHTurnDriver.swift` ios15=153,021 B / ios26=150,579 B；
`DSHTurnDriverBridge.swift` ios15=7,865 B / ios26=8,719 B。原因是上游 v1.14 给
`AgentContentPart` 的 `.toolUse`/`.toolResult` 各加了关联值，Swift 的枚举模式必须绑全部关联值。
其余 65 个文件（含 `README.md`）**逐字节相同**。

`Views/**`、`Agent/**`、`Providers/**`、`Minis.xcodeproj`、`Info.plist` **不是** parity 文件，
按线各自维护；跨线整文件复制已经两次删掉 26 线自己的类型（`verify/HANDOVER-2026-10-28-ADDENDUM.md` §5）。

---

## 3. 代码规模

### 3.1 数字（物理行口径，本次实测）

| | 26 线（main） | 15 线（ios15） |
|---|---:|---:|
| `src/ios` 全部 .swift | **694 文件 / 338,994 行** | **510 文件 / 270,970 行** |
| 　其中非空行 | 311,454 | 248,602 |
| `DSH/` | 66 文件 / **33,140** | 66 文件 / **33,120** |
| `Agent/` | 141 / **101,521** | 132 / **86,748** |
| `Views/` | 103 / **78,270** | 93 / **69,764** |
| `Providers/` | 75 / 37,396 | 69 / 32,565 |
| `Shared/` | 47 / 10,550 | 47 / 9,742 |
| `MinisTests/` | 193 / 44,514 | 42 / 7,907 |
| `MinisUITests/` | 5 / 1,546 | 1 / 722 |
| `Debug/` | 24 / 14,933 | 24 / 14,708 |
| 只算 app（去掉两个测试 target） | 496 文件 / 292,934 | — |

复现命令（就是任务里指定的那条，实测结果与表格一致）：

```powershell
# 26 线总量
$f = Get-ChildItem OpenMinis-iOS26\src\ios -Recurse -Filter *.swift -File
"{0} files / {1} lines" -f $f.Count, (($f | ForEach-Object { (Get-Content $_.FullName).Count } | Measure-Object -Sum).Sum)

# 15 线总量
$g = Get-ChildItem OpenMinis-iOS15\src\ios -Recurse -Filter *.swift -File
"{0} files / {1} lines" -f $g.Count, (($g | ForEach-Object { (Get-Content $_.FullName).Count } | Measure-Object -Sum).Sum)

# 每个一级目录的明细（26 线；15 线把路径换掉即可）
Get-ChildItem OpenMinis-iOS26\src\ios -Directory | ForEach-Object {
  $n = $_.Name
  $x = Get-ChildItem $_.FullName -Recurse -Filter *.swift -File -ErrorAction SilentlyContinue
  if ($x.Count) { "{0,-22} {1,5} files {2,9} lines" -f $n, $x.Count,
    (($x | ForEach-Object { (Get-Content $_.FullName).Count } | Measure-Object -Sum).Sum) }
}

# 非空行口径
$f = Get-ChildItem OpenMinis-iOS26\src\ios -Recurse -Filter *.swift -File
($f | ForEach-Object { (Get-Content $_.FullName | Where-Object { $_.Trim() -ne '' }).Count } | Measure-Object -Sum).Sum
```

### 3.2 一句判断：内核占多少、UI 占多少

拿 26 线 338,994 物理行做分母：

| 块 | 行数 | 占比 |
|---|---:|---:|
| `Agent/`（含 MessageList、Chat、Backup、Sync…） | 101,521 | **29.9%** |
| `Views/`（纯界面） | 78,270 | **23.1%** |
| `MinisTests/`（测试） | 44,514 | 13.1% |
| `Providers/`（供应商适配） | 37,396 | 11.0% |
| **`DSH/`（新内核 + 远程 + 字体）** | **33,140** | **9.8%** |
| `Shared/` | 10,550 | 3.1% |
| 其余（Debug、iSH、NativeOffloads、Diagnostics、WebApp、扩展、根文件） | ~33,600 | ~9.9% |

```powershell
# 复现占比
$total = 338994
"DSH     {0:N1}%" -f (33140/$total*100)
"Agent   {0:N1}%" -f (101521/$total*100)
"Views   {0:N1}%" -f (78270/$total*100)
"Tests   {0:N1}%" -f (44514/$total*100)
```

**结论：内核只占 9.8%，UI 相关（`Views` + `Agent/MessageList` + `Agent/Markdown`）
占 26.3%（110 文件 / 89,016 物理行 / 82,997 非空行）。**

这正是两条产线的分野所在：

- 线 A 手里握着的是那 **26.3%**（八万三千行已经调好的呈现层），内核换掉了但外壳全在。
- 线 B 手里握着的是那份**内核的一小片**（241 个测试的协议与装配，6,685 行），
  呈现层只有 532 行。

换句话说：**A 的问题不在功能，在体量与双树维护；B 的问题不在代码质量，在它还没有 app。**

---

## 4. 能做什么 / 不能做什么

### 4.1 线 A（mini-dsh）能做的

按能力面，不是按代码面：

**本地模式（不用电脑，全在手机上）**

- 完整 agent 回合：工具调用、skill、记忆、子 agent、MCP、浏览器驱动、设备上的 Linux shell、TTS、语音输入 —— 上游 OpenMinis 的工具实现**一个都没改**，DSH 只是替换了"下一步做什么"的决策。
- 压缩（compaction）**活得过重启**：边界持久化成 Minis 的 `CompactMarker`(v2)，重启后仍知道对话在哪被切、上面为什么变暗。
- 思考块**留在原位**：`thinking → tool → thinking → text` 按到达顺序交错渲染，不塌到顶部。
- 上下文面板**说它量到了什么**：系统提示/工具定义/对话/总计，供应商报了 cache bucket 就显示命中率，没报就显式写"未报告"而不是 0。
- 原循环可一键切回：`AIChatViewModel.useDSHAgentLoop`（`minis.useDSHAgentLoop`，默认 `true`）—— A/B 对比随时可做。

**远程模式（手机连跑着 DSH 的电脑）**

- 配对后能读能写 PC 上的 DSH 会话，整条链路**实测是活的**：

```powershell
# 本机桥的活体验证（本次实测）
$r = Invoke-WebRequest -Uri 'http://127.0.0.1:18788/mobile/v1/info' -TimeoutSec 8 -UseBasicParsing
"HTTP $($r.StatusCode)"; $r.Content
```

  实测返回 `HTTP 200`，`{"protocolVersion":1,"serverId":"5b7c8f40-5951-4a64-8f08-c6ed4fa1ec8b","name":"DS Bot",...}`，
  `capabilities.actions` 列出 **78** 个 action（含 `answer-question`、`queue`、`approvals`、
  `skills-*`、`plugins-*`、`schedules`、`browser-control`、`secret-*`），`historyResume` = `snapshot-merge`。

```powershell
$j = (Invoke-WebRequest 'http://127.0.0.1:18788/mobile/v1/info' -UseBasicParsing).Content | ConvertFrom-Json
$j.capabilities.actions.Count        # 78
$j.protocolVersion                   # 1
$j.capabilities.historyResume        # snapshot-merge
```

- 转录**就是同一份转录**：用户的话仍是气泡，模型切换与注入的上下文变成细状态行，行先自量高度再由列表排版。
- 跟得上：15 秒静默起细横幅，30 秒关流重开，闲置页每分钟探一次，配对被吊销就明说并停下，而不是无限重连。
- 开得快：转录在本地有镜像（只镜像记录，不镜像 goal/todo），先画后连；连上只要游标之后的增量，host 回它"是续上了还是重发了整页"。
- composer 与本地一致：send / stop / `/` 命令（带 `→ PC` / `Local` 徽标）/ 硬件键盘方向键 / 同一个上下文面板 / composer 上方的 goal、todo 面板。
- 能派活：`remote_team_spawn` / `_message` / `_list` / `_output` / `_interrupt` 驱动电脑上真实存在的 Agent Team（有名、可消息、可中断、保留上下文的队友，不是一次性 subagent）。
- 宽屏：iPad 与横屏把会话列夹到 900 pt 居中。

**工具链（设备侧实测过的）**

- `shell_execute` → 模型拿到 `FINAL_BUILD_OK`；`file_write` → `Wrote to /root/final.txt (5 bytes)`；`file_read` 读回 `FINAL`。
- 工具参数不再被吞：`offset=100` + `lines=6` 得 `showing lines 100-105 of 201`；`direction=tail` + `lines=3` 得 `showing lines 199-201 of 201`。
- 压缩真的触发（probe 构建）：surface 条目 18 → 9，估算 tokens 2026 → 1330（−34%），压缩后仍能正确作答。

**构建与发布**

- GitHub Actions 一条流水线出两个 IPA（`MinisDSH-ios15-*` / `MinisDSH-ios26-*`），ad-hoc 签名，装到越狱机。
- 最近一次 release 是 `build-158`（2026-10-28T11:14Z），资产两个，对应 commit `33639ca`。

```powershell
gh api repos/czy20010112/openminis-dshcore/releases --jq '.[0] | {tag_name, name, published_at, assets: [.assets[].name]}'
```

### 4.2 线 A 不能做的

- **iOS 26 后台保活无法验证**：`BGContinuedProcessingTask`（continued processing）已从上游 1.15 移植、能编能链接、单测能跑，但**这台实验室没有 iOS 26 真机**。模拟器不能回答"系统会不会批这个任务"，通配符标识符 `com.openminis.app.continued.*` 也只有 iOS 26 的 iPhone 能回答。默认关闭。
- **group fallback 没接进 DSH 回合**：限流的主模型会**响亮地失败**，而不是静默切到组内下一个成员（原循环有这个行为，DSH 驱动只跟构造时的那个 provider 说话）。要修得先有第二个可测的 provider。
- **上一回合还在收尾时能起第二回合**：队列 vs 中断是个产品决定，没实现。
- **`waitForAny` 是排空整批工具而不是首个完成就唤醒**：延迟是真的，代码里有注释。
- **从手机切模型会改掉配对电脑的默认模型**，还可能丢掉那个 profile 的 thinking effort。这是 host 自身的语义（它没有 session-only 的入口），app 只能如实告知。
- **配对吊销后"静默五分钟"未验证**：设备日志判不了（面板会睡、iOS 会挂起，挂起的 app 与正确死掉的客户端日志一模一样）。这条得在 host 侧观察，检查脚本写好了但需要重启 host 才能跑。
- **iOS 15/16 键盘方向键只验证了一部分**：接线有测试覆盖（两个方向都注册、都优先、都回退到光标移动、无菜单时都拒绝），`↓` / `Return` / dismiss 在设备上确认过；**上方向键的 key event 在 iOS 15/16 上到底会不会送达，没有对应 runtime 无法测**。
- **本地偶发重叠未复现、未洗清**（详见 §5 第 ④ 条）。
- **宿主桥的投影摘要退化**（详见 §5 第 ⑤ 条）：列表页上下文条与侧栏副标题现在是空的。

### 4.3 线 B（dsh-swift）能做的

- 装到 iPhone 上，打开，看到**一份打包好的真实会话**被完整渲染：用户发言、可展开的思考行、工具卡（大结果走全文页）、待办、重试、斜杠命令、压缩标记、交付物、带行内格式的正文。
- `swift test` 在本机 Windows（Swift 6.4.1）上 2 秒跑完 241 个测试，全绿。
- 三层模块互不污染：`DshProtocol`（27 测试）/ `DshSession`（50）/ `DshPresenter`（164），核心不 import UIKit。
- 有一条**线协议常量漂移闸门**：`Tools/check-wire-drift.mjs` 把镜像常量与实际安装的 host 包对拍，CI 里跑。

```powershell
cd D:\AI\dsh-swift
Get-ChildItem Sources -Recurse -Filter *.swift | ForEach-Object { (Get-Content $_.FullName).Count } | Measure-Object -Sum
Get-ChildItem Tests -Recurse -Filter *.swift -File | Select-String -Pattern '^\s*func test' -AllMatches | Measure-Object   # 241
```

### 4.4 线 B 不能做的（四段全缺）

实测：`Sources` 里搜网络 API 只有一条注释命中，**零代码**。

```powershell
Get-ChildItem D:\AI\dsh-swift\Sources -Recurse -Filter *.swift | Select-String 'URLSession|WebSocket|URLRequest|AsyncStream'
# 唯一命中：WireConstants.swift:17  "/// WebSocket 上，靠 `streamId` 区分。"   ← 是注释
```

| 段 | 现状 | 缺什么 |
|---|---|---|
| **P0 配对** | `PairingClient` 协议逻辑完成（27 测试） | `URLSession` 传输实现、不跟随重定向、Keychain 存储、配对 UI |
| **P1a mux + `session.follow`** | 未开始 | `/api/remote.mux` 的 WebSocket 收发、exactKeys 严格序列化、30 秒无帧判死、两级重连回退；snapshot/增量/assistantStream 帧、revision 断档、rebaseline、`turnWindow` 分页 |
| **P1c `$events` 回包** | 状态机完成（18 测试） | 没有任何代码去开这条流、喂 ready/waterfall/cancel 帧、把答复 POST 到 `/api/$events/result` |
| **P1d 壳层** | 未开始 | 会话列表、工作区、设置 |

另外两个"功能在但用户看不到"的缺口：`turnTail` 节点从不产出（token 用量/耗时/上下文占用界面上完全没有）、`inbox` 节点从不产出（排队中的输入不可见）。

**它连的是真 DSH 的 `/api/remote.mux`，而线 A 连的是自家桥的 `/mobile/v1`** —— 两条线说的不是同一套线协议。这一点决定了 §8 的对比不能简单相加。

---

## 5. 已知缺陷

按"对使用者的伤害"排序，不按修起来难不难。

### ① 测试 target 整整一个月没编过（2026-09-29 起 → 2026-10-28 修复）

**事实链**：

```powershell
# 修复提交（两条线各一个）
git -C OpenMinis-iOS26 log -1 --format='%h %ad %s' --date=iso cac8c69
#   cac8c69 2026-10-28 18:35:15 +0800  Make the unit-test target build, for the first time in a month
git -C OpenMinis-iOS15 log -1 --format='%h %ad %s' --date=iso 2215c2a
#   2215c2a 2026-10-28 18:35:23 +0800  The unit-test target on this line has never built either
```

- `MinisTests` 是一个 **synchronized folder**：目录下每个文件都会加入 target，除非在 `project.pbxproj` 的 `membershipExceptions` 里点名。`Standalone/` 目录里的**顶层脚本**（不是 XCTestCase，是带 top-level code 的 swift 脚本）就这样被编进测试 target，报 `expressions are not allowed at the top level`。
- 上游基线 `b4c0661`（2026-09-29，= upstream `1.14`）时 `Standalone/` 已经有 **142** 个文件；`3e83f3a` 一次加 **76** 个、`2cbb1f2` 一次加 **45** 个（都是 2026-09-29）。**这就是一个月前的起点。**

```powershell
git -C OpenMinis-iOS26 ls-tree -r --name-only b4c0661 -- src/ios/MinisTests/Standalone | Measure-Object   # 142
(git -C OpenMinis-iOS26 show --name-only --format='' 3e83f3a -- 'src/ios/MinisTests/Standalone' | Where-Object { $_ -like '*.swift' } | Measure-Object).Count   # 76
(git -C OpenMinis-iOS26 show --name-only --format='' 2cbb1f2 -- 'src/ios/MinisTests/Standalone' | Where-Object { $_ -like '*.swift' } | Measure-Object).Count   # 45
```
- 没人发现的两个原因：CI 只 build app，**从不跑测试**（`.github/workflows/build-ipa.yml` 里搜 `xcodebuild.*test` / `build-for-testing` / `-only-testing` 全部为空）；本地测试构建更早就死在 x86_64 FFmpeg 链接上（`_vstats_version`），根本到不了编译阶段。
- 更糟的是有人为了让 build 闭嘴，把一个**真测试** `ThinkingLevelTests` 也塞进了例外表 —— 它缺 `@testable import Minis`，本来就编不过。

**修完后的实测数字**（`verify/ACCEPTANCE-MATRIX.md` C43/C44/C45/C46，`verified by build + test run`）：

| | 26 线 | 15 线 |
|---|---:|---:|
| 例外表条目（从**编译器报错**生成，不是正则） | 144（131 新增 + 13 原有，重叠 0） | 131 |
| `build-for-testing` | EXIT=0，0 errors | EXIT=0（23 s） |
| `xcodebuild test -only-testing:MinisTests` | **Executed 537 tests, with 11 failures** | **Executed 362 tests, with 9 failures** |
| 失败的**不同**测试数 | 9 | 7 |

**存量失败清单（不修，因为它们在产品行为里，不在 harness 里）**：

- 两条线共有的 **7 个**：`ToolLoopDetectorTests` ×4（`testPollNoProgress_warningAtTenCriticalAtTwenty`、`testGlobalCircuitBreaker_blocksAtThirty`、`testArgsHash_keyOrderInvariant`、`testArgsHash_ignoresToolTitle` —— 全部返回 `("none")` 而期望 `warning`/`critical`）、`ThinkingWireGoldenSnapshotTests.testGoldenSnapshotOfEveryBranch`、`ThinkingRulesRegressionTests.testQwenDualSendsAtRootAndExtraBody`、`CorrectionAdmissionTests.testLatinPhoneticSimilarity`。
- **只在 26 线**的 2 个：`DeviceIdentityLockedKeychainTests.testRealDeviceIdentityIsStableAndNonProvisionalWhenUnlocked`、`SubAgentsCollectionTests.testBuiltInFieldsArePublishedUnderTheAlias`。

**这个缺陷的教训（写在这里是因为它会重犯）**：`membershipExceptions` **必须从编译器输出生成**，不能从正则生成 —— 三个正则给出三个数（113 / 144 / 131）。

```powershell
# 复现"例外表 = 144 且覆盖全部 Standalone 文件"
$files = Get-ChildItem OpenMinis-iOS26\src\ios\MinisTests\Standalone -Recurse -File |
  ForEach-Object { $_.FullName.Replace('D:\AI\OpenMinis-iOS-dev\OpenMinis-iOS26\src\ios\MinisTests\','').Replace('\','/') }
$pbx = Get-Content OpenMinis-iOS26\src\ios\Minis.xcodeproj\project.pbxproj -Raw
"on disk: $($files.Count); in exceptions: $(($files | Where-Object { $pbx -match [regex]::Escape($_) }).Count)"
```

### ② iOS 26 后台保活已移植，但无 iOS 26 真机可验

**状态：ported, not verified on a device。off by default。**

- 代码在：`OpenMinis-iOS26\src\ios\Agent\Background\BackgroundKeepAliveManager.swift`（2696 行；15 线同名文件 2245 行）。`continuedProcessingPreferred` 读 `UserDefaults`，缺省 `false`。
- 全树只有 **1 个文件** `import BackgroundTasks`（就是它），15 线**零个**。
- `Info.plist` 的 `BGTaskSchedulerPermittedIdentifiers`：26 线是 `[com.openminis.app.liveactivity-refresh, com.openminis.app.continued.*]`；15 线只有前一项。
- 为什么是"整块插入"而不是 merge：1.15 围绕这段代码重排了文件布局，而我们的树在同一个文件里已经有自己的 436 行。
- 上游四个部件**有意未搬**（`verify/PORT-NOTES.md` §Refused）：`LocationLAMode` / `laRestartAfterTask` + `willResignActive`/`taskStart` 钩子 / debug RPC 块（`debug.bka.setContinuedMode`、`setProfile`）/ 设置段（设置段其实搬了，在 UI 线）。debug RPC 是**最疼的那个**：没有它就无法在运行时切模式，唯一可观测性只剩 6 条 `[BKA][Continued]` 日志 + 2 秒一次的进度 tick。
- 卡片文案有 **6 个 key 完全没有条目**、**4 个大小写不匹配**（`Read File` vs catalogue 里的 `Read file`）。`AppLocalized` 找不到条目会回退成 key 本身，所以它们显示英文而不是崩 —— 是"未翻译"，不是"坏"。

```powershell
# 复现
Get-ChildItem OpenMinis-iOS26\src\ios -Recurse -Filter *.swift -File | Select-String 'import BackgroundTasks' | Measure-Object   # 1
Get-ChildItem OpenMinis-iOS15\src\ios -Recurse -Filter *.swift -File | Select-String 'import BackgroundTasks' | Measure-Object   # 0
Select-String -Path OpenMinis-iOS26\src\ios\Info.plist -Pattern 'BGTaskSchedulerPermittedIdentifiers' -Context 0,4
Select-String -Path OpenMinis-iOS15\src\ios\Info.plist -Pattern 'BGTaskSchedulerPermittedIdentifiers' -Context 0,4
```

### ③ 两线的测试集不同（不是"都跑同一套"）

```powershell
# 26 线独有 17 个类，15 线独有 1 个类，共有 31 个
$n26 = Get-ChildItem OpenMinis-iOS26\src\ios\MinisTests -Recurse -Filter *.swift -File |
       Where-Object { Select-String -Path $_.FullName -Pattern ': XCTestCase' -Quiet } | ForEach-Object Name
$n15 = Get-ChildItem OpenMinis-iOS15\src\ios\MinisTests -Recurse -Filter *.swift -File |
       Where-Object { Select-String -Path $_.FullName -Pattern ': XCTestCase' -Quiet } | ForEach-Object Name
"26-only: $(($n26 | Where-Object { $n15 -notcontains $_ }).Count)"   # 17
"15-only: $(($n15 | Where-Object { $n26 -notcontains $_ }).Count)"   # 1
"common : $(($n15 | Where-Object { $n26 -contains $_ }).Count)"      # 31
```

- 26 线独有 17 个：`CalendarAllDay`、`DeviceIdentityLockedKeychain`、`Fallback503Budget`、`GeminiSignatureRestore`、`GeminiThinkingPersist`、`GeminiUnsignedNarration`、`GPT6AstraReasoning`、`GPT6SolLunaOpus55`、`HelperModelIdentity`、`MarkdownStripperInputCap`、`OnboardingModelFetch`、`ProgrammaticTurnWait`、`SessionDeletionSupport`、`SubAgentDefinition`、`SubAgentRosterMerge`、`SubAgentsCollection`、`ToolResultImageWire`。
- 15 线独有 1 个：`SharedContainerStoreFallback`。
- 两个类在两线的大小不同：`ContextPolicyTests` 44 vs 37，`ThinkingRulesRegressionTests` 32 vs 26。
- 目录形状也不同：26 线 `MinisTests` 有 **193** 个文件（49 个顶层 + **144** 个 `Standalone/`），其中 **48** 个是真的 `XCTestCase`；15 线只有 **42** 个（33 个顶层 + **9** 个 `Standalone/`），其中 **32** 个是 `XCTestCase`。

```powershell
foreach ($t in @('OpenMinis-iOS26','OpenMinis-iOS15')) {
  $d = "D:\AI\OpenMinis-iOS-dev\$t\src\ios\MinisTests"
  $cls = Get-ChildItem $d -Recurse -Filter *.swift -File | Where-Object { Select-String -Path $_.FullName -Pattern ': XCTestCase' -Quiet }
  "{0}: total={1} top={2} Standalone={3} XCTestCase={4}" -f $t,
    (Get-ChildItem $d -Recurse -File | Measure-Object).Count,
    (Get-ChildItem $d -File | Measure-Object).Count,
    (Get-ChildItem "$d\Standalone" -File -ErrorAction SilentlyContinue | Measure-Object).Count,
    $cls.Count
}
# OpenMinis-iOS26: total=193 top=49 Standalone=144 XCTestCase=48
# OpenMinis-iOS15: total=42  top=33 Standalone=9   XCTestCase=32
```

**任何"两条线跑的是同一套测试"的说法都是错的。**

### ④ 本地偶发重叠：未复现，也未洗清

- 两个重叠缺陷**已用测量关闭**：发送后气泡压住正文、折叠 thinking 块后错位。第三个 —— "普通本地聊天里偶发" —— 是**静态态缺陷**，而在状态转移之后采样的探针看不见静态态缺陷。
- 为什么看不见：cell 的高度来自它拿到的 layout attribute，所以当两个数都错时它们恰好相等（`frame == attributes` 是构造性相等）。要换成一个**状态**判据：这个高度是从哪来的（cache / precalc / estimate / 200 pt fallback）。fallback 等于"没有信息"，可见内容 cell 上出现 fallback 本身就是缺陷。
- 静息态探针已经存在，跨四个触发边沿（滚动、前后台切换、会话切换、闲置）测下来：**没有裁剪，没有未解决的不匹配**。
- 要复现得满足特定条件：一段包含**单行截断工具行**的长对话，滚动到其中一行进入视区。屏幕全是折行、且保持不动 —— 测不出来（实测 65 个样本全 0，滚动时才 1→5）。
- 相关的一个假阳性已被识别并抑制：内容探针把"想要多高"与"拿到多高"相比，每一个以 `…` 结尾的单行工具行都报 `want=83 frame=36`，而那些行是对的 —— 截断就是功能本身。现在只在内部文本视图自报被裁剪时才报。

证据目录：`verify/UI-OVERLAP-DIAGNOSIS.md`、`verify/HANDOVER-2026-10-28-ADDENDUM.md` §8/§12/§15、`_tools\rest-overlap-probe.ps1`、`_tools\ui-overlap-probe.ps1`。

### ⑤ 宿主桥的投影摘要退化：列表页上下文条与侧栏副标题现在是空的

**这是唯一一条"用户现在就能看见"的缺陷。**

DSH `0.2.2-rc.5` 把三个投影在 summary 通道里标成了 `SessionProjectionSummaryExcluded`，于是 `session.list()` 的行里**根本没有这几个 key**：

```powershell
# 本机安装的 dsh 包内实测（三个 summary: false）
$root='C:\Users\CZY098\AppData\Roaming\fnm\node-versions\v24.13.0\installation\node_modules\@deepseek-ai\dsh\node_modules\@deepseek-ai'
Select-String -Path "$root\dsh-token-meter\lib\types\usage-projection.js" -Pattern 'summary:'      # 187: summary: false  ← contextPressure
Select-String -Path "$root\dsh-session-stats\lib\types\projection.js" -Pattern 'summary:'         # 166: summary: false  ← sessionStats
Select-String -Path "$root\dsh-session-turn-outline\lib\types\projection.js" -Pattern 'summary:'  # 133: summary: false  ← turnOutline
```

类型层面是显式的：

```
// dsh-api-session-controller/lib/typert.host.js（本机安装包内）
contextPressure: SessionProjectionSummaryExcluded<ContextPressureProjection>;
contextBreakdown: SessionProjectionSummaryExcluded<ContextBreakdownProjection>;
```

**后果**：桥的 `list()` 仍然照读这三个字段（`dsh.js:650` 读 `turnOutline`、`:663` 读 `sessionStats`、`:711` 读 `contextPressure`），读到的永远是 `null`。因为桥是防御式写法，不会崩，只是：

- **列表行的上下文占用条静默消失**（Swift 侧 `DSHRemoteTypes` / `DSHRemoteStore` / `DSHRemoteSidebar` 共命中 `contextPressure` 13 次）。
- **侧栏副标题与「N turns」消失**（`DSHRemoteClient.swift:123-136` 把 `preview`/`turns` 解成 `String?`/`Int?`，静默变 nil）。

这正是 `dsh-swift/docs/PITFALLS.md` 第 38 条描述的模式：**"某类信息没显示"和"这类信息不存在"在界面上长得一样**。

修法（`docs/UPSTREAM-DELTA.md` §6 P0-1，估 1.5 人日）**不是换字段来源，是换数据通路**：`list()` 只给 `title`+`blank`+`lastPromptAt`，三个被排除的字段改为进会话时用 `follow()` snapshot 或 `service.projections({sessionId})`（全量）取，侧栏按"会话行先出、占用条后补"渲染。**推荐折中**：只改桥，在 `list()` 之后对最近 N（≤20）条逐个补一次 `service.projections()`，Swift 侧一行不动 —— 因为如果改 Swift，`DSHRemoteSidebar.swift` / `DSHRemoteStore.swift` 都在 `src/ios/DSH/**` 里，必须两棵树同批改、逐字节一致。

```powershell
# 桥侧现状复现（桥源码无 git，改了要重启 DSH）
$p = 'D:\AI\DSH\03-dev-infra\ds-bot-mobile\ds-bot\src\mobile'
Select-String -Path "$p\dsh.js" -Pattern "projection\(values, '(contextPressure|turnOutline|sessionStats)'\)"
# 650 / 663 / 711 —— 三处都在读，读到的都是 null
```

### ⑤-b 附带：桥的另外两处已破契约（同一份文档）

- `SessionPromptRequest.mode` 变成**必填**（`dsh.js` 的 `prompt({...})` 没传 `mode: 'queue'`）。修法是 1 行，0.1 人日。
- `sessionController.page()` 已 deprecated，应改 `events()`（`dsh.js` 里两处入口）。修法同签名替换，0.5 人日。

两条都还在 `docs/UPSTREAM-DELTA.md` §6 的 P0 清单里，**没修**。

---

## 6. 发布与版本策略

### 6.1 两线一流水线

单个文件 `.github/workflows/build-ipa.yml`（23,385 B），三个 job：

| job | runner | 超时 | check out | 产出 |
|---|---|---:|---|---|
| `build-ios15` | `macos-14` / Xcode 16 | 150 min | **`ref: ios15`** | `MinisDSH-ios15-unsigned.ipa` |
| `build-ios26` | `macos-26` / Xcode 26 | 180 min | **`ref: main`** | `MinisDSH-ios26-unsigned.ipa` |
| `publish` | `ubuntu-latest` | — | — | GitHub Release，合两个 artifact |

26 线 job 里有一道存在性探针（`git ls-remote --exit-code --heads ... main`），**它曾经问的是 `ios26` 这个早就不存在的分支**，答案永远 false，于是后面 16 个 step 全被跳过，job 绿着但什么都没建。现在探的是 `main`。

两处必须对照的行（行号即文件行号）：

```
 80:          ref: ios15        ← 少了这行，push 到 main 会用 ios15 的名字发布 26 线的包
262:          if git ls-remote --exit-code --heads ... main   ← 探针
274:          ref: main
518:            echo "tag=build-${GITHUB_RUN_NUMBER}" >> $GITHUB_OUTPUT
```

```powershell
Select-String -Path OpenMinis-iOS26\.github\workflows\build-ipa.yml -Pattern 'ref: ios15','ref: main','ls-remote','runs-on'
```

**CI 不跑测试**（这是 §5 ① 的根因之一）：

```powershell
Select-String -Path OpenMinis-iOS26\.github\workflows\build-ipa.yml -Pattern 'xcodebuild.*test','build-for-testing','-only-testing'
# 空
```

### 6.2 tag 形式：`build-NNN`

推 `main` / `ios15` 或手动 dispatch 时，`publish` job 用 `GITHUB_RUN_NUMBER` 当 tag：

```
tag   = build-<GITHUB_RUN_NUMBER>
title = Minis DSH build <N> (<UTC 时间戳>Z)
```

**这条也是修的**：以前是单个滚动 release `latest-main`，它会把历史上每一个 IPA 都攒着（每次构建两个资产，改名后新旧名又同时挂着），下载列表无界增长，最新一版肉眼无法辨认。现在**每次构建一个自带 tag 的固定下载**。

本地 tag 现状（`git tag` 共 99 个，其中 `build-*` 55 个、`0-beta-*` 17 个、`v*` 1 个、其余 26 个）：

```powershell
git -C OpenMinis-iOS26 tag | Group-Object { 
  if ($_ -like 'build-*') {'build-*'} elseif ($_ -like '0-beta-*') {'0-beta-*'} elseif ($_ -like 'v*') {'v*'} else {'other'} 
} | ForEach-Object { "$($_.Name)=$($_.Count)" }
# build-*=55  other=26  0-beta-*=17  v*=1
```

- `build-*` 从 `build-65`（2026-10-16）到 `build-158`（2026-10-28）。**`build-157` 与 `build-158` 都指向 `33639ca`**（当前 HEAD）。
- 上游 tag 也在本地：`1.12` / `1.13` / `1.14` / `1.15` / `v1.13-ios15` / `0.1..0.22-preview` / `0-beta-build30..48`。**注意 tag 对象 ≠ commit**，比大小必须 peel：`git rev-parse '1.15^{commit}'` = `6eda552`。
- 打 `v*` tag 会走版本化 release 分支（`title = Minis DSH <tag>`），但本地仅有一个 `v1.13-ios15`，是上游的。

### 6.3 `ipa/` 目录约定

- 位置：工作区根 `D:\AI\OpenMinis-iOS-dev\ipa\`，**59 个文件 / 4.33 GB**，`.gitignore:52` 是 `*.ipa`，**不入库**。
- 命名两种并存（历史遗留）：
  - 旧的：`Minis-DSH-<short-sha>-<yyyyMMdd-HHmmss>-unsigned.ipa`（如 `Minis-DSH-05b81eb-20261015-032625-unsigned.ipa`）
  - 新的：`MinisDSH-<line>-<label>.ipa`，其中 `<line>` ∈ {`ios15`,`ios26`}，`<label>` 是 `vNN` / `diagN` / `buildNNN`
- 发布到设备的固定位置是 SMB 共享，**只保留最新一份**（`_tools\publish-ipa.ps1`）：

```
F:\smb\ipa\MinisDSH-ios15-unsigned.ipa
F:\smb\ipa\MinisDSH-ios26-unsigned.ipa
F:\smb\ipa\BUILD.txt          ← 记录每个 IPA 的 sha256 / 字节数 / 构建时间 / 出处 commit
```

2026-10-28 的 `BUILD.txt` 实测内容：`release: ios15 e91fa61 / main c041157 (build-145)`，另有 `ios15-diag4b`（probes only，never publish），并逐条列了 VERIFIED / UNVERIFIED。

```powershell
Get-ChildItem ipa -File | Measure-Object Length -Sum
Get-Content F:\smb\ipa\BUILD.txt
```

### 6.4 probe 构建永不发布

手动 dispatch 时有两个开关（`compaction_probe`、`spill_probe`），它们把阈值降到很低，好让设备日志里出现真实的压缩 / 溢出。开了之后：

- IPA 文件名带 `-probe` 后缀；
- `publish` job 的 `if` 里显式 `&& !inputs.compaction_probe && !inputs.spill_probe`，**拒绝发布**；
- 用**编译期条件**（`SWIFT_ACTIVE_COMPILATION_CONDITIONS`）而不是运行时 flag —— 因为 app 启动时注册自己的 defaults 并整份重写 plist，外部写入的 key 会被丢掉。

而且两个条件必须**拼在一个 setting 里**传：第二个 `SWIFT_ACTIVE_COMPILATION_CONDITIONS` 会替换第一个而不是追加。

### 6.5 本地构建（设备线）

```powershell
# Mac 侧（见 §6.6–§6.7）跑模拟器/设备构建与截图，单入口
pwsh -File _tools\mac-remote-build.ps1 -Tree ios26 -Configuration Release -Destination device
```

这个脚本**仍然写着 `ssh m2` 与 `~/om-ios26` / `~/openminis-dshcore`** —— 全部作废，见 §6.6。

### 6.6 构建机：MacBook Pro / Apple M5 Pro — **旧文档里的 m2 路径全部作废**

**唯一入口**：只能经 VPS 反向 SSH 隧道，Windows 侧 `ssh m5 '<cmd>'`。

本次实测（2026-12-08）：

```powershell
ssh -o BatchMode=yes -o ConnectTimeout=15 m5 'uname -a; sw_vers -productVersion; sysctl -n hw.model; xcodebuild -version; df -h / | tail -1; sysctl -n hw.memsize'
```

```
Darwin czymbp.local 27.2.0 ... RELEASE_ARM64_T6050 arm64
27.2.1
Mac17,9
Xcode 27.2   (Build 27B52)
/dev/disk3s1s1  926Gi  13Gi  631Gi  2%  /
25769803776                     # 24 GB
```

| 项 | 值 |
|---|---|
| 机型 | MacBook Pro **Mac17,9** / **Apple M5 Pro**（15 核）/ 24 GB |
| 系统 | **macOS 27.2.1**（build 26B131），arm64 |
| Xcode | **27.2**（27B52），唯一 SDK **iOS 27.2**；SDK 的 `MinimumDeploymentTarget = 15.0` |
| Swift | 6.4.2（arm64-apple-macosx27.2.0） |
| 模拟器 | runtime **只有 iOS 27.2**（两个，无 iOS 15/16/26）。**已创建的实例**：`iPhone Duo`、`iPhone 18 Pro`、`iPhone 18 Pro Max`、`iPhone 17e`、`iPhone 17`、`iPhone Air` + 5 个 iPad + 5 个 Apple Watch。**没有 `iPhone 17 Pro` 这个实例**（只有该设备*类型*）—— 旧文档里的 `-destination 'platform=iOS Simulator,name=iPhone 17 Pro'` 在这台机器上会直接失败 |
| 工具链 | Homebrew 7.0.13、node v24.22.3、pnpm 12.21.0、**xcodegen 2.46.0**、gh（已登录 `czy20010112`）、git 2.54.0 |
| 磁盘 | 926 Gi，实测余 630–677 Gi |
| FileVault | **On** —— 重启会停在解锁界面，隧道不会自起；无人值守重启用 `sudo fdesetup authrestart` |
| 网络 | github.com 直连 200（`curl -o /dev/null -w '%{http_code}'` 实测） |
| iOS 设备 | **一台都没接**（`system_profiler SPUSBDataType` 无 iPhone） |

### 6.7 m5 上首次搭建这两个镜像（目前还没有）

```powershell
# 实测：这两个目录都不存在
ssh -o BatchMode=yes m5 'ls -d ~/om-ios26 ~/openminis-dshcore'
# ls: /Users/czy098/om-ios26: No such file or directory
# ls: /Users/czy098/openminis-dshcore: No such file or directory
```

**建议目录**（换掉旧文档的 `~/om-ios26` / `~/openminis-dshcore`，与本地树名对应）：

```
~/mini-dsh/OpenMinis-iOS26      ← 分支 main     = iOS 26 线
~/mini-dsh/OpenMinis-iOS15      ← 分支 ios15   = iOS 15 线（与上者同一仓库的第二个 worktree）
~/dsh-swift                     ← 线 B（可选，只读参考）
```

**步骤 1 — 克隆（一个仓库两个 worktree）**

```bash
mkdir -p ~/mini-dsh && cd ~/mini-dsh
git clone --recurse-submodules https://github.com/czy20010112/openminis-dshcore.git OpenMinis-iOS26
cd OpenMinis-iOS26 && git checkout main
git worktree add ../OpenMinis-iOS15 ios15
git submodule update --init --recursive        # deps/ish 与 deps/proot，缺了原生构建必挂
```

**步骤 2 — 原生依赖工具（CI 里装的那套，本机目前只装了一半）**

实测 m5 已有：`ninja` `llvm` `lld` `meson`。**缺**：`libarchive` `pkg-config` `go`。

```bash
brew install libarchive pkg-config ninja llvm lld meson
# CI 的 PATH 拼法（两个 job 都一样）：
echo 'export PATH="/opt/homebrew/opt/llvm/bin:/opt/homebrew/opt/lld/bin:/opt/homebrew/opt/libarchive/bin:$PATH"' >> ~/.zshrc
echo 'export PKG_CONFIG_PATH="/opt/homebrew/opt/libarchive/lib/pkgconfig"' >> ~/.zshrc
# 【坑】go 用 brew 装会装成 1.25+，而 26 线 CI 明确要求 go 1.25（15 线要 1.22，按线选）
brew install go            # 需要 15 线旧版本时用 go@1.22 并切换 PATH
```

**步骤 3 — 那份不入库的配置文件**

```bash
cp -n src/ios/Configs/ProviderCustomization.xcconfig.example src/ios/Configs/ProviderCustomization.xcconfig
```

它被 `.gitignore` 忽略（`src/ios/Configs/ProviderCustomization.xcconfig`）。**覆盖式同步 `src/ios` 会把它删掉**，然后构建在"读工程"阶段失败，看起来像工程文件损坏而不是缺配置。

**步骤 4 — 原生依赖构建（首次 30–60 分钟，之后走磁盘缓存）**

```bash
cd ~/mini-dsh/OpenMinis-iOS26
chmod +x deps/*.sh
./deps/build_lame.sh          # 必须最先：FFmpeg 链接 LAME，顺序错了 MP3 编码会被静默丢弃
./deps/build_ffmpeg.sh
./deps/build_ish.sh
./deps/prepare_alpine_rootfs.sh
./deps/build_rclone_ios.sh
```

**步骤 5 — 26 线还要额外装 Metal 工具链**（Xcode 26+ 起 Metal 是独立组件；缺了 FFmpeg 的 configure 会静默砍掉 `yadif_videotoolbox`）：

```bash
xcodebuild -downloadComponent MetalToolchain
xcrun -sdk iphoneos metal --version
```

**步骤 6 — 冒烟构建 + 跑测试**

```bash
# 26 线 app
xcodebuild -project src/ios/Minis.xcodeproj -scheme Minis -configuration Release \
  -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO build

# 测试：必须 arm64 单架构。x86_64 slice 链接 FFmpeg 会失败（_vstats_version）——
# 正是这个失败把坏掉的测试 target 藏了一个月
xcodebuild -project src/ios/Minis.xcodeproj -scheme Minis \
  -destination 'generic/platform=iOS Simulator' ARCHS=arm64 ONLY_ACTIVE_ARCH=YES build-for-testing
xcodebuild -project src/ios/Minis.xcodeproj -scheme Minis \
  -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:MinisTests test
```

> ⚠️ 两个坑叠在一起：
> 1. **测试 bundle 声明 `IPHONEOS_DEPLOYMENT_TARGET = 26.2`**（两线都是），跑测试的 SDK 必须 ≥ 26.2。m5 上只有 iOS **27.2** runtime —— 够。
> 2. **m5 上并不存在 `iPhone 17 Pro` 这个模拟器实例**（只有该设备*类型*）。实测可用的 iPhone 实例是 `iPhone Duo` / `iPhone 18 Pro` / `iPhone 18 Pro Max` / `iPhone 17e` / `iPhone 17` / `iPhone Air`。`verify/PORT-NOTES.md` 里那条 `name=iPhone 17 Pro` 的命令照抄会失败。
>
> ```powershell
> ssh -o BatchMode=yes m5 'xcrun simctl list devices available | grep iPhone'
> ```

**步骤 7 — 把该传的传上去**（scp 大文件 >32 KB 会截断，用 `tar cz | ssh` 或 `~/bin/cafetch`）

```powershell
# Windows → Mac：整树同步（比 scp 逐文件稳）
tar -cz -C D:\AI\OpenMinis-iOS-dev OpenMinis-iOS26 | ssh m5 'mkdir -p ~/mini-dsh && tar -xz -C ~/mini-dsh'
# 或者用 Mac 侧反拉（Mac 有 IPv6 公网）
ssh m5 '~/bin/cafetch "D:\AI\x.zip" ~/Downloads/'
```

**步骤 8 — 长任务不要指望一条 ssh 跑完**

```bash
ssh m5 'nohup bash /tmp/build26.sh > /tmp/build26.log 2>&1 & echo $!'
# 然后轮询：
ssh m5 'tail -40 /tmp/build26.log'
```

Windows→m5 的 ssh 会莫名掉线（`client_loop: send disconnect: Unknown error`，或几秒的
`Connection refused`）。**3 分钟以上的活一律 nohup + 轮询。**

### 6.8 设备

| 项 | 值 |
|---|---|
| 设备 | **iPhone 13 / iOS 15.3.1 / 已越狱 / ad-hoc 侧载** —— **唯一在册实测机** |
| 装机通道 | `ios-mcp` 在 LAN：`http://192.168.5.13:8090/mcp`；`POST /upload_file`（raw bytes）→ `install_app(device path)` |
| 前置 | **iPhone 必须解锁且亮屏**。ios-mcp 1.2.5 有锁屏保护——锁屏时 `install_app`/`tap_screen`/`input_text`/`launch_app` 全被拦，只允许截图/读状态/`wake_and_home` |
| 一条命令 | `pwsh -NoProfile -File _tools\install-and-verify.ps1 -IpaPath <ipa>` |
| iOS 26 真机 | **没有**。所以 §5 ② 永远只能停在 "ported, not verified" |

### 6.9 本机 DSH 与宿主桥

| 项 | 值 |
|---|---|
| DSH | `@deepseek-ai/dsh` **0.2.2-rc.5**（`npm view ... dist-tags` 实测：`latest` = `next` = 0.2.2-rc.5，`alpha` = 0.2.3-alpha.4） |
| 桥的源码 | `D:\AI\DSH\03-dev-infra\ds-bot-mobile\ds-bot\src\mobile\` —— **无 git，改了要重启 DSH** |
| 桥的规模 | `server.js` 43,023 B/737 行 · `dsh.js` 67,510 B/1473 行 · `adapter.js` 75,366 B/1003 行 · `projection.js` 13,731 B/191 行 · `auth.js` 9,213 B/177 行 |
| 桥的监听 | `http://127.0.0.1:18788`，前缀 `/mobile/v1` |
| 桥的日志 | `C:\Users\CZY098\.dsh\bot\mobile\mobile-req.log`（14,823 B，最后写入 2026-12-06 20:31） |

日志尾部实测：

```
[mobile-req] t=2026-12-06T12:31:47.295Z device=37a9cb13 route=/auth/refresh status=401 code=UNAUTHORIZED
[mobile-req] t=2026-12-07T17:31:37.562Z device=none     route=/dsh/sessions status=401 code=UNAUTHORIZED
```

即：**`/mobile/v1/info` 是公开的（200），而 `/dsh/*` 需要配对令牌（未授权时 401）**。
这也是 4.1 里"实测 200"只对 `info` 成立的原因。

```powershell
# 两条一起验
(Invoke-WebRequest 'http://127.0.0.1:18788/mobile/v1/info' -UseBasicParsing).StatusCode      # 200
try { Invoke-WebRequest 'http://127.0.0.1:18788/dsh/sessions' -UseBasicParsing } catch { $_.Exception.Message }   # 401
```

---

## 7. 许可

**GPL-3.0**（`LICENSE`，674 行，GNU GPL v3 全文，两线各自一份）。

这是从 OpenMinis fork 来的派生作品，上游是 GPL-3.0，所以本仓库也只能是 GPL-3.0。

### 7.1 为什么发布时必须带 §5(a) 声明

GPL-3.0 **§5(a)** 要求：修改过的源码分发时，必须**显著地标明你改过它，并给出修改日期**。
仓库的 `README.md:5` 就是这条声明：

```markdown
> **This is a modified version of OpenMinis** (GPL-3.0 §5(a)). Last modified: **2026-10-28**.
> Upstream: [OpenMinis/OpenMinis](https://github.com/OpenMinis/OpenMinis). This repository is not
> affiliated with the upstream project and does not speak for it; the upstream name and icon are
> not covered by the code licence and remain with their authors.
```

所以每次发布（打 tag、写 release notes、发 IPA）都要保证这句话**还在、日期是新的**。
日期不更新等于声明失真。

### 7.2 同时要满足的三件事

1. **源码随二进制一起给**。这个仓库就是那份源码 —— 所以 release 里必须能指回具体 commit（`build-NNN` tag 就是这个作用，`BUILD.txt` 里也逐个记了 commit）。
2. **保留原作者的版权声明**。上游 `LICENSE` 与 `THIRD_PARTY_LICENSES.md` 不动；两线的 `THIRD_PARTY_LICENSES.md` 已经分叉（26 线 61 行、15 线 55 行，26 线多了 KaTeX/Android 侧条目）。
3. **不暗示自己是官方**。GPL-3.0 **不授予商标权**：上游的项目名与图标仍归作者，不随代码授权。改掉品牌元素是许可允许的修改；声称自己是官方项目则不是。这也是为什么 bundle 是 `com.openminis.minidsh`、App Group 是 `group.com.openminis.minidsh` —— **刻意与官方 OpenMinis 区分，好让两者能共存**。

```powershell
Select-String -Path OpenMinis-iOS26\README.md -Pattern '5\(a\)|GPL-3.0|Last modified'
#    5: > **This is a modified version of OpenMinis** (GPL-3.0 §5(a)). Last modified: **2026-10-28**.
#  165: upstream **GPL-3.0** licence (see [LICENSE](LICENSE)).
#  167-168: the source ships with the binaries … the modification is declared above with its date.
```

### 7.3 第三方

`THIRD_PARTY_LICENSES.md` 列了随包的第三方：iSH（ARM64 fork，**GPL-3.0**，是整包必须 GPLv3 的
核心原因）、FFmpeg、LAME、rclone（MIT）、tiktoken（MIT）、RealTimeCutVADLibrary（MIT + ONNX Runtime
MIT + WebRTC BSD-3）、KaTeX（MIT，26 线有）等。**改这些组件或换版本时要同步改这张表。**

---

## 8. 两条产线怎么选 —— 只摆事实，不做决定

### 8.1 对照

| | 线 A：mini-dsh | 线 B：dsh-swift |
|---|---|---|
| **能力：能不能连 host** | **能**。远程模式跑通了，`/mobile/v1/info` = 200（protocolVersion 1），有配对、mux+follow 的等价实现（自研协议）、`$events` 回包、会话列表/设置壳层 | **不能**。四段全缺，只渲染打包好的 `sample-session.json` |
| **能力：本地模式** | 有，全在手机上（iSH Linux 沙箱、工具全套、TTS、语音） | 没有概念 |
| **能力：工具/技能/MCP/子 agent** | 上游全套原样保留 | 无（是呈现层） |
| **测试：数量** | 537（26 线）/ 362（15 线） | **241** |
| **测试：状态** | 11 / 9 个**存量失败**；一个月没编过，2026-10-28 才修好 | **0 失败**，`swift test` 2 秒 |
| **测试：测什么** | 测的是 app 的产品行为（模型路由、思考等级、Keychain、压缩…） | 测的是协议、窗口、装配（纯逻辑） |
| **测试：能不能在本机跑** | 不能。要 macOS + Xcode + iOS ≥26.2 SDK + arm64 | **能**，Windows 上 Swift 6.4.1 直接跑 |
| **架构干净度** | 低。单体 app，`src/ios/**` 平铺；两棵树 + 一条逐字节一致的硬规矩 | **高**。SwiftPM 三层，核心不碰 UIKit，CI 有 `test-linux` / `wire-drift` / `build-ios` 三个 job |
| **代码量** | 338,994 行（26 线） | 6,685 行 |
| **呈现层** | **82,997 非空行**（110 文件） | 532 行 |
| **补完剩余工作要多久** | 上游已齐平，**无必须追的代码**；欠的是 1.14→1.15 的可选债（`LogRedaction` 0.5、`CrashBreadcrumbs` 1、`RequestBudget` 1、`ToggleAnchorMath` 1、`ToolFoldPlanner` 0.5、`InjectedTweakSelectorGuard` 0.5、`Shared/Config` 2 ≈ **6.5 人日**）+ 结构债（P2-2/P2-3 合 20–30 人日，仅 TRIGGER 成立时做） | **10–14 人日**补完四段协议（配对 2–3 / mux+follow 4–6 / `$events` 2–3 / 壳层 2）；**但**修完之后它也只有 532 行渲染层 |
| **维护成本** | 高：双树 × 每次上游 release。实测 churn：`1.13→1.14` 呈现层 48 文件 / +9,964 行；`1.14→1.15` 197 文件 / **+55,992 行**（`src/ios` 整体 751 文件 / +206,520/−55,559，18 个 commit） | 低：单仓库单分支，241 测试 2 秒，drift 闸门自动发现协议漂移 |
| **风险** | 双树漂移（已有一次：非 parity 文件被跨线复制，两次构建失败）；宿主桥的投影退化（§5 ⑤） | 会把唯一能连 host 的实现删掉 |

```powershell
# 上游 churn 复现
git -C OpenMinis-iOS26 diff --shortstat 4ef2900 b4c0661 -- src/ios/Views src/ios/Agent/MessageList src/ios/Agent/Markdown
#   48 files changed, 9964 insertions(+), 874 deletions(-)          ← 1.13 → 1.14
git -C OpenMinis-iOS26 diff --shortstat b4c0661 6eda552 -- src/ios/Views src/ios/Agent/MessageList src/ios/Agent/Markdown
#  197 files changed, 55992 insertions(+), 32260 deletions(-)      ← 1.14 → 1.15
git -C OpenMinis-iOS26 diff --shortstat b4c0661 6eda552 -- src/ios
#  751 files changed, 206520 insertions(+), 55559 deletions(-)
```

### 8.2 线 B 缺的四段（原文列清，不合并成一句）

1. **配对**（P0）：`/connect` 换发、403/401/409 分治、Keychain、两级重连。协议逻辑有 27 个测试，`Transport` 只有协议声明**没有实现**。
2. **mux + `session.follow`**（P1a）：WebSocket 收发、`exactKeys` 严格序列化、30 秒无帧判死、两级重连回退；snapshot / 增量 / assistantStream 帧、revision 断档、rebaseline、`turnWindow` 分页。**未开始**。
3. **`$events` 回包**（P1c）：状态机有 18 个测试，但没有任何代码去开这条流、喂帧、把答复 POST 回 `/api/$events/result`。
4. **壳层**（P1d）：会话列表、工作区、设置。**未开始**。

### 8.3 `docs/UPSTREAM-DELTA.md` §4 已经算过的两笔账

那份文档对同一组事实给出的估算（**引用，不是本文件的判断**）：

> **补 10–14 人日买不到新能力。** 因为 mini-dsh 的远程模式**已经能连 host**（活体验证 `/mobile/v1/info` = 200，本机 0.2.2-rc.5）。
> **迁移要丢掉 82,997 行可用的呈现层，重写成本是 275–400 人日**，不是 10–14。
> —— `docs/UPSTREAM-DELTA.md` §4.6

四段工作量拆分（同文档 §4.3）：P0 配对 **2–3** / P1a mux + follow **4–6** /
P1c `$events` 回包 **2–3** / P1d 壳层 **2**，合计 **10–14 人日**。
而"285–414 人日"那条是"275–400 的重写 + 10–14 的协议补齐"。

275–400 这个数出自 `docs/SWIFT-DSH-1TO1-DESIGN.md` §9（WBS 从 136–188 修订为 275–400，
同文档 §12 又写成本方案 275–386、审计独立估计 275–400，"一致性良好"）。

**两条线说的不是同一套线协议**，这是估算不能相加的原因：线 A 的 6,970 行远程实现对话的是
自研桥 `/mobile/v1/*`；线 B 对话的是真 DSH 的 `/api/remote.mux`。线 A 的实施里，
`DSHRemote*` 那 15 个文件里真正能抄给线 B 的约 1,759 行（传输代码），其余 5,211 行是 SwiftUI 界面。

（引用边界：`docs/` 下的 `ios26-dsh-host-selection.md`、`SWIFT-UI-ON-DEVICE-DSH.md`、
`SWIFT-DSH-1TO1-DESIGN.md`、`REVIEW-AND-PLAN-v3.md`、`UI-DESIGN-FROM-DATA.md` 这 5 篇是
**为线 B 写的设计与评审**，不是线 A 的现状文档。）

---

## 附录 A：与旧文档矛盾的实测清单

**只列本次跑命令核实过的矛盾。每条都给复现命令。**

| # | 旧说法（出处） | 实测 | 命令 |
|---|---|---|---|
| **1** | 工作区 `README.md:19,29` 说 `OpenMinis-iOS26` = 分支 **`ios26`**，`OpenMinis-iOS15` = 分支 **`main`** | **反了**。`OpenMinis-iOS26` = **`main`**（iOS 26 线），`OpenMinis-iOS15` = **`ios15`**。`ios26` 这个分支**不存在**（本地没有，远端 `gh api .../branches` 只有 `main` + `ios15`） | `git worktree list` / `git branch -a` / `gh api repos/czy20010112/openminis-dshcore/branches --jq '.[].name'` |
| **2** | 工作区 `README.md:33,42` 说两线"**20 个文件**字节一致"、"其余 **19 个**文件字节一致" | DSH 目录**共 67 个条目**（66 .swift + `README.md`），**65 个逐字节相同**，2 个不同（`DSHTurnDriver.swift`、`DSHTurnDriverBridge.swift`）。"19/20"来自更早的文件数 | `pwsh -File _tools\verify-dsh-parity.ps1` → `files: ios15=67 ios26=67` |
| **3** | 工作区 `README.md:60-62` 说推 `main` 更新滚动 release tag **`latest-main`**，下载 URL 固定为 `.../releases/download/latest-main/Minis-DSH-ios15-unsigned.ipa` | **已废弃**。现在**每次构建一个 `build-<GITHUB_RUN_NUMBER>` tag**（workflow 注释里写明了废弃理由：旧滚动 release 无界增长、最新一版无法辨认）。实测最新 release 是 `build-158`，资产名 `MinisDSH-ios15-unsigned.ipa` / `MinisDSH-ios26-unsigned.ipa`（**`MinisDSH`**，不是 `Minis-DSH`） | `gh api repos/czy20010112/openminis-dshcore/releases --jq '.[0]'` / `Select-String build-ipa.yml -Pattern 'tag=build'` |
| **4** | 工作区 `README.md:12` 指向 `OpenMinis-iOS15/docs/DSH-ARCHITECTURE.md` | 文件**只存在于 15 线**，26 线**没有** `docs/DSH-ARCHITECTURE.md`（而两线的 `README.md` 本身是**同一份字节**，都指向它） | `Test-Path OpenMinis-iOS15\docs\DSH-ARCHITECTURE.md` → True；`Test-Path OpenMinis-iOS26\docs\DSH-ARCHITECTURE.md` → False |
| **5** | 旧构建机 = **Mac mini M2**，路径 `~/om-ios26`、`~/openminis-dshcore`，入口 `ssh m2`（`_tools\mac-remote-build.ps1:10,110,174`、`_tools\m2-build.ps1:25`、`_tools\extract-test-evidence.ps1:38`、`_tools\run-uitest.ps1:91`） | 现在是 **MacBook Pro Mac17,9 / M5 Pro / macOS 27.2.1 / Xcode 27.2**，入口 `ssh m5`；**这两个镜像目录在 m5 上根本不存在**。脚本尚未更新 | `ssh m5 'uname -a; sysctl -n hw.model; ls -d ~/om-ios26 ~/openminis-dshcore'` |
| **6** | `docs/UPSTREAM-DELTA.md` §4.1 表里 **mini-dsh 代码量 = "694 个 Swift 文件 / 311,454 行"**（同一句里与 dsh-swift 的 5,897 行并列成同一口径） | **311,454 是 26 线的非空行**，物理行是 **338,994**。同表把 dsh-swift 写成 5,897 行（= 非空行 2,976+484+2,437），物理行是 **6,685**。两个数各是各自口径下的正确值，但**并排放进同一列会被读成同一口径** | 本文 §3.1 两条命令 |
| **7** | `docs/UPSTREAM-DELTA.md` §4.1 表里 "**测试：有 `MinisTests`（193 文件）**"（与 dsh-swift 的 241 个测试并列） | 193 是 **26 线 `MinisTests` 的文件总数**，其中只有 **48 个是 XCTestCase**，另 **144 个**是 `Standalone/` 顶层脚本（不在测试 target 里）、其余是支持文件。用例数是 **537**。拿"193 文件"与"241 测试"并列是不同量纲 | `(Get-ChildItem OpenMinis-iOS26\src\ios\MinisTests -Recurse -File).Count` = 193；`.swift` = 193；XCTestCase = 48；`Standalone` = 144 |
| **8** | `docs/UPSTREAM-DELTA.md` §4.3 的 `DSHRemote*` 逐文件行数表（`DSHRemoteClient.swift 1177 行 / 63,049 B` 等，合计 **6,970 行**） | **那 6,970 是这 15 个文件的非空行合计**（`Measure -Line` 口径），物理行是 **7,567**。字节数也对不上当前 HEAD（`DSHRemoteClient.swift` 当前 **64,334 B**，不是 63,049 B —— 该文件是 **CRLF**，1285 物理行、1285 个 `\r\n`，说明表里的字节数取自另一份工作副本或另一口径） | `$r=Get-ChildItem ...-Filter 'DSHRemote*.swift'; ... raw vs nonblank`；`[IO.File]::ReadAllBytes()` 数 CRLF |
| **9** | `verify/PORT-NOTES.md` 的验证命令 `-destination 'platform=iOS Simulator,name=iPhone 17 Pro'` | m5 上**没有** `iPhone 17 Pro` 这个模拟器实例，只有该设备*类型*。已创建可用的是 `iPhone Duo` / `iPhone 18 Pro` / `iPhone 18 Pro Max` / `iPhone 17e` / `iPhone 17` / `iPhone Air`。照抄会失败 | `ssh m5 'xcrun simctl list devices available'`（再筛 iPhone） |
| **10** | `verify/PORT-NOTES.md` 把 `BGTaskSchedulerPermittedIdentifiers` 的 `com.openminis.app.continued.*` 隐含成两线都有 | 只有 **26 线**有；**15 线只有 `com.openminis.app.liveactivity-refresh` 一项**，代码里 `continuedProcessingPreferred` / `BGContinuedProcessingTask` **零命中**，`import BackgroundTasks` **零命中** | `Select-String ...\Info.plist -Pattern BGTaskSchedulerPermittedIdentifiers -Context 0,4`（两条线各跑） |
| **11** | 仓库内 `README.md:140` 的 Known gaps 段 | 有一处**排版事故**：`…rather than quietly deleted.- **An occasional overlap…` —— 两个 bullet 被连成一行，`- **An occasional…` 落进了上一段正文。读者会漏掉"本地偶发重叠"这整条 | `Select-String -Path OpenMinis-iOS26\README.md -Pattern 'quietly deleted'` |
| **12** | 上游 `1.15` 的 `src/ios` 与我们"齐平"这一说法容易被读成"我们含 1.15 的改动" | 我们 26 线的基线是 **`1.14`（`b4c0661`）**，不是 1.15。`git merge-base HEAD 1.15` = `3b9015e`（2026-07-25）。相对 1.15 我们 **`src/ios` 差 913 文件 / +233,962 / −150,471**。1.14→1.15 的 18 个 commit 与 751 文件改动**没有整批跟进**（只挑了 continued processing 等几段） | `git -C OpenMinis-iOS26 merge-base HEAD 1.15`；`git diff --shortstat HEAD 1.15 -- src/ios` |

### A.1 顺带核实的"不是矛盾，但容易被误读"的三条

- **`0-beta-build39..48` 这些"很新"的 tag**（最新 `0-beta-build48` = 2026-12-03）全部 peel 到
  `1a71df0`（= `upstream26/main`，2026-10-26），**`src/ios` 零改动**。它们是 Android 1.16-beta 的
  迭代，没有"iOS 1.16"这个东西。

  ```powershell
  git -C OpenMinis-iOS26 rev-parse '0-beta-build48^{commit}'      # 1a71df0
  git -C OpenMinis-iOS26 diff --name-only 1.15 upstream26/main -- src/ios | Measure-Object   # Count: 0
  ```

- **`upstream`（zhaoxiufei）不是上游，是 15 线的历史起点**：最后提交 `d3cfba6` 2026-09-06，
  唯一 tag `v1.13-ios15`，此后无更新。15 线真正的基线是 `v1.13-ios15`（`6eaa877`，2026-09-05）。

  ```powershell
  git -C OpenMinis-iOS26 log -1 --format='%h %ad %s' --date=short upstream/main   # d3cfba6 2026-09-06
  git -C OpenMinis-iOS15 merge-base --is-ancestor v1.13-ios15 HEAD; "exit=$LASTEXITCODE"   # 0
  ```

- **DSH 版本**：本机 `0.2.2-rc.5` 就是 npm `latest`，`alpha` 是 `0.2.3-alpha.4`。
  **没有可升的**（升 alpha 不保证 API 稳定，且 `engines.dsh` 校验会用上）。

  ```powershell
  npm view @deepseek-ai/dsh dist-tags --json
  # { "next": "0.2.2-rc.5", "latest": "0.2.2-rc.5", "alpha": "0.2.3-alpha.4" }
  ```

---

## 附录 B：一条能复现全部关键数字的脚本

```powershell
# 保存为 _tools\project-state-facts.ps1 —— 本文件里每个数字都能从这里重算
$root = 'D:\AI\OpenMinis-iOS-dev'
$r26  = "$root\OpenMinis-iOS26"
$r15  = "$root\OpenMinis-iOS15"

function Lines($files) { ($files | ForEach-Object { (Get-Content $_.FullName).Count } | Measure-Object -Sum).Sum }
function NonBlank($files) { ($files | ForEach-Object { (Get-Content $_.FullName | Where-Object { $_.Trim() -ne '' }).Count } | Measure-Object -Sum).Sum }

"== HEAD =="
git -C $r26 log -1 --format='main  %H %ad' --date=iso
git -C $r15 log -1 --format='ios15 %H %ad' --date=iso

"== src/ios =="
foreach ($t in @('OpenMinis-iOS26','OpenMinis-iOS15')) {
  $f = Get-ChildItem "$root\$t\src\ios" -Recurse -Filter *.swift -File
  "{0,-18} {1,4} files  raw={2,7}  nonblank={3,7}" -f $t, $f.Count, (Lines $f), (NonBlank $f)
  $d = Get-ChildItem "$root\$t\src\ios\DSH" -Filter *.swift -File
  "{0,-18} DSH {1,4} files  raw={2,7}  nonblank={3,7}" -f '', $d.Count, (Lines $d), (NonBlank $d)
}

"== 测试 =="
foreach ($t in @('OpenMinis-iOS26','OpenMinis-iOS15')) {
  $c = Get-ChildItem "$root\$t\src\ios\MinisTests" -Recurse -Filter *.swift -File |
       Where-Object { Select-String -Path $_.FullName -Pattern ': XCTestCase' -Quiet }
  "{0,-18} XCTestCase files={1}  (用例数需 xcodebuild test 才能得到)" -f $t, $c.Count
}
Get-ChildItem "$root\OpenMinis-iOS26\src\ios\MinisTests\Standalone" -File | Measure-Object | ForEach-Object { "26 线 Standalone 脚本: $($_.Count)" }

"== parity =="
pwsh -NoProfile -File "$root\_tools\verify-dsh-parity.ps1"

"== 上游 =="
git -C $r26 rev-parse '1.15^{commit}'
git -C $r26 log -1 --format='upstream26/main %h %ad' --date=short upstream26/main
git -C $r26 diff --name-only 1.15 upstream26/main -- src/ios | Measure-Object | ForEach-Object { "1.15→main 的 src/ios 改动文件: $($_.Count)" }
git -C $r26 merge-base HEAD 1.15
git -C $r26 diff --shortstat 4ef2900 b4c0661 -- src/ios/Views src/ios/Agent/MessageList src/ios/Agent/Markdown   # 1.13→1.14 呈现层 churn
git -C $r26 diff --shortstat b4c0661 6eda552 -- src/ios/Views src/ios/Agent/MessageList src/ios/Agent/Markdown   # 1.14→1.15 呈现层 churn

"== 测试集差异 =="
$n26 = Get-ChildItem "$r26\src\ios\MinisTests" -Recurse -Filter *.swift -File |
       Where-Object { Select-String -Path $_.FullName -Pattern ': XCTestCase' -Quiet } | ForEach-Object Name
$n15 = Get-ChildItem "$r15\src\ios\MinisTests" -Recurse -Filter *.swift -File |
       Where-Object { Select-String -Path $_.FullName -Pattern ': XCTestCase' -Quiet } | ForEach-Object Name
"26-only: $(($n26 | Where-Object { $n15 -notcontains $_ }).Count)  15-only: $(($n15 | Where-Object { $n26 -notcontains $_ }).Count)  common: $(($n15 | Where-Object { $n26 -contains $_ }).Count)"

"== 宿主桥的投影排除（DSH 0.2.2-rc.5） =="
$dshPkgs = 'C:\Users\CZY098\AppData\Roaming\fnm\node-versions\v24.13.0\installation\node_modules\@deepseek-ai\dsh\node_modules\@deepseek-ai'
Select-String -Path "$dshPkgs\dsh-token-meter\lib\types\usage-projection.js"   -Pattern 'summary:'   # 187: summary: false
Select-String -Path "$dshPkgs\dsh-session-stats\lib\types\projection.js"       -Pattern 'summary:'   # 166: summary: false
Select-String -Path "$dshPkgs\dsh-session-turn-outline\lib\types\projection.js" -Pattern 'summary:'  # 133: summary: false

"== 宿主桥 =="
try { "info  HTTP " + (Invoke-WebRequest 'http://127.0.0.1:18788/mobile/v1/info' -UseBasicParsing -TimeoutSec 8).StatusCode } catch { "info  ERR" }
try { Invoke-WebRequest 'http://127.0.0.1:18788/dsh/sessions' -UseBasicParsing -TimeoutSec 8 | Out-Null; "sessions 200" } catch { "sessions " + $_.Exception.Response.StatusCode.value__ }

"== 构建机 =="
ssh -o BatchMode=yes m5 'sw_vers -productVersion; sysctl -n hw.model; xcodebuild -version | head -1; ls -d ~/om-ios26 ~/openminis-dshcore 2>&1'
ssh -o BatchMode=yes m5 'xcrun simctl list devices available | grep iPhone'
```

---

## 附录 C · 本轮（2026-12-08）逐条核实记录

写文档的代理报了 12 条「与旧文档矛盾」。以下是我逐条用命令核对后的结论 —— **有 3 条报错了对象，实际不在它指的文件里**。

| # | 它报的 | 核实结果 |
|---|---|---|
| 1 | 工作区 `README.md:19,29` 把两线分支写反 | **不成立（对象错）**：两个 tree 的 `README.md` 都是对的（`OpenMinis-iOS26`=`main`、`OpenMinis-iOS15`=`ios15`）。写错的是**根目录** `README.md`（2026-10-16，`:19` 写「分支 ios26」、`:29` 写「iOS 15 线（main））」）。**已重写根目录 README** |
| 2 | `README.md:33,42` 说「20 个文件字节一致」 | **不成立（对象错）**：tree 的 README 没有这段文字。根目录 README `:33` 才有「20 个文件字节一致」。实测 `src/ios/DSH` = **67 个条目，65 个逐字节相同**，只有两个 driver 不同。**已修正** |
| 3 | `README.md:60-62` 的滚动 `latest-main` 已废弃 | **不成立（对象错）**：tree 的 README 早已写「每次构建一个 release，tag 就是 build 号」。根目录 README `:60-62` 才是旧说法。**已修** |
| 4 | 构建机不是 Mac mini M2 | **成立**。m5 上 `~/om-ios26`、`~/openminis-dshcore` 均不存在；另发现 **`deps/frameworks/`、`deps/libs/`、`deps/lame-build/`、`deps/resources/` 全在 `.gitignore` 里**，新机器必须先跑 6 步依赖构建。已写进 `docs/DEVELOPMENT-GUIDE.md` §2.3 |
| 5 | `UPSTREAM-DELTA` §4.1 混了口径 | **成立**。已改成双口径并列，并修正文首的口径说明（26 线物理行 338,994 / 非空行 311,454，差 8.1%） |
| 6 | m5 上没有 `iPhone 17 Pro` 模拟器实例 | **成立**。实测可用实例是 iPhone 17 / 17e / 18 Pro / 18 Pro Max / iPhone Duo。`verify/PORT-NOTES.md` 的 `-destination` 已改为 `iPhone 17` 并加注 |
| 7 | `PORT-NOTES` 隐含 `com.openminis.app.continued.*` 两线都有 | **成立（表述歧义）**。实测 26 线 1 处、15 线 0 处。表格已改为「**iOS 26 line only**」 |
| 8 | 最新 release 是 `build-158` | **成立**。本地 tag 最新为 `build-158` |

**没被它发现、我自己查出来的坑**：

- **`docs/`、`verify/`、`_tools/` 全部不在任何 git 仓库里**。工作区根目录不是仓库，两个 worktree 各有自己的 `docs/`。`_tools/` 是 **378 个文件**（含 26 项门禁），没有任何机制会发现它丢失；CI 用的是自己的 `.github/scripts/`，所以丢了也不报警。本轮已把 7 篇新文档复制进 `OpenMinis-iOS26/docs/` 受版本控制，其余仍在版本控制之外 —— 处置选项见 `docs/DEVELOPMENT-GUIDE.md` §6.11。
- 构建机的**隐形前置条件**：见上表第 4 条。

**核验命令**（可复现）：
```powershell
git -C OpenMinis-iOS26 worktree list                      # 分支映射
(Get-ChildItem OpenMinis-iOS26\src\ios\DSH).Count          # 67 个条目
pwsh -File _tools\verify-dsh-parity.ps1                    # 65 同 / 2 异 / PASS
ssh m5 'xcrun simctl list devices available'               # 无 iPhone 17 Pro 实例
(Select-String OpenMinis-iOS15\src\ios\Info.plist -Pattern 'app\.continued').Count   # 0
(Select-String OpenMinis-iOS26\src\ios\Info.plist -Pattern 'app\.continued').Count   # 1
```