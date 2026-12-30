# Bugs and Errors — Master Consolidated Registry

All **confirmed** defects and **strongly suspected** bugs discovered across `app/`, `companion/`, `gods-eye-view-main/`, and build/native configs are assigned stable IDs here. Security vulnerabilities are cross-referenced with [`SECURITY_AUDIT.md`](SECURITY_AUDIT.md) (`SEC-xxx`). **Zero application files were modified.**

## Summary Counts (De-duplicated Master Registry)
- **CRITICAL:** 15 (`BUG-001`–`BUG-003` + `SEC-001`–`SEC-012` cross-listed; see severity summary in [`FINAL_AUDIT_SUMMARY.md`](FINAL_AUDIT_SUMMARY.md))
- **HIGH (Functional/Reliability Bugs):** 21 (`BUG-004`–`BUG-024`)
- **MEDIUM (Functional/Concurrency/Resource Bugs):** 20 (`BUG-025`–`BUG-044`)
- **LOW (Minor Bugs / Code Defects):** 14 (`BUG-045`–`BUG-058`)
- *Security defects (`SEC-001`–`SEC-028`) are documented in full in [`SECURITY_AUDIT.md`](SECURITY_AUDIT.md).*

---

## 1. CRITICAL Bugs

### `BUG-001` — `MultiModelAiRouter` passes `maxTokens = 2048` into `n_ctx = 2048` (Always Rejects Prompts)
- **Severity:** CRITICAL | **Category:** AI Inference / Native Bridge | **Confidence:** Confirmed
- **Location:** `app/src/main/java/com/jarvis/assistant/ai/MultiModelAiRouter.kt:82,646`; `app/src/main/java/com/jarvis/brain/LocalLlamaEngine.kt:23,25,103-104`; `app/src/main/cpp/llama_jni.cpp:91-94`
- **Symbol:** `callOnDeviceLocal()`, `nativeGenerate()`
- **Expected vs Actual:** `n_ctx` must exceed `promptTokens + maxTokens`. Instead `execute()` defaults `maxTokens = 2048` and passes it into `LocalLlamaEngine.Config` (leaving `contextSize = 2048`). `llama_jni.cpp:91` evaluates `(int)toks.size() + 2048 > 2048`, **always true** for every non-empty prompt.
- **Impact:** Unconditionally returns `""` on `MultiModelAiRouter` local mode AND poisons singleton `LocalLlamaEngine.config`, breaking subsequent `LocalAiEngine` calls and triggering dual-engine fallback (`LocalPhoneProvider` / `libjllama.so`) risking OOM.
- **Fix:** Cap `maxTokens` (e.g. `<= 512` or `< contextSize / 2`) and pass `maxTokens`/`temperature` per generate call rather than mutating singleton config.

### `BUG-002` — Missing R8/ProGuard `-keep` Rule for `com.jarvis.brain.LlamaNative`
- **Severity:** CRITICAL | **Category:** Build / Release / JNI | **Confidence:** Confirmed
- **Location:** `app/build.gradle.kts:69`; `app/proguard-rules.pro:1-44`; `app/src/main/java/com/jarvis/brain/LlamaNative.kt:4-13`
- **Symbol:** `LlamaNative` (`nativeLoad`, `nativeGenerate`, `nativeCancel`, `nativeFree`)
- **Expected vs Actual:** `release` enables `isMinifyEnabled = true` and `proguard-rules.pro` sets `-repackageclasses 'jarvis'`, yet has **zero** `-keep` rule for `com.jarvis.brain.LlamaNative`. (Same gap exists for `WhisperLibKt`, tracked as `BUG-045`.)
- **Impact:** Guaranteed `UnsatisfiedLinkError` crash in release builds invoking local `llama.cpp` JNI.
- **Fix:** Add `-keep class com.jarvis.brain.LlamaNative { native <methods>; }`.

### `BUG-003` — Use-After-Free (`SIGSEGV`) Between `LocalLlamaEngine.cancel()` and `nativeFree()`
- **Severity:** CRITICAL | **Category:** Concurrency / Native Memory Safety | **Confidence:** Confirmed
- **Location:** `app/src/main/java/com/jarvis/brain/LocalLlamaEngine.kt:35,140,149-155`; `app/src/main/cpp/llama_jni.cpp:132-148`
- **Symbol:** `cancel()`, `unloadLocked()`, `nativeCancel()`, `nativeFree()`
- **Expected vs Actual:** `cancel()` reads `@Volatile handle` without holding `mutex` and calls `nativeCancel(handle)` (`e->cancel = true`). Concurrently `unloadLocked()` calls `nativeFree(handle)`, which releases `e->lock` and calls `delete e;`.
- **Impact:** Native heap corruption / `SIGSEGV` during cancel + unload/reload/`onTrimMemory`.
- **Fix:** Maintain a mutex-guarded handle table (`std::shared_ptr<Engine>`) in `llama_jni.cpp` and synchronize handle clearing in Kotlin.

