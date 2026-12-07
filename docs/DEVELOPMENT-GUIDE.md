# DEVELOPMENT-GUIDE — 怎么在这个仓库里干活

> 最后更新：2026-12-08
> 依据：`OpenMinis-iOS26@33639ca`（`main`）、`OpenMinis-iOS15@cd2519b`（`ios15`）
> 本文的每条判据都在 2026-12-08 实跑过，输出记在 §4。

---

## §1 五分钟上手

```powershell
cd D:\AI\OpenMinis-iOS-dev

# 两条线各自是一个 worktree，同一仓库
cd OpenMinis-iOS26 ; git log --oneline -1 ; cd ..   # main
cd OpenMinis-iOS15 ; git log --oneline -1 ; cd ..   # ios15

# 改完必须过的闸（在仓库根跑，不要进 worktree）
pwsh -File _tools\preflight-swift.ps1          # 期望 ERROR 0
pwsh -File _tools\pre-push-gate.ps1            # 期望 GATE FAILURES: 0
pwsh -File _tools\verify-dsh-parity.ps1        # 期望 PASS
```

三条都过了才允许 push。

**去哪读什么**：
- 想懂结构 → `docs/ARCHITECTURE.md`
- 想看现状/两条产品线 → `docs/PROJECT-STATE.md`
- 想改远程那块 → `docs/REMOTE-STREAMING.md`
- 想看上游要不要跟、怎么跟 → `docs/UPSTREAM-DELTA.md`
- 想知道设备上能不能跑真 Linux → `docs/LINUX-ON-DEVICE-STUDY.md`

---

## §2 环境准备

### 2.1 Windows 开发机（写代码、跑闸）
需要 `pwsh 7`、`node`（跑 `_tools/*.cjs` 闸）、`git`。不需要 Xcode。

### 2.2 构建机：**MacBook Pro（M5 Pro）**，不是 Mac mini 了

| 项 | 值 |
|---|---|
| 机型 | MacBook Pro `Mac17,9` · Apple M5 Pro（15 核）· 24 GB · macOS **27.2.1** |
| Xcode | **27.2**（`Build 27B52`） |
| 账号 / 主机 | `czy098` / `czymbp.local` |
| 接入方式 | 反向 SSH 隧道，Windows 侧别名 **`m5`**：`ssh -o BatchMode=yes m5 '<命令>'` |
| 磁盘 | 926 Gi（2026-11-24 实测余 707 Gi） |
| dsh | `0.2.2-rc.5` 全局装：`/opt/homebrew/lib/node_modules/@deepseek-ai/dsh` |
| 其它 | Homebrew 7.0.13 · node v24.22.3 · npm 11.19.1 · pnpm 12.21.0 |

**旧文档里所有 `m2`、`~/om-ios26`、`~/openminis-dshcore` 的路径都已作废。** 端口账本：`22227` = 这台 M5 Pro（别名 `m5`）；`22224`/`22225` 是已吊销的旧机器。

### 2.3 首次在这台 Mac 上搭建（m5 上现在还没有镜像目录）

**先决条件（这一步漏了会一路报错）：`src/ios` 里有三样东西不在 git 里，必须先造出来。**

```bash
# 在 m5 上的仓库副本里，按这个顺序跑（每条都会跑几分钟到几十分钟）
cd ~/om-ios26

# ① 子模块（deps/ish、deps/proot）—— 目录是空的，`.gitmodules` 里有地址
git submodule update --init --recursive deps/ish deps/proot

# ② iSH 静态库 → deps/libs/ + deps/include/ + deps/resources/
bash deps/build_ish.sh release device        # 只需 device（真机包）

# ③ mp3 编码（FFmpeg 依赖它）→ deps/lame-build/
bash deps/build_lame.sh device

# ④ FFmpeg → deps/frameworks/*.xcframework  （工程直接 link 这 8 个）
bash deps/build_ffmpeg.sh device

# ⑤ rclone → deps/frameworks/Rclone.xcframework
bash deps/build_rclone_ios.sh

# ⑥ Alpine rootfs → deps/resources/alpine-rootfs/
bash deps/prepare_alpine_rootfs.sh
```

