# Flutter Quick Reference - For iOS Developers

Quick translation guide from iOS/SwiftUI to Flutter, specifically for building Android apps.

---

## 🎯 iOS → Flutter Stack Translation

### Your iOS TheCareRanchApp → Flutter Equivalent

```
iOS Technology              Flutter Equivalent              Package
─────────────────          ──────────────────              ───────
SwiftData + @Model         Hive + @HiveType                hive: ^2.2.3
@Observable class          @riverpod provider              flutter_riverpod: ^3.0.0
@Published var             StateNotifier/AsyncValue        (built-in to Riverpod)
Keychain                   FlutterSecureStorage            flutter_secure_storage: ^9.0.0
AVFoundation (record)      AudioRecorder                   record: ^5.0.0
OpenAI Whisper             Same (HTTP API)                 dio: ^5.4.0
OpenAI TTS                 Same (HTTP API)                 dio: ^5.4.0
AVAudioPlayer              AudioPlayer                     audioplayers: ^6.0.0
URLSession                 Dio                             dio: ^5.4.0
NavigationStack            GoRouter                        go_router: ^16.0.0
@AppStorage                SharedPreferences               shared_preferences: ^2.0.0
Task { }                   Future / async-await            (built-in)
.task { }                  ref.listen / initState          (built-in)
TabView                    BottomNavigationBar             (built-in)
```

---

## 📦 Essential Packages (Copy-Paste Ready)

```yaml
name: the_care_ranch_flutter
description: Voice-based task capture app

environment:
  sdk: ^3.9.0

dependencies:
  flutter:
    sdk: flutter

  # State Management
  flutter_riverpod: ^3.0.0
  riverpod_annotation: ^3.0.0

  # Navigation
  go_router: ^16.0.0

  # Network
  dio: ^5.4.0
  pretty_dio_logger: ^1.3.1          # HTTP logging

  # Storage
  hive: ^2.2.3
  hive_flutter: ^1.1.0
  flutter_secure_storage: ^9.0.0

  # Code Generation
  freezed_annotation: ^3.0.0
  json_annotation: ^4.9.0

  # Audio (for voice features)
  record: ^5.0.0                     # Recording
  audioplayers: ^6.0.0               # Playback
  path_provider: ^2.1.0              # File paths

  # UI
  flutter_animate: ^4.5.0            # Animations
  intl: ^0.20.0                      # Date formatting

  # Utilities
  logger: ^2.6.0                     # Logging
  shared_preferences: ^2.0.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0
  build_runner: ^2.4.0
  freezed: ^3.0.0
  json_serializable: ^6.9.0
  riverpod_generator: ^3.0.0
  hive_generator: ^2.0.0
```

---

## 🔄 Common Patterns: iOS → Flutter

### 1. Observable State

**iOS (SwiftUI + Observable):**
```swift
@Observable
class VoiceViewModel {
    var messages: [Message] = []
    var isRecording = false
    var pendingItems: [CapturedItem] = []

    func addMessage(_ text: String) {
        messages.append(Message(text: text))
    }

    func startRecording() {
        isRecording = true
    }
}

// In View:
struct VoiceView: View {
    @State var viewModel = VoiceViewModel()

    var body: some View {
        Text("Messages: \(viewModel.messages.count)")
    }
}
```

**Flutter (Riverpod):**
```dart
// State model (use Freezed)
@freezed
class VoiceState with _$VoiceState {
  const factory VoiceState({
    @Default([]) List<Message> messages,
    @Default(false) bool isRecording,
    @Default([]) List<CapturedItem> pendingItems,
  }) = _VoiceState;
}

// Provider
@riverpod
class VoiceViewModel extends _$VoiceViewModel {
  @override
  VoiceState build() {
    return const VoiceState();
  }

  void addMessage(String text) {
    state = state.copyWith(
      messages: [...state.messages, Message(text: text)],
    );
  }

  void startRecording() {
    state = state.copyWith(isRecording: true);
  }
}

// In Widget:
class VoiceView extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(voiceViewModelProvider);

    return Text('Messages: ${state.messages.length}');
  }
}
```

### 2. API Calls (Claude API)

