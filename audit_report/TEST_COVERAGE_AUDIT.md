# Test Coverage & Real-World Verification Audit

## 1. Executed vs Blocked Tests in This Audit Environment

| Suite / Check | Status | Command / Details | Exit Code / Result |
|---|---|---|---|
| `cppcheck` static C/C++ analysis | **EXECUTED** | `cppcheck --enable=all --std=c++17 ... llama_jni.cpp whisper/` | Exit `0` (0 errors; 11 expected JNI `unusedFunction` notices) |
| Node syntax check (`companion/`) | **EXECUTED** | `node --check companion/server.js && node --check companion/test.js` | Exit `0` (0 errors) |
| Node syntax check (`avatar-engine/libs/`) | **EXECUTED** | `node --check avatar-engine/libs/*.js` (4 files) | Exit `0` (0 errors) |
| Node syntax check (`gods-eye-view-main/server/`) | **EXECUTED** | `node --check` on all 97 `.js`/`.mjs` files | Exit `0` (**97/97 passed**, 0 errors) |
| Android JVM unit tests (`app/src/test/`) | **BLOCKED** | 45 files, **354 `@Test` annotations** (exact count). Not executed: no Gradle cache in `~/.gradle`, hardcoded Windows `org.gradle.java.home`, empty `llama.cpp` submodule, no NDK `26.1.10909125`. | **0 executed / 354 blocked** |
| Android Instrumentation tests (`app/src/androidTest/`) | **GUTTED / BLOCKED** | Only file `PocketTtsEngineTest.kt` is a 1-line comment; zero `androidTestImplementation` deps in `app/build.gradle.kts`. | **0 exist** |
| `companion/test.js` runtime tests | **NOT EXECUTED (Unsafe)** | Mutates production `companion/.companion_data/companion_proposals.json` and requires live `127.0.0.1:8765` server! | **Blocked (side effects)** |
| `gods-eye-view-main` unit tests (`528 *.test.*` files) | **BLOCKED** | `node_modules/` absent + Node `v22.23.5` < required `>=24.14.0`. | **0 executed / 528 files blocked** |
| Physical device / E2E / UI / TalkBack tests | **BLOCKED** | No Android emulator or physical device connected in remote VM. | **0 executed** |

## 2. Classification of All 45 `app/src/test/` Files (5,880 Lines, 354 `@Test`s)

- **Solid pure-logic unit tests (37 files):** `LocalAiConfigTest`, `OfflineBrainOutputGuardTest`, `OfflineToolRouterTest`, `ToolCallParserFailoverTest`, `ToolCallParserTest`, `ExtractionJsonParserTest`, `MemoryHardeningTest`, `MemoryWritePolicyCorrectionTest`, `CompatibilityAnalyzerTest`, `RuntimeRegistryTest`, `ProtocolCommandPhrasesTest`, `DeviceStatusFormatTest`, `DeviceToolMessagesTest`, `DeviceToolSchemasTest`, `DynamicToolEngineTest`, `MayaFeaturesTest`, `ScheduledTaskFormatTest`, `BrainJsonTest`, `DeepgramJsonTest`, `OpenRouterAutoPickTest`, `ConnectorPureHelpersTest`, `HubPureLogicTest`, `PollinationsUrlTest`, `ReelGuidanceTest`, `SentMessageLogTest`, `TimerParsingTest`, `ChatGptImporterTest`, `ScreenElementFormatTest`, `ToolFinderTest`, `VerbParserTest`, `WatchCodecTest`, `MayaPaletteTest`, `McpRemoteToolDefTest`, `ChatHistoryTrimmerTest`, `WakeWordThresholdsTest`, plus mock-only `PocketTtsWrapperTest` (masks `BUG-021`!) and proxy-only `AndroMemoryMigrationTest` (does NOT execute SQLite!).
- **Files containing Fake / Trivial / Zero-Value / Misnamed Tests (4 files):**
  1. `Phase2TaskAutomationTest.kt:67-108` — constructs `PersistentTaskRecord` instances and asserts the exact constructor args passed in (never invokes resume logic!).
  2. `Phase2TaskAutomationTest.kt:130-159` — constructs `VerificationResult` instances and asserts constructor args (never invokes `ActionVerifier`!).
  3. `AutomationRepairTest.kt:92-128` — constructs `UniversalExecutionResult(success=false, ...)` and asserts `success == false`.
  4. `GodsEyeMcpClientTest.kt:174-203` — manually builds a `JSONObject` inside the test and asserts its own keys (zero production code called!).
  5. `SkillSystemTest.kt:197-272` — misnamed: `ExtractsCleanMockProjectDetails` only calls `unzipWithSecurityCheck()` and checks 3 files exist.
  6. `SkillBuilderTest.kt:734-864,916-960` — mock HTTP server returns canned responses regardless of request body (and never tests empty string in `ResolvesLatestWhenIdIsLatestOrEmpty`).
