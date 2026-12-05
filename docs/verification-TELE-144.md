# TELE-144 实际验证报告：iOS 模拟器实测 / 仿真调试方法 / 优化点

- 任务：TELE-144「实际验证」（诊断/验证类，**不改产品代码**）
- 执行日期：2026-12-05
- 执行环境：本机 macOS 27.2.1（arm64），`workdir/SmartBud` 检出分支 `agent/百炼/TELE-144-ios-simulator-verification`
- 报告口径：逐条按「结论 → 证据 → 未运行/未验证 → 下一步」写；**未实测项逐条列风险，不写「风险：无」**；未跑的检查写「未运行」。

> **一句话结论**：本机只有 CommandLineTools，**没有 Xcode、没有任何 iOS 模拟器 runtime、没有 `simctl`**，因此验收标准第 2、3 条要求的「构建/启动 app、在模拟器上逐条实测核心路径」在本机无法完成，均记为「未实测/未通过」。本机实际完成的是：第 1 条环境证据（含真实命令输出）、第 4 条可复现仿真调试方法（基于仓库代码与标准工具整理，**本机未能执行验证**）、第 5 条优化建议（含 1 个本机复现的工具链问题 + 静态走查候选）、第 6 条本报告。另附带跑了 3 项不依赖 Xcode 的离线闸门，作为本机可实测的证据。

---

## 0. 版本口径澄清（重要）

任务原话「模拟在 ios27.2 上面的实际行为」。核对仓库代码后：

- 工程按 **iOS 26 / Xcode 26.x** 维护，`IPHONEOS_DEPLOYMENT_TARGET = 26.0`（`app/SmartBud.xcodeproj/project.pbxproj:2353` 等多处），`LastUpgradeCheck = 2660`（Xcode 26.6，`:1566`），`SWIFT_VERSION = 6.0`；`docs/engineering.md` §环境要求 明确写「Xcode 26.x … 必须带 iOS 26 SDK」「模拟器 iPhone 16」，`README.md:54-56` 写「macOS 15+ / Xcode 26.x / iOS 26.0+」。
- 本机 `sw_vers` 的 `27.2.1` 是 **macOS** 版本（`ProductVersion: 27.2.1`），不是 iOS；不存在「iOS 27.2」这个 runtime。
- 「最接近的可用 runtime」在本机也**不存在**：本机安装的模拟器 runtime 数量为 0（`xcrun simctl` 不可用、`CoreSimulator` 目录不存在、无任何 `.simruntime`）。所以没有「用略低版本 runtime 替代跑一遍」的可能。

---

## 1. 验收标准逐条核对

### 标准 1 · 环境证据（Xcode 版本 / 可用 runtime）

**结论**：本机**无完整 Xcode、无 iOS 27.2 runtime、无任何模拟器 runtime**。真实命令输出见证据。按标准第 1 条，缺 runtime 时逐条给命令输出与替代方案，不把未实测写成通过。

**证据**（本机实测，`2026-12-05`）：

```
$ xcodebuild -version
xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance   (EXIT 1)

$ xcodebuild -showsdks
xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance   (EXIT 1)

$ xcrun simctl list devices
xcrun: error: unable to find utility "simctl", not a developer tool or in PATH   (EXIT 72)

$ xcrun simctl list runtimes
xcrun: error: unable to find utility "simctl", not a developer tool or in PATH   (EXIT 72)

$ xcrun --sdk iphonesimulator --find simctl
xcrun: error: SDK "iphonesimulator" cannot be located
xcrun: error: unable to find utility "simctl", not a developer tool or in PATH   (EXIT 72)

$ xcode-select -p
/Library/Developer/CommandLineTools

$ sw_vers
ProductName: macOS / ProductVersion: 27.2.1 / BuildVersion: 26B131

$ swift --version
swift-driver version: 1.168.6 Apple Swift version 6.4.2 (swiftlang-6.4.2.1.9 clang-2100.4.1.1)
Target: arm64-apple-macosx27.2.0
```

补充核实（均无）：

