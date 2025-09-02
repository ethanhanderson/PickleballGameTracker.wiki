# Player & Team Management

- **Document name**: Player & Team Management
- **Category**: features
- **Area**: cross-cutting (iOS authoring; watchOS composition)

## Summary

- **Purpose**: Manage player profiles and teams; bind them to game types and presets to speed game creation.
- **Scope**: iOS can add/edit/delete (archive) players and teams; watchOS composes new teams from existing players and starts games from presets.
- **Outcome**: Faster, consistent setup with rich identity (avatars/icons) and safe history.

## Audience & Owners

- **Audience**: engineers, testers, designers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-08-15
- **Status**: implemented (v0.3)
- **Version**: v0.3

## Architecture Context

- **Layer**: presentation (management UIs) | domain (profiles/teams/presets) | data (local-first; cloud-ready)
- **Entry points**: iOS `Players & Teams` tab → Player/Team lists → Detail/Edit; iOS Game Detail actions → Start from Preset; watchOS catalog → Start Game sheet (Presets or New)
- **Dependencies**: `SharedGameCore` storage/managers, `DesignSystem`, logging, persistence
- **Data flow**: Create/edit/archive → persist → available in presets and start flows; history references archived players immutably

## Responsibilities

- **Core responsibilities**:
  - Player profiles: name (required); optional avatar (photo/library/files), icon (curated/SF Symbols/emoji + background), skill, preferred hand, notes
  - Teams: named collections of players (any length), optional avatar/icon/metadata; suggest recent compatible game types
  - Presets: bind players/teams to a specific game type; editable and local to user
  - WatchOS: compose teams from existing players; start from preset or pick players/teams
  - Duplicates & archival: merge/ignore duplicate players; archive players/teams tied to history instead of hard-delete
- **Non-goals**:
  - Complex roster permissions

## Player & Team Sharing (v0.6 planned)

- **Purpose**: Enable users to share player profiles and teams with other app users via shareable links, similar to sharing contacts.
- **Scope**: iOS share button in identity detail views; link generation and deep linking to recipient's installed app.
- **Outcome**: Easy sharing of players/teams between users' devices with deep linking support.

### Sharing Flow

- **Entry point**: Share button (system share icon) in `RosterIdentityDetailView` toolbar
- **Link generation**: Creates shareable universal/app scheme link: `https://matchtally.app/player/{playerId}` or `https://matchtally.app/team/{teamId}`
- **Recipient experience**: Link opens recipient's app directly to the shared player/team detail view (deep linking)
- **Fallback**: If app not installed, universal link opens web fallback (planned for v0.6)

### Link Format & Security

- **Universal link**: `https://matchtally.app/player/{playerId}` → Player detail
- **App scheme**: `matchtally://player/{playerId}` → Player detail (same for teams)
- **Team link**: `https://matchtally.app/team/{teamId}` → Team detail
- **Privacy**: Links contain only IDs; recipient must have app installed to view content
- **Security**: No sensitive data in URLs; content access controlled by local app permissions

### UI Integration (v0.3)

- **Share button**: Added to `RosterIdentityDetailView` toolbar using `ShareLink` with generated URL
- **System integration**: Uses iOS share sheet for distribution (Messages, Mail, AirDrop, etc.)
- **Visual feedback**: Standard iOS share icon; haptic feedback on tap
- **Error handling**: Graceful fallback if link generation fails

### Deep Linking Integration

- **Resolver mapping**: `DeepLinkResolver` maps `/player/{id}` and `/team/{id}` to identity detail views
- **Navigation**: Direct navigation to `RosterIdentityDetailView` with shared identity pre-selected
- **Not found handling**: Clear error message if shared player/team doesn't exist or isn't accessible

## Structure & Key Types

- **Primary types**: `PlayerProfile`, `TeamProfile`, `GameTypePreset`
- **File locations**: Core models/services under `PickleballGameTrackerCorePackage/Sources/Core/*`; iOS tab views under `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Roster/*`
- **Initialization**: Managers expose CRUD; views bind via `@Environment(\.modelContext)` and observable state

## Platform Sections (use as needed)

- **iOS**: Full CRUD for players/teams; preset creation from Game Detail actions (preset is first button); duplicate merge tool; archive/restore players/teams via Archive view; share button in identity detail views (v0.3 UI, v0.6 functionality)
- **watchOS**: Start sheet lists presets; or compose new team from existing players per game type requirements; no new player creation

## Data & Persistence

- **Models**: Player/Team with optional media and attributes; presets map to `GameType` IDs
- **Container**: Standard app container; schema forward-compatible with cloud
- **Storage**: Saved locally and mirrored to database in future; anonymous players allowed and persisted

## State & Concurrency

- **UI isolation**: `@MainActor` views
- **Observable state**: Lists with filters/search; edit forms with validation
- **Actors/Sendable**: Value types for identities; safe references from history

## Navigation & UI