**工程链接的 8 个 xcframework**（`Minis.xcodeproj` 里 `xcframework` 引用去重）：`FFmpeg`、`libavcodec`、`libavfilter`、`libavformat`、`libavutil`、`libswresample`、`libswscale`、`Rclone`。
它们的父目录 `deps/frameworks/`、`deps/frameworks-sim/` **都在 `.gitignore` 里**（`.gitignore:102-106`），所以新机器上必然缺失 —— 这不是仓库坏了。

可以在别的机器上构建好再把 `deps/frameworks/`、`deps/libs/`、`deps/lame-build/`、`deps/resources/` 整目录搬过去，省掉重复构建。

```powershell
# Windows 侧：打包并上传整棵 src/ios（别只传单文件，见 §6.1）
tar -czf _tmp\build-ios26.tgz -C OpenMinis-iOS26 src/ios
scp -o BatchMode=yes _tmp\build-ios26.tgz m5:/tmp/

# m5 侧
ssh -o BatchMode=yes m5 @'
set -e
mkdir -p ~/om-ios26
cd ~/om-ios26
tar -xzf /tmp/build-ios26.tgz
# deps/ 是子模块，第一次要拉；之后可增量
echo "tree ready: $(du -sh src/ios | cut -f1)"
'@
```

注意：
- **`deps/`**（`ish`、`proot`、`ffmpeg-patch` 等）在 `src/ios/` 之外，如果打包时没带，需要在 m5 上从仓库根另拉一次；
- **`Configs/ProviderCustomization.xcconfig` 是 git 不跟踪的**，新机器上要 `cp Configs/ProviderCustomization.xcconfig.example Configs/ProviderCustomization.xcconfig`（见 §6.1）。

### 2.4 设备
iPhone 13 / iOS 15.3.1 / 已越狱 / ad-hoc 侧载，`ios-mcp` 在 `http://192.168.5.13:8090/mcp`。

---

## §3 改代码的规矩

### 3.1 硬规矩（破坏了闸会红，或者会炸构建）