```
$ ls -d /Applications/Xcode*.app        -> No such file or directory
$ mdfind "kMDItemCFBundleIdentifier == 'com.apple.dt.Xcode'"   -> (空)
$ ls ~/Library/Developer/CoreSimulator/ -> No such file or directory
$ ls /Library/Developer/CoreSimulator/Volumes/ -> No such file or directory
$ find /Library/Developer/CoreSimulator /Applications -name '*.simruntime' -> (空)
$ ls /Library/Developer/   -> 仅 CommandLineTools/
```

可用工具：`/usr/bin/swift`、`/usr/bin/swiftc`、`/usr/bin/clang`（CommandLineTools，Swift 6.4.2）、`python3 3.14.10`、`flock`、`gh 2.106.1`。

**替代方案**：本机没有可替代的 runtime。可行替代是换一台带 **Xcode 26.x + iOS 26 SDK** 的 Mac（或 GitHub Actions `macos-15` runner，`docs/engineering.md` §CI 写明其镜像自带 Xcode 26.x），在该环境按第 4 节步骤补做第 2、3 条实测。

**未运行/未验证**：`xcodebuild -showsdks` 的成功输出、任何 `iOS 26.x` runtime 版本号、`xcrun simctl list devices` 的设备清单——本机均无法产出（命令报错或工具缺失）。

**下一步**：由统筹/验收在带 Xcode 的 Mac 或 macOS CI runner 上补跑第 1 条的完整输出，并用该环境完成第 2、3 条。

---

### 标准 2 · 构建与启动（SmartBud scheme / 模拟器）

**结论**：**未通过（本机无法构建/启动）**。不得写成通过。

**证据**：按 `docs/engineering.md` §构建 的原命令执行：

```
$ xcodebuild build -project app/SmartBud.xcodeproj -scheme SmartBud \
    -destination 'platform=iOS Simulator,name=iPhone 16'
xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance   (EXIT 1)
```

`open app/SmartBud.xcodeproj` 也无法打开：本机无注册 `.xcodeproj` 的 Xcode.app（`/Applications` 下无 Xcode/Simulator app）。**无构建成功结果、无启动截图**。

**未运行/未验证**：
- 构建成功日志、app 在模拟器启动、启动截图——全部未实测。
- 风险：无法确认当前 `main` 在 iOS 26 模拟器上能否编译通过、SwiftData/CloudKit/WidgetKit 在模拟器的启动行为、签名与 App Group 可达性回退（`SwiftDataCore.makeContainer` 的降级链）是否正常。

**下一步**：在带 Xcode 26.x 的 Mac 上跑 `xcodebuild build -project app/SmartBud.xcodeproj -scheme SmartBud -destination 'platform=iOS Simulator,name=iPhone 16'`，保存构建日志与启动截图；本任务不改代码。

---

### 标准 3 · 核心路径逐条实测

**结论**：7 条核心路径**全部未实测**（无模拟器）。逐条列风险，不写「通过」。下表给出「应在哪测、用什么断言」的可核对锚点，供有 Xcode 的环境照做；锚点来自 `docs/engineering.md`、`docs/qa-checklist.md` 与源码，均非本机实测结果。

