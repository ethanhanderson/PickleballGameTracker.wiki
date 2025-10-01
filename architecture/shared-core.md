# Core Package Architecture (Shared Core)

- Document name: Core Package Architecture
- Category: architecture
- Area: Core (Shared Core)
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Summary

- Purpose: Define organization, boundaries, philosophy, and flows for the Core package powering iOS/watchOS
- Scope: Package internals and how apps consume them; excludes app view composition
- Outcome: Clear guidance for using and evolving Core with SwiftUI and SwiftData

## Context & Diagram

- Path: `PickleballGameTrackerCorePackage/Sources/Core`
- Layer: domain and data; shared tokens/utilities (no feature UI)
- Data flow: Apps → `LiveGameStateManager` → `SwiftDataGameManager` → `SwiftDataStorage` → SwiftData `ModelContainer`

```text
PickleballGameTrackerCorePackage/
  Sources/Core/
    Application/    # managers, runtime services
    Data/           # storage, repositories, seeding
    Domain/         # models and value types
    Platform/       # sync, platform services
    Foundation/     # logging, design system
```

## Authoritative Directory Structure (canonical)

```text
PickleballGameTrackerCorePackage/
  Package.swift
  Sources/
    Core/
      Domain/
        Models/                 # @Model entities persisted with SwiftData
          Game.swift
          GameSummary.swift
          GameVariation.swift
          GameTypePreset.swift
          PlayerProfile.swift
          TeamProfile.swift
          GameEvent.swift
        Values/                 # Non-persisted enums/value types (Codable, Sendable)
          GameType.swift
          ServerPosition.swift
          SideOfCourt.swift
          GameState.swift
          ScoringType.swift
          ServingRotation.swift
          SideSwitchingRule.swift
          PlayerSkillLevel.swift
          PlayerHandedness.swift
        DTO/                    # Wire formats for sync/backup (Codable, Sendable)
          ActiveGameStateDTO.swift
          HistoryGameDTO.swift
          SyncMessage.swift

      Data/
        Persistence/
          SwiftDataContainer.swift       # Creates/configures shared ModelContainer
          PreviewDataSeeder.swift        # Deterministic seeding for previews/tests
          StoreResetUtilities.swift      # Reset/remove store files; health checks
        Storage/
          SwiftDataStorageProtocol.swift # Typed async facade for persistence ops
          SwiftDataStorage.swift         # Concrete implementation using SwiftData
          SwiftDataRepository.swift      # Generic repository primitive (T: Model)
        Stores/                          # Feature-oriented typed stores
          GameStore.swift
          RosterStore.swift

      Application/
        Game/
          SwiftDataGameManager.swift     # Rules, validation, projections
          LiveGameStateManager.swift     # @MainActor coordinator for live play
          TimerManager.swift
        Players/
          PlayerTeamManager.swift        # Roster/team/preset lifecycle coordination
        Runtime/
          GameStateProtocol.swift        # Contracts for runtime transitions

      Platform/
        Sync/
          ActiveGameSyncService.swift    # Actor; WCSession integration, throttling

      Foundation/
        Logging/
          LoggingService.swift           # Facade + sinks (os.Logger, console)
        DesignSystem/
          Tokens.swift                   # Semantic colors, spacing, typography
        Utilities/
          ResultBuilders.swift
          Predicates.swift
          DateUtilities.swift
        Errors/
          CoreError.swift                # Typed errors w/ LocalizedError

      PreviewSupport/
        PreviewContainers.swift          # In-memory containers; autosave disabled

  Tests/
    (empty; intentionally left blank)
```

Notes

- Models folder must not import SwiftUI; keep platform-agnostic.
- Views are not part of Core; UI composes these services in platform packages.
- All public/Core entry points should be documented in-line.

## Goals

- Keep UI thin: model–view architecture with native SwiftUI state; no ViewModels.
- Single SwiftData container for the app; all persistence via typed storage APIs.
- Strict Swift 6 concurrency: `@MainActor` for UI-facing types; actors for shared mutable state; `Sendable` safety.
- Deterministic preview infrastructure: in-memory containers and seeding.
- Explicit flows for live game play, history, roster/presets, and sync.
- Projection strategy: write `GameSummary` on completion; hydrate full `Game` on drill‑in.
- Clear boundaries: apps compose, Core manages domain/data/runtime.

## Principles

