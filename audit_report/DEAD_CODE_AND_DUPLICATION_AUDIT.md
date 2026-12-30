# Dead Code, Unused Files & Duplication Audit

> **Safety Rule:** Nothing was deleted. Static stem search alone cannot prove Kotlin code is dead (top-level functions like `WhisperLib.kt`, multi-class files like `MemoryGraphDaos.kt`, reflection, Compose routes, and manifest entries can appear unreferenced). Items below are labeled **Confirmed Dead** (verified via manual + repo-wide grep) vs **Heuristic Candidate** (needs dynamic verification).

## 1. Confirmed Dead / Unreachable Code & Modules

| Item | Location | Evidence |
|---|---|---|
| `AiFallbackController.kt` | `app/src/main/java/com/jarvis/assistant/ai/router/AiFallbackController.kt` | 0 callers outside self; latent `onAvailable()` override bug. |
| `MemoryConsolidationEngine.kt` | `app/src/main/java/com/jarvis/assistant/ai/learning/MemoryConsolidationEngine.kt` | 0 callers outside self. |
| `AndroidNativeSpeechRecognizer.kt` | `app/src/main/java/com/jarvis/assistant/ai/local/AndroidNativeSpeechRecognizer.kt` | Allocated in `OfflineVoiceConversationEngine:163`, `useNativeRecognizer` always `false`. |
| `JarvisBrainService.kt` | `app/src/main/java/com/jarvis/brain/JarvisBrainService.kt` | Declared in `AndroidManifest.xml:368`, **0 callers** to `.send`/`.results` in `app/src/main/java/`. |
| `LocalPhoneProvider.buildChatMlPrompt()` | `ai/provider/LocalPhoneProvider.kt:621-670` | Unreferenced dead method. |
| `VectorMemoryModel.MemorySearchQuery` | `ai/memory/VectorMemoryModel.kt` | 0 external usages. |
| `VoiceOverlayWindow.kt` | `app/src/main/java/com/jarvis/assistant/voice/overlay/VoiceOverlayWindow.kt` | 0 callers (superseded by `AndroVoiceOverlayWindow`). |
| `OrbHelper.kt` | `app/src/main/java/com/jarvis/assistant/ui/orb/OrbHelper.kt` | 0 callers outside self. |
| `JarvisChatAdapter.kt` / `NairaChatAdapter.kt` | `ui/chat/` | Unreferenced legacy adapters (`btnAssistantPlay` is toast stub). |
| `SettingsFragment` unused dialogs | `SettingsFragment.kt:521,860,921,946-961` | `showAssistantDialog`, `showSkillsDialog`, `showSubAgentsDialog`, fake `showConnectorsDialog`. |
| `AndroLlmFragment.kt` + 7 Compose screens | `ui/compose/AndroLlmFragment.kt`, `feature/{splash,onboarding,setup,home,chat,settings,profile}/*` | Hard-disabled by `AndroLlmUiStyle` (`homeStyle=JARVIS`, `chatStyle=JARVIS`, `showAiHubTab=false`, `showSplash=false`). *(Note: `HomeTelemetry`, `ConversationSharer`, `MarkdownRenderer`, and `Section*.kt` composables remain reused!)* |
| `GodsEyeActivity.kt:1144-1929` (12 routes) | `ui/godseye/GodsEyeActivity.kt` | **Shadowed** by `GodsEyeApiHub.handleProxyRequest()` at L1061 (`BUG-017`). |
| `VoiceGuardGate` / `VoiceGuardPolicy` | `security/guardian/` | `VoiceGuardGate` returns `null` unconditionally; `VoiceGuardPolicy.lastOwnerVerifiedAtMs` write-only. |
| `GeminiLiveWebSocket.promptProvider`, `sendAudioStreamEnd` | `network/GeminiLiveWebSocket.kt:60,2107` | Never assigned/read; empty stub. |
| `JarvisConversationService` stubs | `JarvisConversationService.kt:179-182,341,713-715,3998` | `pauseAudioRecorderForNativeAsr`, `handleTtsDone`, `isPendingBackgroundTransition`. |
| `AppPreferences.isDefaultAssistantScreenCaptureEnabled` | `data/preferences/AppPreferences.kt:862-864` | Never read anywhere. |
| `automation.termux.TermuxBridge.escapedContent` | `automation/termux/TermuxBridge.kt:96` | Computed and never used (causes `SEC-002`!). |
| `homeCharacterTouched` & `btnTopChat` | `CustomizationStudioActivity.kt:47,68,1068`; `HomeFragment.kt:285` | Write-only flag; `0dp`/`gone` button with no click listener. |
| `MediaPrefs.KEY_AR_*`, `OAuthRedirectActivity.EXTRA_OAUTH_RESULT`, `UniversalAppExecutor.groundingEngine`, `ReviewReplyGenerator.ReplyTone` | Respective files | Dead constants/fields/enums. |
| `app/src/androidTest/.../PocketTtsEngineTest.kt` | `app/src/androidTest/` | 1-line comment placeholder. |

