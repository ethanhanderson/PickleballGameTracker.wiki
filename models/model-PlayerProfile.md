# PlayerProfile

- Document name: PlayerProfile
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Purpose

- Persist player identities and preferences for team assembly and statistics
- Support guest players for quick game setup without full profile creation

## Schema

| Field           | Type             | Required | Constraints | Description              | Version |
| --------------- | ---------------- | -------- | ----------- | ------------------------ | ------- |
| id              | UUID             | yes      | unique      | Primary identifier       | v0.3    |
| name            | String           | yes      | nonempty    | Display name             | v0.3    |
| notes           | String?          | no       | —           | Freeform notes           | v0.3    |
| isArchived      | Bool             | yes      | —           | Archive visibility       | v0.3    |
| isGuest         | Bool             | yes      | —           | Temporary player flag    | v1.1    |
| avatarImageData | Data?            | no       | —           | Optional photo           | v0.3    |
| iconSymbolName  | String?          | no       | SF Symbol   | Optional symbol fallback | v0.3    |
| accentColor     | StoredRGBAColor? | no       | —           | Optional accent          | v0.3    |
| skillLevel      | enum             | no       | —           | PlayerSkillLevel         | v0.3    |
| preferredHand   | enum             | no       | —           | PlayerHandedness         | v0.3    |
| createdDate     | Date             | yes      | —           | Created timestamp        | v0.3    |
| lastModified    | Date             | yes      | —           | Last update timestamp    | v0.3    |

## Relationships

- Member of `TeamProfile.players`

## Indexes & Queries

- Filter out archived by default in pickers

## Invariants & Validation Rules

- `name` must be nonempty; visuals are optional

## Serialization

- SwiftData `@Model`; visuals persisted as raw data; enums `Codable`/`Sendable`

## Migrations

- Forward‑compatible with optional fields; add columns with defaults

## Sample Instances

```swift
let player = PlayerProfile(name: "Casey")
```

## Projections / DTOs

- N/A

## Persistence & Lifecycle

- CRUD via `PlayerTeamManager`; storage via `SwiftDataStorage`
- Guest players created via `createGuestPlayer()` with `isGuest = true`
- Guests persist permanently for game history but excluded from roster queries
- Conversion to full player via `convertGuestToPlayer()` or IdentityEditorView

## Access Patterns & Performance

- Use lightweight listings; lazy thumbnails

## Version Differences

| Version | Schema changes    | Defaults | Backfill | Migration impact |
| ------- | ----------------- | -------- | -------- | ---------------- |
| v0.3    | Baseline fields   | N/A      | N/A      | None             |
| v0.6    | Add accent color  | nil      | N/A      | None             |
| v1.0    | Stabilized fields | N/A      | N/A      | None             |
| v1.1    | Add isGuest flag  | false    | false    | None             |

### v0.3 Details

- Changes: baseline identity/preferences

### v0.6 Details

- Changes: optional accent color

### v1.0 Details

- Changes: documentation consolidation

### v1.1 Details

- Changes: add `isGuest` field for guest player support
- Guest players are created with minimal profile data for quick game setup
- Guests are excluded from roster queries but appear in game history
- Guests can be converted to full players via IdentityEditorView
- Guest players always display with green color in all UI contexts (overrides accent color)

## References

- Code: Core models/services; roster feature views
- Related docs: [[model-TeamProfile]], [[../systems/ux/avatar-view]]

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
