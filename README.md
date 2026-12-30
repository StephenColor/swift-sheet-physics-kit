![SheetPhysicsKit](assets/gumroad-cover-1280x720.png)

# SheetPhysicsKit

**Bottom sheets with real physics — and a state machine that never lies.**

Every bottom sheet in every app runs into the same failures. A sheet springs back and
oscillates forever because the damping was picked by eye. A drag interrupts a settle and the
old completion flips the sheet back to the wrong detent. Dismiss is half-way down, the user
pulls it back up, and the late dismissal callback tears it off screen anyway. A list inside
the sheet has its own bounce and fights the sheet's collapse gesture. The keyboard covers the
form and, when it hides, the sheet stays stranded on a detent that no longer fits. VoiceOver
has no way to reach the detents, and Reduce Motion is ignored.

`SheetPhysicsKit` is the layer that gets those right, once: a value-type physics core (exact
closed-form damped spring, rubber band with an exact inverse, UIScrollView-style velocity
projection with one `snapBias`, generation-tokened state machine, nested-scroll arbiter,
keyboard coordinator, accessibility motion adapter) behind a pure-UIKit presentation layer
(`UIPresentationController` + `FrameTickDriver`-driven `SheetPhysicsCoordinator`, grabber,
clipped container, scaled backdrop).

Pure Swift · UIKit · iOS 15+ · CoreGraphics + QuartzCore only · no third-party dependencies ·
no SwiftUI · Swift strict-concurrency clean, warnings as errors

**[English](README.md) · [中文](README_ZH.md)**

---

## Demo — see it run first

The download ships **`Examples/SheetPhysicsDemo`**, a complete UIKit demo app with its own
Xcode project (`SheetPhysicsDemo.xcodeproj`, 9 Swift sources, no storyboard), pure UIKit and
no network:

- **Multi-detent & background scale** — small / compact 310 pt / medium / large detents,
  grabber, dimming, corner-radius interpolation and the presenting view scaling and rounding
  behind the sheet;
- **Nested scroll handoff** — a 40-row `UITableView` inside the sheet: scroll at Large, drag
  down at the top to collapse, drag up to expand back to Large first;
- **Keyboard + intrinsic form** — one intrinsic detent measured from the form, clamped above
  the keyboard, restored when it hides;
- **Live physics tuner** — damping ratio, stiffness, snap bias, flick threshold, deceleration
  rate and rubber-band coefficient sliders, Reduce Motion / dark / RTL switches and a live
  metrics overlay (height, velocity, generation, frames, state).

Open `Examples/SheetPhysicsDemo/SheetPhysicsDemo.xcodeproj` in Xcode, pick an iPhone simulator,
press Run.

> **Honest note.** The demo project ships as source; it is **not** compiled by the CI run —
> the 377 tests and the benchmarks below cover the Swift package, executed on the iOS
> Simulator. `assets/04-ui-mockup.png` is a labelled component-spec
> **illustration**, not a simulator screenshot.

## Why it is not a `UIPanGestureRecognizer` + `UIView.animate`

A pan handler plus a `UIView.animate` call works for one detent on a calm day. The hard part
of a sheet is everything that happens *between* animations: a second gesture arriving
mid-flight, a completion that belongs to an animation that no longer exists, a scroll view
that owns the same finger, a keyboard changing the ceiling, an intrinsic detent that grows
with Dynamic Type.

