# Flutter Reference Projects

Production-ready reference codebases for building Android/Flutter apps.

## 📁 Directory Structure

```
/Users/willemvandenberg/dev/android/flutter/
├── 1-riverpod-examples/           # Modern state management
├── 2-bloc-examples/               # Structured state management
├── 3-flutter-official-samples/    # Official Flutter samples
├── README.md                      # This file
└── QUICK_REFERENCE.md            # iOS → Flutter cheat sheet
```

---

## 1️⃣ Riverpod Examples

**Path:** `1-riverpod-examples/`

**Best for:** Modern state management, dependency injection, async operations

### Key Examples to Study:

#### Basic Counter (Start Here)
```
examples/counter/
```
- Simple Riverpod provider
- UI reactivity
- State updates

#### Todo App (Medium Complexity)
```
examples/todos/
```
- CRUD operations
- Multiple providers
- Provider composition

#### Marvel API App (Production-Ready) ⭐
```
examples/marvel/
```
- REST API integration with Dio
- Async data fetching
- Error handling & retry logic
- Pagination
- Real-world architecture
- **BEST REFERENCE FOR API CALLS**

#### Authentication Flow
```
examples/first_app/
```
- Login/logout flow
- Protected routes
- Session management

### Key Code Patterns:

**Provider Definition:**
```dart
// examples/marvel/lib/src/providers.dart
@riverpod
Future<List<Character>> characters(CharactersRef ref) async {
  final dio = ref.watch(dioProvider);
  final response = await dio.get('/characters');
  return parseCharacters(response.data);
}
```

**Widget Integration:**
```dart
// examples/marvel/lib/src/screens/home.dart
Consumer(
  builder: (context, ref, child) {
    final characters = ref.watch(charactersProvider);
    return characters.when(
      data: (data) => ListView.builder(...),
      loading: () => CircularProgressIndicator(),
      error: (err, stack) => Text('Error: $err'),
    );
  },
)
```

---

## 2️⃣ Bloc Examples

**Path:** `2-bloc-examples/`

**Best for:** Complex business logic, predictable state changes, testing

### Key Examples to Study:

#### Counter (Start Here)
```
examples/flutter_counter/
```
- Basic Bloc pattern
- Events and states
- BlocBuilder widget

#### Login Flow ⭐
```
examples/flutter_login/
```
- Form validation
- Authentication flow
- Loading/error states
- **BEST REFERENCE FOR FORMS**

#### Infinite List
```
examples/flutter_infinite_list/
```
- Pagination patterns
- API integration
- Debouncing requests

#### Timer
```
examples/flutter_timer/
```
- Background tasks
- Ticker/streams
- Pause/resume logic

#### Shopping Cart
```
examples/flutter_shopping_cart/
```
- Multiple Blocs coordination
- Inter-bloc communication
- Complex state management

### Key Code Patterns:

**Bloc Definition:**
```dart
// examples/flutter_counter/lib/counter/bloc/counter_bloc.dart
class CounterBloc extends Bloc<CounterEvent, CounterState> {
  CounterBloc() : super(CounterState(count: 0)) {
    on<CounterIncrementPressed>(_onIncrementPressed);
  }

  void _onIncrementPressed(event, emit) {
    emit(state.copyWith(count: state.count + 1));
  }
}
```

**Widget Integration:**
```dart
BlocBuilder<CounterBloc, CounterState>(
  builder: (context, state) {
    return Text('${state.count}');
  },
)
```

---

## 3️⃣ Flutter Official Samples

**Path:** `3-flutter-official-samples/`

**Best for:** UI patterns, navigation, platform integration, complete apps

### Key Examples to Study:

#### Compass App (Full Production App) ⭐⭐⭐
```
compass_app/app/
```
- **MOST IMPORTANT REFERENCE**
- Complete production architecture
- go_router navigation
- Freezed models
- Provider state management
- Internationalization (i18n)
- Testing setup
- Clean architecture
- **USE THIS AS YOUR BLUEPRINT**

**Project Structure:**
```
compass_app/app/lib/
├── config/           # Router, theme, constants
├── data/             # API clients, repositories
├── domain/           # Models, entities
├── ui/               # Screens, widgets
└── utils/            # Helpers, extensions
```

#### Navigation & Routing
```
navigation_and_routing/
```
- go_router implementation
- Deep linking
- Nested navigation
- Route guards

#### Form Validation
```
form_app/
```
- Complex forms
- Validation patterns
- User input handling

#### Provider Shopping App
```
provider_shopper/
```
- Provider pattern (older, simpler than Riverpod)
- Cart logic
- Multi-screen state

#### Animations
```
animations/
```
- Hero animations
- Page transitions
- Custom animations

#### Platform Channels
```
platform_channels/
```
- Native Android/iOS integration
- Method channels
- Platform-specific code

### Key Code Patterns from Compass App:

**Freezed Models:**
```dart
// compass_app/app/lib/domain/models/destination/destination.dart
@freezed
class Destination with _$Destination {
  const factory Destination({
    required String id,
    required String name,
    String? imageUrl,
  }) = _Destination;

  factory Destination.fromJson(Map<String, dynamic> json) =>
      _$DestinationFromJson(json);
}
```

**Go Router Setup:**
```dart
// compass_app/app/lib/config/router.dart
final router = GoRouter(
  initialLocation: '/',
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => HomeScreen(),
    ),
    GoRoute(
      path: '/details/:id',
      builder: (context, state) => DetailsScreen(
        id: state.pathParameters['id']!,
      ),
    ),
  ],
);
```

**Repository Pattern:**
```dart
// compass_app/app/lib/data/repositories/destination_repository.dart
abstract class DestinationRepository {
  Future<List<Destination>> getDestinations();
}

class DestinationRepositoryImpl implements DestinationRepository {
  final ApiClient _apiClient;

  @override
  Future<List<Destination>> getDestinations() async {
    final response = await _apiClient.get('/destinations');
    return response.map((json) => Destination.fromJson(json)).toList();
  }
}
```

---

## 🎯 Recommended Study Path

### Week 1: Basics
1. **1-riverpod-examples/examples/counter/** - Understand providers
2. **2-bloc-examples/examples/flutter_counter/** - Understand events/states
3. **3-flutter-official-samples/navigation_and_routing/** - Navigation basics

### Week 2: Real Apps
1. **1-riverpod-examples/examples/marvel/** - API integration
2. **2-bloc-examples/examples/flutter_login/** - Authentication & forms
3. **3-flutter-official-samples/form_app/** - Complex forms

### Week 3: Production
1. **3-flutter-official-samples/compass_app/** - **Complete study, most important**
2. **1-riverpod-examples/examples/todos/** - CRUD operations
3. **2-bloc-examples/examples/flutter_shopping_cart/** - Complex state

---

## 🔧 Recommended Stack (Based on These Examples)

### For Building Android Apps (Like Your iOS Voice App):

```yaml
dependencies:
  flutter:
    sdk: flutter

  # State Management (Choose ONE)
  flutter_riverpod: ^3.0.0      # ← Recommended (more modern)
  riverpod_annotation: ^3.0.0
  # OR
  flutter_bloc: ^9.1.0          # ← Alternative (more structured)

  # Navigation (Essential)
  go_router: ^16.0.0            # See: compass_app, navigation_and_routing

  # Network (Essential)
  dio: ^5.4.0                   # See: riverpod marvel example
  pretty_dio_logger: ^1.3.1     # Debug HTTP calls

  # Local Storage
  hive: ^2.2.3                  # NoSQL DB (iOS SwiftData equivalent)
  hive_flutter: ^1.1.0

  # Secure Storage
  flutter_secure_storage: ^9.0.0  # iOS Keychain equivalent

  # Code Generation (Highly Recommended)
  freezed_annotation: ^3.0.0    # See: compass_app models
  json_annotation: ^4.9.0

  # Utilities
  logger: ^2.6.0                # Logging
  intl: ^0.20.0                 # Internationalization

  # Audio (for voice apps)
  record: ^5.0.0                # Voice recording
  audioplayers: ^6.0.0          # Audio playback (TTS)
  path_provider: ^2.1.0         # File paths

dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.0
  freezed: ^3.0.0
  json_serializable: ^6.9.0
  riverpod_generator: ^3.0.0    # If using Riverpod
  flutter_lints: ^5.0.0
```

---

## 📋 Architecture Comparison: iOS → Flutter

### Your iOS TheCareRanchApp Structure:
```
TheCareRanchApp/
├── Models/           # CapturedItem, Conversation
├── Services/         # VoiceRecording, LLM, TTS
├── Features/         # Voice, History, Settings
└── Core/             # Network, Storage, Theme
```

### Flutter Equivalent (Based on Compass App):
```
flutter_app/lib/
├── domain/
│   └── models/       # CapturedItem, Message (use Freezed)
├── data/
│   ├── repositories/ # Claude API, Items repository
│   └── local/        # Hive storage
├── providers/        # Riverpod providers (replaces @Observable)
├── ui/
│   ├── voice/        # VoiceView
│   ├── history/      # HistoryView
│   └── settings/     # SettingsView
├── core/
│   ├── network/      # Dio setup
│   ├── storage/      # Hive setup
│   └── theme/        # App theme
└── main.dart
```

### iOS → Flutter Technology Mapping:

| iOS | Flutter | Reference |
|-----|---------|-----------|
| `@Observable class` | `@riverpod` provider | 1-riverpod-examples/marvel |
| `SwiftData` | `Hive` + `HiveObject` | 3-flutter-official-samples/compass_app |
| `Keychain` | `flutter_secure_storage` | - |
| `AVFoundation` (record) | `record` package | - |
| `AVSpeechSynthesizer` | `audioplayers` + TTS API | - |
| `URLSession` | `Dio` | 1-riverpod-examples/marvel |
| `NavigationStack` | `go_router` | 3-flutter-official-samples/compass_app |
| `@Published var` | `StateNotifier` / `AsyncValue` | 1-riverpod-examples |
| `@AppStorage` | `shared_preferences` | - |
| `Task { }` | `Future` / `async` | All examples |

---

## 🚀 Quick Start Commands

### Install Flutter (if needed):
```bash
# macOS
brew install flutter

# Verify installation
flutter doctor
```

### Run Examples:

```bash
# 1. Riverpod Counter
cd ~/dev/android/flutter/1-riverpod-examples/examples/counter
flutter pub get
flutter run

# 2. Bloc Counter
cd ~/dev/android/flutter/2-bloc-examples/examples/flutter_counter
flutter pub get
flutter run

# 3. Compass App (BEST REFERENCE)
cd ~/dev/android/flutter/3-flutter-official-samples/compass_app/app
flutter pub get
flutter run
```

### Generate Code (for Freezed/Riverpod):
```bash
# In your project directory
dart run build_runner watch --delete-conflicting-outputs
```

---

## 🔍 Where to Find Specific Patterns

| Need This | Look Here |
|-----------|-----------|
| **API calls with Dio** | `1-riverpod-examples/examples/marvel/` |
| **Forms & validation** | `2-bloc-examples/examples/flutter_login/` or `3-flutter-official-samples/form_app/` |
| **Navigation & routing** | `3-flutter-official-samples/compass_app/` or `navigation_and_routing/` |
| **Authentication flow** | `2-bloc-examples/examples/flutter_login/` |
| **Local database (Hive)** | Add to compass_app pattern |
| **Testing** | `3-flutter-official-samples/compass_app/test/` |
| **Animations** | `3-flutter-official-samples/animations/` |
| **Platform channels** | `3-flutter-official-samples/platform_channels/` |
| **Infinite scroll** | `2-bloc-examples/examples/flutter_infinite_list/` |
| **State management** | `1-riverpod-examples/` (modern) or `2-bloc-examples/` (structured) |
| **Complete architecture** | `3-flutter-official-samples/compass_app/` ⭐ |

---

## 💡 Tips for Your Voice App

Based on your iOS TheCareRanchApp:

1. **Study These First (in order):**
   - ✅ `3-flutter-official-samples/compass_app/` - Complete architecture
   - ✅ `1-riverpod-examples/examples/marvel/` - API integration (for Claude API)
   - ✅ `2-bloc-examples/examples/flutter_login/` - Forms & validation

2. **For Voice Features:**
   - Use `record` package (like iOS AVFoundation)
   - Use `audioplayers` for TTS playback
   - Store recordings in `getApplicationDocumentsDirectory()` from `path_provider`

3. **For Chat UI:**
   - Study `compass_app/ui/` for widget organization
   - Use `ListView.builder` with `ScrollController` for auto-scroll
   - Look at `animations/` for smooth message transitions

4. **For Claude API Integration:**
   - Copy `1-riverpod-examples/examples/marvel/` Dio setup exactly
   - Add `dio_logger` for debugging
   - Use `AsyncValue` from Riverpod for loading/error states
   - Store API key with `flutter_secure_storage`

5. **For Data Persistence:**
   - Use Hive for `CapturedItem` storage (like your iOS SwiftData)
   - Create `@HiveType` models similar to your `@Model` classes
   - Initialize Hive in `main()` before `runApp()`

---

## 📚 Additional Resources

### Official Documentation:
- **Riverpod**: https://riverpod.dev
- **Bloc**: https://bloclibrary.dev
- **Flutter**: https://docs.flutter.dev
- **Dio**: https://pub.dev/packages/dio
- **Go Router**: https://pub.dev/packages/go_router
- **Hive**: https://docs.hivedb.dev

### Best Practices:
1. **Follow Compass App architecture** for structure
2. **Use Freezed for models** (immutability + copyWith)
3. **Use Riverpod for state** (cleaner than Bloc for simple apps)
4. **Use go_router for navigation** (type-safe, deep linking)
5. **Use Dio for networking** (better than http package)

---

## 🎯 Next Steps

1. **Install Flutter** (if not already):
   ```bash
   brew install flutter
   flutter doctor
   ```

2. **Run the Compass App**:
   ```bash
   cd ~/dev/android/flutter/3-flutter-official-samples/compass_app/app
   flutter pub get
   flutter run
   ```

3. **Study the architecture** - Look at the folder structure and how things connect

4. **Create your voice app**:
   ```bash
   cd ~/dev/android
   flutter create --org com.thecareranch the_care_ranch_flutter
   ```

5. **Add packages and start building** using patterns from these examples

---

Happy coding! 🚀
