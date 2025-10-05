# Preview Data Factories

- Document name: Preview Data Factories
- Category: system
- Area: runtime
- Audience & Owners: Core engineers, test engineers
- Last updated: 2025-10-01
- Status: active
- Version: v1.4 (completed)

## Summary

Preview data factories provide builder-pattern APIs for generating realistic, varied test data for SwiftUI previews and unit tests. These factories replace static hardcoded data with flexible, configurable generation that maintains consistency while enabling customization.

**v1.4 Update**: All factories have been consolidated into `Core/Domain/Factories/` with clear domain organization. The new `PreviewScenarioBuilder` provides a unified, composable API for seeding. Advanced composition methods enable temporal patterns (streaks, trends) and relational data (matchup histories).

## Problem Statement

The current preview and test data approach uses static instances and hardcoded arrays:

- **Limited variety**: Static data represents only a few scenarios
- **Poor maintainability**: Changes to models require updating many static instances
- **Inflexible testing**: Cannot easily generate specific test scenarios
- **Performance testing**: Difficult to generate large data sets
- **Code duplication**: Similar data creation patterns repeated across preview files

## Factory Catalog

### v1.2 - Core Factories (High Priority)

#### 1. Active Game Factory

**Status**: Planned v1.2  
**Purpose**: Generate in-progress games with flexible scores, states, and timing  
**Documentation**: [[factory-live-game]]

**Key Features**:

- Score configuration (early, mid, late game)
- Game state control (playing, paused, serving)
- Server configuration
- Rally count estimation
- Elapsed time tracking

**Example**:

```swift
let game = ActiveGameFactory()
    .scores(10, 9)  // Close game
    .state(.playing)
    .server(team: 1)
    .generate()
```

#### 2. Player Profile Factory

**Status**: ✅ Implemented v1.2  
**Purpose**: Generate diverse player rosters with realistic distributions  
**Documentation**: [[factory-player-profile]]

**Key Features**:

- 100+ unique names (50 male, 50 female)
- Realistic skill distribution (50% intermediate, 25% advanced, 15% beginner, 10% expert)
- Handedness ratio (~10% left)
- Batch roster generation (minimal, small, medium, large, performance)
- Searchable name patterns
- Specialty rosters (beginner, expert, mixed)

**Example**:

```swift
// Realistic roster
let roster = PlayerProfileFactory.realisticRoster(count: 12)
// Generates 12 players with varied skills, names, attributes

// Custom player
let player = PlayerProfileFactory()
    .name("Sarah")
    .skillLevel(.advanced)
    .leftHanded()
    .generate()

// Specialty roster
let beginners = PlayerProfileFactory.beginnerRoster(count: 8)
```

**Usage in Previews**:

```swift
// In PreviewData.makeRosterPreviewContext()
let allPlayers = PlayerProfileFactory.realisticRoster(count: 12, includeArchived: true)
for player in allPlayers {
    container.mainContext.insert(player)
}

// In SwiftDataSeeding.seedSampleRoster()
let players = PlayerProfileFactory.realisticRoster(count: 12, includeArchived: true)
for player in players {
    context.insert(player)
}
```

#### 3. Team Profile Factory

**Status**: ✅ Implemented v1.2  
**Purpose**: Generate teams with automatic player pairing and relationships  
**Documentation**: [[factory-team-profile]]

**Key Features**:

- Multiple pairing strategies (sequential, random, skill-matched, skill-mixed, balanced)
- Auto-generate names from players or creative pool
- Relationship integrity
- Integration with PlayerProfileFactory
- Roster generation presets (minimal, small, medium, performance)
- Skill-based pairing algorithms

**Example**:

```swift
// Realistic roster with teams
let (players, teams) = TeamProfileFactory.realisticTeams(playerCount: 12, teamSize: 2)
// Generates 12 players and 6 skill-matched teams with ~15% archived

// Custom team
let team = TeamProfileFactory()
    .players([player1, player2])
    .nameFromPlayers()  // "Alice & Bob"
    .iconSymbol("person.2.fill")
    .generate()

// Skill-matched teams
let teams = TeamProfileFactory.skillMatchedTeams(players: players)

// Convenience presets
let (players, teams) = TeamProfileFactory.minimalTeams()  // 4 players, 2 teams
```

**Usage in Previews**:

```swift
// In PreviewData.makeRosterPreviewContext()
let (allPlayers, allTeams) = TeamProfileFactory.realisticTeams(playerCount: 12, teamSize: 2)
for player in allPlayers {
    container.mainContext.insert(player)
}
for team in allTeams {
    container.mainContext.insert(team)
}

// In SwiftDataSeeding.seedSampleRoster()
let (players, teams) = TeamProfileFactory.realisticTeams(playerCount: 12, teamSize: 2)
for player in players {
    context.insert(player)
}
for team in teams {
    context.insert(team)
}
```

