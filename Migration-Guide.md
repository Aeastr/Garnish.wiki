# Migration Guide

This guide helps you migrate from Garnish 1.x to Garnish 2.0. All previous functions have been deprecated and replaced with a cleaner, more consistent API that follows WCAG standards and proper error handling.

## 🚨 Breaking Changes Overview

- **Error Handling**: New API throws errors instead of providing silent fallbacks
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
| `Color.constratingForegroud()` | `Garnish.contrastingShade(of:)` | Fixed typo, moved to main API, `throws` |
| `Color.toHex(alpha:)` | `Color.toHex(alpha:)` | Same signature, now `throws` |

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
let shade = try Garnish.contrastingShade(of: .blue)

// Or with error handling:
let shade = (try? Garnish.contrastingShade(of: .blue)) ?? .blue
```

#### Adjust for Background → Contrasting Color

**Old:**
```swift
let adjusted = Garnish.adjustForBackground(for: .red, with: .blue)
```

**New:**
```swift
let optimized = try Garnish.contrastingColor(.red, against: .blue)

// Or with error handling:
let optimized = (try? Garnish.contrastingColor(.red, against: .blue)) ?? .red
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
let classification = try GarnishMath.classify(.blue)
let isLight = classification == .light
let isDark = classification == .dark

// Or with error handling:
let isLight = (try? GarnishMath.classify(.blue)) == .light
```

#### Color Scheme Determination

**Old:**
```swift
let scheme = Garnish.determineColorScheme(.blue)
```

**New:**
```swift
let scheme = try GarnishMath.colorScheme(for: .blue)

// Or with error handling:
let scheme = (try? GarnishMath.colorScheme(for: .blue)) ?? .light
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
let ratio = try GarnishMath.contrastRatio(between: .white, and: .black)

// Or with error handling:
let ratio = (try? GarnishMath.contrastRatio(between: .white, and: .black)) ?? 1.0
```

#### Brightness and Luminance

**Old:**
```swift
let luminance = Garnish.relativeLuminance(of: .blue)
let brightness = Garnish.brightness(of: .blue)
```

**New:**
```swift
let luminance = try GarnishMath.relativeLuminance(of: .blue)
let brightness = try GarnishMath.brightness(of: .blue, using: .rgb) // or .luminance

// Or with error handling:
let luminance = (try? GarnishMath.relativeLuminance(of: .blue)) ?? 0.0
let brightness = (try? GarnishMath.brightness(of: .blue, using: .rgb)) ?? 0.0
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