# System Architecture

This document describes the current implementation rather than an intended future design.

## At a Glance

```text
Flutter screens
    |
    v
ChatProvider (state, prompt construction, generation, session metadata)
    |
    v
llama_cpp_dart -> llama.cpp native runtime -> local GGUF model
```

The application is organized by feature under `lib/features/`, with shared model and runtime services under `lib/core/`.

## Startup and Model Lifecycle

1. `lib/main.dart` initializes Flutter and registers `ChatProvider` with Provider.
2. `StartupScreen` checks for the model and loads it if found; otherwise it routes to `ModelSetupScreen`.
3. `ModelSetupScreen` downloads the Qwen2.5 1.5B Instruct Q4_K_M GGUF file from Hugging Face into the app's support directory.
4. `ChatProvider` initializes `llama_cpp_dart` with the model path.
5. The home screen sends user text to the provider, which builds a prompt, advances model generation, and updates the UI as text is produced.

The main runtime path is `ChatProvider` in `lib/features/chat/providers/chat_provider.dart`. `LlamaService` exists as a separate core service, but the current home-screen chat flow uses the provider's own model instance and generation loop.

## State and Storage

| Data | Current behavior |
| --- | --- |
| Model weights | Downloaded to the application's support directory; ignored by Git when stored as `.gguf` files. |
| Current conversation | Held in memory by `ChatProvider`. |
| Recent session list | `chat_history.json` stores a title and timestamp for each session in the application documents directory. It does not store message bodies or restore a selected session. |
| Settings | The settings screen displays the app version, checks GitHub Releases, and clears saved session metadata. |

## Network Boundaries

- Initial setup downloads model weights from Hugging Face.
- The optional update check calls the GitHub Releases API.
- Chat generation runs through the local native model runtime; the current chat provider does not call a remote inference API.
- The model downloader sets `HttpClient.badCertificateCallback` to accept certificates. This bypasses normal TLS certificate verification and should be removed before production use.

## Known Implementation Gaps

- The model setup screen uses `getApplicationSupportDirectory()`, but startup checks `getApplicationDocumentsDirectory()`. If those locations differ on a platform, startup will not find the downloaded model.
- Session metadata is saved, but complete conversations are not persisted and the history list cannot reload a prior conversation.
- Native inference builds and runtime behavior have only been configured explicitly for Android in this repository. Other Flutter platform folders do not by themselves establish support.
- The widget test is still the Flutter counter template and should be replaced with tests for the actual app.
