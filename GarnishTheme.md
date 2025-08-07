# GarnishTheme

**⚠️ EXPERIMENTAL FEATURE ⚠️**  
GarnishTheme is currently in active development. APIs will change without warning, features may break, and the system is being built incrementally. This documentation reflects the current implementation but expect significant changes as development progresses.

---

**GarnishTheme** is a flexible SwiftUI theming system that provides dynamic color management with support for both built-in and user-created themes, automatic light/dark mode switching, and CoreData persistence.

## 🎯 What GarnishTheme Solves

GarnishTheme addresses the limitations of traditional app theming approaches:

- **Flexible Color Schema** - Define themes with standard or completely custom color sets
- **Type-Safe Color Access** - ColorKey enum prevents string-based errors  
- **Dual Theme System** - Built-in themes (no persistence) + user themes (CoreData)
- **Performance Optimized** - Current theme caching for fast color access
- **Light/Dark Support** - Manual light/dark variants with automatic switching

*This is a complete redesign and port from an internal FlavorKit system from Kyo Ava, built to be more flexible and developer-friendly.*

## 🏗️ Architecture Overview

### Core Components

- **[`ColorKey`]** - Type-safe color identifiers (`.primary`, `.secondary`, `.tertiary`, `.background`, `.backgroundSecondary`, `.custom(String)`)
- **[`BuiltInTheme`]** - App-defined themes that don't require persistence  
- **`GarnishThemeEntity`** - User-created themes stored in CoreData
- **[`CurrentTheme`]** - Wrapper enum that can hold either built-in or user themes
- **[`GarnishTheme`]** - Main API class with static methods
- **[`GarnishThemePersistence`]** - CoreData management layer

### Theme Types

```swift
// Built-in themes (hardcoded, no database)
let defaultTheme = BuiltInTheme(name: "Default")

// User themes (CoreData persisted)  
let customTheme = try GarnishTheme.createUserTheme(named: "Custom")

// Current theme wrapper (can be either type)
let current: CurrentTheme = .builtIn(defaultTheme)
```

---

## 🚀 Quick Start

### Basic Theme Registration

```swift
import GarnishTheme

// Create and register a built-in theme
let myTheme = BuiltInTheme(name: "MyAppTheme")
myTheme.setColor(.primary, Color.blue, for: .light)
myTheme.setColor(.primary, Color.cyan, for: .dark)
myTheme.setColor(.secondary, Color.green, for: .light)
myTheme.setColor(.secondary, Color.mint, for: .dark)

GarnishTheme.registerBuiltInTheme(myTheme)
```

### Fast Current Theme Access

```swift
// Get current theme (cached for performance)
let currentTheme = GarnishTheme.current

// Access colors with ColorScheme
let primaryColor = try currentTheme.primary(for: .light)
let secondaryColor = try currentTheme.secondary(for: .dark)
```

### Creating User Themes

```swift
let customTheme = try GarnishTheme.createUserTheme(
    named: "MyCustomTheme",
    colors: [
        .primary: [.light: .blue, .dark: .cyan],
        .secondary: [.light: .green, .dark: .mint],
        .custom("accent"): [.light: .orange, .dark: .yellow]
    ]
)
```

---

## 🎨 ColorKey System

### Standard Color Keys

```swift
enum ColorKey {
    case primary        // Main brand color
    case secondary      // Secondary brand color  
    case tertiary       // Tertiary brand color
    case backgound // Background color
    case backgoundSecondary // Secondary Background color
    case custom(String)  // Custom color identifier
}
```

### Type-Safe Custom Colors

**Recommended Pattern** - Extend ColorKey for your app:

```swift
extension ColorKey {
    static let accent = ColorKey.custom("accent")
    static let highlight = ColorKey.custom("highlight")
    static let warning = ColorKey.custom("warning")
}

// Now you can use them type-safely
theme.setColor(.accent, Color.orange, for: .light)
let accentColor = try theme.color(.accent, for: .light)
```

### Flexible Access Options

```swift
// Standard colors (fast access)
let primary = try currentTheme.primary(for: .light)
let secondary = try currentTheme.secondary(for: .light)

// Custom colors (generic access)
let accent = try currentTheme.color(.accent, for: .light)
let dynamic = try currentTheme.color(.custom("dynamicKey"), for: .light)
```

---

## 🔄 Theme Management

### Setting Current Theme

```swift
// Set built-in theme
try GarnishTheme.setCurrentTheme(builtInTheme)

// Set user theme  
try GarnishTheme.setCurrentTheme(userTheme)

// Theme automatically cached for fast access
let newPrimary = try GarnishTheme.current.primary(for: .light)
```