| 核心路径 | 可核对锚点（他人照做用） | 本机 | 风险（未实测） |
|---|---|---|---|
| 一句话记一笔（智能记账） | 冒烟用例 `testSmartEntryOpensAndCancels`；解析层 `Services/Parsing/SmartEntryParsing.swift`（Foundation-only，可由离线逻辑 harness 覆盖） | 未实测 | 口语/金额/方向/分类解析在模拟器输入链路（NaturalLanguage 商户抽取）未经端到端验证 |
| 票据截图记一笔 | `ProFeature.batchRecognition` 批量票据识别、票据附件 `Logic/ReceiptAttachment.swift`、`Services/ReceiptAttachmentSync.swift`；人工清单 `docs/qa-checklist.md` | 未实测 | 相册/相机权限、识别、附件写入与 iCloud 同步（`attachmentLogger`）未验证 |
| 流水 | `Views/LogView.swift`、`Views/HomeView.swift`；UI 冒烟 `testCreateExpenseThenUndoDelete`、`testEditingAmountUpdatesRow` | 未实测 | 列表滚动、滑删撤销、筛选/搜索在真模拟器手感未验证 |
| 统计 | `ViewModels/InsightsViewModel.swift:108` `bookScopedTransactions()`、`ViewModels/InsightsViewModel+Log.swift` 各 refresh；E2E `testA1_addExpense_updatesStats` | 未实测 | 统计卡、折线/柱图、日历日桶数字一致性未实测（见第 5 节性能候选） |
| 预算 | `Logic/BudgetLogic.swift`、`Views/BudgetView.swift`；E2E `testA9_budgetRemaining_dropsThenGoesOver` | 未实测 | 预算剩余/超额符号、周期切换未实测 |
| 多账本 | `Views/Settings/SettingsView.swift`、`Views/HomeView.swift`；人工 M15/M16/M17（`docs/qa-checklist.md`） | 未实测 | 账本切换/复制/归档、跨账本数字一致性、Widget 同步未实测 |
| CSV 样例导入 | `app/smartbud/sample.csv`；`-importSample` 钩子 `Views/ImportDataView.swift:234-243`（DEBUG 下用 bundle 内 sample.csv 走到预览步）；UI 冒烟 `testImportPreviewThenCancel` | 未实测 | 预览/返回/取消链路、真实文件选择器在模拟器未实测 |

**证据**：上表锚点均可在仓库中定位；`sample.csv` 头部本机核对为 `Date,Note,Amount,Category,Type` 等列。`SmartBudUITests.swift:30-57` 的 `launch()` 用 `-skipIntro -importSample -freshStore -skipReviewPrompt` 启动，是「一条用例一个干净库」的标准做法。

**未运行/未验证**：全部 7 条路径的模拟器截图、命令输出、通过/异常标注——**均未产出**。XCUITest 34 条（8 smoke + 26 E2E）、`performAccessibilityAudit`、`performAccessibilityAudit` 相关审计均**未运行**（需 macOS CI，见 `docs/engineering.md` §运行机约束）。

**下一步**：由验收在带 Xcode 的 Mac 上，用 `SmartBudUITests` 分片 + 人工清单 M1–M19 逐条补证据；本任务不改代码。

---

### 标准 4 · 可复现的仿真调试方法

**结论**：整理出一套基于仓库 DEBUG 钩子、`simctl`、`smartbud://` 深链、断点与 `OSLog` 日志抓取的可复现步骤（命令 + 代码 `路径:行号`）。**注意：以下步骤本机未能执行验证**（无 Xcode/模拟器），需在带 Xcode 26.x 的 Mac 上照做并补截图/日志；其中 DEBUG 启动参数与深链是仓库既有、已被 `SmartBudUITests` 使用的机制，方法本身有代码依据。

**证据（命令与锚点）**：

前置（缺一不可，来自 `docs/engineering.md` §环境要求）：Xcode 26.x + iOS 26 SDK、iPhone 16 模拟器、`sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`。

```bash
# 1) 列出设备与可用 runtime（本机此步即失败，证据见标准 1）
xcrun simctl list devices
xcrun simctl list runtimes

# 2) 启动一台模拟器
xcrun simctl boot "iPhone 16"
xcrun simctl bootstatus "iPhone 16" -b     # 等启动完成

# 3) 用 DEBUG 钩子构建并装到模拟器（一条用例一个干净内存库，跳过欢迎/评分弹窗）
xcodebuild build \
  -project app/SmartBud.xcodeproj -scheme SmartBud \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -derivedDataPath /tmp/SmartBudDD
xcrun simctl install booted /tmp/SmartBudDD/Build/Products/Debug-iphonesimulator/SmartBud.app

# 4) 带启动参数启动（参数表见下），或直接用 XCUITest 的 launch()（SmartBudUITests.swift:30-57）
xcrun simctl launch booted com.iorest.smartbud \
  -skipIntro -importSample -freshStore -skipReviewPrompt

# 5) 用深链驱动「记一笔 / 切 Tab / 搜索」（docs/url-scheme.md；系统可能弹一次"在 SmartBud 中打开？"确认）
xcrun simctl openurl booted 'smartbud://add?amount=12.5&type=expense&category=餐饮&note=午饭'
xcrun simctl openurl booted 'smartbud://open?tab=insights'
xcrun simctl openurl booted 'smartbud://search?q=咖啡'

# 6) 截图 / 抓日志 / 看结果包
xcrun simctl io booted screenshot /tmp/shot.png
xcrun simctl spawn booted log stream --level debug \
  --predicate 'subsystem == "com.iorest.smartbud"'
xcrun simctl terminate booted com.iorest.smartbud
open TestResults.xcresult        # -resultBundlePath 产出
```

