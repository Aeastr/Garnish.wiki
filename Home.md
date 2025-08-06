# Garnish Wiki

**Garnish** is a comprehensive Swift package that solves "I have this color, what color should I display against it?" with intelligent, WCAG-compliant color utilities for iOS, macOS, tvOS, watchOS, and visionOS.

## 🎯 What Garnish Solves

Garnish addresses the fundamental challenge of color contrast and accessibility in app development:

- **Contrast Optimization** - Generate colors that meet WCAG accessibility standards
- **Dynamic Color Adaptation** - Colors that work beautifully in light and dark themes  
- **Mathematical Color Analysis** - Precise luminance, brightness, and contrast calculations
- **Smart Color Generation** - Create contrasting shades and optimized color combinations

## 📚 Documentation

### Core Documentation
- **[Getting Started](Getting-Started)** - Installation and basic usage
- **[Core API](Core-API)** - Main Garnish functions for contrast generation
- **[GarnishMath](GarnishMath)** - Mathematical color analysis utilities
- **[GarnishColor](GarnishColor)** - Advanced color manipulation functions
- **[Error Handling](Error-Handling)** - How Garnish handles errors gracefully
- **[Migration Guide](Migration-Guide)** - Upgrading from Garnish 1.x to 2.0

### Experimental Features
> **GarnishTheme is super early and experimental!**
> APIs and features will change without warning. If you want to help shape the future, report bugs, or get support, join our Discord: [discord.gg/6NHhAvwbXV](https://discord.gg/6NHhAvwbXV)

### Quick Examples

**Generate a contrasting shade of the same color:**
```swift
let contrastingBlue = try Garnish.contrastingShade(of: .blue)
```

**Optimize one color against another background:**
```swift
let optimizedRed = try Garnish.contrastingColor(.red, against: .blue)
```

**Check accessibility compliance:**
```swift
let hasGoodContrast = try Garnish.hasGoodContrast(.white, .black)
```

## 🏗️ Architecture

Garnish is built with three main components:

1. **`Garnish`** - Core API for contrast generation (2 main functions)
2. **`GarnishMath`** - WCAG-compliant mathematical calculations
3. **`GarnishColor`** - Advanced color manipulation utilities

All calculations use WCAG 2.1 standards for accessibility compliance.

## 🎮 Try It Out

Garnish includes a comprehensive demo app. Open the Xcode workspace and run the `GarnishPlayground` target to explore all features interactively.
