# GameTypePreset

- Document name: GameTypePreset
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Purpose

- Persist reusable starting configurations (game type + optional preselected teams and notes)

## Schema

| Field        | Type         | Required | Constraints | Description            | Version |
| ------------ | ------------ | -------- | ----------- | ---------------------- | ------- |
| id           | UUID         | yes      | unique      | Primary identifier     | v0.3    |
| name         | String       | yes      | nonempty    | Preset display name    | v0.3    |
| notes        | String?      | no       | —           | Freeform notes         | v0.3    |
| isArchived   | Bool         | yes      | —           | Archive visibility     | v0.3    |
| gameTypeRaw  | String       | yes      | —           | Backing for `gameType` | v0.3    |
| team1        | TeamProfile? | no       | —           | Optional first team    | v0.3    |
| team2        | TeamProfile? | no       | —           | Optional second team   | v0.3    |
| createdDate  | Date         | yes      | —           | Created timestamp      | v0.3    |
| lastModified | Date         | yes      | —           | Last update timestamp  | v0.3    |

## Relationships

- `team1`, `team2` to `TeamProfile`

## Indexes & Queries

- Sort by `lastModified` desc for recent presets

## Invariants & Validation Rules

- `name` must be nonempty; teams optional; `gameTypeRaw` must map to a known type
- If a game type allows multiple team sizes, the preset may capture an intended `teamSize` (singles or doubles) to streamline creation; when absent, the user selects team size at start.

## Serialization

- SwiftData `@Model`; `gameType` bridged via computed property

## Migrations

- Add additional fields as needed; defaults preserve behavior

## Sample Instances

```swift
let preset = GameTypePreset(name: "Doubles 11", gameTypeRaw: GameType.doubles.rawValue)
```

## Projections / DTOs

- N/A

## Persistence & Lifecycle

- CRUD via roster and game start flows; archive/restore to manage catalog

## Access Patterns & Performance

- Cache resolved `gameType` lazily as needed

## Version Differences

| Version | Schema changes    | Defaults | Backfill | Migration impact |
| ------- | ----------------- | -------- | -------- | ---------------- |
| v0.3    | Baseline fields   | N/A      | N/A      | None             |
| v0.6    | Add notes         | nil      | N/A      | None             |
| v1.0    | Stabilized fields | N/A      | N/A      | None             |

### v0.3 Details

- Changes: baseline fields and relationships

### v0.6 Details

- Changes: notes added

### v1.0 Details

- Changes: documentation consolidation

## References

- Code: Core models/services; start flows
- Related docs: [[../features/player-team-management]], [[../features/games]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
