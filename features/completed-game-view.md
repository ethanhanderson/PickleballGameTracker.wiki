# Completed Game View (Feature)

- **Document name**: Completed Game View
- **Category**: feature
- **Area**: iOS (primary), watchOS (lightweight detail)
- **Audience & Owners**: engineers, designers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: active
- **Version**: v0.3

## Summary

- **Purpose**: Provide a rich, navigable record of a finished game with links into Statistics for deeper insight.
- **Scope**: Detail page from History cards; toolbar actions; deep links; infinite history loading behavior.
- **Outcome**: Users can review who played, how it unfolded, and jump into analytics.

## Audience & Owners

- **Audience**: engineers, testers, designers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-08-15
- **Status**: partial (v0.3 baseline in code; some sections scaffolded)
- **Version**: v0.3

## User Stories & Flows (Feature)

- Open detail from a History card
- Review participants, final scores, simple stats; jump to Statistics detail

## Responsibilities

- **Core responsibilities**:
  - Show teams, players, scores, and simple stats (serve rotations, out/kitchen counts when available)
  - Provide buttons to view Game Type detail and open Statistics filtered to this game
  - Support notes; share (time-limited links: e.g., 1 hour, 1 day, 7 days, 30 days, indefinite); archive/restore; permanent delete
  - Keep history indefinitely while entities exist; implement infinite loading in History with 30-day local retention before offloading

## v0.3 routing and view

- History row tap navigates to a new `CompletedGameDetailView`.
- Detail shows participants, final scores, summary metrics (rallies, playing-to, server, side), and a Statistics action that posts a deep-link request targeting a specific Statistics Detail view with filters such as `gameId`/`gameTypeId` pre-applied.
- Logs navigation and action events; no heavy computation in the view (metrics derived from `Game`).

### Code anchors

- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/History/Screens/CompletedGameDetailView.swift` — detail view (Statistics deep-link action, notes editor, share, archive/restore, delete)
- `PickleballGameTrackerCorePackage/Sources/Core/Services/SwiftDataGameManager.swift` — archive/restore/delete methods
- `PickleballGameTrackerCorePackage/Sources/Core/Services/SwiftDataStorage.swift` — queries exclude archived games; search excludes archived

### Actions (v0.3)

- **Notes**: Inline editor with Save/Discard; trims whitespace; logs save.
- **Share**: `ShareLink` with local-stubbed, time-limited URL (`?t=local-stub`). Real token generation will land post‑account integration.
- **Archive/Restore**: Toggle backed by `Game.isArchived`. Archived games are excluded from default history queries.
- **Delete**: Destructive action with confirmation alert; removes game and its summary rows.

### Validation checklist (v0.3)

- Tapping a history row pushes Completed Game detail.
- Detail renders participants, scores, metrics; Statistics action logs and deep links open the correct per‑stat Statistics Detail with pre‑applied filters without an intermediate sheet.
- Notes save persists and logs; share uses a link with a time‑limited token param (stubbed); archive/restore updates visibility; delete gated by confirmation.
- No blocking operations in body; uses `DesignSystem` tokens.

## UI & Interaction Model

- Entry: History row tap → `CompletedGameDetailView`
- Accessibility: Identifiers on actions; content unavailable states

## Data Model & Contracts

- Models: Completed `Game` with `isArchived` and notes; summary maintained

## State Management & Concurrency

- Views on `@MainActor`; archive/restore and delete confirmations

## Platform Sections (use as needed)

- **iOS**: Full detail with sections (Overview, Participants, Stats, Notes, Actions)
- **watchOS**: Compact summary with link to Stats tab defaults

## Data & Persistence

- **Models**: Completed `Game` with `isArchived` flag and (planned) `notes` support; simple metrics persisted during play
- **Container**: Standard app container
- **Storage**: Archive instead of delete players; maintain referential integrity; offloading and cloud fetch are planned, not implemented

## State & Concurrency

- **UI isolation**: `@MainActor` views
- **Observable state**: Notes editor; share action; archive/restore and delete confirmation
- **Actors/Sendable**: Share tokens/links as value types; background fetch for infinite scroll

## Navigation & UI

- **Patterns**: History list → Completed Game → actions to Game Type detail / Stats; deep link builder applies filters
- **Destinations**: Game Type detail, Statistics tab (pre-filtered)
- **Components**: Stat rows, participants list, notes editor, share action, archive/restore, delete
- **Design System**: Consistent cards, colors by stat type

## Telemetry & Metrics

- View impressions; notes saves; share; archive/restore; delete

## Edge Cases & Validation

- Non-blocking alerts for errors; confirmation for delete

## Testing & Performance

- **Tests**: Notes persistence; share stub wiring; archive/restore visibility; deep link filters; delete flow
- **Performance**: Efficient fetch descriptors; no heavy work in view bodies

## Version Differences

| Version | Behavior changes   | UI updates       | Data schema    | Migration impact |
| ------- | ------------------ | ---------------- | -------------- | ---------------- |
| v0.3    | Baseline           | Detail actions   | Summary fields | None             |
| v0.6    | Notes/share polish | Actions refined  | Added fields   | Low              |
| v1.0    | Stabilized         | Deep-link polish | Stable         | None             |

### v0.3 Details

- Changes: baseline detail and actions

### v0.6 Details

- Changes: notes/share polish

### v1.0 Details

- Changes: deep-link polish

- **Gaps**: Attachment support; richer timelines of points
- **Planned extensions**: Timeline visualization; export PDF/snapshot; real share policy controls

## References

- Code: iOS `Features/History/Screens/CompletedGameDetailView.swift`; core storage/manager
- Related docs: [[history]], [[statistics]], [[../systems/data/persistence]], [[../systems/ux/deep-linking]]

## Code path anchors

- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/History/Screens/CompletedGameDetailView.swift`
- `PickleballGameTrackerCorePackage/Sources/Core/Services/SwiftDataStorage.swift`
- `PickleballGameTrackerCorePackage/Sources/Core/Services/SwiftDataGameManager.swift`

## Starter queries

- How are archive/restore and delete wired from the view into the manager?
- How do storage queries exclude archived games from default history?

## Acceptance Criteria

- Modern SwiftUI patterns used; concurrency rules satisfied
- Detail renders participants, scores, metrics; deep link to Statistics works
