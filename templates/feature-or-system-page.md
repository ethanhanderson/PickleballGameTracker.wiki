# {Feature or System Name}

- Document name: {Title}
- Category: {feature | system}
- Area: {ux | data | runtime | observability | cross-cutting}
- Audience & Owners: {roles, team}
- Last updated: {YYYY-MM-DD}
- Status: {draft | active | deprecated}
- Version: {v0.3 | v0.6 | v1.0 | ...}

## Summary

- Purpose: {value delivered}
- Scope: {what is in/out}
- Outcome: {what readers should understand/build/verify}

## User Stories & Flows (Feature)

- Primary user stories
- Key user flows with steps and screenshots as needed

## Responsibilities & Boundaries (System)

- Responsibilities
- Interfaces and contracts with other systems/features

## UI & Interaction Model

- Entry points, navigation paths
- Accessibility requirements (`accessibilityLabel`, `accessibilityIdentifier`, hints)

## Data Model & Contracts

- Referenced models: {links to model pages}
- DTOs and projections: {tables/fields}
- Persistence strategy and indexing

## State Management & Concurrency

- State shape and transitions
- Async operations and cancellation points

## Error States & Recovery

- Error types, user messages, and recovery flows

## Telemetry & Metrics

- Event names, properties, and sinks

## Dependencies

- Internal and external dependencies

## Feature Flags & Configuration

- Flags, rollout plan, defaults

## Edge Cases & Validation

- Constraints, invariants, and edge cases

## Non-goals

- Explicitly out of scope

## Version Differences

| Version | Behavior changes | UI updates | Data schema | Migration impact |
| ------- | ---------------- | ---------- | ----------- | ---------------- |
| v0.3    | {summary}        | {summary}  | {summary}   | {summary}        |
| v0.6    | {summary}        | {summary}  | {summary}   | {summary}        |
| v1.0    | {summary}        | {summary}  | {summary}   | {summary}        |
| Future  | {summary}        | {summary}  | {summary}   | {summary}        |

### v0.3 Details

- Changes: {bullets}
- Migration: {steps}
- Acceptance criteria: {checklist}

### v0.6 Details

- Changes: {bullets}
- Migration: {steps}
- Acceptance criteria: {checklist}

### v1.0 Details

- Changes: {bullets}
- Migration: {steps}
- Acceptance criteria: {checklist}

## Acceptance Criteria

- {checklist of verifiable outcomes}

## References

- Code: {paths}
- Related docs: {links}

## Validation checklist

- Modern SwiftUI patterns used (`@Observable`, `.task`, `@Bindable`)
- Concurrency rules satisfied (`@MainActor`, actors, Sendable)
- Accessibility requirements implemented
- Error handling surfaced appropriately
- Tests for core flows and edge cases
