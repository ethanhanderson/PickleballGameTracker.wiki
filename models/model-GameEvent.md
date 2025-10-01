# GameEvent

- Document name: GameEvent
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Purpose

- Persist per‑game event rows for auditability and statistics derivation (e.g., scoring, faults, pauses, resume, side switches)

## Schema

| Field       | Type   | Required | Constraints | Description                         | Version |
| ----------- | ------ | -------- | ----------- | ----------------------------------- | ------- |
| id          | UUID   | yes      | unique      | Event identifier                    | v0.6    |
| gameId      | UUID   | yes      | foreign key | Owning `Game.id`                    | v0.6    |
| timestamp   | Date   | yes      | —           | Occurrence time                     | v0.6    |
| kind        | enum   | yes      | —           | Event kind (score, fault, pause, …) | v0.6    |
| payload     | struct | no       | —           | Small typed payload (team, value)   | v0.6    |
| actorTeam   | Int?   | no       | 1..2        | Team involved (if applicable)       | v0.6    |
| actorPlayer | UUID?  | no       | —           | Player id (if applicable)           | v0.6    |

## Relationships

- Belongs to `Game`

## Indexes & Queries

- Composite index on `(gameId, timestamp)` for chronological queries
- Query recent N events to implement undo/redo logic

## Invariants & Validation Rules

- Event order defines derivations; payloads are minimal and typed; no large blobs

## Serialization

- SwiftData `@Model`; `kind` as enum, `payload` as small codable value

## Migrations

- Expand `kind` cases carefully; keep payload format versioned if needed

## Sample Instances

```swift
let e = GameEvent(gameId: game.id, timestamp: .now, kind: .score(team: 1))
```

## Projections / DTOs

- Aggregator consumes streams for KPIs; history remains summary‑first

## Persistence & Lifecycle

- Appends during live play via managers; pruned/compacted per policy

## Access Patterns & Performance

- Use bounded fetch descriptors; avoid scanning all events for summaries once KPIs are precomputed

## Version Differences

| Version | Schema changes | Defaults | Backfill | Migration impact |
| ------- | -------------- | -------- | -------- | ---------------- |
| v0.6    | Initial fields | N/A      | N/A      | None             |
| v1.0    | Stabilized     | N/A      | N/A      | None             |

### v0.6 Details

- Changes: baseline event model to support KPIs

### v1.0 Details

- Changes: documentation; compaction policy hooks

## References

- Code: Core domain models; live manager and storage
- Related docs: [[../features/live-game]], [[../features/statistics]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
