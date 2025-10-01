# LiveGameSession

- Document name: LiveGameSession
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: draft
- Version: v0.6

## Purpose

- Persist ephemeral session state for an in‑progress game (e.g., timer elapsed, pause/resume markers) to improve resilience across app suspends

## Schema

| Field         | Type         | Required | Constraints | Description                 | Version |
| ------------- | ------------ | -------- | ----------- | --------------------------- | ------- |
| id            | UUID         | yes      | unique      | Primary identifier          | v0.6    |
| gameId        | UUID         | yes      | foreign key | Owning `Game.id`            | v0.6    |
| startedAt     | Date         | yes      | —           | Session start time          | v0.6    |
| lastResumedAt | Date?        | no       | —           | Last resume timestamp       | v0.6    |
| elapsed       | TimeInterval | yes      | >= 0        | Accumulated elapsed seconds | v0.6    |
| isRunning     | Bool         | yes      | —           | Timer running flag          | v0.6    |

## Relationships

- Belongs to `Game`

## Indexes & Queries

- Fetch by `gameId` to restore timers

## Invariants & Validation Rules

- Elapsed time must be monotonic; guard increments on pause/resume

## Serialization

- SwiftData `@Model`; simple numeric timestamps; no heavy payloads

## Migrations

- Optional fields added over time; stable contract maintained

## Sample Instances

```swift
let session = LiveGameSession(gameId: game.id, startedAt: .now, elapsed: 0, isRunning: false)
```

## Projections / DTOs

- None; consumed by live manager and UI only

## Persistence & Lifecycle

- Created on game start; updated on timer ticks/pause/resume; removed on completion

## Access Patterns & Performance

- Keep writes infrequent (debounced); derive display string in UI

## Version Differences

| Version | Schema changes | Defaults | Backfill | Migration impact |
| ------- | -------------- | -------- | -------- | ---------------- |
| v0.6    | Initial fields | N/A      | N/A      | None             |
| v1.0    | Stabilized     | N/A      | N/A      | None             |

### v0.6 Details

- Changes: session persistence for resilience

### v1.0 Details

- Changes: documentation and guardrails

## References

- Code: Live manager; timer utilities; storage
- Related docs: [[../features/live-game]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
