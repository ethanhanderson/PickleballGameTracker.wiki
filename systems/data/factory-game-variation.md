# Game Variation Factory

- Document name: Game Variation Factory
- Category: technical-detail
- Area: data
- Audience & Owners: Core engineers, test engineers
- Last updated: 2025-09-30
- Status: active
- Version: v1.3 (implemented)

## Problem Statement

`GameVariation` instances are created manually with `createDefaultVariations()` or hardcoded in seeding. This limits flexibility for:

- **Testing rule combinations**: Cannot easily create variations with specific rule sets
- **Matchup generation**: Manual creation of participant-specific variations
- **Catalog testing**: Limited variation count for catalog views
- **Edge case testing**: Difficult to test unusual rule combinations
- **Performance testing**: Cannot generate many variations for scrolling tests

## Constraints & Assumptions

### Model Constraints (from `GameVariation.swift`)

- `winningScore`: 1-50 points (validated)
- `teamSize`: 1-6 players (validated)
- `numberOfTeams`: Typically 2
- `timeLimit`: If set, 60-7200 seconds (validated)
- `maxRallies`: If set, 1-1000 (validated)
- `servingRotation`: `.standard`, `.alternating`, `.doubleServe`, `.singleServe`
- `sideSwitchingRule`: `.never`, `.at6Points`, `.atHalfway`, `.everyPoint`, `.afterEachGame`
- `scoringType`: `.sideOut` or `.rally`
- Validation via `validate()` and `createValidated()` methods

### Realistic Patterns

- **Common winning scores**: 7, 11, 15, 21
- **Typical team sizes**: 1 (singles), 2 (doubles)
- **Standard rules**: Kitchen + double-bounce enabled, side-out scoring
- **Tournament variations**: Higher winning scores (15-21), strict rules
- **Training variations**: Lower scores (5-7), relaxed rules
- **Minimum catalog**: 10-15 variations for selection testing
- **Performance catalog**: 50+ variations for scroll testing

## API Contracts / Specifications

### Core API

```swift
@MainActor
public struct GameVariationFactory {
    public init()

    // MARK: - Basic Configuration
    public func name(_ name: String) -> Self
    public func gameType(_ type: GameType) -> Self
    public func teamSize(_ size: Int) -> Self
    public func description(_ text: String) -> Self

    // MARK: - Scoring Configuration
    public func winningScore(_ score: Int) -> Self
    public func winByTwo(_ required: Bool) -> Self
    public func maxScore(_ score: Int?) -> Self
    public func scoringType(_ type: ScoringType) -> Self

    // MARK: - Rule Configuration
    public func kitchenRule(_ enabled: Bool) -> Self
    public func doubleBounceRule(_ enabled: Bool) -> Self
    public func servingRotation(_ rotation: ServingRotation) -> Self
    public func sideSwitchingRule(_ rule: SideSwitchingRule) -> Self

    // MARK: - Format Configuration
    public func timeLimit(seconds: TimeInterval) -> Self
    public func timeLimit(minutes: Int) -> Self
    public func maxRallies(_ rallies: Int) -> Self

    // MARK: - Customization Flags
    public func isDefault(_ value: Bool = true) -> Self
    public func isCustom(_ value: Bool = true) -> Self
    public func tags(_ tags: [String]) -> Self

    // MARK: - Generation
    public func generate() throws -> GameVariation

    // MARK: - Batch Generation
    public static func batch(count: Int, configure: (GameVariationFactory) -> GameVariationFactory) throws -> [GameVariation]

    // MARK: - Catalog Generation
    public static func realisticCatalog(count: Int = 15) -> [GameVariation]
    public static func standardCatalog() -> [GameVariation]  // Recreates GameVariation.createDefaultVariations()
    public static func performanceCatalog(count: Int = 50) -> [GameVariation]

    // MARK: - Matchup Variations
    public static func forMatchup(players: [PlayerProfile], gameType: GameType = .recreational) -> GameVariation
    public static func forMatchup(teams: [TeamProfile], gameType: GameType = .recreational) -> GameVariation
}
```

### Convenience Presets

```swift
// Quick game formats
public static func quickGame() -> GameVariation  // 7 points, no win-by-two
public static func standardGame() -> GameVariation  // 11 points, side-out
public static func tournamentGame() -> GameVariation  // 11 points, strict rules
public static func championshipGame() -> GameVariation  // 15 points
public static func proGame() -> GameVariation  // 21 points

// Specialty formats
public static func rallyScoring() -> GameVariation
public static func timedGame(minutes: Int) -> GameVariation
public static func trainingDrill() -> GameVariation
```