**iOS (URLSession):**
```swift
func sendToClaude(_ prompt: String) async throws -> String {
    guard let apiKey = KeychainManager.shared.get("claudeKey") else {
        throw APIError.noKey
    }

    let url = URL(string: "https://api.anthropic.com/v1/messages")!
    var request = URLRequest(url: url)
    request.httpMethod = "POST"
    request.setValue(apiKey, forHTTPHeaderField: "x-api-key")
    request.setValue("application/json", forHTTPHeaderField: "Content-Type")

    let body: [String: Any] = [
        "model": "claude-sonnet-4-20250514",
        "messages": [["role": "user", "content": prompt]],
        "max_tokens": 1024
    ]
    request.httpBody = try JSONSerialization.data(withJSONObject: body)

    let (data, _) = try await URLSession.shared.data(for: request)
    let json = try JSONSerialization.jsonObject(with: data) as! [String: Any]
    return (json["content"] as! [[String: Any]])[0]["text"] as! String
}
```

**Flutter (Dio + Riverpod):**
```dart
// Dio provider
@riverpod
Dio dio(DioRef ref) {
  final dio = Dio(BaseOptions(
    baseUrl: 'https://api.anthropic.com/v1',
    headers: {
      'Content-Type': 'application/json',
      'anthropic-version': '2023-06-01',
    },
  ));

  dio.interceptors.add(PrettyDioLogger()); // Debug logging
  return dio;
}

// API key provider
@riverpod
Future<String> claudeApiKey(ClaudeApiKeyRef ref) async {
  final storage = FlutterSecureStorage();
  final key = await storage.read(key: 'claudeKey');
  if (key == null) throw Exception('No API key');
  return key;
}

// Claude API call
@riverpod
Future<String> sendToClaude(SendToClaudeRef ref, String prompt) async {
  final dio = ref.watch(dioProvider);
  final apiKey = await ref.watch(claudeApiKeyProvider.future);

  final response = await dio.post(
    '/messages',
    options: Options(headers: {'x-api-key': apiKey}),
    data: {
      'model': 'claude-sonnet-4-20250514',
      'messages': [
        {'role': 'user', 'content': prompt}
      ],
      'max_tokens': 1024,
    },
  );

  return response.data['content'][0]['text'] as String;
}

// In Widget:
Consumer(
  builder: (context, ref, child) {
    final response = ref.watch(sendToClaudeProvider('Hello'));

    return response.when(
      data: (text) => Text(text),
      loading: () => CircularProgressIndicator(),
      error: (err, stack) => Text('Error: $err'),
    );
  },
)
```

### 3. Local Database (SwiftData → Hive)

**iOS (SwiftData):**
```swift
@Model
class CapturedItem {
    var id: String = UUID().uuidString
    var title: String
    var category: String
    var urgency: String
    var createdAt: Date = Date()

    init(title: String, category: String, urgency: String) {
        self.title = title
        self.category = category
        self.urgency = urgency
    }
}

// Save
modelContext.insert(item)
try modelContext.save()

// Query all
let items = try modelContext.fetch(FetchDescriptor<CapturedItem>())

// Query filtered
let descriptor = FetchDescriptor<CapturedItem>(
    predicate: #Predicate { $0.category == "action" }
)
let actions = try modelContext.fetch(descriptor)
```

**Flutter (Hive):**
```dart
import 'package:hive/hive.dart';

part 'captured_item.g.dart';  // Generated file

@HiveType(typeId: 0)
class CapturedItem extends HiveObject {
  @HiveField(0)
  late String id;

  @HiveField(1)
  late String title;

  @HiveField(2)
  late String category;

  @HiveField(3)
  late String urgency;

  @HiveField(4)
  late DateTime createdAt;

  CapturedItem({
    String? id,
    required this.title,
    required this.category,
    required this.urgency,
    DateTime? createdAt,
  }) {
    this.id = id ?? Uuid().v4();
    this.createdAt = createdAt ?? DateTime.now();
  }
}

// Initialize (in main.dart)
void main() async {
  await Hive.initFlutter();
  Hive.registerAdapter(CapturedItemAdapter());
  await Hive.openBox<CapturedItem>('items');
  runApp(MyApp());
}

// Save
final box = Hive.box<CapturedItem>('items');
await box.add(item);

// Query all
final items = box.values.toList();

// Query filtered
final actions = box.values.where((item) => item.category == 'action').toList();

// Delete
await box.delete(item.key);
```

### 4. Voice Recording

**iOS (AVFoundation):**
```swift
let recorder: AVAudioRecorder
let settings: [String: Any] = [
    AVFormatIDKey: Int(kAudioFormatLinearPCM),
    AVSampleRateKey: 16000,
    AVNumberOfChannelsKey: 1
]

recorder = try AVAudioRecorder(url: fileURL, settings: settings)
recorder.record()

// Stop
recorder.stop()
let audioData = try Data(contentsOf: fileURL)
```

