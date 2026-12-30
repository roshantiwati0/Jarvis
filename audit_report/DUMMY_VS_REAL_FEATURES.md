# Dummy vs Real Features Classification Matrix

Classification legend per Master Prompt Phase 3:
- **A.** Fully implemented and verified (runtime executed & observed in this audit)
- **B.** Implemented, but not fully verified (real code verified statically; runtime/device unexecuted)
- **C.** Partially implemented (real core with missing paths, regressions, or partial stubs)
- **D.** Dummy or placeholder (hardcoded/static/no-op pretending to be dynamic)
- **E.** Mocked or simulated (synthetic/fabricated output returned as real data)
- **F.** Broken (confirmed critical/blocking defect prevents intended operation)
- **G.** Not implemented
- **H.** Unused or disconnected (dead code / unreachable UI / 0 callers)
- **I.** Blocked from verification (missing credentials, physical device, submodule, or network)

> **Important:** Zero Android runtime features are labeled **A** because Gradle compilation and physical Android device execution are **blocked** in this VM. Only Node syntax checks (`companion/server.js`, `server/*`) and static C++ checks executed.

| Feature / Component | Primary File(s) | Class | Forensic Reality / Evidence |
|---|---|---|---|
| **Local Brain (`llama.cpp` JNI)** | `com.jarvis.brain.*`, `cpp/llama_jni.cpp` | **F / I** | Real JNI code, **but** `llama.cpp` submodule empty (I), `MultiModelAiRouter` sends `maxTokens=2048` vs `n_ctx=2048` (F, `BUG-001`), missing R8 `-keep` for `LlamaNative` (F, `BUG-002`), UAF race (`BUG-003`), CPU big-core affinity claim is **G** (not implemented). |
| **Local Brain (`jllama` 5.1.0)** | `LocalPhoneProvider.kt`, `LocalAiEngine.kt`, `LocalModelManager.kt` | **C / B** | Real `net.ladenthin:llama-android:5.1.0` inference + Range resume downloader. **But** tier locked to `"low"` (`BUG-006`), RAG/Hermes prompts stripped (`BUG-008`), 5/6 models lack SHA-256, `HomeFragment` view-scope bug (`BUG-019`). |
| **1-Click GGUF Downloader UI** | `HomeFragment.kt`, `ApiConnectionActivity.kt`, `LocalModelManager.kt` | **C** | Real HTTP download with Range resume & progress StateFlow, **but** button advertises Qwen 2.5 1.5B while default is Qwen3 4B, `btnDownloadLlama` claims `"Loaded & ready (809 MB)"`, singleton scope dies with `HomeFragment`. |
| **Hermes Agent Mode** | `HermesAgentProvider.kt`, `AiBrainService.kt` | **F** | Double-executes every tool call (`BUG-004`), `<tools>` prompt stripped (`BUG-008`), `delegate(KEY_HERMES)` always returns empty (`BUG-005`). |
| **Multi-Model Consensus** | `MultiModelAiRouter.kt:288-305` | **D / E** | `synthesizeConsensusResponse()` simply returns the **longest** string (`maxByOrNull { it.value.length }`) — NOT real consensus or fact-checking. |
| **Independent AI Engine Switches** | `AppPreferences.kt`, `ModelRouter.kt`, `MultiModelAiRouter.kt`, `AiTextSynthesizer.kt` | **C / F** | Switches exist in UI/prefs, **but** ignored/bypassed in `ModelRouter`, `AiTextSynthesizer`, and `executeAllModelsTogether` (`BUG-007`). |
| **Offline Wake Word & ASR (Vosk)** | `VoskModelManager.kt`, `assets/model-en-us` | **C** | Real English-US Kaldi/Vosk model; **Hindi model NOT implemented (G)**. `AndroidNativeSpeechRecognizer` is **H** (never started). |
| **Offline Whisper.cpp ASR** | `cpp/whisper/jni.c`, `WhisperContext.kt`, `WhisperModelManager.kt` | **C / F** | Real vendored `whisper.cpp` & 11/11 matching JNI signatures; **but** SHA-1 fail-open checksum, UAF in `finalize()`, `jni.c` missing null checks, no `model` bundled. |
| **Sherpa-ONNX Voice Pipeline** | `SherpaNative.kt`, `SherpaVoiceController.kt` | **F** | Real integration code, **but** ABI mismatch (`VERS_1.27.0` vs bundled `libonnxrt120.so` `1.20.0`) disables Sherpa at runtime (`WARN-002`). |
| **PocketTTS Native Engine** | `PocketTtsWrapper.kt`, `PocketTtsNative.java`, `libpockettts_jni.so` | **D / F** | Native `.so` exists, **but ZERO `.onnx` model/tokenizer/voice files** exist and `initialize()` **never calls loaders** — yet returns `isReady() == true`! Primary fallback uses Android system TTS. |
| **EdgeTTS Streaming Voice** | `EdgeTtsClient.kt`, `EdgeTtsSpeaker.kt` | **B / C** | Real unofficial Edge Read Aloud WebSocket client; hardcodes `xml:lang='en-US'`, `MediaPlayer` races (`BUG-022`). |
| **Gemini Live Bidirectional Voice** | `GeminiLiveWebSocket.kt`, `JarvisConversationService.kt` | **C / I** | Real WebSocket audio/tool streaming, **but** infinite 500ms reconnect loop (`BUG-015`), FGS crashes on Android 14–16 (`BUG-014`). |
| **VoiceGuard / Owner Voice Lock** | `VoiceGuardGate.kt`, `VoiceGuardPolicy.kt`, `OwnerVoiceManager.kt` | **D / F** | `VoiceGuardGate.check()` is a **no-op stub** always returning `null`; `VoiceGuardPolicy` is write-only; `isDirectAutonomousMode=true`; 120 s unverified lease; 1.35× loose distance. |
| **App Identity / Anti-Tamper** | `AppIdentityVerifier.kt`, `SecurityManager.kt` | **C / D** | `AppIdentityVerifier` real (remote verify is **G** stub; only runs in `MainActivity` + `JarvisConversationService`). `SecurityManager` only checks `packageName` string (trivial bypass). |
| **God's Eye Globe & Standalone API** | `GodsEyeActivity.kt`, `GodsEyeApiHub.kt`, `GodsEyeAisStream.kt`, `GodsEyeStandaloneApi.kt`, `GodsEyeBridgeApi.kt` | **C / E** | Real Cesium globe, AISStream WS, OpenSky `/api/flights` OAuth2, FIRMS, Open-Meteo wind, CCTV, satellites, routing. **HOWEVER `GodsEyeApiHub` shadows 12 routes** returning **E (simulated)** military loops (`adsb-lol-reconstructed`), fake launches, fake weather (`22°C`), broken transit JSON; plus fake `GET /api/hud-summary`, fake `elevation:0.0`, fake `SpaceWeather Kp 2.33`, fake `PublicTransit nominal`, fake `GodsEyeMcpClient` FIRMS active! |
| **God's Eye Upstream Vite Server** | `gods-eye-view-main/server/*` | **F / I** | Well-hardened proxy code (97 files pass `node --check`), **but** `build/` missing (cannot start) and `node_modules/` absent + Node 22 vs required Node 24/26. |
| **RealLifeDataHub Telemetry** | `network/RealLifeDataHub.kt` | **C / E** | Real API calls for traffic/crypto/ISS/weather/airspace, **but** leaks OkHttp responses and fabricates hardcoded `"success": true` telemetry on errors/missing keys (ISS `-12.45, 104.22`, `26.0°C`, `MODERATE_CONGESTION`, `usdToInr=83.50`, `0 aircraft`). |
| **DeviceInfoCollector Telemetry** | `telemetry/DeviceInfoCollector.kt` | **C / E** | Uses real OS APIs, silently fabricates `8 GB` RAM / `32 GB` storage / `Android 14` / `8 cores` on error/zero. |
| **Code Studio IDE** | `codestudio/*` (21 files) | **B / C** | Real workspace, editor, validator, AI diff/auto-fix, local `PreviewServer`, interactive shell. Bugs: CORS `*`, `openProjectByName` missing root check, `ShellSafety` bypass. |
| **Bypass IDE** | `ui/bypasside/BypassIdeActivity.kt` | **C / E** | Real telemetry/`su` check/AI routing, **but** fake shell prompt (`jarvis@mobile:~$` only supports 9 built-in commands + AI fallback). |
| **Jarvis Matrix** | `ui/matrix/JarvisMatrixActivity.kt` | **C / D** | Most sections real; `setupAgentToolsSection` (L928-999) is **D (hardcoded 4 cards badged `"Active"`)**. |
| **Customization Studio & 3D Companions** | `CustomizationStudioActivity.kt`, `orb.html`, `mora_character.html`, `maya_character.html` | **C / D** | Real Three.js/GLB rendering. Prompt template cards (`architect`/`refactor`/`summary`) are **D (ignored on Save)**; `maya_character.html` lacks `clearCustom3DModel` + 11 no-op stubs; `mora_character.html` has 12 no-op stubs; `orb.html` has ~1,000 lines dead Jett geometry. |
| **17 Overlay Toy Avatars** | `assets/overlay-toys/*.html` (17 shape files) + `ghost-avatar-v2.html` | **C / F** | Real WebGL/React code, **fails 100% offline** (dynamic `esm.sh` imports). |
| **SpoonKnife Demo** | `ui/spoonknife/*`, `assets/spoonknife/*`, `SpoonKnifeDemoScreenSkill.kt` | **D** | GitHub's sample `octocat/Spoon-Knife` HTML page with missing `forkit.gif` shipped in production. |
| **Settings Dialogs / Stubs** | `SettingsFragment.kt:946-961`, `SubAgentsBottomSheet.kt`, `SkillsBottomSheet.kt`, `ApiConnectionActivity.kt:470` | **D / E / H** | `showConnectorsDialog` (**H/D**, hardcodes all healthy), `SubAgentsBottomSheet` (**E**, ignores test result + hardcodes `"14 visible screen nodes"`), `SkillsBottomSheet.btnRunWhatsAppSkill` (**D**, toast only), Claude `404` = `"Key Active!"` (**E/F**). |
| **ReviewReplyGenerator** | `marketing/ReviewReplyGenerator.kt` | **D** | 100% static canned templates ignoring `reviewText`; `ReplyTone` enum dead. |
| **N8nWorkflowGenerator (×2)** | `automation/workflow/` & `connectors/` | **D** | Two diverging static JSON template emitters with placeholders (`YOUR_CHAT_ID`, `SPREADSHEET_ID`). Neither connects to n8n. |
| **SelfHealingAgent** | `automation/dynamic/SelfHealingAgent.kt` | **C / D** | Only logs unredacted failures to disk + increments counters; performs **no diagnosis or patching**. |
| **SmartHomeManager (Webhooks)** | `automation/smarthome/SmartHomeManager.kt` | **C / D** | Real Home Assistant REST calls; `testConnection()` for webhooks is **D (returns `true` with no HTTP request)**. |
| **JarvisBootReceiver** | `core/JarvisBootReceiver.kt` | **D (Stub)** | KDoc promises auto-start services; body only calls `Log.d(...)`. |
| **Dynamic Script Executor** | `automation/dynamic/DynamicScriptExecutor.kt` | **B / C** | Real JS/sh/macro execution (unsandboxed RCE risk + `waitFor()`/deadlock bugs!). |
| **Companion PC Server** | `companion/server.js` | **B / C** | Real HTTP/WS server (syntax checked 0 errors), severe security flaws (`SEC-001`..`SEC-004`). |
| **Dead / Hard-Disabled Features** | `AiFallbackController`, `MemoryConsolidationEngine`, `JarvisBrainService`, `VoiceOverlayWindow`, `OrbHelper`, `JarvisChatAdapter`, `NairaChatAdapter`, `AndroLlmFragment`, Compose `SPLASH/ONBOARDING/SETUP/HOME/CHAT/SETTINGS/PROFILE`, `hinata_prototype.html`, `mora_character.html.bak`, `godseye/avatar-engine/` | **H** | Unreferenced or hard-disabled at runtime (see [`DEAD_CODE_AND_DUPLICATION_AUDIT.md`](DEAD_CODE_AND_DUPLICATION_AUDIT.md)). |
| **Android Instrumentation Tests** | `app/src/androidTest/java/.../PocketTtsEngineTest.kt` | **G / D** | Gutted to 1 comment line; zero `androidTestImplementation` deps. |
| **Macro `read_screen_text`** | `MacroEngine.kt:33,67,121-125` | **F** | `lastExtractedText` never written — breaks `chatgpt se poochho` & `gemini se poochho` macros. |
| **Finance (`YahooFinanceClient`) & SEO (`SeoAuditEngine`)** | `finance/`, `marketing/SeoAuditEngine.kt` | **B** | Real external API calls (Yahoo Finance, Google Suggest, PageSpeed v5); minor parsing/error-swallowing bugs. |

