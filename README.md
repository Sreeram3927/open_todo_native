# OpenTodo Flutter

A native Flutter client for [OpenTodo](https://open-todo.app/), an open-source task management platform.

The goal is to provide a clean, native mobile experience with offline-first task management, synchronization with an OpenTodo server, and device-side reminders.

**Status: Under development.**

This is an independent community client and is not an official OpenTodo application unless otherwise stated.

## Features

Planned features include:

- Native Android interface built with Flutter.
- Offline-first task creation and editing.
- Synchronization with a self-hosted OpenTodo server.
- Local task storage using SQLite.
- Native notifications and reminders.
- Background synchronization.
- Support for multiple OpenTodo servers.

Features will be documented here as they become available.

## Getting Started

### Requirements

To build and run the application, you will need:

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) or the Android SDK command-line tools
- Git
- An Android device or emulator

The project currently targets Android first.

### 1. Clone the repository

```bash
git clone https://github.com/Sreeram3927/opentodo-flutter.git
cd opentodo-flutter
```

Replace `Sreeram3927` with the actual repository owner's GitHub username.

### 2. Install dependencies

```bash
flutter pub get
```

### 3. Check your development environment

```bash
flutter doctor
```

Resolve any required Android SDK or Flutter setup issues.

### 4. Connect an Android device

Enable Developer Options and USB debugging on your Android device, or start an Android emulator.

Check that Flutter detects the device:

```bash
flutter devices
```

### 5. Run the application

```bash
flutter run
```

The application will launch on your selected device.

## Development

### Project Structure

The application follows a feature-based architecture.

```text
lib/
├── app/
│   ├── app.dart
│   └── router.dart
├── core/
│   ├── database/
│   ├── network/
│   ├── sync/
│   ├── notifications/
│   └── security/
├── features/
│   ├── authentication/
│   ├── tasks/
│   ├── projects/
│   └── settings/
└── shared/
```

The main technologies are:

| Technology | Purpose |
|---|---|
| Flutter | Native mobile application |
| Riverpod | State management |
| GoRouter | Navigation |
| Drift / SQLite | Local persistent storage |
| Dio | HTTP communication |
| WorkManager | Background synchronization |
| flutter_local_notifications | Device-side reminders |

### Code Generation

The project uses code generation for certain dependencies.

After modifying generated-code source definitions, run:

```bash
dart run build_runner build --delete-conflicting-outputs
```

Do not edit generated files manually.

### Code Quality

Before submitting changes, run:

```bash
dart format .
flutter analyze
flutter test
```

For Android build verification:

```bash
flutter build apk --debug
```

## OpenTodo Server

This application is designed to connect to an existing OpenTodo server.

You can learn more about OpenTodo and its self-hosted deployment options at:

- [OpenTodo website](https://open-todo.app/)
- [OpenTodo documentation](https://open-todo.app/docs/)
- [OpenTodo source code](https://github.com/OpenTodoApp/OpenTodo)

Server configuration and authentication instructions will be documented here as the corresponding features are implemented.

