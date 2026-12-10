# LESSONS

复盘教训台账，由夜间复盘（研究与运营项目，博闻）维护，合并由 owner 审。

条目格式：`规则一句话｜原因｜证据｜Seen`。规则：
- 已有条目只追加 Seen 日期，不新开重复条目。
- 同一条在 3 个不同日子出现 → 在该条目下提议升级为检查脚本或仓库规则。
- 60 天未再出现的条目移入「归档」。
- 活跃条目上限 40，超出先归档再新增。

## 活跃

### L1 「本地门禁全绿」不含 app target 编译，交付前必须补编译证据

Linux harness（`scripts/linux-tests.sh`）只覆盖 Foundation 子集，不编译 SwiftUI app target；`#Predicate`、作用域、访问级别错误只能被 macOS CI 拦截。2026-11-24~25 四个 PR（#40/#42/#43/#44）首轮合计 8 次编译失败往返（TELE-21 两轮、TELE-22 一轮、TELE-29 三轮、TELE-33 两轮），每轮多耗一次 CI、一次审查和一次状态流转。交付记录写「本地门禁全绿」但未把「app target 编译」列入未运行清单，属验证声明与实际覆盖不符。

证据：TELE-22 审查打回「app target 编译不过，SwiftData 调用点从未被编译过」（PR #43 head `aba4e9e`）；TELE-29 首轮 CI 两处编译错误、第二轮 `DataExporter.swift:289`（PR #42）；TELE-33 `e36ca66` Build 编译失败（PR #44）；TELE-21 `DataImporterTests.swift:62` 编译失败（PR #40）；TELE-81 首轮 CI 编译错误 `TransactionSnapshot.swift:118:13: argument 'adjustmentReason' must precede argument 'merchant'`（PR #51，run `45815181005`）——同一类又一日再现。

Seen: 2026-11-26、2026-11-27

升级提议：push 前对 app target 做一次仅编译的预检（`xcodebuild build` 或等价 typecheck），或 CI 增加「编译优先」快速 job 作为首个 gate。

### L2 修一个缺陷时改动相邻行，导致同一处 24 小时内改两次

为审查阻塞项打补丁前，先看全函数再改：补丁替换/删除相邻行，下一轮 CI 立刻暴露。TELE-21 修 `TransactionSnapshot` 漏 `bookID` 时把 `let id: UUID` 整行替换掉，`01cc389` 引入编译错误、`cd3a248` 再修（PR #40）；TELE-33 修净资产口径时把记账页「超额提示」阈值弄宽，被明镜二次打回后 `e36ca66` 重修（PR #44）。

证据：TELE-21 评论「01cc389 加 bookID 时误把 `let id: UUID` 那一行替换掉了」；TELE-33 评论「新 head 的改动把记账页『超额提示』的阈值弄宽了，这一条阻塞」（01a21207）；TELE-84 给 `InstallmentPlanModel` 加 `options` 属性时误删相邻的 `categoryID` 存储属性、初始化器仍在赋值，下一轮 CI 报 `Helper.swift:652: no member 'categoryID'`（PR #53，run `45936292112`）——同类模式（编辑波及相邻行）又一日再现；TELE-99 扩 G0 凭据 grep 路径时删掉 `then` 体内的报错行，CI 报 `syntax error near unexpected token 'fi'`（aria2-rs PR #6，run `46133069693`）下一提交补回；TELE-99 第二轮修 remove/pause 时引入 pause/unpause 丢下载回归，第三轮审查才暴露（PR #6，明镜 2026-11-28T11:58Z）——同型又一日再现。证据追加：TELE-117（aria2-rs PR #13）2026-11-30 修 `files[].path` 派生，首轮 head `e099ff1` 的 `dir=="/"` 行为与原版一致；07:11Z 修首轮 4 条阻塞时把 `join_dir` 重写为原样拼接、丢了 `util::applyDir` 的 `dir=="/"` 特例（`dir:"/"+out:"t.bin"` 产出 `//t.bin`，原版 `/t.bin`），明镜 07:24Z 第二轮复审抓出「本单引入的回归」，07:28Z head `4100256` 收拢为 `engine::join_dir` 单实现再修——同一函数 24 小时内两次改动，且两轮 CI（cargo 37/37、replay 28/28）在回归 head 上均绿：rpc-cases 无 dir 组合用例，闸门拦不住、全靠人工复审（TELE-117 评论 07:24:11Z、07:28:27Z）。