- **Patterns**: Tab lists → detail/edit; Game Detail action group with “Start from Preset” first; watchOS catalog → play → sheet for presets or new
- **Destinations**: Player detail, Team detail, Preset editor, Merge duplicates, Archive view
- **Roster Identity View (iOS)**:
  - **Entry**: `RosterHomeView` lists players/teams using `RosterIdentityCard`; tapping navigates to `RosterIdentityDetailView`; Archive toolbar item navigates to `RosterArchiveView`.
  - **Model-driven UI**: Accepts `RosterIdentityCard.Identity` which wraps either `PlayerProfile` (with optional team count) or `TeamProfile`.
  - **Header**: Large avatar (photo or SF Symbol fallback), display name, and secondary text (player: skill + team count; team: member count).
  - **Details section**: Top section showing skill level and preferred hand as cards for players; team info cards for teams.
  - **Player sections**: Placeholder stats grid (Games Played, Win Rate, Points, Aces) for future integration; teams this player belongs to.
  - **Team sections**: Member list with mini avatars and skill labels; placeholder stats grid (Games Played, Win Rate, Total Points, Avg Score).
  - **Share functionality**: Toolbar share button (system share icon) generates shareable link; uses iOS share sheet for distribution.
  - **Design system**: Uses `DesignSystem.Colors`, `DesignSystem.Typography`, `DesignSystem.Spacing`, rounded rectangles, and neutral surfaces; `.glassEffect` used in list sections.
  - **Accessibility**: Combined header element (`rosterIdentity.header`), section IDs (`rosterIdentity.player.details`, `rosterIdentity.team.details`); avatar marked hidden for VoiceOver when decorative; share button labeled appropriately.
  - **State**: View isolated with `@MainActor`; data provided via navigational value and composed models; no direct storage access in the view.
  - **Previews**: Player and Team previews backed by `PreviewGameData` with `modelContainer`.
- **Components**: Avatar/icon pickers (photo/library/files/SF Symbols/emoji with color), compatibility suggestions for teams, share button with system share icon
- **Design System**: Use tokens; consistent cards/lists/forms

## Systems Integration

- **Logging**: CRUD and merge events; preset usage; anonymous player flags (non-PII); share link generation and recipient opens
- **Sync**: Local-first; mirror to cloud later; IDs stable for migration
- **Haptics**: Feedback on merges, saves, start-from-preset, and share actions
- **Deep Linking**: Integration with `DeepLinkResolver` for shared player/team links; maps to identity detail views

## Error Handling

- **Typed errors**: Validation, media import failures, merge conflicts; `LocalizedError`
- **User surfaces**: Inline field errors, conflict resolution sheets

## Testing & Performance

- **Tests**: CRUD flows; preset binding; duplicate detection/merge; archival references in history; archive/restore functionality; share link generation; deep link resolution for shared players/teams
- **Performance**: Lazy lists; debounce searches; efficient media handling; lightweight share link generation

## Deterministic Commands

- Use workspace and scheme names for this repo:
  - iOS: `xcodemake -workspace PickleballGameTracker.xcworkspace -scheme PickleballGameTracker -configuration Debug -destination platform=iOS\ Simulator,name=iPhone\ 16 build`
  - watchOS: `xcodemake -workspace PickleballGameTracker.xcworkspace -scheme PickleballGameTrackerWatch -configuration Debug -destination platform=watchOS\ Simulator,name=Apple\ Watch\ Series\ 10\ (46mm) build`

## Test touchpoints

- Extend: `SharedGameCore/Tests/SharedGameCoreTests/SwiftDataIntegrationTests.swift`
- New (as needed): Player/Team CRUD, preset binding, duplicate merge scenarios
- Added: `SharedGameCore/Tests/SharedGameCoreTests/PlayerTeamManagerTests.swift`

## Change impact

- **Affected modules**: SharedGameCore, iOS
- **Risks & mitigations**:
  - Concurrency across actors when mutating storage → isolate via `SwiftDataGameManager` APIs
  - Data integrity during merges → deterministic rules; tests cover edge cases

## Open Questions & Future Work

- **Gaps**: Automatic duplicate detection heuristics; team compatibility scoring
- **Planned extensions**: Cloud merge rules; player/team sharing with deep linking (v0.6); sharing presets within an account (v0.6+)

## References

- **Code**: Core models/services; iOS views (`RosterHomeView`, `RosterIdentityCard`, `RosterIdentityDetailView`, `RosterArchiveView`)
- **Related docs**: `docs/features/games.md`, `docs/systems/data/persistence.md`, `docs/systems/runtime/state-management.md`, `docs/systems/ux/deep-linking.md`

## Validation checklist (must meet for acceptance)

- **Swift 6.2 strict; iOS 17+ / watchOS 11+ targets** respected; no concurrency warnings
- **UI on `@MainActor`**; shared types are **`Sendable`**; actor boundaries clear
- **Modern SwiftUI**: `NavigationStack`, `@Observable`/`@Bindable`
- **DesignSystem-first**: no hardcoded colors/spacing/typography
- **SwiftData**: single app-level container; proper schema usage
- **Typed errors** with `LocalizedError` where user-visible
- **Tests**: CRUD, merge, presets, archival referenced by history covered