| # | 规矩 | 为什么 |
|---|---|---|
| 1 | `src/ios/DSH/**` **两线逐字节一致**，例外只有 `DSHTurnDriver.swift` 和 `DSHTurnDriverBridge.swift` | 它是上游 TypeScript 的逐行移植，正确性判据就是「与上游对齐」。校验：`_tools/verify-dsh-parity.ps1` |
| 2 | `Views/**`、`Agent/**`、`Providers/**`、`minis.xcodeproj`、`Info.plist` **绝不跨线复制** | 历史事故：把 15 线的 `ChatInputBar.swift` 拷到 26 线 → `PastedTextChipRow`/`CompatNavigationStack` 找不到；`AssistantBlockView.swift` 拷过去 → `switch must be exhaustive` ×2。**跨线前先 `git -C OpenMinis-iOS26 log --oneline -1 -- <file>` 看这条线自己改过没有** |
| 3 | iOS 26 独有的 `BGContinuedProcessingTask` / `continuedProcessingPreferred` / `plist` 的 `com.openminis.app.continued.*` / `import BackgroundTasks` **不得出现在 15 线** | 15 线的 Xcode 16 SDK 里没有这个符号；`#available` 挡不住编译期缺失。闸：`_tools/ios26-background-port-selftest.cjs` |
| 4 | `MinisTests/Standalone/**` 的每个顶层脚本必须在 `project.pbxproj` 的 `membershipExceptions` 里；**真 XCTest 文件不得在名单里** | `MinisTests` 是同步文件夹，目录内所有 `.swift` 都进 target（见 §6.3、§6.4） |
| 5 | app 源文件**不得**同时编进测试 target | 会产生两份同名类型（`MinisTests.LLMModel` vs `Minis.LLMModel`），见 §6.4 |
| 6 | 客户端日志不得含 host / URL / sessionId / error payload | 隐私，修过三轮事故。闸：`_tools/scrub-host-logging.ps1`、`_tools/scrub-error-logging.ps1` |
| 7 | 改宿主桥（`D:\AI\DSH\…\src\mobile\`）**必须重启 DSH** | 它没有 git、没有热重载 |

### 3.2 改 DSH 目录的正确姿势
```powershell
# 两棵树同批改，改完立刻验
pwsh -File _tools\verify-dsh-parity.ps1
```
如果只改一条线，脚本会指名哪两个文件不一致。

### 3.3 换行符
仓库 `core.autocrlf=true`、工作区是 CRLF。**用正则替换行极易`\r` 被吃进替换值、产出 `\r\r\n` 把整文件改写**（真实发生过：12 个测试文件 diff 从 +12 行变成 +369/−807）。做法：
```powershell
# 用字面量，不用正则
$t = [System.IO.File]::ReadAllText($p)
$t = $t.Replace("import XCTest`r`n", "import XCTest`r`n@testable import Minis`r`n")
[System.IO.File]::WriteAllText($p, $t)
# 改完核字节
$b = [System.IO.File]::ReadAllBytes($p); # 检查有没有连续两个 0x0D
```

---

## §4 验证判据（2026-12-08 实跑输出）

| 命令 | 期望 | 实测 |
|---|---|---|
| `pwsh -File _tools\preflight-swift.ps1` | `ERROR 0` | `ERROR 0  WARN 29  INFO 24` |
| `pwsh -File _tools\pre-push-gate.ps1` | `GATE FAILURES: 0` | **26 项全绿**（见下） |
| `pwsh -File _tools\verify-dsh-parity.ps1` | PASS | PASS |
| m5 `xcodebuild … build`（app，Release / device） | `EXIT=0` | `EXIT=0`，0 errors |
| m5 `xcodebuild … build-for-testing`（arm64-only） | `EXIT=0` | `EXIT=0`，0 errors |
| m5 `xcodebuild test -only-testing:MinisTests` | 列出 >0 个测试 | 26 线 **537 tests / 11 failures**；15 线 **362 / 9**（失败是存量，见 `verify/ACCEPTANCE-MATRIX.md`） |

**门禁 26 项**（`_tools/pre-push-gate.ps1`，全部 ok 才算绿）：
```
preflight -Typecheck · DSH parity · websearch · context usage · context measured
context panel detail · cache hit · planmode shell evidence · midturn compaction
dsh summary budget · dsh tool scheduler · dsh revert compact reseed · dsh compact position
dsh compact transcript · f2 turn semantics · prefix stability · image omission + compact port
dsh tool result prune · file tools guard · offload readback · thinking block fill
message list height invalidation · keychain migration gate · keyboard arrow keycommands
pair-phone invariants · ios26 background port
```

**判据不是「跑完没报错」，而是「每条都打印了自己的判据行」**。门禁的 `Check` 函数在每个用例前后各打一行，所以「静默通过」和「根本没跑」在日志里不同形。

---

## §5 构建 IPA 全流程

### 5.1 26 线（iOS 16.2+ / Xcode 27）
```powershell
# 1. 打包上传（整棵 src/ios）
tar -czf _tmp\b26.tgz -C OpenMinis-iOS26 src/ios
scp -o BatchMode=yes _tmp\b26.tgz m5:/tmp/b26.tgz