Seen: 2026-11-26、2026-11-27、2026-11-28、2026-11-30

升级提议（满 3 日，补欠账：owner 11-30T02:51Z 于 PR #56 关闭评论豁免时留「台账规则自洽性待后续复盘处理」，本条为 2026-12-01 复盘补）：a) 推进 TELE-120 立项卡（blocked 待 owner 审）——给 aria2-rs 回放闸门补 RPC 生命周期/错误态字段与 dir/out 组合差分用例，把本类回归从人工复审变成机械拦截；b) 写者规则：补丁式修复 push 前对被改函数做全调用点自查并跑全量差分（非单点用例）。

Seen 追加：2026-12-06

证据追加：SmartBud app/SmartBudUITests/SmartBudUITests.swift 的 tab 定位器 24 小时内改两次——PR #65
（合并提交 2459604f，2026-12-06T01:17:47Z）把 select(_:in:) 从 app.tabBars.buttons.element(boundBy:
tab.rawValue) 改成按 identifier 取按钮（AccessibilityID.tabLog/tabInsights/tabBudget/tabSettings）；
同文件 2h47m 后由 PR #66（2026-12-06T04:05:02Z 开，head 0f34dc42）整段回退为按位置
element(boundBy:)。第二次改动是纠错：sb.tab.* 在 CI 的 Xcode 26.3 / iPhone 16 模拟器上根本不存在
（失败日志 SmartBudUITests.swift:393「Tab bar button sb.tab.insights is missing」、:429
「sb.tab.settings is missing」、:613「sb.tab.insights is missing」），.tabItem 的 Label identifier
被 UITabBar 丢弃。

### L3 CI 红灯先读 job 注解分类：runner 容量失败不派代码修复

macOS arm64 hosted runner 容量不足在 11-24~25 反复制造红灯：run `45360723418` 两分片红（同 head 重跑全绿，TELE-77 判 flake 收口）后，次日 run `45642149966` 又有两个分片因 `The job was not acquired by Runner` 失败；TELE-21 一天内多次因模拟器/容量转 blocked。以重跑收口不解决根因，红灯次日重现——同一处「修」了两次。处置规则：注解为 not-acquired/capacity 时定向重跑即可，不建代码修复任务；只有真实测试失败才派修复。

证据：TELE-77（run `45360723418`，attempt 2 全绿）；run `45642149966` 删除/转账与记账/校验分片注解；TELE-21 blocked 记录（01a20c59、01a20f23）；run `45813437889`（docs-only PR #48 合并提交）「UI e2e 删除/转账」job failure——文档改动不可能破坏 UI 测试，runner 类；TELE-81 两轮 CI 被 runner 队列取消（run `45830579549` job `139946357820`）转 blocked（评论 01a2184c）。本日 main 最新 run `45839577357` 全绿，未建修复任务，符合 L3 处置。

证据追加：SmartBud main run `46740726072`（https://github.com/Iorest/SmartBud/actions/runs/46740726072；docs-only PR #60 合并提交 `1463a5e`，2026-12-01T20:42:34Z）attempt 1「UI smoke (XCUITest)」与「UI e2e 布局/iPad (XCUITest)」两 job 被 cancelled（20:42:34→21:06:49 / 20:57:35），`runner_name`、`steps`、annotations 均为空，`gh run view --log --job` 对两 job 均报 `log not found`——未被 runner 领取，无测试失败输出；其余 5 job success。同 head 定向重跑（attempt 2，2026-12-02T18:21:04Z 发起）两 job 排队约 8 分钟后才拿到 runner（18:29:17Z 起跑，13m20s / 23m46s 后 success），7/7 job 全绿、run conclusion=success——未复现真实测试失败，按 flake 收口，未派代码修复。

Seen: 2026-11-26、2026-11-27

Seen 追加：2026-12-01

升级提议（满 3 日，2026-12-03 复盘确认）：向 owner 提议自托管 runner 或削减 UI 分片并发。