---

## 2. HIGH Bugs

### `BUG-004` — `HermesAgentProvider` Double-Executes Every Tool Call
- **Severity:** HIGH | **Category:** AI Agent Logic | **Confidence:** Confirmed
- **Location:** `app/src/main/java/com/jarvis/assistant/ai/provider/HermesAgentProvider.kt:106-108,116-121`; `app/src/main/java/com/jarvis/assistant/ai/provider/LocalPhoneProvider.kt:482-483`
- **Expected vs Actual:** `LocalPhoneProvider` executes detected tools immediately (L483) and emits `toolCallDetected` (L482); `HermesAgentProvider` captures it and dispatches it **a second time** (L121).
- **Impact:** Duplicate SMS/WhatsApp/alarm/hardware mutations in Hermes mode.
- **Fix:** Add `executeTools: Boolean` flag to `LocalPhoneProvider.streamResponse()` or drop second dispatch.

### `BUG-005` — `AiBrainService.delegate(KEY_HERMES)` Always Returns Empty
- **Severity:** HIGH | **Category:** AI Routing | **Confidence:** Confirmed
- **Location:** `app/src/main/java/com/jarvis/assistant/ai/router/AiBrainService.kt:200-210`; `HermesAgentProvider.kt:146`
- **Expected vs Actual:** Collects `.last().token`, but `HermesAgentProvider` always ends with `emit(AiStreamChunk(token = "", isComplete = true))`.
- **Impact:** Delegating to Hermes always returns `"[Hermes Agent]\n"`.
- **Fix:** Accumulate all non-empty `chunk.token` values.

### `BUG-006` — `JarvisThreadManager` Permanently Poisons Device Tier to `"low"` (2048 ctx)
- **Severity:** HIGH | **Category:** Performance / Config | **Confidence:** Confirmed
- **Location:** `app/src/main/java/com/jarvis/assistant/ai/local/LocalAiConfig.kt:12-13`; `JarvisThreadManager.kt:74-105`; `LocalPhoneProvider.kt:87`
- **Expected vs Actual:** First default `LocalAiConfig()` invokes `JarvisThreadManager` with `context = null`, clamps heap×3 to `2 GB`, and **permanently caches** `cachedRamGb = 2` / `cachedTier = "low"`.
- **Impact:** 8–12 GB flagship phones locked to low tier (2048 ctx, max 4 threads).
- **Fix:** Never cache fallback values computed with `context == null`; initialize in `JarvisApp.onCreate()`.

### `BUG-007` — Independent Engine Switches (`isGeminiEnabled` / `isOllamaEnabled` / `isLocalBrainEnabled`) Violated
- **Severity:** HIGH | **Category:** Sovereign AI Architecture / Logic | **Confidence:** Confirmed
- **Location:** `ModelRouter.kt:138,157,186,191,250,271,284,321,339,348,352-389`; `AiTextSynthesizer.kt:70-93`; `MultiModelAiRouter.kt:116-123,152-168,207-227`
- **Expected vs Actual:** `ModelRouter.kt:138` reads `isLocalBrainEnabled` into an unused var and ignores `isOllamaEnabled`; `AiTextSynthesizer` legacy cascade calls Gemini/OpenAI/Ollama ignoring switches; `executeAllModelsTogether` ignores switches; `executeSingleModel` falls back to local even when OFF.
- **Impact:** Forced cloud API calls even after user turned Gemini OFF (violates `AGENTS.md §3`).
- **Fix:** Enforce all 3 switches uniformly at every routing/fallback entry point.

### `BUG-008` — RAG, Self-Learning, MUSE & Hermes Prompts Silently Stripped Before On-Device Inference
- **Severity:** HIGH | **Category:** AI Pipeline | **Confidence:** Confirmed
- **Location:** `LocalPhoneProvider.kt:690-694`; `LocalAiEngine.kt:127,155-159`; `HermesAgentProvider.kt:82,97`
- **Expected vs Actual:** Drops any `systemPrompt` with `length > 500 || contains("<tools>")` (or `> 300` for `LocalLlamaEngine`) and omits `memoryContext`/`chatHistory`.
- **Impact:** Offline RAG, learned corrections, habits, MUSE, and Hermes tool schemas are silently discarded.
- **Fix:** Separate cloud `PromptGenerator` bloat from on-device instructions and budget-truncate cleanly.

