# Preview Environment (Core)

- Document name: Preview Environment (Core)
- Category: system
- Area: runtime
- Audience & Owners: Core maintainers; iOS/watchOS engineers
- Last updated: 2025-10-03
- Status: active
- Version: v1.5

## Summary

- Purpose: Define how Core's preview scaffolding seeds in-memory data so SwiftUI previews render realistic live games with participant names and consistent state.
- Scope: `PreviewContainers` (primary API), `PreviewEnvironment` (deprecated), `PreviewDataSeeder`, `PreviewScenarioBuilder`, `CompletedGameFactory`, `ActiveGameFactory`, and UI-facing helpers on `Game`.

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
  - This creates `GameSummary` records queried by `HistoryView`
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

| Version | Changes                                                                          |
| ------- | -------------------------------------------------------------------------------- |
| v0.3    | Initial seeding for variations and basic games                                   |
| v0.6    | Added roster seeding and multiple scenarios                                      |
| v1.0    | Participant-aware variation naming; auto-create active games with participants   |
| v1.1    | CompletedGameFactory with GeneratedGame pattern for proper GameSummary creation  |
| v1.2    | ActiveGameFactory for flexible active game generation with builder pattern       |
| v1.3    | Declarative architecture with centralized configuration and scenario properties  |
| v1.4    | Factory consolidation, PreviewScenarioBuilder, advanced composition methods      |
| v1.5    | PreviewContainers primary API, PreviewEnvironment deprecated, simplified pattern |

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

### v1.3 (2025-10-01)

- Refactored preview environment architecture to use declarative patterns
- Centralized data quantities in `PreviewDataSeeder.DataQuantities` with three presets (`.minimal`, `.standard`, `.extensive`)
- Added scenario-provided properties: `containerProvider`, `needsRosterManager`, `configurationCharacteristics`
- Introduced `Scenario.makeContext()` for direct context creation without helper functions
- Configuration presets now computed from scenario characteristics (single source of truth)
- Eliminated manual switch statements for container creation and feature configuration
- Convenience helpers simplified to delegate to scenario methods

### v1.4 (2025-10-01)

- **Factory Consolidation**: Moved all factories to `Core/Domain/Factories/` structure
  - Game factories: `Domain/Factories/Game/` (CompletedGameFactory, ActiveGameFactory, GameEventFactory)
  - Roster factories: `Domain/Factories/Roster/` (PlayerProfileFactory, TeamProfileFactory)
  - Configuration factories: `Domain/Factories/Configuration/` (GameVariationFactory)
- **PreviewScenarioBuilder**: Introduced fluent, composable API for unified seeding
  - Preset scenarios: `.minimal()`, `.standard()`, `.extensive()`, `.roster()`, `.history()`, `.liveGame()`
  - Declarative configuration: `withRoster()`, `withVariations()`, `withHistory()`, `withActiveGame()`
  - Single source of truth for seeding logic replacing scattered implementations
- **Advanced Composition**: Added temporal and relational data generation methods
  - `matchupHistory()`: Generate head-to-head game series with controlled win ratios
  - `playerJourney()`: Create improvement/decline trends over time
  - `streak()`: Generate winning or losing streaks for statistical testing
  - `alternatingPattern()`: Create alternating win/loss patterns
  - `realisticSchedule()`: Games distributed by time-of-day and day-of-week patterns
- **PreviewData Modernization**: Replaced static instances with factory delegation
  - Deprecated `createActiveGame()` in favor of direct `ActiveGameFactory` usage
  - All game properties now use dynamic factory generation
  - Consistent patterns across all preview code

### v1.5 (2025-10-03)

- **PreviewContainers Primary API**: Introduced new `PreviewContainers` enum as the recommended preview setup pattern
  - Static methods for common scenarios: `.empty()`, `.minimal()`, `.standard()`, `.roster()`, `.history()`, `.liveGame()`
  - Manager creation via `.managers(for:)` and `.rosterManager(for:)` returning properly configured instances
  - Complete setup methods: `.liveGameSetup()`, `.standardSetup()`, `.emptySetup()` return `LiveGameSetup` struct with container and all managers pre-configured
  - Eliminates complex `PreviewEnvironment.make()` configuration in favor of simple, direct API
  - All containers use `PreviewScenarioBuilder` internally for consistent factory-based seeding