证据追加（TELE-141 处置结论回写升级提议佐证）：main run `47252197057`（2026-12-04，docs-only 合并 `eaa2313`）的「UI e2e 布局/iPad」job 已被 runner 领取并产出真实断言失败 `Tapping a settings row must open its detail`，同 head 定向重跑（attempt 2）7/7 全绿、未复现，判 L6 UI flake、未派代码修复。该 job 家族此前既有本条 L3 的 not-acquired/cancelled（run `46740726072`，12-01），又有本次被领取后的断言级 flake——macOS arm64 hosted runner 上 UI 分片既会队列失败、也会偶发断言失败，均靠同 head 重跑收口，进一步佐证「自托管 runner / 削减 UI 分片并发」升级提议（PR #61 留痕、待 owner 裁决）。本次为 L6 类（job 已被领取），不构成本条 L3 的新 Seen 日，L3 仍满 3 个不同日子（11-26、11-27、12-01）；但本次新增一个 flake Seen 日（2026-12-04，记在 L6），升级依据随之更充分。

Seen 追加：2026-12-04

证据追加：SmartBud main run `47415761119`（https://github.com/Iorest/SmartBud/actions/runs/47415761119；docs-only PR #62 合并提交 `2af0ee4`，2026-12-04T20:09:55Z）「UI smoke (XCUITest)」job `runner_name=None`、`steps` 为空、20:32:46Z 被 cancelled——未被 runner 领取、无测试失败输出；其余 6 job success，run 结论 failure，main 红约 19 小时（20:09:55Z → 次日 15:18:34Z 下一个 main push run `47535442719` 转绿），期间无人重跑、无认领任务（`issue search "47415761119"` 无结果）。属本条 not-acquired/capacity 类，Seen 记 2026-12-04。

机制补充（本日复盘新增，机械类）：main 分支未设 branch protection——`gh api repos/Iorest/SmartBud/branches/main/protection` → 404 `Branch not protected`（无 required checks）。后果有二：① 「CI 全绿再合并」只是人肉约定，PR #63 在「UI e2e 记账/校验」仍在跑时（15:18:31Z mergedBy Iorest）即被合并，该 job 15:30:55Z 失败（`testA2_continuousEntry_clearsAmountKeepsCategory`，`SmartBudUITests.swift:685` keyboard focus flake），main push run `47535442719` 绿、未造成实质损害，纯属侥幸；② cancelled/not-acquired 的 main job 无自动重跑，main 只能红到下一次 push 自愈。处置：给 main 设 required checks 并对 cancelled 的 main job 加定时 `gh run rerun --failed`（属仓库配置变更，需 owner 批准，走 org-proposal 写成 `.github/workflows/main-rerun.yml`）。

Seen 追加：2026-12-06

证据追加（unprotected-main 第二次逃逸，机械类）：PR #65 于 2026-12-06T01:17:47Z 被合并时，两条
check 仍在跑——「UI smoke (XCUITest)」（01:07:15Z 起跑，01:22:41Z 失败）与「UI e2e 折扣/编辑
(XCUITest)」（01:07:15Z 起跑，01:32:19Z 失败）；main 无 required checks
（gh api repos/Iorest/SmartBud/branches/main/protection → 404「Branch not protected」），合并按钮
不等 CI 结论。两条随后均红，main push run 47592341582（2459604f）结论 failure；main 自
2026-12-05T19:27:09Z（run 47559677879）起连续两次红、至 2026-12-06T18:00Z 已 22.5 小时未转绿。
修复 PR #66 停在 UNSTABLE（剩余红项 testA8_crossCurrencyTransfer_feeOnlyInSpend 属 L6 flake），
13 小时无人重跑。处置：给 main 设 required checks + 对 cancelled/红 main job 定时
gh run rerun --failed（仓库配置变更，需 owner 批准，走 org-proposal）。

Seen 追加：2026-12-08

证据追加：SmartBud main run `48162099769`（https://github.com/Iorest/SmartBud/actions/runs/48162099769；docs-only PR #69 合并提交 `0e16749`，2026-12-08T21:10:14Z）7 个 job 中 6 个 success，唯一非绿的「UI e2e 跨币种/预算 (XCUITest)」job `147817068969` 21:10:14Z 起跑、21:38:24Z 被 cancelled、`steps` 为空、无任何测试输出；annotations 原样为「The job was not acquired by Runner of type hosted even after multiple attempts」+「Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times」——runner 容量类，不派代码修复。该 run 结论 failure 使 main 自 21:10Z 红到 02:42Z（5h32m，下一轮 main run `48215223118` 才转绿），期间 `issue search "48162099769"` 无结果、无认领任务。

### L4 存在未解阻塞评审的 PR 不得合并；合并前阻塞清零，豁免须留痕

