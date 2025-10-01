# iOS App Architecture

- Document name: iOS App Architecture
- Category: architecture
- Area: iOS
- Audience & Owners: engineers; iOS engineering
- Last updated: 2025-09-29
- Status: active
- Version: v1.0

## Summary

- Purpose: Describe iOS composition, navigation, container injection, and Core integration
- Scope: iOS-specific structure and behavior; excludes watchOS and Core internals
- Outcome: Readers can navigate code and understand iOS responsibilities and boundaries

## Context & Diagram

- iOS target is a thin app shell that composes Swift packages and injects the shared SwiftData container.

```text
PickleballGameTracker/
  PickleballGameTrackerApp.swift  # @main entry point

PickleballGameTrackerPackage/
  Sources/GameTrackerFeature/     # iOS features and UI composition
```

## Layers & Boundaries

- Presentation: SwiftUI views, navigation, composition
- Domain: managers/services provided by Core
- Data: storage APIs in Core; iOS reads and delegates mutations

## Entry Points

- `PickleballGameTracker/PickleballGameTrackerApp.swift`
- Composition root: `AppNavigationView` in `PickleballGameTrackerPackage`

## Dependencies

- Frameworks: SwiftUI, SwiftData
- Internal packages: PickleballGameTrackerPackage, PickleballGameTrackerCorePackage

## Data Flow

- Views → managers/stores (`SwiftDataGameManager`, `GameStore`, `RosterStore`) → `SwiftDataStorage` → SwiftData
- History lists use `GameSummary` via `@Query`; detail hydrates `Game`

## Responsibilities

- Core responsibilities:
  - Provide iOS navigation (`TabView` + `NavigationStack`) and screens (Games, History, Players & Teams, Statistics, Search, Active Game)
  - Inject and wire shared services and model container
- Non-goals:
  - Implement domain/business rules (lives in Core)

## Structure & Key Types

- Primary types: `AppNavigationView`, `CatalogView`, `GameDetailView`, `GameHistoryView`, `GameSearchView`, `RosterView`, `SetupView`, `LiveView`
- File locations: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/*`
- Initialization: `.modelContainer(SwiftDataContainer.shared.modelContainer)` at app root; managers configured in `AppNavigationView`

## Platform Sections

- iOS: Tabs for Games, History, Players & Teams, Statistics, Search; Active Game presented as full‑screen cover

## State & Concurrency

- UI isolation: `@MainActor` views
- Observable state: `@Observable` managers; `@Environment(\.modelContext)`
- Actors/Sendable: No cross-actor mutable sharing

## Navigation & UI

- Patterns: `TabView` + `NavigationStack`; full‑screen cover for Active Game
- Design System: Use Core tokens for styling

## Systems Integration

- Logging: `LoggingService` sinks configured at app init
- Reset Path: Show `PersistenceResetPromptView` when in‑memory fallback is detected

## Error Handling

- Typed errors surfaced through managers and rendered as non-blocking alerts/surfaces

## Testing & Performance

- Tests: navigation, history queries, basic flows
- Performance: lazy stacks, stable IDs, minimal work in `body`

## Version Differences

| Version | Behavior changes           | UI updates                 | Data schema        | Migration impact |
| ------- | -------------------------- | -------------------------- | ------------------ | ---------------- |
| v0.3    | Baseline tabs              | Initial flows              | Initial models     | None             |
| v0.6    | Startup simplification     | Active Game cover          | History projection | None             |
| v1.0    | Core integration hardening | Reset path surfaced        | Stable schemas     | None             |
| Future  | Cloud accounts/sync        | Deep links across features | Cloud DTOs         | Staged           |

### v0.3 Details

- Changes: initial app shell and tabs
- Migration: N/A
- Acceptance criteria: app builds and navigates to tabs

### v0.6 Details

- Changes: direct launch to navigation; background initialization
- Migration: remove splash; inject container at root
- Acceptance criteria: no blocking init UI; history uses `@Query`

### v1.0 Details

- Changes: strict concurrency and Core consolidation
- Migration: none
- Acceptance criteria: zero concurrency warnings; tests green

## Open Questions & Future Work

- Cloud accounts/sync participation; richer deep links

## References

- Code: app entry, platform package features
- Related docs: [[architecture/overview]], [[systems/ux/navigation]], [[features/history]]

## Validation checklist

- App root injects `SwiftDataContainer.shared.modelContainer`
- History uses `GameSummary` via `@Query` with `completedDate` sort
- Strict Swift 6 concurrency with `@MainActor` views
