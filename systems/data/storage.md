# Storage (SwiftDataStorage)

- **Document name**: Storage (SwiftDataStorage)
- **Category**: systems
- **Area**: SharedGameCore

## Summary

- **Purpose**: Define the storage API contract and concrete implementation for data operations.
- **Scope**: `SwiftDataStorageProtocol` and `SwiftDataStorage` details; excludes container config.
- **Outcome**: Readers can use and extend storage operations correctly.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-09-17
- **Status**: draft
- **Version**: v0.3 baseline

## Architecture Context

- **Layer**: data
- **Entry points**: `SwiftDataStorageProtocol`, `SwiftDataStorage`, repository wrappers (`GameStore`, `RosterStore`) and business manager (`SwiftDataGameManager`)
- **Dependencies**: SwiftData, logging
- **Data flow**: App managers call storage methods that use `ModelContainer.mainContext`.

## Responsibilities

- **Core responsibilities**:
  - Provide typed async APIs for CRUD, search, and statistics
  - Maintain `GameSummary` projection on completion
  - Emit structured logging for operations
- **Non-goals**:
  - UI-specific formatting or navigation

## Structure & Key Types

- **Primary types**: `SwiftDataStorageProtocol`, `SwiftDataStorage`, `StorageError`, `ContainerStatistics`, `PurgeOptions`, `PurgeResult`, `IntegrityReport`, `GameStore`, `RosterStore`
- **File locations**: `PickleballGameTrackerCorePackage/Sources/Core/Data/Persistence/*`
- **Initialization**: `SwiftDataStorage.shared` uses `SwiftDataContainer.shared`

## Data & Persistence

- **Models**: `Game` primary; `GameSummary` maintained for completed games
- **Container**: Accesses `ModelContainer.mainContext`
- **Operations**: Uses `FetchDescriptor<T>` with predicates/sorts/limits; saves explicitly and logs latency. `GameStore` writes `GameSummary` on completion; `RosterStore` manages Player/Team/Preset CRUD.

## State & Concurrency

- **UI isolation**: `@MainActor` API
- **Actors/Sendable**: Result and error types are `Sendable`

## Logging & Metrics

- Emits events: `saveStarted/saveSucceeded`, `loadStarted/loadSucceeded`, `loadFailed`, with counts and `latencyMs` metadata
- Reset/maintenance operations log affected counts and reasons

## Error Handling

- **Typed errors**: `StorageError` provides user‑facing `LocalizedError` messages
- **User surfaces**: Apps display via their error views

## Maintenance Utilities

- **Purge**: Remove archived or all games by flags/age (see `PurgeOptions`)
- **Integrity**: Detect orphan summaries; repair relationships
- **Compaction**: Optional vacuum/maintenance

## References

- **Code**: `Core/Data/Persistence/SwiftDataStorage*.swift`, `Core/Data/Persistence/SwiftDataContainer.swift`
- **Related docs**: `systems/data/persistence.md`, `systems/data/modeling.md`, `systems/observability/logging.md`

---

## Validation checklist (must meet for acceptance)

- **Swift 6 strict**; no concurrency warnings
- **UI on `@MainActor`**; types are **`Sendable`**
- **Modern SwiftUI**: `@Query` only for simple view lists; storage for complex ops
- **SwiftData**: single app-level container via `SwiftDataContainer`
- **Typed errors** with `LocalizedError` where user-visible
- **Tests**: persistence, purge, integrity, and summary write/read paths covered
