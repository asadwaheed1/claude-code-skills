---
name: flutter-testing-guide
description: |
  This skill provides comprehensive guidance on Flutter testing strategies including unit tests, widget tests, and integration tests.
  It should be used when users need to implement or improve testing in their Flutter applications, covering best practices, patterns, and implementation approaches for all levels of testing.
---

# Flutter Testing Guide

This skill provides comprehensive guidance on Flutter testing strategies to help developers implement effective testing at all levels of their applications.

## Overview

Flutter testing follows a three-tiered approach:
- **Unit Testing**: Test individual functions, methods, and classes in isolation
- **Widget Testing**: Test individual widgets and their interactions
- **Integration Testing**: Test complete app workflows and features

## Before Implementation

Gather context to ensure successful implementation:

| Source | Gather |
|--------|--------|
| **Codebase** | Existing test structure, patterns, and conventions to integrate with |
| **Conversation** | User's specific testing requirements, constraints, and preferences |
| **Skill References** | Testing patterns from `references/` (best practices, official docs, examples) |
| **User Guidelines** | Project-specific testing standards, coverage requirements, CI/CD constraints |

Ensure all required context is gathered before implementing.
Only ask user for THEIR specific requirements (domain expertise is in this skill).

## Testing Strategy Guidelines

### 1. Determine Appropriate Test Level

Choose the right type of test based on what you're verifying:

- **Unit Tests**: For pure business logic, algorithms, and utility functions
- **Widget Tests**: For UI components, their behavior, and user interactions
- **Integration Tests**: For complete user workflows and app functionality

### 2. Follow the Testing Pyramid

Maintain a healthy balance of tests:
- Most tests should be unit tests (fast, reliable)
- Fewer widget tests (test UI behavior)
- Fewest integration tests (end-to-end scenarios)

## Unit Testing Best Practices

### Dependency Injection for Testability
```dart
// Instead of http.get() static call, accept a client parameter
Future<Album> fetchAlbum(http.Client client) async {
  final response = await client.get(
    Uri.parse('https://jsonplaceholder.typicode.com/albums/1'),
  );
  // ... rest of implementation
}
```

### Mocking Dependencies with Mockito
1. Add dependencies to `pubspec.yaml`:
```bash
flutter pub add http dev:mockito dev:build_runner
```

2. Set up code generation:
```dart
@GenerateMocks([], customMocks: [MockSpec<http.Client>(as: #MockHttpClient)])
void main() {
  // Generated mock: MockHttpClient
}
```

3. Run code generator:
```bash
dart run build_runner build
```

4. Define mock behavior:
```dart
test('returns an Album if the http call completes successfully', () async {
  final client = MockHttpClient();

  when(client.get(Uri.parse('https://jsonplaceholder.typicode.com/albums/1')))
    .thenAnswer((_) async => http.Response('{"userId": 1, "id": 2, "title": "mock"}', 200));

  expect(await fetchAlbum(client), isA<Album>());
});
```

### Benefits of Unit Testing
- **Speed**: Tests execute faster without external dependencies
- **Reliability**: Eliminates "flaky tests" caused by external service failures
- **Comprehensive Coverage**: Test all success/failure scenarios predictably

## Widget Testing Best Practices

### Standard Widget Testing Pattern
1. Add `flutter_test` to `dev_dependencies`
2. Create the widget to be tested
3. Use `testWidgets()` to define tests
4. Build with `WidgetTester` using `pumpWidget()`
5. Search with `Finder` to locate widgets
6. Verify with `Matcher` to assert outcomes

### Core Widget Test Structure
```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('Test description', (WidgetTester tester) async {
    // Create the widget
    await tester.pumpWidget(MyWidget());

    // Find widgets
    final finder = find.text('expected text');

    // Verify expectations
    expect(finder, findsOneWidget);
  });
}
```

### Pump Methods
- `tester.pump()` - Triggers a single frame rebuild
- `tester.pump(Duration)` - Advances time and rebuilds
- `tester.pumpAndSettle()` - Waits for all animations to complete

### Common Finders
- `find.text('text')` - Find widgets containing specific text
- `find.byType(WidgetType)` - Find widgets of a specific type
- `find.byKey(Key)` - Find widgets with a specific key
- `find.byIcon(IconData)` - Find widgets with a specific icon

### Verification Matchers
- `findsOneWidget` - Exactly one match
- `findsNothing` - No matches
- `findsWidgets` - One or more matches
- `findsNWidgets(count)` - Specific count

## Integration Testing Best Practices

### Setup
Add the `integration_test` package:
```yaml
dependencies:
  integration_test:
    sdk: flutter
```

### Key Concepts
- **Integration testing** verifies the behavior of the complete app
- Runs on target devices (mobile, web, desktop)
- Uses familiar `flutter_test` APIs
- Can be executed from host machine with `flutter test integration_test`

### Use Cases
- Validating complete app functionality
- Performance profiling
- End-to-end user flow testing
- Real device behavior verification

## Testing Patterns Checklist

When implementing Flutter tests, ensure you have:

- [ ] Chosen the appropriate test level (unit, widget, or integration)
- [ ] Isolated dependencies using mocking where appropriate
- [ ] Used proper dependency injection patterns
- [ ] Followed the AAA pattern (Arrange, Act, Assert)
- [ ] Named tests descriptively to indicate what is being tested
- [ ] Handled both success and failure scenarios
- [ ] Included edge cases and error conditions
- [ ] Used meaningful assertions with appropriate matchers
- [ ] Organized related tests with `group()` when appropriate

## Running Tests

### Unit and Widget Tests
```bash
flutter test
flutter test test/unit_test.dart  # Run specific test file
```

### Integration Tests
```bash
flutter test integration_test/app_test.dart
```

### With Additional Options
```bash
flutter test --coverage  # Generate coverage report
flutter test --name "specific test"  # Run tests matching a pattern
```

## Common Anti-Patterns to Avoid

- Writing tests that are too broad or test too many things at once
- Not mocking external dependencies in unit tests
- Testing implementation details instead of behavior
- Creating tests that depend on each other
- Not handling asynchronous operations properly in tests
- Ignoring performance implications of tests

## Measuring Testing Effectiveness

Track these metrics to measure the effectiveness of your testing strategy:

- **Code Coverage**: Aim for 70-80% coverage, focusing on critical paths
- **Test Execution Time**: Keep tests fast to encourage frequent execution
- **Flakiness Rate**: Strive for 0% flaky tests
- **Bug Detection Rate**: Track how many bugs are caught by tests before production
- **Time to Detect Issues**: Measure how quickly issues are identified