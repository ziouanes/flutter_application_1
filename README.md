# Flutter Application 1

A Flutter starter project set up for Android, iOS, web, Windows, macOS and Linux. It is an early-stage project used to experiment with responsive layouts in Flutter.

## Current State

- The platform folders (`android/`, `ios/`, `web/`, `windows/`, `macos/`, `linux/`) and `pubspec.yaml` are in place.
- `test/widget_test.dart` contains a `MyComponent` widget sketch that picks a mobile layout when the screen width is 640 px or less and a desktop layout otherwise. Both layouts are still empty placeholders.
- The `lib/` folder (including `lib/main.dart`, the app entry point) is not included in the repository yet, so it must be added before the app can run.

## Tech Stack

- Flutter (Dart SDK ^3.7.2)
- google_fonts ^6.1.0
- cupertino_icons ^1.0.8
- flutter_lints ^5.0.0

## Project Structure

```
.
├── pubspec.yaml             # Package name, SDK constraint and dependencies
├── analysis_options.yaml    # Lint rules (flutter_lints)
├── test/widget_test.dart    # Responsive layout widget sketch
├── android/  ios/  web/     # Platform projects
└── windows/  macos/  linux/
```

## Getting Started

### Prerequisites

- Flutter SDK with Dart 3.7.2 or later

### Install dependencies

```bash
flutter pub get
```

### Run

After adding `lib/main.dart`:

```bash
flutter run
```

Use `flutter run -d chrome` for the web build, or `flutter devices` to list the available targets.

### Static analysis

```bash
flutter analyze
```