**Flutter (record package):**
```dart
import 'package:record/record.dart';

final recorder = AudioRecorder();

// Start
await recorder.start(
  const RecordConfig(
    encoder: AudioEncoder.pcm16bits,
    sampleRate: 16000,
    numChannels: 1,
  ),
  path: filePath,
);

// Stop
final path = await recorder.stop();
final audioData = await File(path!).readAsBytes();
```

### 5. UI Layouts

**iOS (SwiftUI):**
```swift
VStack(spacing: 16) {
    Text("Hello")
        .font(.title)
        .foregroundColor(.blue)

    HStack {
        Image(systemName: "mic.fill")
        Text("Recording")
    }
    .padding()
    .background(Color.gray.opacity(0.2))
    .cornerRadius(8)

    Button("Send") {
        sendMessage()
    }
    .buttonStyle(.borderedProminent)
}
.padding()
```

**Flutter:**
```dart
Column(
  spacing: 16,  // Note: requires flutter 3.16+
  children: [
    Text(
      'Hello',
      style: Theme.of(context).textTheme.titleLarge?.copyWith(
        color: Colors.blue,
      ),
    ),

    Container(
      padding: EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: Colors.grey.withOpacity(0.2),
        borderRadius: BorderRadius.circular(8),
      ),
      child: Row(
        children: [
          Icon(Icons.mic),
          SizedBox(width: 8),
          Text('Recording'),
        ],
      ),
    ),

    ElevatedButton(
      onPressed: sendMessage,
      child: Text('Send'),
    ),
  ],
).paddingAll(16);  // Using extension (create yourself)
```

### 6. Lists & ScrollViews

**iOS (SwiftUI):**
```swift
ScrollView {
    LazyVStack {
        ForEach(messages) { message in
            MessageBubble(message: message)
                .id(message.id)
        }
    }
}
.onChange(of: messages.count) {
    scrollToBottom()
}
```

**Flutter:**
```dart
ListView.builder(
  controller: scrollController,
  itemCount: messages.length,
  itemBuilder: (context, index) {
    return MessageBubble(message: messages[index]);
  },
);

// Auto-scroll when new message added
ref.listen(voiceViewModelProvider.select((s) => s.messages.length), (prev, next) {
  if (next > (prev ?? 0)) {
    scrollController.animateTo(
      scrollController.position.maxScrollExtent,
      duration: Duration(milliseconds: 300),
      curve: Curves.easeOut,
    );
  }
});
```

### 7. Navigation

**iOS (SwiftUI):**
```swift
NavigationStack {
    VoiceView()
        .navigationTitle("Voice")
        .toolbar {
            ToolbarItem {
                NavigationLink("Settings") {
                    SettingsView()
                }
            }
        }
}
```

**Flutter (go_router):**
```dart
final router = GoRouter(
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => VoiceView(),
      routes: [
        GoRoute(
          path: 'settings',
          builder: (context, state) => SettingsView(),
        ),
      ],
    ),
  ],
);

// In widget:
MaterialApp.router(
  routerConfig: router,
);

// Navigate:
context.go('/settings');
context.pop();
```

---

## 🎨 Widget Equivalents

| iOS SwiftUI | Flutter | Notes |
|-------------|---------|-------|
| `Text("Hello")` | `Text('Hello')` | Single quotes in Dart |
| `Button("Tap") { }` | `ElevatedButton(onPressed: () {}, child: Text('Tap'))` | More verbose |
| `Image(systemName: "mic")` | `Icon(Icons.mic)` | Material icons |
| `VStack { }` | `Column(children: [])` | Vertical |
| `HStack { }` | `Row(children: [])` | Horizontal |
| `ZStack { }` | `Stack(children: [])` | Layered |
| `ScrollView { }` | `SingleChildScrollView(child: )` | Single child |
| `List { }` | `ListView.builder()` | For lists |
| `TextField("", text: $text)` | `TextField(controller: controller)` | Need controller |
| `Toggle("", isOn: $bool)` | `Switch(value: bool, onChanged: (v) {})` | |
| `.padding()` | `Padding(padding: EdgeInsets.all(8))` | |
| `.frame(width: 100, height: 50)` | `SizedBox(width: 100, height: 50)` | |
| `.background(.red)` | `Container(color: Colors.red)` | |
| `.cornerRadius(8)` | `ClipRRect(borderRadius: BorderRadius.circular(8))` | |
| `.sheet(isPresented:)` | `showModalBottomSheet()` | Function call |
| `.alert(isPresented:)` | `showDialog()` | Function call |
| `@State var count = 0` | `int count = 0; setState(() {})` | In StatefulWidget |
| `.task { }` | `FutureBuilder` or `ref.listen` | |
| `.onChange(of:)` | `ref.listen` | Riverpod |

