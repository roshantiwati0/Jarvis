# Project Overview — Jarvis (`roshantiwati0/Jarvis`)

- **Audit Date:** 2026-12-29 (19:22–19:35 UTC)
- **Repository Root:** `/home/antigravity/roshantiwati0/Jarvis`
- **Git Branch / Revision:** `main` @ `a053c2f80c715c2c2248fc331b17444e4d57bbd6`
- **Project Identity:** `JARVIS-Part-7` (`com.jarvis.assistant`), Android `versionName = "1.9.4"`, `versionCode = 150`
- **Android SDK Targets:** `compileSdk = 36`, `targetSdk = 36`, `minSdk = 28`, `ndkVersion = "26.1.10909125"`, `abiFilters = ["arm64-v8a"]`, Java/Kotlin JVM 17
- **Primary Languages & Toolchains:** Kotlin (790 main + 45 test + 5 debug + 1 gutted androidTest files), Java (2 main files), C/C++ (JNI bridges for `llama.cpp` & vendored `whisper.cpp`), XML (314 files under `app/`), HTML/CSS/JS/Three.js (WebView companion avatars & God's Eye console), Node.js (`companion/server.js` + `gods-eye-view-main` 0.2.1), Gradle 8.9 / AGP 8.7.2 / Kotlin 2.2.10, GitHub Actions CI.

## 1. Repository Composition (Exact Measured Counts)

Total files discovered (excluding `.git/`): **6,676**

| Layer / Directory | Files | Size (MB) | Role |
|---|---:|---:|---|
| `app/` | 1,941 | 314.05 | Primary Android application (Kotlin/Java/C++/XML/Assets/jniLibs/Tests) |
| `gods-eye-view-main/` | 2,242 | 160.96 | Embedded upstream `gods-eye-view` v0.2.1 geospatial console + Node proxy/MCP server + stale `dist/` |
| `backups/` | 1,796 | 47.26 | Historical backup snapshots (excluded from build, checked for secret suspects) |
| `research_repos/` | 387 | 188.38 | Third-party reference repos (`Anima`, `anime-ai`, `anime-avatar`, broken `antigem` gitlink) |
| `scratch/` | 183 | 32.24 | One-off developer scripts and frames (excluded) |
| `docs/` | 55 | 0.87 | Project documentation & phase reports |
| `artifacts/` | 21 | 3.75 | Verification frames/media (excluded) |
| `(root)` | 20 | 0.16 | Gradle configs, `AGENTS.md`, `claude.work`, `WORK_LOG.md`, `PENDING_WORK.md`, `OFFLINE_BRAIN.md`, prior audit docs |
| `dumps/` | 14 | 55.69 | Diagnostic UI dumps + **56 MB `jett_device.glb`** |
| `avatar-engine/` | 6 | 11.86 | Byte-identical duplicate of `app/src/main/assets/godseye/avatar-engine/` |
| `companion/` | 5 | 0.60 | Local PC companion Node.js server (`server.js`, `test.js`), committed `.companion_token`, `.companion_data/` |
| `gradle/` | 2 | 0.04 | Gradle 8.9 wrapper config |
| `package/` | 2 | 0.00 | Git LFS pointers (`Jarvis-Beta-Version.apk` 364 MB ref, `Jarvis-Latest-Debug.apk` 489 MB ref) |
| `scripts/` | 1 | 0.00 | Windows PowerShell release build script (`build-release.ps1`) |
| `.github/` | 1 | 0.01 | GitHub Actions workflow (`build-apk.yml`) |

## 2. Core Subsystems & Entry Points

### 2.1 Android Application (`app/src/main/java/`) — 792 files, 199,343 lines
- **Application Entry Point:** `JarvisApp.kt` (initializes `AppPreferences`, `SecurityManager.verify()`, `MemoryManager`, `JarvisConversationService` hooks, `automation.termux.TermuxBridge`).
- **Launcher UI Entry Point:** `ui/home/MainActivity.kt` (tabbed host: Home, Chat, Settings, Updates; `TAB_ANDROLLM` hidden/disabled by `AndroLlmUiStyle`).
- **Core Voice / Live Conversation Daemon:** `background/JarvisConversationService.kt` (4,582 lines — foreground service running `GeminiLiveWebSocket`, `VoskModelManager`, `AudioRecorder`, `AudioPlayer`, `OfflineVoiceConversationEngine`, `JarvisToolDispatcher`).
- **Dual-Brain AI & Routing:**
  - `com.jarvis.brain` (8 files, 960 lines) → `LlamaNative` → `libjarvisbrain.so` (`app/src/main/cpp/llama_jni.cpp` + uninitialized `llama.cpp` submodule).
  - `ai/` (40 files, 10,382 lines) → `LocalPhoneProvider` (`net.ladenthin:llama-android:5.1.0`), `MultiModelAiRouter`, `ModelRouter`, `HermesAgentProvider`, `LiteRtLmProvider`, `CloudGatewayProvider`.
- **Automation / OS Control / Vision:** `automation/` (76 files, 19,513 lines — AccessibilityService, WhatsApp/YouTube/SmartHome/Termux/DynamicScript/Macro/Skills/CRM/WebInfo), `vision/` (4 files), `connectors/` (5 files).
- **God's Eye View Bridge:** `ui/godseye/` (7 files — `GodsEyeActivity`, `GodsEyeApiHub`, `GodsEyeStandaloneApi`, `GodsEyeBridgeApi`, `GodsEyeAisStream`, `GodsEyeMcpClient`, `GodsEyeApiHubBottomSheet`).
- **Code Studio IDE:** `codestudio/` (21 files, 5,979 lines — Compose editor, validator, AI edits, `PreviewServer`, `TerminalSession`/`ShellRunner`).
- **Merged Feature Layers:**
  - `maya/` (97 files, 22,642 lines — connectors/OAuth, PC/ESP32/Termux Hub, Wiki/Backup, Media Studio, Macros/Watches, VoiceEngine).
  - `androllm/` (306 files, 50,879 lines — LiteRT-LM, Sherpa-ONNX, Whisper JNI, MemoryGraph DB, Chat DB, Tools, Permissions, Cloud gateway).
  - `ui/compose/` (79 files — partial screens reachable via `AndroLlmPageActivity`; splash/onboarding/setup/home/chat/profile dead/hard-disabled).
- **Storage & Databases:** 3 Room `@Database` instances (`jarvis_memory.db`, `androllm_memory_meta.db`, `androllm_chat.db`) + `SharedPreferences`/`EncryptedSharedPreferences` (`jarvis_prefs`, `secureApiPrefs`, `jarvis_mcp_servers`, `jarvis_github_prefs`, `maya_*`).
- **Native JNI / Libraries:** `app/src/main/cpp/{CMakeLists.txt, llama_jni.cpp, whisper/CMakeLists.txt, whisper/jni.c}`, vendored `third_party/whisper.cpp/`, empty `llama.cpp/` submodule, 12 prebuilt `.so` files in `jniLibs/` (arm64-v8a + unused armeabi-v7a).

### 2.2 Companion PC Server (`companion/`)
- `companion/server.js` (1,442 lines): HTTP REST server (`127.0.0.1:8765`) + WebSocket PC-Phone Hub (`0.0.0.0:8766` default) for repository analysis, code proposal generation/approval/rollback, Gradle validation, Ollama chat relay, memory sync, and PC control commands.
- `companion/test.js` (290 lines): Mixed test script requiring an external running server and mutating durable state.

### 2.3 God's Eye View Web Console (`gods-eye-view-main/` & `app/src/main/assets/godseye/`)
- Upstream `gods-eye-view` v0.2.1 (MIT, Bilawal Sidhu) using CesiumJS 1.124, Vite 6, HLS.js, Mapillary, satellite.js, SDR workers.
- Android serves bundled assets via `WebViewAssetLoader` (`https://appassets.androidplatform.net`) and intercepts `/api/*` via Kotlin proxies (with optional fallback to loopback Termux `:4173`).

## 3. Shutdown & Runtime Processes
- Android services: `JarvisConversationService` (FGS `microphone|mediaPlayback|mediaProjection`), `JarvisAccessibilityService`, `JarvisNotificationListener`, `JarvisVoiceInteractionService`, `JarvisRecognitionService`, `VoiceAssistantService` (optional FGS `microphone`), `JarvisBrainService` (FGS `specialUse`, currently 0 callers), `SystemForegroundService` (WorkManager `dataSync`).
- Companion server: graceful shutdown absent (no `SIGTERM`/`SIGINT` cleanup handler clearing `setInterval(ensureAdbReverse)` or closing `hubClients`).

## 4. Key Gaps & Audit Scope Notes
- **Not a clean buildable checkout:** `app/src/main/cpp/llama.cpp/` is empty (uninitialized submodule); `gods-eye-view-main/build/` is missing; `gods-eye-view-main/node_modules/` is absent; `gradle.properties` hardcodes a Windows `org.gradle.java.home`; Android NDK `26.1.10909125` and Gradle offline caches are absent on this VM.
- **Line-by-line coverage:** **495** files inspected in full (incl. **340/792** main Kotlin/Java files covering 100% of core brain, AI, data, security, services, network, MCP, Termux, God's Eye, primary UI, CodeStudio, automation, connectors, vision, telemetry, finance, marketing, audio, voice, tests, debug, companion, and asset HTMLs). **37** files partially inspected. **2,237** files pending manual line-by-line read (automated static scan completed). **3,907** files excluded (backups, vendors, generated bundles, media, etc.). See [`COMPLETE_FILE_INVENTORY.md`](COMPLETE_FILE_INVENTORY.md) and [`AUDIT_PROGRESS.md`](AUDIT_PROGRESS.md).
- **Repo Note:** `claude.work` Step 4.06 and `README.md` reference `allproject121/Jarvis`, while the current git repository is `roshantiwati0/Jarvis` (`AGENTS.md` rule 5 & `PENDING_WORK.md` preserved untouched).