DEBUG 启动参数 / 环境变量 → 代码 `路径:行号`（`#if DEBUG` 生效，Release 不变）：

| 钩子 | 作用 | 代码位置 |
|---|---|---|
| `-skipIntro` | 跳过两页欢迎流程 | `ContentViewModel.swift:73`（`bootstrap`） |
| `-freshStore` | 每次启动一个空内存 store，不弹降级条 | `SwiftDataCore.swift:143-144`（`freshMemoryContainer`） |
| `-memoryStore` | 故意报降级、验「不会保存」横幅 | `SwiftDataCore.swift:151-153` |
| `-importSample` | 导入向导直接用 bundle 内 `sample.csv` 到预览步 | `ImportDataView.swift:234-243`（`onAppear`） |
| `-skipReviewPrompt` | 不弹 App Store 评分面板 | `ReviewRequester.swift:76` |
| `-qaResetSettings` / `-qaAppLanguage` / `-qaNotificationsOn` / `-qaSeedRates` | 固定设置基线、种汇率 | `SmartBudApp.swift:41-66`（`init`） |
| `-openPro` | 直接打开 Pro 页 | `SettingsView.swift:367` |
| `-proEnforced` | 强制 Pro 闸门 | `SubscriptionManager.swift:63` |
| env `START_TAB` / `START_CREATE` | 首屏落到指定 Tab / 直接开记账 | `HomeView.swift:119` / `:435` |
| env `FORCE_FALLBACK` | 强制存储降级路径 | `ContentView.swift:86` |

断点建议（配合第 5、6 步）：
- `DeepLinkRequest.init?`（`Utilities/DeepLink.swift:35-72`）——深链解析；
- `HomeView.handleDeepLink` / `requestNewTransaction`（`Views/HomeView+DeepLink.swift:38`、`Views/HomeView.swift`）——`add` 写账与锁屏拒绝（`app_locked`）；
- `ContentViewModel.bootstrap`（`ContentViewModel.swift:60`）——首启默认值与货币 pin；
- `DataRepository.makeContainer`（`SwiftDataCore.swift:168`）——App Group / 内存 store 降级链；
- `ImportDataView.processCSV`（`Views/ImportDataView.swift`）——CSV 解析预览。

日志抓取：app 用 `OSLog` 的 `Logger(subsystem: "com.iorest.smartbud", ...)`，见 `SwiftDataCore.swift:8`（`category: data`）、`DataRefreshCenter.swift:17`（`sync`）、`ReceiptAttachmentSync.swift:20`（附件）；统一用上面的 `log stream --predicate 'subsystem == "com.iorest.smartbud"'` 抓取。深链 scheme 注册在 `app/smartbud/Info.plist:26-35`。

**未运行/未验证**：以上 `xcrun simctl` / `xcodebuild` / `log stream` 命令**本机全部未执行成功**（工具缺失，见标准 1、2）；截图 `/tmp/shot.png`、`TestResults.xcresult`、断点命中、日志流均**未产出**。方法为代码/文档整理的「可照做步骤」，非本机实测结论。

**下一步**：在带 Xcode 的 Mac 上逐步执行并逐条补输出/截图，回填到本报告。

