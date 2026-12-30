# Data-Flow & Integration Audit

This report traces sensitive, operational, and untrusted data end-to-end across Jarvis, pinpointing truncation, loss, silent drops, duplicate mutations, stale caches, unvalidated external responses, and trust-boundary crossings.

## 1. Critical Data-Flow Diagrams

### 1.1 Voice / Chat Prompt → LLM → Tool Execution → Memory
```mermaid
flowchart LR
    A["Mic / Chat / Notification / CallerID / PC Hub / Screen"] -->|"UNTRUSTED (no sanitization on NOTIF/SCREEN/CALLER/PC)"| B["JarvisConversationService / JarvisChatBridge"]
    B -->|"OTP auto-appended!"| C["Cloud Gemini Live WS / MultiModelAiRouter"]
    C -->|"Tool JSON OR Prose regex!"| D["JarvisToolDispatcher / checkAssistantTextForCommands"]
    D -->|"confirmed:true skips gate; VoiceGuardGate=null"| E["Device Actions / Termux bash / Dynamic sh / WhatsApp"]
    B -->|"Bypasses incognito & secret filter!"| F["MemoryDatabase (plaintext SQLite) + offline_brain.md (public SD)"]
```

### 1.2 God's Eye WebView ↔ Proxy ↔ Upstream APIs
```mermaid
flowchart LR
    W["WebView (assets/godseye/index.html + jarvis-bridge.js)"] -->|"shouldInterceptRequest /api/*"| H["GodsEyeApiHub (shadows 12 routes!)"]
    H -->|"Fallback fakes + invalid JSON + no OAuth2"| W
    W -->|"/api/cctv/hls_segment, /api/gbfs/"| S["Unrestricted Proxy (SSRF!)"]
    W -->|"JarvisVoiceBridge.apiPost('/api/setup/keys')"| P["AppPreferences (8 plaintext keys!)"]
    W -->|"bootstrappedIndexHtml() (no </script> escape)"| W
```

### 1.3 PC Companion Proposal & Approval Flow
```mermaid
flowchart LR
    L["LLM / Client"] -->|"POST /api/generate-proposal (no workspace jail)"| CS["companion/server.js"]
    CS -->|"Returns approvalToken in JSON!"| SB["SkillBuilderIntegrationSkill"]
    SB -->|"Leaks approval_token to LLM!"| L
    L -->|"POST /api/apply-proposal (self-approved!)"| CS
    SB -->|"File(filesDir, targetFilePath) (NO canonical check!)"| FS["App Internal Storage"]
```

## 2. Data Transformation, Validation & Integrity Flaws Across Flows