- **Flaky / Shared-Mutable-State / Network-Dependent / TZ-Dependent Tests (7 files):**
  - `GodsEyeMcpClientTest.kt:138-171,206-216,256-266,392-415` (hits network with silent `if (success)` pass, assumes loopback offline, raw `Thread` + `Thread.sleep(50)` race, mutates global receipt map).
  - `AgentTaskEngineTest.kt`, `Phase2TaskAutomationTest.kt`, `AutomationRepairTest.kt` (mutate global `AgentTaskEngine`; 2 omit `@After` reset).
  - `MemoryRankerContextTest.kt` (mutates global `MemoryMetaRegistry` — unsafe under parallel tests).
  - `SkillBuilderTest.kt` (mutates global `localProposals`, hardcodes ports `59998`/`65530`, UTF-16 byte-length bug in `MockHttpServer`, leaks `/tmp` dirs).
  - `AutomationRepairTest.kt:28-39` & `MayaMemoryTest.kt:75-76` (JVM default timezone dependent).

## 3. `companion/test.js` Quality Issues
- Importing `./server` immediately triggers disk side effects (`loadPersistedState` + `persistState` at `server.js:345-346`).
- Calls live `http://127.0.0.1:8765/api/generate-proposal` mutating real `companion_proposals.json` (explaining the 29 stale committed proposals!).
- Reload test mutates in-process `pendingProposals` Map rather than testing real restart.
- **0% coverage** of `/api/pair`, `/api/analyze`, `/api/inspect-integration`, `/api/rollback`, `/api/run-validation`, WS `/jarvis` hub, `open_url`, CORS, and symlink escape!

## 4. Critical Missing Test Coverage (Production Modules with 0 Tests)

| Module | File Count | Test Files | Critical Untested Risk |
|---|---:|---:|---|
| `com.jarvis.assistant.security` | 6 | **0** | `AndroidKeyCipher` plaintext fallback, `VoiceGuardGate` no-op, `AppIdentityVerifier` |
| `com.jarvis.assistant.data` | 15 | **0** | `MemoryDatabase` migrations, `AppPreferences` encryption, `BackupManager` secret leaks |
| `com.jarvis.brain` | 8 | **0** | `LocalLlamaEngine` UAF/config bug, `ActionExecutor`, `CommandParser`, `IntentPrompt` |
| `ai/provider/` & `ai/router/` | 10 | **0** | Engine switch enforcement, Hermes double-exec, `AiBrainService` empty return |
| `background/` | 1 | **0** | `JarvisConversationService` FGS, OTP leak, owner voice, prose-to-action |
| `network/` & `connectors/` | 8 | **0** | `GeminiLiveWebSocket` backoff, `RealLifeDataHub` leaks/fakes, `UniversalAppExecutor` |
| `audio/` | 7 | **0** | `AudioRecorder` infinite loop, `AudioPlayer` post-release leak, `OwnerVoiceManager` |
| `voice/` (27 of 29 files) | 29 | **2** | `PocketTtsEngine`, `EdgeTts*`, `SentenceAssembler`, all **19 `normalize/` files** (incl. crashing `SpeechNumbers.int`!) |
| `codestudio/` & `ui/` (150 of 152 files) | 152 | **2** | `PreviewServer` CORS/redirect, `ShellSafety`, `ChatFragment`, `HomeFragment`, `CustomizationStudio` |

## 5. Proposed High-Priority Test Plan (Do NOT Modify App Code Yet)
1. **JNI & Local Brain Contract:** Add C++/GoogleTest or instrumented tests for `llama_jni.cpp` (empty prompt, `maxTokens == n_ctx`, 4-byte emoji UTF-8, invalid grammar, concurrent cancel+free) and `whisper/jni.c` (null `ctx_ptr`, bad index, long lang string).
2. **Engine Switch Isolation Test:** Verify `isGeminiEnabled = false` makes zero HTTP/WS calls across `ModelRouter`, `MultiModelAiRouter`, `AiTextSynthesizer`, and `executeAllModelsTogether`.
3. **Security & Path Traversal Tests:** Test `DynamicScriptExecutor`, `GitHubDevManager`, `TermuxBridge`, `TermuxOutputPager`, `SkillBuilderIntegrationSkill`, `MediaFiles`, `CodeStudioViewModel.openProjectByName`, `GodsEyeActivity` origin checks & HLS/GBFS SSRF blocking, and `BackupManager` export allowlist (assert zero tokens/voiceprints exported!).
4. **Companion Isolated Suite:** Refactor tests behind `createServer({ dataDir: tmpdir, port: 0 })` testing `/api/pair` auth, CORS, `open_url` injection, symlink escape, rollback jail, and WS join-code global rate limit.
5. **Real SQLite Migration Tests:** Restore `androidTestImplementation` (androidx.test + Room testing) to execute `MemoryDatabase` & `AndroMemoryDatabase` migrations on real SQLite.
6. **Voice/Audio Unit Tests:** Add tests for `SpeechNumbers.int(Long.MIN_VALUE)`, `10^15`, `EnglishTtsNormalizer` plurals, `EmojiDictionary` flag/duplicate check, `CurrencyNormalizer` INR/GBP, `PocketTtsWrapper` failing when no models staged, and `AudioRecorder`/`AudioPlayer` lifecycle.
7. **God's Eye Proxy Contract Tests:** Verify `GodsEyeActivity` vs `GodsEyeApiHub` routing has zero shadowed routes, zero fake HTTP 200 fallbacks, valid JSON on all error paths, and OpenSky OAuth2 active on `/api/flights/track`.
