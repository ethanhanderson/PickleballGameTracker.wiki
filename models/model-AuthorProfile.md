# AuthorProfile

- Document name: AuthorProfile
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Purpose

- Persist creator attribution for published `GameType` records (display name, avatar/icon, optional bio) and support profile views and deep links

## Schema

| Field           | Type             | Required | Constraints | Description                      | Version |
| --------------- | ---------------- | -------- | ----------- | -------------------------------- | ------- |
| id              | UUID             | yes      | unique      | Primary identifier               | v0.6    |
| displayName     | String           | yes      | nonempty    | Public name                      | v0.6    |
| bio             | String?          | no       | —           | Optional short bio               | v0.6    |
| avatarImageData | Data?            | no       | —           | Optional photo                   | v0.6    |
| iconSymbolName  | String?          | no       | SF Symbol   | Optional symbol fallback         | v0.6    |
| accentColor     | StoredRGBAColor? | no       | —           | Optional accent                  | v0.6    |
| createdDate     | Date             | yes      | —           | Created timestamp                | v0.6    |
| lastModified    | Date             | yes      | —           | Last update timestamp            | v0.6    |
| totalPlays      | Int              | no       | >= 0        | Denormalized count of type plays | v0.6    |

## Relationships

- Authored `GameType` records reference `authorId`

## Indexes & Queries

- Index on `displayName` for quick lookups
- Fetch authored public types by `authorId`

## Invariants & Validation Rules

- `displayName` must be nonempty; avoid PII beyond provided fields
- `totalPlays` is derived; updated by storage-side aggregation

## Serialization

- SwiftData `@Model`; visuals stored as data; value types `Codable`/`Sendable`

## Migrations

- Add optional fields over time; maintain stable IDs

## Sample Instances

```swift
let author = AuthorProfile(displayName: "Alex")
```

## Projections / DTOs

- Compact summaries for headers (id, displayName, avatar/icon, counts)

## Persistence & Lifecycle

- Created on first publish; edited via publish flow; cached for profile views

## Access Patterns & Performance

- Cache summaries; paginate authored types

## Version Differences

| Version | Schema changes | Defaults | Backfill | Migration impact |
| ------- | -------------- | -------- | -------- | ---------------- |
| v0.6    | Initial fields | N/A      | N/A      | None             |
| v1.0    | Stabilized     | N/A      | N/A      | None             |

### v0.6 Details

- Changes: baseline profile fields, author linkage to types

### v1.0 Details

- Changes: documentation, totals derived via aggregation

## References

- Code: Core models/services (author service), feature views
- Related docs: [[../features/author-profiles]], [[model-ValueAndDTOs]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
