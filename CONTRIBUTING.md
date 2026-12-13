# Contributing

Thanks for helping improve Chiza AI. The project is a Flutter prototype; keep changes focused and document behavior that affects model setup, local data, or supported platforms.

## Development Setup

1. Install Flutter with Dart 3.10.4 or newer and configure the Android SDK.
2. Run `flutter doctor` and address the required Android toolchain checks.
3. Fetch dependencies with `flutter pub get`.
4. Run the application on an Android device or emulator with `flutter run`.

The first run downloads a large model from Hugging Face, so allow network access and enough free device storage.

## Before Opening a Pull Request

Run the checks relevant to your change:

```bash
dart format --set-exit-if-changed .
flutter analyze
flutter test
```

The existing `test/widget_test.dart` is a stale counter-app template and is not a valid test of the current UI. Update or replace it when adding application tests; do not treat a passing template test as meaningful coverage.

For UI changes, include a concise description of the affected screen and screenshots when practical. For model/runtime changes, describe the model format, target platforms tested, and any storage or network implications.

## Pull Requests

- Explain the user-visible change and the reason for it.
- Keep unrelated formatting or generated files out of the change.
- Call out platform-specific behavior and any checks that could not be run.
- Do not commit model weights, credentials, signing keys, or other generated build artifacts.