---

### 标准 5 · 优化点（基于实测 / 附证据）

**结论**：因无模拟器，**无法产出「基于运行时实测」的性能/行为优化结论**。本机实际复现到 **1 个工具链问题**（真实编译失败，属实测），另列 **2 项静态走查候选**（`推测`，未经实测，需 Instruments 复测确认）。按标准第 5 条，凡需改代码/脚本的项**只列建议、建议由统筹另开任务并按风险规则定档，本任务不直接改**。

**证据与条目**：

**O1（实测·工具链）`scripts/linux-tests.sh` 无法在 macOS CommandLineTools 环境运行。**
- 证据（本机实测输出）：
```
$ scripts/linux-tests.sh
... CurrencyConversion.swift:100:62: error: type 'UserDefaults' has no member 'appGroup'
... ExportSchema.swift:132:55:    error: type 'UserDefaults' has no member 'appGroup'
error: Build failed   (EXIT 1)
```
- 根因（代码定位）：`app/smartbud/Logic/CurrencyConversion.swift:100` 与 `app/smartbud/Services/ExportSchema.swift:132` 的默认参数 `UserDefaults = .appGroup`，其定义在 `app/smartbud/Utilities/AppLanguage.swift:21`（`extension UserDefaults { static let appGroup }`）。该文件因依赖 Apple-only Foundation 被排除在 `linux-tests.sh` 的 `app_sources` 外；harness 用 `scripts/linux-tests/LinuxShims.swift:18` 的 `#if !canImport(Darwin)` 块补 `.appGroup`/`appLocale`，但 macOS 下 Darwin 可导入 → 该 shim 被编译掉 → 符号缺失。即该脚本是 **Linux-only** 设计（`docs/engineering.md` §Linux 逻辑测试 亦写明「Requires a Swift toolchain for Linux」），在 macOS CLT 下不可移植。
- 建议（需改脚本，另开任务）：把 `.appGroup` / `appLocale` 等抽到一个被 `app_sources` 包含的 Foundation-only 文件，或让 shim 在 Darwin 下也生效，使 Mac 无需完整 Xcode 也能跑离线逻辑层测试。
- 风险/未验证：本机未验证 Linux 上是否如文档所述「95 tests in 12 suites passed」；仅确认 macOS CLT 下编译失败。

**O2（推测·静态走查，未实测）统计折线/净值曲线存在按「日期桶 × 全量账目」重复扫描。**
- 证据（代码）：`ViewModels/InsightsViewModel+Log.swift:150-165`（`getLogLineGraphDataNet`）与 `:168-185`（`getLogLineGraphData`）先取 `bookScopedTransactions()`（定义 `ViewModels/InsightsViewModel.swift:108`），再 `dates.map { ... all.filter { 落在桶内 } }`，即每个日期桶都重新过滤整份账目，复杂度约 O(桶数 × 账目数)；`refresh()`（`:12`）还会分别触发 `refreshSummary` / `refreshLineGraph` 各自再取一次全量。
- 建议（需改产品代码，另开任务）：单次 refresh 内把已排序/已按账本过滤的数组复用，桶聚合改一次线性归并或谓词下推到 SwiftData 查询。
- 风险/未验证：**纯静态代码走查，未做 Instruments/Time Profiler 实测**，账目量小或桶数少时可能无明显影响，是否值得改需实测数据量与热点后定级，不能直接当作已确认的性能缺陷。

**O3（推测·静态走查，未实测）文档数字滞后。**
- 证据：`docs/engineering.md` §离线语法检查 写「230 个文件约 8 秒」，本机 `check-syntax.sh` 实测输出 `Parsing 268 Swift file(s)`（标准 1 附带的离线检查，见下）；`README.md:86` 写「382 tests in 61 suites at 2026-11-26」，属快照。
- 建议（文档订正，另开任务或顺带）：数字为时点快照，建议标注「截至 YYYY-MM-DD」或由 CI 生成，避免读者误当契约。
- 风险/未验证：低（仅文档），本任务不订正（保持改动原子）。

