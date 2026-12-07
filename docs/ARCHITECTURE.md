# ARCHITECTURE — 两个项目是怎么拼在一起的

> 最后更新：2026-12-08
> 依据：`OpenMinis-iOS26@33639ca`（`main`）、`OpenMinis-iOS15@cd2519b`（`ios15`）、`D:\AI\dsh-swift@2c84910`（只读参考）
> 文中所有 `文件:行` 都指 26 线（`OpenMinis-iOS26/src/ios/…`）；两条线的 `src/ios/DSH/**` 除两个 driver 文件外逐字节一致，所以 DSH 部分的结论对 15 线同样成立。

---

## §1 全景图

```
┌─────────────────────────────────────────────────────────────────────┐
│ 外壳（ContentView / 侧栏 / 设置）                                    │
│   src/ios/Views/ContentView.swift                                    │
└───────────────┬─────────────────────────────────┬───────────────────┘
                │ id 不以 "dsh:" 开头            │ id 以 "dsh:" 开头
                ▼                                 ▼
   ┌────────────────────────────┐    ┌──────────────────────────────────┐
   │ 本机路径                    │    │ 远程路径                          │
   │ AIChatView                  │    │ DSHRemoteChatView                │
   │ AIChatViewModel             │    │ DSHRemoteStore.shared            │
   │ ChatStore（持久化）          │    │ DSHRemoteClient（HTTP/SSE）       │
   │        │                    │    │ DSHRemoteTranscriptWriter         │
   │        ▼                    │    │        │                          │
   │ DSHTurnDriver（agent 循环）  │    │        ▼                          │
   │  ├ DSHSystemPrompt          │    │   （不跑模型、不跑工具）           │
   │  ├ DSHToolRegistry/Scheduler│    │   只把宿主发来的事件投影成对话      │
   │  ├ DSHToolGate（循环护栏）   │    │                                  │
   │  ├ DSHSession（append-only） │    │                                  │
   │  ├ DSHCompaction            │    │                                  │
   │  └ DSHSpill / DSHWebSearch  │    │                                  │
   │        │                    │    │                                  │
   │        ▼                    │    │                                  │
   │  Provider（Anthropic/OpenAI │    │                                  │
   │  /Gemini/…/LLMProvider）    │    │                                  │
   └────────────┬───────────────┘    └──────────────┬───────────────────┘
                │                                   │
                ▼                                   │
        模型 API（网络）                            │ HTTPS / SSE
                                                    ▼
                                    PC：DS Bot mobile bridge
                                    D:\AI\DSH\…\src\mobile\server.js
                                                    │
                                                    ▼
                                    PC 上的 DSH 内核（Node，0.2.2-rc.5）
```

**关键点：两条路径的终点都是「一串 `ChatMessage`」**，所以消息列表、cell、Markdown 渲染这些 UI 代码只写一遍。

---

## §2 OpenMinis 原生架构（被复用的那半）

### 2.1 一次 turn 怎么驱动（本机路径）
`AIChatViewModel` 是一个被拆成二十来个 extension 的大类，按职责分文件：`+ProviderFactory`（建 provider）、`+SSEStream`（流式收字）、`+ConcurrentTools`、`+ToolDefinitions`/`+ToolPreflight`、`+Compaction`、`+MentionMenu`、`+Persistence`、`+TitleGeneration`、`+Fallback`、`+RequestBudget`、`+BackgroundTask` 等（目录 `src/ios/Agent/Chat/`）。

DSH 移植进来之后，**agent 循环本身**被 `DSHTurnDriver` 接管（见 `src/ios/DSH/README.md` 的对照表）：

| 层 | 谁负责 | 机制 |
|---|---|---|
| system prompt | `dshSystemPrompt` | 有序 section 拼装 |
| 工具 schema | `dshAgentTools()` | DSH 注册表 + 类型化 JSON Schema |
| 工具调度 | `DSHToolScheduler` | 声明的并发度、按模型顺序提交 |
| 循环护栏 | `DSHToolGate` | 派发前运行 |
| 会话身份 | `DSHSession` | append-only 日志、带品牌前缀的 seq、派生 surface |
| 压缩 | `DSHCompaction` | DSH 选择规则 + 影子替换 |
| turn 驱动 | `DSHTurnDriver` | **完整替换的循环** |

