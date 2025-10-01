# Accessibility Guidelines

- **Document name**: Accessibility Guidelines
- **Category**: systems
- **Area**: ux
- **Audience & Owners**: engineers, designers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: active
- **Version**: v1.0

## Problem Statement

- Ensure features are usable with assistive technologies and meet platform accessibility expectations.

## Constraints & Assumptions

- SwiftUI targets; VoiceOver, Dynamic Type, Reduce Motion supported; identifiers for UI testing

## Options Considered

- Minimal labeling vs comprehensive descriptors; motion-heavy UI vs reduced-motion friendly

## Decision & Rationale

- Provide explicit `accessibilityLabel`, `accessibilityIdentifier`, and `accessibilityHint` for interactive elements; respect Dynamic Type and Reduce Motion.

## Architecture Impact

- Components define accessible names and hints; features expose identifiers for UI tests

## Guidelines

- Labels: every interactive element has a meaningful label
- Hints: add when action isn’t obvious
- Identifiers: add stable `accessibilityIdentifier` for UI testing
- Dynamic Type: prefer system fonts; test largest sizes
- Reduce Motion: wrap animations in checks; prefer subtle transitions
- Grouping: use `.accessibilityElement(children: .combine)` for compound controls

## Examples

```swift
Button("Save") { save() }
  .accessibilityLabel("Save document")
  .accessibilityIdentifier("saveButton")
  .accessibilityHint("Saves the current document to disk")
```

## Version Differences

| Version | Contract changes | Behavior changes | Risks | Migration impact |
| ------- | ---------------- | ---------------- | ----- | ---------------- |
| v0.3    | Baseline labels  | Basic support    | Low   | None             |
| v0.6    | Motion checks    | Reduced motion   | Low   | None             |
| v1.0    | Identifiers      | Better UI tests  | Low   | None             |

## References

- **Related docs**: [[../observability/testing-and-performance]], [[../../features/live-game]], [[../../features/player-team-management]]

## Validation checklist

- Labels/hints on all interactive elements
- Identifiers present for UI tests
- Dynamic Type and Reduce Motion validated in key screens
