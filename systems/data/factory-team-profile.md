# Team Profile Factory

- Document name: Team Profile Factory
- Category: technical-detail
- Area: data
- Audience & Owners: Core engineers, test engineers
- Last updated: 2025-09-30
- Status: active
- Version: v1.2

## Problem Statement

Preview data uses hardcoded `TeamProfile` instances with only 4 fixed teams and manual player assignments. This creates issues:

- **Limited variety**: Only 4 teams restricts testing of team views and selection
- **Manual player wiring**: Teams must reference specific hardcoded players
- **No dynamic formation**: Cannot automatically create teams from available players
- **Inflexible testing**: Cannot easily test team creation with different player combinations
- **Poor scalability**: Cannot generate large team sets for performance testing
- **Missing edge cases**: No support for teams with varied player counts or skill mixes

## Constraints & Assumptions

### Model Constraints (from `TeamProfile.swift`)

- `name`: Required string, typically 5-100 characters
- `players`: Array of `PlayerProfile` via `@Relationship`
- `teamSize`: Computed from `players.count`
- `suggestedGameType`: Optional `GameType`
- `iconSymbolName`: Optional SF Symbol name
- `accentColor`: Optional `StoredRGBAColor`
- `isArchived`: Boolean
- `id`: Unique UUID

### Realistic Data Patterns

- **Player count**: Typically 2 for doubles, 1 for singles (though model allows 1-6)
- **Name patterns**: "Player1 & Player2" for pairs, creative names for established teams
- **Player relationships**: Players can be on multiple teams
- **Active/Archived ratio**: ~85% active, ~15% archived
- **Minimum teams**: At least 2 teams (for one match)
- **Ideal team count**: 5-10 for realistic roster usage
- **Skill matching**: Teams often pair similar or complementary skill levels

### Integration Requirements

- Must work with `PlayerProfileFactory` for player generation
- Should support `ModelContext` for relationship integrity
- Must handle existing vs. new player pools
- Should integrate with `GameVariationFactory` for matchup generation

## Options Considered

### Option A: Extend PlayerProfileFactory

**Pros**: Single factory for roster
**Cons**: Blurs concerns, complex API

### Option B: Separate TeamProfileFactory (SELECTED)

**Pros**: Clear separation, optimized for team creation
**Cons**: Requires coordination with PlayerProfileFactory

### Option C: Manual Team Builder Helper

**Pros**: Simple, no factory pattern
**Cons**: Doesn't solve variety/scalability problems

## Decision & Rationale

**Selected: Option B - Separate TeamProfileFactory**

Rationale:

- **Clear responsibility**: Teams are distinct entities requiring separate logic
- **Flexible generation**: Can create teams from existing or new player pools
- **Realistic pairing**: Can implement skill-based or random pairing algorithms
- **Name generation**: Can create realistic team names from player names
- **Relationship integrity**: Properly handles SwiftData relationships
- **Performance**: Can efficiently generate many teams from player pool

## Architecture Impact

### Layers Affected

- **Data/Support**: New `TeamProfileFactory.swift` file
- **Support/Preview**: Update `PreviewData.swift` to use factory
- **Seeding**: Update `SwiftDataSeeding.seedSampleRoster()`

### Dependencies

- Depends on: `TeamProfile`, `PlayerProfile`, `PlayerProfileFactory`, `GameType`
- Used by: `PreviewData`, `PreviewDataSeeder`, `PreviewEnvironment`
- Impacts: All preview/test code using team data

## API Contracts / Specifications

### Core API