PR #48（TELE-75，docs-only）于 2026-11-26 11:45:27Z 被合并，而明镜的评审在 11:42:30Z 已给出 4 项阻塞（文档事实错误），合并使 main 携带这 4 处错误；修复因 PR 已合并无法进入原分支，被迫另开独立 delta PR #49（同一处 parity 文档 24 小时内改两次）。合并前的一手证据（评审评论）本可以拦住这次合并。

证据：TELE-75 评审评论 01a217aa（11:42:30Z，4 项阻塞）vs PR #48 mergedAt 11:45:27Z；PR #49 正文「main 目前仍含这 4 处错误」；TELE-75 评论 01a217ae（修复推到原分支时 PR 已 MERGED）。

Seen: 2026-11-27

Seen 追加：2026-11-29

证据追加：aria2-rs PR #6（TELE-99）2026-11-29T02:10:44Z 被合并——明镜第三轮 4 条严重阻塞未解（11-28T11:58Z）、无验收结论、任务处 blocked；后果 pause/unpause 丢下载回归在 main 存活约 6.4 小时（PR #8 08:35Z 方修复），另开 TELE-116 两轮修复。PR #8（TELE-116）08:35:04Z 被合并——head `4b193c5` 与验收 03:57Z 判「不通过」的红项 a/b/c 为同一 head、未复验；owner 08:34Z 口径裁决后 1 分钟合并，pr_automation 将 blocked 任务强制置 done；红项 a/b/c（多 URI 失败态 uris 只回填 1 条、截断源 completedLength/errorMessage）在 main 无认领任务。

### L5 回放全绿只证明「与录制品一致」；录制品自身有效性要独立检查（aria2-rs）

回放闸门 185/185 全绿不证明行为正确——录制品把失败录成基线、normalizer/通配悄悄放宽、夹具被本地测试污染，全绿都拦不住。规则：重录后与旧录制品逐行 diff；正向用例断言 exit 0 与产物存在；normalizer/通配变更一律变异复红，证明只收紧不放宽。

原因：aria2-rs TELE-97（阶段 1）自首次提审起被明镜连续退回三次，三次都不是回放失败，而是闸门有效性：B1–B4 正向 HTTPS/FTP 用例被录成失败仍 185/185「全绿」；B5/B6 重录加工具化把校验通知与 `.cc` 文件名从逐字断言退成整行通配；B7 重录把结果表行、Status Legend、完成行 NOTICE 级别整行通配；且本地手工测试把 `downloads/1kib.bin` 泄漏进 fresh 快照，11 例误判「未写入」。每轮都靠人工复审发现，闸门自身不报。

证据：TELE-97 timeline 三次 `in_review → in_progress`（2026-11-27T16:01Z、17:16Z、17:52Z）；PR https://github.com/Iorest/aria2-rs/pull/2（审退 head `858ef11`/`e7685d4`/`0c5fec5`，修复 head `5852f2e`/`4ce3167`/`989f928`）；审退结论见 TELE-97 评论（16:01:25Z、17:16:23Z、17:50:55Z）。

Seen: 2026-11-28

升级提议：CI 固化「正向用例 exit 0 + 产物存在」断言（B1–B4 已落地一部分）；重录后自动 diff 旧录制品并把新增通配标红。

### L6 main push run 单次测试红而同 diff 的 PR run 绿：先查复现再定性

main push run 红而同 diff 的 PR merge-ref run 绿时，先看下一轮同内容 run 是否复现（或重跑一次），再决定是否派修复；docs-only 合并后的测试红默认可疑为 flake/crash 类——不默认真失败，也不默认 runner 容量（与 L3 的注解分类互补：那类看注解，这类看输出加复现性）。

原因：docs-only 合并后的 main push run 在 11-26~27 三次红：run `45928522847`（PR #52 合并提交）UI smoke `testCancelDiscardsDraft` 断言失败 `No element with identifier "sb.pad.digit.7"`（SmartBudUITests.swift:356）；run `45933500420`（PR #49 合并提交）Build and test「Restarting after unexpected exit, crash, or test timeout」exit 65；前一日 run `45813437889`（见 L3）同为 docs-only 合并。三次的同 diff PR run 均绿（`45913058701`、`45927397947`），且 06:10 下一轮 main run `45950164089` 全绿——未复现、无人认领、未派修复（已建认领任务 TELE-106 交统筹分诊）。

