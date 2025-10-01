# GameSummary Model (SwiftData)

- Document name: GameSummary Model
- Category: systems/data
- Model: `GameSummary`
- Persistence: SwiftData `@Model`
- App versions: iOS/watchOS v0.3+
- Status: draft

## Summary

- Purpose: Persist lightweight KPIs for completed games to power history lists and stats.
- Scope: Attributes, usage, write-path on game completion, and history integration.

## Structure

- Type: `@Model public final class GameSummary`
- Identity: `@Attribute(.unique) gameId: UUID`
- Attributes: `gameTypeId`, `completedDate`, KPIs (`winningTeam`, `pointDifferential`, `duration`, `totalRallies`)
- Relationships: none (projection table)

## Persistence & Usage

- Write: Created by repositories/storage when a `Game` is completed (see `GameStore.complete(_)` and storage save flow)
- Read: Queried for history lists using `@Query(sort: [SortDescriptor(\.completedDate, order: .reverse)])`
- Hydration: On selection, the UI fetches the full `Game` by `gameId` and displays detail

## Versioning

- v0.3: initial summary projection for completed games; local-only store

## Validation checklist

- Summary is created/updated on game completion
- History lists use `GameSummary` for listing and hydrate `Game` on drill‑in
- Tests cover summary creation and query/hydration paths
