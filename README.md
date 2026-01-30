# Cross-Platform Todo List App

A simple to-do list application built with Flutter that runs on both Android and iOS from a single codebase.

## Framework Used
**Flutter** - Google's UI toolkit for building natively compiled applications for mobile, web, and desktop from a single codebase.

## Native vs Cross-Platform Development

### Native Development
- **Pros**: Maximum performance, full access to platform APIs, platform-specific UI/UX
- **Cons**: Separate codebases for each platform, higher development cost, longer time to market

### Cross-Platform Development (Flutter)
- **Pros**: Single codebase for multiple platforms, faster development, consistent UI across platforms, cost-effective
- **Cons**: Slightly larger app size, occasional platform-specific limitations

## App Features

✅ **Text Input**: Clean input field for entering new tasks
✅ **Add Button**: Simple button to add tasks to the list
✅ **Task List**: Displays all tasks in an organized list view
✅ **Delete Tasks**: Remove tasks with a single tap on the delete icon
✅ **Single Screen UI**: Everything accessible from one screen
✅ **Material Design**: Modern, clean interface following Material 3 guidelines

### Building for Release
- **Android**: `flutter build apk`
- **iOS**: `flutter build ios`

## Project Structure
```
lib/
├── main.dart          # Main app entry point and UI
pubspec.yaml           # Dependencies and project configuration
README.md              # This file
screenshots/           # App screenshots
```

## State Management
Simple `setState()` approach for managing the task list - perfect for this scope and easy to understand.

## Why Flutter?
- Single codebase for both Android and iOS
- Hot reload for fast development
- Rich widget ecosystem
- Strong community support
- Backed by Google