### `BUG-009` — Multiple Native JNI Safety Defects in `llama_jni.cpp` & `whisper/jni.c`
- **Severity:** HIGH | **Category:** Native C/C++ / Crash Risk | **Confidence:** Confirmed
- **Location:** `app/src/main/cpp/llama_jni.cpp:26-32,35-44,60-63,80,88-91,106-107,117-122,128`; `app/src/main/cpp/whisper/jni.c:42-43,63,73,99-102,110-115,134-135,149,156-157,164,171`
- **Defects:** Unchecked `GetStringUTFChars` / `GetFloatArrayElements` / `ctx_ptr` / `AAssetManager_fromJava`; unchecked `llama_tokenize` `n <= 0` (huge `size_t` abort); unchecked `llama_sampler_init_grammar` `nullptr`; `NewStringUTF` fed raw 4-byte UTF-8 emojis (Modified UTF-8 CheckJNI abort); `valid_utf8_prefix` misses continuation-byte checks; fixed `buf[256]` drops long token pieces; no `try/catch` across JNI boundary; `e->cancel = false` resets queued cancel; `jni.c:115` calls `ReleaseStringUTFChars` even if `lang_java == NULL`; `jni.c:156` lacks segment index bounds check.
- **Fix:** Null-check all JNI/llama/whisper pointers, guard `n <= 0`/`maxTokens <= 0`, catch `std::exception`, return `jbyteArray` UTF-8 or convert to Modified UTF-8, resize token piece buffer dynamically.

### `BUG-010` — Uninterruptible Blocking JNI Timeout & Main-Thread `runBlocking` ANRs
- **Severity:** HIGH | **Category:** Concurrency / ANR | **Confidence:** Confirmed
- **Location:** `JarvisBrainService.kt:89-92,148`; `JarvisBrainReceiver.kt:29-92`; `JarvisToolDispatcher.kt:2680`
- **Expected vs Actual:** `withTimeoutOrNull(20_000)` cannot interrupt synchronous JNI `nativeGenerate`; `JarvisBrainService.onDestroy()` calls `runBlocking { engine.unload() }` on main thread; `JarvisBrainReceiver` runs 4–20 s load+inference inside `goAsync()` (ANR >10 s); `getAvailableToolSchemas` calls `runBlocking`.
- **Fix:** Cancel native generation via an independent timer coroutine; unload asynchronously; delegate receiver work to a Service/WorkManager; make schema fetch `suspend`.

### `BUG-011` — Overly Greedy Regexes Hijack Q&A into Phone Calls / Panels / Notes
- **Severity:** HIGH | **Category:** Logic / NLP | **Confidence:** Confirmed
- **Location:** `CommandParser.kt:44,57,60,77-82,86,91,96,103`; `OfflineVoiceConversationEngine.kt:454,476,495,514`; `ModelRouter.kt:124`
- **Evidence:** `"what is a phone call in java"` triggers `ACTION_CALL` (`tel:in java`); `"is wifi working"` launches panel; `"note that earth is round"` appends to notes; `"play store kholo"` triggers media play before `open_app`; `"alarm 12 am"` sets hour `12` (noon); runs even in `CHATGPT`/`GEMINI_LIVE` mode.
- **Fix:** Anchor regexes to imperatives, exclude question prefixes, fix `12 am -> 0`, reorder `open_app` before bare `play`.

### `BUG-012` — Unsafe Contact/App/Torch Resolution in `ActionExecutor`
- **Severity:** HIGH | **Category:** Logic / Safety | **Confidence:** Confirmed
- **Location:** `app/src/main/java/com/jarvis/brain/ActionExecutor.kt:51-70,81,100-103,126`
- **Evidence:** Blank contact matches `LIKE '%%'` (calls first phonebook entry!); `openApp()` `minByOrNull` has no max distance threshold (`distance()` returns `0` for any substring like `"a"`); unconditionally prepends `"91"` to 10-digit numbers; `cameraIdList.first()` ignores `FLASH_INFO_AVAILABLE`.
- **Fix:** Validate non-blank + disambiguate contacts; enforce Levenshtein threshold; locale-aware country code; check `FLASH_INFO_AVAILABLE`.

### `BUG-013` — Grammar Specialization Flaws (`GRAMMAR_ANSWER_ONLY` vs Hardcoded `GRAMMAR`)
- **Severity:** HIGH | **Category:** AI Pipeline | **Confidence:** Confirmed
- **Location:** `IntentPrompt.kt:84-103`; `JarvisBrainService.kt:90`; `MultiModelAiRouter.kt:651`
- **Evidence:** `isQuestionOrQuery()` blocks polite imperatives (`"can you turn on torch"`, `"create a note..."`) via `GRAMMAR_ANSWER_ONLY`, while `JarvisBrainService` and `MultiModelAiRouter` still hardcode `IntentPrompt.GRAMMAR`.
- **Fix:** Use `grammarFor()` everywhere and refine question detection.

