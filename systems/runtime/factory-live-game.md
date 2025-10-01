# Live Game Factory

- Document name: Live Game Factory
- Category: technical-detail
- Area: runtime
- Audience & Owners: Core engineers, test engineers
- Last updated: 2025-09-30
- Status: draft
- Version: v1.2 (planned)

## Problem Statement

Preview data and tests currently use static `Game` instances (`earlyGame`, `midGame`, `closeGame`) for live/in-progress games. This creates several issues:

- **Limited variation**: Static instances represent only a few game states
- **Code duplication**: Each scenario requires manual property assignment
- **Inflexible testing**: Cannot easily generate games at specific scores or states
- **Poor maintainability**: Changes to `Game` model require updating many static instances
- **Unrealistic data**: No correlation between scores, rallies, and elapsed time

## Constraints & Assumptions

### Model Constraints (from `Game.swift`)

- `score1`, `score2`: Non-negative integers, typically 0-21
- `currentServer`: Must be 1 or 2
- `serverNumber`: Must be 1 or 2 (for doubles)
- `gameState`: `.initial`, `.serving`, `.playing`, `.paused`, `.completed`
- `serverPosition`: `.left` or `.right`
- `sideOfCourt`: `.side1` or `.side2`
- `winningScore`: Typically 7, 11, 15, or 21 (from `GameVariation`)
- `winByTwo`: Boolean, affects maximum score
- `totalRallies`: Should correlate with total points scored
- `isFirstServiceSequence`: Boolean, affects serving rules

### Realistic Data Patterns

- Rally count typically equals or slightly exceeds total points
- Elapsed time correlates with rallies (avg 15-45 seconds per rally)
- Server rotation follows pickleball rules
- Close games (9-10, 10-10) are common test scenarios
- Match point situations (10-8, 10-9) are valuable for UI testing

### Integration Requirements

- Must work with `PreviewEnvironment` scenarios
- Should support ModelContext for relationship testing
- Must allow fluent configuration like `CompletedGameFactory`

## Options Considered

### Option A: Extend CompletedGameFactory

**Pros**: Reuses existing pattern, familiar API
**Cons**: Completed games have different constraints (must have duration, completion date)

### Option B: Separate LiveGameFactory (SELECTED)

**Pros**: Clear separation of concerns, optimized for in-progress states
**Cons**: Additional factory to maintain

### Option C: Generic GameFactory

**Pros**: Single factory for all game states
**Cons**: Complex API, difficult to ensure valid state combinations

## Decision & Rationale

**Selected: Option B - Separate LiveGameFactory**

Rationale:

- Live and completed games have fundamentally different requirements
- Clearer API: `LiveGameFactory().scores(7, 5).state(.playing)`
- Easier to add live-game-specific features (elapsed time, pause state)
- Follows existing `CompletedGameFactory` pattern for consistency

## Architecture Impact

### Layers Affected

- **Support/Preview**: New `ActiveGameFactory.swift` file
- **PreviewData**: Replace static game instances with factory calls
- **PreviewDataSeeder**: Use factory for seeding active games

### Dependencies

- Depends on: `Game`, `GameVariation`, `GameType` models
- Used by: `PreviewData`, `PreviewDataSeeder`, `PreviewEnvironment`
- Impacts: All preview code using `earlyGame`, `midGame`, etc.

## API Contracts / Specifications

### Core API

```swift
@MainActor
public struct ActiveGameFactory {
    // MARK: - Initialization
    public init(context: ModelContext? = nil)

    // MARK: - Game Type Configuration
    public func gameType(_ type: GameType) -> Self
    public func variation(_ variation: GameVariation) -> Self

    // MARK: - Score Configuration
    public func scores(_ score1: Int, _ score2: Int) -> Self
    public func atMatchPoint(leader: Int) -> Self  // e.g., 10-8
    public func tiedScore(_ score: Int) -> Self    // e.g., 9-9
    public func earlyGame() -> Self                // Random 0-3 scores
    public func midGame() -> Self                  // Random 4-7 scores
    public func lateGame() -> Self                 // Random 8-10 scores

    // MARK: - Game State Configuration
    public func state(_ state: GameState) -> Self
    public func server(team: Int, player: Int = 1) -> Self
    public func serverPosition(_ position: ServerPosition) -> Self
    public func sideOfCourt(_ side: SideOfCourt) -> Self
    public func firstServiceSequence(_ isFirst: Bool) -> Self

    // MARK: - Game Metrics Configuration
    public func rallies(_ count: Int) -> Self
    public func elapsedTime(minutes: Int) -> Self
    public func elapsedTime(seconds: TimeInterval) -> Self

    // MARK: - Additional Configuration
    public func notes(_ text: String) -> Self
    public func winningScore(_ score: Int) -> Self
    public func winByTwo(_ required: Bool) -> Self

    // MARK: - Generation
    public func generate() -> Game

    // MARK: - Batch Generation
    public static func batch(count: Int) -> [Game]
    public static func batch(count: Int, configure: (ActiveGameFactory) -> ActiveGameFactory) -> [Game]

    // MARK: - Convenience Presets
    public static func earlyGame() -> Game
    public static func midGame() -> Game
    public static func closeGame() -> Game
    public static func matchPoint() -> Game
    public static func pausedGame() -> Game
    public static func servingState() -> Game
}
```

### Preset Behaviors

- `earlyGame()`: Scores 0-3, low rally count, random server
- `midGame()`: Scores 4-7, moderate rallies, random server
- `closeGame()`: Scores 8-10 (close but not tied), high rallies
- `matchPoint()`: Leader at 10, opponent at 8-9
- `pausedGame()`: Random scores, state = `.paused`
- `servingState()`: Random scores, state = `.serving`

## Algorithm / Implementation Details

