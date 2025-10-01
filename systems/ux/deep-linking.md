# Deep Linking

- **Document name**: Deep Linking
- **Category**: systems
- **Area**: cross-cutting (iOS, watchOS)

## Summary

- **Purpose**: Define link formats, routing, and security for opening in-app destinations from URLs/QR codes (game types, author profiles, completed game shares).
- **Scope**: Universal links and custom scheme; link resolution to typed destinations; expiring share links for completed games.
- **Outcome**: Deterministic navigation and safe sharing that respects privacy and platform conventions.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-09-28
- **Status**: active
- **Version**: v1.0

## Architecture Context

- **Layer**: presentation (navigation) + domain (resolver) + data (share token store)
- **Entry points**: App open URL handler; QR scanner; share sheet
- **Dependencies**: Navigation system, logging, storage, (future) cloud
- **Data flow**: URL → `DeepLinkResolver` parse/validate → map to destination/value types → navigate; for shares: token lookup/validation → navigate or show error

## Link Formats

- **Universal link**: `https://matchtally.app/<entity>/<id>[?params]`
- **App scheme**: `matchtally://<entity>/<id>[?params]`

### Route Mapping

| Route                             | Destination             | Params              | Notes                                 |
| --------------------------------- | ----------------------- | ------------------- | ------------------------------------- |
| `/gametype/{gameTypeId}`          | Game Type detail        | —                   | Public types only                     |
| `/author/{authorId}`              | Author profile          | —                   | Public author page                    |
| `/game/{completedGameId}`         | Completed Game detail   | `token` (required)  | Token must be valid and unexpired     |
| `/player/{playerId}`              | Player detail           | —                   | v0.6 sharing                          |
| `/team/{teamId}`                  | Team detail             | —                   | v0.6 sharing                          |
| `/stats/game/{gameId}`            | Statistics tab → Detail | optional filters    | Pre-applied filters for specific game |
| `/statistics/gametype/{gameType}` | Statistics tab → Detail | date range optional | Filters by game type                  |
| `/stats?gameId=...&gameType=...`  | Statistics tab → Detail | query params        | Universal-link variant                |

- **QR codes**: Encode the universal link; scanner opens the same routes

## Security & Privacy

- **ShareToken**: Signed, time-limited token; durations: 1h, 1d, 7d, 30d, indefinite; scoped to completed game id
- **Validation**: Reject missing/expired/invalid tokens; no PII in links; log reason codes
- **Visibility**: Private data remains user-owned; public game types accessible by id

## Navigation & UI

- **Mapping**: Resolver maps to `GameTypeDetail`, `AuthorProfileView`, `CompletedGameDetailView`, `IdentityDetailView` (players/teams), and `Statistics` tab routing
- **Failure surfaces**: Friendly error state with retry/dismiss; option to open app home
- **Design System**: Consistent error/empty states

## Systems Integration

- **Logging**: Emit events on resolve success/failure with minimal metadata
- **Storage**: Token issuance/validation via storage layer; background cleanup of expired tokens
- **Sync**: Future cloud token verification on server (v0.6+)

## Error Handling

- **Typed errors**: `invalidLink`, `expiredToken`, `notFound`, `unauthorized` (as `LocalizedError`)
- **User surfaces**: Clear messages; no sensitive detail

## Testing & Performance

- **Tests**: Resolver parsing, token validation, navigation mapping, QR encoding/decoding
- **Performance**: Lightweight parsing; cache recent resolutions; avoid blocking main thread

## Open Questions & Future Work

- **Gaps**: Domain choice for universal links; server validation for tokens
- **Planned extensions**: Player/team sharing deep links; invite links and deep links for presets

## References

- **Code**: `PickleballGameTrackerCorePackage/Sources/Core/Services/DeepLinkResolver.swift`, `PickleballGameTrackerCorePackage/Sources/Core/Services/DeepLinkBus.swift`, `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/AppNavigationView.swift`
- **Related docs**: [[navigation]], [[../../features/completed-game-view]], [[../../features/game-type-creation]], [[../../features/author-profiles]], [[../../features/player-team-management]]

## Validation checklist (must meet for acceptance)

- Baseline validation: see `docs/systems/observability/validation-baseline.md`
- **Swift 6 strict** respected; no concurrency warnings
- **UI on `@MainActor`**; shared types are **`Sendable`**
- **Typed errors** with `LocalizedError` where user-visible
- **Tests**: parsing, mapping, and token flows covered