---

## 🚀 Common Tasks (Copy-Paste Ready)

### 1. Setup Hive (like SwiftData)

```dart
// main.dart
import 'package:hive_flutter/hive_flutter.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize Hive
  await Hive.initFlutter();

  // Register adapters
  Hive.registerAdapter(CapturedItemAdapter());
  Hive.registerAdapter(MessageAdapter());

  // Open boxes
  await Hive.openBox<CapturedItem>('items');
  await Hive.openBox<Message>('messages');

  runApp(
    ProviderScope(
      child: MyApp(),
    ),
  );
}
```

### 2. Setup Dio with Interceptors

```dart
@riverpod
Dio dio(DioRef ref) {
  final dio = Dio(BaseOptions(
    baseUrl: 'https://api.anthropic.com/v1',
    connectTimeout: Duration(seconds: 30),
    receiveTimeout: Duration(seconds: 30),
  ));

  // Add logging
  dio.interceptors.add(PrettyDioLogger(
    requestHeader: true,
    requestBody: true,
    responseHeader: false,
    responseBody: true,
  ));

  // Add auth token
  dio.interceptors.add(InterceptorsWrapper(
    onRequest: (options, handler) async {
      final apiKey = await FlutterSecureStorage().read(key: 'claudeKey');
      if (apiKey != null) {
        options.headers['x-api-key'] = apiKey;
      }
      handler.next(options);
    },
  ));

  return dio;
}
```

### 3. Async Data with Loading/Error States

```dart
// Provider
@riverpod
Future<List<CapturedItem>> items(ItemsRef ref) async {
  final box = Hive.box<CapturedItem>('items');
  await Future.delayed(Duration(milliseconds: 500)); // Simulate delay
  return box.values.toList();
}

// Widget
class HistoryView extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final itemsAsync = ref.watch(itemsProvider);

    return itemsAsync.when(
      data: (items) => ListView.builder(
        itemCount: items.length,
        itemBuilder: (context, index) {
          return ItemCard(item: items[index]);
        },
      ),
      loading: () => Center(child: CircularProgressIndicator()),
      error: (error, stack) => Center(
        child: Text('Error: $error'),
      ),
    );
  }
}
```

### 4. Form Validation

```dart
class SettingsForm extends StatefulWidget {
  @override
  State<SettingsForm> createState() => _SettingsFormState();
}

class _SettingsFormState extends State<SettingsForm> {
  final _formKey = GlobalKey<FormState>();
  final _apiKeyController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      child: Column(
        children: [
          TextFormField(
            controller: _apiKeyController,
            decoration: InputDecoration(labelText: 'API Key'),
            obscureText: true,
            validator: (value) {
              if (value == null || value.isEmpty) {
                return 'Please enter API key';
              }
              if (!value.startsWith('sk-')) {
                return 'Invalid API key format';
              }
              return null;
            },
          ),
          SizedBox(height: 16),
          ElevatedButton(
            onPressed: () async {
              if (_formKey.currentState!.validate()) {
                // Save to secure storage
                await FlutterSecureStorage().write(
                  key: 'claudeKey',
                  value: _apiKeyController.text,
                );
                ScaffoldMessenger.of(context).showSnackBar(
                  SnackBar(content: Text('API key saved')),
                );
              }
            },
            child: Text('Save'),
          ),
        ],
      ),
    );
  }
}
```

### 5. Bottom Navigation (TabView)

```dart
class MainView extends StatefulWidget {
  @override
  State<MainView> createState() => _MainViewState();
}

class _MainViewState extends State<MainView> {
  int _currentIndex = 0;

  final _pages = [
    VoiceView(),
    HistoryView(),
    SettingsView(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _pages[_currentIndex],
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _currentIndex,
        onTap: (index) => setState(() => _currentIndex = index),
        items: [
          BottomNavigationBarItem(
            icon: Icon(Icons.mic),
            label: 'Voice',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.history),
            label: 'History',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.settings),
            label: 'Settings',
          ),
        ],
      ),
    );
  }
}
```

