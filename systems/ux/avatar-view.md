# AvatarView — Reusable Avatar Component

- **Document name**: AvatarView Component
- **Category**: systems
- **Area**: presentation (iOS, watchOS)
- **Component location**: `GameTrackerFeature/UI/Components/AvatarView.swift`

## Summary

- **Purpose**: Provide a flexible, accessible avatar component that displays either photos or icons with consistent styling and behavior.
- **Scope**: Reusable across iOS and watchOS targets for displaying user/team avatars in lists, cards, and detail views.
- **Outcome**: Consistent avatar presentation with proper accessibility, multiple display modes, and easy configuration.

## Audience & Owners

- **Audience**: iOS/watchOS engineers, UI designers
- **Owners**: iOS/watchOS engineering team
- **Last updated**: 2025-09-16
- **Status**: active
- **Version**: v1.0

## Component Overview

AvatarView is a SwiftUI component that renders circular avatars in two modes:

1. **Photo avatars**: Display user-uploaded images without background circles for a clean, direct appearance
2. **Icon avatars**: Display SF Symbols with colored background circles, shadows, and gradients

The component automatically handles archived states, accessibility, and provides multiple convenience initializers for common use cases.

## Usage Examples

### Basic Configuration (Recommended)

```swift
// Icon avatar
AvatarView(configuration: .init(
  symbolName: "person.fill",
  tintColor: .blue,
  style: .card
))

// Photo avatar
AvatarView(configuration: .init(
  imageData: photoData,
  style: .card
))
```

### Using Convenience Initializers

```swift
// From PlayerProfile
AvatarView(player: playerProfile, style: .small)

// From TeamProfile
AvatarView(team: teamProfile, style: .detail)

// Legacy style (still supported)
AvatarView(
  avatarImageData: data,
  iconSymbolName: "star.fill",
  iconTintColor: .blue,
  style: .card
)
```

## Configuration Options

### Display Modes

- **Photo Mode**: When `imageData` is provided, displays the image without background circle
- **Icon Mode**: When `imageData` is `nil`, displays SF Symbol with colored background circle

### Available Styles

| Style     | Size    | Use Case                         |
| --------- | ------- | -------------------------------- |
| `.small`  | 38x38pt | Navigation bars, compact layouts |
| `.card`   | 58x58pt | Profile cards, lists             |
| `.detail` | 60x60pt | Detailed profile views           |

### Configuration Properties

```swift
struct Configuration {
  let imageData: Data?           // Photo data (overrides icon display)
  let symbolName: String?        // SF Symbol name (defaults to "person.fill")
  let tintColor: AppleSystemColor? // Icon/background color (defaults to .green)
  let style: Style               // Size and visual style (defaults to .card)
  let isArchived: Bool          // Grayscale treatment (defaults to false)
  let isDecorative: Bool        // Accessibility treatment (defaults to true)
}
```

## Visual Behavior

### Photo Avatars

- Display the image in full circular space
- No background circle
- Apply grayscale filter when archived
- Automatic fallback to icon if image data is invalid

### Icon Avatars

- Display SF Symbol with colored background circle
- Apply gradient to background and icon
- Add shadow effects for depth
- Use smaller content area within background circle
- Gray color treatment when archived

## Accessibility

- **Decorative avatars** (`isDecorative: true`): Hidden from VoiceOver
- **Semantic avatars** (`isDecorative: false`): Provide "Profile photo" or "Profile icon" labels
- Proper contrast ratios maintained
- Screen reader friendly descriptions

## Integration Patterns

### In Lists and Cards

```swift
HStack(spacing: DesignSystem.Spacing.md) {
  AvatarView(player: player, style: .small)
  VStack(alignment: .leading) {
    Text(player.name)
    Text(player.skillLevel.displayName)
  }
}
```

### In Navigation

```swift
ToolbarItem(placement: .principal) {
  HStack {
    AvatarView(team: team, style: .small)
    Text(team.name)
  }
}
```

### In Detail Views

```swift
VStack(spacing: DesignSystem.Spacing.lg) {
  AvatarView(player: player, style: .detail)
  Text(player.name)
    .font(DesignSystem.Typography.title)
}
```

