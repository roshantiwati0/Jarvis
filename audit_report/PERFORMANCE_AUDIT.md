# Performance & Resource Audit

> **Measurement Standard:** No runtime CPU/RAM/FPS benchmarks were fabricated. Because Android build and physical device execution are unavailable in this VM, all items below are **code-evidenced resource/performance risks** (measured static sizes/counts labeled explicitly).

## 1. Static Size Measurements (Measured on Disk)
- **`app/` total:** 314.05 MB (1,941 files).
- **Largest bundled assets inflating APK (~489 MB per `package/Jarvis-Latest-Debug.apk` LFS pointer):**
  - `app/src/main/assets/models/`: 44.18 MB (`hinata.glb` 10.65 MB, `animations.glb` 7.92 MB, `hinata_animations.glb` 7.92 MB **dup**, `mora_animations.glb` 7.92 MB **dup**, `mora.glb` 4.00 MB **dup ×3**, `jett.glb` 2.85 MB, `maya.glb` 2.85 MB **dup**).
  - `app/src/main/jniLibs/`: 31.0 MB (`libonnxrt120.so` 16.76 MB, `libbarhopper_v3.so` 7.81 MB across 2 ABIs, `libtensorflowlite_jni.so` 5.38 MB across 2 ABIs, `libpockettts_jni.so` 0.99 MB). **5.26 MB in `armeabi-v7a/` is unused** by `abiFilters += ["arm64-v8a"]`.
  - `app/src/main/assets/godseye/avatar-engine/`: ~12 MB (100% unreferenced byte-identical duplicate of root `avatar-engine/`).
  - `app/src/main/assets/godseye/cctv_sources.json`: 3.29 MB.
  - `app/src/main/assets/godseye/assets/index-mG_IdKA0.js`: 2.83 MB (+ 303 KB CSS + 367 KB unreferenced/checkable files).
  - `app/src/main/assets/mora_clips.js`: 3.65 MB (parsed **synchronously in `<head>`** blocking WebView load!).
- **Non-APK Repo Bloat:** `research_repos/` 188.38 MB, `dumps/jett_device.glb` 56 MB, `backups/` 47.26 MB, `scratch/` 32.24 MB.

## 2. Memory Leak & OOM Risks (High-Impact)

| ID | File:Line | Mechanism | Worst-Case Impact |
|---|---|---|---|
| `PERF-001` | `GodsEyeActivity.kt:309-313,2583-2590` | `cctvMediaCache` caches 150 entries × up to 10 MB; `body?.bytes()` buffers entire payload before checking 10 MB | **Up to 1.5 GB RAM** → instant OOM crash on Android |
| `PERF-002` | `LocalLlamaEngine.kt` + `LocalPhoneProvider.kt` (`BUG-001`) | `MultiModelAiRouter` poisoning triggers fallback from `libjarvisbrain.so` to `libjllama.so` while weights remain mapped | Multi-GB RSS double-load → LMK / OOM kill |
| `PERF-003` | `HomeFragment.kt:411-413,1388-1394`; `CustomizationStudioActivity.kt:440` | `orbWebView` never destroyed + Activity `Context` leaked to `Jarvis3DModelBridge` | Full WebGL/Chromium heap + Activity retained per recreation |
| `PERF-004` | `ChatFragment.kt:267-393,1074-1164` | +2 `TextWatcher`s + 2 `OnLayoutChangeListener`s leaked per resume/tab switch | Quadratic listener growth & redundant scroll work |
| `PERF-005` | `GodsEyeAisStream.kt:287-290`; `GodsEyeApiHub.kt:51,306`; `JarvisNotificationListener.kt:74-75` | `statics` map, `responseCache`, `militaryContactsCache`, `notificationActionStore`, `remoteInputStore` never evicted on TTL/cap | Unbounded heap growth over long sessions |
| `PERF-006` | `AudioPlayer.kt:24,78-117`; `AudioRecorder.kt:140-173`; `JarvisSoundEffects.kt:36-71`; `WhisperContext.kt:47-52` | Unbounded `audioQueue`; leaked `AudioTrack`/`AudioRecord`/`ExecutorService` threads on race/error paths | Native audio server exhaustion & OOM |
| `PERF-007` | `assets/orb.html:1401,2134,2465`; `overlay-toys/custom_3d.html:208` | WebGL geometries/materials/textures/animation mixers never `.dispose()`'d or `uncacheRoot()`'d on model/photo/fleet swap | GPU VRAM exhaustion crashes WebView renderer |
| `PERF-008` | `BackupManager.kt:231`, `MayaBackup.kt:282`, `MemoryManager.kt:1264`, `OfficeParsers.kt:34,99`, `ChatGptImporter.kt`, `DeviceMisc.kt:365`, `McpClient.kt:183`, `companion/server.js:1300,1309` | Unbounded `readBytes()` / `readText()` / `body?.string()` / WS `Buffer.concat` & `fragments` | OOM DoS from large files/archives/responses/WS messages |
| `PERF-009` | `JarvisConversationService.kt:313-316` | Static `@Volatile lastAssistantScreenshot: ByteArray?` never cleared | Retained screenshot bitmap buffer in RAM indefinitely |