- **PreviewEnvironment Deprecated**: Original `PreviewEnvironment.make()` pattern deprecated
  - Added `container(for:)` and `createManagers(for:)` bridge methods for backward compatibility
  - Existing preview code continues working during gradual migration
  - Clear deprecation messages guide developers to `PreviewContainers`
- **LiveGameSetup Helper**: New struct encapsulating complete preview environment
  - Returns container, gameManager, liveGameManager, and rosterManager in single call
  - `.liveGameSetup()` automatically activates game in LiveGameStateManager
  - Eliminates need for wrapper views and manual game activation logic
  - Reduces app-level preview code from ~40 lines to ~5 lines
- **Manager Architecture Simplification**: Removed array storage from runtime managers
  - `SwiftDataGameManager` no longer holds `gameHistory` array (~150 lines removed)
  - `PlayerTeamManager` no longer holds `players`, `teams`, `presets` arrays (~80 lines removed)
  - Managers are now pure business logic services, not state containers
  - Views use `@Query` for data access (see [[systems/data/storage]] for patterns)
- **Preview Migration**: Updated 39+ preview files across iOS and watchOS feature packages
  - All previews use new `PreviewContainers` pattern
  - Consistent preview setup: container creation → manager retrieval → environment injection
  - Live game previews properly initialize `LiveGameStateManager` with active games
- **Build Optimization**: Removed ~450 lines of redundant code
  - Eliminated array management, loading, and refresh logic
  - Single source of truth: SwiftData persistence layer
  - Improved performance by avoiding duplicate state

**Design Decision**: Deprecated old methods rather than removing them to maintain backward compatibility because:

1. **Zero breaking changes**: Existing preview code continues to work without modification
2. **Gradual migration**: Teams can migrate at their own pace with clear deprecation warnings
3. **Clear guidance**: Deprecation messages direct developers to preferred patterns
4. **Risk mitigation**: Avoids disrupting active development while improving architecture

## Architecture

### PreviewContainers Pattern (v1.5 - Recommended)

The `PreviewContainers` enum provides the recommended API for setting up SwiftUI previews with seeded data. It offers a simple, direct interface that eliminates complex configuration in favor of static methods for common scenarios.

**Design Decision**: Created PreviewContainers as the primary preview API rather than continuing with PreviewEnvironment.make() because:

1. **Simplicity**: Single-line container creation eliminates boilerplate configuration code
2. **Discoverability**: Static methods with clear names (`.standard()`, `.liveGame()`) make intent explicit
3. **Type Safety**: Returns concrete `ModelContainer` and manager types rather than complex environment structs
4. **Modern SwiftUI**: Aligns with SwiftUI's `#Preview` macro patterns and direct environment injection
5. **Consistency**: All previews across the codebase use the same setup pattern

#### Basic Usage

```swift
#Preview("Standard Preview") {
    let container = PreviewContainers.standard()
    let (gameManager, liveGameManager) = PreviewContainers.managers(for: container)
    let rosterManager = PreviewContainers.rosterManager(for: container)

    MyView()
        .modelContainer(container)
        .environment(gameManager)
        .environment(liveGameManager)
        .environment(rosterManager)
}
```

#### Available Scenarios

PreviewContainers provides six preset scenarios matching common use cases:

- **`.empty()`** - Empty container for testing blank states
- **`.minimal()`** - Fast-loading preview (4 players, 5 games, 7 days)
- **`.standard()`** - General-purpose preview (12 players, 18 games, 30 days, active game)
- **`.roster()`** - Roster management (12 players, teams, 5 variations)
- **`.history()`** - History views (12 players, 30 games, 30 days)
- **`.liveGame()`** - Live game features (8 players, active game)

#### LiveGameSetup Structure

The `LiveGameSetup` struct encapsulates a complete preview environment:

```swift
public struct LiveGameSetup {
    public let container: ModelContainer
    public let gameManager: SwiftDataGameManager
    public let liveGameManager: LiveGameStateManager
    public let rosterManager: PlayerTeamManager
}
```

