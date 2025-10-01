# Security & Privacy

- **Document name**: Security & Privacy
- **Category**: systems
- **Area**: cross-cutting
- **Audience & Owners**: engineers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: active
- **Version**: v1.0

## Problem Statement

- Protect user data at rest and in motion, minimize exposure in logs/links, and define safe sharing boundaries.

## Constraints & Assumptions

- Local-first application; iOS file protection available; no cloud dependencies v0.3–v1.0
- Deep links and shares must not include PII; tokens are time-limited

## Options Considered

- File locations and protection classes; tokenized sharing vs raw IDs; log redaction policies

## Decision & Rationale

- Use Application Support for stores with `NSFileProtectionCompleteUntilFirstUserAuthentication` on iOS; avoid PII in logs and links; use signed, time-limited tokens for Completed Game sharing.

## Architecture Impact

- Persistence config applies file protection and deterministic locations; deep-link resolver enforces token checks; logging redacts sensitive fields

## Data Formats & Persistence

- Stores in Application Support; platform-specific subfolders; sqlite + sidecars protected
- Backups/restores act on DTOs; never copy raw stores for user flows

## Policies

- Links: no PII; include only necessary IDs and tokens
- Tokens: signed, expiring, scoped to completed game id; durations 1h/1d/7d/30d/indefinite
- Logs: redact IDs unless needed; never include tokens or personal data

## Performance Characteristics

- File protection overhead negligible for app patterns

## Failure Modes & Mitigations

- Store corruption → reset policy with user confirmation
- Token misuse → strict validation; deny and log minimal reason

## Rollout & Migration Plan

- Maintain decision record at `systems/data/decision-store-url-and-file-protection.md`; audit logs and links at release

## Version Differences

| Version | Contract changes | Behavior changes   | Risks | Migration impact |
| ------- | ---------------- | ------------------ | ----- | ---------------- |
| v0.3    | File protection  | Safe local store   | Low   | None             |
| v0.6    | Share tokens     | Time-limited links | Low   | None             |
| v1.0    | Redaction rules  | Cleaner logs/links | Low   | None             |

### v0.3 Details

- File protection and store locations

### v0.6 Details

- Add token rules for Completed Game sharing

### v1.0 Details

- Logging/link redaction guidance

## References

- **Code**: SwiftData container setup; deep-link resolver; logging service
- **Related docs**: [[../systems/data/decision-store-url-and-file-protection]], [[../systems/ux/deep-linking]], [[../systems/observability/logging]]

## Validation checklist

- File protection applied; decision record linked
- Deep links/tokens validated; no PII in URLs/logs
- Tests or checks for reset flow and token validation
