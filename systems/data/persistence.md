# Persistence (SwiftData Container & Store Policy)

- Document name: Persistence
- Category: system
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-29
- Status: active
- Version: v1.0

## Summary

- Purpose: Define a single SwiftData `ModelContainer` for the app, store locations, file protection, preview containers, and reset/health policy.
- Scope: Container configuration and operations; excludes feature storage APIs (see storage).

## Container Configuration

- Single `ModelContainer` created by Core: `SwiftDataContainer.shared.modelContainer`.
- Schema includes: `Game`, `GameSummary`, `GameVariation`, `GameTypePreset`, `PlayerProfile` (with `isGuest` flag), `TeamProfile`, `GameEvent`.
- Store URL: Application Support directory per platform.
- iOS file protection: `NSFileProtectionCompleteUntilFirstUserAuthentication` applied to the store directory and SQLite sidecars (`.sqlite`, `-wal`, `-shm`).
- Guest players: Persist permanently for game history but excluded from roster queries via `isGuest = true` predicate.

## Preview & Test Containers

- In-memory containers provided by `Support/Preview` (see `PreviewEnvironment`) with autosave disabled.
- Deterministic datasets seeded via `PreviewDataSeeder` for stable previews/tests.
- Flexible data generation via factories:
  - `CompletedGameFactory` - Realistic completed games with configurable properties
  - `GameVariationFactory` - Game rule variations with validation and matchup support
- Use seeded vs empty variants for list vs empty-state previews.

## Reset & Health Utilities

- `StoreResetUtilities` remove the primary SQLite and sidecar files safely, then reinitialize the container.
- Health checks log schema versions, model counts, and last vacuum date.
- All operations logged via `LoggingService`.

## Concurrency & Access

- UI code injects the container at app roots: `.modelContainer(SwiftDataContainer.shared.modelContainer)`.
- No direct `@Model` mutation from UI; mutations go through managers/stores.
- All UI-facing APIs are `@MainActor`; background validation runs via structured concurrency.

## References

- Related: [[systems/data/storage]], [[systems/data/model-ValueAndDTOs]], [[architecture/shared-core]], [[systems/runtime/preview-environment]]
- Code: `GameTrackerCore/Data/Persistence/**`, `GameTrackerCore/Support/Preview/**`
- Factories:
  - `CompletedGameFactory` - Flexible completed game generation
  - `GameVariationFactory` - Validated game variation generation with matchup support

## Validation checklist

- Single shared container initialized by Core
- iOS file protection applied to store and sidecars
- Preview containers are in-memory and seeded deterministically
- Reset path verified; health checks log details
