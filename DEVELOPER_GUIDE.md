# Smart Student Task Manager - Developer Guide

## 🏗️ Architecture Overview

### Layered Architecture
```
┌─────────────────────────────────────┐
│     Presentation Layer (UI)         │
│  (MyApp, MyHomePage, AddTaskScreen) │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│     State Management Layer          │
│    (setState, task operations)      │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│      Services Layer                 │
│  (Storage, API Simulation)          │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│      Data Layer (Local Storage)     │
│      (SharedPreferences)            │
└─────────────────────────────────────┘
```

---

## 📁 File Structure

```
lib/
└── main.dart
    ├── Models
    │   └── Task class
    │
    ├── Services
    │   ├── TaskStorageService
    │   └── TaskApiService
    │
    ├── App (Stateless)
    │   └── MyApp
    │
    ├── Screens (Stateful)
    │   ├── MyHomePage
    │   └── AddTaskScreen
    │
    └── Widgets (Custom)
        └── TaskTile
```

---

## 🧩 Class Structure

### 1. Task Model
```dart
class Task {
  final String id;           // Unique identifier
  final String title;        // Task name
  final String description;  // Task details
  final bool isCompleted;    // Completion status
  final DateTime createdAt;  // Creation timestamp

  // Methods
  toJson()           // Convert to JSON
  fromJson()         // Create from JSON
  copyWith()         // Create modified copy
}
```

**Purpose**: Data model representing a single task

**Key Methods**:
- `toJson()`: Serialization for storage
- `fromJson()`: Deserialization from storage
- `copyWith()`: Immutable updates

---

### 2. TaskStorageService
```dart
class TaskStorageService {
  static const String tasksKey = 'tasks';
  
  static Future<void> saveTasks(List<Task> tasks)
  static Future<List<Task>> loadTasks()
}
```

**Purpose**: Handles all local data persistence

**Key Features**:
- Uses SharedPreferences (key-value storage)
- JSON serialization/deserialization
- Static methods for singleton-like access
- Async operations for non-blocking I/O

**Why This Design**:
- Separation of concerns
- Easy to swap with different storage backends
- Centralized storage logic

---

### 3. TaskApiService
```dart
class TaskApiService {
  static Future<List<Task>> fetchTasksFromServer()
}
```

**Purpose**: Simulates API calls for server data

**Current Implementation**:
- 2-second delay with `Future.delayed()`
- Returns hardcoded task list
- Demonstrates async/await pattern

**For Future Enhancement**:
```dart
// Replace with real API calls
static Future<List<Task>> fetchTasksFromServer() async {
  final response = await http.get('https://api.example.com/tasks');
  return (response as List).map((t) => Task.fromJson(t)).toList();
}
```

---

### 4. MyApp (Stateless Widget)
```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) { ... }
}
```

**Purpose**: Application root configuration

**Responsibilities**:
- Theme setup (Material Design 3)
- Color scheme definition
- Navigation root
- App title and metadata

---

### 5. MyHomePage (Stateful Widget)
```dart
class MyHomePage extends StatefulWidget {
  final String title;
}

class _MyHomePageState extends State<MyHomePage> {
  List<Task> tasks = [];
  bool isLoading = true;
  
  // Methods
  _loadTasks()
  _addTask(Task)
  _toggleTaskCompletion(int)
  _deleteTask(int)
  _showTaskDetails(BuildContext, Task)
  build(BuildContext)
}
```

**Purpose**: Main home screen with task list

**Key State Variables**:
- `tasks`: Current task list
- `isLoading`: Loading state flag

**Key Methods**:
- `initState()`: Triggers initial task loading
- `_loadTasks()`: Loads from storage or API
- `_addTask()`: Adds new task and saves
- `_toggleTaskCompletion()`: Updates task status
- `_deleteTask()`: Removes task with undo
- `_showTaskDetails()`: Displays task info dialog

**UI Components**:
- AppBar with task counter
- ListView for task display
- FloatingActionButton for adding tasks
- Loading spinner during fetch
- Empty state UI

---

### 6. AddTaskScreen (Stateful Widget)
```dart
class AddTaskScreen extends StatefulWidget {
  final Function(Task) onTaskAdded;
}

class _AddTaskScreenState extends State<AddTaskScreen> {
  final _formKey = GlobalKey<FormState>();
  final _titleController = TextEditingController();
  final _descriptionController = TextEditingController();
  
  // Methods
  _submitForm()
  build(BuildContext)
}
```

**Purpose**: Form screen for adding new tasks

**Key Features**:
- Form validation using FormState
- TextFormField with custom validators
- TextEditingController for input management
- Callback to parent when task added

**Validation Logic**:
- Title: Non-empty, minimum 3 characters
- Description: Non-empty

**UI Pattern**:
- SingleChildScrollView for keyboard compatibility
- Responsive padding based on screen size
- Clear submit/cancel buttons

---

### 7. TaskTile (Custom Stateless Widget)
```dart
class TaskTile extends StatelessWidget {
  final Task task;
  final VoidCallback onToggle;
  final VoidCallback onDelete;
  final VoidCallback onTap;
}
```