## 2. Dead / Stale Assets & Abandoned Artifacts
- **`app/src/main/assets/mora_character.html.bak`** (22.8 KB) — obsolete backup shipped in APK!
- **`app/src/main/assets/hinata_prototype.html`** (666 lines) — unreferenced prototype with 220 Hz beep.
- **`app/src/main/assets/ghost-avatar-v2.html`** (50 lines) — unreferenced, fails offline (`esm.sh`).
- **`app/src/main/assets/godseye/avatar-engine/`** (6 files, ~12 MB) — unreferenced byte-identical duplicate of root `avatar-engine/` (`preview.html:407` points to missing `vrm_character.html`).
- **`app/src/main/assets/orb.html:235-1236,2447`** (~1,000 lines) — dead Jett geometry (`aiGirlGroup.visible = false` everywhere; `updateAiGirl` never called) + duplicate loader `<script>` tags (`L67-69` vs `L81-83`).
- **`app/src/main/assets/settings/settings.html`** — unreferenced in `app/src/main/java/` (verify dynamic refs before deleting).
- **`app/src/main/assets/spoonknife/*`** & `ui/spoonknife/*` & `SpoonKnifeDemoScreenSkill.kt` — GitHub's tutorial sample app left in production.
- **`app/src/main/assets/godseye/assets/` unreferenced candidates (~367 KB — verify dynamic loading!):** `places-DZED1K7i.js`, `sdr.worker-DNAvcPug.js`, `sdrAudioWorklet-DNmTAQpk.js`, `geminiCaptureWorklet-2XyyvX3P.js`, `bright_stars-DPiDMsa5.json`, `milkyway_{nx,ny,nz,py,pz}-*.webp`.
  > **CRITICAL WARNING:** Do **NOT** delete `index-DGyBYY6e.js`, `places-dpiaAJAI.js`, `services-B5x7BwgH.js`, or `sdr.worker-DkgJubnS.js`! They are **actively imported** by `index-mG_IdKA0.js` (disproving `gods eye problem.md` §4.2!).
- **`gods-eye-view-main/dist/`** — stale/incomplete Vite build (missing 13 files incl. `index-mG_IdKA0.js`).
- **`gods-eye-view-main/index.html.bak`** — leftover backup file.
- **Unused XML Layouts (2/42):** `dialog_edit_api_keys.xml`, `item_jarvis_chat_message.xml`.
- **Unused XML Drawables (81/247):** Full list saved in `scratch/arch_and_dead.json` (incl. `bg_androllm_accordion_card.xml`, `bg_arc_reactor_rings.xml`, `bg_card_futuristic.xml`, `bg_jarvis_bubble.xml`, `bg_godseye_hud_card.xml`, etc.).
- **Non-build Repo Clutter:** `backups/` (1,796 files, 47.26 MB), `dumps/` (14 files, **55.69 MB** incl. `jett_device.glb` 56 MB & empty `old_fragment_settings.xml`), `scratch/` (183 files, 32.24 MB), `artifacts/` (21 files, 3.75 MB), `research_repos/` (387 files, 188.38 MB + broken `antigem` gitlink).

## 3. Verified Binary & Code Duplications
- **Identical GLB Assets (verified via `sha256sum`):**
  - `mora.glb` (`274de607...`, 4.00 MB) × **3 copies** (`avatar-engine/models/`, `assets/godseye/avatar-engine/models/`, `assets/models/`).
  - `maya.glb` ≡ `jett.glb` (`f0232983...`, 2.85 MB each).
  - `mora_animations.glb` ≡ `hinata_animations.glb` (`86531a2c...`, 7.92 MB each).
  - *(Note: `animations.glb` `609dde89...` is distinct.)*
- **Diverged Copies:**
  - `avatar-engine/libs/mora_clips.js` (`3db666bd...`, 3.86 MB IIFE) ≠ `assets/mora_clips.js` (`07547e1f...`, 3.65 MB bare assignment).
  - `avatar-engine/libs/GLTFLoader.js` (ESM) ≠ `assets/GLTFLoader.js` (global).
- **Duplicated Native ABIs:** `app/src/main/jniLibs/armeabi-v7a/` (5.26 MB, 5 `.so` files) unused because `abiFilters = ["arm64-v8a"]`.
- **Duplicated Code Subsystems:**
  - 2 `TermuxBridge` classes (`termux/` vs `automation/termux/`).
  - 2 `N8nWorkflowGenerator` classes (`automation/workflow/` vs `connectors/`).
  - 2 `GodsEye` proxy routers (`GodsEyeApiHub` vs `GodsEyeActivity`).
  - 2 `ContactResolver` classes (`automation/contacts/` vs `automation/tools/`).
  - 3 LLM runtimes (`llama.cpp` JNI, `jllama`, `LiteRT-LM`), 3 voice stacks, 3 tool registries, 2 chat DBs, 2 reminder receivers, 2 floating overlays, 2 JSON libraries + `org.json`.
- **Exact Duplicate `.kt`/`.js` Source Files:** **0 groups** (by SHA-1 across `app/src/main/java` and non-GEV JS).
- **Heuristic Unreferenced `.kt` Stems (`83 / 790`):** Generated by `arch_and_dead.json` — **note false positives exist** (e.g., `WhisperLib.kt` contains top-level functions, `MemoryGraphDaos.kt` holds multiple DAO classes, `AndroLlmShared.kt` holds helper objects). Manual verification required before deleting any of the 83.