| Naive bottom sheet | SheetPhysicsKit |
|---|---|
| A dropped frame or a late callback moves the sheet to the wrong detent | Exact analytic spring (`SpringSolver`): position and velocity at any elapsed time come from the closed-form solution — no timestep integration, no drift; a completion must quote its `generation` or is dropped as stale |
| Drag interrupts a settle and the sheet jumps | `retargeting(to:after:)` continues from the instantaneous `(position, velocity)` pair — zero jump |
| Rapid `setDetent` calls race; dismiss is reversed but the old completion still fires | `SheetStateMachine` bumps a monotonic `generation` on every superseding transition; drag interrupts settle, dismiss cancels back to a detent, detent removed mid-settle — all covered |
| Flick feels different from UIScrollView | `VelocityProjector` uses the same per-millisecond deceleration formula (`(v/1000)·r/(1−r)`) with UIScrollView's own rates (0.998 / 0.99) |
| Snapping is "nearest detent", which is either too eager or too sticky | One `snapBias` in [0, 1] sets biased commit thresholds (up: `hᵢ + b·Δ`; down: `hᵢ + (1−b)·Δ`), plus `minimumSnapDistance` and `velocityThreshold` for slow drags vs flicks |
| Dragging past the smallest detent either hard-clamps or flies away | `RubberBand` `f(x)=d·xc/(xc+d)`, symmetric or asymmetric, with an exact inverse below the asymptote; `allowsDismiss` decides whether past-minimum means dismiss or a locked rubber band |
| A scroll view at its top rubber-bands while the sheet tries to collapse | `NestedScrollArbiter` (pure): direction lock, overscroll counted as top, top bounce locked while the sheet collapses, expand-first-then-content, velocity handoff |
| The inner list and the sheet fight over the same pan | One owner per tick, decided deterministically; a handoff forwards the pan velocity to the new owner |
| Keyboard covers the form; after hiding, the sheet sits on an out-of-bounds detent | `KeyboardCoordinator` remembers the pre-keyboard detent, clamps detents above the keyboard, restores a valid detent on hide |
| Reduce Motion and VoiceOver are afterthoughts | `AccessibilityMotionAdapter`: cross-fade present / dismiss, linear detent changes, no overshoot; escape policy, custom detent rotor, announcements (EN / 中文), Dynamic Type intrinsic recompute |
| Intrinsic detents only work on one screen size | `SheetDetentResolver` sorts, deduplicates within 0.5 pt (with ID aliases), clamps to global floor / ceiling / top gap / keyboard / safe area |

## What is inside

**Core (pure value types, 100 % deterministic, no UIKit coupling).**

- **`SheetDetent` / `SheetDetentResolver`** — kinds `points`, `fraction`, `intrinsic(minimum:maximum:)`
  and `safeArea(inset:)`; presets `small`, `medium`, `large`; safe-area handling
  `extendToEdge` / `padContent` / `automatic`; per-detent keyboard behaviour
  (`avoidKeyboard` / `extendBehindKeyboard`); global floor / preferred ceiling / top gap;
  sorting, duplicate-ID replacement, height deduplication (0.5 pt tolerance) with alias
  lookup, clamping flags.
- **`SpringSolver`** — closed-form under-damped / critically damped / over-damped solutions,
  `state(at:)`, `energy(at:)`, tolerance-based `settlingTime`, `sampledCurve`, zero-jump
  `retargeting(to:after:parameters:)`; sanitised inputs; undamped springs never report a
  settling time.
- **`RubberBand`** — `dampedOffset(for:)`, exact `rawOvershoot(forDampedOffset:)`,
  `clamped(_:in:)`, `rawValue(forClampedHeight:in:)`; independent positive/negative
  coefficient and dimension.
- **`VelocityProjector`** — `projectedDistance(forVelocity:)`, `projectedEnd`, biased
  threshold selection, `selectTarget` returning the target plus projection numbers and the
  reason (`projected`, `biasedThreshold`, `minimumDistanceHold`, `alreadyAtDetent`,
  `singleCandidate`).
- **`SheetStateMachine`** — states `hidden`, `presenting`, `settled(detentID)`, `dragging`,
  `settling(targetID)`, `dismissing`, `dismissed`; events `present`, `presentationCompleted`,
  `dragBegan`, `dragEnded`, `dragEndedWithDismiss`, `setDetent`, `detentSettled`, `beginDismiss`,
  `cancelDismiss`, `dismissCompleted`, `activeDetentRemoved`, `resetToHidden`; monotonic
  `generation`, stale / rejected / ignored / applied counters.
- **`NestedScrollArbiter`** — `ScrollArbiterInput` → `ScrollArbiterDecision`: role, handoff flag,
  `velocityHandoff`, `lockContentBounceAtTop`, `locksSheetAtMinimum`, `locksSheetAtMaximum`,
  `rubberBandSheet`, reason; tick counters; `begin` / `process` / `end` / `reset`.
