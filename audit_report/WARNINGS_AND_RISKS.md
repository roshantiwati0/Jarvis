# Warnings, Architectural Risks & Suspected Issues

This report isolates **warnings, risks, design hazards, and items needing verification** separately from confirmed bugs ([`BUGS_AND_ERRORS.md`](BUGS_AND_ERRORS.md)) and security vulnerabilities ([`SECURITY_AUDIT.md`](SECURITY_AUDIT.md)).

## 1. HIGH Risks & Warnings

| ID | Risk Area | File:Line / Scope | Details & Why It Matters | Verification Status |
|---|---|---|---|---|
| `WARN-001` | **Dual On-Device LLM Runtime OOM** | `LocalLlamaEngine.kt` (`libjarvisbrain.so`) + `LocalPhoneProvider.kt` (`libjllama.so`) + `LiteRtLmEngine.kt` | Three independent local LLM runtimes coexist; `BUG-001` can trigger both `LocalLlamaEngine` and `LocalPhoneProvider` sequentially, risking multi-GB RSS double-load and OOM kill. | Strongly Suspected (runtime RAM unmeasured) |
| `WARN-002` | **Native ONNX Runtime ABI Conflict** | `app/src/main/jniLibs/arm64-v8a/libonnxrt120.so` (16.76 MB) vs `sherpa-onnx:1.13.4` (`SherpaNative.kt:8-14`) | `sherpa-onnx` expects `OrtGetApiBase@VERS_1.27.0`, while Jarvis ships ORT `1.20.0` for PocketTTS. Sherpa disables itself at runtime when ABI fails. | Confirmed by `SherpaNative.kt:8-14` comment; runtime unverified |
| `WARN-003` | **Three Competing Voice/ASR/TTS Stacks** | `JarvisConversationService`, `VoiceAssistantService` (`androllm/`), `AdvancedAgenticMode` (`maya/`) | Three voice loops, two floating overlays, two reminder receivers, and three tool registries increase mic-contention, drift, and bug surface. | Confirmed structurally |
| `WARN-004` | **Uninitialized `llama.cpp` Submodule & Missing `ggml` Alignment** | `app/src/main/cpp/CMakeLists.txt:22`, `whisper/CMakeLists.txt:86-92`, `third_party/whisper.cpp/ggml` | `whisper/CMakeLists.txt` skips its bundled `ggml` if `TARGET ggml` already exists (defined by `llama.cpp`!). Version/ABI skew between `llama.cpp`'s `ggml` and `whisper.cpp`'s `whisper.cpp` can break compilation or cause subtle runtime crashes. | Strongly Suspected / Blocked (submodule empty) |
| `WARN-005` | **Hindi Offline ASR Gap** | `VoskModelManager.kt:50`, `app/src/main/assets/` | Only `model-en-us` and `model-spk` are bundled; zero Hindi Vosk acoustic model exists. Hinglish/Hindi offline voice accuracy degrades heavily unless routed to Whisper. | Confirmed statically; WER unmeasured |
| `WARN-006` | **Unbounded `PARTIAL_WAKE_LOCK` (6h) & Indefinite `WifiLock`** | `JarvisConversationService.kt:4415-4439` | Held across standby (only released in `fullStop()`/`onDestroy()`). Severe battery/thermal drain on physical devices. | Confirmed statically |
| `WARN-007` | **Unofficial Reverse-Engineered Edge TTS Endpoint** | `EdgeTtsClient.kt:49-54,175-180` | Spoofs Chromium `User-Agent`/`Origin` + hardcoded public client token against `wss://speech.platform.bing.com/`. Subject to abrupt upstream breakage, IP throttling, or ToS issues. | Confirmed statically |
| `WARN-008` | **Hardcoded Personal Data & Defaults** | `AppPreferences.kt:488`, `MemoryManager.kt:409`, `SecurityManager.kt:21-24`, `GitHubConnector.kt:35,49`, `SettingsFragment.kt` | Defaults to `"Roshan"`, `"Tadipaar"`, `tiwariroshan121`, `tiwariroshan2601@gmail.com` across code shipped as a general app, risking identity leaks if redistributed. | Confirmed |

