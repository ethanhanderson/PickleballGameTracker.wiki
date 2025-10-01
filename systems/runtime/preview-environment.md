# Preview Environment (Core)

- Document name: Preview Environment (Core)
- Category: system
- Area: runtime
- Audience & Owners: Core maintainers; iOS/watchOS engineers
- Last updated: 2025-09-30
- Status: active
- Version: v1.2

## Summary

- Purpose: Define how Core's preview scaffolding seeds in-memory data so SwiftUI previews render realistic live games with participant names and consistent state.
- Scope: `PreviewEnvironment`, `PreviewDataSeeder`, `PreviewGameData`, `CompletedGameFactory`, `ActiveGameFactory`, and UI-facing helpers on `Game`.

## Responsibilities

- Provide deterministic containers per scenario (app, live game, catalog, history, roster, empty).
- Seed roster (players/teams) and variations before creating live games.
- Ensure live game previews include participant names:
  - Singles: variation name "<Player A> vs <Player B>"
  - Doubles: variation name "<Team A> vs <Team B>"
- If a scenario requires an active game and none exists, create one with participants.
- Offer simple UI helpers so features can read team labels and colors without coupling to persistence.
- Provide flexible game generation via `CompletedGameFactory` for creating realistic completed games with random or specified properties.

## Boundaries (Non-goals)

- Do not add hard relationships from `Game` to roster models solely for previews.
- Do not introduce project-specific business logic beyond preview seeding.
- Do not require network or disk I/O; all preview containers are in-memory.

## Data Flow

- Scenario → `PreviewEnvironment.make(configuration:)` → ModelContainer
- Seeding order per scenario:
  1. Seed roster (players/teams) when relevant
  2. Seed common variations
  3. Seed history lists when scenario demands using `CompletedGameFactory`
  4. Complete games via `GameStore` to create `GameSummary` records
  5. Ensure an active game exists when `withActiveGame == true`
- History seeding flow:
  - Generate games via `CompletedGameFactory.realisticHistory()`
  - Insert each game into context
  - Complete via `GameStore.complete()` with preserved completion date
  - This creates `GameSummary` records queried by `GameHistoryView`
- Live game seeding:
  - Choose singles/doubles based on available roster
  - Create a `GameVariation` with a name that encodes participants
  - Create `Game` with that variation; set initial state/scores

## Acceptance Criteria

- Features that read `game.teamsWithLabels` show participant names in previews.
- `PreviewEnvironment` creates an active game with participants when needed.
- Seeding is deterministic enough for stable previews but can randomize choice among available players/teams.
- No concurrency warnings; all preview updates occur on `@MainActor`.

## Version Differences

| Version | Changes                                                                         |
| ------- | ------------------------------------------------------------------------------- |
| v0.3    | Initial seeding for variations and basic games                                  |
| v0.6    | Added roster seeding and multiple scenarios                                     |
| v1.0    | Participant-aware variation naming; auto-create active games with participants  |
| v1.1    | CompletedGameFactory with GeneratedGame pattern for proper GameSummary creation |
| v1.2    | ActiveGameFactory for flexible active game generation with builder pattern      |

### v0.3

- Seeded basic variations and example games without participant names.

### v0.6

- Introduced `PreviewEnvironment` scenarios, roster seeding, and history seeding.

### v1.0

- Live games seeded with participant-aware `GameVariation.name`.
- `PreviewEnvironment` ensures an active game with participants exists when scenarios require it.
- `Game.teamsWithLabels` derives labels from variation name when available.

### v1.1 (2025-09-29)

- Introduced `CompletedGameFactory` for flexible, builder-pattern game generation
- Created `GeneratedGame` struct to pair games with their completion dates
- Refactored all preview seeding to properly complete games via `GameStore`
- Ensures `GameSummary` records are created for history view functionality
- History preview now generates 18 random games distributed over 30 days
- Removed static game collections in favor of factory-generated data

### v1.2 (2025-09-30)

