# {Swift Package Name}

- Document name: {Title}
- Category: package
- Area: {cross-cutting | platform-specific}
- Audience & Owners: {roles, team}
- Last updated: {YYYY-MM-DD}
- Status: {draft | active | deprecated}
- Version: {v0.3 | v0.6 | v1.0 | ...}

## Summary

- Purpose: {why this package exists}
- Responsibilities: {what it owns}
- Non-goals: {what it does not own}

## Modules & Targets

- Targets: {list}
- Public API surface: {high-level overview}
- Exposed types and protocols

## Dependencies

- External packages and Apple frameworks
- Internal package dependencies

## Initialization & Configuration

- Setup requirements and environment usage
- Feature flags or configuration options

## Concurrency & Threading Model

- Actor usage, `@MainActor` boundaries
- Sendable policy

## Performance Considerations

- Hot paths, caching, memory considerations

## Testing Strategy

- Unit tests, integration tests, UI tests (if applicable)
- Test data and fixtures

## SemVer & App Version Mapping

- How package versions align with app versions

## Version Differences

| Version | API changes | Behavior changes | Deprecations | Migration impact |
| ------- | ----------- | ---------------- | ------------ | ---------------- |
| v0.3    | {summary}   | {summary}        | {summary}    | {summary}        |
| v0.6    | {summary}   | {summary}        | {summary}    | {summary}        |
| v1.0    | {summary}   | {summary}        | {summary}    | {summary}        |
| Future  | {summary}   | {summary}        | {summary}    | {summary}        |

### v0.3 Details

- API changes: {bullets}
- Behavior: {bullets}
- Migration: {steps}
- Acceptance criteria: {checklist}

### v0.6 Details

- API changes: {bullets}
- Behavior: {bullets}
- Migration: {steps}
- Acceptance criteria: {checklist}

### v1.0 Details

- API changes: {bullets}
- Behavior: {bullets}
- Migration: {steps}
- Acceptance criteria: {checklist}

## Examples

- Minimal usage snippets and composition guidance

## References

- Code: {paths}
- Related docs: {links}

## Validation checklist

- Public API documented and intentionally scoped
- Concurrency annotations accurate and warnings-free
- Tests cover API and critical behaviors