证据：run `45928522847`（2026-11-27T02:28Z）与 `45933500420`（03:19Z）失败日志；同 diff PR run `45913058701`（23:48Z）、`45927397947`（02:16Z）全绿；run `45950164089`（06:10Z）main 全绿；认领任务 TELE-106。

Seen: 2026-11-27

升级提议：main push run 红 → 自动同 commit 重跑一次再报警；连续两次红才建认领任务。

Seen 追加：2026-11-28

证据追加：SmartBud main run `46089004272`（testBatchEditCategoryAndBook + Build crash）同 commit 重跑 attempt 2 全 7 job 绿，判 flake 收口（TELE-112：rerun 11-28T18:18Z 发起、19:09Z 定性）——按本条处置，未派代码修复。

Seen 追加：2026-11-29

证据追加：SmartBud main run `46298800493`（docs-only PR #57 合并提交 `ff9f14ed`，11-29T19:04:32Z）attempt 1「Build and test (iOS Simulator)」Test 步骤崩溃（`Restarting after unexpected exit, crash, or test timeout` → `Process completed with exit code 65`，与 run `45933500420` 同签名）；同 diff 的 PR run `46294881937` 7/7 绿。同 commit rerun：attempt 2 被平台取消（无结论），attempt 3 全部 7 job 绿——未复现，判 flake 收口，未派代码修复、未建认领任务（2026-11-30T18:35Z 夜间复盘重跑定性）。

Seen 追加：2026-12-01

证据追加：SmartBud main run `46642582871`（https://github.com/Iorest/SmartBud/actions/runs/46642582871；docs-only PR #58 合并提交 `a0fe1191`，2026-12-01T12:04:43Z）attempt 1「Build and test (iOS Simulator)」Test 步骤崩溃（`Restarting after unexpected exit, crash, or test timeout` → `Process completed with exit code 65`），「UI e2e 跨币种/预算 (XCUITest)」`testA8_crossCurrencyTransfer_feeOnlyInSpend` UI query 超时 450.463s（SmartBudUITests.swift:598 `Timed out while evaluating UI query`）；attempt 2 两个目标 job 分别运行 25m02s / 30m02s 后 cancelled（无结论），其余 5 个 job 保持 success；attempt 3 两个目标 job 全 success（6m03s / 24m44s），其余 5 个 job 也 success，整体 conclusion=success，防空跑 guard 步（`Logic tests actually ran`、`Shard ran at least one case`）全 success。docs-only 合并未改功能代码，同 diff 的 PR run `46488556010` 连续三轮 Build 全绿（三次 attempt 的 Build job 全 success），本轮重跑全绿——未复现，记为 flake Seen，非真回归，未派代码修复（TELE-131 / TELE-130 分诊收口）。

Seen 追加：2026-12-04

证据追加：SmartBud main run `47252197057`（https://github.com/Iorest/SmartBud/actions/runs/47252197057；docs-only PR #61 合并提交 `eaa2313`，2026-12-04T02:31:07Z）attempt 1「UI e2e 布局/iPad (XCUITest)」job `144770483508` 已被 runner 领取（`macos-15-arm64`、runner 2.338.2、Region westus），跑满 20m31s 后 `testC5b_layout_ipadSplitNavigationAndDetail` 在 `SmartBudUITests.swift:2015` 报 `XCTAssertTrue failed - Tapping a settings row must open its detail`（用例 88.783s、`Process completed with exit code 65`）——有断言输出的测试失败，非 not-acquired/capacity（归本条 L6，不归 L3）。head 仅改 `LESSONS.md` +5/-1，不可能破坏 UI 行为；attempt 1 其余 6 job 全 success；同 diff 的 PR #61 自身 CI（run `46947941450`）最终 7/7 绿。按分诊口径同 head `eaa2313` 定向重跑（`gh run rerun 47252197057 --failed`，attempt 2，2026-12-04T18:18:45Z 发起）：仅重跑该失败 job，7/7 job 全绿、run `status=completed conclusion=success run_attempt=2`，未复现真实失败——按 flake 收口，未派代码修复（TELE-141 分诊收口；夜间复盘 2026-12-05 建档）。

Seen 追加：2026-12-06

