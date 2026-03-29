# VEXTRA APP — Complete Architecture & Implementation Guide
## Your Interview Preparation Bible

> **How to use this document:** Read it like a textbook. Every concept is explained from scratch
> with the exact code from YOUR project. By the end, you'll be able to explain every line
> to an interviewer confidently.

---

# PART 1: FLUTTER FUNDAMENTALS & PROJECT FOUNDATIONS

---

## Chapter 1: What is Flutter and How Does It Work?

### 1.1 Flutter in One Sentence
Flutter is Google's UI toolkit that lets you build natively compiled applications for
mobile, web, and desktop from a **single Dart codebase**.

### 1.2 Key Terminology You MUST Know

| Term | What It Means | Interview Tip |
|------|--------------|---------------|
| **Widget** | Everything in Flutter is a widget — buttons, text, layouts, even the app itself. Think of them as LEGO blocks. | "In Flutter, the UI is composed entirely of widgets arranged in a tree structure." |
| **StatelessWidget** | A widget that NEVER changes after it's built. Example: a static label. | "I use StatelessWidget when the UI doesn't depend on any mutable state." |
| **StatefulWidget** | A widget that CAN change. It has a `State` object that persists across rebuilds. | "StatefulWidget is for UI that reacts to user interaction or data changes." |
| **BuildContext** | A handle to the location of a widget in the widget tree. Used to find parent widgets. | "BuildContext gives us access to the widget's position in the tree, which is how we look up inherited data like Theme or Provider." |
| **Widget Tree** | The hierarchy of all widgets. Flutter rebuilds parts of this tree when state changes. | "Flutter's reactive framework rebuilds only the subtree whose state has changed, making it performant." |

### 1.3 The Dart Language — Syntax Essentials

Dart is the language Flutter uses. Here are the syntax patterns you'll see everywhere in our codebase:

#### Null Safety (`?`, `!`, `??`)
```dart
String? name;          // This variable CAN be null (the ? makes it nullable)
String name = "Raj";   // This variable can NEVER be null

// The ?? operator: "use left side if not null, otherwise use right side"
final displayName = name ?? "Anonymous";

// The ! operator: "I promise this is NOT null" (crashes if it is)
final length = name!.length;
```

#### `async` / `await` — Handling Asynchronous Operations
```dart
// Without async/await (callback hell):
fetchData().then((data) {
  processData(data).then((result) {
    print(result);
  });
});

// With async/await (clean, readable):
Future<void> loadData() async {
  final data = await fetchData();       // Wait for this to finish
  final result = await processData(data); // Then wait for this
  print(result);
}
```
**Interview Tip:** "We use `async/await` extensively because our app makes network calls,
database queries, and WebSocket connections — all of which are asynchronous operations.
`await` pauses execution until the `Future` completes, keeping our code linear and readable."

#### `final` vs `const` vs `late`
```dart
final String name = "Raj";    // Set once at runtime, never changes after
const String appName = "Vextra"; // Set at COMPILE time, truly immutable
late String token;              // Will be set later, but MUST be set before use
```

#### Generics (`<T>`)
```dart
List<String> names = ["Raj", "Alex"];  // A list that can ONLY hold Strings
Map<String, dynamic> json = {};          // A map with String keys, any value type
Future<bool> login() async { ... }       // A Future that will return a bool
```

---

## Chapter 2: Your Project Structure — The Bird's Eye View

Here is how the Vextra codebase is organized. This is an **enterprise-grade layered architecture**.

```
lib/
├── main.dart                    ← App entry point (bootstrapping)
├── core/
│   ├── config.dart              ← API URLs, app constants
│   └── database/
│       ├── database_service.dart ← Isar DB singleton manager
│       ├── isar_schemas.dart     ← Data models for local storage
│       └── isar_schemas.g.dart   ← Auto-generated Isar code
├── services/                    ← Network & system services
│   ├── api_client.dart          ← HTTP client with auth interceptors
│   ├── auth_service.dart        ← Login/signup API calls
│   ├── chat_service.dart        ← Chat API calls
│   ├── websocket_service.dart   ← Real-time messaging via WebSocket
│   ├── presence_service.dart    ← Online/offline tracking
│   ├── sync_service.dart        ← Offline queue & connectivity
│   ├── push_notification_service.dart ← FCM notifications
│   ├── post_service.dart        ← Post/feed API calls
│   └── oauth_service.dart       ← Social media OAuth
├── repositories/                ← Cache-first data access
│   ├── chat_repository.dart     ← Messages & conversations
│   ├── post_repository.dart     ← Feed & posts
│   └── notification_repository.dart ← Notifications
├── providers/                   ← State management (business logic)
│   ├── auth_provider.dart       ← User auth state
│   ├── chat_provider.dart       ← Chat state
│   ├── social_provider.dart     ← Follow/unfollow, search
│   ├── inspire_provider.dart    ← Feed/posts state
│   ├── creation_provider.dart   ← Post creation flow
│   ├── notification_provider.dart ← Notification state
│   ├── presence_provider.dart   ← Online users state
│   └── settings_provider.dart   ← User settings
├── screens/                     ← UI pages
├── widgets/                     ← Reusable UI components
└── theme/                       ← Design system
    ├── app_theme.dart           ← Colors, typography
    └── theme_manager.dart       ← Dark/light mode switching
```

### Why This Structure? (Interview Answer)
> "We follow a **layered architecture** inspired by Clean Architecture principles.
> The key idea is **separation of concerns**: each layer has a single responsibility.
> Services handle raw API communication. Repositories add caching intelligence on top.
> Providers hold UI-facing state. This makes the codebase testable, maintainable,
> and allows any layer to be swapped without affecting the others."

---

## Chapter 3: The Entry Point — `main.dart` Explained Line by Line

This is the FIRST thing that runs when your app starts. Let's break it down:

### 3.1 The `main()` Function

```dart
void main() async {
  // This line MUST come first if you call any async code before runApp()
  WidgetsFlutterBinding.ensureInitialized();
```
**What is `WidgetsFlutterBinding.ensureInitialized()`?**
- Flutter's engine needs to be ready before you can do things like access files or call APIs.
- If your `main()` function is `async` (which ours is, because we initialize Firebase and Isar),
  you MUST call this first. Without it, the app will crash.

**Interview Tip:** "We call `WidgetsFlutterBinding.ensureInitialized()` because our app
performs asynchronous initialization (Firebase, database) before `runApp()`. This ensures
the Flutter engine's binding to the platform is established first."

### 3.2 Firebase Initialization

```dart
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
```
- `Firebase.initializeApp()` connects your app to your Firebase project.
- `DefaultFirebaseOptions.currentPlatform` automatically picks the right config
  (Android vs iOS vs Web) from the generated `firebase_options.dart` file.
- The `await` keyword means "don't proceed until Firebase is fully ready."

### 3.3 Database Initialization

```dart
  try {
    await DatabaseService.initialize();
  } catch (e) {
    debugPrint('Database initialization failed: $e');
  }
```
- This creates our local Isar database on the device.
- We wrap it in `try/catch` because if the DB fails to initialize, we don't want the
  entire app to crash — the app can still work in online-only mode.

**Interview Tip:** "We use defensive initialization with try/catch for the database because
it's not critical for app startup. If it fails, the app gracefully degrades to online-only mode
instead of crashing."

### 3.4 Starting Services

```dart
  // Initialize the offline sync service
  SyncService.instance.initialize();

  // Initialize push notification service
  PushNotificationService().initialize();
```
- `SyncService` starts listening for connectivity changes (online/offline).
- `PushNotificationService` requests notification permissions and registers the FCM token.
- Neither of these is `await`ed — they run in the background without blocking app startup.

### 3.5 The Provider Tree — `MultiProvider`
This is one of the MOST important concepts in the app:

```dart
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider()),
        ChangeNotifierProvider(create: (_) => ChatProvider()),
        ChangeNotifierProvider(create: (_) => SocialProvider()),
        ChangeNotifierProvider(create: (_) => InspireProvider()),
        ChangeNotifierProvider(create: (_) => CreationProvider()),
        ChangeNotifierProvider(create: (_) => NotificationProvider()),
        ChangeNotifierProvider(create: (_) => PresenceProvider()),
        ChangeNotifierProvider(create: (_) => SettingsProvider()),
        ChangeNotifierProvider(create: (_) => themeManager),
      ],
      child: const MyApp(),
    ),
  );
```

**What is `MultiProvider`?**
- It's a convenience widget that wraps your app in MULTIPLE providers at once.
- Without it, you'd have deeply nested code like:
  ```dart
  Provider(
    create: ...,
    child: Provider(
      create: ...,
      child: Provider(
        create: ...,
        child: MyApp(), // deeply nested!
      ),
    ),
  )
  ```

**What is `ChangeNotifierProvider`?**
- It creates an instance of a class (like `AuthProvider()`) and makes it available
  to ALL widgets below it in the tree.
- The `create: (_) =>` syntax is a factory function. The `_` means "I don't need the
  BuildContext parameter."

**Interview Tip:** "We use `MultiProvider` at the root of our widget tree to inject all
our state management objects. This follows the Dependency Injection pattern — any widget
anywhere in the tree can access any provider using `context.read()` or `context.watch()`."

### 3.6 The `MyApp` Widget

```dart
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return Consumer<ThemeManager>(
      builder: (context, theme, _) {
        return MaterialApp.router(
          title: 'Vextra',
          theme: AppTheme.lightTheme,
          darkTheme: AppTheme.darkTheme,
          themeMode: theme.themeMode,
          routerConfig: _router,
        );
      },
    );
  }
}
```

**Breaking this down:**
- `Consumer<ThemeManager>` — This widget LISTENS to `ThemeManager`. Whenever `ThemeManager`
  calls `notifyListeners()`, this `Consumer` rebuilds.
- `MaterialApp.router` — This is the root Material Design widget configured with `go_router`
  (the `.router` constructor integrates declarative routing).
- `theme:` and `darkTheme:` — We provide both light and dark theme data.
- `themeMode: theme.themeMode` — This dynamically switches between light/dark/system based
  on user preference.

---

## Chapter 4: Configuration & Constants

### 4.1 `Config` Class (`core/config.dart`)

```dart
class Config {
  static const String baseUrl =
      'https://vextra-backend-842753730816.us-central1.run.app/api/v1';
  static const String appName = 'Vextra';
}
```

**What is `static const`?**
- `static` means it belongs to the CLASS, not to an instance. You access it as `Config.baseUrl`
  without creating a `Config` object.
- `const` means the value is known at compile time and will NEVER change.

**Interview Tip:** "We centralize all configuration in a dedicated `Config` class using
`static const` fields. This follows the Single Source of Truth principle — if the API URL
changes, we update it in exactly one place."