### Score-Rally Correlation

```swift
private func estimateRallies(score1: Int, score2: Int) -> Int {
    let totalPoints = score1 + score2
    let baseRallies = totalPoints
    let variance = Int.random(in: 0...5)
    return max(totalPoints, baseRallies + variance)
}
```

### Elapsed Time Estimation

```swift
private func estimateElapsedTime(rallies: Int) -> TimeInterval {
    let avgSecondsPerRally = Double.random(in: 15...45)
    return Double(rallies) * avgSecondsPerRally
}
```

### Server Rotation Logic

- If not specified, randomly assign currentServer (1 or 2)
- For doubles (teamSize >= 2), randomly assign serverNumber (1 or 2)
- ServerPosition alternates based on score parity
- Respects first service sequence rules

### Random Defaults

- GameType: Random from `.recreational`, `.tournament`, `.training`
- Scores: Based on stage method (early/mid/late) or fully random 0-10
- GameState: Defaults to `.playing`
- Server: Random team/player
- Rallies: Estimated from scores
- No elapsed time by default (set explicitly for timer testing)

## Data Formats & Persistence

### Generated Game State

```swift
let game = ActiveGameFactory()
    .scores(7, 5)
    .state(.playing)
    .server(team: 2)
    .generate()

// Results in:
game.score1 = 7
game.score2 = 5
game.gameState = .playing
game.currentServer = 2
game.serverNumber = 1 (random for doubles, always 1 for singles)
game.totalRallies = ~12 (estimated)
game.duration = nil (active games don't have duration yet)
game.isCompleted = false
game.completedDate = nil
```

### ModelContext Integration

When `context` is provided:

- Can fetch existing `GameVariation` instances
- Can assign players/teams from roster (future enhancement)
- Games can be immediately inserted into context

## Performance Characteristics

- **Generation time**: O(1), <1ms per game
- **Batch generation**: O(n), linear with count
- **Memory**: Minimal, only stores factory configuration
- **Random operations**: 3-5 per game (scores, server, rallies)

### Benchmarks (estimated)

- Single game: <0.1ms
- Batch of 100: <10ms
- Batch of 1000: <100ms

## Failure Modes & Mitigations

### Invalid Score Combinations

**Failure**: Scores exceed winning score
**Mitigation**: Factory clamps scores to valid range (0 to winningScore)

### Invalid Server Configuration

**Failure**: currentServer not 1 or 2
**Mitigation**: Validation in setter, throws error or defaults to 1

### Inconsistent Game State

**Failure**: `.completed` state with `isCompleted = false`
**Mitigation**: Factory only generates active states; use `CompletedGameFactory` for completed games

## Rollout & Migration Plan

### Phase 1: v1.2 - Core Implementation

- Create `ActiveGameFactory.swift`
- Implement core API and presets
- Add unit tests

### Phase 2: v1.2 - Integration

- Update `PreviewData.swift` to use factory
- Replace static instances with factory calls
- Update `PreviewDataSeeder.swift`

### Phase 3: v1.2 - Cleanup

- Deprecate static game instances
- Update preview documentation
- Add factory usage examples

### Migration Example

```swift
// Before
public static let midGame: Game = {
    let game = Game(gameType: .recreational)
    game.score1 = 7
    game.score2 = 5
    game.currentServer = 2
    game.gameState = .playing
    game.totalRallies = 15
    game.lastModified = Date()
    return game
}()

// After
public static let midGame: Game = {
    ActiveGameFactory()
        .gameType(.recreational)
        .scores(7, 5)
        .server(team: 2)
        .state(.playing)
        .generate()
}()

// Or simply:
public static var midGame: Game {
    ActiveGameFactory.midGame()
}
```

## Version Differences

| Version | Contract changes           | Behavior changes   | Risks  | Migration impact    |
| ------- | -------------------------- | ------------------ | ------ | ------------------- |
| v1.2    | New factory API            | N/A (new)          | Low    | Update preview code |
| Future  | Add player/team assignment | Roster integration | Medium | Optional feature    |

### v1.2 Details (Planned)

- **Changes**:
  - New `ActiveGameFactory` struct with fluent API
  - Preset methods: `earlyGame()`, `midGame()`, `closeGame()`, `matchPoint()`, etc.
  - Batch generation support
  - Realistic score-rally-time correlation
- **Migration**:
  1. Add `ActiveGameFactory.swift` to `Support/Preview`
  2. Update `PreviewData.swift` static properties to use factory
  3. Update `PreviewDataSeeder` seeding logic
  4. Deprecate old static instances
  5. Update tests using static game data
- **Acceptance criteria**:
  - All factory methods generate valid `Game` instances
  - Presets match expected score ranges
  - Rally counts correlate realistically with scores
  - Server configuration follows pickleball rules
  - Factory integrates with `PreviewEnvironment`
  - Documentation includes usage examples
  - Unit tests cover all presets and configurations

## References

- **Code**:
  - Model: `GameTrackerCore/Domain/Models/Game.swift`
  - Current: `Core/Support/Preview/PreviewData.swift` (lines 75-221)
  - Pattern: `Core/Support/Preview/CompletedGameFactory.swift`
- **Related docs**:
  - `systems/runtime/preview-environment.md`
  - `models/model-Game.md`
  - `systems/data/persistence.md`

## Validation checklist

- [ ] Factory API follows `CompletedGameFactory` pattern
- [ ] All presets generate valid game states
- [ ] Score-rally correlation is realistic
- [ ] Server configuration respects game rules
- [ ] Batch generation performance is acceptable
- [ ] ModelContext integration works (if applicable)
- [ ] Documentation includes comprehensive examples
- [ ] Unit tests cover edge cases
- [ ] Preview data successfully migrated
- [ ] No breaking changes to existing preview code (deprecation only)