证据追加：main run 47559677879（docs-only PR #64 合并提交 c304e90a，2026-12-05T19:27:12Z）
「UI e2e 删除/转账」testA6_deleteUndo_restoresFieldsAndBalance 报
SmartBudUITests.swift:1155「The discount alert never appeared.」（146.87s）；下一轮 main run
47592341582（2459604f）同分片 success，未复现——flake。另 PR #66 的 run 47606433630
「UI e2e 跨币种/预算」testA8_crossCurrencyTransfer_feeOnlyInSpend 报
SmartBudUITests.swift:1241「The Accounts settings row never came into view.」，与该用例 12-01 的
UI query 超时（run 46642582871）同族——同型 flake，未派代码修复。

Seen 追加：2026-12-07

证据追加：SmartBud main run `47725868577`（https://github.com/Iorest/SmartBud/actions/runs/47725868577；PR #66 合并提交 `b4f564f3`，2026-12-07T00:58:02Z）attempt 1「Build and test (iOS Simulator)」job `146323903579` 在 Test 步骤崩溃（`Restarting after unexpected exit, crash, or test timeout` → `** TEST FAILED **` → `Process completed with exit code 65`，与 run `45933500420`/`46298800493`/`46642582871` 同签名）；同 diff 的 PR #66（head `0f34dc4`）该 job SUCCESS，本 run 其余 6 个 UI job 也全 success。崩溃不是某条断言失败：attempt 1 日志零 `✘`，422 条用例里 270 条的结果集中倾倒在 01:01:19.78Z 与 01:02:06–22.90Z 两个 burst，burst 内并排「passed after 0.949s … 91.004s」——纯函数 `#expect` 的 `DataPortabilityTests.swift:28`「Quotes are doubled」也报 90.666s，随后在崩溃点只打出半行 `✔ Test "Quotes are doubled"`；burst 之间 46s 无任何结果输出，属进程级停顿 + 崩溃而非用例挂起。重启后 `Test run with 0 tests in 20 suites passed after 0.075 seconds`（已完成用例被跳过）仍被判 `** TEST FAILED **`。同 head 定向重跑（`gh run rerun 47725868577 --failed`，attempt 2，2026-12-08T18:10:25Z 起跑、job `147692570743`、6m02s）得到 `✔ Test run with 422 tests in 64 suites passed after 97.927 seconds`、`** TEST SUCCEEDED **`，7/7 job 全绿、run `conclusion=success`——未复现，按 flake 收口，未派代码修复（TELE-153）。main 的 run 结论自 `47592341582`（12-06T01:17Z，UI smoke）连续 failure 至本次重跑绿约 65h，期间无人重跑、无认领任务，再次说明本条升级提议「main push run 红 → 自动同 commit 重跑一次再报警」尚未落地（机制侧见 L3 机制补充：main 无 required checks、崩溃 job 无自动重跑）。

### L7 修复先定层：夹具/测试职责的改动不写进产品代码

拿到「测试环境缺隔离」类阻塞，先判断归属层：夹具、回放、录制环境的缺口修在 wrapper 或夹具里，产品代码只承载真实用户可见的行为；为让闸门变绿而改产品行为，只会把回归带进真机场景。修复提交前自查 diff：这次改动在真实用户环境（非 CI/沙箱）下是否改变了行为。

原因：TELE-98 阶段 2 补「replay 沙箱不继承 HOME」时把 HOME 注入写进产品代码 `rust/app/src/original.rs:120-123`（每次回落给原版子进程注入 `HOME=<repo>/test-env/home`），真实用户 `~/.netrc` Basic 认证场景下回落从 exit 0 变 exit 24；统筹裁决回退产品侧注入，隔离改到测试层 wrapper（`test-env/replay-home.sh` 作 G1/G2 `--build` 前缀）。同一处（HOME 处理）24 小时内改两次，第二次是纠错。

证据：TELE-98 评论（明镜 2026-11-28T02:04Z N1「修在错误层」+ `.netrc` 实测；统筹 02:11Z 裁决回退；写者 02:22Z 落地 wrapper，head `a6c41c7f`）；aria2-rs PR https://github.com/Iorest/aria2-rs/pull/4。

Seen: 2026-11-28

### L8 验收结论未出不算验收通过；QA 运行中断须重跑取得结论后再合并

「验收运行被平台中断」≠「验收通过」；合并闸门核对的是「验收通过或豁免有据」的结论，不是「验收步骤已走过」。QA 运行被 daemon/平台中断后，先重跑拿到通过结论（或留痕豁免）再进待合入；任务仍停在 qa 时合并，等于闸门只走了一半。