### Summary Counts by Classification
*(Estimated across the 34 major functional subsystems in the matrix above; some subsystems span two states such as `C / E`, counted by primary state):*
- **A (Fully implemented & verified):** **0** (Android build/device blocked in VM)
- **B (Implemented, not fully verified):** **4** (CodeStudio core, DynamicScriptExecutor, Companion server, Finance/SEO)
- **C (Partially implemented):** **17** (jllama, downloader, switches, Vosk, EdgeTTS, Gemini Live, AppIdentity, God's Eye, RealLifeDataHub, DeviceInfo, BypassIDE, Matrix, Studio/3D, Overlay toys, SelfHealing, SmartHome, Whisper)
- **D (Dummy / Placeholder):** **6** (PocketTTS native fake-ready, Multi-model consensus longest-pick, SpoonKnife, Settings stubs/Claude-404, ReviewReplyGenerator, N8nWorkflowGenerator, BootReceiver, VoiceGuardGate — 8 distinct items incl. stubs!)
- **E (Mocked / Simulated):** **4** (GodsEyeApiHub shadowed fakes, RealLifeDataHub error fakes, DeviceInfoCollector fallbacks, SubAgentsBottomSheet hardcoded 14 nodes — also noted inline alongside primary `C` rows!)
- **F (Broken):** **5** (`llama.cpp` JNI via `MultiModelAiRouter`/R8/UAF, Hermes double-exec/empty, Sherpa ORT ABI, `MacroEngine` `read_screen_text`, `VoiceAssistantService` `StartNewChat`)
- **G (Not implemented):** **2** (Hindi Vosk model, CPU big-core affinity, instrumentation tests — 3 discrete gaps!)
- **H (Unused / Disconnected):** **12+** modules/screens/assets (see [`DEAD_CODE_AND_DUPLICATION_AUDIT.md`](DEAD_CODE_AND_DUPLICATION_AUDIT.md)).
