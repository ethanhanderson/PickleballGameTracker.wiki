# Data Modeling & SwiftData Usage

- Document name: Data Modeling & SwiftData Usage
- Category: systems
- Area: SharedGameCore, iOS, watchOS
- Version: v0.3 baseline
- Status: draft

## Summary

- Purpose: Define how app data is modeled and persisted using SwiftData across iOS/watchOS.
- Scope: Modeling principles, registered models, relationships, and how to use SwiftData via our services and views.
- Outcome: Consistent, safe data modeling; clear guidance for CRUD, queries, and migrations.

## Audience & Owners

- Audience: engineers, testers
- Owners: iOS/watchOS engineering

## Architecture Context

- Layer: data
- Entry points: `SwiftDataContainer`, repositories/stores, `SwiftDataStorage`
- Dependencies: SwiftData, LoggingService
- Data flow: Apps → Stores/Storage → SwiftData `ModelContainer.mainContext` → Store

## Structure & Key Types

- Primary types:
  - Models (SwiftData `@Model`): `Game`, `GameSummary`, `GameVariation`, `GameTypePreset`, `PlayerProfile`, `TeamProfile`
  - Value/enum types (not persisted): `GameType`, `ServerPosition`, `SideOfCourt`, `GameState`, `ScoringType`, `ServingRotation`, `SideSwitchingRule`
  - DTOs (not persisted): backup/restore DTOs, seeding helpers
- File locations: `PickleballGameTrackerCorePackage/Sources/Core/Domain/Models/*`
- Container: Single `ModelContainer` via `SwiftDataContainer.shared`

## Model Catalog (v0.5)

- SwiftData models:
  - [[model-Game]]
  - [[model-GameSummary]]
  - [[model-GameVariation]]
  - [[model-GameTypePreset]]
  - [[model-PlayerProfile]]
  - [[model-TeamProfile]]
  - Game events (inline section below)
- Value and DTO types:
  - [[model-ValueAndDTOs]]

### Color persistence (guidance)

- UI types like `SwiftUI.Color` are not persisted. Persist a Codable, UI-agnostic representation.
- Use `StoredRGBAColor` (sRGB `red/green/blue/alpha` in `0...1`) for user-chosen accents in models like `PlayerProfile` and `TeamProfile`.
- Views compute `Color` at render time and otherwise prefer system roles/DesignSystem tokens.

## Modeling Principles (v0.5)

- Single `ModelContainer` across the app; separate iOS/watchOS stores; no App Group in v0.3
- Use relationships for composition:
  - `Game` → optional `GameVariation`
  - `Game` → `events: [GameEvent]` (logged in‑game events like faults, pauses)
  - `GameTypePreset` → `team1: TeamProfile?`, `team2: TeamProfile?`
  - `TeamProfile` → `[PlayerProfile]`
- Projection table: `GameSummary` holds KPIs for completed games to power history and stats
- Identity: `UUID` unique attributes via `@Attribute(.unique)`
- Indices: Add indices to hot fields as needed (e.g., dates, flags) in future passes; reset policy acceptable in v0.3

## Access Patterns

- Repositories/stores wrap `ModelContext` for CRUD and specialized queries (see `GameStore`, `RosterStore`, and `SwiftDataGameManager`)
- Views may use `@Query` for simple lists (`GameSummary` in history); otherwise go through stores/storage

## Using SwiftData

- Container access: `SwiftDataContainer.shared.modelContainer` (apps apply `.modelContainer(...)` at root)
- Fetching: Use `FetchDescriptor<T>` with predicates/sorts/limits
- Summaries: On completion, write a `GameSummary` row; history lists query summaries and hydrate `Game` on selection
- Events: `Game.logEvent(_:at:...)` appends `GameEvent` rows to the `Game.events` relationship for auditing

## Versioning & Migrations

- v0.5: Adds `GameEvent` model and relationships; still no versioned schema; clean‑slate reset policy
- v0.7+: Introduce migrations once user data exists and schema stabilizes

## Testing Touchpoints

- Persist/Fetch/Complete flows for `Game` and `GameSummary`
- Relationship integrity and purge/integrity tools

## Validation checklist

- All six entities persisted via `@Model` with relationships as documented
- Central `ModelContainer` injected; `@Query` used only for simple lists
- Strict Swift 6 concurrency; value/enum types `Sendable`
- Previews compile with seeded in‑memory containers