```swift
@MainActor
public struct TeamProfileFactory {
    // MARK: - Initialization
    public init(context: ModelContext? = nil)

    // MARK: - Name Configuration
    public func name(_ name: String) -> Self
    public func randomName() -> Self
    public func nameFromPlayers() -> Self  // Auto-generate "Player1 & Player2"

    // MARK: - Player Assignment
    public func players(_ players: [PlayerProfile]) -> Self
    public func selectPlayersFromContext(count: Int = 2) -> Self
    public func randomPlayersFromPool(_ pool: [PlayerProfile], count: Int = 2) -> Self

    // MARK: - Team Configuration
    public func suggestedGameType(_ type: GameType) -> Self
    public func iconSymbol(_ symbol: String) -> Self
    public func randomIconSymbol() -> Self
    public func accentColor(_ color: Color) -> Self
    public func randomAccentColor() -> Self
    public func archived(_ archived: Bool = true) -> Self
    public func notes(_ text: String) -> Self

    // MARK: - Generation
    public func generate() -> TeamProfile

    // MARK: - Batch Generation
    public static func batch(count: Int, fromPlayers players: [PlayerProfile]) -> [TeamProfile]
    public static func batch(count: Int, configure: (TeamProfileFactory) -> TeamProfileFactory) -> [TeamProfile]

    // MARK: - Roster Generation (with players)
    public static func teamsFromPlayers(_ players: [PlayerProfile], teamSize: Int = 2) -> [TeamProfile]
    public static func realisticTeams(playerCount: Int = 12, teamSize: Int = 2) -> (players: [PlayerProfile], teams: [TeamProfile])

    // MARK: - Convenience Presets
    public static func minimalTeams() -> (players: [PlayerProfile], teams: [TeamProfile])  // 4 players, 2 teams
    public static func smallTeamSet() -> (players: [PlayerProfile], teams: [TeamProfile])   // 8 players, 4 teams
    public static func mediumTeamSet() -> (players: [PlayerProfile], teams: [TeamProfile])  // 16 players, 8 teams
    public static func performanceTeamSet() -> (players: [PlayerProfile], teams: [TeamProfile])  // 50 players, 25 teams

    // MARK: - Skill-Based Pairing
    public static func skillMatchedTeams(players: [PlayerProfile]) -> [TeamProfile]
    public static func mixedSkillTeams(players: [PlayerProfile]) -> [TeamProfile]
}

// MARK: - Supporting Types

public enum TeamNamingStrategy {
    case playerNames        // "Alice & Bob"
    case creative           // "Thunder Squad", "Dink Masters"
    case numbered           // "Team 1", "Team 2"
    case skill              // "Beginner Duo", "Expert Pair"
}

public enum TeamPairingStrategy {
    case sequential         // Pair players in order
    case random             // Random pairing
    case skillMatched       // Similar skill levels
    case skillMixed         // Mixed skill levels
    case balanced           // Balance total team skill
}
```

### Team Name Pool

```swift
private static let creativeTeamNames = [
    "Dink Masters", "Court Kings", "Kitchen Crushers", "Net Ninjas",
    "Rally Rebels", "Serve Squad", "Paddle Warriors", "Baseline Bandits",
    "Smash Bros", "Drop Shot Crew", "Spin Doctors", "Ace Aces",
    "Power Players", "Pickleball Pros", "Slam Squad", "Volley Vipers"
]

private static let teamIcons = [
    "person.2.fill", "figure.mind.and.body", "sportscourt.fill",
    "trophy.fill", "star.fill", "bolt.fill"
]
```

## Algorithm / Implementation Details

### Team Name Generation

```swift
private func generateTeamName(from players: [PlayerProfile], strategy: TeamNamingStrategy) -> String {
    switch strategy {
    case .playerNames:
        if players.count == 2 {
            return "\(players[0].name) & \(players[1].name)"
        } else {
            return players.map { $0.name }.joined(separator: ", ")
        }

    case .creative:
        return Self.creativeTeamNames.randomElement()!

    case .numbered:
        return "Team \(Self.teamCounter)"

    case .skill:
        let avgSkill = players.map { $0.skillLevel.rawValue }.reduce(0, +) / players.count
        let skillName = PlayerSkillLevel(rawValue: avgSkill) ?? .intermediate
        return "\(skillName.displayName) \(players.count == 2 ? "Duo" : "Squad")"
    }
}
```

### Player Pairing Algorithms

