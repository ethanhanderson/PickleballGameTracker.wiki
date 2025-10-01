# Value and DTO Types (Non-persisted)

- Document name: Value and DTO Types
- Category: model
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-29
- Status: active
- Version: v1.0

## Purpose

- Enumerate value semantics types and DTOs used alongside SwiftData models

## Value/Enum Types (not SwiftData)

- `GameType`: enum (Codable, Hashable, Sendable) — categorizes game scenarios and UI tokens
- `ServerPosition`, `SideOfCourt`, `GameState`: enums (Codable, Sendable) — serving/state enums for `Game`
- `ScoringType`, `ServingRotation`, `SideSwitchingRule`: enums (Codable, Sendable) — rules for `GameVariation`
- `PlayerSkillLevel`, `PlayerHandedness`: enums (Codable, Sendable) — preferences for `PlayerProfile`

### StoredRGBAColor (Codable, Sendable)

- **Purpose**: UI-agnostic color value for persistence and DTOs.
- **Shape**: sRGB components in `0...1` — `red`, `green`, `blue`, `alpha`.
- **Why**: SwiftUI `Color` is not `Codable`; SwiftData persists primitives/Codable values. This avoids UIKit coupling and keeps models portable.
- **Usage**:
  - Models: `accentColor: StoredRGBAColor?` in `PlayerProfile`/`TeamProfile`
  - UI: compute `Color` via `stored.swiftUIColor`
  - Migrations: stable across platforms; serialized in backups/DTOs

#### Conversion guidance

- When constructing from UI, normalize to sRGB before capturing components.
- When rendering, prefer system roles in views; only use stored accent where user-chosen color is intended.

## DTOs (not SwiftData)

- `ActiveGameStateDTO`: struct (Codable, Sendable) — sync payload for active game
- `HistoryGameDTO`: struct (Codable, Sendable) — compact history payload for sync
- `SyncMessage`, `SyncMessageType`: enums (Codable, Sendable) — transport wrappers for sync

## Persistence & Usage

- These types are stored as fields of SwiftData models when needed (e.g., raw values), or used for serialization.
- They must remain `Sendable` and `Codable` to satisfy concurrency and sync requirements.

## Version Differences

| Version | Schema changes    | Defaults | Backfill | Migration impact |
| ------- | ----------------- | -------- | -------- | ---------------- |
| v0.3    | Initial set       | N/A      | N/A      | None             |
| v0.6    | Add DTOs for sync | nil      | N/A      | Low              |
| v1.0    | Stabilized shapes | N/A      | N/A      | None             |

### v1.0 Details

- Changes: aligned to model template; clarified persistence/usage

## Validation checklist

- No UI logic embedded; types remain platform-agnostic
- Conformances: `Codable`, `Sendable` where required
- Tests updated if payload shapes change