All complete setup methods (`.liveGameSetup()`, `.standardSetup()`, `.emptySetup()`) return this struct, providing everything needed for app-level previews in a single call. The `liveGameManager` in `.liveGameSetup()` has the active game pre-configured via `setCurrentGame()`, eliminating manual activation logic

#### Manager Retrieval

Three approaches for retrieving managers, from simple to flexible:

```swift
// Complete setup with all managers (app-level previews)
let setup = PreviewContainers.liveGameSetup()
// Returns: LiveGameSetup with container, gameManager, liveGameManager, rosterManager

// Individual manager retrieval (component previews)
let (gameManager, liveGameManager) = PreviewContainers.managers(for: container)
let rosterManager = PreviewContainers.rosterManager(for: container)
```

**Available Complete Setups**:

- `liveGameSetup()` - Container with active game + all managers configured
- `standardSetup()` - Standard data + all managers (no active game)
- `emptySetup()` - Empty container + all managers

**Design Decision**: Offer both complete setups and individual manager retrieval because:

1. **App-level previews**: Complete setup reduces boilerplate for complex navigation views
2. **Component previews**: Individual manager retrieval gives precise control over dependencies
3. **Progressive disclosure**: Simple case (complete setup) is easy, complex case (individual) is flexible
4. **Consistency**: All previews follow same pattern regardless of complexity

#### Live Game Preview Pattern

Live game previews that need an activated game in `LiveGameStateManager` can use the `.liveGameSetup()` convenience method:

```swift
#Preview("Main") {
    let setup = PreviewContainers.liveGameSetup()

    AppNavigationView()
        .modelContainer(setup.container)
        .environment(setup.liveGameManager)
        .environment(setup.gameManager)
        .environment(setup.rosterManager)
}

#Preview("Blank") {
    let setup = PreviewContainers.emptySetup()

    AppNavigationView()
        .modelContainer(setup.container)
        .environment(setup.liveGameManager)
        .environment(setup.gameManager)
        .environment(setup.rosterManager)
}
```

The `.liveGameSetup()` method:

1. Creates a container with seeded data including active game
2. Creates and configures all managers (game, live game, roster)
3. Fetches and activates the game in LiveGameStateManager
4. Returns a `LiveGameSetup` struct with all components ready to use

This eliminates the need for complex wrapper views and manual game activation logic.

**Design Decision**: Provide complete setup methods rather than requiring manual wiring because:

1. **Reduced Boilerplate**: Single-line setup eliminates repetitive initialization code
2. **Consistency**: All app-level previews use the same pattern
3. **Correctness**: Encapsulates proper manager configuration and game activation
4. **Maintainability**: Changes to setup logic happen in one place

#### Migration from PreviewEnvironment

Existing code using `PreviewEnvironment.make()` continues working with backward-compatible bridge methods:

```swift
// Old pattern (still works, but deprecated)
let env = PreviewEnvironment.make(configuration: .app)
MyView()
    .modelContainer(env.container)
    .environment(env.gameManager)

// New pattern (recommended)
let container = PreviewContainers.standard()
let (gameManager, liveGameManager) = PreviewContainers.managers(for: container)
MyView()
    .modelContainer(container)
    .environment(gameManager)
    .environment(liveGameManager)
```

The new pattern eliminates configuration complexity and makes preview setup more explicit and maintainable.

### Factory Organization (v1.4)

**Design Decision**: All factories moved to `Core/Domain/Factories/` rather than a separate preview-only package because:

1. **Factories are domain logic**: They generate valid domain models (Game, PlayerProfile, etc.) with business rules
2. **Multiple use cases**: Factories serve previews, testing, seeding, and potentially production features (e.g., quick-start flows)
3. **Clear organization**: Domain-based structure (`Game/`, `Roster/`, `Configuration/`) makes purpose explicit
4. **Reduced coupling**: Keeping them in Core avoids preview-specific dependencies while remaining accessible to all consumers

All factories are now consolidated in `Core/Domain/Factories/` with clear domain boundaries:

```
Core/Domain/Factories/
  Game/
    CompletedGameFactory.swift  # Completed games with realistic data
    ActiveGameFactory.swift      # In-progress games with flexible states
    GameEventFactory.swift       # Event sequences and narratives
  Roster/
    PlayerProfileFactory.swift   # Player generation with realistic distributions
    TeamProfileFactory.swift     # Team creation with automatic pairing
  Configuration/
    GameVariationFactory.swift   # Validated game rule variations
```

**Benefits**:

- Single location for all data generation
- Clear domain organization (Game, Roster, Configuration)
- Easier discoverability and maintenance
- Consistent import paths

### PreviewScenarioBuilder (v1.4)

**Design Decision**: Created unified `PreviewScenarioBuilder` rather than extending existing seeding methods because:

1. **Declarative over imperative**: Builder API expresses "what" data is needed, not "how" to create it
2. **Composability**: Methods chain naturally to build complex scenarios from simple building blocks
3. **Single execution point**: `.seed()` method orchestrates all operations in correct order, eliminating manual sequencing errors
4. **Preset reusability**: Common patterns (`.minimal()`, `.standard()`) reduce boilerplate while allowing customization
5. **Type safety**: Configuration is validated at compile time rather than runtime

Unified, composable API for creating complete preview scenarios:

```swift
// Simple preset usage
let builder = PreviewScenarioBuilder.standard(context: context, store: store)
builder.seed()

// Custom configuration
let builder = PreviewScenarioBuilder(context: context, store: store)
    .withRoster(playerCount: 12, teamSize: 2)
    .withVariations(count: 10)
    .withHistory(playerGames: 15, teamGames: 8, days: 30)
    .withActiveGame(state: .playing)
builder.seed()

// Inline with seedAndReturn()
let context = PreviewScenarioBuilder.minimal(context: ctx, store: store)
    .seedAndReturn()
```

**Design Principles**:

1. **Declarative**: Configure what data you want, not how to generate it
2. **Composable**: Mix and match data types freely
3. **Type-safe**: Configuration validated at compile time
4. **Preset-friendly**: Common scenarios available as static methods
5. **Single execution**: Call `.seed()` once to generate all data

**Available Presets**:

- `.minimal()` - Fast preview loading (4 players, 5 games, 7 days)
- `.standard()` - General previews (12 players, 18 games, 30 days, active game)
- `.extensive()` - Stress testing (20 players, 40 games, 90 days)
- `.roster()` - Roster management (12 players, teams, 5 variations)
- `.history()` - History/search (12 players, 30 games, 30 days)
- `.liveGame()` - Live game features (8 players, active game)

### Declarative Scenario System

The preview environment uses a declarative architecture where scenarios define their own behavior through computed properties, eliminating manual switch statements and ensuring single-source-of-truth patterns.

**Design Decision**: Scenarios declare their behavior rather than external code deciding what to do with them because:

1. **Co-location**: All scenario-specific logic lives with the scenario definition
2. **Type safety**: The compiler ensures all cases are handled when adding properties
3. **Maintainability**: Adding a scenario requires updating properties in one enum, not scattered switches
4. **Self-documentation**: Properties clearly show what each scenario includes

#### Scenario Properties

Each scenario declares three key properties:

```swift
// Container creation
var containerProvider: ModelContainer {
  // Returns the appropriate seeded container for this scenario
}

// Feature requirements
var needsRosterManager: Bool {
  // Indicates whether PlayerTeamManager should be initialized
}

// Configuration characteristics
var configurationCharacteristics: (withLiveGame: Bool, withPlayerAssignments: Bool, gameState: GameState?) {
  // Defines default configuration settings
}
```

#### Context Creation

Scenarios can create contexts directly via `makeContext()`:

```swift
// Direct scenario-to-context (recommended)
let env = PreviewEnvironment.Scenario.app.makeContext()

// Or via convenience helper (backward compatible)
let env = PreviewEnvironment.app()

// Or via configuration (advanced use cases)
let config = PreviewEnvironment.Configuration.app
let env = PreviewEnvironment.make(configuration: config)
```

### Centralized Data Quantities