**未运行/未验证**：Instruments Time Profiler、模拟器上的帧率/内存/启动耗时、大账本（1 万条，人工 M13）压测——全部未运行。O2/O3 为「推测」，不是实测优化结论。

**下一步**：统筹按风险规则为 O1（脚本，低）、O2（产品代码，需评估为跨模块/高）另开任务；O2 改前必须先在带 Xcode 的环境用 Instruments 复测确认热点。

---

### 标准 6 · 报告格式

**结论**：本报告即交付物，逐条按「结论 → 证据 → 未运行/未验证 → 下一步」书写；未实测项（标准 2、3，以及标准 4 的命令执行）逐条列风险，未写「风险：无」。

**证据**：本文件全文；真实命令输出见标准 1、2、5(O1) 与下方「附：本机实测的离线闸门」。

**未运行/未验证**：Xcode 构建、模拟器启动、全部核心路径、XCUITest、可访问性审计、Instruments —— 均标「未运行/未实测」。

**下一步**：见各条「下一步」；验收按 `docs/qa-checklist.md` 在真机/模拟器补测。

---

## 附：本机实测的离线闸门（不依赖 Xcode，提供可实测证据）

在 `flock /tmp/smartbud-full-tests.lock` 保护下串行执行（遵守仓库「全量测试带锁」约定），均为 2026-12-05 本机真实输出：

| 闸门 | 命令 | 结果 | EXIT |
|---|---|---|---|
| 离线结构检查 | `python3 scripts/check_repo.py` | `ok: project file, identifiers and docs are consistent`；附注 `identifiers: 24 constant(s) not driven by UI tests`（信息性，非失败） | 0 |
| 离线语法检查 | `scripts/check-syntax.sh` | `Parsing 268 Swift file(s) with Apple Swift version 6.4.2 ... ok: 268 Swift file(s) parse` | 0 |
| Linux 逻辑测试 | `scripts/linux-tests.sh` | **编译失败**：`CurrencyConversion.swift:100` / `ExportSchema.swift:132` `type 'UserDefaults' has no member 'appGroup'`（根因见 O1） | 1 |

说明：前两项通过证明「当前 checkout 的工程引用 / 可访问性 identifier / 文档链接一致、268 个 Swift 文件均可被 `swiftc -parse` 解析」；第三项失败是环境/工具链可移植性问题，非本任务范围内的产品代码改动（按标准 5 仅记录建议）。这三项**不替代** `xcodebuild test` 与 XCUITest（见 `docs/engineering.md` §运行机约束）。

---

## 全局未运行清单与风险汇总

| 项 | 状态 | 风险 |
|---|---|---|
| `xcodebuild build` / app 启动 / 启动截图 | 未运行（无 Xcode） | 无法确认当前 `main` 在 iOS 26 模拟器可编译可启动 |
| 7 条核心路径逐条实测 | 未实测（无模拟器） | 行为口径、UI 流程、跨账本/同步数字一致性均未端到端验证（逐条见标准 3 表） |
| `xcrun simctl` / 断点 / `OSLog` 抓取 / 截图 / xcresult | 未运行（工具缺失） | 第 4 节调试方法仅代码/文档整理，未在本机走通 |
| XCUITest 34 条 + 可访问性审计 | 未运行（需 macOS CI） | 自动化回归与无障碍契约未验证 |
| Instruments / 大账本压测 | 未运行 | O2 性能候选未经实测，不能定级 |
| `linux-tests.sh`（Linux 环境）通过性 | 未验证 | 仅确认 macOS CLT 下失败；Linux 上文档声称通过，本机无法复现 |

**合并风险**：本报告为纯文档新增（无产品代码、无 `#if DEBUG` 逻辑改动、不碰 `project.pbxproj` / `Localizable.xcstrings` / `.github/workflows/*` / 导出 schema），行为变化为「无」，合并风险低。**但它不能替代在带 Xcode 的 Mac 上补做第 2、3 条实测**；若据此认为「iOS 行为已验证」则为误读。