### v1.3 - Extended Factories (Medium Priority)

#### 4. Game Variation Factory

**Status**: ✅ Implemented v1.3  
**Purpose**: Generate game variations with rule validation and matchup support  
**Documentation**: [[factory-game-variation]]

**Key Features**:

- Rule combination validation (wraps `GameVariation.createValidated()`)
- Matchup-specific variation generation (players and teams)
- Catalog generation (standard, realistic, performance)
- Realistic distribution across game types (40/25/20/15)
- Six convenience presets (quick, standard, tournament, championship, rally, timed)

**Example**:

```swift
// Custom variation
let variation = GameVariationFactory()
    .gameType(.tournament)
    .winningScore(15)
    .winByTwo(true)
    .generate()

// Matchup-specific
let matchup = GameVariationFactory.forMatchup(
    players: [player1, player2],
    gameType: .recreational
)

// Catalog generation
let catalog = GameVariationFactory.realisticCatalog(count: 15)

// Convenience presets
let quick = GameVariationFactory.quickGame()
let championship = GameVariationFactory.championshipGame()
```

**Usage in Previews**:

```swift
// In PreviewDataSeeder
SwiftDataSeeding.seedCommonVariations(into: context)
// Now uses GameVariationFactory internally

// Direct usage
let variations = GameVariationFactory.standardCatalog()
for variation in variations {
    context.insert(variation)
}
```

#### 5. Game Event Factory

**Status**: ✅ Implemented v1.3  
**Purpose**: Generate realistic event sequences with proper rally flow  
**Documentation**: [[factory-game-event]]

**Key Features**:

- Rally structure generation (service → exchanges → score)
- Realistic event timing (5-45s spacing)
- Complete game narrative flow
- Administrative events (side changes at milestones)
- Batch event generation with configurable spacing

**Example**:

```swift
// Complete game narrative
let events = GameEventFactory.createRealisticGameNarrative(for: game, targetDuration: 1200)
game.events = events

// Single rally
let rallyEvents = GameEventFactory.createRally(startTime: 0, duration: 30, winner: 1)

// Populate game with events
GameEventFactory.populateGameWithEvents(game, eventCount: 30)
```

**Usage in Previews**:

```swift
// Use the convenience methods in PreviewGameData
let game = PreviewGameData.gameWithRealisticEvents
let completedGame = PreviewGameData.gameWithFullNarrative

// Or attach to any game
PreviewGameData.attachRealisticEvents(to: game)
```

## Architecture Pattern

### Factory Organization (v1.4)

All factories are now consolidated in a single, discoverable location:

```
Core/Domain/Factories/
  ├── Game/
  │   ├── CompletedGameFactory.swift      # ✅ v1.1
  │   ├── ActiveGameFactory.swift         # ✅ v1.2
  │   └── GameEventFactory.swift          # ✅ v1.3
  ├── Roster/
  │   ├── PlayerProfileFactory.swift      # ✅ v1.2
  │   └── TeamProfileFactory.swift        # ✅ v1.2
  └── Configuration/
      └── GameVariationFactory.swift      # ✅ v1.3
```

**Migration from v1.3**: Factories moved from two locations:

- `Core/Support/Preview/` → `Core/Domain/Factories/Game/`
- `Core/Data/Support/` → `Core/Domain/Factories/{Roster,Configuration}/`

**Benefits**:

- Single source of truth for all data generation
- Clear domain boundaries (Game, Roster, Configuration)
- Easier to discover all available factories
- Consistent organization as new factories are added
- Better separation of concerns (factories are domain logic, not support utilities)

### Unified Seeding with PreviewScenarioBuilder (v1.4)

`PreviewScenarioBuilder` replaces scattered seeding logic with a single, composable API:

**Old Pattern** (scattered across files):

```swift
// In PreviewDataSeeder
SwiftDataSeeding.seedSampleRoster(into: context, playerCount: 12, teamSize: 2)
SwiftDataSeeding.seedCommonVariations(into: context)
let store = GameStore(context: context)
let generatedGames = CompletedGameFactory.realisticHistory(count: 18, withinDays: 30)
// ... manual seeding logic
```

**New Pattern** (unified builder):

```swift
PreviewScenarioBuilder(context: context, store: store)
    .withRoster(playerCount: 12, teamSize: 2)
    .withVariations(count: 10)
    .withHistory(playerGames: 12, teamGames: 6, days: 30)
    .withActiveGame()
    .seed()

// Or use presets
PreviewScenarioBuilder.standard(context: context, store: store).seed()
```

**Benefits**:

- Declarative configuration replaces imperative seeding
- Type-safe composition
- Reusable presets (.minimal, .standard, .extensive, etc.)
- Single execution point (`.seed()`)
- Easier to test and maintain

### Standard Factory Pattern

All factories follow a consistent pattern established by `CompletedGameFactory`:

### Core Principles

1. **Fluent Builder API**: Chain configuration methods
2. **Random Defaults**: Realistic defaults when not specified
3. **Validation**: Enforce model constraints
4. **Batch Generation**: Efficient multi-instance creation
5. **Convenience Presets**: Common scenarios as static methods
6. **Documentation**: Comprehensive inline examples

### Standard Structure

```swift
@MainActor
public struct XFactory {
    // MARK: - Configuration
    private var _property1: Type?
    private var _property2: Type?

    // MARK: - Initialization
    public init(context: ModelContext? = nil)

    // MARK: - Configuration Methods
    public func property1(_ value: Type) -> Self
    public func property2(_ value: Type) -> Self

    // MARK: - Generation
    public func generate() -> Model

    // MARK: - Batch Generation
    public static func batch(count: Int) -> [Model]
    public static func batch(count: Int, configure: (XFactory) -> XFactory) -> [Model]

    // MARK: - Convenience Presets
    public static func commonScenario1() -> Model
    public static func commonScenario2() -> Model
}
```

## Integration Points

### PreviewEnvironment

Factories integrate with `PreviewEnvironment` scenarios:

- `.history()`: Uses `CompletedGameFactory.realisticHistory()`
- `.liveGame()`: Will use `ActiveGameFactory` presets
- `.roster()`: Will use `PlayerProfileFactory` and `TeamProfileFactory`

### PreviewDataSeeder

Seeders use factories for consistent data generation:

```swift
public static func historyContainer() -> ModelContainer {
    SwiftDataContainer.createPreviewContainer { context in
        let store = GameStore(context: context)
        let generatedGames = CompletedGameFactory.realisticHistory(count: 18, withinDays: 30)

        for generated in generatedGames {
            context.insert(generated.game)
            try? store.complete(generated.game, at: generated.completionDate)
        }
    }
}
```

### Test Fixtures

Factories replace hardcoded test data:

```swift
class GameTests: XCTestCase {
    func testCloseGame() {
        let game = ActiveGameFactory()
            .scores(10, 9)
            .state(.playing)
            .generate()

        XCTAssertTrue(game.isCloseGame)
    }
}
```

## Realistic Data Guidelines

### Minimum Viable Data

For basic preview/test functionality:

- **Players**: Minimum 4 (for 2 teams)
- **Teams**: Minimum 2 (for 1 match)
- **Games**: Minimum 3-5 (for list views)
- **Variations**: Minimum 5-10 (for catalog)

### Ideal Data

For realistic app usage testing:

- **Players**: 10-20 (varied skills, searchable)
- **Teams**: 5-10 (balanced pairings)
- **Games**: 15-30 (history scrolling)
- **Variations**: 15-20 (catalog browsing)

### Performance Data

For stress testing and performance validation:

- **Players**: 50-100+ (scroll performance)
- **Teams**: 25-50+ (team selection)
- **Games**: 100-500+ (pagination testing)
- **Variations**: 50-100+ (catalog filtering)

## Distribution Recommendations

### Skill Levels

Based on typical pickleball population:

- Beginner: 15%
- Intermediate: 50%
- Advanced: 25%
- Expert: 10%

### Handedness

Based on real-world statistics:

- Right-handed: 90%
- Left-handed: 10%

### Game Types

Based on typical usage:

- Recreational: 60%
- Training: 20%
- Tournament: 15%
- Social: 5%

### Archive Ratios

- Active players: 90%
- Archived players: 10%
- Active teams: 85%
- Archived teams: 15%

## Rollout Plan

### Phase 1: v1.2 - Foundation ✅ COMPLETED

**Timeline**: Q4 2025

**Factories**:

1. ✅ `ActiveGameFactory` (complete)
2. ✅ `PlayerProfileFactory` (complete)
3. ✅ `TeamProfileFactory` (complete)

**Impact**:

- ✅ Replace static game instances in `PreviewData`
- ✅ Update `SwiftDataSeeding.seedSampleRoster()`
- ✅ Update `PreviewData.makeRosterPreviewContext()`
- ✅ Update `PreviewDataSeeder` active game generation

**Success Criteria**:

- ✅ Preview code migration complete
- ✅ Performance benchmarks met
- ✅ Documentation complete
- ⏳ Unit tests pending

### Phase 2: v1.3 - Extension ✅ COMPLETED

**Timeline**: Q4 2025 (accelerated)

**Factories**:

- ✅ `GameVariationFactory`
- ✅ `GameEventFactory`

**Impact**:

- ✅ Replace manual variation creation
- ✅ Enable realistic event generation
- ✅ Support game replay testing
- ✅ Enhanced catalog testing

**Success Criteria**:

- ✅ Variation validation integrated
- ✅ Event narrative generation working
- ✅ Catalog performance acceptable
- ✅ Documentation complete

### Phase 3: v1.4 - Architecture Refactor ✅ COMPLETED

**Timeline**: October 2025

**Changes**:

- ✅ Consolidated all factories to `Core/Domain/Factories/`
- ✅ Created `PreviewScenarioBuilder` for unified seeding
- ✅ Added advanced composition methods (matchup history, player journey, streaks)
- ✅ Modernized `PreviewData` to use factory delegation
- ✅ Updated wiki documentation

**Impact**:

- Improved code organization and discoverability
- Simplified seeding with declarative builder API
- Enhanced preview data realism with temporal/relational patterns
- Consistent factory usage across codebase

**Success Criteria**:

- ✅ All factories in single location
- ✅ PreviewScenarioBuilder working with presets
- ✅ Advanced composition methods implemented
- ✅ Documentation updated
- ✅ No breaking changes to existing code

## Migration Strategy

### Step 1: Deprecation

Mark static instances as deprecated:

```swift
@available(*, deprecated, message: "Use ActiveGameFactory.midGame() instead")
public static let midGame: Game = { ... }()
```

### Step 2: Parallel Support

Support both old and new APIs during transition:

```swift
public static var midGame: Game {
    ActiveGameFactory.midGame()
}
```

### Step 3: Removal

Remove deprecated code after migration period (1-2 releases)

## Performance Benchmarks

### Target Performance (per factory)

- Single generation: <0.5ms
- Batch of 10: <5ms
- Batch of 100: <50ms
- Batch of 1000: <500ms

### Memory Usage

- Player: ~1KB
- Team: ~2KB (includes player references)
- Game: ~3KB (includes events)
- Variation: ~1KB

## Validation & Testing

### Factory Tests

Each factory includes:

- Unit tests for all configuration methods
- Batch generation tests
- Preset validation tests
- Performance benchmarks
- Edge case coverage

### Integration Tests

- Factory combinations (players → teams → games)
- ModelContext relationship integrity
- PreviewEnvironment integration
- Seeder functionality

## References

- **Factories**:
  - [[factory-live-game]] - Live/in-progress games
  - [[factory-player-profile]] - Player roster generation
  - [[factory-team-profile]] - Team creation and pairing
  - [[factory-game-variation]] - Game rule variations
  - [[factory-game-event]] - Event sequences and narratives
- **Related**:

  - [[preview-environment]] - Preview system overview
  - [[previews]] - Preview containers and seeding
  - [[persistence]] - Data storage and relationships
  - [[CompletedGameFactory]] - Existing completed game factory (v1.1)

- **Code**:
  - Current: `Core/Support/Preview/PreviewData.swift`
  - Pattern: `Core/Support/Preview/CompletedGameFactory.swift`
  - Seeding: `Core/Data/Seeding/SwiftDataSeeding.swift`

## Validation Checklist

### v1.2 Completion ✅

- [x] ActiveGameFactory implemented and tested
- [x] PlayerProfileFactory implemented and tested
- [x] TeamProfileFactory implemented and tested
- [x] PreviewData migrated to use factories
- [x] SwiftDataSeeding migrated to use factories
- [x] Documentation complete for PlayerProfileFactory
- [x] Documentation complete for TeamProfileFactory
- [x] Performance benchmarks met for PlayerProfileFactory
- [x] Performance benchmarks met for TeamProfileFactory
- [ ] Integration tests passing (deferred to future release)

### v1.3 Completion ✅

- [x] GameVariationFactory implemented and tested
- [x] GameEventFactory implemented and tested
- [x] Variation catalog generation working
- [x] Event narrative generation working
- [x] Documentation complete for all v1.3 factories
- [x] All static data deprecated or migrated
- [x] Migration guide in documentation

### v1.4 Completion ✅

- [x] Factories consolidated to `Core/Domain/Factories/`
- [x] PreviewScenarioBuilder implemented with fluent API
- [x] Preset scenarios working (.minimal, .standard, .extensive, etc.)
- [x] Advanced composition methods implemented:
  - [x] matchupHistory()
  - [x] playerJourney()
  - [x] streak()
  - [x] alternatingPattern()
  - [x] realisticSchedule()
- [x] PreviewData modernized with factory delegation
- [x] Deprecated methods marked and documented
- [x] Wiki documentation updated:
  - [x] preview-environment.md updated with v1.4
  - [x] preview-data-factories.md updated with v1.4
- [x] No breaking changes introduced
- [x] All existing previews continue to work
