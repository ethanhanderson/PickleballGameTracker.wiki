# Navigation

- **Document name**: Navigation
- **Category**: systems
- **Area**: cross-cutting (iOS, watchOS)

## Summary

- **Purpose**: Describe navigation patterns, state management, and destination types across iOS and watchOS.
- **Scope**: Tab + stack on iOS with unified navigation state; simple stack on watchOS; destination types and analytics tracking.
- **Outcome**: Readers can follow, extend, and debug navigation safely with consistent state management across all tabs.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-10-02
- **Status**: active
- **Version**: v1.0

## Architecture Context

- **Layer**: presentation
- **Entry points**: iOS `AppNavigationView`; watchOS `WatchGameCatalogView`
- **Dependencies**: SwiftUI
- **Data flow**: User actions → destination types → view pushes/sheets

## Responsibilities

- **Core responsibilities**:
  - Provide predictable, platform-appropriate navigation
  - Encapsulate destinations in typed enums
- **Non-goals**:
  - Business logic inside navigation

## Structure & Key Types

- **Primary types**: iOS `AppNavigationView`, `AppTab`, `GameSectionDestination`, `GameHistoryDestination`; `NavigationDestinationFactory` (if used)
- **File locations**: `Pickleball Score Tracking/Views/Infrastructure/Navigation/*`
- **Initialization**: `NavigationStack` per tab on iOS; single stack on watchOS

## Platform Sections (v0.3)