- **`KeyboardCoordinator`** — show / hide / repeated-show, clamped flags, restored detent,
  animation duration + curve, active detent always contained in the resolution.
- **`AccessibilityMotionAdapter`** — `motionPlan` per transition kind, `escapeAction`,
  `rotorEntries`, announcements, `recomputeIntrinsicDetents` on content size category change.
- **`SheetGeometry`** — progress, corner-radius interpolation, eased dimming curve,
  background scale and coupled corner radius, width-capped bottom-anchored frame.

**UIKit layer (all `@MainActor`, no SwiftUI).**

- **`PhysicsSheetConfiguration`** — detents, initial detent, dismissal policy and thresholds,
  spring, snap, rubber band, geometry, grabber, theme (light/dark value-type palettes),
  background scaling, dimming, accessibility; every value sanitised at construction.
- **`SheetPhysicsCoordinator`** — presents, settles, cycles detents, dismisses, cancels
  dismissal, drives interactive drag (rubber-band bounds, dismiss distance / velocity), nested
  scroll handoff (`registerScrollView` / `updateNestedScrollGesture` / `endNestedScrollGesture`
  plus `attachPanGesture`), live physics (`spring`, `snapConfiguration`, `rubberBand`), live
  detent mutation (`setDetents` / `addDetent` / `removeDetent`), keyboard, container/trait
  updates, VoiceOver escape / rotor / increment / decrement, callbacks and diagnostics.
- **`PhysicsSheetPresentationController`** — custom `UIPresentationController`: bottom-anchored,
  width-capped (iPad) frame; clipped rounded `SheetContainerView`; tappable dimming control;
  background scale + corner radius coupling; VoiceOver modal; accessibility rotors; keyboard
  observer; layout reconciliation on rotation / Split View / preferred content size.
- **`PhysicsSheetTransitioningDelegate` / `PhysicsSheetAnimator`** — zero-duration animator;
  all motion is driven by the coordinator's frame driver.
- **`SheetContainerView` / `SheetGrabberView`** — dynamic light/dark surface, continuous top
  corners, shadow, grabber strip with adjustable VoiceOver traits, escape handler.
- **`FrameTickDriver`** — `CADisplayLinkDriver` (main run loop, common modes, weak proxy) and
  `ManualFrameTickDriver` (deterministic stepping for tests and previews).
- **`SheetKeyboardObserver`** — selector-based keyboard notifications → overlap height,
  duration, curve (no non-Sendable closure handed to `NotificationCenter`).

**Demo, tests, benchmarks.** `Examples/SheetPhysicsDemo` is a complete UIKit demo with its own
Xcode project generated by `tool/make_demo_project.py` (9 Swift sources, no storyboard).
The XCTest suite (14 test files + shared support, 377 test cases) covers the spring
solver against an RK4 reference, rubber-band monotonicity and inverse, projection and biased
snapping up/down, every state-machine transition and stale generation, the full
nested-scroll matrix, keyboard clamp/restore, Reduce Motion plans, rotor/announcements,
Dynamic Type recompute, geometry, configuration, coordinator lifecycle, interruption and
re-entrant callbacks, all UIKit components (Dynamic Type, dark mode, RTL, VoiceOver) and
four `XCTMetric` benchmarks.

![Architecture and gesture pipeline](assets/02-architecture.png)

*`assets/02-architecture.png` — core value types, coordinator, UIKit layer and
the gesture pipeline.*

![Bottom sheet — component spec illustration](assets/04-ui-mockup.png)

*`assets/04-ui-mockup.png` — labelled component-spec illustration, not a
simulator screenshot.*

## Quick start

```swift
import SheetPhysicsKit

// 1. Describe the detents and physics.
var configuration = PhysicsSheetConfiguration(
    detents: [.small, .medium, .large],
    initialDetentID: "medium",
    spring: .snappy,
    snap: SheetSnapConfiguration(snapBias: 0.5, minimumSnapDistance: 12, velocityThreshold: 250)
)
configuration.grabber.hidesAtLargestDetent = true
configuration.backgroundScalingEnabled = true

// 2. Create the content and the coordinator.
let content = MySheetViewController()
let coordinator = SheetPhysicsCoordinator(presentedViewController: content, configuration: configuration)

// 3. Present it from any view controller.
coordinator.present(from: self)

// 4. Drive it.
coordinator.setDetent(id: "large")
coordinator.cycleDetent(.smaller)
coordinator.dismiss()
```

