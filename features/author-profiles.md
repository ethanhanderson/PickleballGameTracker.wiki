# Author Profiles (Feature)

- **Document name**: Author Profiles
- **Category**: feature
- **Area**: cross-cutting (iOS authoring; iOS/watchOS attribution)
- **Audience & Owners**: engineers, designers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: active
- **Version**: v1.0

## Summary

- **Purpose**: Provide creator attribution for user-published game types with a consistent identity surface (name, avatar/icon) and profile view.
- **Scope**: Profile creation on first publish (iOS), display in Game Type detail headers, profile screen with authored types and stats; read-only on watchOS.
- **Outcome**: Users see who created a game type and can explore that author’s other types safely and privately.

## User Stories & Flows (Feature)

- Create author profile on first publish
- View author profile from Game Type detail header
- Browse authored public game types and basic stats

## UI & Interaction Model

- Entry: tap author header in Game Type detail → `AuthorProfileView`
- Accessibility: Proper labels for avatar/name; identifiers for authored type list items

## Data Model & Contracts

- Referenced models: [[../models/model-AuthorProfile]]
- Contracts: `GameType.authorId` association; denormalized plays count

## State Management & Concurrency

- Profile loader on `@MainActor`; background fetch for authored types

## Telemetry & Metrics

- Events: profile view impressions, publish/edit events

## Dependencies

- Core services/models for author profiles; deep linking

## Feature Flags & Configuration

- None at v1.0

## Edge Cases & Validation

- Private types excluded from authored list by default
- Author name collisions handled by unique ids; display name may repeat

## Privacy & Visibility

- Only public `GameType` entries appear on author profiles
- Author profile contains non-sensitive fields (displayName, avatar/icon, optional bio)
- Deep links to author profiles contain only `authorId`; no PII in URLs

## Version Differences

| Version | Behavior changes | UI updates          | Data schema       | Migration impact |
| ------- | ---------------- | ------------------- | ----------------- | ---------------- |
| v0.3    | Initial profile  | Header link         | AuthorId on types | None             |
| v0.6    | Cloud mirror     | Plays count         | Aggregations      | Low              |
| v1.0    | Stabilized flows | Profile list polish | Stable            | None             |
| Future  | Rich bios        | Featured authors    | Extended          | Staged           |

### v1.0 Details

- Changes: feature doc aligned to template; clarified contracts

## References

- Code: Core models/services; feature views
- Related docs: [[game-type-creation]], [[games]], [[../systems/ux/deep-linking]]

## Acceptance Criteria

- Modern SwiftUI patterns used; concurrency rules satisfied
- Author header tap routes to profile; list excludes private types
