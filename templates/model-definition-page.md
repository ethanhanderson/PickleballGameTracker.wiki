# {Model Name}

- Document name: {Title}
- Category: model
- Area: data
- Audience & Owners: {roles, team}
- Last updated: {YYYY-MM-DD}
- Status: {draft | active | deprecated}
- Version: {v0.3 | v0.6 | v1.0 | ...}

## Purpose

- What the model represents and how it is used

## Schema

| Field  | Type   | Required | Constraints   | Description     | Version            |
| ------ | ------ | -------- | ------------- | --------------- | ------------------ |
| {name} | {type} | {yes/no} | {constraints} | {what it means} | {added/changed in} |

## Relationships

- Associations with other models (one-to-many, many-to-many)

## Indexes & Queries

- Common indexes and query patterns

## Invariants & Validation Rules

- Business rules that must always hold

## Serialization

- SwiftData `@Model` schema and any JSON or DTO forms

## Migrations

- Strategy for evolving fields, defaults, and backfills

## Sample Instances

```swift
// Example creation and typical usage
```

## Projections / DTOs

- Read models or summaries (e.g., `GameSummary`) and mapping rules

## Persistence & Lifecycle

- Creation, updates, archival/deletion policies

## Access Patterns & Performance

- Hot paths, fetch descriptors, pagination

## Version Differences

| Version | Schema changes | Defaults  | Backfill  | Migration impact |
| ------- | -------------- | --------- | --------- | ---------------- |
| v0.3    | {summary}      | {summary} | {summary} | {summary}        |
| v0.6    | {summary}      | {summary} | {summary} | {summary}        |
| v1.0    | {summary}      | {summary} | {summary} | {summary}        |
| Future  | {summary}      | {summary} | {summary} | {summary}        |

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

## References

- Code: {paths}
- Related docs: {links}

## Validation checklist

- Schema documented and aligned with SwiftData
- Migrations defined with safe defaults/backfills
- Queries optimized and tested