---

## Chapter 5: Theming & Design System

### 5.1 `AppTheme` — The Design Token System

```dart
class AppColors {
  // Brand
  static Color primary = const Color(0xFFE53935); // Red accent

  // Backgrounds
  static const Color backgroundLight = Color(0xFFF8F9FA);
  static const Color backgroundDark = Color(0xFF121212);

  // Surfaces (cards, dialogs)
  static const Color surfaceLight = Color(0xFFFFFFFF);
  static const Color surfaceDark = Color(0xFF1E1E1E);

  // Borders
  static const Color borderLight = Color(0xFFE0E0E0);
  static const Color borderDark = Color(0xFF2C2C2C);
}
```

**What are Design Tokens?**
- Design tokens are named constants that represent your visual design decisions.
- Instead of writing `Color(0xFFE53935)` everywhere, you write `AppColors.primary`.
- If the brand color changes, you update ONE line, not 200 files.

### 5.2 The `ThemeManager` — Reactive Theme Switching

```dart
class ThemeManager extends ChangeNotifier {
  ThemeMode _themeMode = ThemeMode.system;

  ThemeMode get themeMode => _themeMode;

  void setThemeMode(ThemeMode mode) {
    _themeMode = mode;
    notifyListeners(); // This triggers a rebuild of Consumer<ThemeManager>
  }

  void setThemeColor(String colorName) {
    // Dynamically update the primary color
    AppColors.primary = _colorFromName(colorName);
    notifyListeners();
  }
}
```

**How does `notifyListeners()` work?**
- `ThemeManager extends ChangeNotifier` — this gives it the ability to have "listeners."
- When you wrap a widget in `Consumer<ThemeManager>`, that widget becomes a listener.
- Calling `notifyListeners()` tells ALL listeners: "Hey, my data changed, rebuild yourselves!"

**Interview Tip:** "Our theming system is fully reactive. The `ThemeManager` extends
`ChangeNotifier` and is provided at the root of the widget tree. When a user changes their
theme preference in settings, `ThemeManager.setThemeMode()` is called, which triggers
`notifyListeners()`, causing `MaterialApp` to rebuild with the new theme — no app restart needed."

---

## Chapter 6: Understanding Singletons (Used Everywhere in Our App)

A **Singleton** is a design pattern that ensures a class has only ONE instance throughout
the entire app.

### Why do we need Singletons?
- We want exactly ONE database connection, not ten.
- We want exactly ONE HTTP client, not one per screen.
- We want exactly ONE sync service monitoring connectivity.

### The Singleton Pattern in Dart

```dart
class ApiClient {
  // Step 1: Create a private static instance
  static final ApiClient _instance = ApiClient._internal();

  // Step 2: Public factory constructor that always returns the SAME instance
  factory ApiClient() => _instance;

  // Step 3: Private named constructor (no one outside can call this)
  ApiClient._internal() {
    // Initialize Dio, interceptors, etc.
  }
}
```

**How to read this:**
- `static final ApiClient _instance` — There is ONE instance, created once, stored statically.
- `factory ApiClient()` — When someone writes `ApiClient()`, they DON'T get a new object.
  They get the SAME `_instance` every time.
- `ApiClient._internal()` — The underscore `_` makes this constructor private. Only code
  inside this file can call it.

**Interview Tip:** "We use the Singleton pattern for infrastructure services like `ApiClient`,
`DatabaseService`, and `SyncService` because these represent shared resources. Having multiple
HTTP clients or database connections would waste memory and cause race conditions."

---

> **END OF PART 1 — CHECKPOINT**
> You now understand: Flutter basics, Dart syntax, project structure, the entry point,
> theming, and the Singleton pattern.
>
> **PART 2 covers:** State Management deep-dive with Provider, the complete AuthProvider,
> and how the UI connects to Providers.

---

# PART 2: STATE MANAGEMENT — THE BRAIN OF YOUR APP

---

## Chapter 7: What is State Management and Why Do We Need It?

### 7.1 The Problem Without State Management
Imagine you have a chat screen showing 50 messages. A new message arrives via WebSocket.
Without state management:
- How does the message list widget know to add the new message?
- How does the badge on the navigation bar update its count?
- How does the conversation list on another screen update its "last message" preview?

You'd need to pass callbacks and data through dozens of widget constructors — this is called
**"prop drilling"** and it becomes unmaintainable very quickly.

### 7.2 The Solution: Provider
Provider solves this by creating a "shared data store" that ANY widget can access, regardless
of where it sits in the widget tree.

**The three key Provider operations:**

```dart
// 1. READ — Get the provider ONCE (no rebuild on change)
final auth = context.read<AuthProvider>();
auth.login(email, password);

// 2. WATCH — Get the provider and REBUILD when it changes
final auth = context.watch<AuthProvider>();
if (auth.isLoading) return CircularProgressIndicator();

// 3. CONSUMER — Same as watch, but more targeted (only rebuilds THIS widget)
Consumer<AuthProvider>(
  builder: (context, auth, child) {
    return Text(auth.user?.name ?? 'Guest');
  },
)
```

**When to use which:**

| Method | Rebuilds on change? | Use in | Example |
|--------|---------------------|--------|---------|
| `context.read<T>()` | ❌ No | Event handlers (onTap, onPressed) | `context.read<AuthProvider>().logout()` |
| `context.watch<T>()` | ✅ Yes | `build()` method | `final isLoading = context.watch<AuthProvider>().isLoading` |
| `Consumer<T>` | ✅ Yes (scoped) | When you want to rebuild only a SMALL part of the UI | Badge count on notification icon |

**Interview Tip:** "We chose Provider over BLoC because Provider offers a simpler mental
model with less boilerplate. For our app's complexity level, Provider with ChangeNotifier
gives us reactive state management without the ceremony of defining Events, States, and
Cubits. The key is that `context.watch()` creates a subscription — whenever the Provider
calls `notifyListeners()`, only the widgets watching it rebuild."

---

## Chapter 8: AuthProvider — Your App's Gatekeeper (Complete Walkthrough)

This is the most critical provider. It controls who can access the app.

### 8.1 The Private State Fields

```dart
class AuthProvider extends ChangeNotifier {
  final AuthService _authService = AuthService();
  final FlutterSecureStorage _storage = const FlutterSecureStorage();

  User? _user;
  bool _isAuthenticated = false;
  bool _isLoading = false;
  bool _isInitialized = false;
  String? _error;
```

**Understanding the naming convention:**
- Fields starting with `_` (underscore) are **private** in Dart. No code outside this file
  can access `_user` directly.
- This is **encapsulation** — we control HOW external code interacts with our state.

**What is `FlutterSecureStorage`?**
- It stores sensitive data (tokens, user info) in the platform's secure keychain.
- On Android: uses EncryptedSharedPreferences.
- On iOS: uses the Keychain.
- Unlike `SharedPreferences`, the data is ENCRYPTED at rest.

### 8.2 Public Getters — The Read-Only API

```dart
  User? get user => _user;
  bool get isAuthenticated => _isAuthenticated;
  bool get isLoading => _isLoading;
  bool get isInitialized => _isInitialized;
  String? get error => _error;
```

**What is a getter?**
- A getter is a special method that looks like a property when you access it.
- `get user => _user` means: when someone writes `authProvider.user`, they get the value
  of the private `_user` field.
- This is **read-only access** — the UI can READ the user, but can NOT set it directly.

**Interview Tip:** "We expose state through getters, not public fields. This enforces
unidirectional data flow — the UI can only READ state from the Provider. To CHANGE state,
it must call a method like `login()`, which is the only place state mutations happen.
This makes debugging trivial because state changes always go through known methods."

### 8.3 Initialization — Loading Cached Auth on App Start

```dart
  AuthProvider() {
    _initializeAuth();
  }

  Future<void> _initializeAuth() async {
    try {
      final userData = await _storage.read(key: 'user_data');
      final token = await _storage.read(key: 'access_token');

      if (userData != null && token != null) {
        _user = User.fromJson(jsonDecode(userData));
        _isAuthenticated = true;
      }
    } catch (e) {
      debugPrint('Auth initialization error: $e');
    } finally {
      _isInitialized = true;
      notifyListeners();
    }
  }
```

**The flow:**
1. When `AuthProvider()` is created (in `MultiProvider`), the constructor immediately
   calls `_initializeAuth()`.
2. It checks secure storage for previously saved user data and tokens.
3. If found → user is auto-logged-in (no login screen shown).
4. If not found → `_isAuthenticated` stays `false` (login screen shown).
5. `_isInitialized = true` signals to the splash screen: "I'm done checking, you can
   navigate now."

### 8.4 The Login Flow

```dart
  Future<bool> login(String identifier, String password) async {
    _isLoading = true;
    _error = null;
    notifyListeners(); // UI shows loading spinner

    try {
      final response = await _authService.login(identifier, password);

      // Store tokens securely
      await _storage.write(key: 'access_token', value: response['access_token']);
      await _storage.write(key: 'refresh_token', value: response['refresh_token']);

      // Load the full user profile
      await _loadUserProfile();

      _isAuthenticated = true;
      _isLoading = false;
      notifyListeners(); // UI navigates to home
      return true;
    } catch (e) {
      _error = e.toString();
      _isLoading = false;
      notifyListeners(); // UI shows error message
      return false;
    }
  }
```

**The state lifecycle:**
1. `_isLoading = true` → `notifyListeners()` → UI shows a spinner.
2. API call succeeds → tokens stored → profile loaded.
3. `_isAuthenticated = true` → `notifyListeners()` → GoRouter redirects to `/home`.
4. If API fails → `_error = e.toString()` → `notifyListeners()` → UI shows error snackbar.

**Interview Tip:** "Our login flow demonstrates the `notifyListeners()` lifecycle pattern.
We set loading state, notify to show a spinner, perform the async operation, update the
result state, and notify again. This pattern repeats across every provider method in our app."

### 8.5 The Logout Flow — Cleaning Up Everything

```dart
  Future<void> logout() async {
    try {
      await _authService.logout();
    } catch (_) {}

    // Clear secure storage
    await _storage.deleteAll();

    // Clear local database
    if (DatabaseService.isInitialized) {
      await DatabaseService.instance.clearAllData();
    }

    // Reset state
    _user = null;
    _isAuthenticated = false;
    _error = null;
    notifyListeners();
  }
```

**Why do we clear the database on logout?**
- The local Isar database contains cached messages, posts, and notifications.
- If User A logs out and User B logs in, User B should NOT see User A's data.
- `clearAllData()` wipes all Isar collections.

---

## Chapter 9: ChatProvider — Real-Time State Coordination

