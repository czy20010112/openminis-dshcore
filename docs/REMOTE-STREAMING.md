# DSH 远程流式协议：手机 ↔ 本机桥 ↔ 宿主

最后更新：2026-12-08 · 客户端 OpenMinis-iOS26@33639ca · 宿主桥无 git（2026-10-28 最后修改）

> 本文只描述**当前代码**（`ds-bot/src/mobile/*.js` + `OpenMinis-iOS26/src/ios/DSH/DSHRemote*.swift`）。
> 每个断言都带 `file:line`；没核到的明确标「未核实」。
> 所有主机名/URL/会话 id 一律不写进日志（见 §7.2）。

---

## §1 一页看懂

```
 iPhone (OpenMinis-iOS26)                  本机桥 ds-bot (Node)                 DSH 宿主进程
 ─────────────────────────                 ─────────────────────                ─────────────
 [1] 输入框 send()
     writer.appendOptimisticUser()  ─────► POST /mobile/v1/dsh/submissions
     （乐观气泡立刻上屏）              body {sessionId,text,requestId,       sessionController.submit()
                                        clientTimeZone}                 ───►  开一个 turn
                                    ◄──── 200 {accepted:true,requestId...}      │
                                                                                │ 产生事件流
 [2] openStream(sessionId)          ─────► GET /mobile/v1/dsh/events            │ (durable log +
     after=<上次 seq>                       ?sessionId=&after=&maxMessages=      │  assistant-stream)
                                    ◄──── 200 text/event-stream                  │
                                          data: {"type":"snapshot",...}  ◄───────┤ 首帧永远是 snapshot
                                          data: {"type":"delta",...}     ◄───────┤ 逐 token
                                          data: {"type":"event",seq,event}◄──────┤ 落盘的 durable 事件
                                          data: {"type":"delta-end",...} ◄───────┤
                                          data: {"type":"heartbeat",cursor}      │ 空闲每 15 s
 [3] receive(frame) → writer.apply(frame)
     └─ reasoning / text / toolUse / toolResult / user 五种 part
        → vm.messages 重排 → SwiftUI 列表刷新
```

一句话：**上行只有一条 POST，下行只有一条 SSE**；`delta` 是「正在长出来的字」，`event` 是「已经落盘的真相」，
两者在客户端由同一个 writer 合并成同一批 block（`DSHRemoteTranscriptWriter.swift:122-145`）。

---

## §2 端点清单

前缀常量：`PREFIX = '/mobile/v1'`（`server.js:12`）。下表「鉴权」列的 **Bearer** = `Authorization: Bearer <accessToken>`，
缺失或非法一律 `401 UNAUTHORIZED`（`server.js:161-165`）。

### 2.1 公开（无需 token）

| 方法 | 路径 | 作用 | 鉴权 | 返回 |
|---|---|---|---|---|
| GET | `/mobile/v1/info` | 探活 + 协议版本 + 能力表 | 无（限流 120/窗口） | `{protocolVersion, serverId, name, capabilities}`（`server.js:397-399`） |
| POST | `/mobile/v1/pairings` | 用 12 位配对码认领 | 无（10/窗口） | `{claimToken, requestId, status:"pending"}`（`auth.js:109-120`；码 TTL 120 s，`auth.js:105`） |
| POST | `/mobile/v1/pairings/complete` | 用 claimToken 换会话 | 无 | 待批 → `{status:"pending"}`；拒 → 403 `PAIRING_DENIED`；准 → `{accessToken, refreshToken, deviceId, serverId, expiresAt}`（`auth.js:132-149`、`76-82`） |
| POST | `/mobile/v1/auth/refresh` | 换新 accessToken | **token 在请求体** | 见 §3.4 |
| POST | `/mobile/v1/notifications/background` | 后台通知轮询 | Bearer（43 字符格式硬校验） | `server.js:420-426` |
| WS | `/mobile/v1/events` | 旧 Bot 会话 WebSocket（非 DSH） | 首帧 auth | `{type:"ready",...}`（`server.js:620-679`） |

> `/info` 实测 200：
> `{"protocolVersion":1,"serverId":"5b7c8f40-…","name":"DS Bot","capabilities":{"images":true,"files":true,"transcription":false,"maxImageBytes":10485760,"maxFileBytes":20971520,"maxAudioBytes":10485760,"maxAudioSeconds":60,"audioStreaming":false,"approvals":true,"actions":[…],"attachmentDownloads":["image","file"],"historyResume":"snapshot-merge"}}`
> （2026-12-08 本机 curl，`http://127.0.0.1:18788/mobile/v1/info`）

### 2.2 DSH 会话（Bearer 必需）

| 方法 | 路径 | 作用 | 返回 / 失败码 |
|---|---|---|---|
| GET | `/mobile/v1/dsh/sessions` | 宿主会话列表（侧栏） | `server.js:439-442`；桥未挂载 → `409 DSH_UNAVAILABLE` |
| GET | `/mobile/v1/dsh/messages` | 历史分页，query `sessionId`、`beforeSeq`、`limit` | `server.js:443-450` |
| GET | `/mobile/v1/dsh/models` | 可切换模型，query `sessionId` | `server.js:451-457` |
| POST | `/mobile/v1/dsh/model` | 切模型 | `server.js:458-464`；限流 60 |
| GET | `/mobile/v1/dsh/summary` | 上下文/目标/待办/token 用量，query `sessionId` | `server.js:465-471` |
| POST | `/mobile/v1/dsh/submissions` | **发一条消息**，body `{sessionId,text,requestId,clientTimeZone}` | `server.js:472-482` |
| POST | `/mobile/v1/dsh/cancel` | 停止当前轮次，body `{sessionId}` | `server.js:483-488` |
| GET | `/mobile/v1/dsh/team/members` | 队友名单 | `server.js:489-493` |
| POST | `/mobile/v1/dsh/team/spawn` | 建队友 | `server.js:494-504`，**201**；限流 30 |
| POST | `/mobile/v1/dsh/team/message` | 给队友发消息 | `server.js:505-511`；限流 240 |
| POST | `/mobile/v1/dsh/team/interrupt` | 打断队友 | `server.js:512-518`；限流 60 |
| GET | `/mobile/v1/dsh/events` | **SSE 主通道**，query `sessionId`(必填)、`after`、`maxMessages` | `server.js:519-526` → §4 |

