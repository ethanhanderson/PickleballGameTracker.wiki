# Glossary — Core Types and Paths

- Document name: Glossary — Core Types and Paths
- Category: technical-detail
- Area: cross-cutting
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Problem Statement

- Provide a quick reference for domain types and where to find their code and related docs.

## Constraints & Assumptions

- High-signal links only; keep concise and skimmable

## References (by area)

### Models (SwiftData `@Model`)

- Game: `PickleballGameTrackerCorePackage/Sources/Core/Domain/Models/Game.swift`
- GameType: `PickleballGameTrackerCorePackage/Sources/Core/Domain/Models/GameType.swift`
- GameVariation: `PickleballGameTrackerCorePackage/Sources/Core/Domain/Models/GameVariation.swift`
- PlayerProfile: `PickleballGameTrackerCorePackage/Sources/Core/Domain/Models/PlayerProfile.swift`
- TeamProfile: `PickleballGameTrackerCorePackage/Sources/Core/Domain/Models/TeamProfile.swift`

### Services (Core)

- SwiftDataContainer: `PickleballGameTrackerCorePackage/Sources/Core/Data/SwiftDataContainer.swift`
- SwiftDataStorageProtocol: `PickleballGameTrackerCorePackage/Sources/Core/Data/SwiftDataStorageProtocol.swift`
- SwiftDataStorage: `PickleballGameTrackerCorePackage/Sources/Core/Data/SwiftDataStorage.swift`
- SwiftDataGameManager: `PickleballGameTrackerCorePackage/Sources/Core/Application/SwiftDataGameManager.swift`
- LiveGameStateManager: `PickleballGameTrackerCorePackage/Sources/Core/Application/LiveGameStateManager.swift`
- ActiveGameSyncService: `PickleballGameTrackerCorePackage/Sources/Core/Platform/ActiveGameSyncService.swift`
- HapticFeedbackService: `PickleballGameTrackerCorePackage/Sources/Core/Platform/HapticFeedbackService.swift`

### Logging

- LoggingService & sinks: `PickleballGameTrackerCorePackage/Sources/Core/Foundation/Logging/*`
- Doc: `systems/observability/logging.md`

### Navigation

- iOS AppNavigation: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/AppNavigationView.swift`
- Destinations: `.../Features/Navigation/*`
- Doc: `systems/ux/navigation.md`

### Design System

- Tokens: `PickleballGameTrackerCorePackage/Sources/Core/Foundation/DesignSystem.swift`
- Doc: `systems/ux/design-system.md`

### Persistence & Storage

- Container: `.../Data/SwiftDataContainer.swift`
- Storage API: `.../Data/SwiftDataStorageProtocol.swift`
- Storage impl: `.../Data/SwiftDataStorage.swift`
- Docs: `systems/data/persistence.md`, `systems/data/storage.md`

### State & Sync

- State managers: `.../Application/SwiftDataGameManager.swift`, `.../Application/LiveGameStateManager.swift`
- Sync: `.../Platform/ActiveGameSyncService.swift`
- Docs: `systems/runtime/state-management.md`, `systems/runtime/sync.md`

### Features (selected entry points)

- Active Game: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Live/Screens/LiveView.swift` (iOS), `PickleballGameTrackerWatchPackage/Sources/GameTrackerWatchFeature/Features/ActiveGame/WatchActiveGameView.swift`
- History: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/History/Screens/GameHistoryView.swift`
- Completed Game: `features/completed-game-view.md`
- Statistics: `features/statistics.md`
- Author Profiles: `features/author-profiles.md`

### Errors & Telemetry

- Error handling: `systems/observability/error-and-telemetry.md`

### Testing & Performance

- Doc: `systems/observability/testing-and-performance.md`

## Version Differences

| Version | Contract changes | Behavior changes | Risks | Migration impact |
| ------- | ---------------- | ---------------- | ----- | ---------------- |
| v0.3    | Initial listing  | N/A              | Low   | N/A              |
| v0.6    | Add live manager | Link updates     | Low   | None             |
| v1.0    | Consolidation    | Current paths    | Low   | None             |

### v1.0 Details

- Changes: Updated paths to current package structure; consolidated manager names
- Acceptance criteria: Links resolve; page remains concise

## References

- Related docs: [[architecture/overview]], [[systems/README]]

## Validation checklist

- Contracts validated by spot-checking links
- Content remains concise and skimmable