- Introduced `ActiveGameFactory` for flexible active/in-progress game generation
- Replaced static game properties in `PreviewData` with factory-based computed properties
- Updated `PreviewDataSeeder` to use `ActiveGameFactory` in `liveGameContainer()` and `appContainer()`
- Provides realistic correlations between scores, rallies, and game state
- Includes convenience presets: `earlyGame()`, `midGame()`, `closeGame()`, `matchPoint()`, `pausedGame()`, `servingState()`
- Follows same builder pattern as `CompletedGameFactory` for consistency

## Game Generation

### CompletedGameFactory

`CompletedGameFactory` provides a flexible builder pattern for generating completed game instances with proper `GameSummary` integration:

#### Core Concept

Games are generated in a pre-completed state (scores, duration, timestamps set) but with `isCompleted = false`. This allows `GameStore.complete()` to properly finalize the game and create the associated `GameSummary` record, which is required for `GameHistoryView` and other history-based features.

#### API Overview

- **Fluent API**: Chain methods to configure game properties (type, scores, timestamps, duration, rallies)
- **Random defaults**: Any unspecified property is generated with realistic random data
- **GeneratedGame**: Returns both the game and its intended completion date
- **Batch generation**: Create multiple games with consistent patterns
- **Convenience presets**: Common scenarios like `recentCompetitiveWin()`, `dominantVictory()`, `trainingSession()`, `tournamentMatch()`
- **Collections**: Generate realistic history with `realisticHistory()`, `balancedWinLoss()`, `improvementProgression()`

#### Proper Seeding Pattern

The factory returns `GeneratedGame` instances that must be properly completed via `GameStore`:

```swift
let store = GameStore(context: context)
let generatedGames = CompletedGameFactory.realisticHistory(count: 18, withinDays: 30)

for generated in generatedGames {
    context.insert(generated.game)
    try? store.complete(generated.game, at: generated.completionDate)
}
```

This ensures:

1. Games are inserted into the context
2. `GameSummary` records are created by the store
3. Completion dates are preserved correctly
4. History queries work properly

#### Usage Examples

```swift
// Single game with date
let generated = CompletedGameFactory()
    .gameType(.tournament)
    .scores(winner: 15, loser: 13)
    .timestamp(hoursAgo: 2)
    .generateWithDate()

context.insert(generated.game)
try? store.complete(generated.game, at: generated.completionDate)

// Batch generation for history
let generated = CompletedGameFactory.realisticHistory(count: 20, withinDays: 30)
// Returns [GeneratedGame] - each with game + completionDate

// Backwards compatible single game (without proper GameSummary creation)
let game = CompletedGameFactory().generate()
```

#### Available Presets

All presets return `[GeneratedGame]` for proper seeding:

- `realisticHistory(count:withinDays:)` - Realistic game type distribution (60% rec, 20% training, 15% tournament, 5% social)
- `balancedWinLoss(count:)` - Equal wins and losses for statistics testing
- `improvementProgression(count:)` - Shows player improvement over time

See inline documentation in `CompletedGameFactory.swift` for complete API details.

### ActiveGameFactory

`ActiveGameFactory` provides a flexible builder pattern for generating in-progress/active game instances with realistic state correlations:

#### Core Concept

Games are generated in an active state (playing, paused, or serving) with realistic correlations between scores, rallies, and elapsed time. This replaces static game properties in `PreviewData` with dynamic, flexible generation.

#### API Overview

- **Fluent API**: Chain methods to configure game properties (type, scores, state, server, rallies)
- **Random defaults**: Any unspecified property is generated with realistic random data
- **Batch generation**: Create multiple games with consistent patterns
- **Convenience presets**: Common scenarios like `earlyGame()`, `midGame()`, `closeGame()`, `matchPoint()`, `pausedGame()`, `servingState()`

#### Usage Examples