`ChatProvider` is the most complex provider because it coordinates THREE data sources:
1. `ChatService` — REST API for loading history
2. `WebSocketService` — Real-time message streaming
3. `ChatRepository` — Local Isar cache

### 9.1 How Messages Arrive

```dart
class ChatProvider extends ChangeNotifier {
  final ChatService _chatService = ChatService();
  final WebSocketService _webSocketService = WebSocketService();
  final ChatRepository _chatRepository = ChatRepository();

  List<Map<String, dynamic>> _messages = [];
  Map<int, bool> _typingUsers = {};
  Map<int, bool> _onlineUsers = {};
```

### 9.2 Listening to WebSocket Events

```dart
  void _setupWebSocketListeners() {
    // New message arrives in real-time
    _webSocketService.onMessageReceived = (message) {
      _messages.insert(0, message);  // Add to top of list
      notifyListeners();             // UI instantly shows it
    };

    // Someone is typing
    _webSocketService.onTypingIndicator = (userId, isTyping) {
      _typingUsers[userId] = isTyping;
      notifyListeners(); // Show "User is typing..." indicator
    };

    // Read receipt received
    _webSocketService.onReadReceipt = (messageIds) {
      for (final msg in _messages) {
        if (messageIds.contains(msg['id'])) {
          msg['is_read'] = true;  // Mark as read
        }
      }
      notifyListeners(); // Show double-check marks
    };
  }
```

**Interview Tip:** "The ChatProvider acts as a coordinator between three data sources.
REST API provides historical data, WebSocket provides real-time updates, and the Isar
repository provides offline cache. The Provider layer unifies all three into a single,
consistent state that the UI observes."

### 9.3 Sending a Message (Optimistic Update Pattern)

```dart
  Future<void> sendMessage(int conversationId, String content) async {
    // Step 1: Create a temporary "pending" message
    final tempMessage = {
      'id': -DateTime.now().millisecondsSinceEpoch, // Temporary negative ID
      'content': content,
      'sender_id': currentUserId,
      'created_at': DateTime.now().toIso8601String(),
      'is_pending': true,  // Shows a clock icon instead of checkmark
    };

    // Step 2: Add it to the UI IMMEDIATELY (optimistic update)
    _messages.insert(0, tempMessage);
    notifyListeners(); // User sees their message instantly

    // Step 3: Send to server in background
    try {
      _webSocketService.sendMessage(conversationId, content);
      // When server confirms, WebSocket callback replaces temp with real message
    } catch (e) {
      // Mark as failed
      tempMessage['is_failed'] = true;
      notifyListeners(); // Show retry button
    }
  }
```

**What is an Optimistic Update?**
- Instead of waiting for the server to confirm (which could take 500ms+), we IMMEDIATELY
  show the result in the UI as if it succeeded.
- If the server confirms → great, nothing changes visually.
- If the server fails → we revert the change and show an error.

**Interview Tip:** "We use optimistic updates throughout the app — for messages, likes,
follows, and bookmarks. This technique dramatically improves perceived performance. The
user sees instant feedback, and we handle failures gracefully by reverting the optimistic
state."

---

## Chapter 10: The Optimistic Update Pattern (Used EVERYWHERE)

This pattern is so important, let's see it in `InspireProvider` for liking a post:

```dart
  Future<void> likePost(int postId) async {
    final index = _posts.indexWhere((p) => p['id'] == postId);
    if (index == -1) return;

    // Save current state (for rollback)
    final currentLiked = _posts[index]['is_liked'] == true;
    final currentCount = _posts[index]['likes_count'] ?? 0;

    // OPTIMISTIC UPDATE — change UI immediately
    _posts[index]['is_liked'] = !currentLiked;
    _posts[index]['likes_count'] = currentLiked
        ? currentCount - 1
        : currentCount + 1;
    notifyListeners(); // Heart icon toggles INSTANTLY

    try {
      // Sync with server
      final response = await _postService.toggleLike(postId);
      // Update with server's authoritative values
      _posts[index]['is_liked'] = response['is_liked'];
      _posts[index]['likes_count'] = response['likes_count'];
      notifyListeners();
    } catch (e) {
      // ROLLBACK — revert to original state
      _posts[index]['is_liked'] = currentLiked;
      _posts[index]['likes_count'] = currentCount;
      notifyListeners(); // Heart icon reverts back
    }
  }
```

**The three phases:**
1. **Capture** current state (for potential rollback)
2. **Optimistically update** and notify UI
3. **Try server call** → on success: sync with server values, on failure: rollback

### 10.1 Optimistic Update for Notifications (Mark as Read)

```dart
  Future<void> markAsRead(int id) async {
    // Optimistic: decrease badge immediately
    _unreadCount = (_unreadCount - 1).clamp(0, 9999);
    notifyListeners();

    try {
      await _notificationService.markAsRead(id);
      // Create updated copy with isRead = true
      final old = _notifications[index];
      _notifications[index] = NotificationItem(
        id: old.id, type: old.type, title: old.title,
        message: old.message, isRead: true, // Changed!
        timeAgo: old.timeAgo, actor: old.actor,
      );
      notifyListeners();
    } catch (e) {
      // Silent failure for read status — not critical
    }
  }
```

**Why create a NEW `NotificationItem` instead of modifying `isRead`?**
- Because `NotificationItem` has `final` fields — they can't be changed after creation.
- This is **immutable data modeling** — a best practice that prevents accidental mutations.
- To "change" an immutable object, you create a NEW one with the modified values.

**Interview Tip:** "We use immutable data models for our notification items. When we need
to update a field, we create a new instance with the changed value. This prevents subtle
bugs where state might be mutated from unexpected places."

---

## Chapter 11: How UI Connects to Providers — Practical Examples

### 11.1 The Splash Screen — Waiting for Auth

```dart
class _SplashScreenState extends State<SplashScreen> {
  Future<void> _handleNavigation() async {
    final authProvider = Provider.of<AuthProvider>(context, listen: false);

    // Wait for BOTH: minimum animation time AND auth check
    await Future.wait([
      Future.delayed(const Duration(seconds: 1)),
      _waitForAuth(authProvider),
    ]);

    if (authProvider.isAuthenticated) {
      context.go('/home');   // Go to home
    } else {
      context.go('/');        // Go to login
    }
  }
}
```

**What is `Future.wait()`?**
- It runs multiple `Future`s in PARALLEL and waits for ALL of them to complete.
- Here: the splash animation (1 second) and the auth check run simultaneously.
- The screen waits for whichever takes longer.

**What is `listen: false`?**
- `Provider.of<T>(context, listen: false)` is the old syntax for `context.read<T>()`.
- `listen: false` means "give me the provider but DON'T rebuild this widget when it changes."

### 11.2 The Home Screen — Using `Consumer` for Scoped Rebuilds

```dart
// In the HomeView header:
Consumer<NotificationProvider>(
  builder: (context, notifProvider, _) {
    if (notifProvider.unreadCount == 0) {
      return const SizedBox.shrink(); // Nothing
    }
    return Positioned(
      top: 8, right: 8,
      child: Container(
        width: 8, height: 8,
        decoration: BoxDecoration(
          color: AppColors.primary,
          shape: BoxShape.circle,
        ),
      ),
    );
  },
),
```

**Why `Consumer` instead of `context.watch()`?**
- `context.watch()` rebuilds the ENTIRE widget's `build()` method.
- `Consumer` rebuilds ONLY the widget inside its `builder`.
- For a notification badge, we only need to rebuild that tiny dot, not the entire header.

**Interview Tip:** "We use `Consumer` for performance-critical rebuilds. For example, the
notification badge dot uses `Consumer<NotificationProvider>` so that when the unread count
changes, only the 8x8 pixel dot rebuilds — not the entire home screen header. This is
a micro-optimization that matters when you have multiple reactive elements on screen."

---

> **END OF PART 2 — CHECKPOINT**
> You now understand: Provider state management, ChangeNotifier, `context.read()` vs
> `context.watch()` vs `Consumer`, the AuthProvider lifecycle, optimistic updates,
> and immutable data patterns.
>
> **PART 3 covers:** Networking with Dio, JWT authentication, token refresh interceptors,
> and the complete ApiClient.

---

# PART 3: NETWORKING — TALKING TO THE BACKEND

---

## Chapter 12: HTTP Fundamentals (You Need to Know This)

### 12.1 What is an HTTP Request?
Every time your app needs data from the server, it sends an HTTP request. Think of it as
sending a letter:
- **URL** — The address (where to send it)
- **Method** — What you want to do (GET = read, POST = create, PUT = update, DELETE = remove)
- **Headers** — Metadata about the request (like your authentication token)
- **Body** — The actual data you're sending (for POST/PUT)

```
GET https://api.vextra.com/api/v1/posts/feed?page=1&size=20
Headers:
  Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
  Content-Type: application/json
```

### 12.2 What is REST API?
REST (Representational State Transfer) is a convention for designing web APIs:
- `GET /posts` → Get all posts
- `GET /posts/42` → Get post with ID 42
- `POST /posts` → Create a new post
- `PUT /posts/42` → Update post 42
- `DELETE /posts/42` → Delete post 42

Our backend follows this pattern. Every Service in our app knows which REST endpoints to call.

### 12.3 What is JSON?
JSON (JavaScript Object Notation) is the data format APIs use. In Dart, a JSON object
maps to `Map<String, dynamic>`:

```dart
// This JSON from the server:
// { "id": 1, "content": "Hello", "likes_count": 42 }

// Becomes this Dart Map:
Map<String, dynamic> post = {
  'id': 1,
  'content': 'Hello',
  'likes_count': 42,
};

// Access values:
int id = post['id'];        // 1
String text = post['content']; // "Hello"
```

---

## Chapter 13: Dio — Our HTTP Powerhouse

### 13.1 Why Dio Instead of `http` Package?
Flutter has a basic `http` package, but we use `dio` because it provides:

| Feature | `http` package | `dio` |
|---------|---------------|-------|
| Interceptors | ❌ | ✅ (we use these for auth) |
| Request cancellation | ❌ | ✅ |
| File upload progress | ❌ | ✅ |
| Timeout configuration | Basic | Advanced |
| Request/Response transformation | ❌ | ✅ |
| Retry logic | Manual | Built-in |

**Interview Tip:** "We chose Dio over the basic http package because we needed interceptors
for automatic token injection and refresh, progress callbacks for media uploads, and
structured error handling. Dio's interceptor pattern is critical for our auth flow."

### 13.2 Basic Dio Usage

```dart
final dio = Dio();

// GET request
final response = await dio.get('https://api.example.com/posts');
print(response.data); // The JSON body

// POST request with data
final response = await dio.post(
  'https://api.example.com/posts',
  data: {'content': 'Hello world', 'platforms': ['inspire']},
);
```