### 2.3 旧 Bot 会话 / 附属资源（Bearer 必需，与 DSH 无关但同机同 token）

| 方法 | 路径 | 作用 | 位置 |
|---|---|---|---|
| GET | `/mobile/v1/state` | Bot 状态 | `server.js:436` |
| GET | `/mobile/v1/conversations` | Bot 会话列表 | `server.js:437` |
| GET | `/mobile/v1/conversations/{id}/messages` | 历史，`cursor`、`limit`(1-100，默认 50) | `server.js:527-530` |
| GET | `/mobile/v1/conversations/{id}/target` | 会话元信息 | `server.js:531` |
| POST | `/mobile/v1/conversations/{id}/cancel` | 取消 | `server.js:532` |
| POST | `/mobile/v1/submissions` | Bot 发消息（幂等，`requestId` 去重） | `server.js:533-537` |
| GET | `/mobile/v1/submissions/{requestId}` | 回执/补偿查询，404 `SUBMISSION_NOT_FOUND` | `server.js:538-541` |
| POST | `/mobile/v1/actions` | 通用动作分发（白名单 `ACTIONS`），非白名单 403 `ACTION_NOT_ALLOWED` | `server.js:542-556`、`14-15` |
| POST | `/mobile/v1/uploads` | 上传附件，query `conversationId/sessionId/name/mediaType` | `server.js:557-568` |
| POST | `/mobile/v1/transcriptions` | 语音转写 | `server.js:569-575` |
| GET | `/mobile/v1/attachments/{id}` | 取附件字节（`conversationId/sessionId/seq`） | `server.js:576-588` |
| GET | `/mobile/v1/devices` | 已配对设备 | `server.js:589` |
| DELETE | `/mobile/v1/devices/{id}` | **吊销** | `server.js:590` → `auth.js:155-174` |
| POST | `/mobile/v1/read-markers` | 已读位置 | `server.js:591-600` |

未命中任何分支 → `404 NOT_FOUND`（`server.js:601`）。

### 2.4 全局错误码

| 码 | HTTP | 触发 |
|---|---|---|
| `UNAUTHORIZED` | 401 | 无/坏 Bearer（`server.js:163`、`auth.js:52`）；吊销后 refresh（`auth.js:152`） |
| `TOKEN_IN_URL` | 400 | query 里带 `token`/`accessToken`（`server.js:382`） |
| `HTTPS_REQUIRED` | 403 | 明文链路上提交凭据/改设置（`server.js:549,552,553`） |
| `ACTION_NOT_ALLOWED` | 403 | 动作不在白名单（`server.js:545`） |
| `DSH_UNAVAILABLE` | 409 | 宿主没挂 DSH 桥（`server.js:440` 等 11 处） |
| `TOO_MANY_STREAMS` | 429 | 单设备单会话已有 2 条流（`server.js:253,278`） |
| `INVALID_SEQUENCE` / `INVALID_REQUEST` / `INVALID_LIMIT` | 400 | 参数校验（`server.js:529,580-582`；`dsh.js:115-129`） |
| `SESSION_NOT_FOUND` / `AGENT_BUSY` / `MODEL_UNAVAILABLE` / `SESSION_WRITER_HELD` / `SUBAGENT_UNAUTHORIZED` / `HOST_ERROR` | 404/409/409/409/403/502 | 宿主 `RemoteError.code` 映射表（`dsh.js:47-61`） |

---

## §3 鉴权与吊销

### 3.1 配对（一次性）

1. PC 侧生成 12 位码，TTL **120 s**，只存 `sha256`（`auth.js:104-107`）。
2. 手机 `POST /pairings {code, deviceName}` → `claimToken` + `requestId`，claim TTL **300 s**（`auth.js:105,118`）。
   过期码 → 400 `INVALID_PAIRING_CODE`；设备名 >100 → 400 `INVALID_DEVICE_NAME`；挂起 >20 → 429 `PAIRING_LIMIT`（`auth.js:112-114`）。
3. 用户必须在**电脑上**批准这个 `requestId`（`decidePairing`，`auth.js:125-131`）。手机侧无法自批。
4. `POST /pairings/complete` 拿到会话；吊销设备数 ≥100 → 409 `DEVICE_LIMIT`（`auth.js:140`）。

### 3.2 token 形状

`issueSession`（`auth.js:76-82`）：

- accessToken：**15 分钟**（`now + 15*60_000`），只存哈希；
- refreshToken：**30 天**（`now + 30*86400_000`），只存哈希；
- **refresh 会轮换**（`refresh()` 重新 `issueSession`），所以两个并发 refresh 会互相作废 —— 客户端因此做了「单飞」合并（`DSHRemoteClient.swift:230-236,271-295`）。

### 3.3 401 vs 403 分治

- **401** = 你是谁说不清 → 客户端先尝试 `refresh`，再重放一次原请求；重放仍 401 → 升格为 `pair_again`（`DSHRemoteClient.swift:395-428`）。
- **403** = 身份没问题但这件事不许做（`HTTPS_REQUIRED`、`ACTION_NOT_ALLOWED`、`SUBAGENT_UNAUTHORIZED`）→ **不重试**。
- 客户端把两者都归入 `needsRepair`（`DSHRemoteTypes.swift:133-135`：`status == 401 || status == 403 || code ∈ {unauthorized, invalid_session, server_changed}`），但 `isRetryable` 里 `needsRepair` 直接返回 `false`（`:144-145`）。
  这条是**踩过坑才有的**：`needsRepair` 曾经蕴含「可重试」，导致吊销后每 ~5 s 重连一次、永久循环（同文件注释）。