**没有移植的**（OpenMinis 保留）：流式呈现、持久化、图片预算、TTS、UI。它们与 UIKit 和 `ChatStore` 深度耦合，DSH 侧没有对应物可替换。

**已知缺口**：`group fallback`（主模型被限流就静默换下一个成员）**没保住**。legacy 循环在自己内部捕获可回退错误、换成员、重建 prompt、插一行「已切换到 X」；而 driver 只跟构造它的那一个 provider 说话，所以主模型挂了这个 turn 就失败。`src/ios/DSH/README.md` 里明确记了这条（是一次审计抓出来后才改的文案）。

### 2.2 消息模型与渲染
- 消息：`ChatMessage`（`src/ios/Agent/Chat/ChatModels.swift`）与 `RawMessage`；
- 会话：`ChatSession`（侧栏行模型），带 `source`、`folderId`、`remoteDeviceId` 等字段；
- 持久化：`ChatStore`（`ChatStore.swift` + `ChatStoreSyncHydrators.swift`）；
- 列表：`CollectionViewMessageListV3.swift`（`UICollectionView` + diffable snapshot）配 `MessageListLayout.swift`（自定义 `UICollectionViewLayout`）与 `MessageListInfrastructure.swift`（`SelfSizingCell` 自测高）。
  高度来源链：`cache → precalc → estimate → estimatedItemHeight(200)`；`invalidateHeight(at:droppingSeed:)` 必须同时丢掉 seed 估计值，否则「清缓存但留旧估值」会让真实高度和预留高度不一致 → **重叠**（`verify/UI-OVERLAP-DIAGNOSIS.md`）。
- Markdown：`SelectableMarkdownView.swift`（近万行）+ `MarkdownRenderView`、`MarkdownPrepRegex`、`MarkdownStripper`。

### 2.3 Provider 层
`src/ios/Providers/`：`LLMProvider`/`LLMProviderFactory` 是抽象，具体实现有 `AnthropicProvider`/`OpenAIProvider`/`GeminiProvider`/`OpenRouterModelsAPI`/`xAIModelsAPI`/`KimiOAuthManager`/`CopilotOAuthManager` 等，OAuth 刷新有专门的 `OAuthRefreshCoordinator`/`OAuthRefreshSingleFlight`。
`AgentProvider.swift` 定义了 `AgentMessage`/`AgentContentPart`/`AgentToolDefinition` —— **这三个类型是 DSH 内核与 OpenMinis 之间的数据契约**，也是测试 target 曾因为把它们编进 bundle 而出现「两份同名类型」的根源（见 §7）。

---

## §3 DSH 内核移植层（`src/ios/DSH/**`）

规模：**66 个 `.swift` / 33,140 行** + 一个 `README.md`（18.5 KB）。按子系统分组（不逐个罗列）：

### 3.1 会话与 turn 驱动（最重的一块）
| 文件 | 大小 | 职责 |
|---|---|---|
| `DSHTurnDriver.swift` | 150 KB | DSH agent 循环的移植体，逐行对标 `packages/core/agent-loop/src/agent.ts` |
| `DSHTurnDriverRun.swift` | 73 KB | 单次 run 的执行细节 |
| `DSHTurnDriverAdapter.swift` | 43 KB | 把 OpenMinis 的 provider/消息适配成 DSH 循环的输入 |
| `DSHTurnDriverBridge.swift` | 8.7 KB | 桥接层（**两线允许不同的两个文件之一**） |
| `DSHSession.swift` | 22 KB | append-only 会话日志、seq、surface 派生 |
| `DSHHostSession.swift` | 51 KB | 会话宿主（生命周期、恢复） |
| `DSHTypes.swift` | 8 KB | 内核基础类型 |

### 3.2 工具系统
`DSHToolRegistry`（11 KB，注册表）、`DSHToolScheduler`（18 KB，并发调度）、`DSHToolGate`（7.7 KB，循环护栏）、`DSHToolDispatchBridge`（3.2 KB）、`DSHToolHandlerImpl`（3.8 KB）、`DSHToolHandlers`（2.1 KB）、`DSHToolResultPruner`（19 KB，结果裁剪）、`DSHToolSchemaBridge`（1.9 KB）、`DSHToolBlockKind`（2.7 KB，工具块分类）、`DSHJSONSchema`（3.4 KB）、`DSHLenientJSON`（6.4 KB）。

