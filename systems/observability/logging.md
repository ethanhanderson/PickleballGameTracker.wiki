# Logging

- **Document name**: Logging
- **Category**: systems
- **Area**: SharedGameCore

## Summary

- **Purpose**: Describe structured logging, sinks, and how logs are emitted across the app.
- **Scope**: `LoggingService`, sinks, events, contexts; excludes analytics.
- **Outcome**: Readers can emit, filter, and route logs consistently.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-09-17
- **Status**: draft
- **Version**: v0.3 baseline

## Architecture Context

- **Layer**: cross-cutting service
- **Entry points**: `LoggingService`, `LogEvent`, `LogContext`, `LogLevel`, `LogSink`
- **Dependencies**: OSLog
- **Data flow**: Callers emit log events; service fans out to sinks

## Responsibilities

- **Core responsibilities**:
  - Centralize logging configuration and emission
  - Support multiple sinks (OSLog, Console) with levels and metadata
- **Non-goals**:
  - User analytics or PII collection

## Persistence Logging

- **Initialization**: emit store path and success/failure for `SwiftDataContainer` init; include `phase` and `path` metadata
- **Fallback**: when falling back to in‑memory, emit warning/error with cause
- **Operations**: save/load with counts and `latencyMs`; include `gameId` where appropriate via `LogContext.current(gameId:)`
- **Reset**: user‑initiated reset emits info upon success and error upon failure with reason; prompt display emits a warn level

## Structure & Key Types

- **Primary types**: `LoggingService`, `OSLogSink`, `ConsoleSink`, `LogEvent`, `LogContext`, `LogLevel`
- **File locations**: `PickleballGameTrackerCorePackage/Sources/Core/Services/Logging/*`
- **Initialization**: Configure sinks at app startup; `LoggingService.shared.configure(...)`
 - **Health checks**: On app launch, log results of `SwiftDataContainer.validateAndRecoverStore()` and container stats (`getContainerStatistics`) as info/warn

## Platform Sections (use as needed)

- **iOS/watchOS**: Configure sinks early in app lifecycle

## Data & Persistence

- **Models**: N/A
- **Container**: N/A
- **Storage**: N/A

## State & Concurrency

- **UI isolation**: N/A
- **Observable state**: N/A
- **Actors/Sendable**: Log data structures are `Sendable`

## Navigation & UI

- **Patterns**: Emit logs on navigation and actions for debugging
- **Design System**: N/A

## Systems Integration

- **Logging**: This document is the logging system
- **Sync**: Logs connection/operation outcomes
- **Haptics**: Optional logs for feedback triggers

## Error Handling

- **Typed errors**: N/A (errors are logged; apps surface user messages separately)
- **User surfaces**: N/A

## Testing & Performance

- **Tests**: Verify logs emitted for key operations
- **Performance**: Avoid heavy string work on hot paths; level gating

## Open Questions & Future Work

- **Gaps**: Runtime sink toggles and remote log routing
- **Planned extensions**: Additional sinks (file, network) if needed

## References

- **Code**: `Core/Data/Persistence/SwiftDataContainer.swift`, `Core/Data/Persistence/SwiftDataStorage*.swift`
- **Related docs**: `systems/data/persistence.md`

## Validation checklist (must meet for acceptance)

- Persistence init/fallback/reset events are logged with relevant metadata
- Save/load operations include counts and latency
- No sensitive values in logs; redaction applied where needed