**Purpose**: Reusable widget for displaying individual task

**Why Custom Widget**:
- Encapsulates task display logic
- Reusable across different screens
- Easy to modify appearance globally
- Separates concerns

**UI Structure**:
```
┌─────────────────────────────────────────┐
│ [Status] [Title]              [Delete]  │
│          [Description]                  │
└─────────────────────────────────────────┘
```

---

## 🔄 Data Flow

### Loading Tasks on App Start
```
App Launch
    ↓
initState() called
    ↓
_loadTasks() starts
    ↓
TaskStorageService.loadTasks()
    ↓
Has saved tasks?
    ├─ YES → Display tasks, set isLoading=false
    └─ NO  → Fetch from TaskApiService
            ↓
            TaskApiService.fetchTasksFromServer()
            ↓
            2-second delay
            ↓
            Return dummy tasks
            ↓
            TaskStorageService.saveTasks()
            ↓
            Display tasks, set isLoading=false
```

### Adding a New Task
```
User taps + button
    ↓
Navigator.push() to AddTaskScreen
    ↓
User fills form
    ↓
User taps "Add Task"
    ↓
Form validation
    ├─ INVALID → Show error message
    └─ VALID   → Create Task object
               ↓
               widget.onTaskAdded(newTask)
               ↓
               _addTask() called in MyHomePageState
               ↓
               setState() updates task list
               ↓
               TaskStorageService.saveTasks()
               ↓
               Navigator.pop() (return to home)
               ↓
               ListView rebuilds with new task
```

### Toggling Task Completion
```
User taps status icon
    ↓
_toggleTaskCompletion(index)
    ↓
setState() updates task.isCompleted
    ↓
TaskStorageService.saveTasks()
    ↓
UI rebuilds with updated status
    └─ Pending → Completed icon changes
    └─ Title gets strikethrough
    └─ Color changes to green
```

---

## 🎯 State Management Flow

### Using setState()
```dart
// Pattern used throughout
setState(() {
  // Update state variable
  tasks.add(newTask);
});
// After setState, build() is called automatically
```

### Why setState()?
1. Simple for single-screen apps
2. No additional dependencies
3. Direct state control
4. Easy to understand for beginners
5. Sufficient for this app's complexity

### Future Enhancement - Provider Pattern
```dart
// Could be upgraded to:
class TaskProvider extends ChangeNotifier {
  List<Task> _tasks = [];
  
  void addTask(Task task) {
    _tasks.add(task);
    notifyListeners();
  }
}

// Usage:
Consumer<TaskProvider>(
  builder: (context, provider, child) {
    return ListView(
      itemCount: provider.tasks.length,
    );
  },
)
```

---

## 📱 Responsiveness Implementation

### MediaQuery Usage
```dart
final isMobile = MediaQuery.of(context).size.width < 600;

// Apply different styling
padding: EdgeInsets.all(isMobile ? 16.0 : 24.0)
```

### Breakpoints
- **Mobile**: < 600px (phones)
- **Tablet**: ≥ 600px (tablets, large phones)

### Responsive Adjustments
- Form padding
- Text sizes
- Widget spacing
- Layout orientation

---

## 🚀 Key Design Patterns

### 1. Service Pattern
Encapsulates business logic in services
```dart
TaskStorageService  // Handles storage
TaskApiService      // Handles API calls
```

### 2. Model Pattern
Data models with serialization
```dart
Task model with toJson/fromJson
```

### 3. Widget Composition
Small, focused widgets
```dart
TaskTile (custom reusable widget)
```

### 4. Callback Pattern
Parent-child communication
```dart
onTaskAdded(Task) callback from AddTaskScreen to MyHomePage
```

### 5. State Lifting
Shared state in parent widget
```dart
MyHomePage manages task list
Passes operations to children
```

---

## 🧪 Testing Considerations

### Unit Tests (TODO)
```dart
test('Task model serialization', () {
  final task = Task(...);
  final json = task.toJson();
  expect(Task.fromJson(json), equals(task));
});

test('Form validation', () {
  expect(validator(''), 'Task title cannot be empty');
  expect(validator('ab'), 'Task title must be at least 3 characters');
});
```

### Widget Tests (TODO)
```dart
testWidgets('Add task flow', (WidgetTester tester) async {
  await tester.pumpWidget(const MyApp());
  expect(find.text('Task Manager'), findsOneWidget);
  // ... test adding task
});
```

### Integration Tests (TODO)
```dart
test('Complete user journey', () {
  // Test entire flow from app launch to task completion
});
```

---

## 🔐 Error Handling

### Try-Catch Blocks
```dart
try {
  final savedTasks = await TaskStorageService.loadTasks();
} catch (e) {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('Error: $e'))
  );
}
```

### Mounted Checks
```dart
if (mounted) {
  ScaffoldMessenger.of(context).showSnackBar(...);
}
```

**Purpose**: Prevents crashes when widget disposed before async completes

---

## 📊 Performance Optimization

