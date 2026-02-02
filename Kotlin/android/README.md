# Kotlin Android Reference Projects

Three different approaches to Kotlin Android development for reference when building your apps.

## 📁 Project Location

```
/Users/willemvandenberg/Dev/Kotlin/android/
├── 01-openclaw-production-app/       → Real Production App Approach
├── 02-compose-playground-examples/   → Learning & Examples Approach
├── 03-official-compose-samples/      → Google's Official Approach
└── README.md
```

## 📁 Three Different Approaches

### 01-openclaw-production-app
**Production Android app with full architecture**

- **Location:** `01-openclaw-production-app/apps/android/`
- **Tech Stack:**
  - Jetpack Compose + Material 3
  - Navigation Compose (2.9.6)
  - Hilt for DI
  - Coroutines
  - ViewModel + ComponentActivity
  - Real production architecture

- **Key Files to Study:**
  - `app/build.gradle.kts` - Full dependency setup
  - `app/src/main/java/ai/openclaw/android/MainActivity.kt` - Activity setup
  - `app/src/main/java/ai/openclaw/android/MainViewModel.kt` - ViewModel pattern
  - `app/src/main/java/ai/openclaw/android/ui/` - Compose UI components

- **Why Study This:**
  - Real production app structure
  - Shows proper MVVM architecture
  - Complete build configuration
  - Permission handling, services, state management

### 02-compose-playground-examples
**Comprehensive Jetpack Compose examples and patterns**

- **Location:** `02-compose-playground-examples/`
- **Tech Stack:**
  - Every Jetpack Compose component
  - Animation examples
  - Material Design components
  - Layout patterns
  - State management examples

- **Key Files to Study:**
  - `app/` - Main app with examples
  - `docs/` - Documentation
  - Individual component demos

- **Why Study This:**
  - Learn every Compose component
  - See animation patterns
  - Understand state management
  - Reference for UI patterns

### 03-official-compose-samples
**Google's official Android Compose sample apps**

- **Location:** `03-official-compose-samples/`
- **Sample Apps:**
  - `Jetcaster/` - Podcast app (complete architecture)
  - `JetNews/` - News reader app
  - `Jetchat/` - Chat app
  - `Jetsnack/` - Food delivery UI
  - `Reply/` - Email client
  - `JetLagged/` - Travel app

- **Key Files to Study:**
  - Each app has its own complete implementation
  - Study `Jetcaster/` for full production patterns
  - Look at navigation, theming, and architecture

- **Why Study This:**
  - Google's recommended patterns
  - Production-quality code
  - Complete app examples
  - Best practices officially endorsed

## 🚀 Quick Start

### To Run Any Project:

1. Open in Android Studio from the `android` folder:
   ```bash
   cd /Users/willemvandenberg/Dev/Kotlin/android

   # Approach 1: Production App
   open -a "Android Studio" 01-openclaw-production-app/apps/android

   # Approach 2: Learning Examples
   open -a "Android Studio" 02-compose-playground-examples

   # Approach 3: Official Samples (e.g., Jetcaster)
   open -a "Android Studio" 03-official-compose-samples/Jetcaster
   ```

2. Sync Gradle dependencies
3. Run on emulator or device

### Build Commands:

```bash
# Navigate to android folder
cd /Users/willemvandenberg/Dev/Kotlin/android

# Then pick an approach and build
cd 01-openclaw-production-app/apps/android
./gradlew build
./gradlew installDebug
```

## 📚 Learning Path

**Beginner → Advanced:**

1. **Start with:** `03-official-compose-samples/JetNews/`
   - Simple architecture
   - Learn basic Compose patterns
   - Understand navigation

2. **Move to:** `02-compose-playground-examples/`
   - Study individual Compose components
   - Learn animations and advanced layouts
   - Experiment with different patterns

3. **Study:** `03-official-compose-samples/Jetcaster/`
   - Complete production architecture
   - Media playback
   - Background services

4. **Reference:** `01-openclaw-production-app/`
   - Real-world production code
   - Complex state management
   - Integration patterns

## 🛠️ Common Patterns to Study

### 1. Project Setup
- Check each project's `build.gradle.kts` for dependencies
- Study dependency versions and compatibility
- See how plugins are configured (Compose, Hilt, etc.)

### 2. Architecture
- ViewModel + State pattern (all projects)
- Repository pattern (Jetcaster)
- Use cases / interactors (OpenClaw)

### 3. Navigation
- Navigation Compose setup
- Deep linking
- Passing arguments between screens

### 4. UI Patterns
- Theming (colors, typography, shapes)
- Responsive layouts
- Material 3 components
- Custom components

### 5. State Management
- Remember / rememberSaveable
- ViewModel state holders
- Flow / StateFlow patterns
- Side effects (LaunchedEffect, DisposableEffect)

## 📝 Quick Reference

### Essential Dependencies (from these projects):

```kotlin
// Core
implementation("androidx.core:core-ktx:1.12.0")
implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.7.0")
implementation("androidx.activity:activity-compose:1.8.2")

// Compose
implementation(platform("androidx.compose:compose-bom:2024.04.00"))
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.material3:material3")
implementation("androidx.compose.ui:ui-tooling-preview")

// Navigation
implementation("androidx.navigation:navigation-compose:2.9.6")

// Coroutines
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.10.2")

// Hilt (DI)
implementation("com.google.dagger:hilt-android:2.43.2")
kapt("com.google.dagger:hilt-compiler:2.43.2")

// Networking (choose one)
implementation("io.ktor:ktor-client-android:3.3.3") // Modern
implementation("com.squareup.retrofit2:retrofit:2.11.0") // Battle-tested
```

## 🎯 When to Reference Each Project

| Need | Project | Location |
|------|---------|----------|
| Start new app | Official Samples | `03-official-compose-samples/JetNews/` |
| Learn Compose | Playground | `02-compose-playground-examples/` |
| Production architecture | OpenClaw | `01-openclaw-production-app/` |
| Media/audio | Official Samples | `03-official-compose-samples/Jetcaster/` |
| Complex UI | Official Samples | `03-official-compose-samples/Jetsnack/` |
| Real-world patterns | OpenClaw | `01-openclaw-production-app/` |

## 📖 Additional Resources

- [Jetpack Compose Docs](https://developer.android.com/jetpack/compose)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)
- [Material 3 Guidelines](https://m3.material.io/)
- [Architecture Guide](https://developer.android.com/topic/architecture)

---

**Last Updated:** February 2, 2026
**Purpose:** Reference library for building production Kotlin Android apps
