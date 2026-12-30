# Line-by-Line Audit Coverage & Prior-Claim Verification

This report records **exactly** which modules and files were read line-by-line during the 2026-12-29 forensic audit, highlights systemic code-level patterns measured across the repository, and independently verifies claims made in `fix they problem.md`, `gods eye problem.md`, and `claude.work`.

> **Honesty Rule:** No file is claimed to have been read line-by-line unless its full range (`1` to EOF) was inspected. Remaining files (`Pending`) received automated inventory & static pattern scanning only. See [`COMPLETE_FILE_INVENTORY.md`](COMPLETE_FILE_INVENTORY.md) for the exact per-file table.

## 1. Module-by-Module Line-by-Line Inspection Ledger

| Module / Path | Total Files | Read Fully | Partial (`In Progress`) | Pending (Scan Only) | Key Focus Areas Checked |
|---|---:|---:|---:|---:|---|
| `com.jarvis.brain` | 8 | **8 (100%)** | 0 | 0 | JNI contract, mutex/UAF, prompt grammar, regexes, logger |
| `com.jarvis.assistant.ai` | 40 | **40 (100%)** | 0 | 0 | Dual LLM engines, routers, switches, retry, downloads, RAG |
| `com.jarvis.assistant.data` | 15 | **15 (100%)** | 0 | 0 | Room DB/DAO, migrations, preferences/keystore, backups, chat repo |
| `com.jarvis.assistant.security` | 6 | **6 (100%)** | 0 | 0 | `AndroidKeyCipher`, `AppIdentityVerifier`, `SecurityManager`, `VoiceGuard*` |
| `com.jarvis.assistant.core` | 4 | **4 (100%)** | 0 | 0 | Boot/Phone/Reminder receivers, DrivingMode |
| `com.jarvis.assistant.background` | 1 | **1 (100%)** | 0 | 0 | `JarvisConversationService.kt` (4,582 lines — see range caveat below) |
| `com.jarvis.assistant.assistant` | 5 | **5 (100%)** | 0 | 0 | `VoiceInteractionService`, `RecognitionService`, `AssistActivity` |
| `com.jarvis.assistant.network` | 3 | **3 (100%)** | 0 | 0 | `GeminiLiveWebSocket`, `LocalHostLlmClient`, `RealLifeDataHub` |
| `com.jarvis.assistant.mcp` & `termux` | 6 | **6 (100%)** | 0 | 0 | MCP HTTP client, Termux `RUN_COMMAND` & result receiver |
| `com.jarvis.assistant.ui.godseye` | 7 | **7 (100%)** | 0 | 0 | WebView bridges, API shadowing, SSRF, AIS WS, MCP client |
| `ui/{home,chat,settings,agent,bypasside,character,diff,island,matrix,memory,orb,permission,spoonknife,supercore,widget}` | 44 | **44 (100%)** | 0 | 0 | View lifecycle, listeners, WebView JS interpolation, Studio/IDE |
| `com.jarvis.assistant.codestudio` | 21 | **21 (100%)** | 0 | 0 | Workspace jail, `PreviewServer`, `ShellRunner`, highlighter |
| `com.jarvis.assistant.automation` | 76 | **76 (100%)** | 0 | 0 | A11y loops, OTP, `DynamicScriptExecutor`, `ToolLoopGuard`, skills, macros |
| `com.jarvis.assistant.{connectors,vision,telemetry,finance,marketing}` | 16 | **16 (100%)** | 0 | 0 | Consent bypass, MediaProjection, fake fallbacks, static templates |
| `com.jarvis.assistant.audio` & `voice` | 36 | **36 (100%)** | 0 | 0 | AudioRecord/Track races, PocketTTS, Vosk Hindi gap, EdgeTTS, normalizers |
| `app/src/test`, `androidTest`, `debug` | 52 | **52 (100%)** | 0 | 0 | All 45 unit tests, gutted androidTest, 6 debug files |
| `app/src/main/cpp/` (project-owned) | 4 | **4 (100%)** | 0 | 0 | `CMakeLists.txt`, `llama_jni.cpp`, `whisper/CMakeLists.txt`, `whisper/jni.c` |
| `com.jarvis.assistant.maya` | 97 | **29** | 4 | 64 | Connectors, OAuth, Hub, TermuxHub, Media, Wiki/Backup, Macros, Brain |
| `com.jarvis.assistant.androllm` | 306 | **16** | 7 | 283 | `VoiceAssistantService`, Sherpa, Whisper JNI/downloader, DBs, OfficeParsers |
| `com.jarvis.assistant.ui.compose` | 79 | **2** | 0 | 77 | `AndroLlmFragment`, `ComposeRoutes` (reachability traced via grep) |
| `com.jarvis.assistant.util` | 18 | **2** | 1 | 15 | `Jarvis3DModelBridge`, `JarvisWebViewClient`, `CustomAvatarHelper` (partial) |
| `companion/` | 5 | **3** | 2 | 0 | `server.js` (1–1442), `test.js` (1–290), checkpoints (token/proposals metadata-only) |
| `app/src/main/assets/` (project HTML/JS/CSS) | ~45 | **21** | 18 | ~6 | `orb.html`, `mora_character.html`, `maya_character.html`, `hud`, `settings`, `godseye/jarvis-*`, `overlay-toys`, `spoonknife` |
| `gods-eye-view-main/server/` | 97 | **~40** | 0 | ~57 | Core providers, standalone key-setup, MCP, common security (all 97 `node --check` passed) |

