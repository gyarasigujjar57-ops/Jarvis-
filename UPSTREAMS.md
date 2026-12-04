# Jarvis upstream repositories — reuse first, do not rewrite

This is the selected source list for the phone-only Jarvis build. Repositories remain identifiable as upstream projects; do not copy code blindly or claim they are integrated until the APK builds and is tested.

## Primary Android phone-control base
- OpenPhoneUse: https://github.com/joungminsung/OpenPhoneUse
- Android 11+, no PC/root/ADB/Shizuku at runtime; AccessibilityService screen reading and visible taps/swipes. MIT. Requires a model account/provider; this is not an offline brain and it is not an always-listening wake-word app.
- Decision: evaluate as the primary phone-control base. Keep its original source structure and notices; add Jarvis-specific modules only after checking build compatibility.

## Alternative phone-agent base (do not merge both blindly)
- Coati Agent: https://github.com/coati-os/coati-agent
- Android app with Accessibility phone control, task verification, per-app memory and built-in Linux workspace. Requires an AI model API key. Its license is PolyForm Noncommercial 1.0.0: personal/noncommercial use only unless a separate commercial license is obtained. It is a stronger all-in-one candidate but is not a voice-first always-listening assistant.
- Decision: compare against OpenPhoneUse; choose one base app rather than shipping two competing control engines.

## Video editing
- OpenCut Android: https://github.com/zaitxcode/opencut
- Native Android video editor, MIT; local projects, multi-track timeline and MediaCodec/MediaMuxer export. This is a separate app/source project, not a drop-in Android library. Embedding it into Jarvis requires a deliberate module integration and UI work.

## Offline speech and wake word
- sherpa-onnx: https://github.com/k2-fsa/sherpa-onnx
- Android ASR and keyword-spotting examples/models. Use as the local voice engine candidate. A custom Hey Jarvis wake phrase, Hindi/Hinglish recognition accuracy, RAM and battery behavior must be measured on the target Android 12 / 4 GB device.

## Media processing
- AndroidX Media3 Transformer: https://developer.android.com/media/media3/transformer
- Use for supported Android media export/edit operations; evaluate FFmpeg only for gaps and preserve its LGPL/GPL licensing obligations depending on build configuration.

## Publishing integrations
- YouTube Data API: https://developers.google.com/youtube/v3
- Instagram Graph API: https://developers.facebook.com/docs/instagram-platform/
- These are official APIs, not repositories to bundle. Require OAuth, eligible account types/permissions, quota and platform policy compliance. User confirmation is required before publishing.

## Intended pipeline
User voice -> sherpa-onnx wake-word/ASR -> local command router -> Boss planner -> selected task agent -> phone-control engine / creator tools / official publishing API -> verify result -> Room/SQLite memory.

Boss + four task roles are orchestration modules inside Jarvis, not five separate upstream apps: Phone/Jarvis, Creator, Social, Research. Boss assigns tasks, checks evidence, and asks the user before sensitive or public actions.

## Build reality and acceptance gates
- GitHub Actions can build Android projects in the cloud, so the owner does not need a PC. The workflow must be configured against a real Gradle project and all upstream dependencies.
- A source repository being added as a link or Git submodule does not make its features part of one APK. OpenCut and the phone-agent app have independent Android app structures; combining them requires source/module work and dependency resolution.
- Do not promise 10-minute completion. Ten minutes is enough to add a source manifest or start a simple CI build, not to merge, compile, test and deliver a reliable all-in-one APK.
- Release only after CI succeeds and the APK is installed and tested on the actual Android 12 / 4 GB phone. Verify wake phrase, battery use, Hindi/Hinglish, Accessibility actions, video export, and cloud-offline fallback.

## Explicitly not included
- No fake always-on promise: Android microphone foreground-service rules and vendor battery management can interrupt background listening.
- No hidden recording, auto-granting Accessibility, or bypassing OS permission dialogs.
- No paid API key is embedded in source. Cloud use stays optional and user-configurable.

## Imported source checkouts (2026-12-04)
The following upstream repositories are now attached to this repository as pinned Git submodules, preserving their own source trees and licenses:
- `vendor/OpenPhoneUse` — commit `550d6d8015b2e3c15abe2e6e6a951a8c21c7057d`
- `vendor/sherpa-onnx` — commit `58294c2667663741d7a14a5d017f698583e473f4`
- `vendor/OpenCut` — commit `89af7e7edeeebe432769064957f3d1a9deadcbb4`

GitHub Actions workflow: `.github/workflows/source-pipeline.yml`. It checks out all three submodules and attempts to build the OpenPhoneUse debug APK as a separate upstream artifact. That artifact is not the unified Jarvis APK. The submodules being present means source has been attached; integration into one Android application, offline wake-word wiring, video editor embedding, and end-to-end device testing remain unfinished.