### 3.4 吊销后那一条 `/auth/refresh`

`DELETE /devices/{id}` → `revoke()`（`auth.js:155-174`）：

1. 打 `revokedAt`；
2. 把旧 `accessHash` 抄进 **`revokedAccessHash`**、旧 `refreshHash` 抄进 **`revokedRefreshHash`**；
3. 删掉活的 `accessHash`/`refreshHash`。

为什么要留这两个哈希：`verifyAccess` 要求 `!revokedAt`（`auth.js:51`），`refresh` 要求 `!revokedAt`（`auth.js:151`），
所以被吊销的设备**永远无法被验证**。而 `identify()`（`auth.js:68-75`）故意**忽略** `revokedAt` 与过期时间、并查这四个哈希，
只回公共身份（id/name/revokedAt），**不授予任何权限**。没有它，日志里只能是 `device=?`，也就无法回答「是这台设备又来了吗」。

`/auth/refresh` 的 token 在**请求体**里，不在 header。所以 `armRequestLog` 先看 Bearer（`server.js:122-137`），
再让路由覆盖：`/auth/refresh` 分支在决策**之前**调 `identify(body.refreshToken)` 并写 `response.bridgeDevice` /
`response.bridgeRevoked`（`server.js:406-419`），日志因此能写出 `device=<8位>` 与 `revoked=1`。
`identify` 抛错被吞掉——归因是诊断，永远不该让请求失败（`server.js:136,418`）。

### 3.5 三段判据（吊销演练的正确期望）

窗口 `[t0, t0+300s)`，吊销发生在 `t0+~8s`：

| 段 | 期望 | 缺失/违规的含义 |
|---|---|---|
| **A** 活动 | 吊销前 30 s 内该设备 ≥1 条 `/dsh/**` 或 `/auth/**` | 缺 → 设备可能根本没连着，**INCONCLUSIVE** |
| **B** 察觉 | 吊销后 ≤5 s 出现 **1 条** `/auth/refresh`，且 `status=401 code=UNAUTHORIZED` | 缺 → 它没发现被吊销，**INCONCLUSIVE**（不是 PASS） |
| **C** 安静 | 从发现时刻到窗口末尾 **0 条**（`/auth/**` 与 `/dsh/**` 都算） | 违规 → **FAIL** |

**「窗口内 0 请求」是错的期望**：那既可能意味着「客户端停住了」，也可能意味着「客户端从没发现自己被吊销」——后者是更坏的情况。
本轮日志实证（`C:\Users\CZY098\.dsh\bot\mobile\mobile-req.log`，2026-12-08 读取，14925 字节）：

```
[mobile-req] t=2026-10-30T16:29:05.615Z device=4076152d route=/auth/refresh status=200
[mobile-req] t=2026-10-31T00:59:25.575Z device=4076152d route=/dsh/events status=200
[mobile-req] t=2026-12-06T12:31:47.295Z device=37a9cb13 route=/auth/refresh status=401 code=UNAUTHORIZED
[mobile-req] t=2026-12-07T17:31:37.562Z device=none   route=/dsh/sessions status=401 code=UNAUTHORIZED
```

第 3 行就是 B 段的教科书形态：**token 在 body 里也照样归因到具体设备**（`device=37a9cb13`），并且 `revoked=1` 一旦成立就一定会打出来。
第 4 行 `device=none` 是「根本没带 Bearer」——那不是吊销，是探测/未登录请求，别混进 A/C 段统计。

C 段允许「在飞请求排空」（`verify/REVOKE-QUIET-WINDOW.md` 记录的实测是 6 条 / 21.6 s），
所以判据从**发现时刻**起算，不是从吊销时刻起算。

---

## §4 事件帧与流

### 4.1 是 SSE，且是「只有 data: 行」的 SSE

响应头（`server.js:324-329`）：

```
Content-Type: text/event-stream; charset=utf-8
Cache-Control: no-store
Connection: keep-alive
X-Accel-Buffering: no
```

每一帧就是一个 `data:` 行加空行（`server.js:302-305`）：

```
data: {"type":"…", …}\n\n
```

**没有 `event:`、没有 `id:`、没有 `retry:`**。客户端解析器明确跳过这些前缀（`DSHRemoteClient.swift:980`：
`guard line.hasPrefix("data:") else { continue } // event:/id:/retry:`）。
所以 **`Last-Event-ID` 在这个协议里完全不用**：续传靠 query 里的 `?after=<seq>`（`DSHRemoteClient.swift:732-748` 只设
`Authorization` / `Accept` / `Cache-Control` 三个头）。

心跳（`server.js:332-336`，默认 15 s，可配 20 ms–120 s，`server.js:256`）：

```
: hb\n\n
data: {"type":"heartbeat","cursor":42}\n\n
```

`:` 注释行是给反代和 URLSession 防空闲超时用的；后面那个 JSON 心跳才是给客户端**游标/活性**用的。

### 4.2 帧类型（宿主端产生，共 6 种）

