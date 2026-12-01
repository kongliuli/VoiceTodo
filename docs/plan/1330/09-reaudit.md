# 1330 · 复审计（2026-09-15）

> **触发**：用户「重新读取当前的源码和内容，给出更新的分析」。
> **方法**：以工作区事实为准（`git log` / `git status` + 逐文件 mtime），再对 [08-open-gaps.md](08-open-gaps.md) 与 [page-optimization-review.md](../page-optimization-review.md) 的关键结论做**代码级复核**（`git grep` 只扫已跟踪文件 + 定点 Read）。
> **口径**：只写查证得到的结论；查不到的写「未验证」，不推断。

---

## 0. 结论先行

1. **代码自 2026-09-14 15:42 起零改动**，全仓最新文件即 `dist/VoiceTodo-1.1.apk`；工作区干净（仅 `.workbuddy/memory/` 有未提交变更）。**本轮"更新"不是新功能，而是文档与代码的一致性问题。**
2. 复核出 **1 个新缺口**（N1：计时预设的「末组休息」约定与其余三条入口不一致）——**任何文档都没记过**。
3. 复核出 **5 处文档漂移**：`README.md` 1 处、`08-open-gaps.md` 3 处、`page-optimization-review.md` 1 处（该文 P0-A / P0-C-2 / P0-D 已被实现覆盖，却无失效标注）。
4. 08 的开放项判定基本成立：**B1 / B2 / B3 / C8 / C9 / C10 六项确认为真开**，无虚报。
5. 最大未知仍是 **E：v1.1 真机验证**——代码层无法判定，必须人上机。

---

## 1. 事实基线

| 项 | 值 | 来源 |
|---|---|---|
| HEAD | `1499e1d` build: 打包 v1.1 APK | `git log` |
| 分支 / 远端 | `master` ↔ `origin/master` 同步，工作区干净 | `git status` |
| 最近一次文件改动 | 2026-09-14 15:42（`dist/VoiceTodo-1.1.apk`） | 全仓 mtime 扫描 |
| 版本号 | `ApplicationDisplayVersion=1.1` / `ApplicationVersion=2` | `VoiceTodo.Maui.csproj:19-20` |
| sln 项目 | **4 个**：Core、Maui、SelfCheck（+ 2 个解决方案文件夹） | `VoiceTodo.sln` |
| AppResources | **249 键 × 3 处完全同步**（`.cs` / `.resx` / `.zh.resx`），零漂移 | 三文件键集合比对 |
| 提交总数 | 5（9831f56 → 1499e1d，全部 2026-09-14） | `git log` |

> 资源键同步是**实测通过**的：`.cs` 抽出 250 个 `public static string` 成员，第 250 个是 `Get` 辅助方法，**不是**键；去重后 249 = `.resx` = `.zh.resx`，双向差集为空。

---

## 2. 新缺口

### N1 · 计时「末组是否休息」四条入口不一致【新发现，未见于任何文档】

**现象**：同一个名义参数（如 20 秒 / 10 秒 / 8 组），从不同入口启动会得到**不同的总时长**。

| 入口 | 构造方式 | rest 的 `Rounds` | 20/10×8 实际段数 | 总时长 |
|---|---|---|---|---|
| 3 个预设 chip（Tabata 20/10×8、HIIT 30/15×8、Circuit 45/15×6） | `TimerPage.Preset(workSec, restSec, rounds)` | **= rounds（末组也休息）** | 8 work + **8** rest | **240 s** |
| 间歇编辑器 | `TrainingPlan` + `Expand()`，默认 `RestAfterLastRound=false` | `= Rounds - 1` | 8 work + **7** rest | **230 s** |
| 语音口令 | `RuleBasedIntentParser` → `cmd.Phases = plan.Expand()` | `= Rounds - 1` | 8 work + 7 rest | 230 s |
| 「最近使用」重开 | `item.Plan.Expand()` | `= Rounds - 1` | 8 work + 7 rest | 230 s |

**证据**
- `src/VoiceTodo.Maui/Pages/TimerPage.xaml.cs:198-202` — `Preset()` 把 work 与 rest 的 `Rounds` **都**设为 `rounds`
- `src/VoiceTodo.Maui/Pages/TimerPage.xaml.cs:151-157` — 三个 chip 的实参：`Preset(20,10,8)` / `Preset(30,15,8)` / `Preset(45,15,6)`
- `src/VoiceTodo.Core/Models/TrainingPlan.cs:50-52` — `restRounds = RestAfterLastRound ? Rounds : Rounds - 1`
- `src/VoiceTodo.Maui/Pages/TimerEditorPage.xaml.cs:40` — `private bool _restLast;`（注释即「默认关」）
- `src/VoiceTodo.Maui/Pages/TimerEditorPage.xaml.cs:436` — 编辑器总时长公式 `_rounds*_workSec + (_rounds-1+(_restLast?1:0))*_restSec`，与 `TrainingPlan.TotalDuration` 一致
- `src/VoiceTodo.Core/Services/RuleBasedIntentParser.cs:99` — `cmd.Phases = plan.Expand(); // 兼容旧消费方`