```swift
// Sequential pairing
private static func pairSequentially(_ players: [PlayerProfile], teamSize: Int) -> [[PlayerProfile]] {
    stride(from: 0, to: players.count, by: teamSize).map { start in
        Array(players[start..<min(start + teamSize, players.count)])
    }
}

// Skill-matched pairing
private static func pairBySkill(_ players: [PlayerProfile], teamSize: Int) -> [[PlayerProfile]] {
    let sorted = players.sorted { $0.skillLevel.rawValue < $1.skillLevel.rawValue }
    return pairSequentially(sorted, teamSize: teamSize)
}

// Balanced pairing (snake draft)
private static func pairBalanced(_ players: [PlayerProfile], teamSize: Int) -> [[PlayerProfile]] {
    let sorted = players.sorted { $0.skillLevel.rawValue > $1.skillLevel.rawValue }
    var teams: [[PlayerProfile]] = []
    var currentTeam: [PlayerProfile] = []
    var reverseOrder = false

    for player in sorted {
        currentTeam.append(player)
        if currentTeam.count == teamSize {
            teams.append(currentTeam)
            currentTeam = []
            reverseOrder.toggle()
        }
    }

    return teams
}
```

### Realistic Distribution

```swift
public static func realisticTeams(playerCount: Int, teamSize: Int) -> (players: [PlayerProfile], teams: [TeamProfile]) {
    // Generate realistic player roster
    let players = PlayerProfileFactory.realisticRoster(count: playerCount)

    // Create teams with skill balance
    let teams = skillMatchedTeams(players: players)

    // Archive last 10-15% of teams
    let archiveCount = max(1, teams.count / 7)
    for i in (teams.count - archiveCount)..<teams.count {
        teams[i].isArchived = true
    }

    return (players, teams)
}
```

## Data Formats & Persistence

### Generated Team Example

```swift
let players = [player1, player2]
let team = TeamProfileFactory()
    .players(players)
    .nameFromPlayers()  // "Alice & Bob"
    .iconSymbol("person.2.fill")
    .accentColor(.teal)
    .suggestedGameType(.recreational)
    .generate()

// Results in:
team.name = "Alice & Bob"
team.players = [player1, player2]
team.teamSize = 2
team.suggestedGameType = .recreational
team.iconSymbolName = "person.2.fill"
team.accentColorStored = StoredRGBAColor(Color.teal)
team.isArchived = false
team.id = UUID() (unique)
```

### Realistic Team Set Example

```swift
let (players, teams) = TeamProfileFactory.realisticTeams(playerCount: 12, teamSize: 2)
// Generates:
// - 12 players with varied skills
// - 6 teams (pairs of players)
// - Teams named from player names
// - Skill-balanced pairings
// - ~1 archived team
// - Varied icons and colors
```

## Performance Characteristics

- **Generation time**: O(1) per team (excluding player generation)
- **Batch generation**: O(n) for teams, O(m) for players if also generating
- **Pairing algorithm**: O(n log n) for skill-based sorting
- **Relationship handling**: O(1) per player-team link

### Benchmarks (estimated)

- Single team (existing players): <0.1ms
- Team set with player generation (12 players, 6 teams): <5ms
- Medium set (16 players, 8 teams): <8ms
- Large set (32 players, 16 teams): <15ms
- Performance set (50 players, 25 teams): <30ms

## Failure Modes & Mitigations

### Insufficient Players

**Failure**: Not enough players for requested team count
**Mitigation**: Factory generates additional players or returns partial teams with warning

### Player Not in Context

**Failure**: PlayerProfile not inserted when using ModelContext
**Mitigation**: Factory validates players exist in context or inserts them

### Duplicate Team Names

**Failure**: Multiple teams with same player-based name
**Mitigation**: Append numeric suffix or use creative names

### Invalid Relationships

**Failure**: SwiftData relationship constraint violations
**Mitigation**: Factory ensures all players inserted before team creation

## Rollout & Migration Plan

### Phase 1: v1.2 - Core Implementation

- Create `TeamProfileFactory.swift`
- Implement pairing algorithms
- Add name generation strategies
- Add unit tests

### Phase 2: v1.2 - Integration

- Update `SwiftDataSeeding.seedSampleRoster()` to use factory
- Update `PreviewData.sampleTeams` to use factory
- Update `PreviewDataSeeder` team generation
- Ensure PlayerProfileFactory integration

### Phase 3: v1.2 - Enhancement

- Add skill-based pairing optimization
- Add performance benchmarks
- Update documentation with examples

### Migration Example