| `type` | 何时 | 关键字段 | 出处 |
|---|---|---|---|
| `snapshot` | 开流首帧 / 每页 | `cursor, hasMore, unaligned, resumed, reset, records[], running, blank, title, contextPressure, tokenUsage` | `dsh.js:1431-1448` |
| `event` | 宿主落盘一条 durable 事件 | `seq, event`（`event.type` 是 `user/message` / `assistant/message` / `tool/call` / `tool/result` / `turn/start` / `turn/end` …） | `dsh.js:1451-1458` |
| `delta` | 某个 attempt 的正文/思考在流式增长 | `turn, step, attempt, index, channel ∈ {text, reasoning}, text` | `dsh.js:157`、`foldAssistantFrames` `:139` |
| `delta-end` | attempt 结束 | `turn, step, attempt`（`turn`/`step` 可能缺，`dsh.js:162-165`） | `dsh.js:164-165` |
| `heartbeat` | 每 15 s | `cursor` | `server.js:335` |
| `error` | 流内终止错误 | `code, message` | `server.js:350` |

`channel` 只有两种：`reasoning` / `text`（`DSHRemoteTypes.swift:159-162`）。**工具调用不走 delta**——
它是 durable `tool/call` 事件，因为 provider 的 `tool-call-delta` 是内部结构（`dsh.js:132-137` 注释）。

### 4.3 事件 allowlist

宿主侧**没有** allowlist：所有 durable 事件原样转发（`dsh.js:1365-1368`：
"Original event payloads reach the client byte-for-byte"）。

**allowlist 在客户端**：`DSHTranscriptProjection.apply`（`DSHHostSession.swift:768-795`）只认 6 种：

```
user/message · assistant/message · tool/result · tool/call · turn/start · turn/end
```

其余全部丢弃，注释里点了名：`system/message`（整段系统提示）、`assistant/attempt`、`step/start`、`step/end`、`assistant/chunk`。
`user/message` 还要再过一道 `classify`（`DSHHostSession.swift:469-520`）：只渲染 `source.kind ∈ {user, user-question-reply}`；
`silentKinds`（`agent-instructions` / `runtime-context` / `skill-catalog` / `tool-jobs` / `subagent-*` …，`:485-490`）永不渲染，
`model-selection` 是唯一故意留在外面的 notice。

### 4.4 `resumed` / `reset` / `unaligned`

宿主判决（`dsh.js:347-363`）：

| 输入 | `resumed` | `reset` |
|---|---|---|
| 首屏（`after` 缺省或 0） | false | **true** |
| `after` 超前于日志 | false | **true** |
| 窗口接不上（`oldest > after+1`） | false | **true** |
| 其余（能接上） | **true** | false |

- `reset:true` 是**自愈信号**，不是错误。`records` 此时**不按 `after` 过滤**（`dsh.js:1440`）。
- `resumed:true` 时 `records` 只含 `seq > after`，客户端必须**追加**，且宿主会把它转成一条条 `event` 喂给 writer
  （`DSHRemoteClient.swift:1086-1100`），下游不必认识新帧形。
- `unaligned = (boundary === 'cap')`（`dsh.js:1424`）：页首没能退到 turn 边界（上限 `maxMessages + 50`，`SNAPSHOT_EXTEND = 50`，`dsh.js:11`），
  客户端据此插「Earlier messages are not in this window.」一行（`DSHHostSession.swift:736-764`）。
- **`after > 0` 时不做页首对齐**（`dsh.js:1406-1425`）——续传的窗口本来就从断点开始，对齐只会白拉一页再滤掉。

`maxMessages`：1–200，默认 50（`dsh.js:8,9,122-129`）；越界 → 400 `INVALID_REQUEST`。
**参数校验是 eager 的**：`events()` 不是 `async function*`（`dsh.js:1352-1357`），所以 `after=abc`／`maxMessages=999`
会在 SSE 已经写下 200 头**之前**变成一条 JSON 400，而不是 200 + error 帧。

### 4.5 并发上限

单设备单会话最多 **2 条** `/dsh/events`（`server.js:253,278`）→ 第 3 条 429 `TOO_MANY_STREAMS`。
客户端因此对同一 sessionId 复用已有 slot（`DSHRemoteStore.swift:648-657`）。

---

## §5 客户端如何把帧还原成 UI（最核心）

### 5.1 谁收帧 → 谁写状态 → 谁触发刷新

```
DSHRemoteStream.run()               DSHRemoteClient.swift:892-1023   跑在后台 Task，逐行读 SSE
  └ handle(json) → apply(envelope)  :1052-1163                      lib 层解码
      └ onFrame / onCursor / onFinish  闭包（:1081-1157）
          └ Task { @MainActor }      DSHRemoteStore.swift:883-897  跳回主线程
              └ route(frame, token:) :900-930                      活性/退避/镜像/游标
                  ├ mirrorFrame(frame, sessionId:)  :1123-1145     ★ 唯一写 recordMirror
                  ├ alignCursors(...)              :1113-1121      ★ 唯一写两个 cursor
                  └ slot.onFrame(frame)  ─────────► DSHRemoteChatView.receive(_:)  :253-292
                                                       └ writer.apply(frame)  ★ 唯一建 block
                                                           └ renderAll() → vm.messages   :494-508, 542
```

**唯一写入口**是 `DSHRemoteTranscriptWriter.apply(_:)`（`DSHRemoteTranscriptWriter.swift:122-145`），
四种帧在这里分派到 4 个方法，别处不建 block：

| 帧 | 去向 |
|---|---|
| `.snapshot` | `applySnapshot(cursor:records:running:)` `:172` |
| `.event` | `apply(event:)` `:233` |
| `.delta` | `applyDelta(turn:step:attempt:index:channel:text:)` `:266` |
| `.deltaEnd` | `endDelta(turn:attempt:)` `:346` |

