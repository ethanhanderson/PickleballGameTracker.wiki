# Search (Feature)

- **Document name**: Search
- **Category**: feature
- **Area**: iOS (tab with trailing `.search` role)
- **Audience & Owners**: engineers; iOS engineering
- **Last updated**: 2025-09-28
- **Status**: active
- **Version**: v1.0

## Summary

- **Purpose**: Describe the in-app game search experience and supporting utilities/components.
- **Scope**: iOS search list, fuzzy matching, recent searches; excludes watchOS (not present).
- **Outcome**: Readers understand how search is implemented and navigates to details.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS engineering
- **Last updated**: 2025-08-10
- **Status**: draft
- **Version**: v0.3 baseline

## User Stories & Flows (Feature)

- Search for a game type by name or tag
- See recent searches and clear them
- Open Game Detail from a result

## Responsibilities

- **Core responsibilities**:
  - Provide fast, fuzzy search over `GameType`
  - Manage recent searches and navigation to game details
- **Non-goals**:
  - Full-text search over stored games (future system-level search)

## UI & Interaction Model

- Entry: `GameSearchView`
- Accessibility: Identifiers on search field, result rows, and clear button

## Data Model & Contracts

- `GameType` searchable fields; fuzzy match utility

## State Management & Concurrency

- Debounced filtering on main actor; local persistence for recents

## Telemetry & Metrics

- Events: searches, selections

## Dependencies

- `FuzzySearchUtility`, `DesignSystem`, `AppNavigationState`

## State & Concurrency

- **UI isolation**: `@MainActor`
- **Observable state**: `@Bindable` for navigation state; local view state
- **Actors/Sendable**: Uses `Sendable` primitives and enums

## Navigation & UI

- **Patterns**: `NavigationStack` within Search tab
- **Destinations**: Navigate to game detail
- **Components**: Results list and recent searches section
- **Design System**: All styling via tokens

## Feature Flags & Configuration

- None at v1.0

## Edge Cases & Validation

- Empty state and no-results state with guidance

## Testing & Performance

- **Tests**: Fuzzy search correctness, recent history management, navigation events
- **Performance**: Debounced filtering; light UI

## Version Differences

| Version | Behavior changes | UI updates        | Data schema | Migration impact |
| ------- | ---------------- | ----------------- | ----------- | ---------------- |
| v0.3    | Baseline search  | Basic list        | N/A         | None             |
| v0.6    | Recents          | Clear button      | Local store | Low              |
| v1.0    | Stabilized flows | Identifiers added | N/A         | None             |

### v1.0 Details

- Changes: aligned to template; clarified contracts

## References

- **Code**: Search view and components
- **Related docs**: [[games]]

---

## Acceptance Criteria

- Modern SwiftUI patterns used; concurrency rules satisfied
- Search filters quickly; recents manageable; navigation works
