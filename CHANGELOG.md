# Changelog

## v1.0.1 — livekit-agents 1.9.0

- `AzureSpeechTranslationModel.session()` accepts `turn_detection_disabled`, which the agent framework
  passes to every realtime model since livekit-agents 1.8.
- Checked against livekit-agents 1.9.0: the session uses only the public `llm.RealtimeSession` API.
- The repository moved to `unify-apps/livekit-azure-speech-plugin`.

## v1.0.0

Initial release.