### `BUG-014` — Android 14–16 (`targetSdk = 36`) Foreground Service Crash Paths in `JarvisConversationService`
- **Severity:** HIGH | **Category:** Platform Compatibility / Reliability | **Confidence:** Confirmed
- **Location:** `app/src/main/AndroidManifest.xml:245-249`; `JarvisConversationService.kt:717-747,781-788,807-818,4516-4525`
- **Evidence:** Calls `stopSelf()` before `startForeground()` on untrusted release check (`ForegroundServiceDidNotStartInTimeException`); calls `ensureMicrophoneForegroundService()` before `RECORD_AUDIO` check and on `ACTION_STOP_ALL`; fallback calls `startForeground()` without type (swallowing `MissingForegroundServiceTypeException`!); invokes FGS from `onTaskRemoved()` (background start crash on API 34–36).
- **Fix:** Validate `RECORD_AUDIO` & `MediaProjection` before FGS types; handle `ACTION_STOP_ALL` safely; stop swallowing `MissingForegroundServiceTypeException`; remove background `startForeground` from `onTaskRemoved`.

### `BUG-015` — Infinite 500ms WebSocket Reconnect Loop & Stale Callback Race (`GeminiLiveWebSocket`)
- **Severity:** HIGH | **Category:** Network / Reliability / Loops | **Confidence:** Confirmed
- **Location:** `app/src/main/java/com/jarvis/assistant/network/GeminiLiveWebSocket.kt:121-212,2146-2179`
- **Evidence:** Hardcoded `delay(500)` forever even on `429`/`RESOURCE_EXHAUSTED`; callbacks lack `ws !== webSocket` identity check; `disconnect()` fails to reset `isSetupComplete.set(false)`.
- **Fix:** Exponential backoff + jitter + max retry cap; socket identity guard; reset `isSetupComplete`.

### `BUG-016` — Systemic OkHttp `Response` / Connection Pool Leaks (50+ Call Sites)
- **Severity:** HIGH | **Category:** Resource Leak | **Confidence:** Confirmed
- **Location:** `RealLifeDataHub.kt:126,175,317,365,417,438,531,554,681,729`; `PlanetaryApiRegistry.kt:622-627`; `LocalHostLlmClient.kt:191-199`; `ChatGptClient.kt:72-88`; `GodsEyeActivity.kt` (28 sites); `GodsEyeApiHub.kt` (20 sites); `GodsEyeMcpClient.kt` (8 sites); `GodsEyeStandaloneApi.kt:183,281`; `GitHubDevManager.kt:46,68`; `WebhookDispatcher.kt:59`; `CompanionApiClient.kt` (`HttpURLConnection`)
- **Impact:** Socket/FD exhaustion, hangs, and connection pool starvation during extended sessions.
- **Fix:** Wrap every `execute()` in `.use { resp -> ... }` and cap body reads.

### `BUG-017` — `GodsEyeApiHub.handleProxyRequest()` Shadows 12 Hardened Routes (Fake Data + Broken JSON + Regression)
- **Severity:** HIGH | **Category:** Routing / Data Integrity | **Confidence:** Confirmed
- **Location:** `GodsEyeActivity.kt:1061-1064` shadowing `L1144-1929` via `GodsEyeApiHub.kt:137-208,221-715`
- **Defects:** Drops OpenSky OAuth2 on `/api/flights/track` (+ JSON injection), fabricates 180-point fake military loops (`adsb-lol-reconstructed`), serves fake space launches (claims `count: 3` with 2 objects), serves fake weather (`22.0°C` HTTP 200), emits syntax-invalid transit JSON (`"fetchedAt":,`), drops `geom` on military installations, spawns raw threads for radio clicks.
- **Fix:** Consolidate into a single routing table and delete fake HTTP 200 fallbacks.

### `BUG-018` — `GodsEyeAisStream` Zero-Backoff Reconnect, Missing Socket Guard, `statics` Leak & O(N log N) Prune
- **Severity:** HIGH | **Category:** Reliability / Memory / CPU | **Confidence:** Confirmed
- **Location:** `app/src/main/java/com/jarvis/assistant/ui/godseye/GodsEyeAisStream.kt:100,109-129,132-180,222-230,261,275-291`
- **Evidence:** `onClosed()` doesn't increment `failureCount` (infinite zero-backoff reconnects); callbacks miss `socket === webSocket` guard; `lastMessageAt == 0L` silent-from-connect socket never recycles; `statics` never pruned on TTL; `prune()` sorts 6,000 items on every incoming frame; `Vessel` fields non-volatile; `apiKey.hashCode()` fingerprint collision risk.
- **Fix:** Add generation ID, backoff on `onClosed`, `connectedAt` silence timeout, SHA-256 fingerprint, TTL prune `statics`, throttle `prune()`, immutable `Vessel`.

### `BUG-019` — `LocalModelManager` Singleton Bound to Fragment `viewLifecycleOwner.lifecycleScope`
- **Severity:** HIGH | **Category:** Lifecycle / Reliability | **Confidence:** Confirmed
- **Location:** `HomeFragment.kt:1699`; `LocalModelManager.kt:84-88` (same pattern in `SubAgentsBottomSheet.kt:56` for `HermesAgentProvider`)
- **Impact:** Destroying `HomeFragment`'s view permanently cancels `LocalModelManager`'s process-wide scope, killing model downloads.
- **Fix:** Use an application-lifetime `SupervisorJob() + Dispatchers.IO` scope inside singletons.