刷新链：writer 是 `@MainActor ObservableObject`（`:40-41`），但**它不 publish `messages`**——
`vm.messages` 由 `AIChatViewModel` 持有，writer 通过 `syncMessageOrder()` 只在**顺序变化**时才整体赋值（`:515-543`），
其余情况走 `appendPart` / `extendTail` / `truncate` 就地改同一个 `ChatMessage` 对象，最后 `vm.publishUnlessTransitioning()`（`:505`）。
这就是「流式时每 token 都重新 diff 整张表 → 卡顿」的修法（`:510-514` 注释）。
`isRunning` 是 writer 自己的 `@Published`（`:47`），`DSHRemoteChatView` 订阅它把发送键变 STOP（`DSHRemoteChatView.swift:93`）。

### 5.2 四类内容分别由谁装配

| UI | 装配函数 | 位置 |
|---|---|---|
| **思考块** | `appendThinking(_:chat:key:force:)` → `block.appendThinkingDelta`，缓冲在 `thinkingPending`，边界到才提交 | `DSHRemoteTranscriptWriter.swift:766-789` |
| **正文** | `appendText(_:chat:key:force:)` → `state.textPending` → `commitText` / `commitTexts(finalFlush:)` | `:790-853` |
| **工具卡** | `appendPart(_:at:chat:key:)` 的 `.toolUse` 分支建卡（`.running` + `toolStartTime`）；`.toolResult` 分支按 `toolUseId` 找到同一张卡改状态 | `:646-723`、`:878-886` |
| **用户行** | ① 乐观气泡：`appendOptimisticUser(text:requestId:)`（发送瞬间）→ 宿主回显时 `promoteOptimisticUser(echo:)` 转正 | `:420-457`、`:458-493` |
| | ② 从 durable 事件来：`makeChat` 的 `.user` 分支（`DSHTranscript.classify` 已滤掉注入） | `:551-576`、`DSHHostSession.swift:493-520` |

三条**强制边界**（`:11-30` 注释，代码里对应三个 flush 点）：正文开始 → 逼出思考尾巴；工具块开始 → 逼出思考尾巴；
`turn/end` → 全部强制 flush。`delta-end` 也会触发 tail flush（`endDelta`，`:346-360`）。

`channel` 决定 index 变成哪种 block（`DSHHostSession.swift:798-847`）——这就是「思考块长到答案后面」那个缺陷的修法：
**text delta 永远不可能扩展 thinking block**。

### 5.3 游标语义（不变量核实结果）

**仍然成立，且现在有更强的一重保证。**

`alignCursors(sessionId:cursor:reset:)`（`DSHRemoteStore.swift:1113-1121`）是 `streamCursors` 与 `recordMirrorCursor`
的**唯一写入点**。全仓 grep 证据（`DSHRemoteClient/Store/Types/*.swift`）：

```
DSHRemoteStore.swift:508    streamCursors = [:]              ← disconnect() 整体清空（不是逐项写）
DSHRemoteStore.swift:1118   streamCursors[sessionId] = next
DSHRemoteStore.swift:1119   recordMirrorCursor[sessionId] = next
```

除此之外没有任何 `streamCursors[...] =` 或 `recordMirrorCursor[...] =`。语义（`:1104-1112` 注释 + 实现）：

- `reset: true` → `next = max(cursor,0)`，**允许后退**。原因：宿主重编号后，`max()` 会让客户端一直用旧的、更大的 seq 请求
  `after=`，那条请求永远得不到东西——真机表现就是「中间几条消息有时候永远不来」。
- `reset: false` → `next = max(current, value)`，**只能前进**，迟到的乱序帧不能把它拉回去。
- 幂等：`guard next != current || recordMirrorCursor[sessionId] != next else { return }`（`:1117`）——同一个值应用两次是无操作。

调用点共 4 处（+1 处定义），全部合规：cache 预热 `:706`(reset)、snapshot `:1131`(reset)、event `:1140`(increment)、
heartbeat/`onCursor` `:958`(increment)。

**新增的一重**：`recordMirror` 与 cursor 现在绑定在同一函数 `mirrorFrame`（`:1123-1145`）里——snapshot 是**替换**镜像，
event 是**追加**（带 `recordMirrorSeqs` 的 O(1) 去重，`:1085-1088`，从 O(n²) 线性扫描改来），delta 完全不碰镜像。
写盘另走 2 s 节流（`scheduleCacheSave`，`:1152`），且**只存连续尾巴** (`contiguousTail`，`:1163`)——
因为 `after=cursor` 承诺「这个点之后的一切」，中间有洞的页会永久缺一段。
缓存最多 50 个会话（`DSHRemoteTranscriptCache.swift:64`）。

### 5.4 断线重连

| 机制 | 参数 | 位置 |
|---|---|---|
| 指数退避 | 0.5 s → 1 → 2 → 4 → **封顶 5 s** | `backoffDelay` `DSHRemoteStore.swift:1026-1029` |
| 退避复位 | 收到**任何**帧即 `slot.attempt = 0` | `:906` |
| 续传点 | `after = streamCursors[sessionId]`（`>0` 才带） | `:880` |
| 看门狗 | 每 3 s 巡检；15 s 无帧 → `quiet` 提示；**30 s** → `stale` 重开 | `:174,57,59,759` |
| SSE 请求超时 | 90 s（**空闲**超时，不是总预算；心跳 15 s） | `DSHRemoteClient.swift:741-743` |
| JSON 请求超时 | 30 s | `:435` |
| 永久失败 | `SESSION_NOT_FOUND` / `DSH_UNAVAILABLE` / `session/not-found` → `retryable=false`，槽位删除，不再重连 | `:1153`、`Store:973-999` |
| 死配对 | `needsRepair` 时 watchdog 与 `openStream` 都不再开新连接 | `Store:661-666,765` |

**从哪个 cursor 续**：永远是本设备已应用的**最大** seq（`streamCursors`），不是服务端心跳给的、也不是「最后收到的帧」。
如果这个 cursor 宿主接不上，宿主答 `reset:true` 并给整页——所以「cursor 错了」是可恢复的，这也是
`after` 从「会截断对话」变成「安全」的原因（`Store:875-879` 注释）。
`Last-Event-ID` 不参与（§4.1）。