*Transparency caveat on `JarvisConversationService.kt`:* Lines ~2270–2390 and ~3065–3200 were inspected via byte-offset continuation slices (where viewer line numbers reset to 1); every cited finding in those ranges was re-verified via `nl -ba`. No invented line numbers appear anywhere.

## 2. Automated Static Pattern Scan Totals (Across In-Scope Project Files)

Source: `scan_repo.py` over all source/config/test/debug files plus `gods-eye-view-main/{server,scripts}`. Note: **Raw hit counts are triage indicators, NOT bug counts** (many hits are benign, e.g., pref key constants or test fixtures).

| Pattern | Raw Hits | Triage Verdict |
|---|---:|---|
| `empty_catch_kt` | 253 | Confirmed widespread silent exception swallowing (many real risks in services/repos/audio) |
| `swallowed_exception_js` | 61 | Widespread silent catches in JS/companion/GEV server |
| `todo_fixme` | 237 | Mix of markers, comments, and `stub`/`placeholder` words |
| `delay_poll` | 218 | Polling loops & timers audited in [`LOOP_AND_EXECUTION_AUDIT.md`](LOOP_AND_EXECUTION_AUDIT.md) |
| `mock_fake_demo` | 168 | Several confirmed hardcoded/fake telemetry fallbacks + demo assets ([`DUMMY_VS_REAL_FEATURES.md`](DUMMY_VS_REAL_FEATURES.md)) |
| `runtime_exec` | 149 (+30 GEV) | Confirmed shell/command injection vulnerabilities in Kotlin/Node; GEV server uses safe arg arrays |
| `sql_raw` | 120 | Mostly Room `@Query` annotations (146 `room_dao_query`); `LIKE` wildcard escaping missing in `MemoryDao` & `ContactResolver` |
| `unsafe_bang` (`!!`) | 121 | Null-safety crash risk hotspots in Kotlin |
| `http_cleartext` | 69 | Confirmed global cleartext enabled + plaintext HTTP clients (`LocalHostLlmClient`, `RealLifeDataHub`, `SmartHomeManager`, `PcHubProtocol`) |
| `while_true` | 59 | Audited in [`LOOP_AND_EXECUTION_AUDIT.md`](LOOP_AND_EXECUTION_AUDIT.md) — confirmed infinite recovery/reconnect loops |
| `dispatchers_main` (`runBlocking`) | 52 | Confirmed main-thread stall/ANR risks (`JarvisBrainService.onDestroy`, `JarvisToolDispatcher.getAvailableToolSchemas`) |
| `hardcoded_secret_suspect` | 48 | **Triaged safely (redacted):** 40+ are preference key constants (`KEY_*`), GeoJSON names, or unit-test redaction fixtures. Real committed secret files: `companion/.companion_token` & `companion_proposals.json` (29 `approvalToken`s); hardcoded third-party public token in `EdgeTtsClient.kt:49`. |
| `exported_true` | 24 | Confirmed unprotected exported receivers/services/activities in `AndroidManifest.xml` (4 debug components are properly `DUMP`-gated) |
| `log_sensitive` | 21 | Confirmed PII/OTP/transcript/prompt/URL logging in Logcat |
| `thread_sleep` | 17 | Confirmed blocking sleeps in `JarvisAccessibilityService` (7×), `PocketTtsEngine`, `JarvisSoundEffects`, `TerminalSession`, `GodsEyeActivity`, `DeepgramStreamingRecognizer`, `AgenticCloudProvider` |
| `webview_unsafe` (`addJavascriptInterface`) | 9 | Confirmed 9 privileged bridge registrations across 8 files |
| `inner_html` | 9 | Confirmed XSS sink in `overlay-toys/gallery.html:79` |
| `not_implemented` | 5 | Test/QA mocks only (real runtime stubs identified semantically instead) |
| `print_stack_trace` | 2 | Confirmed in `CustomAvatarHelper.kt:498,534` |
| `trust_all_tls` / `GlobalScope` | 0 / 0 | Clean — zero matches found |

