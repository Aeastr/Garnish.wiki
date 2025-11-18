# Migration Guide

## 🆕 Migrating to Optional-Based API (Latest)

### Major Change: No More Throwing!

Garnish now uses an optional-based API instead of throwing errors. This makes the API much cleaner and easier to use.

**Before (Throwing API):**
```swift
// Had to use try? everywhere
let shade = try? Garnish.contrastingShade(of: .blue)

// Or do-catch blocks
do {
    let color = try Garnish.contrastingColor(.red, against: .blue)
} catch {
    // Handle error
}
```

**After (Optional API):**
```swift
// Clean and simple with nil-coalescing
let shade = Garnish.contrastingShade(of: .blue) ?? .blue

// Or if-let
if let color = Garnish.contrastingColor(.red, against: .blue) {
    // Use color
}
```

### Migration Steps

1. **Remove all `try?` and `try!`** from Garnish function calls
2. **Add `??` fallbacks** where you were using `try?`
3. **Replace `do-catch` blocks** with `if-let` or guard statements
4. **Update return types** - functions now return `Color?`, `CGFloat?`, `String?` instead of throwing

### Quick Find & Replace

- Find: `try? Garnish.` → Replace: `Garnish.`
- Find: `try? GarnishMath.` → Replace: `GarnishMath.`
- Find: `try? GarnishColor.` → Replace: `GarnishColor.`
- Add `?? fallbackValue` where needed

---

## 📜 Historical: Garnish 1.x to 2.0

This section covers the older migration from Garnish 1.x to 2.0.

### Breaking Changes Overview (1.x → 2.0)

- **Parameter Names**: More descriptive parameter names (e.g., `with` → `against`)
- **Function Locations**: Some functions moved from `Garnish` class to extension methods
- **Return Types**: More consistent return types and behaviors

## 📊 Migration Tables

### Core Garnish Functions

| Old Function | New Function | Changes |
|--------------|-------------|---------|
| `Garnish.contrastingForeground(for:)` | `Garnish.contrastingShade(of:)` | Name change, `throws` |
| `Garnish.adjustForBackground(for:with:)` | `Garnish.contrastingColor(_:against:)` | Parameter names, `throws` |

### GarnishMath Functions

| Old Function | New Function | Changes |
|--------------|-------------|---------|
| `Garnish.isLightColor(_:)` | `GarnishMath.classify(_:)` | Moved to GarnishMath, returns enum, `throws` |
| `Garnish.isDarkColor(_:)` | `GarnishMath.classify(_:)` | Moved to GarnishMath, returns enum, `throws` |
| `Garnish.determineColorScheme(_:)` | `GarnishMath.colorScheme(for:)` | Moved to GarnishMath, parameter name, `throws` |
| `Garnish.luminanceContrastRatio(between:and:)` | `GarnishMath.contrastRatio(between:and:)` | Moved to GarnishMath, `throws` |
| `Garnish.relativeLuminance(of:)` | `GarnishMath.relativeLuminance(of:)` | Moved to GarnishMath, `throws` |
| `Garnish.brightness(of:)` | `GarnishMath.brightness(of:using:)` | Moved to GarnishMath, method parameter, `throws` |

### Extension Methods  

| Old Function | New Function | Changes |
|--------------|-------------|---------|
| `Garnish.recommendedFontWeight(for:with:)` | `Color.recommendedFontWeight(against:)` | Moved to Color extension, parameter name, `throws` |
| `Color.recommendedFontWeight(in:with:)` | `Color.recommendedFontWeight(against:)` | Removed scheme parameter, `throws` |
| `Color.constratingForegroud()` | `Color.contrastingShade()` | Fixed typo, now extension method, `throws` |
| `Color.toHex(alpha:)` | `Color.toHex(alpha:)` | Same signature, now `throws` |

### New Convenience Extensions (Recommended)

These new extensions provide SwiftUI-style fluent syntax as alternatives to class methods:

| Class Method | Extension Method | Benefits |
|--------------|------------------|----------|
| `Garnish.contrastingShade(of:)` | `Color.contrastingShade()` | More natural syntax |
| `Garnish.contrastingColor(_:against:)` | `Color.optimized(against:)` | Fluent API, method chaining |
| `GarnishMath.classify(_:)` | `Color.classify()` | SwiftUI-style |
| `GarnishMath.colorScheme(for:)` | `Color.colorScheme()` | More intuitive |
| `GarnishMath.relativeLuminance(of:)` | `Color.relativeLuminance()` | Direct property-like access |
| `GarnishMath.brightness(of:using:)` | `Color.brightness(using:)` | Method on color object |
| `GarnishMath.contrastRatio(between:and:)` | `Color.contrastRatio(with:)` | More readable |
| `GarnishMath.meetsWCAGAA(_:_:)` | `Color.meetsWCAGAA(with:)` | Fluent validation |
| `GarnishMath.meetsWCAGAAA(_:_:)` | `Color.meetsWCAGAAA(with:)` | Fluent validation |