---

## Chapter 14: The ApiClient — Our App's Network Brain

This is one of the most important files in the entire project. Let's walk through every line.

### 14.1 The Singleton Setup

```dart
class ApiClient {
  static final ApiClient _instance = ApiClient._internal();
  factory ApiClient() => _instance;

  late final Dio _dio;
  final FlutterSecureStorage _storage = const FlutterSecureStorage();
  bool _isRefreshing = false;
  List<Function> _refreshQueue = [];
```

**New concepts:**

**`late final Dio _dio`**
- `late` means "I'll initialize this later, but I PROMISE it will be set before anyone uses it."
- `final` means "once set, it can never be changed."
- We can't create Dio in the field declaration because we need to configure it in the constructor.

**`bool _isRefreshing = false`**
- This flag prevents multiple simultaneous token refresh attempts. More on this below.

**`List<Function> _refreshQueue = []`**
- When the token is being refreshed, all other failing requests get added to this queue.
- Once refresh completes, every queued request is retried.

### 14.2 Constructor with Interceptors

```dart
  ApiClient._internal() {
    _dio = Dio(BaseOptions(
      baseUrl: Config.baseUrl,
      connectTimeout: const Duration(seconds: 30),
      receiveTimeout: const Duration(seconds: 30),
      headers: {'Content-Type': 'application/json'},
    ));
```

**What is `BaseOptions`?**
- Default configuration applied to EVERY request made through this Dio instance.
- `baseUrl` — Prepended to every relative path. So `_dio.get('/posts')` actually calls
  `https://vextra-backend-xxx.run.app/api/v1/posts`.
- `connectTimeout` — Maximum time to wait for a connection (30 seconds).
- `receiveTimeout` — Maximum time to wait for a response.

### 14.3 Understanding Interceptors

An interceptor is middleware that runs BEFORE every request and AFTER every response/error.

```
Your Code → [onRequest Interceptor] → Server → [onResponse Interceptor] → Your Code
                                        ↓ error
                                [onError Interceptor] → Your Code
```

```dart
    _dio.interceptors.add(InterceptorsWrapper(
      // RUNS BEFORE every request
      onRequest: (options, handler) async {
        final accessToken = await _storage.read(key: 'access_token');
        if (accessToken != null) {
          options.headers['Authorization'] = 'Bearer $accessToken';
        }
        return handler.next(options);
      },
```

**What does `onRequest` do?**
1. Before EVERY API call, it reads the access token from secure storage.
2. If a token exists, it adds it to the request headers as `Authorization: Bearer <token>`.
3. `handler.next(options)` passes the (now authenticated) request along to the server.

**Interview Tip:** "Our ApiClient uses Dio interceptors to automatically attach the JWT
access token to every outgoing request. This means individual Service classes don't need
to worry about authentication — the interceptor handles it transparently."

### 14.4 The Token Refresh Flow (Critical Interview Topic)

This is the MOST sophisticated piece of networking in our app:

```dart
      // RUNS WHEN any request fails
      onError: (DioException e, handler) async {
        // Only handle 401 Unauthorized errors
        if (e.response?.statusCode != 401) {
          return handler.next(e);
        }

        // If already refreshing, queue this request
        if (_isRefreshing) {
          _refreshQueue.add(() async {
            // Retry the original request with new token
            e.requestOptions.headers['Authorization'] =
                'Bearer ${await _storage.read(key: 'access_token')}';
            final response = await _dio.fetch(e.requestOptions);
            handler.resolve(response);
          });
          return;
        }

        _isRefreshing = true;

        try {
          // Get the refresh token
          final refreshToken = await _storage.read(key: 'refresh_token');
          if (refreshToken == null) throw Exception('No refresh token');

          // Call the refresh endpoint (WITHOUT interceptors to avoid infinite loop)
          final response = await Dio().post(
            '${Config.baseUrl}/auth/refresh',
            data: {'refresh_token': refreshToken},
          );

          // Store new tokens
          final newAccessToken = response.data['access_token'];
          await _storage.write(key: 'access_token', value: newAccessToken);
          if (response.data['refresh_token'] != null) {
            await _storage.write(
              key: 'refresh_token',
              value: response.data['refresh_token'],
            );
          }

          // Retry the ORIGINAL failed request with the new token
          e.requestOptions.headers['Authorization'] = 'Bearer $newAccessToken';
          final retryResponse = await _dio.fetch(e.requestOptions);
          handler.resolve(retryResponse);

          // Process ALL queued requests
          for (final callback in _refreshQueue) {
            callback();
          }
          _refreshQueue.clear();
        } catch (refreshError) {
          // Refresh failed — user must re-login
          handler.next(e);
          _refreshQueue.clear();
        } finally {
          _isRefreshing = false;
        }
      },
    ));
  }
```

**Let's trace through this step by step:**

**Scenario:** User is browsing the feed. Their access token expires. They scroll down,
triggering 3 API calls simultaneously. All 3 get `401 Unauthorized`.

1. **Request #1 fails with 401:**
   - `_isRefreshing` is `false`, so we enter the refresh logic.
   - `_isRefreshing = true` — sets the flag.
   - Sends refresh token to `/auth/refresh`.

2. **Request #2 fails with 401 (while #1's refresh is in progress):**
   - `_isRefreshing` is `true`, so it's QUEUED in `_refreshQueue` instead of
     triggering another refresh.

3. **Request #3 fails with 401 (while #1's refresh is still in progress):**
   - Also QUEUED.