All preview data quantities are configured through `PreviewDataSeeder.quantities`, providing global control over data density:

**Design Decision**: Data quantities are centralized in a mutable static configuration because:

1. **Global control**: Change preview data density with one line of code
2. **Fast iteration**: Switch to `.minimal` during development for quick preview loading
3. **Consistent testing**: All preview environments use the same quantity configuration
4. **Flexibility**: Easy to create custom configurations for specific testing scenarios

#### Quantity Presets

Three predefined presets optimize for different workflows:

- **`.minimal`**: 5 games, 4 players, 7-day range - Fast iteration during component development
- **`.standard`**: 18 games, 12 players, 30-day range - General preview work (default)
- **`.extensive`**: 40 games, 20 players, 90-day range - Performance testing and stress tests

#### Configuration

```swift
// Use preset
PreviewDataSeeder.quantities = .minimal

// Or customize
PreviewDataSeeder.quantities = PreviewDataSeeder.DataQuantities(
  historyPlayerGamesCount: 20,
  historyTeamGamesCount: 10,
  historyTimeRangeDays: 45,
  searchGamesCount: 25,
  searchTimeRangeDays: 45,
  gameSetupHistoryCount: 15,
  gameSetupTimeRangeDays: 30,
  rosterPlayerCount: 16,
  rosterTeamSize: 2
)
```

All seeding methods (`seedHistoryData`, `seedSearchData`, etc.) reference these quantities, ensuring changes propagate automatically.

### Available Scenarios

| Scenario      | Container Data                            | Features             | Use Case               |
| ------------- | ----------------------------------------- | -------------------- | ---------------------- |
| `.app`        | Roster + Variations + History + Live Game | RosterManager + Live | Complete app previews  |
| `.liveGame`   | Roster + Variations + Live Game           | RosterManager + Live | Live game features     |
| `.catalog`    | Variations only                           | None                 | Game catalog/selection |
| `.history`    | Roster + Variations + History             | None                 | History views          |
| `.statistics` | Roster + Variations + Stats data          | None                 | Statistics views       |
| `.search`     | Roster + Variations + Search history      | None                 | Search functionality   |
| `.roster`     | Roster + Variations                       | RosterManager        | Player/team management |
| `.gameSetup`  | Roster + Variations + History             | RosterManager        | Game setup flow        |
| `.empty`      | Empty container                           | None                 | Empty state testing    |
| `.custom`     | Your container                            | Configurable         | Advanced scenarios     |

### Adding New Scenarios

The declarative architecture streamlines adding new scenarios:

1. **Add scenario case**: `case myNewScenario`
2. **Define container**: Implement `myNewScenarioContainer()` in `PreviewDataSeeder`
3. **Add to `containerProvider`**: `case .myNewScenario: return PreviewDataSeeder.myNewScenarioContainer()`
4. **Configure `needsRosterManager`**: `case .myNewScenario: return true` (if roster needed)
5. **Define `configurationCharacteristics`**: Specify live game, player assignments, and game state settings
6. **Add configuration preset**: Computed property that derives from characteristics
7. **Add convenience helper**: Simple delegation to `Scenario.makeContext()`

All other functionality (context creation, feature configuration, etc.) is automatic.

## Game Generation

### CompletedGameFactory

`CompletedGameFactory` provides a flexible builder pattern for generating completed game instances with proper `GameSummary` integration:

#### Core Concept

Games are generated in a pre-completed state (scores, duration, timestamps set) but with `isCompleted = false`. This allows `GameStore.complete()` to properly finalize the game and create the associated `GameSummary` record, which is required for `HistoryView` and other history-based features.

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

#### Advanced Composition (v1.4)

`CompletedGameFactory` now includes methods for generating relational and temporal patterns:

##### Matchup History

Generate head-to-head series between specific players:

```swift
let history = CompletedGameFactory.matchupHistory(
    player1: alice,
    player2: bob,
    gameCount: 10,
    player1WinRatio: 0.6,  // Alice wins 60%
    withinDays: 60,
    context: context
)
```

##### Player Journey

Create improvement/decline trends over time:

```swift
let journey = CompletedGameFactory.playerJourney(
    player: sarah,
    opponent: mike,
    gameCount: 20,
    withinDays: 90,
    trend: .improving,  // or .declining, .stable
    context: context
)
```

##### Streaks

Generate winning or losing streaks:

```swift
let winStreak = CompletedGameFactory.streak(
    player: tom,
    opponent: jerry,
    length: 5,
    streakType: .winning,
    withinDays: 14,
    context: context
)
```

##### Alternating Patterns

Create win/loss alternations for edge case testing:

```swift
let pattern = CompletedGameFactory.alternatingPattern(
    player: player1,
    opponent: player2,
    count: 10,
    startsWithWin: true,
    withinDays: 30,
    context: context
)
```

##### Realistic Schedule

Games distributed by time-of-day and day-of-week:

```swift
// Most games in evenings (6-9 PM) and weekends
let schedule = CompletedGameFactory.realisticSchedule(
    count: 30,
    days: 30,
    context: context
)
```

**Use Cases**:

- Testing statistics and analytics views
- Creating engaging demo data
- Simulating real-world usage patterns
- Testing edge cases (streaks, rivalries, trends)
- Performance testing with realistic data relationships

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

## Architectural Decisions & Trade-offs

### Resolved Decisions (v1.4)

**1. Factory Location**: Keep in Core rather than separate package

- **Rationale**: Factories generate valid domain models and serve multiple use cases beyond previews
- **Trade-off**: Adds to Core package size, but provides maximum flexibility and reusability

**2. Backward Compatibility**: Deprecate rather than remove old APIs

- **Rationale**: Zero breaking changes enables gradual migration without disrupting development
- **Trade-off**: Maintains legacy code temporarily, but clear deprecation path ensures eventual cleanup

**3. Builder Pattern**: Create PreviewScenarioBuilder for seeding

- **Rationale**: Declarative API reduces errors and improves composability
- **Trade-off**: Additional abstraction layer, but significantly improves developer experience

**4. Composition Methods**: Add temporal/relational patterns to factories

- **Rationale**: Realistic data patterns improve preview quality and testing coverage
- **Trade-off**: More complex factories, but aligned with progressive disclosure (simple by default, powerful when needed)

### Deferred Decisions

**1. Factory Versioning Strategy**: How to handle breaking model changes

- **Status**: Deferred until versioning needs arise
- **Monitoring**: Track model schema changes and factory compatibility

**2. Result Caching**: Performance optimization for large datasets

- **Status**: Deferred until performance issues observed
- **Next Steps**: Benchmark with `.extensive` preset and large data generation

**3. Testing Framework**: Comprehensive factory validation

- **Status**: Unit tests for new methods pending
- **Priority**: Medium - add tests for composition methods in next sprint

These deferred decisions follow the principle of solving real problems rather than anticipated ones, while maintaining clear paths forward when needs emerge.

## References

- **Code Locations (v1.5)**:
  - **Primary API**: `Core/Support/Preview/PreviewContainers.swift`
  - Environment (deprecated): `Core/Support/Preview/PreviewEnvironment.swift`
  - Seeding: `Core/Support/Preview/PreviewDataSeeder.swift`, `Core/Support/Preview/PreviewScenarioBuilder.swift`
  - Helpers: `Core/Support/Preview/PreviewData.swift`
  - Game Factories: `Core/Domain/Factories/Game/{CompletedGameFactory, ActiveGameFactory, GameEventFactory}.swift`
  - Roster Factories: `Core/Domain/Factories/Roster/{PlayerProfileFactory, TeamProfileFactory}.swift`
  - Configuration Factories: `Core/Domain/Factories/Configuration/GameVariationFactory.swift`
- **Related Documentation**:
  - `systems/ux/previews.md` - Preview containers and view helpers
  - `systems/runtime/live-game-manager.md` - Live game state management
  - `systems/runtime/state-management.md` - Manager architecture and responsibilities
  - `systems/runtime/preview-data-factories.md` - Factory patterns and specifications
  - `systems/data/storage.md` - Data access patterns with @Query
  - `models/model-Game.md` - Game model definition