## Algorithm / Implementation Details

### Rule Validation

Factory wraps `GameVariation.createValidated()` to ensure all rules are valid before generation.

### Matchup Name Generation

```swift
private func generateMatchupName(players: [PlayerProfile]) -> String {
    if players.count == 2 {
        return "\(players[0].name) vs \(players[1].name)"
    } else {
        let half = players.count / 2
        let team1 = players[..<half].map { $0.name }.joined(separator: " & ")
        let team2 = players[half...].map { $0.name }.joined(separator: " & ")
        return "\(team1) vs \(team2)"
    }
}
```

### Realistic Distribution

Catalog generation uses weighted random selection:

- 40% recreational (11 pts, standard rules)
- 25% tournament (11-15 pts, strict rules)
- 20% training (5-7 pts, varied rules)
- 10% social (9-11 pts, relaxed)
- 5% custom (varied everything)

## Version Differences

| Version | Changes                                            |
| ------- | -------------------------------------------------- |
| v1.3    | New factory with validation and catalog generation |

### v1.3 Details (Implemented ✅)

- **Implementation**: Factory created at `GameTrackerCore/Data/Support/GameVariationFactory.swift` (~400 lines)
- **Changes**:
  - New factory with fluent builder API
  - Validation integration (wraps `GameVariation.createValidated()`)
  - Matchup support for players and teams
  - Three catalog generation methods (standard, realistic, performance)
  - Six convenience presets (quick, standard, tournament, championship, rally, timed)
- **Migration**:
  - `SwiftDataSeeding.seedCommonVariations()` updated to use factory
  - `PreviewDataSeeder` updated to use `forMatchup()` methods (4 locations)
- **Acceptance**:
  - ✅ Validation enforced on all generations
  - ✅ Matchup names auto-generated from player/team names
  - ✅ Catalogs performant (sub-millisecond per variation)
  - ✅ Realistic distribution implemented (40/25/20/15)
  - ✅ Build successful, no linter errors

## Implementation Status

**Status**: ✅ Implemented (2025-09-30)

**File Location**: `PickleballGameTrackerCorePackage/Sources/GameTrackerCore/Data/Support/GameVariationFactory.swift`

**Key Features Delivered**:

- Fluent builder API with 20+ configuration methods
- Validation via `GameVariation.createValidated()` wrapper
- Matchup generation from `PlayerProfile[]` or `TeamProfile[]`
- Catalog generation: `standardCatalog()`, `realisticCatalog(count:)`, `performanceCatalog(count:)`
- Convenience presets: `quickGame()`, `standardGame()`, `tournamentGame()`, `championshipGame()`, `rallyScoring()`, `timedGame(minutes:)`

**Integration Points Updated**:

- `SwiftDataSeeding.seedCommonVariations()` - Uses factory for variation creation
- `PreviewDataSeeder.appContainer()` - Uses `forMatchup()` for player/team variations
- `PreviewDataSeeder.liveGameContainer()` - Uses `forMatchup()` for active game variations

**Usage Examples**:

```swift
// Basic variation
let custom = GameVariationFactory()
    .name("Custom Game")
    .gameType(.recreational)
    .winningScore(15)
    .scoringType(.rally)
    .generate()

// Player matchup
let matchup = GameVariationFactory.forMatchup(
    players: [player1, player2],
    gameType: .recreational
)
// Generates: "Player1 vs Player2" (singles, teamSize=1)

// Team matchup
let teamMatch = GameVariationFactory.forMatchup(
    teams: [team1, team2],
    gameType: .tournament
)
// Generates: "Team1 vs Team2" (teamSize from team1)

// Catalog generation
let catalog = GameVariationFactory.realisticCatalog(count: 15)
// Distribution: 40% recreational, 25% tournament, 20% training, 15% social/custom

// Presets
let quick = GameVariationFactory.quickGame()  // 7 points, no win-by-two
let championship = GameVariationFactory.championshipGame()  // 15 points
```

## References

- **Implementation**: `GameTrackerCore/Data/Support/GameVariationFactory.swift`
- **Model**: `GameTrackerCore/Domain/Models/GameVariation.swift`
- **Integration**: `GameTrackerCore/Data/Seeding/SwiftDataSeeding.swift`
- **Validation**: `GameVariation.createValidated()` (wraps existing validation)
- **Completion Doc**: `IMPLEMENTATION_COMPLETED_GameVariationFactory.md`
- **Related**: [[systems/runtime/factory-live-game]], [[models/model-GameVariation]], [[systems/runtime/preview-data-factories]]
