# GameVariation

- Document name: GameVariation
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Purpose

- Persist rule and format customizations for games (team size, scoring, side-switching, etc.)

## Schema

| Field              | Type   | Required | Constraints | Description                     | Version |
| ------------------ | ------ | -------- | ----------- | ------------------------------- | ------- |
| id                 | UUID   | yes      | unique      | Primary identifier              | v0.3    |
| name               | String | yes      | nonempty    | Variation name                  | v0.3    |
| gameType           | enum   | yes      | —           | Associated game type            | v0.3    |
| team configuration | struct | yes      | bounds      | Players per side, singles/teams | v0.3    |
| scoringType        | enum   | yes      | —           | Rally/traditional, to N         | v0.3    |
| servingRotation    | enum   | yes      | —           | Singles/teams rotation style    | v0.3    |
| sideSwitchingRule  | enum   | no       | —           | When sides switch               | v0.3    |
| flags              | struct | no       | —           | `isDefault`, `isCustom`, etc.   | v0.3    |
| metadata           | struct | no       | —           | Tags and notes                  | v0.3    |

## Relationships

- Referenced by `Game`

## Indexes & Queries

- Query by `gameType` and `name`; used to seed creation UIs

## Invariants & Validation Rules

- Validate team size bounds; enforce scoring/serve rule constraints

## Serialization

- SwiftData `@Model`; enums/value types `Codable`/`Sendable`

## Migrations

- Add new flags/options under new versions

## Sample Instances

```swift
let variation = GameVariation(name: "Doubles 11", gameType: .doubles, scoringType: .to(11), servingRotation: .teams)
```

## Projections / DTOs

- N/A

## Persistence & Lifecycle

- Created/edited in authoring; applied to `Game` on creation

## Access Patterns & Performance

- Precompute display strings for rules; avoid heavy logic in views

## Version Differences

| Version | Schema changes    | Defaults | Backfill | Migration impact |
| ------- | ----------------- | -------- | -------- | ---------------- |
| v0.3    | Baseline fields   | N/A      | N/A      | None             |
| v0.6    | Add tags/metadata | nil      | N/A      | None             |
| v1.0    | Stabilized fields | N/A      | N/A      | None             |

### v0.3 Details

- Changes: baseline rules

### v0.6 Details

- Changes: tags/metadata

### v1.0 Details

- Changes: documentation consolidation

## References

- Code: Core models; variation renderers in features
- Related docs: [[../features/variations]], [[model-Game]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
