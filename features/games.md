# Games (Feature)

- Document name: Games
- Category: feature
- Area: cross-cutting (iOS, watchOS, Core)
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-10-01
- Status: active
- Version: v1.0

## Summary

- Purpose: Games home/catalog flows and sectioning across platforms
- Scope: Discovery, sections, navigation into details; excludes active gameplay and history
- Outcome: Understand how users discover and start games

## User Stories & Flows (Feature)

- Browse curated sections of game types
- View Game Type detail and rules/variations
- Start a game through one of two flows:
  1. **Full Setup Flow**: Select participants first, then start game
  2. **Quick Start Flow**: Reuse previous game's settings, start immediately

## UI & Interaction Model

- Entry points: iOS `GameHomeView`; watchOS `WatchGameCatalogView`
- Navigation: iOS `NavigationStack` pushes to details; watchOS page-style catalog
- Accessibility: Identifiers on cards and actions

### Game Creation Flows

The `GameDetailView` provides two primary actions for starting games:

#### Start Game Flow (Full Setup)

1. User taps "Start Game" button in `GameDetailView`
2. System presents `SetupView` as a sheet
3. User configures the game (see [[game-setup]] for complete setup flow):
   - Selects team size (Singles/Doubles) if game type allows
   - Selects participants (players or teams) using slot-based selection
   - Reviews current matchup with drag-to-reorder capability
4. User taps "Start Game" in setup sheet
5. System creates `GameVariation` and `MatchupSelection` with selected participants
6. Setup sheet dismisses and game creation proceeds (see "Game Creation Pipeline" below)

#### Last Game Flow (Quick Start)

1. User taps "Last Game" button in `GameDetailView`
2. System finds the most recent completed game of the same game type
3. System creates a `GameVariation` copying the previous game's settings:
   - Team size (singles/doubles)
   - Winning score
   - Rules (win by two, kitchen rule, double bounce, etc.)
   - Serving rotation
   - Side switching rule
4. System creates a `MatchupSelection` with **empty participant lists**
5. Game creation proceeds immediately (see "Game Creation Pipeline" below)

**Design Decision**: The Last Game flow intentionally starts with empty participant lists because:

1. **Flexibility**: Players may vary between sessions even when rules stay consistent
2. **Speed**: Skips participant selection for users who want to configure participants during gameplay
3. **Convenience**: Preserves rule configurations without forcing roster reuse

#### Game Creation Pipeline (Common Path)

After either flow produces a `GameVariation` and `MatchupSelection`:

1. `GameDetailView` calls `onStartGame(variation, matchup)` callback
2. `NavigationDestinationFactory` receives the callback and:
   - Constructs `GameStartConfiguration` from the variation and matchup
   - Converts `MatchupSelection` to `Participants` structure
   - Includes any notes and the game type
3. Calls `LiveGameStateManager.startNewGame(with: config)`
4. `LiveGameStateManager` validates the configuration:
   - Ensures team size matches game type constraints
   - Validates participant counts match team size requirements
   - Uses provided variation or creates default from game type
5. Persists the new `Game` via `SwiftDataGameManager`
6. Sets the new game as current in `LiveGameStateManager`
7. Posts `OpenLiveGameRequested` notification
8. App navigation responds to notification and presents `LiveView`

## Data Model & Contracts

- Referenced models: [[../models/model-GameVariation]], [[model-Game]]
- Persistence: Read-only for lists; creation delegated to managers

### Game Start Configuration Contract

When starting a game, `GameStartConfiguration` is constructed with:

```swift
public struct GameStartConfiguration {
  public let gameType: GameType          // The type being played
  public let teamSize: TeamSize          // .singles or .doubles
  public let participants: Participants  // Selected players/teams per side
  public let notes: String?              // Optional game notes
  public let variation: GameVariation?   // Game rules and settings
}

public struct Participants {
  public enum Participant {
    case players([UUID])   // PlayerProfile IDs for the side
    case team(UUID)        // TeamProfile ID for the side
  }
  public let side1: Participant
  public let side2: Participant
}
```

**Design Decision**: The configuration uses a unified `Participants` structure (not separate team/player fields) because:

1. **Type Safety**: Enum ensures sides are configured consistently
2. **Flexibility**: Supports mixed configurations (team vs individual players in future)
3. **Validation**: Single structure simplifies validation in `LiveGameStateManager`
4. **Empty Participant Support**: `players([])` allows starting games without pre-selected participants (Last Game flow)

The `LiveGameStateManager` validates this configuration and converts it to a persisted `Game` model, which is then consumed by `LiveView` and reflected in `ActiveGamePreviewBar`.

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

| Version | Behavior changes                 | UI updates                                                       | Data schema            | Migration impact |
| ------- | -------------------------------- | ---------------------------------------------------------------- | ---------------------- | ---------------- |
| v0.3    | Baseline sections                | Detail push                                                      | Initial enums          | None             |
| v0.6    | Author profiles                  | Creator header                                                   | Stable variations      | None             |
| v1.0    | Dual start flows, unified config | Start Game + Last Game buttons; Setup sheet (see [[game-setup]]) | GameStartConfiguration | None             |
| Future  | Templates, shared game types     | Gallery, community types                                         | Cloud types            | Staged           |

