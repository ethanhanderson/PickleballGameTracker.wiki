# Logging

- Document name: Logging
- Category: system
- Area: observability
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-29
- Status: active
- Version: v1.0

## Summary

- Purpose: Define structured logging across Core with sinks and metadata.
- Scope: Categories, sinks, metadata, and expectations for persistence and reset/health operations.

## Service & Sinks

- LoggingService: facade providing category loggers and common metadata helpers.
- Sinks:
  - OSLogSink: production sink using `os.Logger` categories.
  - ConsoleSink: development sink for verbose diagnostics.

## Categories & Metadata

- Categories: initialization, persistence, runtime, sync, errors, health.
- Metadata: counts, latency, identifiers (gameId, messageId), schemaVersion.

## Policy & Usage

- No `print`; always use LoggingService.
- Storage operations, resets, and health checks must log before/after with timing.
- Sync messages log type and byte size; redact sensitive content.

## References

- Related: [[systems/data/persistence]], [[systems/data/storage]], [[systems/runtime/sync]]
- Code: `GameTrackerCore/Services/Logging/**`

## Validation checklist

- Logs emitted for init, ops, errors, and resets with consistent categories
- Structured metadata present; no sensitive data in logs
