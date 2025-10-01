# Live Feature (Active Game)

- **Document name**: Active Game Feature
- **Category**: features
- **Area**: cross-cutting (iOS, watchOS, SharedGameCore)

## Summary

- **Purpose**: Describe the active gameplay experience, controls, timer, and rule enforcement integrations.
- **Scope**: In-game UI/flows for iOS/watchOS and coordination with managers; excludes history and catalog.
- **Outcome**: Readers understand how scoring and game state are managed in the UI.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-09-17
- **Status**: updated
- **Version**: v0.5 renamed to Live

## Architecture Context

- **Layer**: presentation with domain integrations (`ActiveGameStateManager`, `SwiftDataGameManager`)
- **Entry points**: iOS `LiveView` (sheet from `AppNavigationView`), watchOS `WatchActiveGameView`
- **Dependencies**: `SharedGameCore` managers/models, `DesignSystem`
- **Data flow**: Controls → `ActiveGameStateManager` → mutate `Game` and persist via `SwiftDataGameManager`/`SwiftDataStorage`

## Responsibilities

- **Core responsibilities**:
  - Present scoring controls, timer controls, and game toolbar/actions
  - Reflect and mutate current game state safely and responsively
- **Non-goals**:
  - Implement full rules engine in UI (handled in core; enforcement gaps noted below)

## Structure & Key Types

- **Primary types**:
  - iOS: `LiveView`, components (`LiveToolbar`, `SideScoreCard`, `ServeBezel`, `TimerCard`, `GameControlButton`, `GameEventsHistoryView`, `GlobalActionsView`)
  - watchOS: `WatchActiveGameView`, `WatchActiveGameSettingsView`, `ScoreControlsView`
  - Core: `ActiveGameStateManager`, `SwiftDataGameManager`
- **File locations**: iOS `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/**`, watchOS `PickleballGameTrackerWatchPackage/Sources/GameTrackerWatchFeature/Features/ActiveGame/**`, core services under `PickleballGameTrackerCorePackage/Sources/Core/**`
- **Initialization**: Managers configured in iOS `AppNavigationView` and used by active game views; watchOS uses `ActiveGameStateManager.shared`
- **Modern APIs**: watchOS currently uses WatchKit haptics; planned migration to SwiftUI `SensoryFeedback`

## Platform Sections (use as needed)

