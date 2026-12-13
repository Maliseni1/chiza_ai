<div align="center">
	<img src="assets/icon/app_logo.png" alt="Chiza AI logo" width="104" />
	<h1>Chiza AI</h1>
	<p>A private, on-device AI chat app built with Flutter and llama.cpp.</p>
	<p>
		<a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-Dart%203.10%2B-02569B?logo=flutter" alt="Flutter and Dart" /></a>
		<a href="https://github.com/Maliseni1/chiza_ai"><img src="https://img.shields.io/badge/status-prototype-168AAD" alt="Prototype" /></a>
	</p>
</div>

## Overview

Chiza AI runs text generation locally with a GGUF language model through [`llama_cpp_dart`](https://pub.dev/packages/llama_cpp_dart). The app downloads its default model on first setup; once the model is available on the device, chat generation does not require sending prompts to a hosted AI service.

The current default is Qwen2.5 1.5B Instruct in Q4_K_M quantization. It is a large download (about 1.1 GB), and generation speed and quality depend on the device.

## What It Does

- Downloads and loads the default GGUF model from Hugging Face.
- Generates responses locally on the device.
- Streams generated text into a Flutter chat interface.
- Offers a new-chat action and a settings screen with version and update checks.
- Stores recent session titles and timestamps locally. Full conversation transcripts are not currently persisted or restored.

## Getting Started

### Requirements

- Flutter SDK with Dart 3.10.4 or newer, matching the constraint in `pubspec.yaml`.
- Android SDK and an Android device or emulator for the documented target.
- An internet connection and at least 1.5 GB of free storage for the initial model download.
- A device with sufficient memory for local inference. Actual requirements vary by platform and workload.

Android builds currently set `minSdk` to 24. Other platform folders are present in the repository, but native inference support is not verified for every Flutter target.

### Run Locally

```bash
git clone https://github.com/Maliseni1/chiza_ai.git
cd chiza_ai
flutter doctor
flutter pub get
flutter run
```

On first launch, follow the in-app model setup and keep the app open while the model downloads. The app needs network access for this download. Settings also makes a network request when checking GitHub for a release.

### Build Android

```bash
flutter build apk --release
```

The Android release configuration currently uses debug signing. Configure a production signing key before distributing a release build.

## Privacy and Network Use

- Chat prompts are passed to the local model by the app; they are not sent to an AI API by the current chat flow.
- The model is downloaded from Hugging Face during setup.
- The optional update check contacts the GitHub Releases API.
- Recent session titles and timestamps are written to the app's local `chat_history.json`; message contents are not saved as chat sessions.
- Clearing chat history removes the saved session metadata and clears the in-memory conversation.

The downloader currently disables TLS certificate validation. Treat downloads as an implementation caveat and review/fix this before relying on the app for sensitive use or distributing production builds.

## Project Documentation

- [System architecture and data flow](docs/architecture.md)
- [Development and contribution guide](CONTRIBUTING.md)

## Current Limitations

- Full chat transcripts cannot be reopened after leaving a conversation; history currently contains titles and timestamps only.
- The model setup screen saves the model under the application support directory, while startup checks the documents directory. These paths may differ, so a downloaded model may not be detected on a later launch.
- `test/widget_test.dart` is still the default counter-app test and does not describe the Chiza AI interface.
- Native model runtime support outside the Android target has not been verified.

## Model

The app's default model is [Qwen2.5-1.5B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF). Review the model card and its license before redistributing model files or app builds that include them. Model weights are not included in this repository.

## License

No project license is currently included in this repository. Until one is added, do not assume the application source is licensed for reuse or redistribution. The model and dependencies have their own separate terms.
