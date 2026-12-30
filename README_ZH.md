![SheetPhysicsKit](assets/gumroad-cover-1280x720.png)

# SheetPhysicsKit

**物理驱动的底部弹窗——外加一台从不说谎的状态机。**

每个 App 的底部弹窗都会撞上同样的坑：弹簧参数拍脑袋，松手后一直晃；一次拖拽打断了回弹，旧动画的完成回调又把 sheet 翻回错误档位；关闭到一半用户反悔往上拉，晚到的关闭回调还是把它撕下屏幕；弹窗里的列表自带橡皮筋，跟 sheet 的收起手势互相抢；键盘盖住表单，收起后 sheet 却停在越界档位；VoiceOver 够不到档位，Reduce Motion 被无视。

`SheetPhysicsKit` 把这些一次做对：值类型物理内核（精确闭式解的阻尼弹簧、带精确反解的橡皮筋、UIScrollView 同款速度投影 + 单一 `snapBias`、带 `generation` 令牌的状态机、嵌套滚动仲裁器、键盘协调器、无障碍动效适配器）+ 纯 UIKit 转场层（`UIPresentationController` + 由 `FrameTickDriver` 驱动的 `SheetPhysicsCoordinator`、grabber、裁剪容器、背景微缩耦合）。

纯 Swift · UIKit · iOS 15+ · 仅 CoreGraphics + QuartzCore · 零第三方依赖 · 零 SwiftUI · 严格并发 + 警告即错误全绿

**[English](README.md) · [中文](README_ZH.md)**

---

## 演示 —— 先跑一遍

购买后的压缩包带 **`Examples/SheetPhysicsDemo`**：完整的 UIKit 演示 App，自带 Xcode 工程（`SheetPhysicsDemo.xcodeproj`，9 个 Swift 源文件，无 storyboard），纯 UIKit、不联网：

- **多档位交互 + 背景微缩**：small / compact 310 pt / medium / large 四个档位，grabber、蒙层、圆角插值，以及背后的 presenting 视图同步缩放并加圆角；
- **嵌套滚动交接**：弹窗里的 40 行 `UITableView`——Large 档位时列表正常滚动；在顶部往下拉先把 sheet 收起，往上拉先把 sheet 展开回 Large 再交给列表；
- **键盘 + 表单 intrinsic 弹窗**：唯一的 intrinsic 档位由表单实测高度决定，键盘弹出时夹在键盘上方，收起后恢复；
- **物理参数实时调节器**：阻尼比、刚度、snap bias、甩动阈值、减速率、橡皮筋系数六个滑块，Reduce Motion / 深色 / RTL 开关，外加实时指标浮层（高度、速度、generation、帧数、状态）。

用 Xcode 打开 `Examples/SheetPhysicsDemo/SheetPhysicsDemo.xcodeproj`，选一台 iPhone 模拟器，点 Run。

> **诚实说明。** 演示工程随源码提供，**没有**在 CI 中编译——下面的 377 个测试与基准针对 Swift 包，在 iOS 模拟器上执行。`assets/04-ui-mockup.png` 是明确标注的组件规范**示意图**，不是模拟器截图。

## 为什么它不是一个 `UIPanGestureRecognizer` + `UIView.animate`

一个 pan 回调加一句 `UIView.animate` 足以应付风平浪静时的单个档位。弹窗真正难的是动画*之间*发生的一切：动画中途来了第二次手势、完成回调属于一个已经不存在的动画、滚动视图正在抢同一根手指、键盘改变了天花板、intrinsic 档位随 Dynamic Type 变高。