### 3.3 压缩与上下文
`DSHCompaction`（57 KB）、`DSHCompactBoundary`（35 KB）、`DSHCommandCompact`（25 KB）、`DSHContextPanel`（84 KB，上下文面板）、`DSHContextUsage`（14 KB）、`DSHPrefixStability`（14 KB，前缀缓存稳定性）。

### 3.4 提示词与技能
`DSHSystemPrompt`（19 KB）、`DSHPromptAdapter`（11 KB）、`DSHMinisPrompt`（9.3 KB）、`DSHMinisTools`（3.8 KB）、`DSHBundledSkills`（**100 KB**，内置技能包）。

### 3.5 远程（14 个文件）
见 §4.2。代表：`DSHRemoteClient`（64 KB）、`DSHRemoteStore`（63 KB）、`DSHRemoteChatView`（50 KB）、`DSHRemoteTranscriptWriter`（46 KB）、`DSHRemoteComposer`（34 KB）、`DSHRemoteTypes`（23 KB）。

### 3.6 其它
`DSHSpill*`（47+15+10+8 KB，大结果落盘）、`DSHWebSearch`（58 KB）、`DSHPlanMode`（51 KB）/`DSHPlanApproval`（14 KB）、`DSHGoal*`（24+14+7 KB）、`DSHTodo*`（12+10 KB）、`DSHContextUsage`、字体子系统 `AppFont*`（5 个文件约 92 KB）、`StreamTextPresenter`（11.5 KB，流式文本呈现）。

---

## §4 两条执行路径怎么在同一个 UI 汇合

### 4.1 分叉点：**一个字符串前缀**

```swift
// src/ios/DSH/DSHRemoteSidebar.swift
static let prefix = "dsh:"
static func isRemote(_ sessionId: String) -> Bool { sessionId.hasPrefix(prefix) }
```

```swift
// src/ios/Views/ContentView.swift:2523-2530
if DSHRemoteSidebar.isRemote(id) {
    DSHRemoteChatView(conversationId: DSHRemoteSidebar.conversationId(from: id))
        .id(id)
} else if id.hasPrefix("remote:") {
    …
} else {
    // 本机：AIChatView(sessionId:…)
}
```

**这就是分叉点**：远程会话在侧栏里是普通的 `ChatSession`，只是 `id` 带了 `dsh:` 前缀、`source` 是 `dsh-remote`、`modelId` 是占位的 `dsh-remote`。侧栏的分组、拖拽、角标、搜索**全部不用改**（`DSHRemoteSidebar.swift` 的文档注释写明了这个设计意图）。

`remote:` 前缀是**另一件事**（OpenMinis 自己的「远程设备聊天」功能），不要和 `dsh:` 混淆。

### 4.2 远程路径的内部结构
```
DSHRemoteStore（@Published 的状态源）
  ├ rows: [DSHHostSessionRow]        ← 侧栏行
  ├ mode: DSHRemoteMode {.minis,.dsh} ← 侧栏数据源开关
  ├ streamCursors / recordMirrorCursor ← 游标（只有 alignCursors 能写，见 REMOTE-STREAMING §5.3）
  └ openStream(sessionId:onFrame:)   ← 每个打开的会话一条 SSE
         ↓ 帧
DSHRemoteTranscriptWriter
  ├ apply(_ frame:) / applySnapshot / apply(event:) / applyDelta
  ├ renderAll() → [ChatMessage]
  └ makeChat(_ row:) → ChatMessage   ← ★ 转成与本地路径完全相同的消息类型
         ↓
DSHRemoteChatView（@ObservedObject store）
```

**为什么远程能复用同一个消息列表**：`DSHRemoteTranscriptWriter.makeChat(_:)`（`DSHRemoteTranscriptWriter.swift:551`）把宿主来的 `DSHTranscriptRow` 转成 `ChatMessage`；`renderAll()`（`:494`）与 `syncMessageOrder()`（`:515`）维护一份有序数组。下游的 cell 配置、Markdown 渲染、思考块收起、工具卡展开，全都只看 `ChatMessage`，不知道它是本地生成的还是远程来的。

