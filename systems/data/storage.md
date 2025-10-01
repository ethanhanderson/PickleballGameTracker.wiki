# Storage Layer (Protocols, Repository, Stores)

- Document name: Storage
- Category: system
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Summary

- Purpose: Define the typed storage surface built on SwiftData, including the protocol, repository primitive, and feature-oriented stores.
- Scope: v1 storage only; future statistics/cloud endpoints out of scope.

## Components

- SwiftDataStorageProtocol: typed async CRUD/query APIs; maintenance utilities.
- SwiftDataRepository<T: PersistentModel>: reusable CRUD primitive.
- SwiftDataStorage: concrete implementation using `ModelContext`, `FetchDescriptor`, predicates, sorts, limits.
- Stores:
  - GameStore: summaries listing, hydrate full `Game` by id, write `GameSummary` on completion.
  - RosterStore: players/teams/presets lifecycle (create/update/archive/delete/search).

## Error Handling & Logging

- Errors surfaced as `CoreError` with `LocalizedError` for user surfaces.
- All operations logged via `LoggingService` with structured metadata (counts, latency, categories).

## Concurrency & Access

- UI code never receives raw contexts; only typed store/managers APIs.
- Public entry points are `@MainActor`; background work is isolated.

## References

- Related: [[systems/data/persistence]], [[architecture/shared-core]], [[systems/observability/logging]]
- Code: `Core/Data/Storage/**`, `Core/Data/Stores/**`

## Validation checklist

- Protocol surface matches shipped v1 scope
- Typed errors and logs emitted for operations
- History lists backed by summaries; drill-in hydrates full `Game`
