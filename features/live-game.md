# Live Game (Feature)

- Document name: Live Game
- Category: feature
- Area: cross-cutting (iOS, watchOS, Core)
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-30
- Status: active
- Version: v1.0

## Summary

- Purpose: Live gameplay experience, controls, timer, and rule enforcement integrations
- Scope: In-game UI/flows for iOS/watchOS and coordination with managers; excludes history and catalog
- Outcome: Understand scoring and game state management in the UI

## User Stories & Flows (Feature)

- Start a live game from Games or presets
- Score points, pause/resume, undo last point
- Switch server/serving player when rules allow
- Complete a game and return to history

### End-to-end runtime flow (from Core perspective)

- Create game: UI composes `LiveGameStateManager` → `createGame(type:/variation:)` → storage insert → manager sets `currentGame`.
- Score/undo: UI calls manager methods → validation → persist → log `GameEvent` → notify sync.
- Toggle state: start/pause/resume through manager; timer coordination; persist + log.
- Complete: manager marks complete → writes `GameSummary` projection → History lists query summaries; drill‑in hydrates full `Game`.

### Inputs from Game Creation

- `gameType`: selected game type defines rules and visuals
- `teamSize`: singles or doubles, chosen if the type allows
- `participants`: players or teams selected for side 1 and side 2
  These inputs are provided to `LiveGameStateManager` and reflected in `LiveView` and `LiveGameMiniPreview`.

## UI & Interaction Model

- Entry points: iOS `LiveView` (full‑screen from `AppNavigationView`), watchOS `WatchLiveGameView`
- Navigation: iOS full‑screen cover; watchOS `NavigationStack`
- Accessibility: Labels and identifiers for scoring buttons, status indicators, and timer controls

## Data Model & Contracts

- Referenced models: [[../models/model-Game]], [[../models/model-GameVariation]]
- DTOs/projections: `GameSummary` written on completion; history reads summaries
- Persistence: `LiveGameStateManager` → `SwiftDataGameManager` → `SwiftDataStorage`

### Live Manager Initialization Contract

- API shape (conceptual):
  - `configure(gameType: GameType, teamSize: TeamSize, participants: Participants)`
  - Or `startNewGame(with: GameStartConfiguration)` where the configuration encapsulates the above
- `LiveView` calls `activeGameStateManager.setCurrentGame(game)` when opening an existing game. For new games, the manager must be configured with type, team size, and participants before presenting `LiveView`.

## State Management & Concurrency

- State shape: `LiveGameStateManager` is `@Observable` and `@MainActor`
- Async operations: `.task` used in presenting containers; cancellation tied to lifecycle

## Error States & Recovery

- Illegal scoring while paused; illegal serving changes during play → surfaced as non‑blocking alerts/haptics

## Telemetry & Metrics

- Events: start/pause/resume/end, score changes, serve changes, side switches

## Dependencies

- Core services: `LiveGameStateManager` (must be configured with `gameType`, `teamSize`, and `participants` before starting), `SwiftDataGameManager`, `SwiftDataStorage`
- UI tokens: `DesignSystem`

## Feature Flags & Configuration

- None at v1.0 (hooks exist for future realtime)

## Edge Cases & Validation

- Ensure indicators never shift layout; text animations defer based on priority

## Non-goals

- Implement full rules engine in UI; live in Core

## Version Differences

| Version | Behavior changes       | UI updates         | Data schema    | Migration impact |
| ------- | ---------------------- | ------------------ | -------------- | ---------------- |
| v0.3    | Baseline controls      | Basic indicators   | Initial Game   | None             |
| v0.6    | Server/rotation polish | Cover presentation | Summaries      | None             |
| v1.0    | Central live manager   | Status label rules | Stable schemas | None             |
| Future  | Realtime collab        | Sync status        | Cloud DTOs     | Staged           |

### v0.3 Details

- Changes: initial live play flows; basic controls
- Migration: N/A
- Acceptance criteria: score/undo/pause/resume work; errors surfaced

### v0.6 Details

- Changes: sheet to full‑screen cover; rotation logic polish
- Migration: none
- Acceptance criteria: stable transitions; history summaries written

### v1.0 Details

- Changes: `LiveGameStateManager` centralization; strict concurrency
- Migration: none
- Acceptance criteria: zero concurrency warnings; tests green

## Acceptance Criteria

- Indicators never shift layout; icons appear immediately
- Serving text never overlaps with Match Point text; defers during resume grace
- Errors are typed and surfaced non‑blocking

## References

