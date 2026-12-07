# 文档索引

> 最后更新：2026-12-08 · 依据 `OpenMinis-iOS26@33639ca`（`main`）/ `OpenMinis-iOS15@cd2519b`（`ios15`）
>
> 读任何一篇之前先看这张表。标「线 B」的是给另一个项目 `D:\AI\dsh-swift` 写的，不是本项目的现状文档。

## 现行文档（先读这四篇）

| 文档 | 讲什么 | 什么时候读 | 行数 |
|---|---|---|---|
| [PROJECT-STATE.md](PROJECT-STATE.md) | 项目现状：两条产品线并存、目录地图、代码规模、能做什么/不能做什么、已知缺陷、发布策略、许可 | **第一天必读**。想知道「这项目现在是什么样」 | 1,096 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 两条执行路径（本机内核 / 远程宿主）怎么在同一个 UI 汇合；DSH 移植层按子系统分组；数据模型对照；**9 条不变量** | 动手改代码前。想懂「为什么远程和本地能共用一套 UI」 | 232 |
| [REMOTE-STREAMING.md](REMOTE-STREAMING.md) | 远程链路全解：**32 个端点**（25 条字面路径 + 6 条动态段 + 1 条 WebSocket）、SSE 帧格式、鉴权与吊销（三段判据）、游标不变量、怎么调试、隐私硬规矩 | 改远程那块、排障、做吊销演练时 | 591 |
| [DEVELOPMENT-GUIDE.md](DEVELOPMENT-GUIDE.md) | 操作手册：环境准备（**m5，不是 m2**）、7 条硬规矩、验证判据（含 2026-12-08 实跑输出）、构建 IPA 全流程、11 类常见故障 | **干活时开着** | 330 |

## 调研与决策

| 文档 | 讲什么 | 结论 |
|---|---|---|
| [UPSTREAM-DELTA.md](UPSTREAM-DELTA.md) | 上游两个项目现在到哪一版；每个变更走 **A 直接引入 / B 写转接层 / C 只能重写** 哪条路；三条路线（跟随上游 / 迁到 dsh-swift / 混合）的成本对比；**16 条旧文档矛盾** | 推荐 **(A) 跟随 + (C) 有限混合**；附 4 条切换触发条件 |
| [LINUX-ON-DEVICE-STUDY.md](LINUX-ON-DEVICE-STUDY.md) | 能不能把 iSH 换成完整 Linux 从而直接跑 DSH（Kernarium 等） | **不能**换层；留在 iSH 是「有条件能但跑不了一轮」；**痛点已由远程模式解决** |

## 验收与移植笔记（保留在 `verify/`）

| 文档 | 讲什么 |
|---|---|
| `verify/ACCEPTANCE-MATRIX.md` | 52+ 条 claim 的验收矩阵（verified / unverified / failed） |
| `verify/PORT-NOTES.md` | iOS 26 后台保活（`BGContinuedProcessingTask`）移植笔记：搬了什么、四项显式未搬 |
| `verify/DSH-REMOTE-PROTOCOL-V2.md` | 协议 v2 的历史设计稿。**主体仍成立**，但判据已换（见 REMOTE-STREAMING §3.3） |
| `verify/REVOKE-QUIET-WINDOW.md` | 吊销演练判据的进化（v1 假绿 → v2 语义错 → v3 三段） |
| `verify/HOST-CLIENT-INVARIANTS.md` | 宿主/客户端不变量清单 |
| `verify/DSH-REMOTE-TEAM-CONTRACT.md` | team spawn/message/interrupt 的契约 |
| `verify/REMOTE-UI-NOTES.md` | 远程 UI 的实现笔记 |
| `verify/REMOTE-BRIDGE-DEPLOY.md` | 桥的部署笔记（含 CI 部分，与 DSH 桥无关的那半属另一条线） |

## 线 B（`D:\AI\dsh-swift`）的设计文档 —— **不是本项目现状**

这五篇写于 2026-10-31 ～ 11-02，抬头都写着「现状以 `D:\AI\dsh-swift\docs\PROGRESS.md` 为准」。它们是为**从零重写的姊妹项目**做的设计与评审，留在 `docs/` 是因为其中的协议分析与实测数据对本项目同样有参考价值。

| 文档 | 讲什么 |
|---|---|
| `SWIFT-DSH-1TO1-DESIGN.md` | 1:1 复刻方案 v2（含一段独立审计的 REJECT 结论与处置） |
| `SWIFT-UI-ON-DEVICE-DSH.md` | 设备 UI 在 DSH 上的形态设计 |
| `UI-DESIGN-FROM-DATA.md` | 由真实会话数据驱动的 UI 设计（九步装配；第 7 步已被数据推翻） |
| `REVIEW-AND-PLAN-v3.md` | 对 v2 的设计评审与修订开发计划 |
| `ios26-dsh-host-selection.md` | 宿主选择与 iOS 26 相关决策 |

## 归档

`verify/archive/` 里有 28 篇已过时的文档（`RESULTS*`、`HANDOVER*`、`PLAN.md`、`AGENT-*PROMPT.md`、`UI-OVERLAP-DIAGNOSIS.md`、`UPSTREAM-1.15-REVIEW.md`、`BACKGROUND-BOOST-OFFICIAL-DIFF.md`、`REMOTE-BEFORE-AFTER.md` 等）。每篇首行都有归档标记与指向。

它们**没被删**：里面有些是一次性实验的原始记录与实测数字，追溯时需要。但**别拿它们当现状**。
