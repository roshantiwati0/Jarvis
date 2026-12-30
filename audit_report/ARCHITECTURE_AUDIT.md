# Architecture & Dependency-Graph Audit

## 1. High-Level System Architecture (Observed Imports & Calls)

```mermaid
flowchart TD
    UI["UI Layer (ui/, codestudio/, ui/compose/)"] --> BG["JarvisConversationService"]
    UI --> AI["AI Routers (ai/, brain/)"]
    UI --> DATA["Data Layer (data/, AppPreferences, Room DBs)"]
    UI --> GEV["God's Eye Bridge (ui/godseye/)"]
    BG --> NET["Network (GeminiLiveWebSocket, LocalHostLlmClient, RealLifeDataHub)"]
    BG --> AUDIO["Audio & Voice (audio/, voice/)"]
    BG --> AUTO["Automation & Vision (automation/, vision/, connectors/)"]
    AUTO --> TERM["TermuxBridge / DynamicScriptExecutor / MacroEngine"]
    AUTO --> COMP["Companion PC Server (companion/server.js :8765/:8766)"]
    AI --> LLAMA1["LocalLlamaEngine -> LlamaNative -> llama_jni.cpp (EMPTY submodule)"]
    AI --> LLAMA2["LocalPhoneProvider -> jllama 5.1.0"]
    AI --> LITERT["AndroLLM (androllm/ -> LiteRT-LM, Sherpa, Whisper JNI)"]
    MAYA["Maya Layer (maya/ -> Connectors, Hub, Wiki, Media, Screen)"] --> DATA
    MAYA --> AUTO
    GEV --> ASSETS["assets/godseye/ + optional Termux :4173"]
    GEV --> UPSTREAM["gods-eye-view-main/server/ (build/ MISSING)"]
```

## 2. Confirmed 2-Node Circular Module Dependencies (Exact Static Import Measurement: **13 Cycles**)
Measured directly from Kotlin `import com.jarvis.*` statements across all 790 `.kt` files in `app/src/main/java/`:

1. `ai` ↔ `androllm`
2. `ai` ↔ `automation`
3. `ai` ↔ `data`
4. `androllm` ↔ `automation`
5. `androllm` ↔ `data`
6. `androllm` ↔ `ui`
7. `assistant` ↔ `ui`
8. `automation` ↔ `connectors`
9. `automation` ↔ `ui`
10. `automation` ↔ `util`
11. `background` ↔ `data`
12. `background` ↔ `ui`
13. `data` ↔ `maya`

**Impact:** Tight bidirectional coupling prevents clean modularization, unit testing without mocking the entire app, and deterministic initialization order (e.g., `LocalModelManager` initialized by `HomeFragment`, `JarvisThreadManager` poisoned by `LocalPhoneProvider`!).

## 3. Architectural Layering Violations & God Classes
- **God Classes (Extreme Responsibility Overload):**
  - `JarvisConversationService.kt` (**4,582 lines**) — mixes FGS lifecycle, audio capture/playback, owner voice auth, Gemini Live WS, Vosk wake listening, OTP exfiltration, prose-to-action regexes, tool dispatch, memory writes, wake locks, and UI events.
  - `GodsEyeActivity.kt` (**3,341 lines**) — Activity hosting WebView lifecycle, 40+ HTTP proxy routes, HLS streaming, CCTV cache, JS bridge, and Termux forwarding.
  - `JarvisToolDispatcher.kt` (**2,804 lines**) — dispatches built-in, dynamic, skill, Maya, and accessibility tools with inline OkHttp clients, schemas, and policy checks.
  - `LiteRtLmEngine.kt` (**2,733 lines**), `GeminiLiveWebSocket.kt` (**2,200 lines**), `JarvisAccessibilityService.kt` (**2,063 lines**), `HomeFragment.kt` (**1,746 lines**), `CustomizationStudioActivity.kt` (**1,614 lines**), `GodsEyeMcpClient.kt` (**1,589 lines**), `MemoryManager.kt` (**1,471 lines**), `SettingsFragment.kt` (**1,470 lines**), `companion/server.js` (**1,442 lines**).
