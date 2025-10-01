# {Architecture Page Title}

- Document name: {Title}
- Category: architecture
- Area: {cross-cutting | iOS | watchOS | data | runtime | ux}
- Audience & Owners: {roles, team}
- Last updated: {YYYY-MM-DD}
- Status: {draft | active | deprecated}
- Version: {v0.3 | v0.6 | v1.0 | ...}

## Summary

- Purpose: {why this page exists}
- Scope: {what this page covers and excludes}
- Outcome: {what readers should understand/decide}

## Context & Diagram

- Narrative summary of the architecture context
- Diagram placeholder (Mermaid/ASCII as needed)

```text
# Optional code map or diagram
```

## Layers & Boundaries

- Presentation layer: {SwiftUI views, navigation}
- Domain layer: {managers, services, rules}
- Data layer: {SwiftData storage, stores, DTOs}
- Cross-cutting: {logging, haptics, sync, design system}

## Entry Points

- iOS entry point(s): `PickleballGameTracker/PickleballGameTrackerApp.swift`
- watchOS entry point(s): `PickleballGameTrackerWatch/PickleballGameTrackerWatchApp.swift`
- Package composition roots: {files}

## Dependencies

- Frameworks: {SwiftUI, SwiftData, ...}
- Internal packages: {PickleballGameTrackerPackage, WatchPackage, CorePackage}

## Data Flow

- High-level flow from UI → domain → data → persistence
- Derived projections and hydration paths (e.g., `GameSummary` → `Game`)

## Responsibilities

- Core responsibilities: {bullets}
- Non-goals: {bullets}

## Structure & Key Types

- Important types with locations and roles
- Initialization patterns (e.g., shared model container)

## Platform Sections

- iOS: {navigation, tabs, screens}
- watchOS: {navigation, screens}
- Core: {shared services/models}

## State & Concurrency

- UI isolation: `@MainActor`
- Shared mutable state: actors
- Sendable conformance: {policy}

## Navigation & UI

- Patterns (e.g., `NavigationStack`, tabs, destinations)
- Reusable components and design system usage

## Systems Integration

- Logging, haptics, sync, analytics

## Error Handling

- Typed errors, surfaces, and UX

## Testing & Performance

- Test focus areas and performance practices

## Version Differences

| Version | Architecture changes | Data contracts | Migration impact | Deprecations |
| ------- | -------------------- | -------------- | ---------------- | ------------ |
| v0.3    | {summary}            | {summary}      | {summary}        | {summary}    |
| v0.6    | {summary}            | {summary}      | {summary}        | {summary}    |
| v1.0    | {summary}            | {summary}      | {summary}        | {summary}    |
| Future  | {summary}            | {summary}      | {summary}        | {summary}    |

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

## Open Questions & Future Work

- {bullets}

## References

- Code: {paths}
- Related docs: {links}

## Validation checklist

- Swift 6 strict concurrency respected
- UI on `@MainActor`; shared types are `Sendable`
- SwiftData container and schema valid
- DesignSystem tokens used; no hardcoded styles
- Tests cover critical flows