### v0.3 Details

- Changes: Initial catalog and detail views for browsing game types
- Acceptance criteria: List game types and navigate to detail view

### v0.6 Details

- Changes: Author profiles integration for community-created game types
- Acceptance criteria: Creator header on detail view taps through to author profile

### v1.0 Details

- Changes: Two distinct start flows (full setup vs quick start), unified `GameStartConfiguration` contract, slot-based participant selection
- Acceptance criteria:
  - "Start Game" button opens setup sheet with slot-based selection (see [[game-setup]])
  - "Last Game" button creates game with previous settings and empty participant list
  - Both flows converge to `LiveGameStateManager.startNewGame(with:)` with validated configuration

## Acceptance Criteria

- Navigation to Game Detail from catalog selection
- Game Detail provides "Start Game" and "Last Game" action buttons
- **Start Game Flow**:
  - Opens setup sheet for full participant configuration
  - Creates game with complete `MatchupSelection` including participant IDs
  - See [[game-setup]] for detailed setup acceptance criteria
- **Last Game Flow**:
  - Finds most recent completed game of same type
  - Copies game settings (rules, team size, scoring)
  - Creates game with empty participant list
  - Shows error if no previous games exist for this type
- Both flows create valid `GameStartConfiguration` and successfully start game via `LiveGameStateManager`
- Active game appears in `LiveView` with correct settings
- `LiveGameMiniPreview` displays game type and participant information

## Code & References

### Core Implementation Files

- **Game Detail**: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Catalog/Screens/GameDetailView.swift`
  - Provides "Start Game" and "Last Game" buttons
  - Presents setup sheet and handles game creation callbacks
- **Setup Flow**: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Setup/Screens/SetupView.swift`
  - Full participant selection interface (see [[game-setup]] for details)
- **Navigation**: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/NavigationDestinationFactory.swift`
  - Creates `GameStartConfiguration` from variation/matchup
  - Calls `LiveGameStateManager.startNewGame()`
- **Contracts**: `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/Domain/Values/GameStartConfiguration.swift`
  - Defines unified configuration structure
- **State Manager**: `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/Application/Game/LiveGameStateManager.swift`
  - Validates configuration, persists game, sets as current

### Related Documentation

- [[game-setup]] - Detailed participant selection flow, slot system, drag-to-reorder
- [[live-game]] - Active gameplay after game creation
- [[variations]] - Game rule configurations
- [[player-team-management]] - Managing players and teams for selection

## Responsibilities

- Present curated game type catalog across platforms
- Navigate to game detail screens with type-specific information
- Initiate game creation through "Start Game" (full setup) or "Last Game" (quick start) flows
- Construct valid `GameStartConfiguration` and pass to `LiveGameStateManager`

## Platform-Specific Details

### iOS

- **Entry**: `GameHomeView` with curated sections and horizontal carousels
- **Navigation**: `NavigationStack` pushes to `GameDetailView`
- **Game Detail**: Shows game type info, rules configuration, "Start Game" and "Last Game" buttons
- **Author Integration**: Creator header (when applicable) taps through to Author Profile

### watchOS

- **Entry**: `WatchGameCatalogView` with vertical page-style catalog
- **Navigation**: Card tap navigates to simplified game type view
- **Quick Start**: May support direct-start flow in future versions

## Systems Integration

- **Logging**: `Log.event` tracks catalog views, game type selection, and game creation attempts
- **Sync**: Games created on either platform sync via `ActiveGameSyncService` (see [[sync]])
- **Validation**: `LiveGameStateManager` validates all configurations before persisting

## Error Handling

- **Last Game**: Shows user-friendly error when no previous games exist for the selected type
- **Configuration Errors**: `GameVariationError` surfaces validation failures with recovery suggestions
- **Active Game Conflict**: Confirmation dialog when attempting to start a game while one is already active

## Testing & Performance

- **Unit Tests**: Configuration creation, validation logic, empty participant handling
- **Integration Tests**: Full flow from catalog → detail → setup → game creation
- **Performance**: Lazy loading for game type lists; efficient query for last game lookup

## Validation checklist (must meet for acceptance)

- Baseline validation: see `docs/systems/observability/validation-baseline.md`
- **Swift 6.2 strict; iOS 17+ / watchOS 11+ targets** respected; no concurrency warnings
- **UI on `@MainActor`**; shared types are **`Sendable`**; actor boundaries clear
- **Modern SwiftUI**: `NavigationStack`, `@Observable`/`@Bindable`
- **DesignSystem-first**: no hardcoded colors/spacing/typography
- **SwiftData**: single app-level container; proper schema usage
- **Typed errors** with `LocalizedError` where user-visible
- **Tests**: persistence, concurrency, and core UI behaviors covered