---

## 🔄 Detailed Migration Examples

### Core API Migration

#### Contrasting Foreground → Contrasting Shade

**Old:**
```swift
let foreground = Garnish.contrastingForeground(for: .blue)
```

**New:**
```swift
// Class method
let shade = try Garnish.contrastingShade(of: .blue)

// Extension method (recommended - SwiftUI-style)
let shade = try Color.blue.contrastingShade()

// With error handling:
let shade = (try? Color.blue.contrastingShade()) ?? .blue
```

#### Adjust for Background → Contrasting Color

**Old:**
```swift
let adjusted = Garnish.adjustForBackground(for: .red, with: .blue)
```

**New:**
```swift
// Class method
let optimized = try Garnish.contrastingColor(.red, against: .blue)

// Extension method (recommended - SwiftUI-style)
let optimized = try Color.red.optimized(against: .blue)

// With error handling:
let optimized = (try? Color.red.optimized(against: .blue)) ?? .red
```

---

### Color Classification Migration

#### Light/Dark Color Detection

**Old:**
```swift
let isLight = Garnish.isLightColor(.blue)
let isDark = Garnish.isDarkColor(.blue)
```

**New:**
```swift
// Class method
let classification = try GarnishMath.classify(.blue)
let isLight = classification == .light

// Extension method (recommended - SwiftUI-style)
let classification = try Color.blue.classify()
let isLight = classification == .light

// With error handling:
let isLight = (try? Color.blue.classify()) == .light
```

#### Color Scheme Determination

**Old:**
```swift
let scheme = Garnish.determineColorScheme(.blue)
```

**New:**
```swift
// Class method
let scheme = try GarnishMath.colorScheme(for: .blue)

// Extension method (recommended - SwiftUI-style)
let scheme = try Color.blue.colorScheme()

// With error handling:
let scheme = (try? Color.blue.colorScheme()) ?? .light
```

---

### Mathematical Functions Migration

#### Contrast Ratio Calculation

**Old:**
```swift
let ratio = Garnish.luminanceContrastRatio(between: .white, and: .black)
```

**New:**
```swift
// Class method
let ratio = try GarnishMath.contrastRatio(between: .white, and: .black)

// Extension method (recommended - SwiftUI-style)
let ratio = try Color.white.contrastRatio(with: .black)

// With error handling:
let ratio = (try? Color.white.contrastRatio(with: .black)) ?? 1.0
```

#### Brightness and Luminance

**Old:**
```swift
let luminance = Garnish.relativeLuminance(of: .blue)
let brightness = Garnish.brightness(of: .blue)
```

**New:**
```swift
// Class methods
let luminance = try GarnishMath.relativeLuminance(of: .blue)
let brightness = try GarnishMath.brightness(of: .blue, using: .rgb)

// Extension methods (recommended - SwiftUI-style)
let luminance = try Color.blue.relativeLuminance()
let brightness = try Color.blue.brightness(using: .rgb)

// With error handling:
let luminance = (try? Color.blue.relativeLuminance()) ?? 0.0
let brightness = (try? Color.blue.brightness(using: .rgb)) ?? 0.0
```

---

### Font Weight Migration

#### Static Function → Extension Method

**Old:**
```swift
let weight = try Garnish.recommendedFontWeight(for: textColor, with: backgroundColor)
```

**New:**
```swift
let weight = try textColor.recommendedFontWeight(against: backgroundColor)
```

#### Deprecated Extension Method

**Old:**
```swift
let weight = textColor.recommendedFontWeight(in: .light, with: backgroundColor)
```

**New:**
```swift
let weight = try textColor.recommendedFontWeight(against: backgroundColor)
// Color scheme is now automatically determined
```

---

### Color Extensions Migration

#### Hex Conversion

**Old:**
```swift
let hex = color.toHex(alpha: true) // Could fail silently
```

**New:**
```swift
let hex = try color.toHex(alpha: true)

// Or with error handling:
let hex = (try? color.toHex(alpha: true)) ?? "000000"
```

#### Typo Fix

**Old:**
```swift
let contrasting = color.constratingForegroud() // Typo in name
```

**New:**
```swift
let contrasting = try Garnish.contrastingShade(of: color)
```

---

## ⚠️ Important Behavioral Changes

### Error Handling Philosophy

**Old Approach**: Silent failures with fallback values
```swift
let result = Garnish.isLightColor(someColor) // Always returns Bool, might be wrong
```

**New Approach**: Explicit error handling
```swift
// Throws error if color analysis fails
let classification = try GarnishMath.classify(someColor)

// Choose your error handling strategy:
let isLight = (try? GarnishMath.classify(someColor)) == .light // Safe fallback
```

### Parameter Name Changes

**Key Changes:**
- `with` → `against` (more descriptive for background relationships)
- `for` → `of` (more natural English)
- `in` → removed (color scheme now auto-determined)

### Function Locations

