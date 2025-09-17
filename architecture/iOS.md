# iOS App Architecture

- **Document name**: iOS App Architecture
- **Category**: architecture
- **Area**: iOS

## Summary

- **Purpose**: Describe iOS app composition, navigation, container injection, and integration with `SharedGameCore`.
- **Scope**: iOS-specific structure and behaviors; excludes watchOS and shared-core internals.
- **Outcome**: Readers can navigate code and understand iOS responsibilities and boundaries.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS engineering
- **Last updated**: 2025-09-08
- **Status**: draft
- **Version**: v0.3 baseline

## Architecture Context

- **Layer**: presentation with thin UI; delegates business logic to shared services
- **Entry points**: `PickleballGameTrackerApp`, `AppNavigationView`
- **Dependencies**: SwiftUI, SwiftData, `SharedGameCore`
- **Data flow**: Views → managers/stores (`SwiftDataGameManager`, `GameStore`, `RosterStore`) → `SwiftDataStorage` → SwiftData; History lists use `GameSummary` via `@Query` and hydrate `Game` on selection

## Responsibilities

- **Core responsibilities**:
  - Provide iOS navigation (`TabView` + `NavigationStack`) and screens (Games, History, Players & Teams, Statistics, Search, Active Game)
  - Inject and wire shared services and container
- **Non-goals**:
  - Implement domain/business rules (lives in `SharedGameCore`)

## Structure & Key Types

- **Primary types**: `AppNavigationView`, `GameHomeView`, `GameDetailView`, `GameHistoryView`, `GameSearchView`, `LiveView`
- **File locations**: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/*`
- **Initialization**: `.modelContainer(SwiftDataContainer.shared.modelContainer)` applied at app root; state managers configured in `AppNavigationView` (runs store validation/health check on launch)

## Data & Persistence

- **Models**: Consumes `SharedGameCore` `@Model` types (e.g., `Game`, `GameSummary`)
- **Container**: Uses `SwiftDataContainer.shared.modelContainer`
- **Storage**: Interacts via stores and/or `SwiftDataStorage`

## State & Concurrency

- **UI isolation**: `@MainActor` views
- **Observable state**: `@Observable` managers; `@Environment(\.modelContext)` access
- **Actors/Sendable**: Adheres to Sendable requirements; no cross-actor mutable sharing

## Systems Integration

- **Logging**: Configured at app init; uses `LoggingService` sinks
- **Reset Path**: Shows `PersistenceResetPromptView` when fallback in‑memory container is detected

## Validation checklist (must meet for acceptance)

- App root injects `SwiftDataContainer.shared.modelContainer`
- History uses `GameSummary` via `@Query` with `completedDate` sort
- Strict Swift 6 concurrency with `@MainActor` views