**后果**：`Flatten()` 用 `maxRounds = phases.Max(p => p.Rounds)` 展开（`TimerPage.xaml.cs:888-895`），两条约定都能跑通，所以**不会报错、只会静静差 10 秒**——属于"同一个训练换个入口就不一样"的静默不一致。这正是 `page-optimization-review.md` §P0-C 验收条件「语音、编辑器、最近使用启动同一计划，轮次、阶段、总时长一致」的**残留项**（当时只修了"最近使用丢结构"和"轮次只读首段"）。

**修法（二选一，需先定产品口径）**
- **A**：承认"末组不休息"为准 → 把 `Preset()` 的 rest 改为 `rounds - 1`；
- **B**：承认"末组也休息"为准（Tabata 经典 4:00 含末段休息）→ 让 `TrainingPlan` 默认 `RestAfterLastRound=true`，编辑器开关保留。

无论选哪个，**四条入口应共用同一个构造器**（建议新增 `TrainingPlan.Build(...)`，`Preset` 也走它），否则第五个入口还会再分叉一次。

> 影响面小（1 个函数），但属"用户可感知的正确性"，建议随下一轮一起收掉。

---

## 3. 文档漂移（5 处）

| # | 位置 | 文档现文 | 代码实际 | 建议 |
|---|---|---|---|---|
| P1 | `README.md:41` | 「回归自检…**未加入 sln**，单独运行」 | SelfCheck **已在** `VoiceTodo.sln`（提交 `a4a66d7`） | 删掉"未加入 sln"，改为"已纳入解决方案" |
| P2 | `08-open-gaps.md:63`（§D 表） | 仍列「**D1 非 git 仓库**」为开放项 | 同文件 :4 已写「D1 已解决」；仓库已 init + 推送 | 从 §D 表删除该行（或标 ✅） |
| P3 | `08-open-gaps.md` §A 表 | 只有 **A5** 有 ✅ 标记 | §F 与 §G 均声明 A1–A5 **全部完成** | 给 A1–A4 补 ✅，与 §F/§G 对齐 |
| P4 | `08-open-gaps.md:52` | 无障碍「`SemanticProperties` **0 处**」 | 实际 **2 处**：`ListsPage.xaml.cs:58`（AddBtn）、`TimerEditorPage.xaml.cs:74`（SaveTplBtn） | 改为「2 处（均为 C4/C5 新增的按钮描述），覆盖率仍不达标」 |
| P5 | `page-optimization-review.md`（09-11） | P0-A / P0-C-2 / P0-D 以「静态事实」陈述为**开放** | 三项**均已被实现覆盖**（见 §5） | 顶部加过期横幅，指向本文 §5；否则后来者会照抄 09-11 结论重做 |

> 另：根目录残留 `build_out.log`（24.6 KB，09-14 11:46，内容是 Wave 2 前的中间构建，42 警告 / 0 错误）。已被 `.gitignore` 的 `*.log` 挡住不入库，但属无用残留，建议删除（与 09-14 删 `src/VoiceTodo.Maui/build.log` 同一处理）。

---

## 4. 复核确认仍开（代码级证据）

| # | 项 | 复核证据 |
|---|---|---|
| B1 | 无麦克风类型 FGS | `TimerForegroundService.cs:43` 只注册 `ForegroundService.TypeSpecialUse`；`:13` 注释自述「麦克风 FGS 属 DEV-06 常驻会话」；`:44` 的 `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` 亦为计时用途。Manifest 只声明 `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_SPECIAL_USE`（`:10-11`），**无 `FOREGROUND_SERVICE_MICROPHONE`** |
| B2 | 无会话常驻通知 | 现有 FGS 通知属计时：`NotificationId = 4701`、`ChannelId = "voicetodo_timer"`（`TimerForegroundService.cs:47-48`）；会话侧无对应通知与停止入口 |
| B3 | 无全局会话状态条 | `VoiceSessionController` 是 `static class`（`VoiceSessionController.cs:15`），全仓**只有 `VoiceCapturePage` 读写**（108-114 / 315-321 / 407 / 1005 / 1019 / 1070），**无任何 UI 订阅状态变化** |
| C8 | 多计时并行 | `RunningTimerHub._current` 为单一静态快照（`RunningTimerHub.cs:48-57`）；`MainViewModel.cs:125,156` 直接算 `RunningCount = Current is null ? 0 : 1` |
| C9 | 无障碍 | `SemanticProperties` 全仓 **2 处**（见 P4）；字号自适应仍 0 处 |
| C10 | i18n 未收口 | `AppShell.xaml:19/23/27` 仍硬编码 `Title="今天" / "清单" / "计时"`（已逐行复核） |