---

## 🐛 Common Gotchas

### 1. Null Safety
```dart
// iOS: var name: String?
// Flutter: String? name

// iOS: if let name = name { }
// Flutter: if (name != null) { }

// iOS: name ?? "default"
// Flutter: name ?? 'default'  // Same!
```

### 2. Const Constructors
```dart
// Always use const when possible (better performance)
const Text('Hello')          // ✅ Good
Text('Hello')                // ⚠️ OK but not optimal

const Padding(...)           // ✅ Good
Padding(...)                 // ⚠️ Creates new instance every rebuild
```

### 3. BuildContext
```dart
// Don't use context after async gap
void badExample(BuildContext context) async {
  await Future.delayed(Duration(seconds: 1));
  Navigator.pop(context);  // ❌ Context might be invalid
}

// Store mounted check
void goodExample(BuildContext context) async {
  await Future.delayed(Duration(seconds: 1));
  if (context.mounted) {  // ✅ Check if still valid
    Navigator.pop(context);
  }
}
```

### 4. ListView in Column
```dart
// ❌ WRONG - ListView in Column causes error
Column(
  children: [
    ListView(...),  // Error: unbounded height
  ],
)

// ✅ CORRECT - Use Expanded
Column(
  children: [
    Expanded(
      child: ListView(...),
    ),
  ],
)
```

---

## 🎯 Project Structure

```
lib/
├── main.dart                       # Entry point
│
├── core/
│   ├── network/
│   │   └── dio_provider.dart       # Dio setup
│   ├── storage/
│   │   └── hive_service.dart       # Hive initialization
│   └── theme/
│       └── app_theme.dart          # Theme definition
│
├── domain/
│   └── models/
│       ├── captured_item.dart      # @freezed model
│       ├── captured_item.g.dart    # Generated
│       ├── captured_item.freezed.dart  # Generated
│       ├── message.dart
│       └── ...
│
├── data/
│   ├── repositories/
│   │   ├── claude_repository.dart  # API calls
│   │   └── items_repository.dart   # DB operations
│   └── local/
│       ├── captured_item_hive.dart # @HiveType model
│       └── captured_item_hive.g.dart  # Generated
│
├── providers/
│   ├── voice_provider.dart         # @riverpod
│   ├── voice_provider.g.dart       # Generated
│   ├── history_provider.dart
│   └── settings_provider.dart
│
└── ui/
    ├── voice/
    │   ├── voice_view.dart
    │   └── widgets/
    │       ├── message_bubble.dart
    │       └── recording_indicator.dart
    ├── history/
    │   ├── history_view.dart
    │   └── widgets/
    │       └── item_card.dart
    └── settings/
        └── settings_view.dart
```

---

## 📝 Setup Commands

```bash
# Create project
flutter create --org com.thecareranch the_care_ranch_flutter
cd the_care_ranch_flutter

# Add packages
flutter pub add flutter_riverpod riverpod_annotation dio hive hive_flutter \
  flutter_secure_storage record audioplayers path_provider go_router \
  freezed_annotation json_annotation logger intl

# Add dev dependencies
flutter pub add -d build_runner freezed json_serializable \
  riverpod_generator hive_generator flutter_lints

# Generate code (run once, then whenever models change)
dart run build_runner build --delete-conflicting-outputs

# Watch mode (auto-regenerate on file changes)
dart run build_runner watch --delete-conflicting-outputs

# Run app
flutter run

# Run on specific device
flutter devices
flutter run -d <device-id>

# Build APK
flutter build apk --release

# Install on device
flutter install
```

---

## 🔗 Resources

- **Riverpod Docs**: https://riverpod.dev
- **Flutter Docs**: https://docs.flutter.dev
- **Dart Docs**: https://dart.dev
- **Pub.dev** (packages): https://pub.dev
- **Material Icons**: https://fonts.google.com/icons

---

## 📚 Reference Projects

All reference code is in `/Users/willemvandenberg/dev/android/flutter/`:

1. **1-riverpod-examples/** - Riverpod state management patterns
2. **2-bloc-examples/** - Bloc state management patterns
3. **3-flutter-official-samples/** - Official Flutter samples

**Most Important:**
- `3-flutter-official-samples/compass_app/` - Complete production app
- `1-riverpod-examples/examples/marvel/` - API integration with Dio

---

Good luck building your Flutter Android app! 🚀