### `BUG-020` — `HomeFragment` Never Destroys `orbWebView` + `ChatFragment` Leaks Duplicate Listeners on Every Resume
- **Severity:** HIGH | **Category:** Memory Leak / UI | **Confidence:** Confirmed
- **Location:** `HomeFragment.kt:411-413,1388-1394`; `ChatFragment.kt:267-306,354-393,1074-1113,1125-1164`
- **Evidence:** `HomeFragment.onDestroyView()` skips `removeJavascriptInterface`/`destroy()` and passes Activity context to `Jarvis3DModelBridge`. `ChatFragment` copy-pastes 40-line listener registration 4 times; every resume/tab switch leaks **+2 `TextWatcher`s and +2 `OnLayoutChangeListener`s**; `postDelayed(..., 120)` omits `_binding != null`.
- **Fix:** Destroy WebView + use `applicationContext`; register `ChatFragment` listeners once in `onViewCreated`.

### `BUG-021` — `PocketTtsWrapper` Reports `isReady() == true` With Zero Loaded Models + Native UAF Race
- **Severity:** HIGH | **Category:** Voice / Native | **Confidence:** Confirmed
- **Location:** `PocketTtsWrapper.kt:104-148,168-222,243-256`; `PocketTtsNative.java:28-62`
- **Evidence:** Never calls `nativeGraphFrom*`, `nativeTokenizerFrom*`, `nativeVoiceFrom*`, `nativeSetVoice`, or `nativePrime`; **0 `.onnx` files** exist in `app/src/main/`; ignores `configure`/`markReady` return codes; `synthesize()`/`stop()` unsynchronized against `@Synchronized close()`.
- **Fix:** Wire full staging + return-code checks or return failure from `initialize()`; guard native handle with `ReentrantReadWriteLock`/mutex.

### `BUG-022` — `AudioRecorder` Infinite Recovery Loop & `AudioPlayer` / `EdgeTtsSpeaker` Lifecycle Races
- **Severity:** HIGH | **Category:** Audio / Concurrency / Loops | **Confidence:** Confirmed
- **Location:** `AudioRecorder.kt:41,100-173,176-205`; `AudioPlayer.kt:78-117,179-230`; `EdgeTtsSpeaker.kt:96-115,161-194`
- **Evidence:** `AudioRecorder` releases `currentRecord` without nulling it → unbounded ~1.4 s infinite loop + lost AEC/NS/AGC + `start()` check-then-act + `analyzeFrequency()` runs while muted. `AudioPlayer.release()` doesn't `join()` playback thread → can allocate a new leaked `AudioTrack` after release. `EdgeTtsSpeaker` assigns `playback` after blocking `prepare()` + double-release race on `MediaPlayer`.
- **Fix:** `compareAndSet`, null `currentRecord`, retry cap + re-attach effects; join playback thread; guard `MediaPlayer.release()` with `AtomicBoolean` and check `generation` before `start()`.

### `BUG-023` — `JarvisToolDispatcher`: `isSuccess` Stuck `true` on 14+ Failure Paths & Global Mutex DoS
- **Severity:** HIGH | **Category:** Tool Execution / Reliability | **Confidence:** Confirmed
- **Location:** `JarvisToolDispatcher.kt:165,319,385,685-696,738,755-756,854-872,911,969,999,1029-1030,1231-1235,1274,1282,1291-1299,1378,1423-1430,1450,1548,1629`
- **Evidence:** Local `val success` shadows outer `isSuccess` or branches never set `isSuccess = false`, breaking `ToolLoopGuard` failure counts & `SelfHealingAgent`. `executionMutex` is held across network calls and uncapped `control_smart_home` `delay(delaySec * 1000L)`. `open_app`/`scroll_screen`/`search_in_chrome`/`get_smart_home_devices` report false success.
- **Fix:** Derive `isSuccess` from `resultJson.optBoolean("success", isSuccess)`; cap `delay_sec` and release mutex before delaying.

### `BUG-024` — `UniversalAppExecutor` Search-Wipe Bug, Blind Auto-Delete & `VoiceAssistantService` `StartNewChat` Deletes History
- **Severity:** HIGH | **Category:** Data Loss / Automation | **Confidence:** Confirmed
- **Location:** `UniversalAppExecutor.kt:264,302-376,533-535`; `VoiceAssistantService.kt:1085-1088`
- **Evidence:** `service.typeText("\n")` calls `ACTION_SET_TEXT` overwriting the search query with `"\n"`. `executeDeleteAction` blindly taps menu→delete→confirm with no confirmation. `VoiceCommand.StartNewChat` executes `chatManager.deleteConversation(it.id)` — permanently deleting active chat history!
- **Fix:** Use `ACTION_IME_ENTER` or search button; require confirmation on delete; create new conversation on `StartNewChat`.