# 2. 解包（保留那份不跟踪的 xcconfig）+ 归一化 plist 换行
ssh -o BatchMode=yes m5 @'
set -e
cd ~/om-ios26
CONF=src/ios/Configs/ProviderCustomization.xcconfig
[ -f "$CONF" ] && cp "$CONF" /tmp/keep.xcconfig
rm -rf src/ios && tar -xzf /tmp/b26.tgz
if [ -f /tmp/keep.xcconfig ]; then cp /tmp/keep.xcconfig "$CONF"; else cp "$CONF.example" "$CONF"; fi
find src/ios -name Info.plist -o -name "*.entitlements" | while read f; do perl -pi -e "s/\r\n/\n/" "$f"; done
echo ready
'@

# 3. 构建（长命令要 nohup，见 §6.7）
ssh -o BatchMode=yes m5 'cd ~/om-ios26 && nohup bash -c "xcodebuild -project src/ios/Minis.xcodeproj -scheme Minis -configuration Release -destination \"generic/platform=iOS\" -derivedDataPath build CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO build > /tmp/b26.log 2>&1; echo EXIT=\$? >> /tmp/b26.log" >/dev/null 2>&1 &'
# 轮询
ssh -o BatchMode=yes m5 'tail -2 /tmp/b26.log'

# 4. 打包成 IPA（脚本在 _tools/pack-ipa.sh）
ssh -o BatchMode=yes m5 'bash /tmp/pack-ipa.sh'
```

### 5.2 15 线
同上，把 `om-ios26` 换成 `om-ios15`，工程目录同样是 `src/ios/Minis.xcodeproj`。

### 5.3 发布
- tag 形式 `build-NNN`，两线各一个包；
- `ipa/` 目录**只留最新构建**；投放点 `F:\smb\ipa`；
- `_tools/publish-ipa.ps1` / `publish-ipa-latest.ps1`；
- CI：`.github/workflows/build-ipa.yml` —— 15 线 job 用 `ref: ios15`，26 线 job 用 `ref: main` 且存在性探测也测 `main`。
  **教训**：26 线 job 曾探测已删除的 `ios26` 分支，探测为 false 导致 16 个 step 全跳过、**job 结论还是绿的、产物却是空的**。

---

## §6 常见故障（症状 → 原因 → 对策）

### 6.1 `Unable to open base configuration reference file '…/Configs/ProviderCustomization.xcconfig'`
- **原因**：这份文件**不在 git 里**（只有 `.example` 被跟踪），但它被工程当作 **base configuration** 引用。整棵覆盖 `src/ios` 会把它删掉。
- **表现**：`xcodebuild` 在**读工程阶段**就死，报错看起来像工程文件损坏。
- **对策**：覆盖前 `cp` 到 `/tmp`，解包后拷回；新机器上从 `.example` 拷一份（默认值是空的 `ANTHROPIC_OAUTH_IDENTIFIER_PROMPT =`，是合法状态）。

### 6.2 `Undefined symbols: _vstats_version`（x86_64）
- **原因**：`build-for-testing` 在 `generic/platform=iOS Simulator` 上会连带编 x86_64；FFmpeg 只有 arm64。
- **对策**：`ARCHS=arm64 ONLY_ACTIVE_ARCH=YES`。
- **更要紧的一层**：**这个链接失败发生在编译测试源码之前**，所以它长期掩盖了「测试 target 根本编不过」这件事（见 6.3）。改测试相关的东西时，一定要带 `ARCHS=arm64`。

### 6.3 一堆 `expressions are not allowed at the top level` / `hashbang line is allowed only in the main file`
- **原因**：`MinisTests` 是**同步文件夹**（`PBXFileSystemSynchronizedRootGroup`），目录里所有 `.swift` 都进 target。`Standalone/` 下有 **144 个** 是顶层 macOS 脚本（`exit()`、无 `XCTestCase`），必须逐个列进 `membershipExceptions`。
- **对策**：**名单用编译器的报错生成，不要用正则**。
  ```bash
  grep -o 'MinisTests/[A-Za-z0-9_/]*\.swift' /tmp/build-tests.log \
    | sed 's|MinisTests/||' | sort -u | grep '^Standalone/' > /tmp/need.txt
  ```
  三个正则曾给出三个不同的数（113 / 144 / 131），只有编译器的清单闭合。
- **反向约束**：真 XCTest 文件**不得**在名单里。`ThinkingLevelTests.swift` 曾被排除，不是误操作 —— 它缺 `@testable import Minis` 编不过，于是被加进名单了事。

### 6.4 `cannot convert value of type 'MinisTests.LLMModel' to expected argument type 'Minis.LLMModel'`
- **原因**：app 源文件被同时编进了测试 bundle，测试模块里有**两份同名类型**。这不是「缺依赖」，补依赖只会让副本变多。
- **对策**：把 app 源文件从测试 target 的 Sources 移出，给依赖它们的测试文件加 `@testable import Minis`。移除时按 `PBXBuildFile` **ID** 数（一个文件名在 pbxproj 里出现 4 次：2 条 buildFile 定义 + 2 条阶段条目，按名字数会误判）。

### 6.5 `\r\r\n`
- 见 §3.3。

### 6.6 `grep` 到 0 命中就下结论
历史事故（全部真实发生过）：
| 搜的 | 真实写法 | 后果 |
|---|---|---|
| `toolName: "thinking"` | `toolName = "thinking"` | 误报「这条行为不存在」 |
| 数 `BGContinuedProcessingTask` | 命中 2 处却是 `///` 文档注释 | 闸误判「已落地」 |
| `-like '*Connected*'` | 匹配到 `Not connected` | 自动化脚本误判已连接 |
| `tap_element match=contains` | 命中的是帮助文本 | 点了没反应 |
| 日志里 `device=` 8 位前缀 | 拿 36 位 UUID 去比 | **假绿：吊销演练 0 请求被当成 PASS** |

