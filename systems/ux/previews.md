# SwiftUI Preview Data System — Centralized and Cross‑Platform

- **Document name**: SwiftUI Preview Data System
- **Category**: systems
- **Area**: cross-cutting (iOS, watchOS, SharedGameCore)

## Summary

- **Purpose**: Define a single, centralized preview data system that all app targets use consistently, enabling fast, realistic, and deterministic SwiftUI previews across iOS and watchOS.
- **Scope**: How preview data is authored in core, how app targets consume it, and how SwiftData containers are set up for previews.
- **Outcome**: Previews render reliably using the same data scenarios; duplication and drift are eliminated.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-09-17
- **Status**: draft
- **Version**: v0.3 baseline

## Architecture Context

- **Layer**: presentation (apps) + shared domain (core)
- **Entry points**: `PreviewDataSeeder` and preview scenarios in core (uses `SwiftDataContainer.createPreviewContainer` under the hood)
- **Dependencies**: SwiftUI, SwiftData
- **Data flow**: Preview → creates in‑memory `ModelContainer` via `PreviewDataSeeder` → injects into the previewed view

## Responsibilities

- **Core responsibilities**:
  - Provide reusable, realistic preview scenarios for games and collections
  - Provide factory functions to create an in‑memory `ModelContainer` preloaded with scenarios
  - Keep preview data synchronized with current SwiftData models
- **Non-goals**:
  - App navigation and production storage
  - Any mutation side effects beyond in‑memory previews

## Structure & Key Types

- **Primary types**:
  - `PickleballGameTrackerCorePackage/Sources/Core/Support/Preview/PreviewDataSeeder.swift`
  - `PickleballGameTrackerCorePackage/Sources/Core/Support/Preview/PreviewData.swift`
  - `PickleballGameTrackerCorePackage/Sources/Core/Data/Persistence/SwiftDataContainer.swift` (preview container factory)
- **Initialization**:
  - Use `SwiftDataContainer.createPreviewContainer` with `ModelConfiguration(isStoredInMemoryOnly: true)` and preload models using the container’s `mainContext`

## Platform Sections (use as needed)

- **SharedGameCore**:
  - Owns scenario definitions and container factories
  - Compiles against current `@Model` types and valid attributes/relationships
- **iOS/watchOS**:
  - Previews consume `PreviewDataSeeder` containers; inject via `.modelContainer(...)`
  - Views access `@Environment(\.modelContext)` and `@Query` as needed

## Data & Persistence

- **Models**: Use the same SwiftData `@Model` types as production (e.g., `Game`, `GameVariation`, `GameSummary`, roster models)
- **Container**: In‑memory containers for previews only

## Usage in App Targets

- Prefer seeder containers directly in view previews. Keep previews thin: inject only what the view requires.

```swift
#Preview("With Games — iOS") {
  GameHistoryView()
    .modelContainer(PreviewDataSeeder.container())
}

#Preview("Empty State — History") {
  GameHistoryView()
    .modelContainer(PreviewDataSeeder.emptyContainer())
}
```

## Per‑model preview wiring

- **GameVariation** (required: `name`, `gameType`)
  - Optional: `teamSize` (defaults from `gameType.defaultTeamSize`), rules (`winningScore`, `winByTwo`, `kitchenRule`, `doubleBounceRule`), rotation/switching/scoring, format (`timeLimit`, `maxRallies`).
  - Inject into a container and insert before creating dependent `Game`s.

```swift
let rec = GameVariation(name: "Recreational Doubles", gameType: .recreational, teamSize: 2)
context.insert(rec)
```

- **Game** (required: `gameType` or use `init(gameVariation:)`)
  - Optional state: `score1`, `score2`, `currentServer`, `serverNumber`, `serverPosition`, `sideOfCourt`, `gameState`, `isFirstServiceSequence`.
  - Rules default from variation when provided; otherwise from `GameType` defaults.
  - Relationships: `team1`, `team2` (optional `TeamProfile`), `team1Players`, `team2Players` (optional `[PlayerProfile]`).

```swift
let game = Game(gameVariation: rec)
game.score1 = 10
game.score2 = 9
context.insert(game)
```

- **PlayerProfile** (required: `name`)
  - Optional visuals: `avatarImageData`, `iconSymbolName`, `iconTintColor`.
  - Optional attributes: `skillLevel`, `preferredHand`. Archive via `archive()`/`restore()`.

```swift
let p1 = PlayerProfile(name: "Alex", skillLevel: .intermediate)
let p2 = PlayerProfile(name: "Jordan", skillLevel: .advanced)
context.insert(p1); context.insert(p2)
```

- **TeamProfile** (required: `name`)
  - Relationship: `players: [PlayerProfile]`.
  - Optional: visuals, `suggestedGameType`.

```swift
let t1 = TeamProfile(name: "Alex & Jordan", players: [p1, p2])
context.insert(t1)
```

- **GameTypePreset** (required: `name`, `gameType`)
  - Relationships: `team1`, `team2` (optional `TeamProfile`).

```swift
let preset = GameTypePreset(name: "Casual Doubles", gameType: .recreational, team1: t1)
context.insert(preset)
```

- **GameSummary** (projection table; usually written on completion)
  - For history previews that use `@Query` on `GameSummary`, either:
    - Use a store to complete a `Game` so it writes a `GameSummary`, or
    - Manually insert matching `GameSummary` rows for seeded completed games.

```swift
// Option A: via store (preferred for previews targeting history)
let store = GameStore(context: context)
let g = Game(gameVariation: rec)
context.insert(g)
try? store.complete(g)

// Option B: manual insert (ensure values match the corresponding game)
let summary = GameSummary(
  gameId: game.id,
  gameTypeId: game.gameType.rawValue,
  completedDate: Date(),
  winningTeam: game.score1 >= game.score2 ? 1 : 2,
  pointDifferential: abs(game.score1 - game.score2),
  duration: game.duration ?? 600,
  totalRallies: game.totalRallies
)
context.insert(summary)
```

## Building a preview container programmatically

- Include all needed models in the schema (history/roster screens typically need all six):

```swift
let schema = Schema([
  Game.self, GameVariation.self, GameSummary.self,
  PlayerProfile.self, TeamProfile.self, GameTypePreset.self,
])
let config = ModelConfiguration(schema: schema, isStoredInMemoryOnly: true)
let container = try ModelContainer(for: schema, configurations: [config])
let context = container.mainContext
// Insert models, then:
try context.save()
```

## State & Concurrency

- **UI isolation**: Previews run UI on `@MainActor`
- **Actors/Sendable**: Preview factory APIs are `@MainActor` safe; shared types conform to `Sendable`

## Guardrails

- Stable ids in preview data; avoid ephemeral `UUID()` for section/group keys
- Single scroll owner in previews; avoid nested lazy stacks
- `.navigationDestination` attached at the `NavigationStack` level

## References

- **Code**: `Core/Support/Preview/*`, `Core/Data/Persistence/SwiftDataContainer.swift`, `Core/Data/Persistence/GameStore.swift`
- **Related docs**: `systems/data/persistence.md`, `features/history.md`
