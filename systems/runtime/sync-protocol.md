# Device Sync Protocol (Phone ↔︎ Watch)

- **Document name**: Device Sync Protocol
- **Category**: systems
- **Area**: runtime
- **Audience & Owners**: engineers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: active
- **Version**: v1.0

## Problem Statement

- Keep live game state observable across phone and watch with low latency and predictable conflict handling.

## Constraints & Assumptions

- Local-first; no cloud; transport via WatchConnectivity
- Strict concurrency: actors encapsulate mutable state
- Payloads must be `Codable & Sendable`; small and incremental

## Options Considered

- Full-state snapshots vs incremental deltas; push-only vs request/response; eager vs throttled updates

## Decision & Rationale

- Use incremental deltas for live updates with periodic lightweight snapshots for recovery; throttle sends; idempotent message handling.

## Architecture Impact

- `ActiveGameSyncService` (actor) mediates messages; `LiveGameStateManager` integrates with sync for outbound/inbound application of changes.

## Protocol Messages (DTOs)

- `SyncMessage` { id, type, timestamp, payload }
- Types:
  - `handshake` (caps, version)
  - `state-delta` (score change, server change, timer ticks)
  - `state-snapshot` (compact full state)
  - `ack` (last applied message id)
  - `error` (optional)

## Algorithm / Implementation Details

- Throttle: coalesce frequent updates (timer) into periodic ticks; send critical deltas immediately (score/serve)
- Ordering: apply by timestamp then sequence; guard with `lastAppliedId`
- Idempotency: ignore duplicates; reconcile minor drifts by snapshot
- Backoff/retry: exponential backoff on errors; opportunistic resend on next successful contact

## Data Formats & Persistence

- DTOs `Codable & Sendable`; store small pending-queue in memory; no durable queue v0.3–v1.0

## Security & Privacy

- No PII; include minimal context; validate versions; drop unknown types

## Performance Characteristics

- Messages < 1KB typical; under 10 msgs/sec including timer ticks

## Failure Modes & Mitigations

- Out-of-order: use `lastAppliedId` and timestamps
- Packet loss: resend on lack of ack; periodic snapshots heal state
- Version mismatch: pin features by capabilities

## Rollout & Migration Plan

- Start with deltas for score/serve; add timer ticks; add snapshots; add ack/retry; gate by capabilities

## Version Differences

| Version | Contract changes | Behavior changes | Risks | Migration impact |
| ------- | ---------------- | ---------------- | ----- | ---------------- |
| v0.3    | Deltas only      | Score/serve sync | Low   | None             |
| v0.6    | Add snapshots    | Drift recovery   | Low   | None             |
| v1.0    | Acks/backoff     | Robust transport | Low   | None             |

### v0.3 Details

- Score/serve deltas only; best-effort delivery

### v0.6 Details

- Add periodic snapshots; heal minor drifts

### v1.0 Details

- Acks/backoff; capability negotiation

## References

- **Code**: `ActiveGameSyncService`, `LiveGameStateManager` integration
- **Related docs**: [[../../features/live-game]], [[../data/statistics-aggregation]]

## Validation checklist

- Contracts validated by tests
- Performance goals met (low overhead)
- Security/privacy review complete for message contents