4. **Refresh succeeds:**
   - New tokens stored.
   - Request #1 is retried with the new token → succeeds.
   - All queued requests (#2, #3) are retried → succeed.
   - `_isRefreshing = false`.

**Why use a bare `Dio()` for the refresh call?**
```dart
final response = await Dio().post(  // NEW Dio instance, not _dio
  '${Config.baseUrl}/auth/refresh',
  ...
);
```
- If we used `_dio`, the refresh request would go through our interceptors.
- If the refresh call also returned 401 (expired refresh token), the `onError` interceptor
  would try to refresh AGAIN, causing an infinite loop.
- Using a bare `Dio()` bypasses all interceptors.

**Interview Tip:** "Our token refresh implementation handles the thundering herd problem.
When multiple requests fail simultaneously with 401, only ONE refresh call is made. Other
requests are queued and retried after the refresh succeeds. We also use a separate Dio
instance for the refresh call to prevent infinite interceptor loops."

---

## Chapter 15: Service Layer — REST API Wrappers

Services are thin wrappers around `ApiClient` that know which endpoints to call.

### 15.1 AuthService

```dart
class AuthService {
  final Dio _dio = ApiClient().dio;

  Future<Map<String, dynamic>> login(String identifier, String password) async {
    final response = await _dio.post('/auth/login', data: {
      'identifier': identifier,
      'password': password,
    });
    return response.data;
  }

  Future<Map<String, dynamic>> signup({
    required String email,
    required String username,
    required String fullName,
    required String password,
  }) async {
    final response = await _dio.post('/auth/signup', data: {
      'email': email,
      'username': username,
      'full_name': fullName,
      'password': password,
    });
    return response.data;
  }
}
```

**Why are Services separate from Providers?**
- **Services** know HOW to talk to the API (which URL, what data format).
- **Providers** know WHAT to do with the data (store it, transform it, notify UI).
- If the API changes (e.g., field names change), only the Service updates.
- If the UI needs change (e.g., show loading differently), only the Provider updates.

### 15.2 ChatService

```dart
class ChatService {
  final Dio _dio = ApiClient().dio;

  Future<Map<String, dynamic>> getConversations({int skip = 0, int limit = 20}) async {
    final response = await _dio.get('/chat/conversations', queryParameters: {
      'skip': skip,
      'limit': limit,
    });
    return response.data;
  }

  Future<Map<String, dynamic>> uploadMedia(String filePath) async {
    final formData = FormData.fromMap({
      'file': await MultipartFile.fromFile(filePath),
    });
    final response = await _dio.post('/chat/upload', data: formData);
    return response.data;
  }
}
```

**What is `FormData` and `MultipartFile`?**
- Regular API calls send JSON (`Content-Type: application/json`).
- File uploads use multipart form encoding (`Content-Type: multipart/form-data`).
- `FormData` is Dio's way of building multipart requests.
- `MultipartFile.fromFile(filePath)` reads a file from the device and prepares it for upload.

### 15.3 PostService (Content Publishing)

```dart
class PostService {
  final Dio _dio = ApiClient().dio;

  Future<Map<String, dynamic>> publishPost({
    required String content,
    List<String> mediaUrls = const [],
    List<String> platforms = const [],
  }) async {
    final response = await _dio.post('/posts/', data: {
      'content': content,
      'media_urls': mediaUrls,
      'platforms': platforms,
    });
    return response.data;
  }

  Future<Map<String, dynamic>> toggleLike(int postId) async {
    final response = await _dio.post('/posts/$postId/like');
    return response.data;
  }
}
```

**Interview Tip:** "Our Service layer follows the Single Responsibility Principle. Each
Service corresponds to one API domain — `AuthService` for authentication, `ChatService`
for messaging, `PostService` for content. They only translate Dart method calls into HTTP
requests and return raw data. No business logic, no state management, no UI concerns."

---

## Chapter 16: OAuth Service — Social Media Integration

```dart
class OAuthService {
  final Dio _dio = ApiClient().dio;

  /// Get the OAuth authorization URL for a platform
  Future<String> getAuthUrl(String platform) async {
    final response = await _dio.get('/oauth/$platform/auth-url');
    return response.data['auth_url'];
  }

  /// Complete the OAuth flow with the callback data
  Future<Map<String, dynamic>> handleCallback(
    String platform,
    String code,
    String? state,
  ) async {
    final response = await _dio.post('/oauth/$platform/callback', data: {
      'code': code,
      'state': state,
    });
    return response.data;
  }

  /// Publish content to a connected platform
  Future<Map<String, dynamic>> publishToSocial(
    String platform, {
    required String content,
    List<String>? mediaUrls,
  }) async {
    final response = await _dio.post('/oauth/$platform/publish', data: {
      'content': content,
      'media_urls': mediaUrls,
    });
    return response.data;
  }
}
```

**What is OAuth?**
- OAuth is a standard protocol that lets users grant your app access to their accounts
  on other platforms (Twitter, LinkedIn) WITHOUT sharing their passwords.
- Flow: Your app → opens browser → user logs into Twitter → Twitter gives your app a
  temporary "code" → your backend exchanges that code for an access token.

---

> **END OF PART 3 — CHECKPOINT**
> You now understand: HTTP fundamentals, REST APIs, Dio configuration, interceptors,
> JWT token refresh with request queuing, the Service layer pattern, file uploads,
> and OAuth integration.
>
> **PART 4 covers:** Offline-First Architecture with Isar Database, schemas, the
> Repository pattern, and the SyncService.

---

# PART 4: OFFLINE-FIRST ARCHITECTURE — WORKS WITHOUT INTERNET

---

## Chapter 17: What Does "Offline-First" Mean?

### 17.1 The Problem
Most apps break when the user loses internet:
- Feed shows a blank screen or spinner forever.
- Chat messages can't be read.
- Nothing loads.

### 17.2 Our Solution
Vextra is designed to work **offline-first**. This means:
1. Every piece of data the user has seen is cached locally on the device.
2. When the app opens, it shows cached data INSTANTLY, then refreshes in the background.
3. When the user performs an action offline (like, send message), it's queued and synced
   when the connection returns.

**Interview Tip:** "Our app follows an offline-first architecture. We use Isar as a local
NoSQL database to cache all data the user interacts with. The Repository layer implements
a cache-first strategy — local data is returned immediately, and fresh server data is fetched
in the background. For write operations performed offline, we use a sync queue that processes
when connectivity is restored."

---

## Chapter 18: Isar Database — The Local Storage Engine

### 18.1 What is Isar?
Isar is a super-fast, fully type-safe NoSQL database designed specifically for Flutter.

**Why Isar over alternatives?**

| Database | Type | Speed | Flutter-native? | Type-safe? |
|----------|------|-------|-----------------|------------|
| **Isar** | NoSQL | ⚡ Very fast | ✅ Yes | ✅ Yes |
| Hive | NoSQL | Fast | ✅ Yes | Partial |
| SQLite (sqflite) | SQL | Medium | ❌ No (wrapper) | ❌ No |
| SharedPreferences | Key-Value | Fast | ✅ Yes | ❌ No |

**Interview Tip:** "We chose Isar because it provides compile-time type safety with Dart
objects, needs no SQL queries, and is extremely fast for reads — which is critical for our
cache-first pattern where we need instant local lookups."

### 18.2 How Isar Works — The Basics

```dart
// 1. Define a schema (like a database table)
@collection               // This annotation marks it as an Isar collection
class PostEntity {
  Id id = Isar.autoIncrement;  // Auto-incrementing primary key

  @Index(unique: true)         // Create a unique index on this field
  late int remoteId;           // The ID from our backend API

  String? content;             // Nullable - post might not have text
  late int likesCount;         // "late" = will be set before use
}
```

**What is `@collection`?**
- An **annotation** (starts with `@`) is metadata that tells a code generator what to do.
- `@collection` tells Isar: "Generate database code for this class."
- After running `dart run build_runner build`, Isar generates `isar_schemas.g.dart` — a
  ~460KB file with all the database logic.

**What is `Id`?**
- Every Isar collection needs exactly ONE field of type `Id`.
- `Isar.autoIncrement` means Isar will automatically assign increasing IDs (1, 2, 3...).

**What is `@Index`?**
- An index makes lookups by that field FAST (like an index in a book).
- `@Index(unique: true)` also enforces uniqueness — no two posts can have the same `remoteId`.

---

## Chapter 19: Our Isar Schemas — What We Cache Locally

We have 7 Isar collections. Let's understand each one:

### 19.1 ConversationEntity — Cached Chat Conversations

```dart
@collection
class ConversationEntity {
  Id id = Isar.autoIncrement;

  @Index(unique: true)
  late int remoteId;           // Backend conversation ID

  String? lastMessageContent;  // "Hey, how are you?"
  String? lastMessageType;     // "text", "image", "video"
  DateTime? lastMessageAt;     // When the last message was sent
  late int unreadCount;        // Number of unread messages
  late DateTime createdAt;
  late DateTime updatedAt;
  late DateTime cachedAt;      // When we saved this locally

  // IsarLinks = relationship to another collection
  final participants = IsarLinks<ConversationParticipantEntity>();
}
```

**What is `IsarLinks`?**
- It represents a **one-to-many relationship** (like a SQL foreign key).
- A conversation has MANY participants.
- `IsarLinks` lazily loads the related objects only when you access them.

### 19.2 MessageEntity — Cached Chat Messages

```dart
@collection
class MessageEntity {
  Id id = Isar.autoIncrement;

  @Index()
  late int remoteId;                // -1 if message hasn't synced yet

  @Index()
  late int conversationRemoteId;    // Which conversation this belongs to

  int? senderId;
  String? senderUsername;
  String? content;
  late String messageType;          // "text", "image", "video", "post_share"
  String? mediaUrl;

  late DateTime createdAt;
  late bool isRead;
  DateTime? readAt;

  @enumerated                       // Store enum as integer in DB
  late SyncStatus syncStatus;       // synced, pending, or failed

  late DateTime cachedAt;
}
```

**What is `@enumerated`?**
- Enums in Dart are like named constants: `SyncStatus.synced`, `SyncStatus.pending`.
- `@enumerated` tells Isar to store them as integers (0, 1, 2) in the database.

```dart
enum SyncStatus {
  synced,   // = 0: Successfully saved on server
  pending,  // = 1: Created offline, waiting to sync
  failed,   // = 2: Sync failed, needs retry
}
```

### 19.3 PostEntity — Cached Feed Posts

```dart
@collection
class PostEntity {
  Id id = Isar.autoIncrement;

  @Index(unique: true)
  late int remoteId;

  String? content;
  late int authorId;
  String? authorUsername;
  String? authorProfilePicture;

  String? mediaUrlsJson;    // Store arrays as JSON strings
  String? platformsJson;

  late int likesCount;
  late int commentsCount;
  late bool isLiked;
  late bool isSaved;

  late DateTime createdAt;
  late DateTime cachedAt;

  @Index()
  late int feedPosition;    // Maintain the order of posts in the feed

  @Index()
  late bool isOwnPost;      // Separate "my posts" from "feed posts"
}
```

**Why store arrays as JSON strings (`mediaUrlsJson`)?**
- Isar doesn't support `List<String>` fields directly in older versions.
- We serialize lists to JSON strings: `'["url1.jpg","url2.jpg"]'`
- When reading, we deserialize: `jsonDecode(mediaUrlsJson)` → `['url1.jpg','url2.jpg']`

### 19.4 SyncQueueEntity — The Offline Operations Queue

```dart
@collection
class SyncQueueEntity {
  Id id = Isar.autoIncrement;

  late String operationType;   // "send_message", "toggle_like", "mark_read"
  late String payloadJson;     // The data needed to perform the operation
  late int retryCount;         // How many times we've tried
  late int maxRetries;         // Maximum attempts before giving up
  late DateTime queuedAt;      // When it was queued
  DateTime? lastAttemptAt;     // Last retry timestamp
  String? lastError;           // Error from last failed attempt
}
```

### 19.5 CacheMetadataEntity — Cache Freshness Tracking

```dart
@collection
class CacheMetadataEntity {
  Id id = Isar.autoIncrement;

  @Index(unique: true)
  late String cacheKey;        // "feed", "conversations", "notifications"
  DateTime? lastSyncAt;        // When we last fetched from server
  late bool isSyncing;         // Is a sync currently in progress?
  int? serverTotalCount;       // Total items on server (for pagination)
}
```

---

## Chapter 20: DatabaseService — The Database Manager

`DatabaseService` is a Singleton that manages the Isar instance and provides methods
for all database operations.

### 20.1 Initialization

```dart
class DatabaseService {
  static DatabaseService? _instance;
  static Isar? _isar;

  // Cache limits to prevent the local DB from growing too large
  static const int maxMessagesPerConversation = 100;
  static const int maxNotifications = 50;
  static const int maxFeedPosts = 50;

  // How long before cached data is considered "stale"
  static const Duration messageCacheExpiry = Duration(hours: 1);
  static const Duration feedCacheExpiry = Duration(minutes: 30);

  DatabaseService._();  // Private constructor

  static Future<DatabaseService> initialize() async {
    if (_instance != null) return _instance!;  // Already initialized

    final dir = await getApplicationDocumentsDirectory();

    _isar = await Isar.open(
      [
        ConversationEntitySchema,
        ConversationParticipantEntitySchema,
        MessageEntitySchema,
        NotificationEntitySchema,
        PostEntitySchema,
        DraftPostEntitySchema,
        SyncQueueEntitySchema,
        CacheMetadataEntitySchema,
      ],
      directory: dir.path,
      name: 'acms_offline_db',
    );

    _instance = DatabaseService._();
    return _instance!;
  }
}
```

**What is `getApplicationDocumentsDirectory()`?**
- It returns the path where your app can store files on the device.
- On Android: `/data/data/com.vextra.app/files/`
- On iOS: `~/Documents/`
- This is a private directory — other apps can't access it.

**What is `Isar.open()`?**
- Opens (or creates) the database file.
- The list of schemas tells Isar which collections to set up.
- `name: 'acms_offline_db'` is the database filename.

### 20.2 CRUD Operations (Create, Read, Update, Delete)

```dart
  // READ — Get messages for a conversation
  Future<List<MessageEntity>> getMessages(int conversationRemoteId) async {
    return isar.messageEntitys          // Access the collection
        .filter()                        // Start building a query
        .conversationRemoteIdEqualTo(conversationRemoteId)  // WHERE clause
        .sortByCreatedAtDesc()           // ORDER BY created_at DESC
        .limit(100)                      // LIMIT 100
        .findAll();                      // Execute query
  }

  // WRITE — Save messages (uses a transaction)
  Future<void> saveMessages(List<MessageEntity> messages) async {
    await isar.writeTxn(() async {       // Start a write transaction
      await isar.messageEntitys.putAll(messages);  // Insert or update
    });
  }
```

**What is `writeTxn()`?**
- A **transaction** groups multiple database operations into one atomic unit.
- Either ALL operations succeed, or NONE do (no partial writes).
- Isar REQUIRES all writes to happen inside a transaction.
- `Txn` is short for "transaction."

**What is `.filter().fieldEqualTo(value)`?**
- This is Isar's query builder. After code generation, Isar creates type-safe filter
  methods for every field in your schema.
- `.conversationRemoteIdEqualTo(42)` is equivalent to SQL: `WHERE conversation_remote_id = 42`

### 20.3 Cache Staleness Check

```dart
  Future<bool> isCacheStale(String cacheKey, Duration expiry) async {
    final metadata = await getCacheMetadata(cacheKey);
    if (metadata?.lastSyncAt == null) {
      return true;  // Never synced = definitely stale
    }
    return DateTime.now().difference(metadata!.lastSyncAt!) > expiry;
  }
```

**What does "stale" mean?**
- Cache data becomes "stale" when it's too old to be trusted.
- Our feed cache expires after 30 minutes (`feedCacheExpiry`).
- If the cache is stale, the Repository will fetch fresh data from the server.
- If the cache is fresh, the Repository returns cached data without hitting the server.

### 20.4 Cleanup on Logout

```dart
  Future<void> clearAllData() async {
    await isar.writeTxn(() async {
      await isar.conversationEntitys.clear();
      await isar.messageEntitys.clear();
      await isar.notificationEntitys.clear();
      await isar.postEntitys.clear();
      await isar.draftPostEntitys.clear();
      await isar.syncQueueEntitys.clear();
      await isar.cacheMetadataEntitys.clear();
    });
  }
```

---

## Chapter 21: The Repository Pattern — Cache-First Data Access

Repositories sit BETWEEN Services (API) and Providers (state). They decide WHERE to get data.

### 21.1 PostRepository — Complete Walkthrough

```dart
class PostRepository {
  final PostService _remoteService = PostService();    // API
  final SyncService _syncService = SyncService.instance; // Connectivity

  Future<Map<String, dynamic>> getFeed({
    int page = 1,
    int size = 20,
    bool forceRefresh = false,
  }) async {
    // GUARD: If database isn't initialized, go straight to API
    if (!DatabaseService.isInitialized) {
      return await _remoteService.getFeed(page: page, size: size);
    }

    final db = DatabaseService.instance;

    // STEP 1: Check if cache is fresh enough (for first page only)
    if (page == 1 && !forceRefresh) {
      final isStale = await db.isCacheStale('feed', DatabaseService.feedCacheExpiry);

      if (!isStale) {
        // Cache is fresh! Return it immediately without hitting the server
        final cachedEntities = await db.getFeedPosts(limit: size);
        if (cachedEntities.isNotEmpty) {
          return {
            'items': _entitiesToPosts(cachedEntities).map((p) => p.toJson()).toList(),
            'total': cachedEntities.length,
          };
        }
      }
    }

    // STEP 2: Try to fetch from server
    if (_syncService.isOnline) {
      try {
        final response = await _remoteService.getFeed(page: page, size: size);

        // STEP 3: Cache the fresh data for next time
        if (page == 1) {
          final posts = _parsePosts(response);
          await _cacheFeedPosts(posts);
        }

        return response;
      } catch (e) {
        debugPrint('PostRepository: Error fetching: $e');
      }
    }

    // STEP 4: Fallback to whatever we have cached
    if (page == 1) {
      final cachedEntities = await db.getFeedPosts(limit: size);
      return {
        'items': _entitiesToPosts(cachedEntities).map((p) => p.toJson()).toList(),
        'total': cachedEntities.length,
      };
    }

    return {'items': [], 'total': 0};
  }
}
```

**The decision tree:**
```
Is database initialized?
├── No → Call API directly
└── Yes
    ├── Is cache fresh? (< 30 minutes old)
    │   └── Yes → Return cached data (INSTANT, no network)
    └── No / forced refresh
        ├── Are we online?
        │   ├── Yes → Fetch from API, cache it, return fresh data
        │   └── No → Return stale cache (better than nothing)
        └── API failed → Return stale cache as fallback
```

**Interview Tip:** "Our Repository implements a multi-tiered fallback strategy. First, it
checks if the local cache is fresh enough. If so, data is returned instantly with zero network
latency. If the cache is stale and we're online, it fetches fresh data, updates the cache,
and returns the new data. If the network fails, it falls back to stale cached data. The
user always sees something, never a blank screen."

### 21.2 The Entity-to-Model Conversion

Repositories convert between two data formats:
- **Entities** — Isar database objects (for storage)
- **Models/JSON** — API response format (for the UI/Provider)

```dart
  // Convert Isar entities to CachedPost objects
  List<CachedPost> _entitiesToPosts(List<PostEntity> entities) {
    return entities.map((e) => CachedPost(
      id: e.remoteId,
      content: e.content,
      authorId: e.authorId,
      mediaUrls: e.mediaUrlsJson != null
          ? (jsonDecode(e.mediaUrlsJson!) as List).cast<String>()
          : [],
      likesCount: e.likesCount,
      isLiked: e.isLiked,
      createdAt: e.createdAt,
    )).toList();
  }

  // Convert API posts to Isar entities for storage
  PostEntity _postToEntity(CachedPost post, {required int feedPosition}) {
    return PostEntity()
      ..remoteId = post.id
      ..content = post.content
      ..authorId = post.authorId
      ..mediaUrlsJson = jsonEncode(post.mediaUrls) // List → JSON string
      ..likesCount = post.likesCount
      ..isLiked = post.isLiked
      ..cachedAt = DateTime.now()
      ..feedPosition = feedPosition;
  }
```

**What is the `..` (cascade) operator?**
- Cascade lets you make multiple calls on the same object without repeating its name.
- `PostEntity()..remoteId = 1..content = 'Hello'` is equivalent to:
  ```dart
  final entity = PostEntity();
  entity.remoteId = 1;
  entity.content = 'Hello';
  ```
- The cascade RETURNS the original object, so you can chain assignments.

---

## Chapter 22: SyncService — The Connectivity Guardian

### 22.1 What Does SyncService Do?
1. Monitors internet connectivity using `connectivity_plus`.
2. When online → processes any queued offline operations.
3. When offline → queues write operations for later.

### 22.2 Complete Implementation

```dart
class SyncService {
  static final SyncService instance = SyncService._();
  SyncService._();

  StreamSubscription? _connectivitySubscription;
  bool _isOnline = true;

  bool get isOnline => _isOnline;

  void initialize() {
    // Listen for connectivity changes
    _connectivitySubscription = Connectivity().onConnectivityChanged.listen(
      (results) {
        final wasOffline = !_isOnline;
        _isOnline = results.any((r) => r != ConnectivityResult.none);

        // If we just came back online, process the queue
        if (wasOffline && _isOnline) {
          _processQueue();
        }
      },
    );
  }
```

**What is a `Stream` and `StreamSubscription`?**
- A **Stream** is like a pipe that emits values over time (not just one value like a Future).
- `Connectivity().onConnectivityChanged` emits a value every time the network status changes.
- A **StreamSubscription** is the "subscription" to that stream. We store it so we can
  cancel it later (to prevent memory leaks).

```dart
  // Queue an operation for later execution
  Future<void> queueOperation({
    required String operationType,
    required Map<String, dynamic> payload,
  }) async {
    if (!DatabaseService.isInitialized) return;

    final entity = SyncQueueEntity()
      ..operationType = operationType
      ..payloadJson = jsonEncode(payload)
      ..retryCount = 0
      ..maxRetries = 3
      ..queuedAt = DateTime.now();

    await DatabaseService.instance.queueOperation(entity);
  }

  // Process all queued operations
  Future<void> _processQueue() async {
    if (!DatabaseService.isInitialized) return;

    final operations = await DatabaseService.instance.getPendingOperations();

    for (final op in operations) {
      try {
        await _executeOperation(op);
        // Success! Remove from queue
        await DatabaseService.instance.removeOperation(op.id);
      } catch (e) {
        // Failed — increment retry count
        if (op.retryCount >= op.maxRetries) {
          // Give up after max retries
          await DatabaseService.instance.removeOperation(op.id);
        } else {
          await DatabaseService.instance.updateOperationRetry(
            op.id,
            retryCount: op.retryCount + 1,
            error: e.toString(),
          );
        }
      }
    }
  }

  Future<void> _executeOperation(SyncQueueEntity op) async {
    final payload = jsonDecode(op.payloadJson);

    switch (op.operationType) {
      case 'send_message':
        await ChatService().sendMessage(
          payload['conversation_id'],
          payload['content'],
        );
        break;
      case 'toggle_like':
        await PostService().toggleLike(payload['post_id']);
        break;
      case 'mark_read':
        await ChatService().markRead(
          payload['conversation_id'],
          payload['message_ids'],
        );
        break;
    }
  }
}
```

**The complete offline flow:**
1. User likes a post while offline.
2. `InspireProvider.likePost()` → optimistic UI update (heart turns red immediately).
3. API call fails (no internet).
4. `SyncService.queueOperation(type: 'toggle_like', payload: {post_id: 42})`.
5. Operation saved to Isar `SyncQueueEntity`.
6. Later, WiFi reconnects.
7. `Connectivity().onConnectivityChanged` fires.
8. `_processQueue()` runs → sends the like to the server.
9. Queue item removed.

**Interview Tip:** "Our SyncService implements the Outbox Pattern — a well-known distributed
systems concept. Write operations that can't be executed immediately are persisted to a local
queue (the 'outbox'). When connectivity is restored, the outbox is drained by processing
each operation in order. We include retry logic with a maximum attempt count to handle
transient failures."

---

> **END OF PART 4 — CHECKPOINT**
> You now understand: Isar database, collections, schemas, annotations, the DatabaseService,
> the Repository cache-first pattern, the SyncService, connectivity monitoring,
> and the offline operation queue.
>
> **PART 5 covers:** Real-Time communication with WebSockets, the PresenceService,
> Push Notifications, and GoRouter navigation.

---

# PART 5: REAL-TIME, PUSH NOTIFICATIONS & NAVIGATION

---

## Chapter 23: WebSockets — Real-Time Communication

### 23.1 HTTP vs WebSocket — What's the Difference?

**HTTP** is like sending letters:
- Client sends a request → Server sends a response → Connection closes.
- To check for new messages, you'd have to keep sending requests ("polling").
- Wasteful and introduces latency.

**WebSocket** is like a phone call:
- Client opens a connection → Both sides can send data ANY time → Connection stays open.
- Server can PUSH new messages to the client instantly.
- No wasted requests, near-zero latency.

```
HTTP (Polling):
Client: "Any new messages?" → Server: "No"
Client: "Any new messages?" → Server: "No"
Client: "Any new messages?" → Server: "Yes, here's one!"
(Wasted 2 requests)

WebSocket:
Client: "Open connection"
Server: *sends message when it arrives*
(Instant, no wasted requests)
```

### 23.2 WebSocketService — Complete Walkthrough

```dart
class WebSocketService {
  WebSocketChannel? _channel;
  bool _isConnected = false;
  int _reconnectAttempts = 0;
  static const int maxReconnectAttempts = 10;
  Timer? _reconnectTimer;
  Timer? _pingTimer;
```

**What is `WebSocketChannel`?**
- From the `web_socket_channel` package.
- It represents an open WebSocket connection.
- Has a `.stream` (incoming messages) and a `.sink` (outgoing messages).

### 23.3 Connecting to the WebSocket Server

```dart
  Future<void> connect(int conversationId, String token) async {
    if (_isConnected) return;

    final wsUrl = Config.baseUrl
        .replaceFirst('https://', 'wss://')  // HTTPS → WSS (secure WebSocket)
        .replaceFirst('/api/v1', '');

    final uri = Uri.parse(
      '$wsUrl/ws/chat/$conversationId?token=$token'
    );

    try {
      _channel = WebSocketChannel.connect(uri);
      _isConnected = true;
      _reconnectAttempts = 0;

      // Start listening for incoming messages
      _channel!.stream.listen(
        _onMessage,          // Called for each incoming message
        onError: _onError,   // Called on WebSocket error
        onDone: _onDone,     // Called when connection closes
      );

      // Start sending periodic pings to keep connection alive
      _startPingTimer();
    } catch (e) {
      _attemptReconnect(conversationId, token);
    }
  }
```

**What is `wss://`?**
- `wss://` is to WebSockets what `https://` is to HTTP — the encrypted (TLS) version.
- `ws://` = unencrypted WebSocket.
- `wss://` = encrypted WebSocket (required for production).

**What is a Ping Timer?**
- WebSocket connections can be silently dropped by routers/proxies if there's no traffic.
- We send periodic "ping" messages to keep the connection alive.
- If the server doesn't respond, we know the connection is dead and attempt reconnection.

### 23.4 Handling Incoming Messages

```dart
  void _onMessage(dynamic data) {
    final message = jsonDecode(data);
    final type = message['type'];

    switch (type) {
      case 'new_message':
        onMessageReceived?.call(message['data']);
        break;
      case 'typing':
        onTypingIndicator?.call(
          message['data']['user_id'],
          message['data']['is_typing'],
        );
        break;
      case 'read_receipt':
        onReadReceipt?.call(
          List<int>.from(message['data']['message_ids']),
        );
        break;
      case 'message_deleted':
        onMessageDeleted?.call(message['data']['message_id']);
        break;
      case 'pong':
        // Server acknowledged our ping — connection is alive
        break;
    }
  }
```

**What are `onMessageReceived?.call(...)`?**
- These are **callback functions** — function references stored as properties.
- `?.call()` means "call this function IF it's not null."
- The ChatProvider sets these callbacks when it sets up listeners:
  ```dart
  _webSocketService.onMessageReceived = (message) {
    _messages.insert(0, message);
    notifyListeners();
  };
  ```

### 23.5 Sending Messages Through WebSocket

```dart
  void sendMessage(int conversationId, String content, {String? mediaUrl}) {
    if (!_isConnected || _channel == null) return;

    _channel!.sink.add(jsonEncode({
      'type': 'send_message',
      'data': {
        'conversation_id': conversationId,
        'content': content,
        'media_url': mediaUrl,
        'message_type': mediaUrl != null ? 'image' : 'text',
      },
    }));
  }

  void sendTypingIndicator(int conversationId, bool isTyping) {
    if (!_isConnected || _channel == null) return;

    _channel!.sink.add(jsonEncode({
      'type': 'typing',
      'data': {
        'conversation_id': conversationId,
        'is_typing': isTyping,
      },
    }));
  }
```

**What is `.sink.add()`?**
- `sink` is the "write end" of the WebSocket channel.
- `.add(data)` sends data to the server through the open connection.
- We encode our messages as JSON strings before sending.

### 23.6 Exponential Backoff Reconnection

```dart
  void _attemptReconnect(int conversationId, String token) {
    if (_reconnectAttempts >= maxReconnectAttempts) {
      debugPrint('WebSocket: Max reconnect attempts reached');
      return;
    }

    // Exponential backoff: 2s, 4s, 8s, 16s, 32s, 60s max
    final delay = Duration(
      seconds: min(pow(2, _reconnectAttempts).toInt(), 60),
    );

    _reconnectTimer = Timer(delay, () {
      _reconnectAttempts++;
      connect(conversationId, token);
    });
  }
```

**What is Exponential Backoff?**
- Instead of retrying every second (which would overwhelm the server), each retry
  waits LONGER than the last:
  - Attempt 1: wait 2 seconds
  - Attempt 2: wait 4 seconds
  - Attempt 3: wait 8 seconds
  - Attempt 4: wait 16 seconds
  - ...up to 60 seconds max

**Why is this important?**
- If the server crashes and 10,000 users all try to reconnect every second, the server
  will be overwhelmed and never recover.
- With exponential backoff, the reconnection attempts spread out, giving the server
  time to recover.

**Interview Tip:** "Our WebSocket service implements exponential backoff reconnection
to prevent the thundering herd problem. When a connection drops, retries are spaced
exponentially (2s, 4s, 8s...) up to a maximum of 60 seconds. This is the same strategy
used by AWS, Google Cloud, and similar services."

---

## Chapter 24: PresenceService — Who's Online?

### 24.1 A Separate WebSocket for Presence

We use TWO WebSocket connections:
1. `WebSocketService` — For chat messages (per-conversation)
2. `PresenceService` — For online/offline status (app-wide)

**Why separate them?**
- Chat WebSocket connects/disconnects as you enter/leave a conversation.
- Presence WebSocket stays connected for the ENTIRE app session.
- If they shared a connection, leaving a chat would make everyone appear offline.

### 24.2 How PresenceService Works

```dart
class PresenceService {
  WebSocketChannel? _channel;

  // STREAMS — allow multiple listeners
  final _presenceController = StreamController<Map<String, dynamic>>.broadcast();
  final _onlineListController = StreamController<List<OnlineUser>>.broadcast();
  final _connectionController = StreamController<bool>.broadcast();

  Stream<Map<String, dynamic>> get onPresenceChange => _presenceController.stream;
  Stream<List<OnlineUser>> get onOnlineListUpdate => _onlineListController.stream;
  Stream<bool> get onConnectionStateChange => _connectionController.stream;
```

**What is a `StreamController`?**
- A `StreamController` creates a `Stream` that YOU control.
- You can add events to it (`.add(data)`), and anyone listening will receive them.
- `.broadcast()` means MULTIPLE listeners can subscribe (normally only one can).

**What is an `OnlineUser`?**

```dart
class OnlineUser {
  final int id;
  final String? username;
  final String? fullName;
  final String? profilePicture;

  OnlineUser({required this.id, this.username, this.fullName, this.profilePicture});
}
```

### 24.3 PresenceProvider — Bridging Service to UI

```dart
class PresenceProvider extends ChangeNotifier {
  final PresenceService _presenceService = PresenceService();
  List<OnlineUser> _onlineFollowing = [];
  final Set<int> _onlineUserIds = {};

  // Quick lookup: is a specific user online?
  bool isUserOnline(int userId) {
    return _onlineUserIds.contains(userId);
  }

  void _handlePresenceChange(Map<String, dynamic> data) {
    final userId = data['user_id'] as int;
    final isOnline = data['is_online'] as bool;

    if (isOnline) {
      _onlineUserIds.add(userId);
      _onlineFollowing.insert(0, OnlineUser(id: userId, ...));
    } else {
      _onlineUserIds.remove(userId);
      _onlineFollowing.removeWhere((u) => u.id == userId);
    }
    notifyListeners(); // Green dot appears/disappears on user avatars
  }
}
```

**Why use a `Set<int>` for `_onlineUserIds`?**
- A `Set` provides O(1) constant-time lookups (like a HashSet in Java).
- `_onlineUserIds.contains(42)` is practically instant, even with thousands of users.
- A `List` would require O(n) linear search.

---

## Chapter 25: Push Notifications

### 25.1 What Are Push Notifications?
Push notifications are messages sent from a server to a user's device, even when the app
is not actively running. We use **Firebase Cloud Messaging (FCM)**.

### 25.2 The Three States of Notification Handling

| State | Description | How We Handle |
|-------|-------------|---------------|
| **Foreground** | App is open and visible | Show in-app banner, update badge |
| **Background** | App is running but not visible | System notification tray |
| **Terminated** | App is completely closed | System notification tray |

### 25.3 PushNotificationService Implementation

```dart
class PushNotificationService {
  final FirebaseMessaging _messaging = FirebaseMessaging.instance;

  Future<void> initialize() async {
    // Step 1: Request permission
    final settings = await _messaging.requestPermission(
      alert: true,    // Show alerts
      badge: true,    // Show badge on app icon
      sound: true,    // Play notification sound
    );

    if (settings.authorizationStatus == AuthorizationStatus.authorized) {
      // Step 2: Get the FCM token (unique to this device)
      final token = await _messaging.getToken();
      if (token != null) {
        await _registerToken(token);  // Send to our backend
      }

      // Step 3: Listen for token refresh
      _messaging.onTokenRefresh.listen(_registerToken);

      // Step 4: Handle foreground messages
      FirebaseMessaging.onMessage.listen((RemoteMessage message) {
        // Show a snackbar or update notification badge
        debugPrint('Foreground message: ${message.notification?.title}');
      });
    }
  }

  Future<void> _registerToken(String token) async {
    try {
      await ApiClient().dio.post('/notifications/register-device', data: {
        'fcm_token': token,
        'platform': Platform.isIOS ? 'ios' : 'android',
      });
    } catch (e) {
      debugPrint('Failed to register FCM token: $e');
    }
  }
}
```

**What is an FCM Token?**
- A unique identifier for this device + app combination.
- The backend stores it. When it wants to send a notification, it tells Firebase:
  "Send this message to token XYZ" → Firebase delivers it to your specific device.
- Tokens can change (phone update, app reinstall), which is why we listen to `onTokenRefresh`.

---

## Chapter 26: Navigation with GoRouter

### 26.1 Why GoRouter?
Flutter's built-in `Navigator` has limitations:
- No URL-based routing (bad for deep links).
- Nested navigation is complex.
- Managing auth redirects is manual.

GoRouter provides:
- **Declarative routing** — Routes are defined as data, not imperative `push()` calls.
- **Deep linking** — `vextra.app/post/42` opens the right screen.
- **Shell routes** — Persistent bottom navigation bar.
- **Redirect guards** — Automatically redirect unauthenticated users.

### 26.2 Route Definition

```dart
final _router = GoRouter(
  initialLocation: '/splash',
  redirect: (context, state) {
    final auth = context.read<AuthProvider>();
    final isLoggedIn = auth.isAuthenticated;
    final isOnAuthPage = state.matchedLocation == '/' ||
        state.matchedLocation == '/signup';

    // Not logged in and not on auth pages → redirect to login
    if (!isLoggedIn && !isOnAuthPage && state.matchedLocation != '/splash') {
      return '/';
    }
    // Logged in and on auth pages → redirect to home
    if (isLoggedIn && isOnAuthPage) {
      return '/home';
    }
    return null; // No redirect
  },
```

**What is `redirect`?**
- A function that runs BEFORE every navigation.
- If it returns a path (like `'/home'`), the user is redirected there.
- If it returns `null`, navigation proceeds normally.
- We use it as an auth guard: unauthenticated users can't access protected routes.

### 26.3 StatefulShellRoute — Persistent Bottom Navigation

```dart
  routes: [
    GoRoute(path: '/splash', builder: (_, __) => const SplashScreen()),
    GoRoute(path: '/', builder: (_, __) => const LoginScreen()),

    // This is the main app with bottom navigation
    StatefulShellRoute.indexedStack(
      builder: (context, state, navigationShell) {
        return MainScaffold(navigationShell: navigationShell);
      },
      branches: [
        // Tab 0: Home
        StatefulShellBranch(routes: [
          GoRoute(path: '/home', builder: (_, __) => const HomeView()),
        ]),
        // Tab 1: Inspire (Feed)
        StatefulShellBranch(routes: [
          GoRoute(path: '/inspire', builder: (_, __) => const InspireView()),
        ]),
        // Tab 2: Chats
        StatefulShellBranch(routes: [
          GoRoute(path: '/chats', builder: (_, __) => const ChatsListView()),
        ]),
        // Tab 3: Profile
        StatefulShellBranch(routes: [
          GoRoute(path: '/profile', builder: (_, __) => const ProfileView()),
        ]),
      ],
    ),

    // Full-screen routes (no bottom nav)
    GoRoute(path: '/chat/:id', builder: (_, state) {
      final chatId = int.parse(state.pathParameters['id']!);
      return ChatScreen(conversationId: chatId);
    }),
  ],
);
```

**What is `StatefulShellRoute.indexedStack`?**
- It wraps multiple "branches" (tabs) in a shared scaffold.
- `indexedStack` means all branches stay alive in memory — switching tabs is instant
  because widgets aren't destroyed and recreated.

**What is a `StatefulShellBranch`?**
- Each branch represents one tab in the bottom navigation.
- Each branch maintains its own navigation stack.
- Navigating within a tab (e.g., tapping a post in the feed) pushes on THAT tab's stack.

**What is `MainScaffold`?**

```dart
class MainScaffold extends StatelessWidget {
  final StatefulNavigationShell navigationShell;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: navigationShell,  // Current tab's content
      floatingActionButton: FloatingActionButton(
        onPressed: () => context.push('/voice-chat'),
        child: Icon(Icons.mic_rounded),
      ),
      floatingActionButtonLocation: FloatingActionButtonLocation.centerDocked,
      bottomNavigationBar: BottomAppBar(
        shape: CircularNotchedRectangle(), // Notch for FAB
        child: Row(
          children: [
            _buildNavItem(context, 'Home', Icons.home, 0),
            _buildNavItem(context, 'Inspire', Icons.explore, 1),
            SizedBox(width: 72),  // Space for FAB
            _buildNavItem(context, 'Chats', Icons.chat, 2),
            _buildNavItem(context, 'Profile', Icons.person, 3),
          ],
        ),
      ),
    );
  }

  void _onTap(BuildContext context, int index) {
    navigationShell.goBranch(
      index,
      initialLocation: index == navigationShell.currentIndex,
    );
  }
}
```

**What is `CircularNotchedRectangle()`?**
- A shape that creates a circular cutout in the bottom bar for the FAB.
- The `shape:` property of `BottomAppBar` takes this to create the notch effect.

**What is `goBranch()`?**
- Switches to a different tab (branch) in the shell route.
- `initialLocation: true` means "if we're already on this tab, reset to the initial route."

---

## Chapter 27: Animations — Making the App Feel Alive

### 27.1 Splash Screen Animation

```dart
class _SplashScreenState extends State<SplashScreen>
    with SingleTickerProviderStateMixin {
  late AnimationController _controller;
  late Animation<double> _fadeAnimation;
  late Animation<double> _scaleAnimation;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      vsync: this,          // "this" provides the ticker
      duration: const Duration(seconds: 1),
    );

    _fadeAnimation = Tween<double>(begin: 0.0, end: 1.0)
        .animate(CurvedAnimation(parent: _controller, curve: Curves.easeIn));

    _scaleAnimation = Tween<double>(begin: 0.8, end: 1.0)
        .animate(CurvedAnimation(parent: _controller, curve: Curves.easeOutBack));

    _controller.forward(); // Start the animation
  }
}
```

**What is `SingleTickerProviderStateMixin`?**
- Animations need a "ticker" — something that fires 60 times per second (once per frame).
- `SingleTickerProviderStateMixin` provides this ticker to ONE `AnimationController`.
- `vsync: this` syncs the animation to the screen refresh rate.

**What is a `Tween`?**
- `Tween` means "in-between." It defines the START and END values.
- `Tween<double>(begin: 0.0, end: 1.0)` goes from 0 (invisible) to 1 (fully visible).

**What is a `CurvedAnimation`?**
- Instead of going from 0 to 1 linearly, curves add personality:
  - `Curves.easeIn` — Starts slow, ends fast (for fade in)
  - `Curves.easeOutBack` — Overshoots slightly then settles (bouncy scale)

---

# PART 6: INTERVIEW Q&A CHEAT SHEET

---

## Q1: "Tell me about the architecture of your app."
> "Vextra follows a layered architecture inspired by Clean Architecture. We have four
> main layers: Core (config, database), Services (API/WebSocket communication),
> Repositories (cache-first data access), and Providers (state management). Each layer
> has a single responsibility. Services talk to APIs, Repositories add caching logic,
> and Providers hold UI state. This separation makes the code testable and maintainable."

## Q2: "Why did you choose Provider over BLoC/Riverpod?"
> "Provider was the right choice for our complexity level. It provides reactive state
> management with ChangeNotifier and requires minimal boilerplate. BLoC would add
> unnecessary ceremony with Events and States for our use case. Provider's Consumer
> widget gives us scoped rebuilds for performance, and context.read/watch provide a
> clean API for state access."

## Q3: "How do you handle authentication?"
> "We use JWT-based authentication with access and refresh tokens stored in
> FlutterSecureStorage. Our ApiClient has Dio interceptors that automatically attach
> tokens to requests. When a 401 occurs, the interceptor transparently refreshes the
> token and retries the request. Multiple simultaneous 401s are handled by queuing
> requests during refresh to prevent duplicate refresh calls."

## Q4: "How does your app work offline?"
> "We implement an offline-first architecture using Isar as our local database. The
> Repository layer checks cache freshness before making API calls. If cache is valid,
> data is returned instantly. Write operations performed offline are queued in a
> SyncQueueEntity with retry logic. When connectivity returns, our SyncService
> processes the queue automatically."

## Q5: "Explain your real-time messaging implementation."
> "We use WebSockets via the web_socket_channel package. When a user enters a chat,
> we open a WebSocket connection that receives messages, typing indicators, and read
> receipts in real-time. The service includes exponential backoff reconnection
> (2s, 4s, 8s...) to handle dropped connections, and periodic pings to keep the
> connection alive through NAT timeouts."

## Q6: "What is an optimistic update and where do you use it?"
> "An optimistic update immediately reflects a change in the UI before the server
> confirms it. For example, when a user likes a post, the heart icon turns red
> instantly. We save the previous state for rollback. If the server confirms, we
> update with authoritative values. If it fails, we revert to the saved state.
> We use this for likes, follows, bookmarks, and sending messages."

## Q7: "How do you handle navigation?"
> "We use GoRouter with StatefulShellRoute for our bottom navigation. This maintains
> each tab's state independently — scrolling position in the feed is preserved when
> switching tabs. We have an auth redirect guard that runs before every navigation to
> protect routes. Deep links and full-screen modals use push routes outside the shell."

## Q8: "What design patterns does your app use?"
> - **Singleton:** ApiClient, DatabaseService, SyncService (shared resources)
> - **Repository:** Cache-first data access abstraction
> - **Observer/Listener:** ChangeNotifier + Consumer (reactive UI)
> - **Dependency Injection:** MultiProvider at root (all providers available everywhere)
> - **Outbox Pattern:** SyncQueue for offline operations
> - **Optimistic Update:** Instant UI feedback with rollback
> - **Interceptor/Middleware:** Dio interceptors for auth

## Q9: "How do you ensure data consistency between local cache and server?"
> "Each cached entity has a `cachedAt` timestamp. CacheMetadataEntity tracks the last
> sync time per data domain. We use configurable expiry durations (30 min for feed,
> 1 hour for messages). When cache expires, the Repository fetches fresh data and
> updates the local store. On critical operations like logout, we clear all cached data."

## Q10: "What happens when the token refresh fails?"
> "If the refresh token is also expired or invalid, the refresh call returns an error.
> At that point, we clear the queue of pending requests, and the original error
> propagates to the Provider. The Provider can then trigger a logout flow, clearing
> all stored tokens and cached data, redirecting the user to the login screen."

---

# APPENDIX: COMPLETE DEPENDENCY LIST

| Package | Version | Purpose |
|---------|---------|---------|
| `provider` | ^6.1.2 | State management |
| `dio` | ^5.7.0 | HTTP client with interceptors |
| `go_router` | ^14.8.1 | Declarative navigation |
| `isar` | ^3.1.0+1 | Local NoSQL database |
| `isar_flutter_libs` | ^3.1.0+1 | Isar native libraries |
| `web_socket_channel` | ^3.0.2 | WebSocket connections |
| `flutter_secure_storage` | ^9.2.4 | Encrypted key-value storage |
| `firebase_core` | ^3.12.1 | Firebase initialization |
| `firebase_messaging` | ^15.2.4 | Push notifications (FCM) |
| `connectivity_plus` | ^6.1.3 | Network status monitoring |
| `google_fonts` | ^6.2.1 | Typography |
| `image_picker` | ^1.1.2 | Camera/gallery access |
| `permission_handler` | ^11.4.0 | Runtime permissions |
| `url_launcher` | ^6.3.1 | Open URLs in browser |
| `path_provider` | ^2.1.5 | File system paths |
| `share_plus` | ^10.1.4 | Share content natively |
| `cached_network_image` | ^3.4.1 | Image caching |
| `shimmer` | ^3.0.0 | Loading skeleton animations |
| `lottie` | ^3.3.1 | Vector animations |

---

> **END OF DOCUMENT**
>
> You've now covered the entire Vextra app architecture from scratch:
> - Flutter & Dart fundamentals
> - Project structure & entry point
> - State management with Provider
> - Networking with Dio & JWT auth
> - Offline-first with Isar & SyncService
> - Real-time WebSockets & presence
> - Push notifications with FCM
> - Navigation with GoRouter
> - 10 interview Q&A answers ready to go
>
> Good luck with your interview! 🚀
