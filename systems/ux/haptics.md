# Haptics

- **Document name**: Haptics
- **Category**: systems
- **Area**: SharedGameCore

## Summary

- **Purpose**: Document how haptic feedback is provided across platforms.
- **Scope**: Current service-based approach on iOS; watchOS current state and planned migration; excludes custom per-feature effects.
- **Outcome**: Readers can trigger appropriate feedback consistently and understand the migration path.

## Audience & Owners

- **Audience**: engineers, testers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-01-11
- **Status**: updated
- **Version**: v0.4 modernized

## Architecture Context

- **Layer**: cross-cutting UI service
- **Entry points**: iOS via `HapticFeedbackService` (UIKit generators); watchOS currently via WatchKit in core service; planned migration to SwiftUI `SensoryFeedback`
- **Dependencies**: SwiftUI, UIKit (iOS), WatchKit (watchOS current), platform feedback APIs
- **Data flow**:
  - iOS: Views invoke `HapticFeedbackService` methods (e.g., `scoreAction()`, `timerToggle()`).
  - watchOS (current): Core service calls WatchKit haptics. Planned: views use `.sensoryFeedback()` with state-driven triggers.

## Responsibilities

- **Core responsibilities**:
  - Provide lightweight, platform-aware haptic feedback
  - Standardize which actions produce feedback across iOS and watchOS
  - Prepare for declarative SwiftUI feedback on all platforms
- **Non-goals**:
  - Complex feedback scheduling or audio integration
  - Maintaining duplicate service implementations across packages (to be consolidated)

## Structure & Key Types

- **Primary types**:
  - iOS: `HapticFeedbackService` (service using UIKit generators)
  - watchOS (current): Core `HapticFeedbackService` using WatchKit
  - Planned: SwiftUI `SensoryFeedback` and `.sensoryFeedback()` modifier
- **File locations**:
  - iOS service in `PickleballGameTrackerPackage/Sources/GameTrackerFeature/Core/Services/HapticFeedbackService.swift`
  - Core service in `PickleballGameTrackerCorePackage/Sources/Core/Platform/Haptics/HapticFeedbackService.swift`
- **Initialization**: Services are singletons; no explicit init required in views

## Platform Sections

### Implementation Pattern

- **Current (iOS)**: Imperative calls into `HapticFeedbackService` from interaction points (buttons, state changes)
- **Current (watchOS)**: Core service triggers WatchKit haptics
- **Planned (all platforms)**: Use `@State` triggers with `.sensoryFeedback()` for declarative, state-driven feedback

### Feedback Mapping

- **Score increment**: medium impact (iOS service)
- **Serve change / minor state**: light impact
- **Timer toggle**: medium impact
- **Game complete**: success notification
- **Errors**: error notification

### Example Usage Patterns

```swift
// iOS: Imperative service-based
Button("Score") {
  // ... scoring logic ...
  HapticFeedbackService.shared.scoreAction()
}
```

```swift
// Planned declarative approach (both platforms)
@State private var scoreTrigger = false

Button("Score") { scoreTrigger.toggle() }
.sensoryFeedback(.impact(weight: .light), trigger: scoreTrigger)
```

## Data & Persistence

- **Models**: N/A
- **Container**: N/A
- **Storage**: N/A

## State & Concurrency

- **UI isolation**: Called from `@MainActor` views
- **Observable state**: N/A
- **Actors/Sendable**: N/A

## Navigation & UI

- **Patterns**: Trigger on score increment, start/pause, completion, and navigation actions
- **Destinations**: N/A
- **Components**: Integrated with interactive controls using callback pattern for component communication
- **Design System**: Complements visual tokens; not a replacement
- **Modern API**: Uses SwiftUI `SensoryFeedback` instead of legacy WatchKit APIs

## Systems Integration

- **Logging**: Optional logs on trigger for debugging
- **Sync**: N/A
- **Haptics**: Consolidate to a single service or fully migrate to declarative triggers

## Error Handling

- **Typed errors**: N/A
- **User surfaces**: N/A

## Testing & Performance

- **Tests**: Validate invocation points; skip device-specific feedback in CI
- **Performance**: Minimal overhead; debounce if needed

## Open Questions & Future Work

- **Recent updates**: Introduced iOS service and core service; duplication exists
- **Gaps**: Fine-grained feedback mapping per action, user settings integration
- **Planned extensions**: Consolidate duplicate services; migrate watchOS to SwiftUI `SensoryFeedback`; add user settings for feedback intensity/customization

## References

- **Code**: Integrated directly into SwiftUI views using `SensoryFeedback` and `.sensoryFeedback()` modifier
- **Apple Documentation**: [SensoryFeedback](https://developer.apple.com/documentation/swiftui/sensoryfeedback), [View.sensoryFeedback(\_:trigger:condition:)](<https://developer.apple.com/documentation/swiftui/view/sensoryfeedback(_:trigger:condition:)>)
- **Related docs**: `docs/features/active-game.md`

---

## Validation checklist (must meet for acceptance)

- **Swift 6.2 strict; iOS 17+ / watchOS 11+ targets** respected; no concurrency warnings
- **UI on `@MainActor`**; shared types are **`Sendable`**; actor boundaries clear
- **DesignSystem-first**: no hardcoded colors/spacing/typography
- **Consistency**: Either one consolidated service or declarative triggers across platforms
- **Tests**: Invocation points validated; device-specific feedback not asserted in CI
