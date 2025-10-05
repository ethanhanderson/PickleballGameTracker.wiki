# Storage Layer (Protocols, Repository, Stores)

- Document name: Storage
- Category: system
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-10-03
- Status: active
- Version: v1.1

## Summary

- Purpose: Define the typed storage surface built on SwiftData, including view data access patterns, the protocol, repository primitive, and feature-oriented stores.
- Scope: v1 storage only; future statistics/cloud endpoints out of scope.

## Data Access Patterns

The storage layer provides two access patterns based on the operation type:

**Design Decision**: Views use `@Query` for data access rather than manager properties because:

1. **Reactive by Default**: SwiftUI automatically updates views when SwiftData changes
2. **Single Source of Truth**: Eliminates duplicate state between managers and SwiftData
3. **Performance**: No memory overhead from cached arrays; query results are optimized
4. **Native Pattern**: Leverages SwiftUI's built-in SwiftData integration
5. **Type Safety**: Compile-time validation of predicates and sort descriptors

### Pattern 1: Read Operations (Views)

Views access data directly via `@Query` property wrapper:

```swift
struct RosterView: View {
    @Environment(PlayerTeamManager.self) private var manager

    // Direct SwiftData queries
    // Note: Guests are excluded from roster views
    @Query(filter: #Predicate<PlayerProfile> { !$0.isArchived && !$0.isGuest })
    private var players: [PlayerProfile]

    @Query(filter: #Predicate<TeamProfile> { !$0.isArchived })
    private var teams: [TeamProfile]

    var body: some View {
        List {
            ForEach(players) { player in
                // Use player data
            }
        }
    }
}
```

**Key Points**:

- No loading or refresh needed—SwiftUI handles reactivity
- Filtering via `#Predicate` for type-safe queries
- Manager is available for operations (create/update/delete)
- Data updates automatically propagate to UI

### Pattern 2: Write Operations (Managers)

Managers orchestrate write operations via stores:

```swift
@MainActor
@Observable
public final class PlayerTeamManager {
    private let storage: SwiftDataStorageProtocol

    public func createPlayer(name: String, /* ... */) async throws -> PlayerProfile {
        // Validate business rules
        try await checkForDuplicates(name: name)

        // Create and persist
        let player = PlayerProfile(/* ... */)
        try await storage.create(player)

        // Return created entity
        return player
    }
}
```

**Key Points**:

- Managers validate business rules
- Persistence happens via storage/stores
- No array management or caching
- SwiftData notifies views of changes automatically

## Components

- **SwiftDataStorageProtocol**: typed async CRUD/query APIs; maintenance utilities.
- **SwiftDataRepository<T: PersistentModel>**: reusable CRUD primitive.
- **SwiftDataStorage**: concrete implementation using `ModelContext`, `FetchDescriptor`, predicates, sorts, limits.
- **Stores**:
  - **GameStore**: summaries listing, hydrate full `Game` by id, write `GameSummary` on completion.
  - **RosterStore**: players/teams/presets lifecycle (create/update/archive/delete/search). Player queries exclude `isGuest = true` by default for roster management.

## Error Handling & Logging

- Errors surfaced as `CoreError` with `LocalizedError` for user surfaces.
- All operations logged via `LoggingService` with structured metadata (counts, latency, categories).

## Concurrency & Access

- UI code never receives raw contexts; only typed store/managers APIs.
- Public entry points are `@MainActor`; background work is isolated.
- Views use `@Query` with SwiftData's automatic concurrency management.

## Version Differences

| Version | Changes                                                           |
| ------- | ----------------------------------------------------------------- |
| v1.0    | Storage protocol and stores with manager-based data access        |
| v1.1    | Added @Query patterns for views; documented read/write separation |

### v1.0

- Storage protocol and repository primitives established
- Stores provided CRUD operations
- Views accessed data through manager properties
- Managers held cached arrays synced from SwiftData

### v1.1 (2025-10-03)

- **View Data Access Pattern**: Documented `@Query` as the standard pattern for views
  - Direct SwiftData queries replace manager-held arrays
  - Automatic reactivity eliminates manual refresh
  - Type-safe predicates for filtering and sorting
- **Read/Write Separation**: Clear distinction between access patterns
  - Views use `@Query` for all read operations
  - Managers coordinate write operations via stores
  - No array caching in managers (see [[systems/runtime/state-management]])
- **Usage Examples**: Added code examples for both patterns
  - RosterView example with filtered queries
  - Manager example with business logic and persistence

**Design Decision**: Documented `@Query` pattern as standard rather than manager properties because:

1. **Native Integration**: SwiftUI and SwiftData are designed to work together via `@Query`
2. **Automatic Updates**: Eliminates manual refresh/sync logic
3. **Performance**: Query results are optimized by SwiftData
4. **Simplicity**: Views declare what data they need, framework handles how
5. **Consistency**: All views across the app use the same data access pattern

## References

- Related: [[systems/data/persistence]], [[architecture/shared-core]], [[systems/observability/logging]], [[systems/runtime/state-management]]
- Code: `Core/Data/Storage/**`, `Core/Data/Stores/**`

## Validation checklist

- Protocol surface matches shipped v1 scope
- Typed errors and logs emitted for operations
- History lists backed by summaries; drill-in hydrates full `Game`
- Views use `@Query` for all data access; no manager arrays
- Managers orchestrate operations via stores; no data caching
