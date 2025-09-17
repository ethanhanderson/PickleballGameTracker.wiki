# History Feature

- **Document name**: History Feature
- **Category**: features
- **Area**: cross-cutting (iOS, SharedGameCore)

## Summary

- **Purpose**: Describe game history list/detail and summary insights on iOS.
- **Scope**: Completed games browsing and details; excludes active gameplay and search.
- **Outcome**: Readers understand how history data is presented and loaded.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS engineering
- **Last updated**: 2025-09-17
- **Status**: draft
- **Version**: v0.3 baseline

## Architecture Context

- **Layer**: presentation with data from repositories/storage
- **Entry points**: `GameHistoryView`
- **Dependencies**: `SharedGameCore`, `DesignSystem`
- **Data flow (v0.5)**: UI reads `GameSummary` via `@Query` sorted by `completedDate` (desc), then hydrates full `Game` for display when needed. Archived games are excluded when hydrating. Event history (`Game.events`) is available for detail screens when needed.

## Responsibilities

- **Core responsibilities**:
  - Present completed games with grouping and insights
  - Show game detail with final scores and metadata
  - Respect archive visibility: archived games are excluded from default history hydration
- **Non-goals**:
  - Editing completed games beyond deletion

## Structure & Key Types

- **Primary types**: `GameHistoryView`, components (`GameHistoryContent`, `GameHistoryGroupedList`, `GameHistoryRow`, `GameHistorySummary`, `GameInsightsCard`), `CompletedGameDetailView`
- **File locations**: `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/History/*`
- **Initialization**: Uses `@Environment(\.modelContext)` and `@Query` for summaries; hydrates via `FetchDescriptor<Game>`

## Data & Persistence

- **Models**: `GameSummary` for listing; `Game` for detail
- **Container**: Provided at app root
- **Storage**: Summaries maintained on completion; lists read summaries via `@Query`

## Previews

- Use `PreviewDataSeeder.container()` and `.emptyContainer()` for with/empty state previews

## Systems Integration

- **Logging**: Selection and navigation events
- **Sync**: Not applicable in v0.3
- **Haptics**: Optional feedback on selection

## Validation checklist (must meet for acceptance)

- Summaries are queried via `@Query` sorted by `completedDate` (desc)
- Hydration fetches `Game` by `gameId` and excludes archived games
- Archive screen lists archived games separately
- Preview stability guardrails followed