### 5.5 一个 turn 结束的标志

**权威标志是 durable 的 `turn/end` 事件**（`DSHHostSession.swift:786-788` → `seal(turn:)`），
writer 侧对应（`DSHRemoteTranscriptWriter.swift:239-245`）：

```
case "turn/end":
    flushThinkingTails()              // 逼出思考尾巴
    commitTexts(finalFlush: true)     // 逼出正文尾巴
    dropLiveDeltas(upTo: turn)        // 丢掉这一 turn 的缓冲 delta
    setRunning(projection.anyRunning, turn: projection.runningTurn)
```

注意 `setRunning` 用的是 `projection.anyRunning` 而**不是**无条件 `false`——多 turn 并发时，一个 turn 结束不代表整机空闲。
兜底路径：`turn/start` 把 `isRunning` 置真（`:237-238`）；没收到 `turn/start` 但来了 `assistant/message`/`tool/call`，
也会凭 `projection.anyRunning` 补成运行中（`:252-256`）；用户点 STOP 时先 `sealActiveTurn()` 再发 cancel（`:359-382`）；
如果宿主 kill 掉（没有 `turn/end`），下一次 snapshot 的 `running:false` 会把它收敛（`applySnapshot`，`:229`）。

---

## §6 错误、降级与边界

| 场景 | 用户可见表现 | 客户端日志特征 | 宿主日志特征 |
|---|---|---|---|
| **请求超时**（JSON 30 s / SSE 90 s 空闲） | 页面转「连接断开/重连中」，最多 5 s 后重试 | `[DSH] sse threw: NSURLErrorDomain:-1001` | 无（请求已断，可能没写行） |
| **401（token 过期）** | 无感：refresh + 重放一次 | `[DSH] auth 401 path=<tag> action=refresh code=…` | `route=/auth/refresh status=200` |
| **401（被吊销）** | 横幅「Pair the device again」，发送键不可用，**不再重连** | `auth 401 … after refresh → pair again`、`stream not retryable — giving up` | `route=/auth/refresh status=401 code=UNAUTHORIZED revoked=1`（**B 段证据**） |
| **403** | 明确的功能拒绝（如「只能在电脑上做」），不重试 | `code=ACTION_NOT_ALLOWED` / `HTTPS_REQUIRED` | `status=403 code=…` |
| **断网 / 切 Wi-Fi** | 顶部「重连中」轻提示，气泡内容保留（缓存页先上屏） | `stream reconnect … attempt=N` 每 0.5→5 s | 无请求 |
| **宿主重启** | 宿主起来后的第一次请求被 409/502 打回，客户端退避重试直到 `/info` 通 | `hostSessions` 抛 `DSH_UNAVAILABLE`；`needsRepair` 不被置位 → 仍可重试 | 桥本身是插件，DSH 重启即桥重启，`mobile-req.log` 断档 |
| **会话被删** | 页面停在最后一帧 + 错误条；**不再重连** | `sse rejected status=404 code=SESSION_NOT_FOUND` → `stream not retryable` | `route=/dsh/events status=404 code=SESSION_NOT_FOUND` |
| **模型不可用** | 切换失败弹错，当前模型不变 | `code=MODEL_UNAVAILABLE` | `status=409` |
| **同会话开第 3 条流** | 第二台设备/第二个页面才可能触发 | `code=TOO_MANY_STREAMS` | `status=429` |
| **页面在窗口内被销毁** | 无 | `deliver dropped (closed)` | SSE 连接 `close` → 宿主 `iterator.return()` 释放 |

客户端**错误分级**（`DSHRemoteTypes.swift:127-151`）：`status=409/429` 与 `>=500` 可重试；`4xx` 非鉴权类（如 404）不可重试；
`needsRepair` 一律不可重试。这条规则是「吊销后每 5 秒重连到天荒地老」的修法。

---

## §7 怎么调试（3 分钟定位法）

### 7.1 四步定位

