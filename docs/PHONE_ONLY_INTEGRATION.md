# Jarvis — Phone-only Android Integration Plan

Status: architecture prepared; no APK build or device test is claimed by this document.

## Target device and product contract
- Android 12 (API 31), 4 GB RAM, 128 GB storage.
- One native Android APK. No PC, ADB, root, Shizuku, or separate companion app required for normal use.
- Hybrid brain: lightweight local command handling and speech/wake-word processing; optional cloud model adapter for complex planning. Cloud is disabled when offline or when the user disables it.
- Voice mode: user starts the listening service from the visible app once. The service shows a persistent Android notification with Pause/Stop controls. Hey Jarvis is the intended wake phrase.
- One Boss agent supervises four task agents. Agents are modules in one app, not four separate apps.

## Verified open-source starting points
1. OpenPhoneUse — https://github.com/joungminsung/OpenPhoneUse
   - MIT-licensed Android app; its README says it runs on-device without PC, root, ADB or Shizuku and uses AccessibilityService plus screen observations.
   - Reuse/port selected Kotlin modules only after checking the exact source files and license notices. Do not assume it is a drop-in Gradle dependency.
   - Important limitation: it operates the visible screen, not an invisible second screen; apps that block screen capture and protected flows must be handed back to the user.
2. sherpa-onnx — https://github.com/k2-fsa/sherpa-onnx
   - Use its Android keyword-spotting and ASR examples as the offline audio foundation. Custom Hey Jarvis keyword support must be validated with a suitable model; do not claim it works until tested on the target phone.
3. OpenCut Android — https://github.com/zaitxcode/opencut
   - MIT-licensed Android video editor candidate. Treat as a source project to evaluate/port, not as a prebuilt editor SDK.
4. AndroidX Media3 Transformer / FFmpeg
   - Prefer Android-native media APIs for basic trim, crop, rotate, audio and text overlay. Evaluate FFmpeg integration only for features Media3 cannot cover and verify each dependency's license.

## App architecture
- app: single Kotlin Android application and polished UI.
- voice: foreground microphone service, sherpa-onnx keyword spotting, speech recognition, TTS, interruption/stop handling.
- phone-control: AccessibilityService, UI-tree inspection, screen-capture consent flow, tap/swipe/type/back/home actions, visible action log and emergency stop.
- brain: provider-neutral planner; local intent router first, optional cloud LLM adapter second; strict structured action schema.
- agents: Boss + Jarvis/Phone, Creator, Social, Research task modules. Boss validates plans and task results.
- memory: Room/SQLite local memory with user-controlled review, expiry and delete controls. Never store API keys in source control.
- creator: local media import, timeline/export, captions and thumbnail workflow.
- integrations: YouTube Data API and Meta Graph API adapters, each requiring user OAuth/permissions and respecting platform limits.
- scheduler: WorkManager for deferred non-microphone work; it is not used as a substitute for continuous microphone listening.

## Android 12 always-listening constraints
- The user must grant microphone permission and explicitly start the microphone foreground service while the app is visible.
- Show the required persistent notification and clear microphone-on state. Provide Pause and Stop controls.
- Android may stop services under battery or vendor restrictions. Do not promise guaranteed wake-word availability after force-stop, reboot, or aggressive battery management.
- Do not attempt hidden recording, bypass OS indicators, or auto-enable Accessibility. The user enables Accessibility manually in Android Settings.
- Never send messages, publish content, make purchases, delete data, or change security settings without an explicit confirmation step.

## 4 GB RAM performance profile
- Keep the wake-word model and small speech pipeline lightweight.
- Do not keep a large local LLM resident. Use local deterministic commands for common tasks and cloud inference only when enabled and needed.
- Load optional models on demand, release them after the task, and expose a low-memory mode.
- Cloud requests must disclose when screen text/images leave the phone. Never transmit screen data by default without an active task and clear setting.

## Build and release
- Build APKs with GitHub Actions so the owner can download the artifact on the phone; no local Android Studio is required.
- First milestone: compile a minimal app shell and verify install on Android 12.
- Second: microphone foreground service + wake-word prototype, measured for battery and false activations.
- Third: AccessibilityService phone actions and user-visible confirmation gates.
- Fourth: hybrid model adapter + Boss/four-agent orchestration + local memory.
- Fifth: media editing and official upload APIs.
- Each milestone must pass CI and be device-tested before it is described as complete.

## Current truth
This repository previously contained only a minimal README. This plan is a design document, not a completed implementation. No APK, always-on wake word, phone-control integration, video editor integration, or upload automation is claimed complete yet.