## 2. MEDIUM Risks & Warnings

| ID | Risk Area | Location | Details |
|---|---|---|---|
| `WARN-009` | **Stale & Contradictory Project Docs** | `claude.work`, `fix they problem.md`, `gods eye problem.md`, `docs/hybrid_ai/*` | Multiple claims disagree with actual code (see [`LINE_BY_LINE_AUDIT.md`](LINE_BY_LINE_AUDIT.md) §3), notably §4.2 of `gods eye problem.md` advising developers to delete **actively imported** JS bundles! |
| `WARN-010` | **Global `compileSdk = 36` Suppression** | `gradle.properties:9` (`android.suppressUnsupportedCompileSdk=36`) | Masks AGP 8.7.2 compatibility warnings with API 36 (Android 16); `NullSafeMutableLiveData` lint check also disabled (`app/build.gradle.kts:99`). |
| `WARN-011` | **Alpha Crypto Dependency** | `app/build.gradle.kts:181` (`androidx.security:security-crypto:1.1.0-alpha06`) | Unstable alpha library used for all encrypted API keys (deprecated in newer AndroidX guidance; migrate carefully once stable alternative chosen). |
| `WARN-012` | **Unverified Model Checksums** | `LocalAiConfig.kt:38`; `WhisperModelManager.kt:142,162-171`; `VoiceModelDownloader.kt:61-62` | 5/6 GGUF models lack SHA-256; Whisper uses collision-broken SHA-1 and **fails open**; `VoiceModelDownloader` `remoteDir` passes `sha256 = null`. Supply-chain/corruption risk into native parsers. |
| `WARN-013` | **Main-Thread Disk/Codec/Process I/O** | `CustomizationStudioActivity.kt:78-79`, `CodeStudioViewModel.kt`, `TerminalSession.kt`, `JarvisMatrixActivity.kt:582`, `SyntaxHighlighter.kt:86`, `HomeFragment.kt:1610` | ANRs and dropped frames during GLB imports (copied twice!), terminal launches, large editor files, image saves, and per-keystroke regex compilation. |
| `WARN-014` | **Non-Thread-Safe Global State in App/AI** | `AppPreferences`, `ChatRepository`, `MemoryManager`, `JarvisPhoneReceiver.lastState`, `JarvisApp.currentResumedActivity` | Multiple mutable fields lack `@Volatile`/locks across IO/Main/Binder threads. |
| `WARN-015` | **Keystore Migration Data Loss** | `AppPreferences.kt:431-437`; `YouTubePreferences.kt:54-60` | Transient Keystore unavailability wipes legacy plaintext key permanently without saving encrypted copy. |
| `WARN-016` | **Unvalidated External Supply-Chain Assets** | 18 avatar HTMLs (`esm.sh` unpinned `bot-avatars`), `WebsiteSandboxManager.kt:57` (`cdn.tailwindcss.com`), `godseye/index.html:12-19` (Google Fonts) | Unpinned runtime CDN imports inside WebViews/downloads + offline breakage. |
| `WARN-017` | **Open-Source Upstream Repo Missing `build/` + Node Engine Skew** | `gods-eye-view-main/package.json:18`, missing `build/` | Declares `node >=24.14.0 <25 \|\| >=26 <27`, while VM runs `v22.23.5`; missing `build/` blocks Vite server startup. |
| `WARN-018` | **Excessive Repo & APK Bloat** | `backups/` (47 MB), `research_repos/` (188 MB), `dumps/jett_device.glb` (56 MB), `assets/models/` duplicates (~18+ MB), `jniLibs/armeabi-v7a/` (5.26 MB unused by `abiFilters`), `avatar-engine/` (12 MB duplicated) | Inflates clone size, APK download (~489 MB), and install time. |
| `WARN-019` | **Unverified `app/src/main/java` Remaining Files (440 Pending)** | `androllm/` (283 pending), `maya/` (64 pending), `ui/compose/` (77 pending), `util/` (15 pending) | Automated static scan ran on all 440 files (catching `empty_catch`, `http://`, `!!`, `TODO`), but manual line-by-line review of these secondary modules remains pending. |
| `WARN-020` | **Hardcoded Upstream `gods-eye-view-main/server/` Issues When `HOST=0.0.0.0`** | `server/providers/cctv.js:472`, `traffic.js`, `openai/*`, `places/google.js` | No authentication protects paid Google/OpenAI/TomTom APIs if user binds LAN (`0.0.0.0`); `/api/cctv/frame/:id` accepts arbitrary coordinates for paid Street View Static API. |