### Current Optimizations
1. **Efficient serialization**: JSON encoding/decoding only when needed
2. **Minimal rebuilds**: setState() only when necessary
3. **Lazy loading**: Tasks loaded only on init
4. **Widget reuse**: TaskTile reused for each task

### Future Optimizations
1. **Pagination**: Load tasks in batches
2. **Caching**: Store API responses
3. **Indexing**: Add task search functionality
4. **Lazy building**: Use ListView.builder (already implemented)
5. **Memoization**: Cache expensive computations

---

## 🔧 Extending the App

### Adding Edit Functionality
```dart
// Add to Task model
Task copyWith({required String title, ...})

// Add edit method to MyHomePageState
Future<void> _editTask(int index, Task updatedTask) async {
  setState(() {
    tasks[index] = updatedTask;
  });
  await TaskStorageService.saveTasks(tasks);
}

// Create EditTaskScreen similar to AddTaskScreen
```

### Adding Categories/Tags
```dart
// Extend Task model
class Task {
  final List<String> tags;
  final String category;
}

// Filter by category
final filtered = tasks.where((t) => t.category == selected).toList();
```

### Adding Due Dates
```dart
// Extend Task model
class Task {
  final DateTime? dueDate;
  bool get isOverdue => dueDate?.isBefore(DateTime.now()) ?? false;
}

// Sort by due date
tasks.sort((a, b) => (a.dueDate ?? DateTime(2099))
    .compareTo(b.dueDate ?? DateTime(2099)));
```

### Adding Cloud Sync
```dart
// Replace TaskApiService with real API
import 'package:firebase_firestore/firebase_firestore.dart';

class TaskFirebaseService {
  final _firestore = FirebaseFirestore.instance;
  
  Future<void> syncTasks(List<Task> tasks) async {
    for (var task in tasks) {
      await _firestore.collection('tasks').doc(task.id).set(task.toJson());
    }
  }
}
```

---

## 📚 Dependencies

### Current
```yaml
dependencies:
  flutter:
    sdk: flutter
  shared_preferences: ^2.2.2
  cupertino_icons: ^1.0.8
```

### Suggested Future Dependencies
```yaml
# For cloud sync
firebase_core: ^2.0.0
cloud_firestore: ^4.0.0

# For better state management
provider: ^6.0.0

# For notifications
flutter_local_notifications: ^13.0.0

# For database
sqflite: ^2.2.0
hive: ^2.2.0

# For HTTP
http: ^1.1.0
dio: ^5.1.0

# For testing
mockito: ^5.3.0
```

---

## 🎓 Code Quality Guidelines

### Naming Conventions
```dart
// Classes: PascalCase
class TaskStorageService { }

// Methods: camelCase
void _loadTasks() { }

// Constants: lowerCamelCase or UPPER_CASE
const String tasksKey = 'tasks';
const int TIMEOUT_SECONDS = 30;

// Variables: camelCase
List<Task> tasks = [];
bool isLoading = true;
```

### Documentation
```dart
/// Loads tasks from local storage or API
/// 
/// First tries to load from [SharedPreferences].
/// If empty, fetches from simulated [TaskApiService].
Future<void> _loadTasks() async { }
```

### Error Messages
```dart
'Task title cannot be empty'           // User-friendly
'Description must not be null'         // Clear developer error
```

---

## 🚢 Deployment

### Build Commands
```bash
# Debug
flutter run

# Release APK (Android)
flutter build apk --release

# Release IPA (iOS)
flutter build ios --release

# Web
flutter build web --release

# Desktop
flutter build windows --release
flutter build macos --release
flutter build linux --release
```

### Version Management
```yaml
# In pubspec.yaml
version: 1.0.0+1
# Format: major.minor.patch+buildNumber
```

---

## 🐛 Debugging Tips

### Enable Debug Logging
```dart
debugPrint('Task added: ${newTask.title}');

// With detailed output
final json = jsonEncode(newTask.toJson());
debugPrint('Saved: $json');
```

### Check Widget Tree
```
Flutter: ↓ MyApp
  ↓ MaterialApp
    ↓ MyHomePage
      ↓ Scaffold
        ↓ AppBar
        ↓ ListView
          ↓ TaskTile (repeated)
```

### Monitor State Changes
```dart
@override
void didUpdateWidget(MyHomePage oldWidget) {
  super.didUpdateWidget(oldWidget);
  debugPrint('Widget updated');
}
```

---

## 📝 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | May 6, 2026 | Initial release |

---

## 🎯 Future Roadmap

- [ ] Task editing functionality
- [ ] Categories and filtering
- [ ] Due dates and reminders
- [ ] Cloud synchronization
- [ ] Offline-first architecture
- [ ] Dark mode support
- [ ] Multi-language support
- [ ] Task priority levels
- [ ] Recurring tasks
- [ ] Statistics and analytics
- [ ] Export to PDF/CSV
- [ ] Collaboration features

---

**Last Updated**: May 6, 2026
**Framework**: Flutter 3.11+
**Language**: Dart 3.0+