| 朴素底部弹窗 | SheetPhysicsKit |
|---|---|
| 掉一帧或晚到的回调把 sheet 带到错误档位 | 精确解析弹簧（`SpringSolver`）：任意时刻的位置与速度都来自闭式解——不做步进积分、不漂移；完成回调必须带上对应的 `generation`，否则按陈旧丢弃 |
| 拖拽打断回弹时 sheet 跳一下 | `retargeting(to:after:)` 从瞬时 `(position, velocity)` 续接——零跳变 |
| 连续 `setDetent` 互相竞争；关闭中途反悔但旧回调照样触发 | `SheetStateMachine` 每次取而代之的迁移都递增 `generation`：拖拽打断回弹、关闭中途反悔回档、回弹途中删除档位，全部覆盖 |
| 甩动手感跟 UIScrollView 不一致 | `VelocityProjector` 使用同样的毫秒级减速公式（`(v/1000)·r/(1−r)`）与 UIScrollView 自己的减速率（0.998 / 0.99） |
| 吸附只会取“最近档位”，不是太急就是太粘 | 一个 [0, 1] 的 `snapBias` 设定带偏置的提交阈值（向上 `hᵢ + b·Δ`，向下 `hᵢ + (1−b)·Δ`），加上 `minimumSnapDistance` 与 `velocityThreshold` 区分慢拖与甩动 |
| 拖过最小档位要么硬夹断要么直接飞走 | `RubberBand` `f(x)=d·xc/(xc+d)`，支持对称/非对称系数，在渐近线以下有精确反解；`allowsDismiss` 决定越过最小档位是关闭还是锁底橡皮筋 |
| 列表在顶部橡皮筋回弹，跟 sheet 收起打架 | `NestedScrollArbiter`（纯函数）：方向锁、顶部过冲计入“在顶部”、sheet 收起时锁住列表顶部回弹、先展开再交给列表、速度交接 |
| 内滚和 sheet 抢同一根 pan 手势 | 每一 tick 只有一个确定的所有者；交接时把当前 pan 速度交给新所有者 |
| 键盘盖住表单；收起后 sheet 停在越界档位 | `KeyboardCoordinator` 记住键盘前的档位、把档位夹在键盘上方、收起时恢复到合法档位 |
| Reduce Motion 与 VoiceOver 只是补丁 | `AccessibilityMotionAdapter`：淡入淡出 / 线性切换、无过冲；escape 策略、自定义档位 rotor、播报（英文 / 中文）、Dynamic Type 重算 intrinsic 档位 |
| intrinsic 档位只适配一种屏幕 | `SheetDetentResolver` 排序、0.5 pt 内去重（保留 ID 别名）、按全局上下限 / 顶部间距 / 键盘 / 安全区逐项夹紧 |

## 内含功能

**核心（纯值类型，100% 确定性，不耦合 UIKit）。**

- **`SheetDetent` / `SheetDetentResolver`** —— 类型 `points`、`fraction`、`intrinsic(minimum:maximum:)`、`safeArea(inset:)`；预设 `small` / `medium` / `large`；安全区规则 `extendToEdge` / `padContent` / `automatic`；每档键盘策略 `avoidKeyboard` / `extendBehindKeyboard`；全局下限、偏好上限、顶部间距；排序、重复 ID 覆盖、高度去重（0.5 pt 容差）与别名查询、夹紧标记。
- **`SpringSolver`** —— 欠阻尼 / 临界 / 过阻尼闭式解，`state(at:)`、`energy(at:)`、按容差的 `settlingTime`、`sampledCurve`、零跳变 `retargeting(to:after:parameters:)`；输入消毒；无阻尼弹簧不报告收敛时间。
- **`RubberBand`** —— `dampedOffset(for:)`、精确 `rawOvershoot(forDampedOffset:)`、`clamped(_:in:)`、`rawValue(forClampedHeight:in:)`；正负方向独立的系数与尺寸。
- **`VelocityProjector`** —— `projectedDistance(forVelocity:)`、`projectedEnd`、带偏置阈值选择、`selectTarget` 返回目标与投影数值及原因（`projected`、`biasedThreshold`、`minimumDistanceHold`、`alreadyAtDetent`、`singleCandidate`）。
- **`SheetStateMachine`** —— 状态 `hidden`、`presenting`、`settled(detentID)`、`dragging`、`settling(targetID)`、`dismissing`、`dismissed`；事件 `present`、`presentationCompleted`、`dragBegan`、`dragEnded`、`dragEndedWithDismiss`、`setDetent`、`detentSettled`、`beginDismiss`、`cancelDismiss`、`dismissCompleted`、`activeDetentRemoved`、`resetToHidden`；单调 `generation` 与陈旧 / 拒绝 / 忽略 / 应用计数。
- **`NestedScrollArbiter`** —— `ScrollArbiterInput` → `ScrollArbiterDecision`：角色、交接标记、`velocityHandoff`、`lockContentBounceAtTop`、`locksSheetAtMinimum`、`locksSheetAtMaximum`、`rubberBandSheet`、原因；tick 计数；`begin` / `process` / `end` / `reset`。
- **`KeyboardCoordinator`** —— 弹出 / 收起 / 重复弹出、夹紧标记、恢复档位、动画时长与曲线，活动档位始终存在于结果中。
- **`AccessibilityMotionAdapter`** —— 按转场类型给出 `motionPlan`、`escapeAction`、`rotorEntries`、播报、内容尺寸类别变化时 `recomputeIntrinsicDetents`。
- **`SheetGeometry`** —— 进度、圆角插值、缓出蒙层曲线、背景缩放与联动圆角、限宽底部对齐 frame。