- **iOS**: Full‑screen cover presentation from the TabView bottom accessory with a native zoom navigation transition for opening; custom drag handle and swipe interaction emulate sheet behavior. See Apple docs: [View.containerBackground(\_:for:)](<https://developer.apple.com/documentation/swiftui/view/containerbackground(_:for:)>), [ZoomNavigationTransition](https://developer.apple.com/documentation/swiftui/zoomnavigationtransition), and [NavigationTransition](https://developer.apple.com/documentation/swiftui/navigationtransition).
- **watchOS**: Two-tab internal view (controls/score); settings sheet for game options

## Data & Persistence

- **Models**: `Game` as SwiftData `@Model` with related `GameEvent` entries for in-game logging
- **Container**: Provided at app root
- **Storage**: Saves and updates via `SwiftDataGameManager` → `SwiftDataStorage`

## State & Concurrency

- **UI isolation**: `@MainActor`
- **Observable state**: Managers are `@Observable`; bindable game state via `@Bindable`
- **Actors/Sendable**: All shared types `Sendable`; no cross-actor shared mutation

## Navigation & UI

- **Patterns**: iOS sheet with `NavigationStack`; watchOS `NavigationStack` inside tabs
- **Destinations**: Internal settings sheet (watchOS)
- **Components**: Toolbar, score cards, serve bezel, timer card, grid controls
- **Design System**: All styling via tokens

### Status indicators (Match Point, Serving)

- **Intent**: Provide lightweight state cues without disrupting layout.
- **Placement**: Trailing overlay in the score card header using a ZStack to prevent layout shift.
- **Visibility rules**:
  - **Match Point**: Visible when `Game.isAtMatchPoint(team:)` is true for that card’s team.
  - **Serving**: Visible when the card’s team is serving and the game is not completed (`game.currentServer == team && !game.isCompleted`).
- **Animation rules (labels only)**:
  - Icons appear immediately when visible; labels animate independently and may be deferred.
  - Match Point label animates on first appearance and whenever the game is active; on resume, if still at match point, its animation is explicitly retriggered.
  - Serving label animates when it becomes visible during active play and is not immediately after a resume; otherwise it remains icon‑only.
- **Priority & deferral**:
  - Match Point label takes priority over Serving label. When both are eligible, Serving’s label defers while Match Point’s label is visible.
  - Deferral is label‑only: icons remain visible; only text waits. Deferral is implemented in the capsule via a short wait loop that exits when the higher‑priority label collapses.
- **Pause/Resume behavior**:
  - Pause: both indicators remain icon‑only.
  - Resume: Serving label is suppressed briefly (~300ms) to avoid noisy motion; Match Point label replays if applicable.

#### Acceptance criteria

- Indicators never shift surrounding layout; icons appear immediately when visible.
- Match Point text has precedence; Serving text never overlaps with Match Point text.
- Serving text animates only during active play and not immediately after resume.
- On resume, if still at match point, the Match Point label animation replays; Serving label remains icon‑only during the resume grace window.
- On pause, both indicators render icon‑only; no text animation occurs.

#### Code anchors

- iOS: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Components/SideScoreCard.swift` — `StatusIndicatorCapsule`, overlay composition, and visibility/animation gates.
- iOS: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Screens/LiveView.swift` — passes `isGameActive` to score cards.

## Systems Integration

- **Logging**: Events for actions (start/pause/reset/end, score changes)
- **Sync**: `ActiveGameSyncService` awareness via state manager
- **Haptics**: Feedback on scoring and key actions via SwiftUI `SensoryFeedback` API (watchOS) and `HapticFeedbackService` (iOS)

## Error Handling

- **Typed errors**: Storage errors surfaced; minimal user prompts (alerts)
- **User surfaces**: End game alert; error surfaces when persistence fails

## Testing & Performance

- **Tests**: Basic scoring flow, timer behavior, persistence updates
- **Performance**: Keep updates snappy; avoid heavy work in `body`; debounce animations

## Open Questions & Future Work

- **Gaps**: Serving rotation is modeled but not enforced in UI (tracked in 1.3-a)
- **Planned extensions**: Enforce serving rotation; prepare hooks for realtime collaboration (v1.0)

---

## Enforcement semantics (v0.3)

- UI enforces legal transitions with friendly surfaces and logs; no blocking spinners.
- Score changes are allowed only when `Game.gameState == .playing`. Attempts when paused throw `GameError.cannotScoreWhenPaused` and are surfaced via non-blocking UI feedback. Haptics optional.
- Manual server/player changes are only allowed when not actively playing (pause required). Attempts during play throw `GameError.illegalServerChangeDuringPlay` or `GameError.illegalServingPlayerChangeDuringPlay`.
- Side switching follows variation rule `GameVariation.sideSwitchingRule` and is applied automatically in `Game.scorePoint{1,2}`; when a side switch occurs we emit `LogEvent.sidesSwitched` and trigger a subtle serve-change haptic.
- All user actions are logged via `LoggingService` (`ConsoleSink`/`OSLogSink`). No `print`.

### Code anchors

- `PickleballGameTrackerCorePackage/Sources/Core/Services/SwiftDataGameManager.swift` — enforcement/typed errors
- `PickleballGameTrackerCorePackage/Sources/Core/Models/Game.swift` — rotation/side switching calculation
- iOS/watchOS Active Game views — display-only; actions delegate to managers and surface errors
- watchOS haptic feedback — implemented using SwiftUI `SensoryFeedback` with state triggers

### Validation checklist (enforcement)

- Illegal scoring while paused is blocked with a friendly message; no crashes.
- Manual serving changes during play are blocked; changes allowed when paused.
- Logs present for score, serve changes, side switches; haptics on serve/score where enabled.

### Serve flows (singles & doubles)

- **Singles flow**:

  - **Initial serve**: First tap on a team `TeamScoreCard` while `Game.gameState == .initial` sets that team as the server (`Game.currentServer = 1|2`, `serverNumber = 1`). The next tap/gesture on that same card increments/decrements score.
  - **Serve change during play**: A tap on the non‑serving team’s `TeamScoreCard` switches serve to that team without scoring. Subsequent taps/gestures affect that team’s score.
  - **Fault buttons**: Quick action faults (e.g., Service Fault, Ball Out, Kitchen on Serve) also switch serve. Haptics/logs fire on serve change.

- **Doubles flow**:
  - **Initial serve**: Same tap‑first behavior establishes the serving team. `serverNumber` begins at 1 and `isFirstServiceSequence` is true until the first side‑out completes.
  - **Second serve**: During active play (not paused), the serving team’s bezel picker (shown on the serving team card) allows switching from player 1 to player 2 to start the second serve when not in the initial single‑server sequence. This is a narrow active‑play exception implemented via `SwiftDataGameManager.startSecondServeForCurrentTeam(...)`.
  - **Faults & picker**:
    - Logging a service‑affecting fault advances serve per doubles rules (`Game.handleServiceFault()`): first → second server, then side‑out to other team with `serverNumber = 1`.
    - While paused (or before play), the serving picker can set `serverNumber` directly via `setServingPlayer`. During active play, other serving player changes are blocked and UI reverts.
  - **Scoring**: Gestures on the serving team’s card score. Side switching and server position updates are handled by `Game.nextServer`.

Notes:

- Haptics are triggered on serve changes and on side switches. All transitions are logged with context.

## References

- **Code**: iOS `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/**`, watchOS `PickleballGameTrackerWatchPackage/Sources/GameTrackerWatchFeature/Features/ActiveGame/**`, core services in `PickleballGameTrackerCorePackage/Sources/Core/**`
- **Related docs**: `docs/features/games.md`, `docs/systems/runtime/state-management.md`
- **Apple Documentation**: [SensoryFeedback](https://developer.apple.com/documentation/swiftui/sensoryfeedback)

## Code path anchors

- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Screens/LiveView.swift`
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Components/ServeBezel.swift`
- `PickleballGameTrackerCorePackage/Sources/Core/Application/Game/ActiveGameStateManager.swift`

## Starter queries

- Where is serving rotation logic enforced in UI vs core?
- Where do score changes persist to storage?
- How does the timer interact with save checkpoints?

---

## Validation checklist (must meet for acceptance)

- Baseline validation: see `docs/systems/observability/validation-baseline.md`
- **Swift 6.2 strict; iOS 17+ / watchOS 11+ targets** respected; no concurrency warnings
- **UI on `@MainActor`**; shared types are **`Sendable`**; actor boundaries clear
- **Modern SwiftUI**: `NavigationStack`, `@Observable`/`@Bindable`
- **DesignSystem-first**: no hardcoded colors/spacing/typography
- **SwiftData**: single app-level container; proper schema usage
- **Typed errors** with `LocalizedError` where user-visible
- **Tests**: persistence, concurrency, and core UI behaviors covered