### Theme Listing

```swift
// Get all built-in themes
let builtInThemes = GarnishTheme.allBuiltInThemes()

// Get all user themes
let userThemes = try GarnishTheme.allUserThemes()
```

### Theme Operations

```swift
// Delete user theme
try GarnishTheme.deleteUserTheme(named: "OldTheme")

// Update user theme
try GarnishTheme.updateUserTheme(
    named: "ExistingTheme", 
    colors: [.primary: [.light: .red, .dark: .pink]]
)
```

---

## 💾 Persistence Strategy

### Dual Storage System

**Built-in Themes:**
- Hardcoded in app bundle
- No CoreData overhead
- Perfect for app-defined themes
- Registered at app launch

**User Themes:**
- Stored in CoreData
- Full CRUD operations
- Automatic persistence
- Color values stored as transformable data

### Performance Caching

```swift
// Current theme cached in memory for fast access
private static var cachedCurrentTheme: CurrentTheme?

// Colors cached separately for even faster access
private var primaryColorLight: Color?
private var primaryColorDark: Color?
```

**Cache Strategy:**
- Theme switching updates in-memory cache
- Individual color access is `O(1)`
- Theme name persisted in UserDefaults
- Full theme reloaded on app restart

---

## 🛠️ Advanced Usage

### Light/Dark Mode Management

```swift
// Colors are stored per ColorScheme
theme.setColor(.primary, Color.blue, for: .light)
theme.setColor(.primary, Color.cyan, for: .dark)

// Access requires explicit ColorScheme
@Environment(\.colorScheme) var colorScheme

let adaptiveColor = try currentTheme.primary(for: colorScheme)
```

### Custom Color Validation

```swift
// Themes track their own schema
let theme = BuiltInTheme(name: "Custom")
theme.setColor(.primary, Color.blue, for: .light)

// This will succeed
let primary = try theme.primary(for: .light) 

// This will throw - color not defined
let tertiary = try theme.tertiary(for: .light) // ❌ GarnishThemeError.colorNotDefined
```

### Error Handling

```swift
enum GarnishThemeError: Error {
    case colorNotDefined(ColorKey, for: ColorScheme)
    case themeNotFound(String)
    case persistenceError(String)
    case invalidColorData
}

// Always handle color access errors
do {
    let color = try currentTheme.color(.custom("missing"), for: .light)
} catch GarnishThemeError.colorNotDefined(let key, let scheme) {
    print("Color \(key) not defined for \(scheme) mode")
}
```

---

## 📱 Demo App

The package includes a comprehensive demo app in [`GarnishThemeDemo.swift`] showcasing:

- Theme registration and management
- Built-in vs user theme creation  
- Color management with light/dark modes
- Live theme switching
- Custom color definition
- Theme comparison views
- CoreData integration examples

**Run the demo:**
```swift
import SwiftUI
import GarnishTheme

struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            GarnishThemeDemo() // Complete demo interface
        }
    }
}
```

---

## ⚠️ Current Limitations & Roadmap

### Known Issues

- **API Instability**: Methods and types will change without warning
- **Limited Documentation**: Implementation is ahead of documentation
- **Manual Light/Dark**: No automatic variant generation yet
- **Performance Unoptimized**: CoreData queries not fully optimized
- **Migration Path Unclear**: No upgrade path from breaking changes

### Planned Features

- **Automatic Variant Generation**: `theme.generateVariants(for: .primary)`
- **Theme Inheritance**: Create themes based on other themes  
- **Import/Export**: Share themes between apps/users
- **Live Reload**: SwiftUI views auto-update on theme changes
- **Performance Optimization**: Better caching and lazy loading
- **Theme Validation**: Comprehensive color contrast checking

### Breaking Changes Expected

- ColorKey enum structure may change
- Theme creation API will likely be redesigned  
- Persistence strategy may be replaced
- Method names and signatures will evolve
- CoreData model may change completely

---

## 🤝 Contributing

Since this is experimental and rapidly evolving:

- **Expect Changes**: Don't rely on current APIs in production
- **Report Issues**: Help identify problems with current implementation
- **Suggest Improvements**: API design feedback is valuable
- **Test Edge Cases**: Help find breaking scenarios

**This is a work in progress** - use at your own risk and expect significant changes as the system matures.

---

*See the [GarnishTheme Spec](../assets/dev/specs/GarnishTheme.md) for detailed design considerations and future plans.*
