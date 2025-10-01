# watchOS App Architecture

- Document name: watchOS App Architecture
- Category: architecture
- Area: watchOS
- Audience & Owners: engineers; watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Summary

- Purpose: Describe watchOS composition, navigation, container injection, and Core integration
- Scope: watchOS-specific structure and behavior; excludes iOS and Core internals
- Outcome: Readers can navigate code and understand watchOS responsibilities and boundaries

## Context & Diagram

- watchOS target is a thin app shell that composes the Watch package and injects the shared SwiftData container.

```text
PickleballGameTrackerWatch/
  PickleballGameTrackerWatchApp.swift  # @main

PickleballGameTrackerWatchPackage/
  Sources/GameTrackerWatchFeature/     # watchOS features and UI composition
```

## Layers & Boundaries

- Presentation: SwiftUI views, navigation
- Domain: managers/services provided by Core
- Data: storage APIs in Core; watchOS reads and delegates mutations

## Entry Points

- `PickleballGameTrackerWatch/PickleballGameTrackerWatchApp.swift`
- Composition root: `WatchGameCatalogView`

## Dependencies

- Frameworks: SwiftUI, SwiftData
- Internal packages: PickleballGameTrackerWatchPackage, PickleballGameTrackerCorePackage

## Data Flow

- Views → `ActiveGameStateManager`/`SwiftDataGameManager` → `SwiftDataStorage` → SwiftData

## Responsibilities

- Core responsibilities:
  - Provide navigation (`NavigationStack`) and core screens (Game Catalog, Active Game, Settings)
  - Inject and wire shared services and model container
- Non-goals:
  - Implement domain/business rules (lives in Core)

## Structure & Key Types

- Primary types: `WatchGameCatalogView`, `WatchActiveGameView`, `WatchActiveGameSettingsView`, `ScoreControlsView`
- File locations: `PickleballGameTrackerWatchPackage/Sources/GameTrackerWatchFeature/Features/...`
- Package structure: Modular SPM package with separate sources, tests, resources
- Initialization: `.modelContainer(SwiftDataContainer.shared.modelContainer)` at root; uses `ActiveGameStateManager.shared`

## Platform Sections

- watchOS: Simplified flows, touch-friendly controls, inline alerts; internal two-tab view in `WatchActiveGameView` for controls/score

## Data & Persistence

- Models: Consumes Core `@Model` types (e.g., `Game`)
- Container: Uses `SwiftDataContainer.shared.modelContainer`
- Storage: Interacts via `SwiftDataStorageProtocol` through managers

## State & Concurrency

- UI isolation: `@MainActor` views
- Observable state: `@Observable` managers; `@Environment(\.modelContext)` access
- Actors/Sendable: No cross-actor mutable sharing

## Navigation & UI

- Patterns: `NavigationStack`; vertical page browsing; press Play → sheet to choose presets or start new
- Components: Catalog cards and active game controls/settings
- Design System: `DesignSystem` tokens

## Systems Integration

- Logging: `LoggingService` sinks at app init
- Sync: `ActiveGameSyncService` for device sync visibility
- Haptics: Migrate from WatchKit to SwiftUI `SensoryFeedback` where available

## Error Handling

- Typed errors from storage/managers; minimal user surfaces

## Testing & Performance

- Tests: UI behaviors and persistence integration
- Performance: Lightweight screens; minimal layout depth; subtle animations

## Version Differences

| Version | Behavior changes         | UI updates          | Data schema      | Migration impact |
| ------- | ------------------------ | ------------------- | ---------------- | ---------------- |
| v0.3    | Baseline catalog         | Active Game basic   | Initial models   | None             |
| v0.6    | Sync visibility          | Controls refined    | Stable summaries | None             |
| v1.0    | Core consolidation       | Two-tab active view | N/A              | None             |
| Future  | Cloud sync participation | Deeper statistics   | Cloud DTOs       | Staged           |

### v0.3 Details

- Changes: initial watch shell and catalog
- Migration: N/A
- Acceptance criteria: app builds and navigates

### v0.6 Details

- Changes: device sync visibility
- Migration: none
- Acceptance criteria: sync status surfaced without blocking UI

### v1.0 Details

- Changes: strict concurrency and Core integration
- Migration: none
- Acceptance criteria: zero concurrency warnings; tests green

## Open Questions & Future Work

- Serving rotation/side switching enforcement
- Cloud sync and realtime participants

## References

- Code: watch app entry; Watch package features
- Related docs: [[architecture/overview]], [[systems/runtime/watchos-runtime-rules]], [[features/live-game]]

## Validation checklist

- Baseline validation respected; no concurrency warnings
- UI on `@MainActor`; shared types are `Sendable`
- Single SwiftData container at app root