- Modern SwiftUI patterns: `@Observable`, `@Bindable`, `.task` for lifecycle-aware async; no `Task {}` in `onAppear`.
- `@MainActor` for all UI-facing APIs; managers/stores expose `@MainActor` entry points.
- Use actors for shared state (e.g., device sync); prefer value types across concurrency boundaries.
- Enforce `Sendable` on DTOs/value types; avoid `@unchecked Sendable` unless justified.
- No direct `@Model` mutation from UI; mutations go through managers/stores for validation, logging, persistence, and sync.
- Single source of truth (SwiftData container) created/configured by Core.
- Typed errors with user-readable messages surfaced to apps where applicable.

## Layers & Boundaries

- Domain/Models: `Game`, `GameVariation`, `GameSummary`, `GameType`, `GameTypePreset`, `PlayerProfile`, `TeamProfile`, `GameEvent`
- Application/Game: `LiveGameStateManager`, `TimerManager`
- Application/Players: `PlayerTeamManager`
- Data/Persistence: `SwiftDataContainer`, `SwiftDataStorageProtocol`, `SwiftDataStorage`, `SwiftDataRepository<T>`, `GameStore`, `RosterStore`, seeding
- Platform/Sync: `ActiveGameSyncService` (actor)
- Foundation: Logging and Design System tokens

## Entry Points

- Apps integrate Core by injecting a single `ModelContainer` via `SwiftDataContainer.shared.modelContainer`
- Managers created in composition roots and passed via state/environment

## Dependencies

- Frameworks: SwiftUI (Observation), SwiftData, WatchConnectivity, OSLog
- Internal packages: PickleballGameTrackerCorePackage

## Data Flow

- UI → Live manager → Game manager → Storage → SwiftData
- History: `GameStore` writes/reads `GameSummary` projections

## Responsibilities

- Core responsibilities:
  - Define domain models with SwiftData `@Model` and value types
  - Provide storage protocol and concrete implementation; repository primitives and stores
  - Provide live play coordination services and runtime managers
  - Expose logging, sync hooks, haptics, and design system tokens
- Non-goals:
  - App navigation, routing, or view layout
  - Platform-specific styling beyond semantic tokens

## State & Concurrency

- UI types `@MainActor`; storage and managers expose `@MainActor` APIs
- Sync services isolated in an actor
- Sendable at concurrency boundaries; prefer value types for DTOs
- Use `.task` in views; never `Task {}` in `onAppear`

## Navigation & UI

- Not applicable (no feature UI in Core); Core exports tokens for app use

## Systems Integration

- Logging: `Log` types and sinks
- Sync: WatchConnectivity via `ActiveGameSyncService`
- Haptics: `HapticFeedbackService`

## Error Handling

- Typed errors surfaced from storage/managers; apps present user messages

## Testing & Performance

- Tests: persistence, concurrency/actors, game flows, sync paths
- Performance: efficient fetch descriptors; avoid heavy work on main actor

## Version Differences

| Version | Architecture changes    | Data contracts          | Migration impact   | Deprecations            |
| ------- | ----------------------- | ----------------------- | ------------------ | ----------------------- |
| v0.3    | Baseline models/storage | Initial schemas         | None               | N/A                     |
| v0.6    | Seeding & summaries     | Add `GameSummary` flows | Backfill summaries | Legacy managers removed |
| v1.0    | Core consolidation      | Stable storage API      | None               | N/A                     |
| Future  | Cloud DTOs/sync         | New endpoints           | Staged             | TBD                     |

### v0.3 Details

- Changes: initial domain models, storage protocol/impl
- Migration: N/A
- Acceptance criteria: build with single container; basic CRUD

### v0.6 Details

- Changes: seeding defaults, summary projections
- Migration: backfill summaries for existing data
- Acceptance criteria: history lists via summaries

### v1.0 Details

- Changes: strict concurrency; Live manager consolidation
- Migration: none
- Acceptance criteria: zero concurrency warnings; tests green

## Open Questions & Future Work

- Cloud sync design; realtime collaboration; refined telemetry

## References

- Code: `Core/Application/**`, `Core/Data/**`, `Core/Domain/**`, `Core/Platform/**`, `Core/Foundation/**`
- Related docs: [[systems/data/persistence]], [[systems/data/storage]], [[systems/runtime/state-management]]

## Validation checklist

- Zero strict-concurrency warnings under Swift 6.
- All UI-facing APIs are `@MainActor`.
- Value/DTO types are `Sendable` and `Codable` as required.
- Single `ModelContainer`; iOS file protection applied; preview containers are in-memory and seeded.
- `GameSummary` projection written on completion only; history queries are fast and paginate if needed.
- Sync round-trips active game state across iOS/watchOS under throttling policy.
- Logs and health checks align with observability docs; reset path verified manually.