## 3. Verification of Prior Project Audit Docs & `claude.work`

### 3.1 `fix they problem.md` (B1–B10) — Independent Status Check
| ID | Prior Claim | Current Code Reality |
|---|---|---|
| B1 | Hermes 401 URL dead | **FIXED** (removed from `LocalAiConfig.kt`; 6 models remain; live HTTP unchecked offline) |
| B2 | TTS speaks raw tool-call JSON | **FIXED (edge case remains)** (`streamVisibleText` holds back `{` / `<tool_call>`, **not** markdown fences ```` ``` ```` — `ToolCallParser.kt:257`) |
| B3 | Double-tap Download corrupts `.download.tmp` | **FIXED** (`ConcurrentHashMap.newKeySet`, minor micro-window & `deleteModel()` races remain) |
| B4 | `LocalAiConfig` cosmetic / context unset | **PARTIALLY FIXED** (`threads`/`ctxSize`/`nPredict`/`topK`/`topP` wired; `enableGpuAcceleration` unused; **`JarvisThreadManager` poisons tier to `"low"` 2048 ctx**; `LocalLlamaEngine` ignores `LocalAiConfig`/`activeModelId`) |
| B5 | Default 0.5B too weak | **FIXED** (default now `MODEL_QWEN3_4B`; Home button text still says Qwen 2.5 1.5B) |
| B6 | `AiFallbackController` dead code | **STILL PRESENT** (0 callers outside self; latent `onAvailable()` override bug) |
| B7 | Default Ollama tag `qwen3.8:27b` invalid | **PARTIALLY FIXED** (code uses `qwen3:8b`; stale XML hint `activity_api_connection.xml:1964` & `MultiModelAiRouter.kt:522` `"llama3.2"`) |
| B8 | Sentence split chops on every `.` | **FIXED (partial)** (`SentenceAssembler` requires whitespace after `.`; abbreviations like `"Mr. "` still split) |
| B9 | Only 1 tool per offline reply | **FIXED for Qwen only** (`MAX_AGENT_STEPS = 4` for Qwen2/2.5/3; Llama/Gemma/DeepSeek/SmolLM stop at 1) |
| B10.1–B10.5 | Misc minor fixes | B10.1 (`isReady` disk I/O), B10.3 (never sets `Error`), B10.4 (`enableGpuAcceleration` unused), B10.5 (hardcoded `downloadSizeBytes`) **STILL PRESENT**; B10.2 partially fixed (`autoCancel`, no explicit `cancel()`) |

### 3.2 `gods eye problem.md` (G1–G13 & §4) — Independent Status Check
| ID | Prior Claim | Current Code Reality |
|---|---|---|
| G1 | Blanket `nominal` 200 → 501 | **PARTIAL** (catch-all returns 501, but `"status":"nominal"` HTTP 200 still hardcoded at `GodsEyeActivity.kt:1125,1637,1928` & `GodsEyeApiHub.kt:580,714`) |
| G2 | `POST /api/setup/keys` returns 405 read-only | **OUTDATED / CONTRADICTED** (`jarvis-bridge.js` → `JarvisVoiceBridge.apiPost` → `saveKeys` writes keys directly; `readOnly: false`) |
| G3 | Real AISStream WS, no fake ships | **VERIFIED (with bugs)** (`statics` leak, zero-backoff `onClosed`, missing socket-id check, O(N log N) prune/msg) |
| G4 | OpenSky OAuth2, no fake planes | **REGRESSED on `/track`** (`/api/flights` fixed, but `GodsEyeApiHub` shadows `/api/flights/track` dropping OAuth2 + adding JSON injection) |
| G5 | `onPermissionRequest` overridden | **VERIFIED** (`GodsEyeActivity.kt:570-608`; host-only origin check needs scheme/port) |
| G6 | `/api/realtime/token` (19 tools) | **INACCURATE TOOL COUNT** (`jarvis-realtime-session.json` has **30 tools**, 50,274 bytes) |
| G7 | Wind returns 503 unavailable | **OUTDATED / SUPERSEDED** (now serves live Open-Meteo 10m wind Float32 grid; both `gfs` & `ifs` serve identical current wind) |
| G8–G13 | CONUS bounds, FIRMS, >5 layers, :4173 memo, head splice, `exported="false"` | **VERIFIED** (note `</script>` escape gap in G12; `GodsEyeMcpClient.kt:1407` still fakes active FIRMS) |
| §4.1 | `dist/` stale/incomplete | **VERIFIED** (13 files missing vs `app/src/main/assets/godseye/assets/`) |
| §4.2 | Only `index-mG_IdKA0.js` referenced; rest safe to prune | **FALSE & DANGEROUS** (`index-mG_IdKA0.js` **actively imports** `index-DGyBYY6e.js`, `places-dpiaAJAI.js`, `services-B5x7BwgH.js`, and `sdr.worker-DkgJubnS.js`) |

### 3.3 `claude.work` (Steps 1.00–4.11) — Key Discrepancies Caught
- **Step 1.00:** Target name is `jarvisbrain` (NOT `llama_native`); `llama.cpp` submodule is empty in this clone.
- **Step 1.10:** **"CPU big-core thread affinity" is FALSE** — no `sched_setaffinity` exists in `llama_jni.cpp` (also listed as backlog `[PENDING-006]`).
- **Step 2.00:** Free RAM check is **~370 MB**, NOT `>1.5 GB`.
- **Step 3.20:** File paths listed (`domain/ai/...`, `bridge/JarvisChatBridge.kt`) do not match actual layout (`ai/...`, `ui/chat/JarvisChatBridge.kt`); switches still bypassed in routers.
- **Step 3.54:** Context size in `LocalLlamaEngine.kt:23` is **2,048** (not 3,072), and `MultiModelAiRouter.kt:646` introduces `maxTokens=2048` overflow!
- **Step 4.02:** Browsing Studio tabs mutates selection without saving; `HomeFragment.kt:153-160` still resets `"orb"` and `"ai_girl"` back to `"mora_cyber"`.
- **Step 4.06:** Documents push to `allproject121/Jarvis.git` (current repo is `roshantiwati0/Jarvis`).
- **Step 4.08 / 4.11:** YouTube button launches a generic YouTube search URL instead of Pending/Coming Soon; **"Eliminated `switchDeveloperLinks` toggle" is FALSE** — the toggle row is merely `visibility="gone"` in XML while Kotlin still hides `containerDeveloperLinks` if stored pref is `false` (permanent lockout!).
- **Device tests (Steps 3.40–3.61, 4.01, 4.04–4.05, 4.09–4.10):** **Cannot be verified statically** (no physical device `I2221` connected; LFS APKs are 134-byte pointers).