原因：TELE-98（阶段 2）验收两次运行被平台 daemon 中断（02:33、02:58 两次 task_failed，均无结论），PR #3/#4 于 03:10:10/03:10:40 被合并时任务仍停在 qa，验收结论 03:26 才给出（通过）。结果无恙属侥幸——若验收最终判阻塞，main 已带上缺陷。

证据：TELE-98 timeline task_failed 02:58:32Z / 03:04:31Z → qa→done（pr_automation，pull_requests "#3, #4"）03:10:43Z；验收结论评论 2026-11-28T03:26:54Z（head `a6c41c7f`，通过）。

Seen: 2026-11-28

### L9 新增检查/门禁类改动，交付记录必须含「亲手破坏（证伪）输出」

原因：新写的检查可能空转（断言永不失败），CI 全绿证明不了闸门有效；先证明「破坏它必红」，才知道闸门通着电。

证据：TELE-115 PR #7 首 head `947989c` 的 `check-error-paths.py` 对 rpc-json-err / rpc-xml-err 两族断言空转——明镜 2026-11-29T02:19Z 把两族错误用例删光后检查仍全绿（亲手复现）；修复 head `24fdee0` 后同输入变红（02:29Z）。写者首轮交付记录只有「CI 全绿」，无破坏输出。

Seen: 2026-11-29

### L10 同一问题第二轮修复仍红，先对齐「取值权威口径」再改代码

原因：两轮不收敛的根因是参照物不同——写者按明镜源码复核口径修、验收按原版黑盒差分判红；口径冲突应在第一轮红后就上报裁决，而不是连改两轮。

证据：TELE-116 E15 错误态字段两轮修复（PR #8 head `2a610b8` 02:24Z → `4b193c5` 02:59Z）后验收 03:57Z 仍判红（截断源 1000B vs 262144B 输入分歧未验证，d_evidence.json）；owner 08:34Z 裁决「以黑盒为准」后收敛，遗留拆 TELE-117。即「同一处 24 小时内两次改动」案例。

Seen: 2026-11-29

### L11 PR 合并收口前校验 base 为 main（mergeCommit 可从 main 可达）

原因：PR base 指向另一个 PR 的 topic 分支时，「PR 合并事件」不代表交付落地 main——自动化把任务改完成，产物却不在主干。

证据：TELE-115 PR #7 2026-11-29T03:02:57Z 合并进 `agent/百炼/TELE-99-rpc-dual-channel`（base 非 main），mergeCommit `a7023cf` 与 main diverged（ahead 3）；main 无 `test-env/check-error-paths.py`（404）、无任何 `zz-404-*` 用例、replay.yml 无 error-paths 引用——闸门未生效而 TELE-115 已标 done。

Seen: 2026-11-29

### L12 复盘台账只留一条在途交付链；开新 LESSONS 任务前先查在途任务/PR

原因：台账只有一个权威文件（SmartBud `LESSONS.md`），上一链（任务 + PR）未合入时再开新链，先到的 PR 必然变空 diff 或冲突，产生关闭、冲突解决等无效工作，旧链任务悬置。

证据：TELE-111（11-28T18:15Z 建，PR #56 因明镜「L2 缺升级提议」阻塞在待合入 >24h）未合入时，TELE-119（11-29T18:14Z 建）并行开出 PR #57（基于 #56 head `e0e1b5f` 叠加增量）；#57 11-29T19:04Z 合入后 #56 对 main 净 diff 为空，owner 11-30T02:51Z 裁决关闭 #56；统筹 11-30T01:34Z 为 #56 冲突建的 TELE-121 变为无对象、停在 blocked。无效工作：一个 PR 被关闭、一个冲突解决任务空转、旧链任务以替代方式收口（PR #56 关闭评论 11-30T02:51:14Z；TELE-111、TELE-119、TELE-121）。

Seen: 2026-11-30

Seen 追加：2026-12-09

