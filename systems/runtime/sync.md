# Sync (Active Game Device Sync)

- Document name: Sync
- Category: system
- Area: runtime
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-28
- Status: active
- Version: v1.0

## Summary

- Purpose: Define cross-device sync of active game state between iOS and watchOS.
- Scope: Actor model, DTO routing, throttling/backpressure, enable/disable surfaces.

## Service

- ActiveGameSyncService (actor): Integrates `WCSession`; isolates connectivity and message handling.
- Responsibilities:
  - Encode/decode `SyncMessage` and route by `SyncMessageType`.
  - Throttle outbound messages; apply backpressure to avoid UI blocking.
  - Surface state and failures via typed errors/events.

## DTOs & Routing

- Envelope: `SyncMessage { type, schemaVersion, payload }`.
- Types: `activeStateDelta`, `requestFullState`, `ack`, `error`.
- Versioning: additive; handle unknown fields gracefully.

## Concurrency & Performance

- Actor confinement for shared connectivity.
- UI never blocks on send/receive; updates applied via main-actor manager callbacks.
- Batching and coalescing deltas during high-frequency updates.

## Enable/Disable Contract

- Toggle via manager API (e.g., `LiveGameStateManager.setSyncEnabled(_:)`).
- Service reflects current state and logs transitions.

## Error Handling & Observability

- Typed errors for connectivity, codec, and policy violations.
- Structured logs include counts and latency; health checks at startup and on failure.

## References

- Related: [[systems/data/model-ValueAndDTOs]], [[architecture/shared-core]], [[systems/observability/logging]]
- Code: `Core/Platform/Sync/**`

## Validation checklist

- Active game state round-trips between devices under throttling policy
- No UI freezes observed during bursts; backpressure effective
- Clear error surfaces and logs for connectivity issues
