# Game Variations (Feature)

- **Document name**: Game Variations
- **Category**: feature
- **Area**: cross-cutting (SharedGameCore, iOS)

## Summary

- **Purpose**: Document how game rule presets/variations are modeled and surfaced in the app.
- **Scope**: Model and display of variations; excludes realtime or cloud sharing of variations.
- **Outcome**: Readers understand the model and how variations influence rules display.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS engineering
- **Last updated**: 2025-08-10
- **Status**: draft
- **Version**: v0.3 baseline

## User Stories & Flows (Feature)

- Browse rules for a selected game type/variation
- See how rules affect game creation and display

## Responsibilities

- **Core responsibilities**:
  - Define configurable rule parameters (win conditions, serve rules, side switches)
  - Display variation details in the iOS detail screens
- **Non-goals**:
  - Enforcing all rules in UI (some enforcement pending)

## UI & Interaction Model

- Entry: Game Detail rules sections
- Accessibility: Descriptive labels for rule rows

## Data Model & Contracts

- Models: `GameVariation`, `GameType`
- Application: rules applied to `Game` at creation

## State Management & Concurrency

- Views on `@MainActor`; read-only presentation; applied via managers at creation

## State & Concurrency

- **UI isolation**: `@MainActor` views
- **Observable state**: Presented read-only; applied via managers at creation
- **Actors/Sendable**: Models are `Sendable`

## Navigation & UI

- **Patterns**: iOS `NavigationStack` into Game Detail
- **Destinations**: From catalog/list to detail
- **Components**: Rules section and details renderer
- **Design System**: Tokens for visual consistency

## Telemetry & Metrics

- Events: selection/view for variations

## Edge Cases & Validation

- Informational-only display; errors surfaced in creation flows

## Testing & Performance

- **Tests**: Rendering of rules based on selected variation; correct mapping to created game config
- **Performance**: Lightweight rendering

## Version Differences

| Version | Behavior changes    | UI updates        | Data schema    | Migration impact |
| ------- | ------------------- | ----------------- | -------------- | ---------------- |
| v0.3    | Baseline            | Rules list        | Initial models | None             |
| v0.6    | Custom user-defined | Editor            | New fields     | Low              |
| v1.0    | Stabilized          | Polished rules UI | Stable         | None             |

### v1.0 Details

- Changes: aligned to template; clarified application

- **Gaps**: Serving rotation/side switching enforcement during gameplay
- **Planned extensions**: Custom user-defined variations; cloud templates (v0.6+)

## References

- **Code**: Core models; Game Detail components
- **Related docs**: [[live-game]]

---

## Acceptance Criteria

- Modern SwiftUI patterns used; concurrency rules satisfied
