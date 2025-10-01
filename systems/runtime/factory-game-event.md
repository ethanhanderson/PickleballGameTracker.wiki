# Game Event Factory

- Document name: Game Event Factory
- Category: technical-detail
- Area: runtime
- Audience & Owners: Core engineers, test engineers
- Last updated: 2025-09-29
- Status: draft
- Version: v1.3 (planned)

## Problem Statement

Game events are currently generated via `attachRandomEvents()` in PreviewData, which:

- **Lacks narrative flow**: Events don't form realistic rally sequences
- **No timing correlation**: Time between events is uniformly random
- **Limited scenarios**: Cannot easily create specific event patterns
- **Testing challenges**: Difficult to test event-driven UI behavior
- **No replay generation**: Cannot create realistic game replays

## Constraints & Assumptions

### Model Constraints (from `GameEvent.swift`)

- `eventType`: One of 17 enum cases (scoring, serving, court, player, administrative)
- `timestamp`: TimeInterval relative to game start
- `teamAffected`: Optional Int (1 or 2)
- `description`: Optional String
- `scoreAfterEvent`: Optional String snapshot

### Realistic Patterns

- **Rally structure**: Service → exchanges → rally end
- **Event spacing**: 5-45 seconds between events (varies by type)
- **Event sequences**: Logical progressions (serve → fault → side out)
- **Team attribution**: Some events specific to teams, others global
- **Administrative timing**: Pauses, timeouts at logical game moments
- **Score correlation**: Events should correlate with score changes

## API Contracts / Specifications

### Core API

```swift
@MainActor
public struct GameEventFactory {
    public init(forGame game: Game)

    // MARK: - Event Configuration
    public func eventType(_ type: GameEventType) -> Self
    public func timestamp(_ time: TimeInterval) -> Self
    public func teamAffected(_ team: Int?) -> Self
    public func description(_ text: String) -> Self

    // MARK: - Generation
    public func generate() -> GameEvent

    // MARK: - Batch Generation
    public func generateSequence(count: Int, startTime: TimeInterval = 0, spacing: ClosedRange<TimeInterval> = 5...45) -> [GameEvent]

    // MARK: - Rally Generation
    public static func createRally(startTime: TimeInterval, duration: TimeInterval, winner: Int) -> [GameEvent]
    public static func createServiceSequence(startTime: TimeInterval) -> [GameEvent]

    // MARK: - Game Narrative
    public static func createRealisticGameNarrative(for game: Game, targetDuration: TimeInterval) -> [GameEvent]
    public static func populateGameWithEvents(_ game: Game, eventCount: Int) -> Game
}
```

### Rally Structure Example

```swift
// A rally consists of:
// 1. Service attempt
// 2. 0-3 exchanges (ball hit net, out of bounds, etc.)
// 3. Rally end (score or fault)
// 4. Optional administrative event (side change, timeout)

public static func createRally(startTime: TimeInterval, duration: TimeInterval, winner: Int) -> [GameEvent] {
    var events: [GameEvent] = []
    var currentTime = startTime

    // Service
    events.append(GameEvent(type: .serveChange, timestamp: currentTime))
    currentTime += Double.random(in: 3...8)

    // Exchanges (0-3)
    let exchangeCount = Int.random(in: 0...3)
    for _ in 0..<exchangeCount {
        let eventType = [.ballHitNet, .ballOutOfBounds, .kitchenViolation].randomElement()!
        events.append(GameEvent(type: eventType, timestamp: currentTime, teamAffected: Int.random(in: 1...2)))
        currentTime += Double.random(in: 5...15)
    }

    // Rally end
    events.append(GameEvent(type: .playerScored, timestamp: currentTime, teamAffected: winner))

    return events
}
```

## Algorithm / Implementation Details

### Narrative Generation

1. Calculate expected rally count from scores
2. Distribute rallies across time duration
3. Generate rally sequences with logical flow
4. Insert administrative events at score milestones
5. Add variety with random faults and violations

### Event Spacing

- Service events: 3-8 seconds
- Exchange events: 5-15 seconds per hit
- Score events: Immediate after rally end
- Timeouts: 30-60 seconds duration
- Side changes: At specific score thresholds

## Version Differences

| Version | Changes                                         |
| ------- | ----------------------------------------------- |
| v1.3    | New factory with rally and narrative generation |

### v1.3 Details (Planned)

- **Changes**: Structured rally generation, narrative flow, realistic timing
- **Migration**: Replace `attachRandomEvents()` with factory
- **Acceptance**: Rallies follow logical flow, timing is realistic, game narrative coherent

## References

- Model: `GameTrackerCore/Domain/Models/GameEvent.swift`
- Current: `PreviewData.attachRandomEvents()` (lines 712-762)
- Related: `systems/runtime/factory-active-game.md`, `models/model-GameEvent.md`
