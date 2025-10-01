# Statistics (Feature)

- **Document name**: Statistics
- **Category**: feature
- **Area**: cross-cutting (iOS/watchOS)
- **Audience & Owners**: engineers, designers; iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: draft
- **Version**: v0.3

## User Stories & Flows (Feature)

- View overall performance via grouped stat cards
- Tap a card to open per‑stat detail with filters
- Open Statistics detail from Completed Game deep link with pre‑applied filters

## UI & Interaction Model

- Entry: Statistics tab Overview → grouped stat cards → detail views
- Accessibility: Identifiers on cards and filter controls

## Data Model & Contracts

- Summaries persisted on game completion; aggregator derives KPIs
- Filters: date range, game type/variation, partner/opponent, players/teams

## Overview and Detail model

- **Overview (main tab view)**: A grid/list of stat cards grouped by category (Results, Serving, Trends, Streaks)
- **Detail (drill‑in)**: Card → detailed charts/tables with filters and explanations; deep links target Detail

## Initial stats (v0.3)

- **Results**
  - Win rate (overall)
  - Point differential per game (avg, median; distribution)
  - Games played (count; by period)
  - Average game duration
- **Serving (approximate)**
  - Serve win % (approx)
  - Side‑out rate (approx)
  - Average rally length (approx)
- **Trends**
  - 7‑day and 30‑day win rate trend
  - Rolling point differential trend
- **Streaks**
  - Current win streak
  - Longest win streak (with date range)

## Planned stats (v0.6+)

- Event‑accurate serve win %, side‑out rate, rally length (via `GameEvent`)
- Additional trend breakdowns and cohort comparisons

## Grouping and ordering policy (v0.3)

- Groups are fixed: Results, Serving, Trends, Streaks; dynamic ordering within groups by relevance signal; guard against jitter

## Deep‑link target mapping (Completed Game → Statistics Detail)

- Completed Game actions deep‑link to the default Results detail (Win Rate) with filters pre‑applied; users can switch details in place while preserving filters

## Telemetry & Metrics

- Track compute durations and filter usage

## Dependencies

- `SwiftCharts`, Core storage/managers, `DesignSystem`, logging

## Platform Sections (use as needed)

- **iOS**: Rich charts, tables, and highlights; deep links from history/completed game
- **watchOS**: Compact charts and key KPIs; fewer controls with defaults

## Feature Flags & Configuration

- None at v0.3; future deep-link expansion

## Edge Cases & Validation

- Friendly empty states; retry options for heavy queries

## Code Anchors

- Aggregator/service (Core): converts `GameSummary` (and optionally `GameEvent`) into KPI series
- Overview screen and per‑stat Detail views in platform package

## Version Differences

| Version | Behavior changes   | UI updates        | Data schema  | Migration impact |
| ------- | ------------------ | ----------------- | ------------ | ---------------- |
| v0.3    | Overview/Detail    | Basic cards       | Summaries    | None             |
| v0.6    | More KPIs          | Trend lines       | Added fields | Low              |
| v1.0    | Stabilized filters | Deep links polish | Stable       | None             |

### v0.3 Details

- Changes: Overview and basic Detail views

### v0.6 Details

- Changes: Add KPIs and trend lines

### v1.0 Details

- Changes: Deep-link polish and stable filters

## References

- **Code**: Aggregator/services and views
- **Related docs**: [[history]], [[../systems/observability/testing-and-performance]], [[../systems/data/statistics-aggregation]]

## Acceptance Criteria

- Modern SwiftUI patterns used; concurrency rules satisfied
- Deep links open correct detail with filters applied
