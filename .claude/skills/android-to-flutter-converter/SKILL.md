---
name: android-to-flutter-converter
description: |
  This skill converts complete Android app source code to Flutter app including UI and logic, creating a complete clone.
  It should be used when users want to migrate their Android applications to Flutter, covering UI conversion, business logic translation, and platform-specific feature adaptation.
---

# Android to Flutter Converter

This skill provides comprehensive conversion of Android applications to Flutter, creating a complete clone with equivalent UI and business logic.

## Overview

The Android to Flutter conversion process involves mapping Android concepts to their Flutter equivalents:
- Activities → Widgets/Screens
- Views → Flutter Widgets
- Fragments → Widget Composition
- Android SDK APIs → Flutter Plugins/Dart Libraries
- XML Layouts → Widget Trees

## Before Implementation

Gather context to ensure successful conversion:

| Source | Gather |
|--------|--------|
| **Codebase** | Android app source code, project structure, dependencies, and architecture patterns |
| **Conversation** | User's specific requirements, constraints, and preferences for the Flutter app |
| **Skill References** | Conversion patterns from `references/` (mapping guides, widget equivalents, API translations) |
| **User Guidelines** | Project-specific requirements, platform preferences, and feature priorities |

Ensure all required context is gathered before implementing.
Only ask user for THEIR specific requirements (domain expertise is in this skill).

## Android to Flutter Mapping Guide

### Core Concepts Translation

| Android | Flutter Equivalent | Notes |
|---------|-------------------|-------|
| Activity | StatefulWidget/Screen Widget | State management approach varies by complexity |
| Fragment | Widget Composition | Break down into smaller, composable widgets |
| View | Flutter Widget | Direct mapping to appropriate Flutter widget |
| Intent | Navigation/Routing | Use Navigator 2.0 or Go Router for navigation |
| Bundle | Parameters/Arguments | Pass data between screens via constructor or providers |

### Layout Conversion

#### Android XML → Flutter Widget Tree

**Android XML Example:**
```xml
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <TextView
        android:id="@+id/title_text"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Title" />

    <Button
        android:id="@+id/action_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click Me" />
</LinearLayout>
```

**Flutter Equivalent:**
```dart
Column(
  children: [
    Text(
      'Title',
      style: Theme.of(context).textTheme.headlineSmall,
    ),
    ElevatedButton(
      onPressed: () {
        // Handle button press
      },
      child: Text('Click Me'),
    ),
  ],
)
```

### Common Widget Mappings

| Android View | Flutter Widget | Purpose |
|--------------|----------------|---------|
| TextView | Text | Displaying text |
| ImageView | Image | Displaying images |
| Button | ElevatedButton, TextButton, OutlinedButton | Interactive buttons |
| EditText | TextField | Text input |
| RecyclerView | ListView, GridView | Scrolling lists |
| ScrollView | SingleChildScrollView | Scrollable content |
| LinearLayout | Column, Row | Arranging widgets linearly |

## Conversion Process

### 1. Project Structure Analysis
- Identify Android app modules and packages
- Map package structure to Flutter lib folders
- Convert resource files (drawables, strings, colors) to Flutter equivalents

### 2. UI Conversion Strategy
- Convert XML layouts to Flutter widgets
- Maintain visual fidelity and responsive design
- Adapt to Flutter's widget composition model

### 3. Business Logic Migration
- Translate Java/Kotlin code to Dart
- Map Android SDK calls to Flutter plugins or native code
- Preserve application flow and functionality

### 4. State Management Planning
- Evaluate Android ViewModel/Presenter patterns
- Choose appropriate Flutter state management (Provider, Bloc, Riverpod, etc.)
- Ensure consistent state handling across the app

## Platform-Specific Features Conversion

### Permissions
- Android permissions → Flutter permission_handler plugin
- Runtime permissions → Permission.request()

### Navigation
- Android Activities → Flutter screens/route management
- Fragment transactions → Widget composition
- Deep linking → Flutter deep_linking package

### Data Storage
- SharedPreferences → shared_preferences plugin
- SQLite → sqflite plugin or drift package
- Room Database → SQLite with Flutter bindings

### Networking
- Retrofit/OkHttp → http package or dio
- Volley → http package
- Android HttpClient → dart:io or http package

## Code Conversion Patterns

### Activity to StatefulWidget
**Android Activity:**
```java
public class MainActivity extends AppCompatActivity {
    private Button actionButton;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        actionButton = findViewById(R.id.action_button);
        actionButton.setOnClickListener(v -> {
            // Handle click
            performAction();
        });
    }

    private void performAction() {
        // Business logic
    }
}
```

**Flutter Equivalent:**
```dart
class MainActivity extends StatefulWidget {
  @override
  _MainActivityState createState() => _MainActivityState();
}

class _MainActivityState extends State<MainActivity> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Main')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            _performAction();
          },
          child: Text('Click Me'),
        ),
      ),
    );
  }

  void _performAction() {
    // Business logic
  }
}
```

## Conversion Checklist

Before starting the conversion, ensure you have:

- [ ] Complete Android source code with project structure
- [ ] List of Android dependencies and third-party libraries
- [ ] Understanding of the app's architecture (MVC, MVP, MVVM, etc.)
- [ ] Access to app resources (images, icons, strings, etc.)
- [ ] Clear understanding of platform-specific features used
- [ ] Identified any custom views that need special handling

## Quality Assurance for Converted Apps

### Visual Verification
- Compare UI elements between Android and Flutter versions
- Ensure responsive design works on different screen sizes
- Verify proper text rendering and font scaling

### Functional Testing
- Test all user flows in the converted app
- Verify data persistence works correctly
- Ensure network calls behave as expected

### Performance Comparison
- Measure app startup time
- Verify smooth scrolling and animations
- Monitor memory usage patterns