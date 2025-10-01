# Statistics Aggregation

- **Document name**: Statistics Aggregation
- **Category**: systems
- **Area**: data
- **Audience & Owners**: engineers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: active
- **Version**: v1.0

## Problem Statement

- Compute user-facing KPIs efficiently for Overview and Detail screens while minimizing heavy per-view computation and avoiding full `Game` scans.

## Constraints & Assumptions

- Preference for `GameSummary` as the primary source; `GameEvent` optional for higher-fidelity metrics.
- Local-first; no server dependencies (v0.3–v1.0). Future cloud participation may change data sources.
- Strict concurrency; no UI blocking.

## Options Considered

- Derive all KPIs from `GameSummary` vs mixing `GameSummary` + `GameEvent`; precompute vs on-demand compute; cache vs no cache.

## Decision & Rationale

- Use `GameSummary` for primary rollups with optional refinement from `GameEvent` when present; memoize results per filter set; precompute summary rows on completion to keep queries fast.

## Architecture Impact

- Statistics feature consumes filtered `GameSummary` sets; optional event streams refine serve/rally metrics; avoids scanning full `Game` entities for Overview.

## API Contracts / Specifications

- Filters: date range, game type/variation, partner/opponent (players/teams)
- Inputs: `GameSummary[]` (required), `GameEvent[]` (optional)
- Outputs: KPI structs and series suitable for charts/tables

## Algorithm / Implementation Details

- KPIs:
  - Win Rate = wins / totalGames
  - Point Differential per game = teamScore - opponentScore; aggregates: avg/median/distribution
  - Games Played = count
  - Average Game Duration = mean(duration)
  - Serve Win % (approx) = points on own serve / total serves (use events if present)
  - Side-out Rate (approx) = side-outs / return opportunities (use events if present)
  - Average Rally Length (approx) = totalRallies / games (or time-based proxy)
  - Trends: 7d/30d rolling averages; Streaks: fold over sorted summaries
- Caching: memoize by filter tuple; invalidate on new completion or edit

## Data Formats & Persistence

- Primary: `GameSummary`; Secondary: `Game`; Optional: `GameEvent`
- Precompute summaries on completion; store minimal counters in summaries

## Security & Privacy

- No PII in aggregates; stats operate on local data; logs redact identifiers where not necessary

## Performance Characteristics

- O(n) single-pass derivations over filtered summaries; hydrate `Game` only for detail

## Failure Modes & Mitigations

- Missing fields in old data → default to zeros and mark KPI as approximate
- Large histories → paginate/filter; pre-aggregate recent windows

## Rollout & Migration Plan

- Start with summaries-only approximations; adopt events as they land; add memoization as usage grows

## Version Differences

| Version | Contract changes | Behavior changes            | Risks  | Migration impact  |
| ------- | ---------------- | --------------------------- | ------ | ----------------- |
| v0.3    | Summaries only   | Approx. serve/rally KPIs    | Low    | None              |
| v0.6    | Event support    | Higher‑fidelity serve/rally | Medium | Backfill optional |
| v1.0    | Stabilized APIs  | Cached rollups              | Low    | None              |

### v0.3 Details

- Aggregation over summaries; approximations documented.

### v0.6 Details

- Optional `GameEvent` ingestion to refine KPIs.

### v1.0 Details

- Memoization and incremental updates; stable filter semantics.

## References

- **Code**: Statistics aggregator/service (Core), `GameSummary`, optional `GameEvent`
- **Related docs**: [[../../features/statistics]], [[../../models/model-GameSummary]], [[../../models/model-GameEvent]]

## Validation checklist

- Contracts validated by tests
- Performance goals met (no UI blocking)
- Approximations flagged; higher‑fidelity paths guarded
