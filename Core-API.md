# Core API

The Garnish Core API provides two essential functions that solve the most common color contrast challenges in app development. Both functions are designed to be simple, powerful, and WCAG-compliant.

## 🎯 The Two Core Functions

### 1. `contrastingShade(of:)` - Monochromatic Contrast

**Use Case**: "I have blue, give me a shade of blue that looks good against blue"

Generate a contrasting shade of the same color - perfect for creating depth, shadows, or subtle contrasts while maintaining color harmony.

```swift
// Class method
let contrastingBlue = try Garnish.contrastingShade(of: .blue)

// Convenience extension 
let contrastingBlue = try Color.blue.contrastingShade()
```

**Advanced Usage:**
```swift
let shade = try Garnish.contrastingShade(
    of: .blue,
    using: .luminance,        // Brightness calculation method
    blendAmount: 0.8          // How much to blend (0.0-1.0)
)
```

**Parameters:**
- `color: Color` - The base color to create a contrasting shade from
- `method: BrightnessMethod` - Calculation method (`.luminance` or `.rgb`)
- `blendAmount: CGFloat` - Blend intensity (default: 0.8)

**Returns:** A contrasting shade of the input color that maintains the same hue

---

### 2. `contrastingColor(_:against:)` - Bi-chromatic Optimization

**Use Case**: "I have blue and red, which version of red looks best against blue?"  

*Note: Blue and red is a challenging color combination for readability and accessibility in most design contexts, whilst also being.. generally considered ugly, but this function will still optimize for the best possible contrast between them.*

Optimize one color to work well against another background, ensuring accessibility compliance and visual clarity.

```swift
// Class method
let optimizedRed = try Garnish.contrastingColor(.red, against: .blue)

// Convenience extension 
let optimizedRed = try Color.red.optimized(against: .blue)
```

**Advanced Usage:**
```swift
let optimized = try Garnish.contrastingColor(
    .red,
    against: .blue,
    using: .luminance,           // Brightness calculation method
    targetRatio: 4.5             // WCAG AA compliance (4.5:1)
)
```

**Parameters:**
- `color: Color` - The color to optimize
- `background: Color` - The background color to optimize against
- `method: BrightnessMethod` - Calculation method (`.luminance` or `.rgb`)
- `targetRatio: CGFloat` - Minimum contrast ratio (default: 4.5 for WCAG AA)

**Returns:** Optimized version of the input color that meets the target contrast ratio

---

## 🎨 SwiftUI-Style Extensions

Both core functions are available as convenient Color extensions for a more natural, SwiftUI-like syntax:

```swift
// Instead of: Garnish.contrastingShade(of: color)
let shade = try color.contrastingShade()

// Instead of: Garnish.contrastingColor(color, against: background)  
let optimized = try color.optimized(against: background)
```

**Benefits of Extensions:**
- More readable, fluent API
- Follows SwiftUI naming conventions
- Better IDE autocomplete experience
- Method chaining friendly

---

## 🔍 Quick Accessibility Check

### `hasGoodContrast(_:_:)`

Quick validation for accessibility compliance:

```swift
let isAccessible = try Garnish.hasGoodContrast(.white, .black)
// Returns: true (meets WCAG AA standards)

let needsImprovement = try Garnish.hasGoodContrast(.lightGray, .white)
// Returns: false (insufficient contrast)
```

---

## 🎨 Practical Examples

### Text on Colored Backgrounds
```swift
let backgroundColor = Color.blue
let textColor = try Garnish.contrastingColor(.black, against: backgroundColor)
// Returns optimized text color for accessibility
```

### Button State Variations
```swift
let primaryButton = Color.blue
let hoverState = try Garnish.contrastingShade(of: primaryButton, blendAmount: 0.6)
let pressedState = try Garnish.contrastingShade(of: primaryButton, blendAmount: 0.9)
```

### Dynamic Theme Support
```swift
@Environment(\.colorScheme) var colorScheme

var adaptiveTextColor: Color {
    let background = colorScheme == .dark ? Color.black : Color.white
    return try! Garnish.contrastingColor(.primary, against: background)
}
```

---

## ⚡ Performance & Error Handling

- **Fast**: Calculations are optimized for real-time use
- **Safe**: All functions are marked with `throws` and handle edge cases gracefully
- **Predictable**: Consistent results across all Apple platforms

See **[Error Handling](Error-Handling)** for comprehensive error management strategies.

---

## 🔗 Related Documentation

- **[GarnishMath](GarnishMath)** - Understanding the calculations behind these functions
- **[Getting Started](Getting-Started)** - Installation and setup guide
- **[GarnishColor](GarnishColor)** - Advanced color manipulation utilities