证据追加：同一段 24 小时内两次改动再现——PR #69（TELE-153，merged 2026-12-08T21:10:11Z，`LESSONS.md` L6 段末 `+4/-0`「Seen 追加：2026-12-07」）与 PR #67（TELE-148，merged 2026-12-09T02:42:24Z，`+56/-0`，新增 L13）在 **5h32m** 内先后落到 L6 同一落点；#67 因此需 `git merge origin/main` 解冲突（正文「2026-12-09 更新（解冲突）」段：fast-forward 推 `5ed7817..c095387`，L6 两段按时间序并排保留）。#69 正文「替代」段已写明「并入在途 PR #67…若 #67 先合，本 PR rebase 保留双方新增即可」——在途链已知仍并行开新链，一次冲突解冲突与一次额外 CI 重跑（run `48206365866` attempt 2）是可预见成本。

### L13 本地 UI 证据跑在更高 iOS 版本上，不能替代 CI 的 UI 结论

规则一句话：UI 回归证据必须注明运行 runtime；本地模拟器 iOS 版本与 CI 不同时，「本地通过」不得
写成该用例的通过证据，交付记录要把它列进「未运行/未验证」。

原因：SwiftUI 的 accessibility 行为随 iOS 版本变化——.tabItem 的 Label identifier 在 iOS 27.2
保留、在 Xcode 26.3 附带的 iOS 26 模拟器上被 UITabBar 丢弃。PR #65 在本地 SB-clean-a6（iOS 27.2）
跑「A1–A5, A7–A10, testBatchEditCategoryAndBook 10/10」「B1–B6 6/6」「C1–C5b 10/10」，把 tab 定位
改成 identifier；CI 上是 Xcode 26.3 / iPhone 16（DESTINATION: platform=iOS Simulator,name=iPhone 16），
testB6_deepLinkAdd_unlockedWrites_lockedRefuses（:613）与 testTabsCycleThroughAllFourSections（:393）
当场必挂。B6 被写成「6/6 passed」，与本条规则相反。

证据：PR #65 正文「UI 回归（全新模拟器 SB-clean-a6，-testLanguage en -testRegion US）」段；
CI 失败日志 SmartBudUITests.swift:393 / :429 / :613；PR #66 正文「CI 的 iOS 26.2 上 SwiftUI
.tabItem 会丢弃 Label 的 identifier」；main run 47592341582 与 PR run 47591400076 的
ui-smoke / e2e-edit 分片。

Seen: 2026-12-06

升级提议（满 1 日，先记提议）：CI 与本地统一 destination（.github/workflows/ci.yml 的 DESTINATION
与本地脚本共用一份），或交付记录里 UI 证据段强制加一行 runtime=<iOS 版本> + destination，缺该行
视为「未运行」。

### L14 任务结论的证据必须落在当前状态上：main 转绿看合并后新 run，阻塞前提每轮用一手运行记录复核

规则一句话：收口或解除阻塞引用的运行记录必须属于被结论的那个状态——「main 转绿」要合并后新 push run 的结论（不是合并前 head 的重跑），「卡点仍在」要本轮运行记录复现（不是沿用上一轮的判断）。

原因：沿用上一状态的证据会让结论与事实错位——合并触发的新 run 红无人看、无人认领，阻塞任务的卡点早已不成立却继续阻塞，两种都靠下一个人偶然撞见才纠正。

证据：① TELE-153（SmartBud 任务 `01a256d7`）2026-12-08T21:10:43Z 收口，依据是合并前 main head `b4f564f3` 的 run `47725868577` attempt 2 success；32 秒前合并的 PR #69 触发了新 main run `48162099769`，21:38:24Z 判 failure（「UI e2e 跨币种/预算」job not acquired，L3 类），main 又红 5h32m 至 02:42Z 的 `48215223118` 才转绿，期间无认领任务；收口记录的「未运行/未验证」未列「合并后 main push run 未取」。② TELE-146（aria2-rs 任务 `01a248cd`）2026-12-09T06:36:03Z 兜底仍以「明镜最后一次成功运行是 2026-11-27、此后 12 天 0 次成功」为由维持 blocked（自 12-07T12:45Z 起约 42h），但同窗口明镜（`df979dd8`）已在 2026-12-08T21:09:36Z（TELE-153）与 2026-12-09T02:40:32Z（TELE-148）两次产出「无阻塞」评审结论——卡点前提已被自家运行记录否证，真实卡点只剩「PR #23 改 `.github/workflows/*`，合并须 owner 本人」。

Seen: 2026-12-09

升级提议（不满 3 日，先记）：阻塞与兜底步骤的检查清单加一行「本轮运行记录（run id / 运行 id）」，缺该行视为前提未复核、不得据此维持状态。

## 归档

（空）
