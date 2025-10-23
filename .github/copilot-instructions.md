<!--
Brief, actionable instructions for AI coding assistants working on this Flutter project.
Keep this file short (20-50 lines) and reference concrete files & commands.
-->
# Copilot instructions for latihan_hello_flutter

- Repo type: Flutter app (single-package, multi-platform). Key entry: `lib/main.dart`.
- Purpose: small sample app showing a billing list UI. Keep changes minimal and platform-safe.

- Build & run (developer machine with Flutter installed):
  - Debug on Android emulator or device: `flutter run -d <device-id>`
  - Build Android APK: `flutter build apk`
  - Run web debug: `flutter run -d chrome`
  - Run unit/widget tests: `flutter test`

- Files and patterns to reference when making changes:
  - `lib/main.dart` — app entry, UI lives here; prefer extracting widgets into `lib/` when adding complexity.
  - `pubspec.yaml` — package metadata and dependencies; add deps here and run `flutter pub get`.
  - Platform folders: `android/`, `ios/`, `windows/`, `macos/`, `linux/` — CI or native changes usually belong here.

- Conventions discovered in repo (follow these):
  - This project uses the default Flutter project layout and material theme.
  - Keep UI code (widgets) under `lib/`; create subfolders (`lib/widgets`, `lib/pages`) for larger changes.
  - Avoid introducing null-safety-breaking APIs; project targets Dart SDK ^3.9.2 (see `pubspec.yaml`).

- When editing for behavior or tests:
  - Add widget tests under `test/` and run `flutter test` locally.
  - If adding dependencies, update `pubspec.yaml` and run `flutter pub get` before running tests.

- Troubleshooting and debugging notes for AI:
  - If a platform build fails (Gradle/Xcode), surface the exact error and prefer small, local fixes in Dart code first.
  - Keep changes reversible and minimal; this is a learning/sample project, not a production app.

- Examples to follow when refactoring:
  - Extract the `DataTagihanPage` into `lib/pages/data_tagihan_page.dart` if adding state or routes.
  - For new icons or assets, update `flutter:` section in `pubspec.yaml` and include relative paths.

- What not to do:
  - Do not add CI configs or heavy build scripts without asking — automation may be out of scope.
  - Do not change Android/iOS native code unless the Dart layer requires it; document any native edits clearly.

If any section is unclear or you want the file expanded with CI or testing patterns, ask and I'll iterate.