> 08 的 B/C 判定**无虚报**，可继续作为待办依据。

---

## 5. 复核确认已闭合（推翻 09-11 复核报告的旧结论）

| 项 | 09-11 报告的"静态事实" | 当前代码实际 | 证据 |
|---|---|---|---|
| **P0-A** 保存 ≠ 安排提醒 | 三个确认入口**直接调仓库**，只读写 JSON，不调通知服务 | **已闭合**。四条保存入口全部改走 `ITodoChangeDispatcher`：`VoiceCapturePage.xaml.cs:936`、`TextAddPage.xaml.cs:423`、`TaskEditorPage.xaml.cs:321-322`、`ListsPage.xaml.cs:244`（撤销）→ `CreateAsync`/`RescheduleAsync` → `ScheduleTodoAsync` | `TodoChangeDispatcher.cs:26-37,126` |
| **P0-A 附带**：提醒结果不可分辨 | — | **已闭合**。返回 `TodoChangeResult(Saved, ReminderScheduled, ReminderMessage)`，明确区分「已保存但无提醒时刻 / 时刻已过去 / 平台不支持定时 / 调度异常」，**保存永不回滚** | `TodoChangeDispatcher.cs:104-140` |
| **P0-A 附带**：通知 ID 错位 | — | **已闭合**。`item.NotificationIds` 清空 → 由调度器回填实际槽位 → `UpdateTodoAsync` 持久化 | `TodoChangeDispatcher.cs:108,137` |
| **P0-A 附带**：Windows 谎报成功 | — | **已闭合**。`SupportsFutureScheduling=false` 时**不排也不谎报**，改为明示「到点需打开应用」 | `TodoChangeDispatcher.cs:119-123` |
| **P0-C-2** 最近使用丢间歇结构 | `OnRecentStart` 只用总 `Duration` 造普通倒计时 | **已闭合**。三级降级：`item.Plan.Expand()` → `item.Phases` → 才退化为普通倒计时 | `TimerPage.xaml.cs:217-231` |
| **P0-D** 存储失败伪装成"没有任务" | 加载异常**直接返回空 `Store`**；保存用 `File.Create` 重写原文件 | **已闭合**。① 读取失败**绝不返回空库**，先落 `.corrupt-<时间戳>` 副本留证，再抛 `StorageException`；② 写入走同目录 `.tmp` + `File.Move(overwrite)` 原子替换，失败不静默 | `TodoRepository.cs:40-68`（读）、`:71-89`（写） |

> 结论：`page-optimization-review.md` 的三条 P0「静态事实」**已全部失效**，该文档需要过期标注（见 P5）。

---

## 6. 本轮未验证 / 待人工确认

| 项 | 为什么本轮无法判定 |
|---|---|
| **E · v1.1 真机验证** | 代码层无痕迹。08 明确记录「全部改动只过编译器，一次真机运行都没有」。**这是当前第一优先级，且只有人能关** |
| D2 · 非随包模型（`PackInBuild=false` 的英文 tiny/base） | 需在设备上切模型看是否静默失败 |
| B 组实机行为（FGS 保活、锁屏时长、清后台恢复） | 平台行为，需真机 |
| C9 触控命中区（48dp） | 需在 320/360/390dp 与 200% 字号下实测 |
| C7 静默时段顺延语义 | 逻辑与单测层一致，真机通知行为未验 |

---

## 7. 建议下一步

1. **E · 上机验证（最高优先）**：装 `dist/VoiceTodo-1.1.apk`，按 `page-optimization-review.md` §8 的 10 条最小验收清单跑一遍，重点是 A1 通知权限（拒绝后仍能存文字待办）、C3 再次开始、C6 日期预填、C7 静默顺延。
2. **文档收口（P1–P5 + N1 记账）**：本轮 5 处漂移 + 1 个新缺口写进 `08`，成本极低。
3. **N1 修（1 个函数）**：先定"末组休息"产品口径，再统一四条入口的构造器。
4. 之后按原序：C-3 多计时 / D-2 模型说明 → **B 组常驻会话外围**（产品主方向，工作量最大）。