### 4.3 `DSHTurnDriverBridge` / `DSHTurnDriverAdapter` 到底是什么
- **`DSHTurnDriverAdapter.swift`（43 KB）**：把 OpenMinis 的输入（消息数组、provider 实例、工具定义、预算）翻译成 driver 需要的形式，并把 driver 的输出再翻回去。它是**执行侧**的适配。
- **`DSHTurnDriverBridge.swift`（8.7 KB）**：更薄的一层，把 driver 接到 view model 的生命周期与回调上。它是**接线**。
- **两者都不是远程/本地的转接**。远程路径完全不经过 driver（它不跑循环）。如果你要找「本地 vs 远程」的转接，那就是 §4.1 的前缀判断 + `DSHRemoteTranscriptWriter`。

### 4.4 为什么两线的 `DSH/**` 必须逐字节一致（除两个 driver 文件）
1. 它是**移植层**，不是产品代码：它的正确性判据是「与 DSH 上游 TypeScript 逐行对标」。两条线各自演化会立刻失去这个判据；
2. `DSHTurnDriver.swift` 与 `DSHTurnDriverBridge.swift` 是仅有的两个与**线特有的 UIKit/生命周期**耦合的文件（26 线的 iOS 26 API、15 线的兼容 shim），所以它们被显式豁免；
3. 校验：`_tools/verify-dsh-parity.ps1`。改 DSH 目录必须**两棵树同批改**，否则闸红。

---

## §5 数据模型对照

| 概念 | OpenMinis 原生 | DSH 内核 | 远程帧 | 备注 |
|---|---|---|---|---|
| 一条会话 | `ChatSession` | `DSHSession` | `DSHRemoteConversation` / `DSHHostSession` | 远程会话用 `dsh:` 前缀伪装成 `ChatSession` |
| 一条消息 | `ChatMessage` / `RawMessage` | `AgentMessage`（`Providers/AgentProvider.swift`） | `DSHRemoteMessage` / `DSHHistoryRecord` | 三者最终都收敛到 `ChatMessage` |
| 消息内容分段 | `ContentPart`（文本/图片/工具结果） | `AgentContentPart` | `DSHHistoryEvent` | **同名两份类型的风险点，见 §7** |
| 工具定义 | `ToolDefinition` | `AgentToolDefinition` | `DSHRemoteToolNameMap` 做名字映射 | 远程不传 schema，只传名字 |
| 工具调用 | `ToolCall` 行 | `DSHToolRegistry` + `DSHToolScheduler` | `event(seq:event:)` 里的历史事件 | 远程的工具块靠事件流还原 |
| 思考块 | 独立行（默认收起） | `DSHStreamChannel.reasoning` | `delta(channel: .reasoning)` | 同一条通道，只靠 channel 区分 |
| 正文 | 流式文本 | `DSHStreamChannel.text` | `delta(channel: .text)` | `StreamTextPresenter` 负责刷帧 |
| 上下文用量 | 侧栏进度条 | `DSHContextUsage` | `DSHRemoteSessionSummary` 的 `Context`/`TokenUsage`/`Composition` | **目前因上游摘除 projection 而为空，见 `docs/UPSTREAM-DELTA.md`** |
| 游标 | — | seq | `snapshot.cursor` / `event.seq` | 只有 `alignCursors` 能写 |
| 压缩标记 | `DSHCommandCompact` 行 | `DSHCompactBoundary` | `DSHRemoteSessionSummary.lastCompaction` | |

---

## §6 线 B（`dsh-swift`）的架构与对照

线 B 是**从零写的**，不继承 OpenMinis。三层 + 一个 App：

| 层 | 文件数/行数 | 职责 | 线 A 的对应物 |
|---|---|---|---|
| `DshProtocol` | 与另两层合计 18 文件 3,324 行 | 线协议常量、`/connect` 配对、SHA-256 + base64url、`$events` 待决交互状态机（27 测试） | `DSHRemoteClient` + `DSHRemoteTypes` 的一部分 |
| `DshSession` | 同上 | 会话窗口：seq 排序、surface/transcript 分离、压缩流展开、三代格式解码（50 测试） | `DSHSession` + `DSHCompactBoundary` |
| `DshPresenter` | 同上 | 事件 → `ChatNode` 装配（164 测试） | `DSHRemoteTranscriptWriter` |
| `App/` | 4 文件 532 行 | SwiftUI 渲染 + 外壳 | `DSHRemoteChatView` + `ContentView` 的远程部分 |