**规矩**：断言前先 `grep -n` 打印真实行；测「实现是否存在」时先剥掉注释再数；测「数量」时用编译器等权威来源，不要用自己写的正则。

### 6.7 ssh 到 m5 的长命令会掉线
`client_loop: send disconnect: Unknown error`，或 `channel 0: open failed: connect failed: Connection refused`（几秒后自愈）。
**对策**：长任务 `nohup bash /tmp/x.sh >log 2>&1 &` 后轮询日志，别指望一条 ssh 跑完 3 分钟。

### 6.8 scp 大文件被截断
>32 KB 常只传 32768 字节。**对策**：大文件用 `tar czf - … | ssh m5 'tar xzf - -C …'`，或 Mac 侧 `~/bin/cafetch` 反拉。

### 6.9 FileVault
开着。重启后停在解锁界面，SSH 隧道不会自起。无人值守重启用 `sudo fdesetup authrestart`。

### 6.10 `gh run list` 返回的是旧 run
这个仓库里它只返回 9 月的。**对策**：用 artifacts API，或按 `head_sha` 核对某次 run 对应哪个 commit。
**另**：CI artifact ≠ release artifact。release 包是对 tag 本地构建的，CI artifact 来自触发那次的 commit，字节数接近只是同构建设置的巧合。

---

## §6.11 一个必须知道的版本控制缺口