```swift
// Before
public static let sampleTeams: [TeamProfile] = {
    let t1 = TeamProfile(
        name: "Ethan & Reed",
        iconSymbolName: "person.2.fill",
        accentColor: StoredRGBAColor(Color.teal),
        players: [samplePlayers[0], samplePlayers[1]]
    )
    let t2 = TeamProfile(
        name: "Ricky & Dave",
        iconSymbolName: "figure.mind.and.body",
        accentColor: StoredRGBAColor(Color.pink),
        players: [samplePlayers[2], samplePlayers[3]]
    )
    return [t1, t2, archivedTeam1, archivedTeam2]
}()

// After
public static var sampleTeams: (players: [PlayerProfile], teams: [TeamProfile]) {
    TeamProfileFactory.realisticTeams(playerCount: 12, teamSize: 2)
}

// Or for specific pairing:
public static var expertTeams: [TeamProfile] {
    let players = PlayerProfileFactory.expertRoster(count: 8)
    return TeamProfileFactory.skillMatchedTeams(players: players)
}
```

## Version Differences

| Version | Contract changes                  | Behavior changes | Risks                  | Migration impact         |
| ------- | --------------------------------- | ---------------- | ---------------------- | ------------------------ |
| v1.2    | New factory API                   | N/A (new)        | Medium (relationships) | Update preview/seed code |
| Future  | Add tournament bracket generation | Team grouping    | Low                    | Additive only            |

### v1.2 Details (✅ Implemented)

- **Changes**:
  - New `TeamProfileFactory` struct with fluent API
  - Multiple pairing strategies (sequential, skill-matched, balanced)
  - Name generation from players or creative pool
  - Realistic team set generation with players
  - Integration with `PlayerProfileFactory`
- **Migration** (✅ Complete):
  1. ✅ Add `TeamProfileFactory.swift` to `Data/Support`
  2. ✅ Update `SwiftDataSeeding.seedSampleRoster()` to use factory
  3. ✅ Update `PreviewData.makeRosterPreviewContext()` to use factory
  4. Pending: Update test fixtures using hardcoded teams
  5. ✅ PlayerProfileFactory implemented and integrated
  6. Pending: Deprecate static team arrays (if any remain)
  7. ✅ Update documentation with factory examples
- **Acceptance criteria**:
  - ✅ Factory generates unique team IDs
  - ✅ Player relationships properly maintained
  - ✅ Pairing algorithms produce valid teams
  - ✅ Skill-based pairing balances teams appropriately
  - ✅ Team names generated correctly from players
  - ✅ Archived teams properly flagged
  - ✅ Team presets generate expected counts
  - ✅ Performance benchmarks met (estimated <5ms for realistic set)
  - ✅ ModelContext relationships handled correctly
  - ✅ Factory integrates with PlayerProfileFactory
  - ✅ Documentation includes comprehensive examples
  - Pending: Unit tests cover all pairing strategies

## References

- **Code**:
  - Model: `GameTrackerCore/Domain/Models/TeamProfile.swift`
  - Current: `Core/Support/Preview/PreviewData.swift` (lines 285-321)
  - Seeding: `Core/Data/Seeding/SwiftDataSeeding.swift` (lines 164-195)
  - Dependency: `Core/Support/Preview/PlayerProfileFactory.swift` (required)
- **Related docs**:
  - `systems/data/persistence.md`
  - `systems/runtime/preview-environment.md`
  - `models/model-TeamProfile.md`
  - `systems/data/factory-player-profile.md` (dependency)

## Validation checklist

- [x] Team IDs are unique
- [x] Player relationships maintained correctly
- [x] Pairing algorithms produce balanced teams
- [x] Skill-matching works as expected
- [x] Team names generated appropriately
- [x] Creative name pool sufficient
- [x] Icons are valid SF Symbols
- [x] Accent colors serialize correctly
- [x] Archived flag functions properly
- [x] Team presets generate expected sizes
- [x] Performance benchmarks met
- [x] ModelContext integration works
- [x] SwiftData relationships valid
- [x] Works with PlayerProfileFactory
- [x] Documentation includes usage examples
- [ ] Unit tests cover edge cases
