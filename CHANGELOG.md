# Changelog — SheetPhysicsKit

Public summary for the showcase repository. The full changelog ships inside the commercial
archive.

## [1.0.0] — 2026-12-28

First public release. Verified on Codemagic `mac_mini_m2` (Apple M2) / Xcode 27.2 /
iOS Simulator with `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`: **377 tests, 0 failures, 0 Swift warnings, 0 errors**
(build `6b3251ed6e4dc06bed9322ba`, commit `bbbd6adf21e006d6c29256e5139030fd18229186`,
≈ 126 s end-to-end, test suite 7.07 s; 376 passed, 1 skipped — the headless UIKit
modal-window smoke test skips itself in the SwiftPM test bundle).

### Highlights

- **`SpringSolver` (closed-form damped spring)** — exact analytic under-damped, critically
  damped and over-damped solutions; `state(at:)`, `energy(at:)`, tolerance `settlingTime`,
  `sampledCurve`, and `retargeting(to:after:parameters:)` with zero-jump position/velocity
  continuity. No timestep integration.
- **`RubberBand`** — Apple-style `f(x)=d·xc/(xc+d)` with independent positive/negative
  coefficients and dimensions, `dampedOffset(for:)`, exact `rawOvershoot(forDampedOffset:)`,
  `clamped(_:in:)` and `rawValue(forClampedHeight:in:)`.
- **`VelocityProjector`** — UIScrollView-style per-millisecond projection `(v/1000)·r/(1−r)`
  with rates 0.998 / 0.99, biased commit thresholds from one `snapBias`, `minimumSnapDistance`,
  `velocityThreshold`, and a selection result with reason, target ID, and projection numbers.
- **`SheetStateMachine`** — explicit lifecycle (`hidden`, `presenting`, `settled`, `dragging`,
  `settling`, `dismissing`, `dismissed`) with a monotonic `generation` token that rejects stale
  completions, plus applied / ignored / rejected / stale counters.
- **`NestedScrollArbiter`** — pure frame arbiter for bottom sheet vs inner scroll view:
  direction lock, horizontal passthrough, expand-to-largest then content, content-to-top then
  collapse, overscroll counted as top, bounce lock, minimum lock vs dismiss pull, velocity
  handoff.
- **`KeyboardCoordinator` / `SheetDetentResolver`** — sort, dedupe within 0.5 pt with ID
  aliases, clamp to floor / ceiling / top gap / safe area / keyboard; remember and restore a
  valid pre-keyboard detent.
- **`AccessibilityMotionAdapter`** — Reduce Motion plans (cross-fade present/dismiss, linear
  detent changes, immediate drag), VoiceOver escape policy, custom detent rotor,
  announcements (EN / 中文), Dynamic Type intrinsic recompute.
- **Pure-UIKit presentation layer** — `PhysicsSheetCoordinator` (`@MainActor`),
  `PhysicsSheetPresentationController`, zero-duration `PhysicsSheetAnimator`,
  `SheetContainerView` / `SheetGrabberView`, `CADisplayLinkDriver` + deterministic
  `ManualFrameTickDriver`, width-capped iPad frame, background scale/corner coupling,
  tappable dimming, keyboard observer.
- **Demo** — `Examples/SheetPhysicsDemo`: pure-UIKit app with its own Xcode project (9 Swift
  sources, no storyboard): multi-detent + backdrop scale, nested-scroll handoff, keyboard +
  intrinsic form, live physics tuner with metrics overlay.
- **Tests & benchmarks** — 14 test files + shared support, 377 XCTest cases including four
  `XCTMetric` benchmarks: Spring solver 100k steps 30.0 ms (RSD 4.8%); Velocity projection
  100k snaps 97.0 ms (15.9%); Nested scroll arbiter 50k frames 19.0 ms (11.9%); Detent resolve
  + layout 10k rounds 231.0 ms (15.8%) — Debug `-Onone` simulator build, 5 iterations each.

### Notes

- No SwiftUI, no third-party dependencies, no `.unsafeFlags`.
- The demo project is not compiled in CI; only the Swift package and its tests are.
- Benchmarks are Debug simulator numbers from the CI machine, not device numbers.