**UIKit 层（全部 `@MainActor`，零 SwiftUI）。**

- **`PhysicsSheetConfiguration`** —— 档位、初始档位、关闭策略与阈值、弹簧、吸附、橡皮筋、几何、grabber、主题（深浅色值类型调色板）、背景缩放、蒙层、无障碍；构造时逐项消毒。
- **`SheetPhysicsCoordinator`** —— present、setDetent、cycleDetent、dismiss、cancelDismiss、交互式拖拽（橡皮筋边界、关闭距离 / 速度）、嵌套滚动交接（`registerScrollView` / `updateNestedScrollGesture` / `endNestedScrollGesture`，另有 `attachPanGesture`）、实时物理参数（`spring`、`snapConfiguration`、`rubberBand`）、实时增删档位（`setDetents` / `addDetent` / `removeDetent`）、键盘、容器 / 特征变化、VoiceOver escape / rotor / increment / decrement、回调与诊断。
- **`PhysicsSheetPresentationController`** —— 自定义 `UIPresentationController`：底部对齐、限宽（iPad）frame；圆角裁剪的 `SheetContainerView`；可点蒙层；背景缩放 + 圆角联动；VoiceOver 模态；无障碍 rotor；键盘监听；旋转 / Split View / preferredContentSize 的布局重算。
- **`PhysicsSheetTransitioningDelegate` / `PhysicsSheetAnimator`** —— 零时长动画器；所有可见运动由协调器的帧驱动推进。
- **`SheetContainerView` / `SheetGrabberView`** —— 动态深浅色表面、顶部连续圆角、阴影、带可调节 VoiceOver 特征的 grabber、escape 回调。
- **`FrameTickDriver`** —— `CADisplayLinkDriver`（主 RunLoop、common modes、弱代理）与 `ManualFrameTickDriver`（测试与预览用的确定性步进）。
- **`SheetKeyboardObserver`** —— 基于 selector 的键盘通知 → 重叠高度、时长、曲线（不把非 Sendable 闭包交给 `NotificationCenter`）。

**Demo、测试与基准。** `Examples/SheetPhysicsDemo` 是由 `tool/make_demo_project.py` 生成独立 Xcode 工程的完整 UIKit 演示（9 个 Swift 源文件、无 storyboard）。XCTest 套件（14 个测试文件 + 公共支持，377 个测试用例）覆盖：弹簧解与 RK4 参考对照、橡皮筋单调性与反解、投影与上下带偏置吸附、状态机所有迁移与陈旧 generation、嵌套滚动全矩阵、键盘夹紧与恢复、Reduce Motion 方案、rotor 与播报、Dynamic Type 重算、几何、配置、协调器生命周期 / 打断 / 重入回调、全部 UIKit 组件（Dynamic Type、深色模式、RTL、VoiceOver），以及 4 组 `XCTMetric` 基准。

![架构与手势管线](assets/02-architecture.png)

*`assets/02-architecture.png` —— 核心值类型、协调器、UIKit 层与手势管线。*

![底部弹窗 —— 组件规范示意图](assets/04-ui-mockup.png)

*`assets/04-ui-mockup.png` —— 明确标注的组件规范示意图，不是模拟器截图。*

## 快速开始

```swift
import SheetPhysicsKit

// 1. 描述档位与物理参数。
var configuration = PhysicsSheetConfiguration(
    detents: [.small, .medium, .large],
    initialDetentID: "medium",
    spring: .snappy,
    snap: SheetSnapConfiguration(snapBias: 0.5, minimumSnapDistance: 12, velocityThreshold: 250)
)
configuration.grabber.hidesAtLargestDetent = true
configuration.backgroundScalingEnabled = true

// 2. 创建内容与协调器。
let content = MySheetViewController()
let coordinator = SheetPhysicsCoordinator(presentedViewController: content, configuration: configuration)

// 3. 从任意视图控制器弹出。
coordinator.present(from: self)

// 4. 驱动它。
coordinator.setDetent(id: "large")
coordinator.cycleDetent(.smaller)
coordinator.dismiss()
```

