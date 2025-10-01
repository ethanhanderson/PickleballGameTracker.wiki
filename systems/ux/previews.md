# Previews (Containers & Seeding)

- Document name: Previews
- Category: system
- Area: ux
- Audience & Owners: engineers; iOS/watchOS engineering
- Last updated: 2025-09-29
- Status: active
- Version: v1.1

## Summary

- Purpose: Provide deterministic, in-memory `ModelContainer` setups and seeding utilities for stable SwiftUI previews and tests.
- Scope: Preview containers, autosave policy, seeding strategies.

## Containers

- `PreviewSupport/PreviewContainers` creates in-memory containers with autosave disabled.
- Variants: `container()` (seeded), `emptyContainer()`.

## Seeding

- `PreviewDataSeeder` creates stable datasets for lists, details, and edge cases.
- Keep IDs stable to ensure consistent snapshots.
- `CompletedGameFactory` generates completed games with flexible, builder-style API for custom scenarios.
- **Important**: Completed games must be properly finalized via `GameStore.complete()` to create `GameSummary` records.

## Usage

- Inject container in previews: `.modelContainer(PreviewContainers.container())`.
- Use seeded vs empty variants to demonstrate with/empty states.
- Generate custom game data using `CompletedGameFactory` with proper seeding:

  ```swift
  // Proper seeding with GameStore
  let store = GameStore(context: context)
  let generatedGames = CompletedGameFactory.realisticHistory(count: 10, withinDays: 7)

  for generated in generatedGames {
      context.insert(generated.game)
      try? store.complete(generated.game, at: generated.completionDate)
  }

  // Or for a single game
  let generated = CompletedGameFactory()
      .gameType(.tournament)
      .scores(winner: 15, loser: 13)
      .timestamp(hoursAgo: 2)
      .generateWithDate()

  context.insert(generated.game)
  try? store.complete(generated.game, at: generated.completionDate)
  ```

## References

- Related: [[systems/data/persistence]], [[features/history]], [[features/live-game]], [[systems/runtime/preview-environment]]
- Code: `Core/Data/Persistence/PreviewDataSeeder.swift`, `Core/PreviewSupport/PreviewContainers.swift`, `Core/Support/Preview/CompletedGameFactory.swift`

## Validation checklist

- Previews compile across platform packages when importing Core
- Deterministic seeds ensure stable snapshots