*(Also HIGH: `SpeechNumbers.int()` `ArrayIndexOutOfBoundsException` ≥10¹⁵ & `Long.MIN_VALUE` `StackOverflowError` at `SpeechNumbers.kt:19,24-54`; `EnglishTtsNormalizer.kt:202`; `JarvisAccessibilityService` dual polling/event gesture spam & silent downgrade from `"Delete for everyone"` to `"Delete for me"` at `L1051-1060`; `WhisperContext.finalize()` UAF/executor leak at `WhisperContext.kt:47-52,84-93`; `gods-eye-view-main/build/` missing breaking Vite server — tracked in `BUG-025`–`BUG-058` / `BUILD_RELEASE_DEPLOYMENT_AUDIT.md`.)*

---

## 3. MEDIUM Bugs (Condensed Master Table — Full Evidence in Sub-Reports)

| ID | File:Line | Symbol | Issue | Confidence |
|---|---|---|---|---|
| `BUG-025` | `SpeechNumbers.kt:19,24-54`; `EnglishTtsNormalizer.kt:202` | `int()` / `intToWords()` | Unchecked `SCALES[i]` throws `ArrayIndexOutOfBoundsException` for ≥10¹⁵; `-Long.MIN_VALUE` causes `StackOverflowError` | Confirmed |
| `BUG-026` | `JarvisAccessibilityService.kt:291-297,315-321,513-557,612-682,1051-1060,1476-1487` | A11y WhatsApp/YT handlers | Event+polling double-taps, clicks `android:id/button1` + call in same tick, types into random blank `EditText`, silently downgrades `"Delete for everyone"` → `"Delete for me"`, ignores `clickAt()` return | Confirmed |
| `BUG-027` | `WhisperContext.kt:47-52,84-93` | `release()` / `finalize()` | Non-volatile `ptr`, `finalize()` calls `whisperFree` unsynchronized (double-free/UAF), `ExecutorService` never shut down | Confirmed |
| `BUG-028` | `assets/maya_character.html:1542-1565`; `CustomizationStudioActivity.kt:105,718` | `window.JarvisOrb` | Missing `clearCustom3DModel` causes `TypeError` crash when Maya HTML is loaded in Studio preview | Confirmed |
| `BUG-029` | `GeminiLiveWebSocket.kt:63-72`; `JarvisConversationService.kt:362-366` | Tool-call dedupe sets | Unsynchronized `accessOrder=true` `LinkedHashMap` sets across OkHttp/Main/IO threads (`ConcurrentModificationException`/infinite loop) | Confirmed |
| `BUG-030` | `JarvisConversationService.kt:294,1107,1247,1270,1281-1284` | `currentTurn*Text`, `onTurnCompleted` | Unsynchronized `StringBuilder` across threads; `hasSpeechInCurrentUtterance` cleared at L1270 *before* being read at L1281 | Confirmed |
| `BUG-031` | `MemoryDatabase.kt:8,26`; `MemoryRepository.kt:204-213,262-291`; `MemoryManager.kt:163-199,467,742-752` | Room / Repo / Manager | Destructive migration enabled, cross-table deletes/updates outside `@Transaction` & `graphMutex`, substring `deleteMemoriesByKeyword("birthday")` wipes unrelated memories, non-atomic counters | Confirmed |
| `BUG-032` | `GodsEyeActivity.kt:309-313,2583-2590`; `GodsEyeApiHub.kt:51,306` | `cctvMediaCache`, caches | `body?.bytes()` buffered before 10 MB check; 150×10 MB = **up to 1.5 GB RAM OOM**; unbounded `responseCache` / `militaryContactsCache` | Confirmed |
| `BUG-033` | `GodsEyeActivity.kt:1321,1576,1601,1736,1818,2095` | Proxy handlers | TomTom missing `/relative/` segment + `dailyCount=0`; Mapillary `/instances/` likely broken path; `"alt_baro":"ground"` becomes 9,000 m flying aircraft; terrain returns fake `0.0` | Confirmed (Mapillary live 404 Suspected) |
| `BUG-034` | `DynamicScriptExecutor.kt:70,72,103,150-156,166-168,175-190` | `httpGet`, `executeShell`, `executeJavaScript` | Calls `disconnect()` before `responseCode`; null `errorStream` NPE; `workingDir.mkdirs()` missing; stale cached `.sh`; `waitFor()` blocks timeout + pipe deadlock; parse fail returns `isSuccess=true` | Confirmed |
| `BUG-035` | `MacroEngine.kt:33,67,78,96,121-125,204-231` | `executeStep`, `typeText` | `lastExtractedText` never assigned (breaks ChatGPT/Gemini macros!); unfocused `EditText` beats focused; `typeText` always `true`; uncapped waits | Confirmed |
| `BUG-036` | `WhatsAppAssistant.kt:90-109,162-168,248-280`; `ContactResolver.kt:138-139` | Disambiguation / triggers | Hardcoded `+91`; falls back to `firstOrNull()` wrong recipient + `"Hello"`; arms global A11y triggers before launch; ignores `startActivitySafely()` | Confirmed |
| `BUG-037` | `SmartHomeManager.kt:55-57,95-96,174,206,211` | `controlDevice`, `testConnection` | `target.contains("all")` hits `"hall"`, `"wall"`, `"small"`; `http://` Bearer token; fake webhook `testConnection()` | Confirmed |
| `BUG-038` | `ScreenCaptureManager.kt:75-157,201-218,249-293`; `JarvisAccessibilityService.kt:153` | Capture / Executors | Unsynchronized start/stop leaks `MediaProjection`; compresses `cleanBitmap` outside lock (UAF recycle); leaks `newSingleThreadExecutor()` per screenshot | Confirmed |
| `BUG-039` | `HomeFragment.kt:153-160`; `SettingsFragment.kt:170-199,332,839-857`; `CustomizationStudioActivity.kt:179-185,535-558,1244-1298` | UI state sync | Resets `"orb"`/`"ai_girl"` to `"mora_cyber"`; `btnDownloadLlama` lies `"Loaded & ready (809 MB)"`; Studio tabs mutate state on browse; Reset misses 8 prefs; leaked download collector | Confirmed |
| `BUG-040` | `LocalModelManager.kt:262-280,441-450,524-527,745-755`; `ModelDownloadWorker.kt:110` | Download races | Unsynchronized `persistCustomModels`; `deleteModel` skips `.download.tmp`; micro-window cancelling active job; `Worker` returns `success` when yielding | Confirmed |
| `BUG-041` | `RetryPolicy.kt:24,36`; `LocalAiEngine.kt:143,172,179`; `CloudUsageMeter.kt:146-155,336-350,515` | Cancellation / State | Swallow `CancellationException`; `LocalAiEngine` stays `Ready` after error; `CloudUsageMeter.clear()` skips `_stats`/`saveJob`, UTC vs local midnight bug | Confirmed |
| `BUG-042` | `EngineCrashGuard.kt:42`; `TextEmbeddingEngine.kt:105`; `BrainMemoryLogger.kt:26`; `OfflineVoiceConversationEngine.kt:716`; `HabitPatternProfiler.kt:41`; `UserCorrectionTracker.kt:105` | Thread safety / math | Unsynchronized `HashMap`/`mutableMapOf`/`recentTurns`; `abs(Int.MIN_VALUE)` negative index crash; per-instance logger mutex | Confirmed |
| `BUG-043` | `BrainSettings.kt:170`; `HubActivity.kt:255-258`; `PcHubClient.kt:169-184`; `MayaHomeController.kt:50`; `ReminderNotifications.kt:34` | Maya/AndroLLM bugs | Identical `if/else` branches override preset base URL; `HubActivity` clobbers `host:port`; stale WS callbacks; unsynced `HashMap`; colliding alarm requestCodes | Confirmed |
| `BUG-044` | `PocketTtsEngine.kt:48-54,174-273`; `AudioPlayer.kt:24,124,212`; `HeadsetAudioRouter.kt:101-118,199-200`; `VoskModelManager.kt:94-104`; `JarvisSoundEffects.kt:36-71` | Audio/TTS | Missing `SupervisorJob`, clobbered utterance listener, `AudioTrack` leak, unbounded queue, premature `onPlaybackStateChanged(false)`, forces `isSpeakerphoneOn=true` on `stop()`, swallows Vosk copy errors | Confirmed |