| Data Flow | Origin → Destination | Defect Observed | Location |
|---|---|---|---|
| **OTP / 2FA Codes** | SMS/Notification → `JarvisAccessibilityService` → Logcat + `VisualTaskOrchestrator` + `JarvisConversationService` → Cloud Gemini | Overbroad regex `\b(\d{4,6})\b` matches prices/years; logged plaintext; auto-injected into every automation tool directive & screen summary sent to cloud! | `JarvisAccessibilityService.kt:263-281`, `JarvisConversationService.kt:3288`, `VisualTaskOrchestrator.kt:994,1451` |
| **Passwords / Sensitive Inputs** | Foreground App → `UiTreeBuilder` / `UiGroundingEngine` / `MacroRecorder` / `ScreenCapture` → Cloud / Disk | Zero `node.isPassword` filtering in `automation/` & `vision/`; `MacroRecorder` saves non-`isPassword` OTPs/PINs plaintext; `isDefaultAssistantScreenCaptureEnabled` toggle ignored! | `JarvisVoiceInteractionSession.kt:80-112`, `MacroRecorder.kt:241`, `UiTreeBuilder.kt` |
| **Cloud System Prompt → Local GGUF** | `PromptGenerator` (74 KB) → `JarvisChatBridge` / `LocalPhoneProvider` / `LocalAiEngine` → GGUF | Silent truncation/drop of any `systemPrompt > 500 chars` or containing `<tools>` strips RAG, learned corrections, habits, MUSE, and Hermes schemas! `MultiModelAiRouter` sets `maxTokens=2048` == `n_ctx=2048` → total loss (`""`). | `LocalPhoneProvider.kt:690`, `LocalAiEngine.kt:127`, `MultiModelAiRouter.kt:646` |
| **Memory Persistence & Export** | Conversation → `MemoryManager` → `jarvis_memory.db` / `androllm_memory_meta.db` → `BackupManager` → Export JSON | `finalizeTurn` & `learnPreferencesFromConversation` bypass incognito/secret/injection filters; `Mem0ToolBridge` writes Room before secret check; `BackupManager` exports MCP tokens, 4 God's Eye keys, SMTP & biometric voiceprints; cross-DB delete orphans metadata. | `MemoryManager.kt:417-575`, `BackupManager.kt:63-76`, `Mem0ToolBridge.kt:124-130`, `MemoryRepository.kt:204` |
| **Tool Outcomes → LoopGuard / UI** | `PhoneControlManager` / `SmartHomeManager` / `UniversalAppExecutor` → `JarvisToolDispatcher` → LLM | `isSuccess` stuck `true` on 14+ failures; `open_app` / `scroll_screen` / `tapAt*` / `search_in_chrome` / `get_smart_home_devices` fabricate success; `LocalLlamaEngine` parse fail returns `true` in `DynamicScriptExecutor:150`. | `JarvisToolDispatcher.kt:319`, `DynamicScriptExecutor.kt:150`, `UniversalAppExecutor.kt:168` |
| **External Telemetry → God's Eye / Jarvis** | OpenSky / adsb.lol / FIRMS / Open-Meteo / MBTA → `GodsEyeApiHub` / `RealLifeDataHub` / `DeviceInfoCollector` → UI/LLM | Unvalidated upstream responses (`JSONArray(body)` on error object, `split(",")` CSV, `"alt_baro":"ground"` → 9,000 m flying); HTTP 200 fake data masks failures; `hudSummary` serves stale 20 s cache for changed view. | `GodsEyeApiHub.kt`, `GodsEyeActivity.kt:2095`, `RealLifeDataHub.kt`, `GodsEyeBridgeApi.kt:111,506` |
| **Internal Files → External Apps / Cloud** | `filesDir` / `shared_prefs` → `MediaFiles` / `DeviceMisc` / `ChatGptImporter` → WhatsApp / Cloud LLM | Overbroad `MediaFileProvider` (`path="."`) + `Uri.fromFile` fallback + arbitrary path reads feed private app XML/JSON to WhatsApp or cloud LLM. | `maya_media_file_paths.xml`, `MediaFiles.kt:131`, `DeviceMisc.kt:365`, `ChatGptImporter.kt:44` |
| **Retries → Duplicate Side Effects** | `HermesAgentProvider`, `GeminiLiveWebSocket`, `JarvisAccessibilityService` | Hermes runs every tool twice (`BUG-004`); non-synchronized `dispatchedToolCallIds`/`handledToolCallIds` allow duplicate tool execution; dual event+poll loops double-tap WhatsApp calls & YouTube fullscreen. | `HermesAgentProvider.kt:121`, `GeminiLiveWebSocket.kt:63`, `JarvisAccessibilityService.kt:291,315` |
| **User Document / Attachment → LLM** | User picks DOCX/PPTX/ZIP/JSON → `OfficeParsers` / `BackupManager` / `MemoryManager.importMemories` | No uncompressed/file size cap (OOM); `MacroRepository` Gson `Double`/`Int` drift duplicates builtins. | `OfficeParsers.kt:34`, `BackupManager.kt:231`, `MemoryManager.kt:1264` |
| **Number / Text → TTS** | LLM text → `TextNormalizationPipeline` → `SpeechNumbers` / `EnglishTtsNormalizer` / `EdgeTtsClient` | `>= 10^15` throws `ArrayIndexOutOfBoundsException` (pipeline drops Numbers stage); `Long.MIN_VALUE` `StackOverflowError`; `EdgeTtsClient` truncates without `turn.end` as success & forces `en-US` for Hindi! | `SpeechNumbers.kt:19,24`, `EdgeTtsClient.kt:206,252` |
| **Data Ownership & Permissions** | 3rd-party app → Exported IPC (`JarvisBrainReceiver`, `TermuxResultReceiver`, `JarvisRecognitionService`, 8 Activities) | Ownership/caller UID unverified on exported components, allowing cross-app data/action injection & mic capture. | `AndroidManifest.xml:93-383` |