- Code: iOS `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/**`; watchOS `PickleballGameTrackerWatchPackage/Sources/GameTrackerWatchFeature/Features/ActiveGame/**`; Core services in `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/**`
- Related docs: [[games]], [[variations]], [[../systems/runtime/state-management]]
- Apple Documentation: [SensoryFeedback](https://developer.apple.com/documentation/swiftui/sensoryfeedback)

### Relevant iOS files

- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Screens/LiveView.swift`
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/Components/LiveGameMiniPreview.swift`

### Game State Management

```swift
// Use centralized manager – do not mutate Game directly in production UI
try await liveManager.scorePoint(for: team)
try await liveManager.pauseGame()
try await liveManager.resumeGame()
```

## Responsibilities

- **Core responsibilities**:
  - Present scoring controls, timer controls, and game toolbar/actions
  - Reflect and mutate current game state safely and responsively
- **Non-goals**:
  - Implement full rules engine in UI (handled in core; enforcement gaps noted below)

## Structure & Key Types

- **Primary types**:
  - iOS: `LiveView`, components (`LiveToolbar`, `SideScoreCard`, `ServeBezel`, `TimerCard`, `GameControlButton`, `GameEventsView`, `GlobalActionsView`)
  - watchOS: `WatchActiveGameView`, `WatchActiveGameSettingsView`, `ScoreControlsView`
  - Core: `LiveGameStateManager` (centralized), `SwiftDataGameManager`
- **File locations**: iOS `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/**`, watchOS `PickleballGameTrackerWatchPackage/Sources/GameTrackerWatchFeature/Features/ActiveGame/**`, core services under `PickleballGameTrackerCorePackage/Sources/Core/**`
- **Initialization**: Managers configured in iOS `AppNavigationView` and used by active game views; watchOS uses `LiveGameStateManager.shared`
- **Modern APIs**: watchOS currently uses WatchKit haptics; planned migration to SwiftUI `SensoryFeedback`

### iOS view initializers (API notes)

- `LiveView` now provides an initializer parameter `onDismiss: (() -> Void)?` to allow its presenter (e.g., `AppNavigationView`) to be notified when a game completes and the sheet should be dismissed.
- `SideScoreSection` exposes `onEventLogged: ((GameEvent) -> Void)?` to surface logged events back to the parent for persistence, haptics, or analytics.
- `EventButtonsPanel` exposes `onEventLogged: ((GameEvent) -> Void)?` for the same purpose.

All callback parameters are optional and default to `nil` in the view initializers. These changes do not alter existing behavior; they provide explicit hooks for parent-driven side effects.

## Platform Sections (use as needed)

- **iOS**: Full‑screen cover presentation from the TabView bottom accessory with a native zoom navigation transition for opening; custom drag handle and swipe interaction emulate sheet behavior. See Apple docs: [View.containerBackground(\_:for:)](<https://developer.apple.com/documentation/swiftui/view/containerbackground(_:for:)>) , [ZoomNavigationTransition](https://developer.apple.com/documentation/swiftui/zoomnavigationtransition), and [NavigationTransition](https://developer.apple.com/documentation/swiftui/navigationtransition).
- **watchOS**: Two-tab internal view (controls/score); settings sheet for game options

## Data & Persistence

- **Models**: `Game` (SwiftData `@Model`) for gameplay; optional session `LiveGameSession` (SwiftData `@Model`) for timer/session continuity
- **Container**: Provided at app root
- **Storage**: User actions via `LiveGameStateManager` → `SwiftDataGameManager` → `SwiftDataStorage`

## State & Concurrency

- **UI isolation**: `@MainActor`
- **Observable state**: `LiveGameStateManager` is `@Observable`; bindable game state via `@Bindable`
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

#### Code anchors — Status indicators

- iOS: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Components/SideScoreCard.swift` — `StatusIndicatorCapsule`, overlay composition, and visibility/animation gates.
- iOS: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Screens/LiveView.swift` — passes `isGameActive` to score cards.

## Systems Integration

- Logging: Events for actions (start/pause/reset/end, score changes)
- Sync: `ActiveGameSyncService` awareness via state manager (future)
- Haptics: Feedback via `SensoryFeedback` (watchOS) and `HapticFeedbackService` (iOS)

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

### Enforcement code anchors

- `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/Data/Persistence/SwiftDataGameManager.swift` — enforcement/typed errors
- `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/Domain/Models/Game.swift` — rotation/side switching calculation
- `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/Application/Game/LiveGameStateManager.swift` — centralized live manager
- iOS/watchOS Active Game views — display-only; actions delegate to manager and surface errors
- watchOS haptic feedback — SwiftUI `SensoryFeedback` with state triggers

### Validation checklist (enforcement)

- Illegal scoring while paused is blocked with a friendly message; no crashes.
- Manual serving changes during play are blocked; changes allowed when paused.
- Logs present for score, serve changes, side switches; haptics on serve/score where enabled.

### Serve flows (singles & teams)

**All serve operations must use `SwiftDataGameManager` methods for consistency, validation, and persistence.**

- **Singles game serving**:

  - **Initial serve**: First tap on a team `TeamScoreCard` while `Game.gameState == .initial` sets that team as the server via `gameManager.setServer(to:in:)`. Subsequent taps/gestures on the serving card change that team's score via `gameManager.scorePoint(for:in:)`.
  - **Scoring**: The serving player's card increments/decrements their own score during play. **After scoring, the serve stays with the scoring player**; only server position flips per `Game.nextServer`. The score buttons only appear on the serving player's card.
  - **Changing serve**: The serve is changed **only** by tapping on the top card (not the scoring buttons) of the non-serving player's side. This explicitly switches serve to that player without scoring. Service‑affecting faults logged from Global Actions also switch serve. Haptics/logs fire on serve change.

- **Teams (doubles) serving**:

  - **Initial serve**: Same tap‑first behavior establishes the serving team via `gameManager.setServer(to:in:)`. `serverNumber` starts at 1 with `isFirstServiceSequence == true` until the first side‑out completes.
  - **Scoring**: Gestures on the serving team's card score. The serving team retains serve after scoring; only server position flips per `Game.nextServer`.
  - **Advancing within team**: The only way to change which teammate is serving during active play is the serving picker on the serving team's card, and only to advance from first to second server after the initial sequence. Implemented via `SwiftDataGameManager.startSecondServeForCurrentTeam(...)`.
  - **Picker layout behavior**: The segmented picker represents a top‑down court: left segment = left court, right segment = right court. The serving player remains selected at all times but moves between left/right positions as `serverPosition` flips after points. If the user switches to the other player (when allowed) or a fault causes a serving change, selection updates to the new serving player.
  - **Faults & side‑outs**: Service‑affecting faults advance serve via `SwiftDataGameManager.handleServiceFault(in:)` with a consistent sequence: first → second on the serving team; then side‑out to the other team (reset `serverNumber = 1`).
  - **Non‑serving tap during play (teams)**: Tapping the non‑serving team's score card while playing advances serve as if a service fault occurred: if first server is active, it moves to second server; if second server is active, it side‑outs to the other team (`serverNumber = 1`).
  - **Centralized handling**: UI calls `SwiftDataGameManager.handleNonServingTeamTap(on:in:)` to apply this behavior consistently across platforms.

**Notes:**

- Haptics are triggered on serve changes and on side switches. All transitions are logged with context.
- All serve operations ensure proper validation (e.g., can't change server during active play) and persistence through GameManager.

---

## LiveGameStateManager overview (new)

- **Purpose**: Single, centralized manager for all live gameplay state (timer, serve/score, lifecycle), replacing `ActiveGameStateManager`, `GameSessionManager`, and `TimerManager`.
- **Factories**:
  - `LiveGameStateManager.production(storage:)` → configures with `SwiftDataGameManager` and app container
  - `LiveGameStateManager.preview(container:)` → in‑memory container, seeded preview data, pre-wired manager
- **Key APIs** (subset):
  - Game lifecycle: `setCurrentGame(_:)`, `toggleGameState()`, `startGame()`, `pauseGame()`, `resumeGame()`, `completeCurrentGame()`
  - Scoring: `scorePoint(for:)`, `undoLastPoint()`, `decrementScore(for:)`
  - Serving: `setServer(to:)`, `switchServer()`, `switchServingPlayer()`, `startSecondServeForCurrentTeam()`, `handleServiceFault()`, `handleNonServingTeamTap(on:)`
  - Timer: `startTimer()`, `pauseTimer()`, `resumeTimer()`, `toggleTimer()`, `resetTimer()`, `setElapsedTime(_:)`, `formattedElapsedTime`
  - Query: `currentGame`, `isGameActive`, `isTimerRunning`, `currentServeNumber`, `currentScore`

Implementation lives in `Core/Application/Game/LiveGameStateManager.swift` and is `@MainActor` + `@Observable` following strict Swift 6 concurrency.

## Code path anchors

- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Screens/LiveView.swift`
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Components/SideScoreCard.swift`
- `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/Application/Game/LiveGameStateManager.swift`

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
