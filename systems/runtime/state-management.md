# State Management (Runtime Managers)

- Document name: State Management
- Category: system
- Area: runtime
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-10-03
- Status: active
- Version: v1.1

## Summary

- Purpose: Define runtime managers, responsibilities, lifecycle, and concurrency rules.
- Scope: Live game coordination and related managers; excludes feature UI and data access patterns (see [[systems/data/storage]]).

## Managers & Roles

Runtime managers serve as business logic services that orchestrate operations across the persistence layer and domain models. They do not hold cached arrays or duplicate data from SwiftData—views access data directly via `@Query`.

**Design Decision**: Managers are business logic services rather than state containers because:

1. **Single Source of Truth**: SwiftData is the authoritative data store, eliminating sync issues
2. **Performance**: No duplicate state in memory; views query SwiftData directly
3. **Simplicity**: Managers focus on operations (create, validate, complete) not caching
4. **Native Patterns**: Aligns with SwiftUI's `@Query` and SwiftData's reactive updates

### Manager Roles

- **LiveGameStateManager** (`@MainActor`, `@Observable`): UI-facing coordinator for live play
  - Coordinates current game state, timer, and sync services
  - Public entry points: create/score/undo/toggle/complete
  - Holds reference to `currentGame` for active gameplay
  - **Role**: State coordinator (retains this responsibility)
- **SwiftDataGameManager**: Game business logic service
  - Rules validation and game operation orchestration
  - `GameSummary` projection logic (completion-only)
  - Persistence operations via underlying stores
  - **Role**: Business logic service (no data caching)
- **PlayerTeamManager**: Roster business logic service
  - Player/team/preset CRUD operations
  - Duplicate detection and validation
  - Archive/unarchive coordination
  - **Role**: Business logic service (no data caching)
- **TimerManager**: Clock/intervals tied to game lifecycle
  - Cancellation-safe timer management
  - **Role**: Utility service

## Lifecycle & Flows

- Create game: configure via `LiveGameStateManager` with type/variation/participants; insert via storage; set `currentGame`.
- Score/undo: validate → persist → log `GameEvent` → notify sync.
- Toggle: start/pause/resume updates timer and state; persisted and logged.
- Complete: mark complete, write `GameSummary`, clear or retain in `currentGame` depending on UI policy.

## Concurrency Rules

- UI-facing APIs are `@MainActor`.
- Shared mutable state is isolated in actors (e.g., sync service).
- DTOs/value types crossing actors must be `Sendable`.
- Use `.task` for lifecycle-aware async in views; avoid `Task {}` in `onAppear`.

## Error Handling

- Typed errors (`CoreError`) surfaced; user-readable via `LocalizedError`.
- No generic catch-all leakage across boundaries.

## Version Differences

| Version | Changes                                                               |
| ------- | --------------------------------------------------------------------- |
| v1.0    | Initial manager roles with array storage                              |
| v1.1    | Managers simplified to business logic services; removed array storage |

### v1.0

- Managers held cached arrays of data from SwiftData
- `SwiftDataGameManager` maintained `gameHistory` array
- `PlayerTeamManager` maintained `players`, `teams`, `presets` arrays
- Views accessed data through manager properties
- Required `loadInitialData()` and `refreshAll()` calls

### v1.1 (2025-10-03)

- **Manager Architecture Modernization**: Removed all array storage from managers
  - `SwiftDataGameManager` no longer holds `gameHistory` (~150 lines removed)
  - `PlayerTeamManager` no longer holds `players`, `teams`, `presets` (~80 lines removed)
  - Removed `loadInitialData()`, `loadGameHistory()`, `refreshAll()` methods
  - Removed loading/sync state management
- **Pure Business Logic Services**: Managers now focus exclusively on operations
  - Create/update/delete operations
  - Business rules validation
  - Operation coordination across stores
  - No data caching or state management (except `LiveGameStateManager`)
- **View Data Access Pattern**: Views use `@Query` for all data access
  - Direct SwiftData queries eliminate sync issues
  - Reactive updates automatically handled by SwiftUI
  - See [[systems/data/storage]] for data access patterns

**Design Decision**: Removed array storage and loading logic rather than maintaining dual state because:

1. **Eliminates Redundancy**: SwiftData already provides reactive storage with change tracking
2. **Removes Sync Complexity**: No need to keep arrays in sync with database state
3. **Improves Performance**: ~450 lines of code removed; no duplicate state in memory
4. **Modern SwiftUI**: Leverages native `@Query` property wrapper for data access
5. **Clearer Responsibilities**: Managers do operations, SwiftData handles storage, views use @Query for reads

## References

- Related: [[architecture/shared-core]], [[systems/data/storage]], [[systems/runtime/sync]], [[systems/runtime/preview-environment]]
- Code:
  - `GameTrackerCore/Application/Games/SwiftDataGameManager.swift`
  - `GameTrackerCore/Application/Players/PlayerTeamManager.swift`
  - `GameTrackerCore/Application/LiveGame/LiveGameStateManager.swift`

## Validation checklist

- Manager APIs annotated `@MainActor`; zero strict concurrency warnings
- Events persisted and logged; sequences reflect user actions
- Projection only on completion; no double-writes
- Managers do not hold cached arrays; views use `@Query` for data access
- No `loadInitialData()` or `refreshAll()` calls required
