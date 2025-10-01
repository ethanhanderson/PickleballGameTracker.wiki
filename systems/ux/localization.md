# Localization Guidelines

- **Document name**: Localization Guidelines
- **Category**: systems
- **Area**: ux
- **Audience & Owners**: engineers, designers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: draft
- **Version**: v0.6

## Problem Statement

- Provide correct language/region presentation, formatting, and string management across the app.

## Constraints & Assumptions

- SwiftUI; String catalogs or .strings files; date/number formatting via `FormatStyle`

## Options Considered

- Hardcoded strings vs localized resources; manual formatting vs `FormatStyle`

## Decision & Rationale

- Use string catalogs; avoid hardcoded user-visible text; use `FormatStyle` for locale-aware dates/numbers; separate content from code.

## Guidelines

- Extract user-visible strings; provide developer comments for context
- Prefer `Text("key", table: "Localizable")` and string catalog entries
- Use `Date.FormatStyle`, `IntegerFormatStyle`, `MeasurementFormatStyle`
- Avoid string concatenation for sentences; use interpolations with localizable templates

## Examples

```swift
Text("history.title")
Text(Date().formatted(.dateTime.year().month().day()))
```

## Version Differences

| Version | Contract changes   | Behavior changes | Risks | Migration impact |
| ------- | ------------------ | ---------------- | ----- | ---------------- |
| v0.6    | Introduce catalogs | Localized UI     | Low   | Add keys         |
| v1.0    | Stabilize keys     | Consistent UX    | Low   | None             |

## References

- **Related docs**: [[../ux/accessibility]], [[../../features/history]], [[../../features/games]]

## Validation checklist

- No hardcoded user-visible strings in features
- Dates/numbers formatted with `FormatStyle`
- Keys reviewed for context and reuse