## 3. LOW Risks & Code Quality Warnings

- **`WARN-021` (253 Empty `catch` Blocks in Kotlin / 61 in JS):** Widespread silent failure swallowing obscures root causes during crashes and debugging.
- **`WARN-022` (121 `!!` Non-Null Assertions in Kotlin):** Potential `NullPointerException` hotspots (e.g., `app/build.gradle.kts:59` guarded by `releaseSigningReady`, runtime sites need triage).
- **`WARN-023` (237 `TODO`/`FIXME`/`HACK`/`STUB`/`PLACEHOLDER` Hits):** Tracked across source files; backlog items should align with `PENDING_WORK.md`.
- **`WARN-024` (6-Digit Country Code / Locale Assumptions):** India-centric defaults (`+91` in `WhatsAppAssistant`/`ContactResolver`, `MM/DD/YYYY` in `DateTimeNormalizer`, `"cents"` for INR in `CurrencyNormalizer`, IST/UTC mismatch in `CloudUsageMeter`).
- **`WARN-025` (Missing `exportSchema = true` on all 3 Room DBs):** `MemoryDatabase`, `AndroMemoryDatabase`, `AndroLlmChatDatabase` all disable schema JSON export, preventing automated migration verification.
- **`WARN-026` (Deprecated Android APIs):** `overridePendingTransition` (`TermuxPermissionActivity.kt:24,35`), `onError(String?)` (`JarvisDrivingModeManager`, `PocketTtsEngine`), `isSpeakerphoneOn` / legacy SCO (`HeadsetAudioRouter`), `allowFileAccessFromFileURLs`/`allowUniversalAccessFromFileURLs` (`HomeFragment`, `CustomizationStudioActivity`), `FLAG_FULLSCREEN`/etc.
- **`WARN-027` (`unitTests.isReturnDefaultValues = true`):** `app/build.gradle.kts:103` masks unexpected Android framework calls in JVM unit tests.
- **`WARN-028` (No Telemetry/Crash Reporting/Rate-Limit Observability):** Production crashes/ANRs rely on local Logcat (and release ProGuard strips `Log.d`/`v`/`i`, while keeping `Log.w`/`e` — which risks leaking OAuth/prompt URLs logged at `Log.w`!).

## 4. Items Explicitly Marked `Needs Verification`
1. Exact upstream `llama.h` signatures (`llama_tokenize`, `llama_sampler_init_grammar` null handling, `LLAMA_LOAD_MODE_MMAP`) — **Blocked** because `app/src/main/cpp/llama.cpp/` is empty.
2. Whether AGP 8.7.2's default `proguard-android-optimize.txt` preserves `WhisperLibKt` native methods (`BUG-045`).
3. Live HTTP reachability of the 6 HuggingFace GGUF URLs in `LocalAiConfig.kt` (no outbound network check performed).
4. Live `gods-eye-view` Mapillary `/instances/` tile 404 hypothesis (`BUG-033`) and `/api/realtime/token` WebRTC flow on physical device.
5. Physical device (`iQOO Z7 Pro 5G / I2221`) runtime benchmarks, RAM usage, thermal throttling, Vosk Hindi accuracy, and `MediaFileProvider` / `TermuxResultReceiver` Android 16 behavior.
