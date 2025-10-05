# Game

- Document name: Game
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Purpose

- Persist active and completed games including scoring, rules, serving state, and metadata

## Schema

| Field                  | Type           | Required | Constraints | Description                      | Version |
| ---------------------- | -------------- | -------- | ----------- | -------------------------------- | ------- |
| id                     | UUID           | yes      | unique      | Primary identifier               | v0.3    |
| gameType               | enum           | yes      | valid value | High-level type for rule presets | v0.3    |
| gameVariation          | GameVariation? | no       | reference   | Applied ruleset variation        | v0.3    |
| score1                 | Int            | yes      | >= 0        | Score for team/player 1          | v0.3    |
| score2                 | Int            | yes      | >= 0        | Score for team/player 2          | v0.3    |
| isCompleted            | Bool           | yes      | —           | Completion flag                  | v0.3    |
| isArchived             | Bool           | yes      | —           | Archive visibility flag          | v0.3    |
| createdDate            | Date           | yes      | —           | Created timestamp                | v0.3    |
| completedDate          | Date?          | no       | —           | Completed timestamp              | v0.3    |
| lastModified           | Date           | yes      | —           | Last update timestamp            | v0.3    |
| duration               | TimeInterval   | no       | >= 0        | Elapsed seconds                  | v0.3    |
| currentServer          | Int            | no       | 1..2        | Serving side/team index          | v0.3    |
| serverNumber           | Int            | no       | 1..2        | First/second server within team  | v0.3    |
| serverPosition         | enum           | no       | —           | Left/right court position        | v0.3    |
| sideOfCourt            | enum           | no       | —           | Current side of court            | v0.3    |
| isFirstServiceSequence | Bool           | no       | —           | Initial service sequence flag    | v0.3    |
| winningScore           | Int            | no       | >= 0        | Target score (if applicable)     | v0.3    |
| winByTwo               | Bool           | no       | —           | Win-by-2 rule                    | v0.3    |
| kitchenRule            | Bool           | no       | —           | Kitchen rule enabled             | v0.3    |
| doubleBounceRule       | Bool           | no       | —           | Double-bounce rule enabled       | v0.3    |
| notes                  | String?        | no       | —           | User-entered notes               | v0.3    |
| totalRallies           | Int            | no       | >= 0        | Total rally count                | v0.3    |
| participantMode        | enum           | yes      | valid value | How participants are stored      | v1.0    |
| side1PlayerIds         | [UUID]         | no       | —           | Player IDs for side 1            | v1.0    |
| side2PlayerIds         | [UUID]         | no       | —           | Player IDs for side 2            | v1.0    |
| side1TeamId            | UUID?          | no       | —           | Team ID for side 1               | v1.0    |
| side2TeamId            | UUID?          | no       | —           | Team ID for side 2               | v1.0    |

## Relationships

- Optional `GameVariation` reference for rules configuration
- Participant tracking via UUID references to `PlayerProfile` and `TeamProfile`
- Archived participants remain accessible; deleted participants show as read-only snapshots

## Indexes & Queries

- Fetch by `id` for detail hydration from history
- Sort by `completedDate` for history views

## Invariants & Validation Rules

- Score updates only when `gameState == .playing`
- Serving changes only allowed when paused or by validated flows

### Serving Logic

The `nextServer` computed property determines serve state after scoring:

- **Singles**: When a point is scored, the serve stays with the scoring player. Only the server position flips based on total score. The serve only changes when explicitly set via the UI (tapping the top card) or through service-affecting events.
- **Doubles**: When the serving team scores, the server stays the same but switches positions. The serve changes to the partner or other team only through service faults or explicit UI actions.
- **Position calculation**: `serverPosition` is determined by total score: even = right, odd = left
- **Side switching**: Follows variation rules or default pickleball rules (at score sum of 6)

### Game initialization inputs (from creation flow)

- `gameType` determines base rules and visuals
- `effectiveTeamSize` is derived from the selection (singles or doubles) and must be consistent with `gameType` allowances
- Roster inputs: selected `PlayerProfile` or `TeamProfile` identities for each side are captured at start and referenced via relationships or embedded identifiers (implementation-specific)

## Serialization

- SwiftData `@Model` class; DTOs used for sync where needed

## Migrations

- Forward‑compatible fields with defaults; add fields under new versions

## Sample Instances

```swift
let game = Game(gameType: .recreational)
```

## Projections / DTOs

- `GameSummary` used for history list projection

## Persistence & Lifecycle

- All mutations via `LiveGameStateManager` → `SwiftDataGameManager` → `SwiftDataStorage`
- New game creation uses a configuration contract that includes `gameType`, team size (singles/doubles), and participants (players/teams)

## Access Patterns & Performance

- Hydrate details on demand; keep history list light via summaries

## Version Differences

| Version | Schema changes         | Defaults | Backfill             | Migration impact |
| ------- | ---------------------- | -------- | -------------------- | ---------------- |
| v0.3    | Baseline fields        | N/A      | N/A                  | None             |
| v0.6    | Add summary projection | N/A      | Summaries backfilled | None             |
| v1.0    | Stabilized fields      | N/A      | N/A                  | None             |

### v0.3 Details

- Changes: baseline fields and variation reference
- Acceptance criteria: CRUD and history hydration

### v0.6 Details

- Changes: summary projection path on completion
- Acceptance criteria: `GameSummary` written on complete

### v1.0 Details

- Changes: strict concurrency adherence; manager-only mutations
- Acceptance criteria: zero concurrency warnings

## References

- Code: Core models and managers; history/live game features
- Related docs: [[model-GameSummary]], [[../features/history]], [[../features/live-game]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
