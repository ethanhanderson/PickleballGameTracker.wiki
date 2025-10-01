# Live Game Manager (System)

- Document name: Live Game Manager
- Category: system
- Area: runtime
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-29
- Status: active
- Version: v1.0

## Summary

- Purpose: Centralized runtime manager orchestrating live gameplay (creation, timer, scoring, serving) using strict Swift concurrency.
- Scope: Game start configuration, lifecycle control, persistence integration, and observable UI state.
- Outcome: Clear contract for starting games and coordinating `LiveView`/`ActiveGamePreviewBar`.

## Responsibilities & Boundaries (System)

- Responsibilities
  - Accept game start configuration (game type, team size, participants)
  - Create or resume the current `Game`
  - Expose observable state for UI (`currentGame`, `isGameActive`, `formattedElapsedTime`, `currentScore`)
  - Delegate persistence to `SwiftDataGameManager`
  - Enforce legal transitions (pause/resume, serve changes) and surface typed errors
- Interfaces and contracts
  - Consumes: `GameStartConfiguration` (see Data Model & Contracts)
  - Calls: `SwiftDataGameManager` for mutations/persistence
  - Used by: `LiveView`, `ActiveGamePreviewBar`, watchOS active views

## UI & Interaction Model

- Entry points, navigation paths
  - iOS: `LiveView` presented from Games/Presets flows after configuration
  - watchOS: `WatchActiveGameView` composed after configuration
- Accessibility requirements
  - Provide readable status (timer, score, serving) for VoiceOver via view components

## Data Model & Contracts

- Referenced models: [[../../models/model-Game]], [[../../models/model-GameVariation]]
- DTOs and projections: `GameSummary` on completion
- Persistence strategy and indexing
  - All mutations via `SwiftDataGameManager` and stored in SwiftData

### GameStartConfiguration (conceptual)

| Field        | Type           | Required | Description                                      |
| ------------ | -------------- | -------- | ------------------------------------------------ |
| gameType     | `GameType`     | yes      | Selected game type                               |
| teamSize     | `TeamSize`     | yes      | `.singles` or `.doubles`; validated against type |
| participants | `Participants` | yes      | Side 1 and Side 2 as players or teams            |
| notes        | `String?`      | no       | Optional notes for the game                      |

- Invariants
  - `teamSize` must be compatible with `gameType`
  - Participants must satisfy `teamSize` (two players for singles; two teams for doubles)

## State Management & Concurrency

- State shape and transitions
  - `@MainActor` + `@Observable`; exposes fields for UI
  - Lifecycle: `configure` → `startGame()` → `pause`/`resume` → `complete`
- Async operations and cancellation points
  - Use `.task` in views; manager functions are `async` and throw typed errors when needed

## Error States & Recovery

- Error types, user messages, and recovery flows
  - Illegal scoring/serving changes, persistence errors
  - Surface via non-blocking UI + haptics; allow retry where appropriate

## Telemetry & Metrics

- Event names, properties, and sinks
  - `Log.event(.start|.pause|.resume|.end|.scoreChanged|.serverSwitched)` with contextual metadata

## Dependencies

- Internal and external dependencies
  - Internal: `SwiftDataGameManager`, `LoggingService`, `HapticFeedbackService`
  - External: SwiftData container provided at app root

## Feature Flags & Configuration

- Flags, rollout plan, defaults
  - None at v1.0

## Edge Cases & Validation

- Constraints, invariants, and edge cases
  - Ensure configuration validity before starting
  - Disallow mutations when game is completed

## Non-goals

- Explicitly out of scope
  - Implementing full rules engine in UI (lives in Core models/managers)

## Version Differences

| Version | Behavior changes                 | UI updates | Data schema | Migration impact |
| ------- | -------------------------------- | ---------- | ----------- | ---------------- |
| v0.3    | N/A                              | N/A        | N/A         | N/A              |
| v0.6    | N/A                              | N/A        | N/A         | N/A              |
| v1.0    | Introduce start configuration    | —          | Stable      | None             |
| Future  | Realtime collaboration, sync API | —          | Cloud DTOs  | Staged           |

### v1.0 Details

- Changes: unify live management; define start configuration contract
- Acceptance criteria: zero concurrency warnings; end-to-end creation flow passes contract to live manager

## Acceptance Criteria

- Manager accepts `gameType`, `teamSize`, and participants; rejects invalid combinations
- `LiveView` and `ActiveGamePreviewBar` reflect configured type and participants
- All mutations route through `SwiftDataGameManager`

## References

- Code: Core `LiveGameStateManager`, `SwiftDataGameManager`; start configuration type: `GameStartConfiguration`
- Related docs: [[../../features/live-game]], [[../../features/games]], [[state-management]]

## Validation checklist

- Modern SwiftUI patterns used (`@Observable`, `.task`, `@Bindable`)
- Concurrency rules satisfied (`@MainActor`, actors, Sendable)
- Error handling surfaced appropriately
- Tests for configuration validity and core flows
