# Error Handling

Garnish provides comprehensive error handling to ensure your app gracefully manages color operation failures. All potentially failing operations throw structured `GarnishError` types with detailed context and recovery suggestions.

## 🚨 GarnishError Types

### `colorComponentExtractionFailed(Color)`

**When it occurs:**
- Unable to extract RGB components from a color
- Color is in an incompatible format
- System color extraction fails

```swift
do {
    let luminance = try GarnishMath.relativeLuminance(of: someColor)
} catch GarnishError.colorComponentExtractionFailed(let color) {
    print("Failed to analyze color: \(color)")
    // Use a fallback color or default behavior
}
```

**Common Causes:**
- Dynamic system colors in unusual contexts
- Corrupted color data
- Platform-specific color format issues

**Recovery Strategy:**
```swift
func safeGetLuminance(of color: Color) -> CGFloat {
    do {
        return try GarnishMath.relativeLuminance(of: color)
    } catch GarnishError.colorComponentExtractionFailed {
        // Fallback to RGB brightness calculation
        return try! GarnishMath.rgbBrightness(of: color)
    } catch {
        // Ultimate fallback
        return 0.5
    }
}
```

---

### `colorSpaceConversionFailed(Color, targetSpace: String)`

**When it occurs:**
- Color cannot be converted to required color space (usually RGB)
- Platform-specific color space issues (primarily macOS)

```swift
do {
    let hex = try GarnishColor.toHex(systemColor)
} catch GarnishError.colorSpaceConversionFailed(let color, let targetSpace) {
    print("Cannot convert \(color) to \(targetSpace)")
    // Use alternative approach or fallback
}
```

**Common on macOS:**
- System colors that can't convert to deviceRGB
- Colors created in different color spaces

**Recovery Strategy:**
```swift
func safeHexConversion(_ color: Color) -> String {
    do {
        return try GarnishColor.toHex(color)
    } catch GarnishError.colorSpaceConversionFailed {
        // Fallback to a known good color format
        return GarnishColor.toHex(.clear) ?? "000000"
    } catch {
        return "000000" // Safe fallback
    }
}
```

---

### `missingRequiredParameter(String)`

**When it occurs:**
- Internal validation fails (rare in normal usage)
- Function called with nil when non-nil expected

```swift
catch GarnishError.missingRequiredParameter(let parameter) {
    print("Missing required parameter: \(parameter)")
}
```

---

### `invalidParameter(String, value: Any)`

**When it occurs:**
- Parameter values outside expected ranges
- Invalid configuration

```swift
catch GarnishError.invalidParameter(let parameter, let value) {
    print("Invalid value '\(value)' for parameter '\(parameter)'")
}
```

---

### `invalidColorCalculation(String)`

**When it occurs:**
- Mathematical calculations produce invalid results
- Edge cases in color mathematics

```swift
catch GarnishError.invalidColorCalculation(let operation) {
    print("Color calculation failed during: \(operation)")
}
```

---

## 🛡️ Defensive Programming Patterns

### Pattern 1: Graceful Degradation

```swift
func createContrastingText(for background: Color) -> Color {
    do {
        return try Garnish.contrastingColor(.primary, against: background)
    } catch {
        // Fallback to high-contrast colors
        let classification = try? GarnishMath.classify(background)
        return classification == .light ? .black : .white
    }
}
```

### Pattern 2: Multiple Fallbacks

```swift
func getBrightness(of color: Color) -> CGFloat {
    // Try WCAG luminance first
    if let luminance = try? GarnishMath.relativeLuminance(of: color) {
        return luminance
    }
    
    // Fallback to RGB brightness
    if let rgbBrightness = try? GarnishMath.rgbBrightness(of: color) {
        return rgbBrightness
    }
    
    // Ultimate fallback
    return 0.5
}
```

### Pattern 3: Result Type Approach

```swift
enum ColorResult<T> {
    case success(T)
    case failure(GarnishError)
}

func safeContrastingShade(of color: Color) -> ColorResult<Color> {
    do {
        let result = try Garnish.contrastingShade(of: color)
        return .success(result)
    } catch let error as GarnishError {
        return .failure(error)
    } catch {
        return .failure(.invalidColorCalculation("Unknown error"))
    }
}
```

---

## 🔍 Error Context and Recovery