- **UI ↔ Singleton / Lifecycle Boundary Violations:** `HomeFragment` passes `viewLifecycleOwner.lifecycleScope` to global singleton `LocalModelManager`; `SubAgentsBottomSheet` does the same for `HermesAgentProvider`; `Jarvis3DModelBridge` receives Activity contexts.
- **Shadowed / Competing Subsystems (Massive Architectural Duplication):**
  - **3 Local LLM Runtimes:** `com.jarvis.brain` (`llama.cpp` JNI), `LocalPhoneProvider` (`jllama`), `LiteRtLmEngine` (`litertlm-android`).
  - **3 Voice / ASR / TTS Stacks:** `JarvisConversationService` (Gemini Live + Vosk + PocketTTS), `androllm/voice` (Sherpa + Whisper + `VoiceAssistantService`), `maya/brain` (`DeepgramStreamingRecognizer` + `MayaTtsRouter`).
  - **3 Tool Registries:** `automation/tools` + `JarvisToolDispatcher`, `maya/*ToolPack`, `androllm/tools/impl/AndroLlmToolCatalog`.
  - **2 `TermuxBridge` Classes:** `termux/TermuxBridge.kt` and `automation/termux/TermuxBridge.kt` (with RCE bug!).
  - **2 `N8nWorkflowGenerator` Classes:** `automation/workflow/` and `connectors/`.
  - **2 Chat Storage Systems:** `ChatRepository` (SharedPrefs JSON) and `AndroLlmChatDatabase` (Room).
  - **2 Reminder Receivers:** `core/JarvisReminderReceiver` and `androllm/tools/impl/ReminderNotifications$ReminderReceiver`.
  - **2 Floating Overlays:** `VoiceOverlayWindow` (dead) and `AndroVoiceOverlayWindow`.
  - **2 God's Eye HTTP Route Tables:** `GodsEyeApiHub.handleProxyRequest()` shadowing `GodsEyeActivity` (`BUG-017`).
  - **2 JSON Stacks + `org.json`:** `gson` + `kotlinx-serialization-json` + `org.json`.
  - **3 Companion Asset Copies:** `avatar-engine/` ≡ `assets/godseye/avatar-engine/` (+ diverged `mora_clips.js`, `GLTFLoader.js`, duplicate GLBs).

## 4. Single Points of Failure
1. `JarvisConversationService` — monolith crashes kill live voice, wake word, tools, and memory learning simultaneously.
2. `LocalLlamaEngine` singleton — one bad `maxTokens` call from `MultiModelAiRouter` poisons config globally (`BUG-001`).
3. `JarvisThreadManager` static cache — one early `context = null` call permanently downgrades tier to `"low"` (`BUG-006`).
4. `AppPreferences.secureApiPrefs` — Keystore glitch silently downgrades 6+ keys to plaintext or wipes legacy keys on migration.
5. `app/src/main/cpp/llama.cpp/` submodule & `gods-eye-view-main/build/` — missing directories break clean builds/servers.

## 5. Comparison: Documented Architecture vs Actual Implementation
| Claimed in `README.md` / `AGENTS.md` / `claude.work` | Actual Implementation |
|---|---|
| Sovereign 100% on-device core (`AGENTS.md §3`) | **Violated by:** `ModelRouter`/`AiTextSynthesizer`/`executeAllModelsTogether` ignoring `isGeminiEnabled=false`; 18 HTML avatar assets requiring `esm.sh`; Google Fonts in God's Eye & `settings.html`; English-only Vosk; missing PocketTTS `.onnx` weights. |
| Independent engine switches (`AGENTS.md §3`) | UI exists, enforcement broken (`BUG-007`). |
| Zero-Downtime `AiFallbackController` (`README.md`) | **Dead code** (0 callers); failover actually lives inline in `ModelRouter`. |
| Big-core CPU thread affinity (`claude.work` 1.10) | **Not implemented** (`PENDING-006`, zero `sched_setaffinity` calls). |
| Guardian Security & Anti-Theft Sentry (`README.md`) | `VoiceGuardGate` is a **no-op stub** (`SEC-006`); comment notes guardian section removed `2026-11-05`. |
| Hardware-backed Keystore AES-256 (`README.md`) | Only `apiKey` fails closed; 6 provider keys, 8 God's Eye keys, MCP tokens, GitHub PAT, Connector/Media keys, voiceprints & SMTP fall back to or live in **plaintext** (`SEC-014`). |
| God's Eye honest failure / no fake data (`gods eye problem.md`) | **Regressed** by `GodsEyeApiHub` shadowing 12 routes (`BUG-017`). |

## 6. Maintainability & Scalability Assessment
Merging three large codebases (`Jarvis` core + `AndroLLM` 306 files + `Maya` 97 files + `gods-eye-view` 2,242 files) without strict module boundaries (single `:app` Gradle module, 13 circular package cycles, multi-thousand-line god classes, and 440 Kotlin files awaiting deeper line-by-line review) creates severe regression risk whenever one subsystem changes. Splitting into Gradle feature modules (`:core-security`, `:core-storage`, `:core-ai`, `:feature-godseye`, `:feature-codestudio`, `:feature-voice`) and retiring duplicate stacks is strongly recommended after fixing Critical/High defects.