### 嵌套滚动交接

```swift
coordinator.registerScrollView(tableView)        // UIScrollView / UITableView / UICollectionView
coordinator.beginNestedScrollGesture()
let decision = coordinator.updateNestedScrollGesture(
    translation: CGVector(dx: 0, dy: pan.translation(in: view).y),
    velocity: CGVector(dx: 0, dy: pan.velocity(in: view).y)
)
// decision.role: .sheet / .content / .horizontalPassthrough
// decision.velocityHandoff 在交接时携带当前 pan 速度
coordinator.endNestedScrollGesture(velocity: CGVector(dx: 0, dy: pan.velocity(in: view).y))
```

### Intrinsic 档位 + 键盘

```swift
var configuration = PhysicsSheetConfiguration(
    detents: [SheetDetent.intrinsic(minimum: 320, maximum: 660, id: "form")],
    initialDetentID: "form"
)
let coordinator = SheetPhysicsCoordinator(presentedViewController: form, configuration: configuration)
coordinator.contentHeightProvider = { form.measuredContentHeight }
// 转场控制器监听键盘：intrinsic 档位被夹在键盘上方，收起后恢复实测高度。
```

### 不依赖 DisplayLink 也能驱动

```swift
let driver = ManualFrameTickDriver()
let coordinator = SheetPhysicsCoordinator(
    presentedViewController: content,
    configuration: configuration,
    frameDriver: driver
)
coordinator.present(from: presenter)
driver.run(seconds: 1.0)          // 确定性的弹簧播放
XCTAssertEqual(coordinator.state, .settled(detentID: "medium"))
```

## 已在 Codemagic M2 / Xcode 27.2 实测

在 Codemagic `mac_mini_m2`（Apple M2）+ Xcode 27.2 + iOS 模拟器上，以 `SWIFT_STRICT_CONCURRENCY=complete` 与 `SWIFT_TREAT_WARNINGS_AS_ERRORS=YES` 编译并执行测试：

- **共执行 377 个测试，0 失败** —— 0 条 Swift 警告，0 个错误。（376 个通过，1 个跳过：真实 `UIWindow` 呈现冒烟测试在无头 SwiftPM 测试包中自行跳过。）
- Build `6b3251ed6e4dc06bed9322ba`（commit `bbbd6ad`），run 2026-12-28 12:13:01 → 12:15:07 UTC (2 min 6 s end-to-end), test suite 7.07 s (376 passed, 1 skipped: headless UIKit modal-window smoke test)。
- 同一次构建测得的 `XCTMetric` 基准（各 5 轮，原始数值在 the archive's `marketing/metrics.json`）：

| Benchmark | Workload | Mean (RSD) | 5 raw iterations | Peak memory |
|---|---|---|---|---|
| Spring solver · 100k steps | 100,000 closed-form spring evaluations (under / critical / over-damped) | **30.0 ms** (4.8%) | 0.0289 / 0.0318 / 0.0315 / 0.0284 / 0.0288 s | 28.4 MB |
| Velocity projection · 100k snaps | 100,000 projections + biased snap selections (5 detents, 3 snap configs) | **97.0 ms** (15.9%) | 0.0865 / 0.111 / 0.119 / 0.0861 / 0.0808 s | 28.4 MB |
| Nested scroll arbiter · 50k frames | 50,000 frame arbitrations across expand / collapse / handoff cycles | **19.0 ms** (11.9%) | 0.0169 / 0.0186 / 0.0155 / 0.0208 / 0.0214 s | 28.4 MB |
| Detent resolve + layout · 10k rounds | 10,000 resolutions (5 detents) + frame / radius / dimming / scale snapshots | **231.0 ms** (15.8%) | 0.212 / 0.183 / 0.255 / 0.288 / 0.215 s | 26.3 MB |

Debug（`-Onone`）模拟器构建，结果偏保守。物理内核全是值类型运算、无逐帧内存分配；内存峰值一列是 XCTest 运行器的基线进程占用，不是本套件的工作集。轮次间方差主要来自模拟器预热，因此均值旁附上 5 轮原始数值。

![实测，不是估算](assets/03-benchmarks.png)

## 已知边界