**Moved to GarnishMath:**
- All mathematical calculations
- Color classification functions
- WCAG compliance checks

**Moved to Extensions:**
- Font weight recommendations
- Color manipulation utilities

---

## 🎨 Extension Methods: The SwiftUI Way

The **recommended migration path** is to use the new Color extension methods. They provide a more natural, SwiftUI-like API that feels familiar to SwiftUI developers.

### Why Choose Extension Methods?

**Before (Old API):**
```swift
let isLight = Garnish.isLightColor(.blue)
let ratio = Garnish.luminanceContrastRatio(between: .white, and: .blue) 
let optimized = Garnish.adjustForBackground(for: .red, with: .blue)
```

**After (New Extension API):**
```swift
let isLight = try Color.blue.classify() == .light
let ratio = try Color.white.contrastRatio(with: .blue)
let optimized = try Color.red.optimized(against: .blue)
```

**Benefits:**
- **More readable**: Follows the "object.action" pattern
- **Method chaining**: Can be easily chained with other operations
- **IDE-friendly**: Better autocomplete and discovery
- **SwiftUI conventions**: Matches SwiftUI naming patterns
- **Less verbose**: Shorter, more concise syntax

### Extension Method Examples

**Color Analysis:**
```swift
// Classification and schemes
let classification = try backgroundColor.classify()
let scheme = try backgroundColor.colorScheme()

// Luminance and brightness
let luminance = try textColor.relativeLuminance()
let brightness = try textColor.brightness(using: .luminance)
```

**Contrast Operations:**
```swift
// Generate contrasting shades
let contrastingBlue = try Color.blue.contrastingShade()
let lightBlue = try Color.blue.contrastingShade(blendAmount: 0.6)

// Optimize colors against backgrounds
let readableText = try Color.primary.optimized(against: backgroundColor)
let accessibleColor = try Color.red.optimized(against: .blue, targetRatio: 7.0)
```

**Accessibility Validation:**
```swift
// Contrast checking
let ratio = try foregroundColor.contrastRatio(with: backgroundColor)
let isAccessible = try foregroundColor.meetsWCAGAA(with: backgroundColor)
let isAAA = try foregroundColor.meetsWCAGAAA(with: backgroundColor)
```

**Font Weight Optimization:**
```swift
let weight = try textColor.recommendedFontWeight(against: backgroundColor)
```

---

## 🛠️ Migration Strategies

### Strategy 1: Gradual Migration with Error Handling

Keep using deprecated functions temporarily while adding error handling:

```swift
// Phase 1: Add error handling to existing code
let shade = (try? Garnish.contrastingShade(of: color)) ?? 
           Garnish.contrastingForeground(for: color) // Deprecated fallback

// Phase 2: Remove deprecated fallback
let shade = (try? Garnish.contrastingShade(of: color)) ?? color
```

### Strategy 2: Comprehensive Error Handling

Create wrapper functions for consistent error handling:

```swift
extension ColorUtilities {
    static func safeContrastingShade(of color: Color) -> Color {
        do {
            return try Garnish.contrastingShade(of: color)
        } catch {
            print("Color analysis failed: \(error)")
            return color // Or another appropriate fallback
        }
    }
}
```

### Strategy 3: Result Type Pattern

For critical color operations:

```swift
enum ColorResult<T> {
    case success(T)
    case failure(GarnishError)
}

func getContrastingColor(_ color: Color, against background: Color) -> ColorResult<Color> {
    do {
        let result = try Garnish.contrastingColor(color, against: background)
        return .success(result)
    } catch let error as GarnishError {
        return .failure(error)
    } catch {
        return .failure(.invalidColorCalculation("Unexpected error"))
    }
}
```

---

## 🚀 Benefits of Migration

### Improved Reliability
- Explicit error handling prevents silent failures
- WCAG-compliant calculations ensure accessibility
- Consistent behavior across all platforms

### Better Developer Experience
- Clearer function names and parameter labels
- Rich error context for debugging
- Comprehensive documentation

### Enhanced Functionality
- More precise color calculations
- Better performance optimizations
- Support for advanced use cases

---

## 📋 Migration Checklist

- [ ] **Audit existing code**: Find all deprecated function calls
- [ ] **Add error handling**: Wrap new functions in appropriate error handling
- [ ] **Update parameter names**: Change `with` to `against`, etc.
- [ ] **Move math functions**: Replace `Garnish.` with `GarnishMath.` for mathematical operations
- [ ] **Update extension calls**: Move font weight functions to Color extensions
- [ ] **Test thoroughly**: Verify color calculations work as expected
- [ ] **Remove deprecated imports**: Clean up any deprecated function calls

---

## 🔗 Related Documentation

- **[Core API](Core-API)** - Understanding the new main functions
- **[Error Handling](Error-Handling)** - Comprehensive error management strategies
- **[GarnishMath](GarnishMath)** - Mathematical functions that moved modules
- **[GarnishColor](GarnishColor)** - Advanced color manipulation utilities