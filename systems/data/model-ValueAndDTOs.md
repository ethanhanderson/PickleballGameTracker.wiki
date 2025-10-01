# Value Types and DTOs

- Document name: Value Types and DTOs
- Category: system
- Area: data
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Summary

- Purpose: Catalog non-persisted value/enum types and wire DTOs used for sync/backup.
- Scope: Codable/Sendable value types; versioning notes for DTOs.

## Value/Enum Types (Codable, Sendable)

- GameType
- GameState
- ServerPosition
- SideOfCourt
- ScoringType
- ServingRotation
- SideSwitchingRule
- PlayerSkillLevel
- PlayerHandedness

Guidelines:

- Keep platform-agnostic; no SwiftUI imports.
- Prefer explicit raw values when stability matters.
- Enforce `Sendable` conformance; no `@unchecked Sendable` unless justified.

## DTOs (Codable, Sendable)

- ActiveGameStateDTO: minimal live state for sync.
- HistoryGameDTO: completed game snapshot for backup/export.
- SyncMessage / SyncMessageType: device-to-device message envelope and routing.

Versioning:

- Additive evolution preferred; preserve backward compatibility.
- Include `schemaVersion` when breaking changes are possible.

## References

- Related: [[systems/data/persistence]], [[systems/data/storage]], [[systems/runtime/sync]]
- Code: `Core/Domain/Values/**`, `Core/Domain/DTO/**`

## Validation checklist

- All value/enum types are `Codable` and `Sendable`
- DTOs have documented fields and versioning strategy
