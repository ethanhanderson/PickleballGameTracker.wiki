# History (Feature)

- Document name: History
- Category: feature
- Area: iOS
- Audience & Owners: engineers; iOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Summary

- Purpose: Game history list/detail and summary insights on iOS
- Scope: Completed games browsing and details; excludes active gameplay and search
- Outcome: How history data is presented and loaded

## User Stories & Flows (Feature)

- Browse completed games grouped by date
- Open completed game details; navigate to statistics
- Manage archival and deletion from detail

### Projection & Drill‑in (from Core)

- Projection on completion: `GameSummary` is written only when a game is completed by `SwiftDataGameManager`.
- History lists: Query `GameSummary` for fast listing; avoid hydrating full `Game` for list performance.
- Drill‑in: Detail hydrates `Game` by id on demand for full information.

## UI & Interaction Model

- Entry: `GameHistoryView`
- Navigation: list → detail; separate Archive screen for archived games
- Accessibility: Identifiers on rows and actions

## Data Model & Contracts

- Referenced models: [[../models/model-GameSummary]], [[../models/model-Game]]
- Persistence: `@Query` for `GameSummary` sorted by `completedDate` (desc); hydrate `Game` by id; exclude archived

## State Management & Concurrency

- State: SwiftUI `@Query` and `@Environment(\.modelContext)`; hydrations via `FetchDescriptor<Game>`
- Async: hydration performed on demand; cancel if view disappears

## Error States & Recovery

- Missing game or archived-only: show content unavailable state

## Telemetry & Metrics

- Events: selection, navigation, archive/restore, delete

## Dependencies

- Core services: storage and managers for archive/restore/delete
- UI tokens: `DesignSystem`

## Feature Flags & Configuration

- None at v1.0

## Edge Cases & Validation

- Infinite loading behavior with paging when history grows large (planned)

## Non-goals

- Editing completed games beyond deletion

## Version Differences

| Version | Behavior changes  | UI updates         | Data schema     | Migration impact |
| ------- | ----------------- | ------------------ | --------------- | ---------------- |
| v0.3    | Baseline list     | Basic detail       | Initial summary | None             |
| v0.6    | Grouping/insights | Deep link to Stats | Stable summary  | None             |
| v1.0    | Archive/restore   | Archive screen     | N/A             | None             |
| Future  | Cloud offload     | Paging             | Remote fetch    | Staged           |

### v0.3 Details

- Changes: baseline list and detail
- Acceptance criteria: list by `completedDate`; detail shows participants/scores

### v0.6 Details

- Changes: grouping and insights; deep link to statistics
- Acceptance criteria: insights appear; statistics opens pre-filtered

### v1.0 Details

- Changes: archive/restore flows; exclusion from default hydration
- Acceptance criteria: archive screen shows archived games; detail honors exclusion

## Acceptance Criteria

- Summaries via `@Query` sorted by `completedDate` (desc)
- Hydration excludes archived games; archive screen lists them separately
- Preview stability guardrails followed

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
