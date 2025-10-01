# TeamProfile

- Document name: TeamProfile
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Purpose

- Persist team identities composed of players and optional visual identity

## Schema

| Field                | Type             | Required | Constraints | Description              | Version |
| -------------------- | ---------------- | -------- | ----------- | ------------------------ | ------- |
| id                   | UUID             | yes      | unique      | Primary identifier       | v0.3    |
| name                 | String           | yes      | nonempty    | Team display name        | v0.3    |
| notes                | String?          | no       | —           | Freeform notes           | v0.3    |
| isArchived           | Bool             | yes      | —           | Archive visibility       | v0.3    |
| avatarImageData      | Data?            | no       | —           | Optional photo           | v0.3    |
| iconSymbolName       | String?          | no       | SF Symbol   | Optional symbol fallback | v0.3    |
| accentColor          | StoredRGBAColor? | no       | —           | Optional accent          | v0.3    |
| suggestedGameTypeRaw | String?          | no       | —           | Raw type backing         | v0.3    |
| createdDate          | Date             | yes      | —           | Created timestamp        | v0.3    |
| lastModified         | Date             | yes      | —           | Last update timestamp    | v0.3    |

## Relationships

- `players: [PlayerProfile]`

## Indexes & Queries

- Query by name and size for suggestions

## Invariants & Validation Rules

- `name` must be nonempty; player list may be empty but is typically >= 1

## Serialization

- SwiftData `@Model`; visuals persisted as raw data; enums `Codable`/`Sendable`

## Migrations

- Forward‑compatible with optional fields; raw type bridges computed `suggestedGameType`

## Sample Instances

```swift
let team = TeamProfile(name: "Aces")
```

## Projections / DTOs

- N/A

## Persistence & Lifecycle

- CRUD via `PlayerTeamManager`; storage via `SwiftDataStorage`

## Access Patterns & Performance

- Keep avatars light; cache thumbnails

## Version Differences

| Version | Schema changes     | Defaults | Backfill | Migration impact |
| ------- | ------------------ | -------- | -------- | ---------------- |
| v0.3    | Baseline fields    | N/A      | N/A      | None             |
| v0.6    | Add suggested type | nil      | N/A      | None             |
| v1.0    | Stabilized fields  | N/A      | N/A      | None             |

### v0.3 Details

- Changes: baseline identity and relationships

### v0.6 Details

- Changes: suggested type backing field

### v1.0 Details

- Changes: documentation consolidation

## References

- Code: Core models/services; roster feature views
- Related docs: [[model-PlayerProfile]], [[../systems/ux/avatar-view]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