- **iOS**: `TabView` (Games, History, Search, Statistics, Roster) each hosting a `NavigationStack`; Search uses trailing `.search` role. Deep‑link requests can switch to the Statistics tab. The Active Game opens as a full‑screen cover with a native zoom navigation transition originating from the TabView bottom accessory (Game Preview); a custom drag handle provides sheet‑like swipe‑to‑dismiss. See Apple docs: [ZoomNavigationTransition](https://developer.apple.com/documentation/swiftui/zoomnavigationtransition), [NavigationTransition](https://developer.apple.com/documentation/swiftui/navigationtransition).
- **watchOS**: Single `NavigationStack`; page-style catalog navigation

## AppNavigationState (v1.0)

**Design Decision**: The system uses a centralized `AppNavigationState` class across all tabs to provide:

1. **State Restoration Support**: Infrastructure is in place for saving and restoring navigation paths across app launches
2. **Deep Linking**: All navigation paths can be constructed programmatically for universal link handling
3. **Unified Analytics**: Navigation events are tracked consistently with context and depth metadata
4. **Programmatic Control**: Full stack management (push, pop, reset) enables features like "scroll to top + pop to root"
5. **Maintainability**: Single source of truth eliminates inconsistent patterns across tabs
6. **Testability**: Navigation state can be mocked and tested independently of views

### Structure

`AppNavigationState` is an `@MainActor` `@Observable` class that manages:

- **Navigation path**: `var navigationPath = NavigationPath()` - The type-erased navigation stack
- **Navigation methods**: Tab-specific methods that append destinations and track events
- **Stack management**: Methods to pop, reset, or query the navigation stack
- **Analytics tracking**: Private methods that log navigation events with context

### Navigation Methods by Tab

**Games Tab**:

- `navigateToSection(_:)` - Navigate to a game catalog section
- `navigateToSectionDetail(_:)` - Navigate to section detail
- `navigateToGameDetail(_:)` - Navigate to game type detail
- `trackGameDetailNavigation(_:)` - Track game detail navigation
- `trackSectionNavigation(_:)` - Track section navigation

**History Tab**:

- `navigateToHistoryDetail(gameId:)` - Navigate to completed game detail
- `navigateToGameDetail(game:)` - Convenience method accepting a Game instance
- `navigateToArchive()` - Navigate to archived games list
- `trackHistoryNavigation(_:)` - Track history navigation events

**Statistics Tab**:

- `navigateToStatDetail(_:)` - Navigate to statistics detail view
- `trackStatNavigation(_:)` - Track statistics navigation with destination type

**Roster Tab**:

- `navigateToRosterDetail(_:)` - Navigate to player or team detail
- `trackRosterNavigation(_:)` - Track roster navigation with identity type

**Stack Management**:

- `popToRoot()` - Clear all navigation and return to tab root
- `popLast()` - Remove the last destination from the stack
- `isAtRoot` - Query if navigation stack is empty
- `navigationDepth` - Get current stack depth
- `canGoBack` - Check if back navigation is possible

**State Restoration** (Future):

- `saveState()` - Placeholder for persisting navigation state
- `restoreState()` - Placeholder for recovering navigation state

### Usage Pattern

All tab views follow this consistent pattern:

```swift
struct TabView: View {
    @State private var navigationState = AppNavigationState()

    var body: some View {
        NavigationStack(path: $navigationState.navigationPath) {
            // Content with NavigationLinks
            NavigationLink(value: DestinationType.someCase) {
                ComponentCard(data: data)
            }
            .buttonStyle(.plain)
            .simultaneousGesture(
                TapGesture().onEnded {
                    navigationState.trackNavigation()
                }
            )
        }
        .navigationDestination(for: DestinationType.self) { destination in
            // Handle destination routing
        }
    }
}
```

The `.simultaneousGesture` pattern allows analytics tracking without interfering with the `NavigationLink`'s built-in tap handling, ensuring navigation occurs while logging is captured.

### Destination Types

Each feature area defines its own destination enum:

- `GameSectionDestination` - Games catalog navigation (sections, game types)
- `GameHistoryDestination` - History navigation (completed games, archive)
- `StatDetailDestination` - Statistics navigation (win rate, serve win, trends, streaks)
- `RosterDestination` - Roster navigation (player detail, team detail)

All destination types are:

- `Hashable` for navigation stack compatibility
- `Sendable` for strict concurrency compliance
- Enum-based for compile-time safety

### Analytics & Logging

Navigation tracking captures:

- **Event type**: `.actionTapped` for user-initiated navigation
- **Message**: Descriptive flow (e.g., "history → completed")
- **Metadata**: Context like `gameId`, destination type, navigation depth
- **Level**: `.info` for user actions, `.debug` for system events

This provides comprehensive telemetry for understanding user navigation patterns and debugging navigation issues.

## Data & Persistence

- **Models**: N/A
- **Container**: N/A
- **Storage**: N/A

## State & Concurrency

- **UI isolation**: All navigation state and methods are `@MainActor`
- **Observable state**: `AppNavigationState` is an `@Observable` class that stores the `NavigationPath` and provides navigation methods
- **Actors/Sendable**: Destination types are `Hashable` and `Sendable` for type-safe navigation
- **Unified pattern**: All tab views use a consistent pattern with `@State private var navigationState = AppNavigationState()` and `NavigationStack(path: $navigationState.navigationPath)`

## Navigation & UI

- **Patterns**: Use value-typed destinations wrapped in `NavigationLink`; track navigation with `.simultaneousGesture`
- **Destinations**: `GameSectionDestination`, `GameHistoryDestination`, `StatDetailDestination`, `RosterDestination`
- **Components**: Interactive cards (GameTypeCard, CompletedGameCard, IdentityCard) wrapped in NavigationLink with `.buttonStyle(.plain)`
- **Design System**: Tabs and titles styled with tokens; container backgrounds applied within feature views using `DesignSystem.Colors.primary.gradient` (avoid attaching backgrounds at the TabView level)
- **NavigationLink styling**: Always apply `.buttonStyle(.plain)` to prevent default button styling from interfering with custom card designs

## SwiftUI Preview Stability (guardrails)

- **Stable identities (MUST)**: Any grouped/list item types MUST have stable, content-derived `id` (e.g., `var id: String { title }`). Avoid `UUID()` for `Identifiable` unless the instance is persistent across recomputations.
- **Destination placement (MUST)**: Attach `.navigationDestination(for:)` directly to the `NavigationStack` (or immediately chained) instead of deep inside child containers.
- **Nested scroll/lazy views (SHOULD NOT)**: Avoid nested `ScrollView` and nested `LazyVStack`/`LazyHStack`. Prefer a single outer `ScrollView` with inner `VStack` sections. History implements this via `HistoryView` → `ScrollView` and `HistoryGroupedList` using `VStack`.
- **Lazy to non-lazy (SHOULD)**: If previews show recursion or AttributeGraph churn, replace inner `LazyVStack` with `VStack` in subsections.
- **Icons/labels (MUST)**: Never pass empty SF Symbols to `Label(systemImage:)`. Use conditional `HStack { Image(...); Text(...) }` instead.

### Preview acceptance checklist (additive)

- **Stable IDs**: Lists/sections use stable identifiers (no regenerating `UUID()`).
- **Single scroll owner**: Only one `ScrollView` in the composition tree for a screen.
- **Destinations**: `.navigationDestination` is chained at the `NavigationStack` level.
- **No empty symbols**: No `Label(systemImage: "")`.
- **History conformance**: `HistoryView` attaches destinations at stack level; groups use content-derived stable IDs; child sections are `VStack`.

## Systems Integration

- **Logging**: Track navigation events in `AppNavigationState`
- **Sync**: Active game sheet entry when game present
- **Haptics**: Optional feedback on selection

## Error Handling

- **Typed errors**: N/A
- **User surfaces**: Graceful fallbacks for missing destinations

## Testing & Performance

- **Tests**: Destination routing and path management
- **Performance**: Keep stacks shallow on watchOS; avoid heavy view trees

## Open Questions & Future Work

- **Gaps**: Universal link hosting and server-side token validation (planned v0.6)
- **Planned extensions**: Search route expansion

## References

- **Code**:
  - `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/AppNavigationView.swift`
  - `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/State/AppNavigationState.swift`
  - `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/NavigationTypes.swift`
  - `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/GameSectionDestination.swift`
  - `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/NavigationDestinationFactory.swift`
- **Related docs**:
  - `features/games.md`, `features/history.md`, `features/statistics.md`
  - `systems/ux/deep-linking.md`
  - `systems/runtime/state-management.md`
  - `systems/observability/logging.md`

## Code path anchors

- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/AppNavigationView.swift` - Root tab-based navigation
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/State/AppNavigationState.swift` - Centralized navigation state
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/NavigationTypes.swift` - Tab and destination enums
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/App/Navigation/GameSectionDestination.swift` - Games catalog destinations
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/History/Screens/HistoryView.swift` - History navigation implementation
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Statistics/Screens/StatisticsHomeView.swift` - Statistics navigation
- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Features/Roster/Screens/RosterView.swift` - Roster navigation

## Starter queries

- Where are navigation events logged? → `AppNavigationState` tracking methods
- How does a deep link become a typed destination? → `DeepLinkResolver` → `AppNavigationState.navigate*` methods
- How do I add a new navigation destination? → Add case to appropriate destination enum, handle in `.navigationDestination(for:)`
- Why use `.simultaneousGesture` for tracking? → Allows analytics without blocking NavigationLink tap handling
- How do I test navigation? → Mock `AppNavigationState` and verify path changes

---

## Version Differences

| Version | Key Changes                                                                                         |
| ------- | --------------------------------------------------------------------------------------------------- |
| v0.3    | Basic NavigationStack per tab; mixed patterns (local path arrays, implicit stacks)                  |
| v0.6    | (not implemented)                                                                                   |
| v1.0    | Unified `AppNavigationState` across all tabs; consistent tracking; state restoration infrastructure |

### v0.3 Baseline

Initial navigation implementation with:

- TabView with NavigationStack per tab
- Mixed navigation patterns (some tabs used local path arrays, others had implicit navigation)
- No centralized analytics tracking
- Limited programmatic navigation support

### v1.0 Implementation

Unified navigation system with:

- Centralized `AppNavigationState` used by all tabs (Games, History, Statistics, Search, Roster)
- Consistent navigation pattern: `NavigationStack(path: $navigationState.navigationPath)`
- Comprehensive analytics tracking with `.simultaneousGesture` pattern
- Full programmatic navigation support (push, pop, reset, depth queries)
- State restoration infrastructure (placeholders ready for implementation)
- Type-safe destination enums for all navigation flows
- NavigationLink wrappers with `.buttonStyle(.plain)` for custom card styling

---

## Validation checklist (must meet for acceptance)

- Baseline validation: see `docs/systems/observability/validation-baseline.md`
- **Swift 6.2 strict; iOS 17+ / watchOS 11+ targets** respected; no concurrency warnings
- **UI on `@MainActor`**; shared types are **`Sendable`**; actor boundaries clear
- **Modern SwiftUI**: `NavigationStack`, `@Observable`/`@Bindable`
- **DesignSystem-first**: no hardcoded colors/spacing/typography
- **SwiftData**: single app-level container; proper schema usage
- **Typed errors** with `LocalizedError` where user-visible
- **Tests**: persistence, concurrency, and core UI behaviors covered
