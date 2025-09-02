# App startup refactor — remove initialization splash and background sync

- Goal: Launch directly into `GameHomeView` with no blocking initialization UI; perform logging setup, store validation/recovery, and sync enablement in the background.
- Scope: iOS app root (`PickleballGameTracker/PickleballGameTrackerApp.swift`) and related initialization surfaces; confirm watchOS remains instant with background logging/sync.
- Outcomes: Faster perceived launch, resilient background initialization, and clean logging with zero concurrency warnings.

## Summary

The iOS startup now launches `AppNavigationView` immediately. Logging sinks are configured asynchronously in `PickleballGameTrackerApp.init()`, and the SwiftData model container is injected at the app root via `.modelContainer(SwiftDataContainer.shared.modelContainer)`. Store validation and diagnostics run in a non‑blocking background task inside `AppNavigationView`'s `.task`, and device sync is enabled once the context is available. Errors surface via structured logs; no blocking splash is shown.

## Structure & key types

- iOS entry point: `PickleballGameTracker/PickleballGameTrackerApp.swift`
- App shell: `PickleballGameTrackerPackage/.../App/Navigation/AppNavigationView.swift`
- Storage/runtime:
  - `PickleballGameTrackerCorePackage/.../SwiftDataContainer.swift`
  - `PickleballGameTrackerCorePackage/.../Logging/*`
  - `PickleballGameTrackerCorePackage/.../ActiveGameStateManager.swift`
  - `PickleballGameTrackerCorePackage/.../SwiftDataStorage.swift`
- watchOS entry point (unchanged behavior): `PickleballGameTrackerWatch/PickleballGameTrackerWatchApp.swift`

## Behavioral changes

- Root shows `AppNavigationView` immediately; no `InitializationView` gating.
- Background initialization:
  - Configure `LoggingService` sinks (`OSLogSink`, `ConsoleSink`) in `App.init()`.
  - Inject SwiftData model container at root via `.modelContainer(...)`.
  - Validate/recover SwiftData store with `SwiftDataContainer.validateAndRecoverStore()` in a detached background task from `AppNavigationView`.
  - Log container statistics via `getContainerStatistics()`; avoid returning non‑Sendable dictionaries across actor boundaries.
  - Enable device sync via `ActiveGameStateManager.setSyncEnabled(true)` once configured with the current `ModelContext` and `SwiftDataGameManager`.
- Error handling: log via `Log.error` and optionally present a non‑blocking banner/toast; no blocking UI.

## Deterministic commands

```bash
# iOS — build (pinned destination)
cd "/Users/ethanhanderson/Documents/Development/eha dev/MatchTally Explorations/Pickleball Game Tracker" && \
  xcodebuild -workspace "PickleballGameTracker.xcworkspace" \
  -scheme "PickleballGameTracker" \
  -destination "platform=iOS Simulator,name=iPhone 16" build

# watchOS — build (pinned destination) to ensure no regressions
cd "/Users/ethanhanderson/Documents/Development/eha dev/MatchTally Explorations/Pickleball Game Tracker" && \
  xcodebuild -workspace "PickleballGameTracker.xcworkspace" \
  -scheme "PickleballGameTrackerWatch" \
  -destination "platform=watchOS Simulator,name=Apple Watch Series 10 (46mm)" build
```

## Test touchpoints

- `PickleballGameTrackerUITests` smoke: cold launch → Games tab visible
- Core tests: `SwiftDataIntegrationTests` (container health)
- Core/domain tests: `GameCoreTests`

## Change impact

- iOS app root decoupled from initialization completion; no splash screen.
- Background validation/logging adheres to Swift 6 strict concurrency (@MainActor for UI, actors for services).
- watchOS unchanged; background logging remains non‑blocking.

## Risks and mitigations

- Risk: Early UI interacts with storage before validation completes.
  - Mitigation: `SwiftDataContainer.shared.modelContainer` is created up-front; validation runs in background.
- Risk: Concurrency issues from crossing actor boundaries.
  - Mitigation: Use Sendable types (`ContainerStatistics`) in logs; avoid returning `[String: Any]` across actors.
- Risk: User awareness of background errors.
  - Mitigation: Structured logs; optional non‑blocking banner.

## Validation checklist

- [x] Cold launch shows `AppNavigationView` immediately; no Initialization splash.
- [x] Logging sinks configured and diagnostics logged without blocking UI.
- [x] SwiftData store validation/recovery runs in background; app remains responsive.
- [x] Sync enablement occurs once context available; optional status indicator is non‑blocking.
- [x] iOS and watchOS builds green on pinned destinations; zero Swift 6 concurrency warnings.
