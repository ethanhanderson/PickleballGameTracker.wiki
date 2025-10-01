# Design System

- **Document name**: Design System
- **Category**: systems
- **Area**: Core/Foundation/DesignSystem

## Summary

- **Purpose**: Provide only the tokens and utilities that Apple does not already supply as system tokens.
- **Scope**: Size-scale tokens (spacing, corner radius) and cross-view SwiftUI modifiers that use those tokens.
- **Non-goals**: Color tokens, typography tokens, per-component tokens/utilities; duplicating system-provided roles or materials.
- **Outcome**: Consistent, minimal, maintainable foundations that compose cleanly with SwiftUI’s built-in tokens.

### Audience & Owners

- **Audience**: engineers, designers
- **Owners**: iOS/watchOS engineering
- **Last updated**: 2025-09-25
- **Status**: active
- **Version**: vNext (Apple-first tokens)

### Architecture Context

- **Layer**: presentation foundation
- **Entry points**: `DesignSystem` (Core package) - main enum containing all design tokens
- **Dependencies**: SwiftUI
- **Data flow**: None

---

## High-level specification

- **Apple-first**: Use SwiftUI’s own tokens for colors, typography, and materials (e.g., `.font(.title2)`, `.foregroundStyle(.primary)`, `.background(.regularMaterial)`).
- **Tokens-only where missing**: We define size scales for spacing and corner radii using generic scale tokens: `xs`, `sm`, `md`, `lg`, `xl`, `xxl`, `xxxl`. No semantic tokens are used to maintain flexibility and avoid premature abstraction.
- **Utilities as modifiers**: Cross-view layout patterns are expressed as SwiftUI view modifiers that internally use our tokens (e.g., `screenPadding()`, `sectionSpacing()`).
- **Local component concerns**: Components do not receive their own tokens; private component details remain local.
- **Naming**: Tokens use generic size names; utilities are intent-named and parameter-light.
- **Accessibility & platform alignment**: Utilities must preserve Dynamic Type behavior, minimum tap targets, and system look-and-feel.

Validation checklist

- Uses SwiftUI system roles for typography/colors.
- Uses `DesignSystem.Spacing`/`DesignSystem.CornerRadius` scale tokens (`xs`, `sm`, `md`, `lg`, `xl`, `xxl`, `xxxl`) instead of magic numbers.
- Shared layouts use the provided modifiers (`screenPadding()`, `sectionSpacing()`, etc.).
- No per-component tokens introduced.
- No semantic tokens used; only scale tokens for maximum flexibility.

---

## Per-category knowledge

### Spacing tokens

- **Scale (min → max)**: `xs` → `xxxl`
  - Values: `xs=4`, `sm=8`, `md=16`, `lg=24`, `xl=32`, `xxl=48`, `xxxl=64`.
- **Usage**:
  - Use `DesignSystem.Spacing.*` for all spacing needs.
  - Choose the appropriate scale token based on visual hierarchy and layout requirements.
  - Prefer utilities for repeated patterns (see Utilities below).

### Corner radius tokens

- **Scale (min → max)**: `xs` → `xxxl`
  - Values: `xs=4`, `sm=8`, `md=12`, `lg=16`, `xl=20`, `xxl=24`, `xxxl=32`.
- **Usage**:
  - Use `DesignSystem.CornerRadius.*` for all corner radius needs.
  - Choose the appropriate scale token based on visual hierarchy and component type.

### Utilities (SwiftUI modifiers)

- **Design principles**:

  - Implemented as `View` extensions.
  - Should have zero or minimal parameters; values derive from tokens.
  - Must not re-specify colors or type; compose with system tokens in views.

- **Standard utilities** (available today):

  - `screenPadding()` → horizontal padding using `Spacing.xl`.
  - `sectionSpacing()` → vertical spacing using `Spacing.lg`.
  - `headerSpacing()` → top spacing using `Spacing.xl`.
  - `footerSpacing()` → bottom spacing using `Spacing.xl`.
  - `majorSectionSpacing()` → larger vertical separation using `Spacing.lg`.
  - `viewContainerBackground()` → applies brand gradient for navigation container background.

- **Usage guidance**:
  - Use system text and color tokens directly (e.g., `.font(.title2)`, `.foregroundStyle(.primary)`).
  - Apply spacing/radius via scale tokens (`xs`, `sm`, `md`, `lg`, `xl`, `xxl`, `xxxl`); extract repeated patterns with utilities.
  - Avoid magic numbers; prefer the nearest scale token size.

---

## Examples

```swift
VStack(spacing: DesignSystem.Spacing.md) {
  Text("Statistics")
    .font(.title2)                 // Apple token
    .foregroundStyle(.primary)     // Apple token

  StatsContent()
    .padding(DesignSystem.Spacing.lg)  // scale token
    .clipShape(RoundedRectangle(cornerRadius: DesignSystem.CornerRadius.md))  // scale token
}
.screenPadding()                    // utility uses scale token (xl)
.sectionSpacing()                   // utility uses scale token (lg)
```

---

## References

- **Code**:
  - `Core/Foundation/DesignSystem/DesignSystem.swift` (main design system enum with scale tokens: xs, sm, md, lg, xl, xxl, xxxl)
  - `Core/Foundation/DesignSystem/ViewExtensions.swift` (layout utilities and view modifiers)
  - `Core/Foundation/DesignSystem/Accessibility.swift` (accessibility utilities)

## Out of scope

- Color, typography, and materials are provided by SwiftUI. Use system tokens directly in views.
