# GameSummary

- Document name: GameSummary
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Purpose

- Persist lightweight KPIs for completed games to power history lists and stats

## Schema

| Field             | Type         | Required | Constraints | Description          | Version |
| ----------------- | ------------ | -------- | ----------- | -------------------- | ------- |
| gameId            | UUID         | yes      | unique      | References `Game.id` | v0.3    |
| gameTypeId        | String       | yes      | —           | Associated game type | v0.3    |
| completedDate     | Date         | yes      | —           | Completion timestamp | v0.3    |
| winningTeam       | Int          | yes      | 1..2        | Winner index         | v0.3    |
| pointDifferential | Int          | yes      | >= 0        | Score spread         | v0.3    |
| duration          | TimeInterval | no       | >= 0        | Elapsed seconds      | v0.3    |
| totalRallies      | Int          | no       | >= 0        | Rally count          | v0.3    |

## Relationships

- Projection only; no outbound relations

## Indexes & Queries

- Default sort by `completedDate` desc for history lists

## Invariants & Validation Rules

- One `GameSummary` per completed `Game`

## Serialization

- SwiftData `@Model`; minimal fields for list rendering

## Migrations

- Add KPIs as needed; keep existing fields stable

## Sample Instances

```swift
let summary = GameSummary(gameId: game.id, completedDate: Date(), winningTeam: 1, pointDifferential: 2)
```

## Projections / DTOs

- Used solely for list views; detail hydrates `Game`

## Persistence & Lifecycle

- Created on completion in `GameStore`/storage; updated on edits affecting KPIs

## Access Patterns & Performance

- Query summaries for list; fetch full game only on selection

## Version Differences

| Version | Schema changes    | Defaults | Backfill             | Migration impact |
| ------- | ----------------- | -------- | -------------------- | ---------------- |
| v0.3    | Initial fields    | N/A      | N/A                  | None             |
| v0.6    | Add duration      | 0        | Backfill from events | Low              |
| v1.0    | Stabilized fields | N/A      | N/A                  | None             |

### v0.3 Details

- Changes: projection introduced

### v0.6 Details

- Changes: added duration KPI

### v1.0 Details

- Changes: documentation consolidation

## References

- Code: Core storage/store; history feature
- Related docs: [[../features/history]], [[model-Game]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
