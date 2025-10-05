# Game Setup (Feature)

- Document name: Game Setup
- Category: feature
- Area: ux
- Audience & Owners: engineers, designers; iOS/watchOS engineering
- Last updated: 2025-10-05
- Status: active
- Version: v1.0

## Summary

- Purpose: Configure team size and participants before starting a game
- Scope: iOS setup sheet flow and slot-based participant selection; excludes live gameplay
- Outcome: Understand how users configure singles/doubles and select players/teams

## User Stories & Flows (Feature)

- Start a game using full setup from `GameDetailView`
- Choose team size (singles/doubles) when game type allows
- Select participants per side using slot-based selection with drag-to-reorder
- Add guest players inline when needed

### Setup Flow Steps

1. User taps "Start Game" in `GameDetailView`
2. App presents `SetupView` as a sheet
3. User configures:
   - Team size: Singles or Doubles (only when game type allows)
   - Participants: Select players or teams into two sides using slots
   - Ordering: Drag to reorder selected players within a side (singles has one slot; doubles has two)
   - Notes: Optional game notes
4. User taps "Start Game" in the setup sheet
5. `SetupView` emits `(variation: GameVariation, matchup: MatchupSelection)` to the caller
6. Caller constructs `GameStartConfiguration` and calls `LiveGameStateManager.startNewGame(with:)`

## UI & Interaction Model

- Entry: `GameDetailView` → "Start Game" button
- Presentation: iOS sheet with `NavigationStack`
- Selection mechanics:
  - Slot-based selection per side; clear affordances for add/remove
  - Drag-and-drop reorder within a side
  - Inline search for players/teams; filters out archived by default
  - Add guest player: quick entry with name only; highlighted in green
- Accessibility: Slots and buttons expose `accessibilityIdentifier` and labels

## Data Model & Contracts

- Referenced models: [[../models/model-GameVariation]], [[../models/model-Game]], [[../models/model-PlayerProfile]], [[../models/model-TeamProfile]]
- Emitted values: `GameVariation`, `MatchupSelection`

### MatchupSelection

Represents participants chosen in setup. Converted to `Participants` for `GameStartConfiguration`.

```swift
public struct MatchupSelection {
  public enum SideSelection {
    case players([UUID])   // PlayerProfile IDs
    case team(UUID)        // TeamProfile ID
  }
  public let side1: SideSelection
  public let side2: SideSelection
}
```

### Game Start Configuration Construction

```swift
let config = GameStartConfiguration(
  gameType: gameType,
  teamSize: teamSize,
  participants: Participants(
    side1: matchup.side1.asParticipantsCase,
    side2: matchup.side2.asParticipantsCase
  ),
  notes: notes,
  variation: variation
)
try await liveGameStateManager.startNewGame(with: config)
```

- Validation: `LiveGameStateManager` ensures team size and participant counts align
- Empty participants: Supported when using Quick Start flow (not typical for full setup)

## State Management & Concurrency

- Views on `@MainActor`
- Uses `@Environment(\.modelContext)` for queries
- Uses `@Query` to list players/teams; filters archived by default

## Error States & Recovery

- Missing participants for required slots → inline validation message; disable Start button
- Invalid configuration from variation rules → surface `LocalizedError` with recovery tips

## Telemetry & Metrics

- Events: setup_opened, setup_participant_selected, setup_reordered, setup_guest_added, setup_started

## Dependencies

- Core: `LiveGameStateManager`, `SwiftDataGameManager`
- UI tokens: `DesignSystem`

## Feature Flags & Configuration

- None at v1.0

## Edge Cases & Validation

- Singles requires exactly one player per side (or one team when type demands teams)
- Doubles requires two players per side or pre‑made teams
- Prevent duplicate player selection across both sides
- Guest players appear only in this flow and history, not in roster lists by default

## Non-goals

- Implementing rules/scoring (done in Live Game)
- Persistent preset editing (covered by Roster/Presets feature)

## Version Differences

| Version | Behavior changes          | UI updates             | Data schema            | Migration impact |
| ------- | ------------------------- | ---------------------- | ---------------------- | ---------------- |
| v1.0    | Slot-based selection flow | Setup sheet with slots | MatchupSelection model | None             |

### v1.0 Details

- Changes: Introduced dedicated setup sheet with slot-based selection, drag-to-reorder, inline guest creation
- Acceptance criteria:
  - Setup opens from `GameDetailView` and can be dismissed
  - Singles/doubles selection shown only when game type allows multiple team sizes
  - Slot-based selection enforces participant counts per side
  - Drag-to-reorder works within a side
  - Guest players can be added inline and highlighted
  - Start button enabled only when selection is valid; emits variation + matchup
  - Caller starts game via `LiveGameStateManager.startNewGame(with:)`

## Acceptance Criteria

- Setup sheet presents and dismisses correctly
- Valid configurations enable Start and create games via manager
- Accessibility identifiers present for slots and primary actions

## References

- Code:
  - `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Setup/Screens/SetupView.swift`
  - `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Catalog/Screens/GameDetailView.swift`
  - `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/NavigationDestinationFactory.swift`
  - `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/Domain/Values/{GameStartConfiguration, MatchupSelection}.swift`
- Related docs: [[games]], [[live-game]], [[player-team-management]], [[variations]]

## Validation checklist

- Modern SwiftUI patterns used (`@Observable`, `.task`, `@Bindable`)
- Concurrency rules satisfied (`@MainActor`, Sendable DTOs)
- Accessibility implemented for add/remove/slot controls
- Tests for selection validity and construction of `GameStartConfiguration`