## 3. CPU, Thread, Handle & Network Leaks

- **OkHttp Connection Pool Exhaustion (`BUG-016`):** 50+ unclosed `Response` objects across `RealLifeDataHub`, `PlanetaryApiRegistry`, `GodsEye*`, `ChatGptClient`, `LocalHostLlmClient`, `GitHubDevManager`, `WebhookDispatcher`, plus per-call `new OkHttpClient()` in `McpClient.kt:24` & `JarvisToolDispatcher.kt:1470,1519`!
- **Unbounded Thread Spawning (`LOOP-017`):** Raw `Thread` per `apiPost` (`GodsEyeActivity.kt:2872`), per radio click (`GodsEyeApiHub.kt:477`), per sound (`JarvisSoundEffects.kt:36`), `newSingleThreadExecutor()` leaked per screenshot (`JarvisAccessibilityService.kt:153`), `newCachedThreadPool()` (`YouTubeApiClient.kt:25`).
- **Synchronous Event-Loop Stalls in Companion (`companion/server.js`):** `setInterval(ensureAdbReverse, 15000)` runs up to 12 s of `execSync` every 15 s; `GET /health` runs `execSync('git --version')`; `git clone` blocks 45 s; `persistState()` rewrites 541 KB+ JSON synchronously twice on every mutation.
- **CPU Hotspots & Battery Drain:**
  - `GodsEyeAisStream.kt:261`: O(N log N) sort of up to 6,000 vessels on **every incoming AIS message**.
  - `JarvisConversationService.kt:4415-4439`: **6 h `PARTIAL_WAKE_LOCK` + indefinite `WifiLock`** held in standby.
  - `GeminiLiveWebSocket.kt:2146`: 500 ms infinite reconnect loop + `AudioRecorder` 1.4 s infinite recovery loop.
  - Continuous WebGL `requestAnimationFrame` loops across 6 HTML assets without `document.hidden` pause.
  - `LocalLlamaEngine`: CPU-only inference with **no big-core thread affinity** (`PENDING-006`) and `JarvisThreadManager` permanently clamping high-RAM devices to `"low"` tier (4 threads / 2048 ctx, `BUG-006`).
  - `MemoryDao`: unindexed full-table scans loaded completely into RAM repeatedly; `MemoryManager.kt:440-560` runs greedy `.*` regexes on every streaming utterance chunk.
  - `AudioRecorder.kt:117`: runs `AudioUtils.analyzeFrequency()` on every 20 ms frame **even while muted**.

## 4. Main-Thread Blocking & Startup / Parse Bottlenecks
- `CustomizationStudioActivity.kt:78-79`: copies multi-MB GLB/OBJ **twice** on main thread.
- `HomeFragment.kt:1610` / `ApiConnectionActivity.kt:647` / `LocalPhoneProvider.kt:327`: disk I/O + GGUF header checks on UI thread.
- `CodeStudioViewModel.kt`: synchronous `readText()`/`writeText()` (up to 1.5 MB) on UI thread; `SyntaxHighlighter.kt:86`: recompiles all regexes per keystroke up to 120 KB; `TerminalSession.kt`: `ProcessBuilder.start()` & `/proc` scan on UI thread.
- `JarvisVoiceInteractionSession.kt:94-112`: bitmap scaling + JPEG compression on main thread.
- `JarvisApp.kt:191`: queries up to 200 contacts on every cold start solely to log a count.
- `BrainMemoryLogger.kt:38`: file I/O in `init {}` on main thread; `AppPreferences.kt`: synchronous `.commit()` on profile writes; `ChatRepository.kt:167`: synchronous `gson.toJson()` under `@Synchronized`.
- `orb.html:67-69,81-83`: parses 3 loader scripts **twice** (136 KB redundant); `mora_character.html:37`: synchronous 3.65 MB `mora_clips.js` in `<head>`.
- `GodsEyeActivity.kt:1219`: zero OpenSky response cache (4 credits per global `/states/all` call vs ~4,000/day budget!).

## 5. Build Time Bottlenecks
- `gradle.properties:13-16`: `org.gradle.parallel=false`, `org.gradle.caching=false`, `kotlin.incremental=false`, `kapt.incremental.apt=false` (explains 4–15 min build times noted in `claude.work`!).