```swift
// Specific game state
let game = ActiveGameFactory()
    .scores(7, 5)
    .state(.playing)
    .server(team: 1)
    .generate()

// Convenience presets
let early = ActiveGameFactory.earlyGame()
let mid = ActiveGameFactory.midGame()
let close = ActiveGameFactory.closeGame()
let matchPoint = ActiveGameFactory.matchPoint()

// With variation
let game = ActiveGameFactory(context: context)
    .variation(variation)
    .midGame()
    .state(.playing)
    .generate()

// Batch generation
let games = ActiveGameFactory.batch(count: 5) { factory in
    factory.gameType(.tournament).midGame()
}
```

#### Available Presets

All presets return active `Game` instances ready for use:

- `earlyGame()` - Scores 0-3, low rallies
- `midGame()` - Scores 4-7, moderate rallies
- `closeGame()` - Scores 8-10, high rallies
- `matchPoint()` - Leader at 10, opponent at 8-9
- `pausedGame()` - Random scores, paused state
- `servingState()` - Random scores, serving state

#### PreviewData Integration

`PreviewData` now uses `ActiveGameFactory` for all static game properties:

```swift
public static var earlyGame: Game {
    ActiveGameFactory.earlyGame()
}

public static var midGame: Game {
    ActiveGameFactory.midGame()
}
```

This ensures preview data remains fresh and realistic on each preview invocation.

See inline documentation in `ActiveGameFactory.swift` for complete API details.

### GameEventFactory

`GameEventFactory` provides builder-pattern and static methods for generating realistic game event sequences. It creates coherent rally narratives with proper timing and event flow.

#### Core Concept

Events are generated with realistic timing (5-45s spacing) and follow proper pickleball rally structure:

1. Service initiation
2. Optional exchanges (hits, errors)
3. Rally conclusion (point scored)
4. Administrative events at milestones (side changes at 6 points)

#### API Overview

- **Fluent API**: Chain methods to configure individual events
- **Rally generation**: Create single rally sequences with proper flow
- **Game narrative**: Generate complete game stories with all events
- **Batch generation**: Create sequences with configurable spacing
- **Integration**: Works seamlessly with `PreviewGameData`

#### Usage Examples

```swift
// Individual event with fluent API
let event = GameEventFactory(forGame: game)
    .eventType(.playerScored)
    .timestamp(45.0)
    .teamAffected(1)
    .description("Point scored")
    .generate()

// Single rally sequence
let rallyEvents = GameEventFactory.createRally(
    startTime: 0,
    duration: 30,
    winner: 1
)

// Complete game narrative
let events = GameEventFactory.createRealisticGameNarrative(
    for: game,
    targetDuration: 1200
)
game.events = events

// Convenience methods in PreviewGameData
let gameWithEvents = PreviewGameData.gameWithRealisticEvents
let completedGame = PreviewGameData.gameWithFullNarrative

// Attach to any game
PreviewGameData.attachRealisticEvents(to: game)
PreviewGameData.attachRealisticEvents(to: game, eventCount: 20)
```

#### Preview Integration

`GameEventFactory` is integrated into `PreviewGameData` with several convenience methods:

- `attachRealisticEvents(to:eventCount:)` - Attach realistic events to any game
- `gameWithRealisticEvents` - Mid-game with realistic events
- `gameWithFullNarrative` - Completed game with full event history
- `createGameWithRealisticEvents(rallyCount:)` - Create active game with events
- `createContainerWithRealisticEventsGame(rallyCount:)` - Container with game + events

The old `attachRandomEvents` method is now deprecated in favor of the more realistic event generation.

See inline documentation in `GameEventFactory.swift` for complete API details.

## References

- Code: `Core/Support/Preview/PreviewEnvironment.swift`, `Core/Support/Preview/PreviewDataSeeder.swift`, `Core/Support/Preview/PreviewData.swift`, `Core/Support/Preview/CompletedGameFactory.swift`, `Core/Support/Preview/ActiveGameFactory.swift`, `Core/Support/Preview/GameEventFactory.swift`
- Related: `systems/ux/previews.md`, `systems/runtime/live-game-manager.md`, `systems/runtime/preview-data-factories.md`, `models/model-Game.md`
- Factory Specs: See [[preview-data-factories]] for PlayerProfileFactory, TeamProfileFactory, and more planned factories
