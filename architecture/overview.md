# Architecture Overview

- Document name: Architecture Overview
- Category: architecture
- Area: cross-cutting
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-29
- Status: active
- Version: v1.0

## Summary

- Purpose: High-level map of layers, boundaries, and data flow across iOS, watchOS, and Core.
- Scope: Cross-platform architecture and boundaries; excludes feature specifics and deep system configuration.
- Outcome: Readers understand responsibilities and how data moves through the system.

## Context & Diagram

- Multi-package workspace: thin app targets compose Swift packages that own features and business logic.

```text
# High-level code map
PickleballGameTracker/                  # iOS app shell (thin)
  PickleballGameTrackerApp.swift        # @main, composes package features

PickleballGameTrackerWatch/             # watchOS app shell (thin)
  PickleballGameTrackerWatchApp.swift   # @main, composes watch package

PickleballGameTrackerPackage/
  Sources/GameTrackerFeature/           # iOS features/UI composition

PickleballGameTrackerWatchPackage/
  Sources/GameTrackerWatchFeature/      # watchOS features/UI composition

PickleballGameTrackerCorePackage/
  Sources/GameTrackerCore/              # models, services, storage, logging, sync
```

## Layers & Boundaries

- Presentation layer: SwiftUI views, navigation, composition in platform packages
- Domain layer: managers/services and rules in Core
- Data layer: SwiftData storage, stores, DTOs in Core
- Cross-cutting: logging, haptics, sync, design system in Core

## Entry Points

- iOS: `PickleballGameTracker/PickleballGameTrackerApp.swift`
- watchOS: `PickleballGameTrackerWatch/PickleballGameTrackerWatchApp.swift`
- Package composition roots: platform `App/` and `Core/` folders

## Dependencies

- Frameworks: SwiftUI, SwiftData, OSLog, WatchConnectivity (sync), SwiftCharts (optional)
- Internal packages: PickleballGameTrackerPackage, PickleballGameTrackerWatchPackage, PickleballGameTrackerCorePackage

## Data Flow

- UI → `LiveGameStateManager` → `SwiftDataGameManager` → `SwiftDataStorage` → SwiftData `ModelContainer`.
- Events via `LoggingService`; device sync via `ActiveGameSyncService`.
- History lists use `GameSummary` projection; drill‑in hydrates full `Game`.

### Game creation handoff (type → team size → participants → live)

- Selection happens in Features (Games, Player & Team Management): choose a game type, then team size (singles/doubles) if allowed by the type, then pick players or teams. That configuration is passed to `LiveGameStateManager`, which instantiates the game and presents `LiveView`. `LiveGameMiniPreview` mirrors the configured type and participants.

## Responsibilities

- Core responsibilities:
  - Define layered boundaries and platform responsibilities
  - Centralize shared logic in Core with strict concurrency
- Non-goals:
  - Feature UI details (see features)
  - Deep system configuration (see systems)

## Structure & Key Types

- Presentation: app Screens/Components per platform package
- Domain: `LiveGameStateManager`, `SwiftDataGameManager`
- Data: `SwiftDataContainer`, `SwiftDataStorageProtocol`, `SwiftDataStorage`, stores (`GameStore`, `RosterStore`)
- Initialization: Single SwiftData container injected via `.modelContainer(SwiftDataContainer.shared.modelContainer)` in both app targets

## Platform Sections

- Core: models, services, logging, sync hooks, and design system
- iOS: `TabView` + `NavigationStack`; tabs: Games, History, Players & Teams, Statistics, Search
- watchOS: Simplified `NavigationStack`; active game–focused flows

## State & Concurrency

- UI isolation: `@MainActor`
- Shared mutable state: actors; Sendable conformance at boundaries
- Use `.task` in views; no `Task {}` in `onAppear`

## Navigation & UI

- Patterns: iOS `TabView` + `NavigationStack`; watchOS `NavigationStack`
- Design System: tokens via Core `DesignSystem`

## Systems Integration

- Logging: `LoggingService` with sinks (`OSLogSink`, `ConsoleSink`)
- Sync: `ActiveGameSyncService` for device sync
- Haptics: `HapticFeedbackService`

## Error Handling

- Typed errors from storage/managers with user-readable messages
- Non-blocking user surfaces where applicable

## Testing & Performance

- Persistence, concurrency/actors, UI behaviors, statistics aggregation, history pagination
- Stable IDs, minimal `body` work, pre-aggregation for charts, efficient fetch descriptors

## Version Differences

| Version | Architecture changes        | Data contracts               | Migration impact | Deprecations          |
| ------- | --------------------------- | ---------------------------- | ---------------- | --------------------- |
| v0.3    | Baseline packages, iOS tabs | Initial `Game`/`GameSummary` | None             | N/A                   |
| v0.6    | Watch sync hooks            | Add sync DTOs                | Seed defaults    | Legacy splash removed |
| v1.0    | Core consolidation          | Stabilized schemas           | None             | N/A                   |
| Future  | Cloud sync, realtime        | New event streams            | Staged           | TBD                   |

### v0.3 Details

- Changes: initial package layout; SwiftData models; history projection
- Migration: N/A
- Acceptance criteria: builds; history lists show summaries; drill-in hydrates

### v0.6 Details

- Changes: device sync hooks; app startup simplification
- Migration: seed defaults; remove splash view
- Acceptance criteria: sync visibility; no blocking init UI

### v1.0 Details

- Changes: core consolidation, strict concurrency
- Migration: none
- Acceptance criteria: zero concurrency warnings; tests green

## Open Questions & Future Work

- Serving rotation and side switching enforcement in UI
- Cloud accounts/sync (v0.6+); realtime and social features (v1.0+)

## References

- Code: platform app files; platform packages; Core services and models
- Related docs: [[systems/observability/logging]], [[systems/runtime/state-management]], [[features/README]], [[systems/README]]

## Validation checklist

- Swift 6 strict concurrency respected
- UI on `@MainActor`; shared types are `Sendable`
- SwiftData container and schema valid
- DesignSystem tokens used; no hardcoded styles
- Tests cover critical flows
