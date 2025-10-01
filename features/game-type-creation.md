# Game Type Creation (Feature)

- **Document name**: Game Type Creation
- **Category**: feature
- **Area**: cross-cutting (SharedGameCore, iOS authoring; iOS/watchOS consumption)
- **Audience & Owners**: engineers, designers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: draft
- **Version**: v0.6

## Summary

- **Purpose**: Let users define new ways to play by creating configurable, reusable game types (private or public) with optional publishing and author attribution.
- **Scope**: Authoring on iOS (create/edit/clone/privacy toggle); selection on iOS and watchOS; gallery/templates; deep linking/QR.
- **Outcome**: Users can craft rule sets that feel native, share them, and consume them across devices.

## Audience & Owners

- **Audience**: engineers, testers, designers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-08-10
- **Status**: draft
- **Version**: v0.6

## User Stories & Flows (Feature)

- Create, edit, clone, and publish game types with validation and preview
- Toggle privacy (private/public) and see attribution

## Responsibilities

- **Core responsibilities**:
  - Author game types with required fields for playable games and optional rule toggles
  - Manage privacy (private/public) and post-publish edits with moderate rate limits
  - Attribute creators via author profiles and expose deep links/QR
  - Provide templates, field help, and real-time validation with publish preview
- **Non-goals**:
  - Realtime collaboration in the editor (future)
  - Server-side moderation workflows (future)

## UI & Interaction Model

- Entry: Game Type Gallery → Editor → Preview & Publish
- Accessibility: Labels for required/optional fields; validation callouts

## Data Model & Contracts

- Models: `GameType`, `GameVariation`, `AuthorProfile`
- Contracts: privacy, attribution, and publish constraints

## State Management & Concurrency

- Editor state uses `@MainActor`; validation async where needed

## Telemetry & Metrics

- Events: create/edit/clone/publish/privacy-toggle

## Dependencies

- Shared models/services; logging; deep linking; QR/ShareLink

## Feature Flags & Configuration

- Privacy/publish features at v0.6; cloud in v0.6+

## State & Concurrency

- **UI isolation**: Authoring views on `@MainActor`
- **Observable state**: Editor state with real-time validation; publish state
- **Actors/Sendable**: Models/DTOs are `Sendable`; network/DB boundaries future-proofed

## Navigation & UI

- **Patterns**: Gallery → Editor → Preview & Publish; clone from existing; Game Detail shows creator header with avatar/name/created-on/plays count; tap author → Author Profile list of types
- **Destinations**: Author Profile, Game Type Detail, Editor
- **Components**: Required/optional field labels, inline help text, validation callouts, live preview card
- **Design System**: Use tokens for form fields, badges (Private/Public), and preview

## Systems Integration

- **Logging**: Events for create/edit/clone/publish/privacy-toggle with context
- **Sync**: Local now; cloud in v0.6+ for distribution across devices
- **Haptics**: Light feedback on validations passing/publish success

## Edge Cases & Validation

- Validation errors; rate-limit exceed; not-authorized edits

## Testing & Performance

- **Tests**: Validation rules; privacy transitions; cloning fidelity; deep-link resolution
- **Performance**: Efficient list fetching with pagination; debounce validation

## Version Differences

| Version | Behavior changes  | UI updates            | Data schema  | Migration impact |
| ------- | ----------------- | --------------------- | ------------ | ---------------- |
| v0.3    | N/A               | N/A                   | N/A          | N/A              |
| v0.6    | Authoring/publish | Editor, gallery       | Added fields | Low              |
| v1.0    | Stabilized        | Creator header polish | Stable       | None             |

### v0.6 Details

- Changes: authoring flows introduced

### v1.0 Details

- Changes: creator header polish

- **Gaps**: Moderation signals; versioning/migrations for published types
- **Planned extensions**: Import/export; curated featured templates; runtime A/B rule previews

## References

- **Code**: Core models; authoring views
- **Related docs**: [[games]], [[../systems/ux/navigation]], [[../systems/data/storage]], [[author-profiles]], [[../systems/ux/deep-linking]]

## Acceptance Criteria

- Modern SwiftUI patterns used; concurrency rules satisfied
- Validation, privacy, cloning, and deep links covered by tests