#### ① 桥通不通（10 秒）

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" http://127.0.0.1:18788/mobile/v1/info
```

200 = 桥活着且宿主在。`000`/拒绝连接 = DSH 没起或桥没加载（插件只在 DSH 进程启动时装载）。
本机实测（2026-12-08）：`STATUS=200`。

#### ② 日志最后 10 行有没有目标设备（30 秒）

```powershell
Get-Content C:\Users\CZY098\.dsh\bot\mobile\mobile-req.log -Tail 10
```

行格式（`server.js:145`）：

```
[mobile-req] t=<ISO8601> device=<8位|none|?> route=<去前缀的路径> status=<code>[ code=<ERR>][ revoked=1]
```

- `device=none` → 请求**没带** Bearer；
- `device=?` → 带了 token 但一个哈希都没匹配上（外来 token，或吊销发生于「保留哈希」之前的旧记录）；
- `route` **不含 query**、不含 `/mobile/v1` 前缀（`server.js:385-393`）——日志里不会有 sessionId。
- 只记 `/dsh/**` 与 `/auth/**`（`server.js:392`）。`/info`、`/pairings` **不落**这行——所以「窗口内 0 条」不能拿 `/info` 当活动证据。
- 文件约 5 MB 上限，单个 `.1` 代轮转（`server.js:152-154`）。

#### ③ SSE 有没有帧（1 分钟）

```powershell
$t = "<accessToken>"
curl.exe -N -H "authorization: Bearer $t" `
  "https://dsh.czy111.xyz/mobile/v1/dsh/events?sessionId=<id>&maxMessages=5&after=0"
```

期望顺序：**一帧 `snapshot` → 然后是 `delta`/`event` 混流 → 空闲时每 15 s 一对 `: hb` + `heartbeat`**。
判读：

- 200 但只有 `: hb` → 会话空闲，流是好的；
- 400 `INVALID_SEQUENCE` → 是 `after` 参数问题，不是流的问题（eager 校验，`dsh.js:115-120`）；
- 401 → 走 §3，先看 ② 的 `/auth/refresh` 行；
- 429 `TOO_MANY_STREAMS` → 同会话已有 2 条流，先关页面。

#### ④ 客户端日志（1 分钟）

设备日志里认这几行（都是**不含敏感信息**的形态）：

| 行 | 含义 |
|---|---|
| `[DSH] sse start sid=<12位> after=<n\|nil>` | 开流，带续传点 |
| `[DSH] sse status=200 te=… cl=…` | 握手成功 |
| `[DSH] frame type=snapshot records=N seq=-` | 收到快照 |
| `[DSH] cursor aligned sid=… value=N reset=<bool>` | 游标动过（`reset=true` 说明是一次重置） |
| `[DSH] stream reconnect sid=… in 2.0s attempt=2` | 退避中 |
| `[DSH] writer delta-open t=… s=… i=… channel=text` | 新 block 诞生（流式块计数对得上 durable 数才正常） |
| `[DSH] renderAll rows=N msgs=M ms=K` | 一次渲染的耗时 |

### 7.2 隐私硬规矩（改日志前必读）

**日志里不许出现**：host / 完整 URL / sessionId / 任何 error payload（NSError 描述会带 `NSErrorFailingURLStringKey`，
等于把 host 和 sessionId 一起打印出来——这是踩过三轮事故的漏洞）。

现行做法：

- 只打 `domain:code`：`NSLog("[DSH] sse threw: \((error as NSError).domain):\((error as NSError).code)")`（`DSHRemoteClient.swift:1010`）；
- URL 相关只在 `#if DEBUG` 里打，且只打 `path`（`:903-908`）；
- 路径用**白名单短名**转换，未知路径才回落原串：`pathTag`（`:445-454`）；
- sid 一律 `prefix(12)`；`serverId` **完全不打**（`:240-242` 注释：它是会被贴进 bug 报告的那种东西）；
- 宿主侧同理：不记 token、不记 body、不记 query（`server.js:101-113`）。

### 7.3 `get_syslog` 只进不退

真机日志只能**增量**取：`get_syslog` 拿到的行不会再给第二次，上一轮没保存就没了。
所以任何长窗口演练（如 §3.5 的 300 s）必须**先起采集、再触发**，并且**边收边落盘**；
不要指望事后回捞「刚才那段」。

---

## §8 已知缺陷

1. **列表页上下文条 / 侧栏副标题为空（真·当前已坏）**
   DSH 0.2.2 把 `contextPressure` / `turnOutline` / `sessionStats` 标成 `SessionProjectionSummaryExcluded`
   （`usage-projection.js:187` = `summary: false`；`dsh-session-turn-outline/lib/types/projection.js:133`；
   `dsh-session-stats/lib/types/projection.js:166`），而 `session.list` 只传 `summaryKeys()`（`list.js:293`）。
   桥是防御式写法不会崩（`dsh.js:1444` 读不到就是 `null`），代价是**列表行的上下文占用条恒空**。
   详细分析与修法见 [`docs/UPSTREAM-DELTA.md`](UPSTREAM-DELTA.md)（P0-1 及其「硬规矩冲突」段）。
   副作用：`preview`（读 `turnOutline`，`dsh.js:713-716`）与 `turns`（读 `sessionStats`）同因失效。

2. **同一会话在客户端只能开一条流**（`DSHRemoteStore.swift:648-657` 主动复用 slot）。
   若同机两台设备都开着同一会话，各自一条，正好卡在宿主的 2 条上限（`server.js:253`）；第三条要等前两条关。

3. **`delta` 若缺 `turn`/`step` 会被丢弃**（`DSHRemoteClient.swift:1122-1135`）。这是**故意**的：
   连接建立前就开始的 attempt 拿不到归属，硬塞 turn 0 会造出一条 durable 消息永远不会覆盖的幽灵行，
   同一段文字会显示两遍。代价：那个 attempt 的内容要等 durable `assistant/message` 才出现（会「跳变」一次）。

4. **`snapshot` 的 record 解码是 lossy 的**（`DSHRemoteTypes.swift:185-189,234`）：
   一条畸形 record 被丢弃并计数（`snapshot dropped n/total`），其余照常渲染。这是为了不再出现
   「一个字段形状不对 → 506 KB 快照变空会话」。代价：**静默少几条**，必须靠那行日志发现。

5. **未核实**：`/dsh/summary` 是否也受缺陷 1 影响（它走的是全量 `projections({sessionId})` 路径，理论上不受影响，
   但本轮未实测该端点的返回体）。

---

## §9 旧文档矛盾

对照 `verify/` 下 2026-10-26 ~ 10-28 的几篇（只读标题级 + 关键断言行）。

### 9.1 `verify/DSH-REMOTE-PROTOCOL-V2.md`

| 旧说法 | 现在 | 判定 |
|---|---|---|
| §1 只列 6 条 DSH 端点（`submissions`/`cancel`/`events`/`summary`/`models`/`model`），§1.6 一句「保留不动」 | 现在多 4 条：`GET /dsh/team/members`、`POST /dsh/team/spawn`、`POST /dsh/team/message`、`POST /dsh/team/interrupt`（`server.js:489-518`） | **清单不完整** |
| §1.3 帧例子写 `{"type":"snapshot", …, "unaligned":false, "resumed":false, "reset":true}` | 字段名仍准（`dsh.js:1431-1448`），但没提 `blank` / `tokenUsage`（`dsh.js:1442,1447`） | **漏字段** |
| 通篇没写心跳 | 每 15 s `: hb` + `{"type":"heartbeat","cursor":N}`（`server.js:332-336`） | **缺失** |
| 未提 `after > 0` 时跳过页首对齐 | 现在明确跳过（`dsh.js:1406-1425`） | **缺失（行为已变细）** |
| §2.4 `DSHRemoteStreamFrame` 4 个 case | 仍是 4 个（`DSHRemoteTypes.swift:169-176`） | **一致** |

### 9.2 `verify/REMOTE-BRIDGE-DEPLOY.md`

| 旧说法 | 现在 | 判定 |
|---|---|---|
| 「`events()` 返回 async generator，**且它不是 `async function*`**」 | 仍然如此（`dsh.js:1352-1357,1370-1380`） | **一致** |
| `reset` 是自愈信号，不回 404/400 | 仍然如此（`dsh.js:1427-1440`） | **一致** |
| 页首对齐上限 `maxMessages + 50`（`SNAPSHOT_EXTEND = 50`，"定死，不放宽"） | 仍是 50（`dsh.js:11`） | **一致** |
| §4.2 拿 token 的三步（认领 → 批准 → refresh） | 仍准确（`auth.js:109-153`） | **一致** |
| 通篇把「重启 DSH」当作插件生效的唯一前提 | 仍然成立（无热加载），但**本文档不做重启** | **一致（注意它是部署事实，不是缺陷）** |

### 9.3 `verify/HOST-CLIENT-INVARIANTS.md`

| 旧说法 | 现在 | 判定 |
|---|---|---|
| §2「`mirrorFrame(.snapshot)`：cursor 与 `streamCursors` 必须一起对齐」 | **成立**，且已收紧为「`alignCursors` 是唯一写入点」（`DSHRemoteStore.swift:1097,1113-1121`） | **一致（且更强）** |
| 判据「第二次打开必须 `resumed:true` 且 records 严格递增」 | 前半句成立；后半句要加限定：**只有 `after>0` 时才可能 `resumed`**，`after` 缺省/0 一律 `reset:true` | **需补限定** |
| §3「`dsh-cache` 最多 50 个会话」 | 仍是 `maxSessionFiles = 50`（`DSHRemoteTranscriptCache.swift:64`） | **一致**（"20 MB 上限"未核实） |

### 9.4 `verify/REVOKE-QUIET-WINDOW.md`

| 旧说法 | 现在 | 判定 |
|---|---|---|
| v1「窗口内 `/dsh/**` 0 条 = 停住了」 | **已失效**，被该文档自己判为「假 PASS」 | **失效（历史）** |
| v2「60 s 内停住」 | **已失效**：看不见 `/auth/refresh` ⇒ 对「从没发现自己被吊销」也 PASS | **失效（历史）** |
| v3 三段判据（A/B/C，缺一即 INCONCLUSIVE） | **完全成立**，与 `server.js:388-392` 的实现意图逐字对应 | **一致（现行标准）** |
| 阈值 `--active-before=30 --detect-within=5 --quiet-after=60 --window=300` | 与「§3.5」一致 | **一致** |
| 「C 的 0 条从**发现时刻**起算，允许在飞请求排空」 | 成立（实测 6 条 / 21.6 s） | **一致** |

### 9.5 `verify/REMOTE-UI-NOTES.md`

| 旧说法 | 现在 | 判定 |
|---|---|---|
| §打开页面流程：`load()` → 关旧流 → `writer.reset` → 解析标题/圆环 → `store.openStream` | 与 `DSHRemoteChatView.swift:144-241` 一致 | **一致** |
| writer 公开面（`reset(sessionId:)` / `apply(_:)` / `sealActiveTurn()` / `appendOptimisticUser` / `markSendSucceeded` / `markSendFailed` / `isRunning`） | 全部仍在（`DSHRemoteTranscriptWriter.swift:95,122,362,420,436,444,47`） | **一致** |
| §6 块与块叠字：修法在 `DSHRemoteChatView` 的 adapter，靠 `cachedAttributedString` 预计算行高 | 仍在（`DSHRemoteChatView.swift:294-320`、`refreshHeightMetadata`） | **一致** |

### 9.6 一句话总结

**真正失效的只有吊销判据的前两代（v1/v2），以及协议文档的端点清单。** 其余旧文档的核心不变量
（游标对齐、`resumed`/`reset`、`maxMessages + 50`、writer 的唯一写入口）在 2026-12-08 的代码里**依然成立**。

---

## 附：本文核实方式

| 事实 | 证据 |
|---|---|
| 端点全集 | `grep -n "path === \`${PREFIX}` D:\...\src\mobile\server.js`（44 命中，`server.js:397-601`） |
| 鉴权/吊销 | `auth.js` 全文（177 行） |
| SSE 帧格式/心跳 | `server.js:274-361`；`dsh.js:1352-1470` |
| 帧字段 | `DSHRemoteTypes.swift:169-255` |
| 客户端解码 | `DSHRemoteClient.swift:892-1163` |
| 游标/镜像 | `DSHRemoteStore.swift:1085-1185` + 全仓 grep 3 命中 |
| 重连/看门狗 | `DSHRemoteStore.swift:57-59,174,718-830,961-1029` |
| 内容装配 | `DSHRemoteTranscriptWriter.swift:122-360,494-723,766-886` |
| 桥活性 | `curl http://127.0.0.1:18788/mobile/v1/info` → 200（2026-12-08） |
| 请求日志 | `Get-Content C:\Users\CZY098\.dsh\bot\mobile\mobile-req.log -Tail 10` |

**未核实**：`/dsh/summary` 在缺陷 1 下的实际返回体；`dsh-cache` 的 20 MB 上限；`/dsh/team/*` 的完整请求/响应 schema。