- **演示工程不在 CI 中编译。** `Examples/SheetPhysicsDemo` 自带生成的 `.xcodeproj` 供本地运行；Codemagic 只编译并执行 Swift 包、测试与基准。
- **真实 `UIWindow` 上有一次呈现冒烟测试**；所有状态迁移、打断与重入回调都在确定性的 `ManualFrameTickDriver` 上验证。UIKit 的转场生命周期时序在不同 iOS 版本间可能有细微差异。
- **`PhysicsSheetAnimator` 是零时长动画器。** 所有可见运动都来自协调器的帧驱动；`dismiss(animated: true)` 先完成物理收起，再让 UIKit 无动画移除视图控制器。
- **嵌套滚动交接由 sheet 容器上的 pan 手势驱动**（与内部滚动视图同时识别）；仲裁器给出交接速度，滚动视图保留自己的原生 pan，内容不卡顿。
- **背景耦合会缩放 `presentingViewController.view`**，关闭时恢复 transform / 圆角（Reduce Motion 开启时自动禁用）。
- **基准是 CI 机器的 Debug 模拟器数值**，不是真机数值。
- **关闭阈值按越过最小档位的原始拖动距离与向下松手速度判断**；橡皮筋后的视觉位移会小于原始拖动距离。

## 获取

完整源码、测试套件、演示 App 与中英文文档都在 Gumroad —— 一次买断、商业授权、30 天退款：

**[SheetPhysicsKit for iOS — Physics Bottom Sheets + Generation-Token State Machine + UIKit Presentation Layer](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit)** —— **$2.90**

## 系列

十款 UIKit 套件，同一标准——纯 Swift、无 SwiftUI、零第三方依赖，每个数字都由真实 Apple 工具上的 `XCTMetric` 实测；Gumroad 各 `$2.90`，前三款同时上架 Codester 为 `$15`：

| 套件 | 是什么 | 购买 |
|---|---|---|
| **AsyncFeedKit** | 后台 CoreText 排版、ImageIO 降采样与单飞去重解码池，信息流不卡顿。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | 一个 actor 独占令牌、刷新飞行与钥匙串，一百个撞车的 `401` 只花一次刷新。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | 面向逐 token 流式 AI 文本的增量 TextKit 2 排版：只重排一个块，只写一次 text storage。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | 面向 iOS REST App 的离线优先写队列：WAL 持久化、幂等重放、合并、退避与 409 冲突。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **VoiceSessionKit** | 面向 iOS 的实时语音会话引擎：会话状态机、打断策略、零分配 PCM 环形缓冲、vDSP 频谱、能量 VAD 与 UIKit 控件。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **ResumableUploadKit** | 经得起断网与 App 被杀的大文件上传：actor 协调器拒绝陈旧结果、流式分片 SHA-256/MD5/CRC-32、自适应分片、双槽防崩溃清单与 UIKit 进度中心。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **SheetPhysicsKit** *（本款）* | 物理驱动的底部弹窗：闭式解弹簧、带精确反解的橡皮筋、UIScrollView 同款投影与 `snapBias`、带 generation 令牌的状态机、嵌套滚动仲裁器、键盘 + intrinsic 档位、Reduce Motion / VoiceOver 与纯 UIKit 转场层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **AgendaGridKit** | 扛得住夏令时、重叠与真实拖拽的日历时间轴：显式 Calendar 时间轴（23 h / 25 h 日）、带列宽扩展的重叠簇、带 `+N more` 的全天横幅、O(log N + K) 区间索引、吸附策略、generation 令牌异步提交 + 撤销/重做、可回收的可访问 UIKit 层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **TileCropKit** | 大图分片：EXIF 感知金字塔 + 缩放滞回、旋转视口 SAT 分片选择、带字节上限 LRU 与 generation 令牌的 actor 解码池、闭式内接裁剪几何、拖动合并撤销、分条带 PNG/JPEG/HEIC 导出与纯 UIKit 裁剪层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **BiometricLockKit** | 像系统那样锁住 App：Face ID / Touch ID 与录入变更检测、加盐 150,000 轮 PBKDF2 PIN 与常数时间比对、无视改时钟的退避限制器、generation 令牌锁状态、切后台隐私遮罩与可访问的纯 UIKit 锁屏（200 项测试、0 警告）。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |

> **想要全部 10 款？** 直接入手 **[Swift/UIKit 10-in-1 全家桶 — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit-bundle)**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试、0 失败、0 警告 · 30 天退款）。

## 许可

商业授权，一次买断。详见 [`LICENSE.md`](LICENSE.md)。非开源；禁止再分发源码。
