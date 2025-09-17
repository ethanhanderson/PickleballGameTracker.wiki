# Persistence (SwiftData)

- **Document name**: Persistence (SwiftData)
- **Category**: systems
- **Area**: cross-cutting (SharedGameCore, iOS, watchOS)

## Summary

- **Purpose**: Document how SwiftData is configured and used across the app.
- **Scope**: Model container setup (prod + previews), schema, reset policy, and error/logging; excludes storage API details (see storage).
- **Outcome**: Readers can understand and safely extend persistence configuration.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-09-17
- **Status**: draft
- **Version**: v0.3 baseline

## Architecture Context

- **Layer**: data
- **Entry points**: `SwiftDataContainer` (creates config and seeds default variations)
- **Dependencies**: SwiftData
- **Data flow**: Features/managers use `ModelContainer.mainContext` for fetch/save; History lists use `GameSummary` for fast listing and hydrate `Game` on drill‑in.

## Responsibilities

- **Core responsibilities**:
  - Create and configure the single application `ModelContainer`
  - Define schema and storage location (Application Support)
  - Provide in‑memory preview containers with deterministic seeding
  - Provide reset utilities and surface initialization failure UI
- **Non-goals**:
  - Feature-specific CRUD APIs (handled by repositories/storage)

## Structure & Key Types

- **Primary types**: `SwiftDataContainer`
- **File locations**: `PickleballGameTrackerCorePackage/Sources/Core/Data/Persistence/SwiftDataContainer.swift`
- **Initialization**: Access via `SwiftDataContainer.shared.modelContainer`; injected at app roots

## Platform Sections (use as needed)

- **SharedGameCore**: Owns container creation and configuration
- **iOS**: Applies `.modelContainer(SwiftDataContainer.shared.modelContainer)` at root; views use `@Environment(\.modelContext)` and `@Query`
- **watchOS**: Same pattern; separate store path

## Data & Persistence

- **Models**: `Game`, `GameSummary`, `GameVariation`, `PlayerProfile`, `TeamProfile`, `GameTypePreset`, `GameEvent` registered in schema
- **Container (prod)**: File‑backed at Application Support subfolder per platform; CloudKit disabled for v0.3
- **Container (previews)**: In‑memory with optional seeding via `PreviewDataSeeder`/`SwiftDataContainer.createPreviewContainer(...)` (autosave disabled for preview determinism)
- **Storage usage**: Consumers generally operate via repositories/stores or `SwiftDataStorage`

## Store URL Strategy and File Protection

- **Store location**: `Application Support/PickleballScoreTracking.iOS/PickleballGames.sqlite` on iOS; `...watchOS/...` on watchOS
- **File protection (iOS)**: `NSFileProtectionCompleteUntilFirstUserAuthentication` applied to directory and sqlite sidecars
- See decision record: `systems/data/decision-store-url-and-file-protection.md`

## State & Concurrency

- **UI isolation**: UI reads/writes via main context under `@MainActor`
- **Actors/Sendable**: Container service is `@MainActor`; value/DTO types are `Sendable`

## Reset Policy & Error Surface (v0.3)

- **Policy**: No migrations; on incompatibility/corruption, prefer reset
- **Utilities**: `SwiftDataContainer.shared.resetStoreFiles()` removes sqlite, `-wal`, `-shm` and clears live reference
- **UI**: `PersistenceResetPromptView` provides user affordance to reset when fallback in‑memory is active
- **Fallback**: If initialization fails, the container uses an in‑memory fallback; a prompt invites reset. We also run a health check and log results on app start.

## Logging & Metrics

- **Init logs**: Store directory path, success/failure, fallback usage
- **Ops logs**: Save/load events with counts and latency metadata
- **Reset logs**: User‑initiated resets emit info/error events with context

## Testing & Performance

- **Indices**: Apply indices as needed on hot fields (tracked in models)
- **Fetch descriptors**: Use predicates/sort/limits for lists
- **Previews**: Deterministic, seeded in‑memory containers via `PreviewDataSeeder`

## References

- **Code**: `Core/Data/Persistence/SwiftDataContainer.swift`
- **Related docs**: `systems/data/storage.md`, `systems/data/modeling.md`, `systems/data/decision-store-url-and-file-protection.md`, `systems/ux/previews.md`

---

## Validation checklist (must meet for acceptance)

- **Swift 6 strict**; no concurrency warnings
- **Single app‑level `ModelContainer`** injected into iOS and watchOS roots
- **Application Support URL** and iOS file protection applied
- **Fallback** path logs and reset UI available
- **Previews** use in‑memory seeded containers
- **Typed errors/logging** present for persistence init and operations