**`docs/`、`verify/`、`_tools/` 都在工作区根目录 `D:\AI\OpenMinis-iOS-dev\`，而根目录不是一个 git 仓库。**
两个 worktree（`OpenMinis-iOS26`、`OpenMinis-iOS15`）各有自己的 `docs/`，但根目录这些**都不在版本控制里**。

| 目录 | 内容 | 在 git 里？ | 风险 |
|---|---|---|---|
| `_tools/` | **378 个文件**：`pre-push-gate.ps1`、`preflight-swift.ps1`、26 项闸、所有自测脚本 | **否**（两个 tree 都是 0 个跟踪文件） | 丢了就是丢了。CI 不依赖它（CI 用自己的 `.github/scripts/`），所以**没有任何机制会发现它消失** |
| `verify/` | 262 个文件：验收矩阵、移植笔记、历史证据 | 否 | 同上 |
| `docs/`（根） | 本次写的 7 篇 | 否 | 已复制进 `OpenMinis-iOS26/docs/` 并被跟踪，见下 |

**已经做的**：本次的 7 篇文档已复制到 `OpenMinis-iOS26/docs/` 并提交，所以它们有版本控制。
**没做的（需要你决定）**：`_tools/` 与 `verify/` 仍有 640 个文件不在任何仓库里。可选做法：
- 把 `_tools/` 挪进 `OpenMinis-iOS26/_tools/` 并在 15 线放一份相同副本（但闸里写死了 `$root = 'D:\AI\OpenMinis-iOS-dev'`，挪之前要改这些路径常量）；
- 或给根目录单独 `git init` 一个「工具与文档」仓库；
- 或至少定期整目录备份到 `F:\smb`。

**注意**：`verify/ACCEPTANCE-MATRIX.md` 和 `verify/PORT-NOTES.md` 是**唯一**记录验收状态与 iOS 26 移植决策的地方，它们不在 git 里这件事本身就是风险。

---

## §7 提交与发布

```powershell
# 两棵树各自提交（它们共享一个 git dir，所以 commit 是分开的）
cd OpenMinis-iOS15 ; git add -A ; git commit -m "…" ; cd ..
cd OpenMinis-iOS26 ; git add -A ; git commit -m "…" ; cd ..

# 推送（远端是 mine，不是 upstream）
git -C OpenMinis-iOS26 push mine main
git -C OpenMinis-iOS15 push mine ios15
```

- 提交信息写**为什么**，不写「改了什么」。动了行为就写清楚旧行为哪里错；
- 涉及隐私、构建闸、逐字节一致规矩的改动，在提交信息里点明；
- tag：`build-NNN`，附上 sha256 与字节数。

---

## §8 文档去向

`verify/` 下 36 篇 `.md` 中，**仍然有效**的已并入 `docs/` 四篇；**已过时**的移进了 `verify/archive/`，每篇首行带归档标记与指向。

| 现在该读 | 讲什么 |
|---|---|
| `docs/PROJECT-STATE.md` | 项目现状、两条产品线、已知缺陷 |
| `docs/ARCHITECTURE.md` | 两条执行路径怎么在同一个 UI 汇合、数据模型对照、9 条不变量 |
| `docs/REMOTE-STREAMING.md` | 远程链路：25 个端点、SSE、鉴权与吊销、帧、游标、调试 |
| `docs/DEVELOPMENT-GUIDE.md` | 本篇 |
| `docs/UPSTREAM-DELTA.md` | 上游最新版本、A/B/C 决策、三条路线对比、16 条旧文档矛盾 |
| `docs/LINUX-ON-DEVICE-STUDY.md` | 设备上跑真 Linux 跑 DSH 的可行性（结论：不可行；痛点已由远程模式解决） |
| `verify/ACCEPTANCE-MATRIX.md` | 验收矩阵（**保留**，未归档） |
| `verify/PORT-NOTES.md` | iOS 26 后台保活的移植笔记（**保留**，仍有效） |

`docs/` 里还有 5 篇 2026-10-31～11-02 的文档（`SWIFT-DSH-1TO1-DESIGN.md`、`SWIFT-UI-ON-DEVICE-DSH.md`、`UI-DESIGN-FROM-DATA.md`、`REVIEW-AND-PLAN-v3.md`、`ios26-dsh-host-selection.md`）—— 它们是**为线 B（`D:\AI\dsh-swift`）写的设计与评审**，不是 mini-dsh 的现状文档。读它们时先看抬头。

---

## §9 一句话

**改动前后都跑那三条闸；涉及构建就跑 m5 的两条 xcodebuild；涉及设备就用 `ios-mcp`。**
任何「我觉得没问题」的判断，都要换成一条能打印出判据行的命令。
