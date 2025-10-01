# State Management (Runtime Managers)

- Document name: State Management
- Category: system
- Area: runtime
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-29
- Status: active
- Version: v1.0

## Summary

- Purpose: Define runtime managers, responsibilities, lifecycle, and concurrency rules.
- Scope: Live game coordination and related managers; excludes feature UI.

## Managers & Roles

- LiveGameStateManager (`@MainActor`, `@Observable`): UI-facing coordinator for live play. Public entry points for create/score/undo/toggle/complete.
- SwiftDataGameManager: Rules/validation/persistence and `GameSummary` projection logic (completion-only).
- TimerManager: Clock/intervals tied to game lifecycle; cancellation-safe.
- PlayerTeamManager: Roster/team/preset lifecycle coordination.

## Lifecycle & Flows

- Create game: configure via `LiveGameStateManager` with type/variation/participants; insert via storage; set `currentGame`.
- Score/undo: validate → persist → log `GameEvent` → notify sync.
- Toggle: start/pause/resume updates timer and state; persisted and logged.
- Complete: mark complete, write `GameSummary`, clear or retain in `currentGame` depending on UI policy.

## Concurrency Rules

- UI-facing APIs are `@MainActor`.
- Shared mutable state is isolated in actors (e.g., sync service).
- DTOs/value types crossing actors must be `Sendable`.
- Use `.task` for lifecycle-aware async in views; avoid `Task {}` in `onAppear`.

## Error Handling

- Typed errors (`CoreError`) surfaced; user-readable via `LocalizedError`.
- No generic catch-all leakage across boundaries.

## References

- Related: [[architecture/shared-core]], [[systems/data/storage]], [[systems/runtime/sync]]
- Code: `GameTrackerCore/Application/**`

## Validation checklist

- Manager APIs annotated `@MainActor`; zero strict concurrency warnings
- Events persisted and logged; sequences reflect user actions
- Projection only on completion; no double-writes
