# Games (Feature)

- Document name: Games
- Category: feature
- Area: cross-cutting (iOS, watchOS, Core)
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Summary

- Purpose: Games home/catalog flows and sectioning across platforms
- Scope: Discovery, sections, navigation into details; excludes active gameplay and history
- Outcome: Understand how users discover and start games

## User Stories & Flows (Feature)

- Browse curated sections of game types
- View Game Type detail and rules/variations
- Start a game directly or via presets
- Create a game by:
  1. selecting a game type,
  2. choosing team size (singles or doubles) if the type allows,
  3. picking players or teams accordingly,
  4. then logging events in the Live Game view

## UI & Interaction Model

- Entry points: iOS `GameHomeView`; watchOS `WatchGameCatalogView`
- Navigation: iOS `NavigationStack` pushes to details; watchOS page-style catalog
- Accessibility: Identifiers on cards and actions

### Game Creation Flow

- Entry points: Game Type Detail (primary), Preset actions (alternate)
- Steps:
  1. Select a game type from catalog/detail
  2. If the selected type allows multiple team sizes, choose singles or doubles
  3. Pick participants:
     - Singles → select two players
     - Doubles → select two teams (or compose teams from players)
  4. Confirm setup and transition into Live Game where events are logged
- Handoff: At confirmation, the app configures the live manager with the selected inputs and presents `LiveView`.

## Data Model & Contracts

- Referenced models: [[../models/model-GameTypePreset]], [[../models/model-GameVariation]]
- Persistence: Read-only for lists; creation delegated to managers

### Live manager configuration contract

When starting a game, the following inputs are provided to the live manager:

- `gameType`: selected game type
- `teamSize`: singles or doubles (derived from the type’s allowed sizes or preset)
- `participants`: selected players or teams for side 1 and side 2

These inputs are consumed by `LiveView` and reflected in `ActiveGamePreviewBar`.

## State Management & Concurrency

- State: `AppNavigationState` for iOS; local `@State` for watchOS paging

## Error States & Recovery

- Show content unavailable if no game types available

## Telemetry & Metrics

- Events: selection, view impressions

## Dependencies

- Core services: models/services for types and variations; `LiveGameStateManager` for game configuration and live state
- UI tokens: `DesignSystem`

## Feature Flags & Configuration

- None at v1.0

## Edge Cases & Validation

- Ensure deep link routes to Game Detail

## Non-goals

- Enforcing rules or scoring (handled in Active Game)

## Version Differences

| Version | Behavior changes  | UI updates             | Data schema       | Migration impact |
| ------- | ----------------- | ---------------------- | ----------------- | ---------------- |
| v0.3    | Baseline sections | Detail push            | Initial enums     | None             |
| v0.6    | Author profiles   | Creator header         | Stable variations | None             |
| v1.0    | Preset start flow | Bottom accessory start | N/A               | None             |
| Future  | Templates         | Gallery                | Cloud types       | Staged           |

### v0.3 Details

- Changes: initial catalog and detail
- Acceptance criteria: list and push to detail

### v0.6 Details

- Changes: author profiles integration
- Acceptance criteria: creator header tap routes to profile

### v1.0 Details

- Changes: start flow via presets; improved navigation
- Acceptance criteria: start from preset appears first in actions

## Acceptance Criteria

- Navigation to Game Detail from selection
- Actions include start from preset
- Starting a game follows: type → team size (if applicable) → participants → Live Game
- Live manager receives `gameType`, `teamSize`, and selected participants
- `ActiveGamePreviewBar` shows the chosen game type and participant names/colors

## Code & References

- Code: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Game/**`, `PickleballGameTrackerWatchPackage/Sources/GameTrackerWatchFeature/**`
- Related docs: [[live-game]], [[variations]], [[player-team-management]]
  - iOS: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Screens/LiveView.swift`
  - iOS: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/Components/ActiveGamePreviewBar.swift`

## Responsibilities

- **Core responsibilities**:
  - Present curated game sections and types
  - Navigate to game detail/setup screens
- **Non-goals**:
  - Enforcing rules or scoring (handled in Active Game)

## Structure & Key Types

- **Primary types**:
  - iOS views: `GameHomeView`, `GameSectionDetailView`, `GameDetailView`
  - iOS components: `GameSection`, `GameOptionCard`, `GameDetailHeader`, `GameTypeDetails`, `GameRulesSection`
  - watchOS views: `WatchGameCatalogView`
- **File locations**: `Pickleball Score Tracking/Views/Core/Game/...`, `Pickleball Score Tracking/Views/Components/Game/...`, `Pickleball Score Tracking Watch App/Views/...`
- **Initialization**: Uses `@Environment(\.modelContext)` and state; managers created as needed

## Platform Sections (use as needed)

- **iOS**: Grid/scroll sections with horizontal carousels; taps navigate via `NavigationStack` to details. Game Detail shows a creator header (avatar/name, created-on, plays count) for public/user-created types; tapping opens the Author Profile with their other types.
- **watchOS**: Vertical page-style catalog; card tap logs selection and can start flow

## Data & Persistence

- **Models**: Consumes `Game`, `GameType`, `GameVariation` for display
- **Container**: Provided at app root; not directly managed here
- **Storage**: Read-only consumption for lists; creation delegated to managers

## State & Concurrency

- **UI isolation**: `@MainActor` views
- **Observable state**: `AppNavigationState` for iOS; local `@State` for watchOS paging
- **Actors/Sendable**: Uses `Sendable` models from core

## Navigation & UI

- **Patterns**: iOS `NavigationStack` pushes `GameSectionDestination`; watchOS `NavigationStack` with page-style `TabView`
- **Destinations**: `GameSectionDestination` and `GameHistoryDestination` types
- **Components**: Cards/headers/rules section use `DesignSystem` tokens
- **Design System**: Colors/typography/spacing via `DesignSystem`

## Systems Integration

- **Logging**: `Log.event` on selection and view appears
- **Sync**: Not applicable
- **Haptics**: Optional click feedback on tap

## Error Handling

- **Typed errors**: N/A (lists are static from enums/config)
- **User surfaces**: Content unavailable view when needed

## Testing & Performance

- **Tests**: Navigation to details, list rendering correctness
- **Performance**: Lazy stacks and carousels; stable IDs

## Open Questions & Future Work

- **Gaps**: Direct start-from-catalog flow on watchOS may be expanded
- **Planned extensions**: Game setup parameters and presets

## References

- **Code**: `Pickleball Score Tracking/Views/Core/Game/GameList/GameHomeView.swift`, `.../GameSectionDetailView.swift`, `.../GameDetailView.swift`, `.../Components/Game/GamesHome/*`
- **Related docs**: `docs/features/active-game.md`, `docs/features/variations.md`, `docs/features/game-type-creation.md`, `docs/features/author-profiles.md`, `docs/systems/ux/deep-linking.md`

## Code Path Anchors

- `Pickleball Score Tracking/Views/Core/Game/GameList/GameHomeView.swift`
- `Pickleball Score Tracking/Views/Core/Game/GameList/GameSectionDetailView.swift`
- `Pickleball Score Tracking/Views/Core/Game/GameDetail/GameDetailView.swift`

## Starter queries

- Where is Game Detail push handled for a selected Game Type?
- Where are author profile routes generated from Game Detail?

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