---

## 4. LOW Bugs (14 Master Items)

| ID | Location | Issue |
|---|---|---|
| `BUG-045` | `app/proguard-rules.pro:31,40-43` | No explicit `-keep` for `WhisperLibKt` (Suspected — depends on default AGP rules for `native <methods>`). |
| `BUG-046` | `app/src/main/assets/orb.html:2345-2396,2814-2816,2918-2920` | Double-fires `triggerTouchReaction()` per tap; OBJ/STL stream loaders lack error callbacks; `fbx` missing in stream loader. |
| `BUG-047` | `app/src/main/assets/mora_character.html:479-481,854-858,1384` | Duplicate `nod` branch; `?elbow=abc` injects `NaN` quaternions; `handleLongPress` skips `lastAnnoyAt`. |
| `BUG-048` | `app/src/main/assets/overlay-toys/custom_3d.html:228-234` | Zero-dimension `rect.width/height` division yields `NaN` rotations. |
| `BUG-049` | `HandsFreeActivity.kt:57,64,76`; `ApiConnectionActivity.kt:231-239`; `MainActivity.kt:148,225,299`; `ChatFragment.kt:996` | GitHub typo `tiwwtiroshan121`, Telegram→GitHub, Instagram→mailto; `btnFillWifi` copies `btnFillAdb`; mojibake `â€¦`; `onNewIntent` drops `TAB_ANDROLLM`; Chat subtitle hardcoded `"Online"`. |
| `BUG-050` | `Jarvis3DModelBridge.kt:133`; `BypassIdeActivity.kt:162-179,208,425`; `CustomAvatarHelper.kt:487-498,534` | `getModelChunk` omits `mora_cyber`; `BypassIde` missing `PROVIDER_ONDEVICE_LOCAL` & `% 4` on 3-item list; unclosed `FileOutputStream` & `printStackTrace()`. |
| `BUG-051` | `EnglishTtsNormalizer.kt:173-179`; `AbbreviationNormalizer.kt:17,31-34`; `AbbreviationDictionary.kt:31`; `EmojiDictionary.kt:157-158`; `CurrencyNormalizer.kt:58`; `DateTimeNormalizer.kt:19,59`; `NumberNormalizer.kt:20`; `EmojiSymbolNormalizer.kt:21` | Double-`s` (`"llamas s"`), spells out ALL-CAPS words, `"LLM"`→`"e l l m"`, **wrong flags (`🇷🇸`→Saudi Arabia, `🇧🇹`→Botswana)**, INR `"cents"`, year 2000 `"zero"`, MM/DD assumption, `"MIX"`/`"CD"` as Roman numerals, strips `-` from negative numbers. |
| `BUG-052` | `JarvisReminderReceiver.kt:21-58`; `JarvisDrivingModeManager.kt:44,66,79-80`; `JarvisRecognitionService.kt:34,47-112,159-171` | Missing `goAsync()` for reminder TTS; deprecated `onError(String?)` only; stale recognizer callbacks & off-main destroy. |
| `BUG-053` | `OfflineBrainDebugReceiver.kt:26-74`; `GeminiTestReceiver.kt:28-56` | Missing `goAsync()`; concurrent race on global `router.currentMode`; no-op `.replace("\n", "\n")`. |
| `BUG-054` | `CommandParser.kt:23,31`; `AcademicKnowledgeVault.kt:175`; `ModelFamily.kt:217-226`; `JarvisConversationService.kt:2902-2908,3323` | `"10 by 2"` treated as division; broad science marker match; `phi`/`mistral`/`tinyllama` mapped to ChatML; `handle_phone_call` declines on unknown action; hardcoded `"25 seconds"` timeout text. |
| `BUG-055` | `McpClient.kt:172-186,196-208`; `ChatRepository.kt:102,230`; `JarvisApp.kt:157,169-173,297` | Checks 404 *after* overwriting `sessionId`; `parseSse` returns non-matching `last`; global `lastLiveReply` & ms timestamp race; `JarvisApp` swallows `Throwable` and marks failed hydration ready. |
| `BUG-056` | `GodsEyeBridgeApi.kt:111,506`; `GodsEyeApiHubBottomSheet.kt:296-304`; `jarvis-bridge.js:48,71`; `GodsEyeActivity.kt:1039-1041` | `hudSummary` ignores changed `body` inside 20 s; raw `JSONArray` on Open-Meteo error; Play/Stop label stuck; `jarvis-bridge.js` drops `Request.body`; Termux `:4173` forward drops POST body. |
| `BUG-057` | `LeadCrmManager.kt:55-58`; `MathEvaluator.kt:66-96`; `GestureExecutor.kt:141-161`; `MacroRepository.kt:57,76`; `AppConnectorsManager.kt:204,474`; `YahooFinanceClient.kt:109-123` | Corrupt JSON wiped on next add; recursion depth uncapped; hanging gesture coroutine; blank macro lookup matches all; `ASC LIMIT 100` in `sortOrder`; external connectors un-disableable. |
| `BUG-058` | `companion/server.js:231,258,556,1018,1048`; `assets/spoonknife/index.html:12` | Windows-only `gradlew.bat` & `adb.exe`; `bodyText.length` vs byte length + `ERR_HTTP_HEADERS_SENT`; unref-less `setInterval` blocking event loop; missing `forkit.gif`. |

## 5. Additional Compiler / Static Tool Evidence
- `cppcheck 2.13.0` (`--enable=all --std=c++17`) on `llama_jni.cpp` & `whisper/jni.c`: exit `0`, 0 logic errors detected statically (11 `unusedFunction` style notices for JNI exports expected because `cppcheck` doesn't see JVM callers; note `cppcheck` misses JNI-specific contract bugs like `GetStringUTFChars` null checks & Modified UTF-8).
- `node --check` on `companion/server.js`, `companion/test.js`, 4 `avatar-engine/libs/*.js`, and **97 `gods-eye-view-main/server/` JS/MJS files**: exit `0`, **0 syntax errors**.
- Gradle/Kotlin compilation (`compileDebugKotlin`), R8/ProGuard verification, and Android Lint: **BLOCKED** in this VM (see [`BUILD_RELEASE_DEPLOYMENT_AUDIT.md`](BUILD_RELEASE_DEPLOYMENT_AUDIT.md)).