### Comprehensive Error Information

All `GarnishError` types provide rich context:

```swift
do {
    let result = try GarnishColor.adjustBrightness(of: someColor, by: 0.5)
} catch let error as GarnishError {
    print("Error: \(error.localizedDescription)")
    print("Reason: \(error.failureReason ?? "Unknown")")
    print("Suggestion: \(error.recoverySuggestion ?? "None")")
}
```

### Smart Recovery Strategies

```swift
class ColorManager {
    static func createAccessiblePair(
        foreground: Color, 
        background: Color
    ) -> (foreground: Color, background: Color) {
        
        // Try to optimize the foreground first
        if let optimized = try? Garnish.contrastingColor(foreground, against: background) {
            return (optimized, background)
        }
        
        // If that fails, try a contrasting shade of the background
        if let backgroundShade = try? Garnish.contrastingShade(of: background) {
            return (foreground, backgroundShade)
        }
        
        // Ultimate fallback: high contrast pair
        let backgroundClassification = try? GarnishMath.classify(background)
        let safeText = backgroundClassification == .light ? Color.black : Color.white
        return (safeText, background)
    }
}
```

---

## 🧪 Testing Error Conditions

### Unit Testing Error Cases

```swift
func testColorExtractionFailure() {
    // Test with edge case colors
    let problematicColors = [
        Color.clear,
        Color(.displayP3, red: 1.5, green: -0.5, blue: 2.0), // Invalid values
        // Platform-specific problematic colors
    ]
    
    for color in problematicColors {
        XCTAssertThrowsError(try GarnishMath.relativeLuminance(of: color)) { error in
            XCTAssertTrue(error is GarnishError)
        }
    }
}
```

### Integration Testing

```swift
func testGracefulDegradation() {
    let backgroundColors = [Color.red, Color.blue, Color.clear, Color.primary]
    
    for background in backgroundColors {
        let result = createContrastingText(for: background)
        XCTAssertNotNil(result, "Should always return a valid color")
        
        // Verify the result has some contrast
        if let ratio = try? GarnishMath.contrastRatio(between: result, and: background) {
            XCTAssertGreaterThan(ratio, 2.0, "Should have reasonable contrast")
        }
    }
}
```

---

## 📋 Best Practices

### 1. Always Handle Errors in Production

```swift
// ❌ Don't do this in production code
let contrastingColor = try! Garnish.contrastingShade(of: userColor)

// ✅ Always handle errors gracefully
let contrastingColor = (try? Garnish.contrastingShade(of: userColor)) ?? .primary
```

### 2. Provide Meaningful Fallbacks

```swift
func themeColor(for userChoice: Color) -> Color {
    do {
        return try Garnish.contrastingShade(of: userChoice, blendAmount: 0.7)
    } catch {
        // Log the error for debugging but don't crash
        print("Failed to create theme color: \(error)")
        return userChoice // Return original as fallback
    }
}
```

### 3. Use Error Context for Debugging

```swift
func debugColorOperation(_ color: Color) {
    do {
        let luminance = try GarnishMath.relativeLuminance(of: color)
        print("Color luminance: \(luminance)")
    } catch let error as GarnishError {
        print("Debug info:")
        print("- Color: \(color)")
        print("- Error: \(error.localizedDescription)")
        print("- Recovery: \(error.recoverySuggestion ?? "None")")
    }
}
```

### 4. Consider User Experience

```swift
struct ColorPicker: View {
    @State private var selectedColor = Color.blue
    @State private var errorMessage: String?
    
    var body: some View {
        VStack {
            ColorSlider(color: $selectedColor)
            
            if let error = errorMessage {
                Text("Color adjustment failed: \(error)")
                    .foregroundColor(.red)
                    .font(.caption)
            }
        }
        .onChange(of: selectedColor) { newColor in
            do {
                _ = try GarnishMath.relativeLuminance(of: newColor)
                errorMessage = nil
            } catch let error as GarnishError {
                errorMessage = error.recoverySuggestion
            }
        }
    }
}
```

---

## 🔗 Related Documentation

- **[Core API](Core-API)** - Understanding which functions can throw errors
- **[GarnishMath](GarnishMath)** - Mathematical operations that may fail
- **[GarnishColor](GarnishColor)** - Color manipulation error scenarios