## State Handling

### Archived State

- Automatically applies when `isArchived: true` or when profile is archived
- Photo avatars: Apply grayscale filter
- Icon avatars: Use gray color instead of specified tint

### Loading States

- Component handles invalid image data gracefully
- Falls back to icon display when photo data is corrupt
- No loading indicators (keep component simple)

## Design System Integration

### Colors

- Uses `DesignSystem.AppleSystemColor` for tint options and maps persisted accents from `StoredRGBAColor` when present
- Supports all standard system colors (blue, green, orange, red, purple, pink, teal, indigo, brown, gray)
- Automatic fallback to green when no color specified
- See color persistence pattern: [[model-ValueAndDTOs]], [[model-PlayerProfile]], [[model-TeamProfile]]

### Spacing and Sizing

- All dimensions follow consistent design tokens
- Responsive to different style requirements
- Maintains proper touch targets and accessibility guidelines

## Performance Considerations

- **Efficient rendering**: Uses SwiftUI's built-in image handling
- **Memory conscious**: Works with Data directly, no unnecessary conversions
- **GPU optimized**: Leverages SwiftUI's compositing for smooth animations

## Testing

### Preview Coverage

- Icon avatars with different colors and styles
- Photo avatars with different styles
- Archived state demonstrations
- Accessibility configurations
- All three style variants

### Integration Testing

- Verify with real PlayerProfile/TeamProfile data
- Test archived state combinations
- Validate accessibility behavior

## Migration Guide

### From Legacy Usage

```swift
// Old way (still works)
AvatarView(
  avatarImageData: player.avatarImageData,
  iconSymbolName: player.iconSymbolName,
  iconTintColor: player.iconTintColor,
  style: .card
)

// New recommended way
AvatarView(player: player, style: .card)
```

### From Direct Configuration

```swift
// Old way
AvatarView(
  avatarImageData: nil,
  iconSymbolName: "star.fill",
  iconTintColor: .blue,
  style: .card
)

// New way
AvatarView(configuration: .init(
  symbolName: "star.fill",
  tintColor: .blue,
  style: .card
))
```

## Common Patterns

### Profile Lists

```swift
ForEach(players) { player in
  HStack {
    AvatarView(player: player, style: .card)
    Text(player.name)
  }
}
```

### Team Selection

```swift
ScrollView {
  LazyVGrid(columns: [GridItem(.adaptive(minimum: 100))]) {
    ForEach(teams) { team in
      VStack {
        AvatarView(team: team, style: .card)
        Text(team.name)
          .font(.caption)
      }
    }
  }
}
```

## Troubleshooting

### Common Issues

**Avatar not showing image**

- Verify image data is valid PNG/JPEG format
- Check image size (component handles large images efficiently)
- Ensure data is not corrupted

**Wrong color showing**

- Verify `AppleSystemColor` usage (not SwiftUI `Color`)
- Check archived state (forces gray color)

**Accessibility issues**

- Set `isDecorative: false` for semantic avatars
- Test with VoiceOver enabled

## References

### Code Location

- `PickleballGameTrackerPackage/Sources/GameTrackerFeature/UI/Components/AvatarView.swift`

### Related Components

- `IdentityCard` - Uses AvatarView in profile cards
- `PlayerProfile` - Data source for player avatars
- `TeamProfile` - Data source for team avatars

### Related Documentation

- `docs/systems/ux/view-architecture.md` - General SwiftUI patterns
- `docs/systems/ux/design-system.md` - Color and styling tokens
- `docs/architecture/shared-core.md` - Player/Team profile models

---

## Validation Checklist

- [ ] Component renders correctly in both photo and icon modes
- [ ] All three styles display properly on target devices
- [ ] Archived state applies correct visual treatment
- [ ] Accessibility labels work with VoiceOver
- [ ] Integration with PlayerProfile/TeamProfile works correctly
- [ ] Performance is acceptable with large images
- [ ] Previews build and display correctly
- [ ] No hardcoded colors or spacing (uses DesignSystem tokens)
