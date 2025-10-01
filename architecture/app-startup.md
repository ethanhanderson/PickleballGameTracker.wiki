# App Startup (Initialization Strategy)

- Document name: App Startup (Initialization Strategy)
- Category: technical-detail
- Area: runtime
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Problem Statement

- Launch without blocking initialization UI while ensuring logging, store validation/recovery, and sync enablement occur reliably in the background.

## Constraints & Assumptions

- Swift 6 strict concurrency; UI on `@MainActor`
- Single `ModelContainer` injected at app roots
- Avoid non‑Sendable types across concurrency boundaries

## Options Considered

- Blocking initialization screen vs background initialization with immediate navigation shell
- Synchronous container validation vs asynchronous validation from composition root

## Decision & Rationale

- Use background initialization from the navigation composition root; inject container at app root. This provides immediate UI and adheres to strict concurrency.

## Architecture Impact

- iOS shows `AppNavigationView` immediately; watchOS remains instant
- Background tasks configure logging, validate storage, and enable device sync

## API Contracts / Specifications

- Inject model container: `.modelContainer(SwiftDataContainer.shared.modelContainer)`
- Validate storage: `SwiftDataContainer.validateAndRecoverStore()` (background)
- Enable sync: `ActiveGameStateManager.setSyncEnabled(true)` after configuration
- Platform targets depend on the SPM product named `Core` and import it with `import Core` where Core APIs are referenced.
- Composition roots create managers and stores; pass via `@Environment` or local `@State`.

## Algorithm / Implementation Details

- Configure `LoggingService` sinks (`OSLogSink`, `ConsoleSink`) in app init
- Run validation in `.task` from `AppNavigationView` with lifecycle cancellation
- Use typed `ContainerStatistics` for diagnostics; avoid `[String: Any]`

## Data Formats & Persistence

- `SwiftDataContainer` provides the `ModelContainer`; file protection `NSFileProtectionCompleteUntilFirstUserAuthentication`

## Security & Privacy

- No sensitive data in logs; structured logging only

## Performance Characteristics

- Faster perceived launch; background tasks are lightweight and cancellable

## Failure Modes & Mitigations

- Early UI interacts with storage before validation: container exists; validation is safe to run after
- Actor boundary issues: use Sendable DTOs for diagnostics

## Rollout & Migration Plan

- Remove splash; ship background initialization with smoke tests on pinned destinations

## Version Differences

| Version | Contract changes   | Behavior changes | Risks  | Migration impact |
| ------- | ------------------ | ---------------- | ------ | ---------------- |
| v0.3    | N/A                | Splash used      | Low    | N/A              |
| v0.6    | Add validation API | Background init  | Medium | Remove splash    |
| v1.0    | Stabilized APIs    | Immediate UI     | Low    | None             |
| Future  | Cloud enablement   | Sync hardening   | Medium | Staged           |

### v0.3 Details

- Changes: initial splash gating
- Migration: N/A
- Acceptance criteria: app launches with splash

### v0.6 Details

- Changes: background initialization; validation API
- Migration: remove splash; inject container at root
- Acceptance criteria: immediate UI; diagnostics logged; no blocking

### v1.0 Details

- Changes: consolidated strict concurrency; device sync enablement
- Migration: none
- Acceptance criteria: zero concurrency warnings; pinned destination builds green

## References

- Code: `PickleballGameTracker/PickleballGameTrackerApp.swift`, platform package `AppNavigationView`, Core `SwiftDataContainer`, `Logging/*`, `ActiveGameStateManager`, `SwiftDataStorage`
- Related docs: [[architecture/overview]], [[systems/observability/logging]], [[systems/runtime/state-management]]

## Validation checklist

- Contracts validated by tests
- Performance goals met; structured logs with Sendable DTOs
- Concurrency rules respected; UI on `@MainActor`