**现状差异**：线 B 的三层是纯 Swift、无 UIKit、能在 Windows 上 `swift test`（241 测试全绿）；但它**没有接** `/connect` 传输层、mux、`session.follow`、`$events` 回包，所以**连不上真 host**。线 A 的远程实现是**唯一能跑通真 host 的样本**。

**若要并线，能整包拿走的**：`DshProtocol` 的全部（它是协议的干净镜像）。
**必须改写的**：`DshPresenter` 的输出目标是 `ChatNode`（线 B 自己的节点模型），要接到线 A 得改成产出 `ChatMessage`；`DshSession` 与线 A 的 `DSHSession` 语义重叠，合并要逐函数对齐。
**硬约束**：线 A 的 `src/ios/DSH/**` 有逐字节一致规矩，往里搬东西必须**两棵树同批改**；而 `DshPresenter` 若作为新文件落在 `DSH/` 下就会受这条规矩约束。

---

## §7 关键不变量（改了就坏）

| # | 不变量 | 证据 | 破坏了会怎样 |
|---|---|---|---|
| 1 | 两线 `src/ios/DSH/**` 逐字节一致，例外仅 `DSHTurnDriver.swift`、`DSHTurnDriverBridge.swift` | `_tools/verify-dsh-parity.ps1` | 移植层失去「与上游逐行对标」这个唯一正确性判据 |
| 2 | 远程游标只由 `alignCursors(sessionId:cursor:reset:)` 写入，两字典同步 | `DSHRemoteStore.swift:1113-1119`，`:1091` 的注释 | 重连后重放重复内容，或从错误位置读 |
| 3 | 高度缓存必须连同 seed 一起失效 | `MessageListLayout.invalidateHeight(at:droppingSeed:)`；`verify/UI-OVERLAP-DIAGNOSIS.md` | 真实高度与预留高度不一致 → **气泡重叠** |
| 4 | `MinisTests` 是同步文件夹：`Standalone/` 下 144 个顶层脚本必须在 `membershipExceptions` 里，真 XCTest **不得**在名单里 | `docs/DEVELOPMENT-GUIDE.md` §常见故障；`_tools/ios26-background-port-selftest.cjs` 之外的另一条闸 | 测试 target 编不过（已发生过一个月） |
| 5 | app 源文件不得同时编进测试 bundle | `Providers/AgentProvider.swift` 的 `AgentMessage`/`AgentContentPart` | 出现 `MinisTests.LLMModel` 与 `Minis.LLMModel` 两份类型，`@testable import` 的文件拿到错的那个 |
| 6 | iOS 26 的 `BGContinuedProcessingTask` 不得出现在 15 线 | `_tools/ios26-background-port-selftest.cjs` | 15 线编译期无此符号 |
| 7 | 远程会话 id 必须带 `dsh:` 前缀 | `DSHRemoteSidebar.prefix` | 远程 id 污染本地 id 空间、进入 `AIChatViewModel.activeSessionId` |
| 8 | 客户端日志不得含 host / URL / sessionId / error payload | `_tools/scrub-host-logging.ps1`、`_tools/scrub-error-logging.ps1` | 隐私泄露（真机发生过 4 次） |
| 9 | 宿主桥没有 git，改完必须重启 DSH | `D:\AI\DSH\03-dev-infra\ds-bot-mobile\ds-bot\src\mobile\` 无 `.git` | 改了没生效，误判「代码没写对」 |

---

## §8 一句话总结

**mini-dsh = OpenMinis 的壳 + 一份被绑死到上游 DSH 的 Swift 移植内核 + 一条「把 PC 上的 DSH 投影成 ChatMessage」的远程通道。**
前两者决定它「能本机跑」，第三者是它「能不用重写就跟上 DSH 上游」的那一半 —— 这也是 `docs/LINUX-ON-DEVICE-STUDY.md` 最后推荐的路线。

**改动本文件所描述的任何结构之后，请回来更新对应的小节。**