### Nested scroll handoff

```swift
coordinator.registerScrollView(tableView)        // UIScrollView / UITableView / UICollectionView
coordinator.beginNestedScrollGesture()
let decision = coordinator.updateNestedScrollGesture(
    translation: CGVector(dx: 0, dy: pan.translation(in: view).y),
    velocity: CGVector(dx: 0, dy: pan.velocity(in: view).y)
)
// decision.role: .sheet / .content / .horizontalPassthrough
// decision.velocityHandoff carries the pan velocity across a handoff
coordinator.endNestedScrollGesture(velocity: CGVector(dx: 0, dy: pan.velocity(in: view).y))
```

### Intrinsic detent + keyboard

```swift
var configuration = PhysicsSheetConfiguration(
    detents: [SheetDetent.intrinsic(minimum: 320, maximum: 660, id: "form")],
    initialDetentID: "form"
)
let coordinator = SheetPhysicsCoordinator(presentedViewController: form, configuration: configuration)
coordinator.contentHeightProvider = { form.measuredContentHeight }
// The presentation controller observes the keyboard: the intrinsic detent is
// clamped above it, and restored to the measured height when it hides.
```

### Driving it without a display link

```swift
let driver = ManualFrameTickDriver()
let coordinator = SheetPhysicsCoordinator(
    presentedViewController: content,
    configuration: configuration,
    frameDriver: driver
)
coordinator.present(from: presenter)
driver.run(seconds: 1.0)          // deterministic spring playback
XCTAssertEqual(coordinator.state, .settled(detentID: "medium"))
```

## Verified on Codemagic M2 / Xcode 27.2

Compiled and tested on Codemagic `mac_mini_m2` (Apple M2) with Xcode 27.2 on the iOS
Simulator, under `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`:

- **Executed 377 tests, 0 failures** — 0 Swift warnings, 0 errors. (376 passed, 1 skipped: the real-`UIWindow` modal smoke test skips itself in the headless SwiftPM test bundle.)
- Build `6b3251ed6e4dc06bed9322ba` (commit `bbbd6ad`), run 2026-12-28 12:13:01 → 12:15:07 UTC (2 min 6 s end-to-end), test suite 7.07 s (376 passed, 1 skipped: headless UIKit modal-window smoke test).
- `XCTMetric` benchmarks measured in that same run (5 iterations each, raw values in
  the archive's `marketing/metrics.json`):

| Benchmark | Workload | Mean (RSD) | 5 raw iterations | Peak memory |
|---|---|---|---|---|
| Spring solver · 100k steps | 100,000 closed-form spring evaluations (under / critical / over-damped) | **30.0 ms** (4.8%) | 0.0289 / 0.0318 / 0.0315 / 0.0284 / 0.0288 s | 28.4 MB |
| Velocity projection · 100k snaps | 100,000 projections + biased snap selections (5 detents, 3 snap configs) | **97.0 ms** (15.9%) | 0.0865 / 0.111 / 0.119 / 0.0861 / 0.0808 s | 28.4 MB |
| Nested scroll arbiter · 50k frames | 50,000 frame arbitrations across expand / collapse / handoff cycles | **19.0 ms** (11.9%) | 0.0169 / 0.0186 / 0.0155 / 0.0208 / 0.0214 s | 28.4 MB |
| Detent resolve + layout · 10k rounds | 10,000 resolutions (5 detents) + frame / radius / dimming / scale snapshots | **231.0 ms** (15.8%) | 0.212 / 0.183 / 0.255 / 0.288 / 0.215 s | 26.3 MB |

Measured on a Debug (`-Onone`) simulator build, so these are conservative. The physics core
is value-type arithmetic with no per-frame allocations; the process-peak memory column is the
XCTest runner's baseline, not the kit's working set. Run-to-run variance is dominated by
simulator warm-up, which is why the raw iterations are listed next to the mean.

![Measured, not estimated](assets/03-benchmarks.png)

## Honest boundaries

- **The demo project is not compiled in CI.** `Examples/SheetPhysicsDemo` has its own generated
  `.xcodeproj` for you to run locally; only the Swift package, its tests and the benchmark
  suite were compiled and executed on Codemagic.
- **Live presentation is smoke-tested on a real `UIWindow`**, while every state transition,
  interruption and re-entrant callback is covered on the deterministic `ManualFrameTickDriver`.
  UIKit's presentation lifecycle timing can differ subtly between iOS releases.
- **`PhysicsSheetAnimator` is a zero-duration animator.** All visible motion comes from the
  coordinator's frame driver; `dismiss(animated: true)` performs the physics dismissal first
  and only then asks UIKit to remove the view controller without animation.
- **Nested scroll handoff drives the sheet from a pan gesture on the sheet container** that
  recognises simultaneously with the inner scroll view; the arbiter reports the handoff
  velocity, and the scroll view keeps its own native pan so content never stalls.
- **The backdrop coupling scales `presentingViewController.view`** while the sheet is up and
  restores its transform / corner radius on dismissal (disabled when Reduce Motion is on).
- **Benchmarks are Debug simulator numbers** from the CI machine, not device numbers.
- **Dismissal thresholds are evaluated on raw drag distance past the smallest detent** and on
  downward release velocity; the rubber-banded visual offset is intentionally smaller than
  the raw drag.

## Get it

Full source, the test suite, the demo app and the English + Chinese documentation are on
Gumroad — one-time purchase, commercial licence, 30-day refund:

**[SheetPhysicsKit for iOS — Physics Bottom Sheets + Generation-Token State Machine + UIKit Presentation Layer](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit)** — **$2.90**

## The series

Ten UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every
number measured by `XCTMetric` on real Apple tooling; `$2.90` each on Gumroad, the first
three also on Codester at `$15`:

| Kit | What it is | Buy |
|---|---|---|
| **AsyncFeedKit** | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | Offline-first write queue for iOS REST apps: WAL durability, idempotent replay, coalescing, backoff and 409 conflicts. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **VoiceSessionKit** | Real-time voice session engine for iOS: session state machine, barge-in policies, zero-allocation PCM ring buffer, vDSP spectrum, energy VAD and UIKit controls. | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **ResumableUploadKit** | Resumable uploads that survive the network and the app being killed: actor coordinator with stale-result rejection, streaming chunk SHA-256/MD5/CRC-32, adaptive part sizing, dual-slot crash-safe manifests and a UIKit progress center. | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **SheetPhysicsKit** *(this kit)* | Physics-driven bottom sheets: closed-form spring, rubber band with exact inverse, UIScrollView-style projection and `snapBias`, generation-tokened state machine, nested-scroll arbiter, keyboard + intrinsic detents, Reduce Motion / VoiceOver and a pure-UIKit presentation layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **AgendaGridKit** | Calendar timelines that survive DST, overlaps and real drags: explicit-Calendar time axis (23 h / 25 h days), overlap clusters with column-span expansion, all-day banners with `+N more`, O(log N + K) interval index, snapping policy, generation-tokened async commits with undo/redo, recycled accessible UIKit layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **TileCropKit** | Big images, tiled: EXIF-aware pyramid with zoom hysteresis, rotated viewport SAT tile selection, actor decode pool with byte-bounded LRU and generation tokens, closed-form inscribed crop geometry, coalescing undo, strip-sampled PNG/JPEG/HEIC export and a pure-UIKit crop layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |
| **BiometricLockKit** | Lock it like the system does: Face ID / Touch ID with enrolment-change detection, salted 150,000-round PBKDF2 PIN with constant-time compare, backoff that ignores clock changes, generation-tokened lock state, app-switcher privacy curtain and an accessible pure-UIKit lock screen (200 tests, 0 warnings). | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit) |

> **Want all 10 kits?** Get the **[Swift/UIKit 10-in-1 Bundle — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-sheet-physics-kit-bundle)** (vs $29.00 individually · save $9.10 / 31% · 2,133 tests, 0 failures, 0 warnings · 30-day refund).

## Licence

Commercial licence, one-time purchase. See [`LICENSE.md`](LICENSE.md).
Not open source; redistribution of the source is not permitted.
