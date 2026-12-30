# Frontend & UI Audit (Android Views, Compose, WebViews & Companion Assets)

**Note:** Visual rendering, runtime WebView console logs, and live accessibility TalkBack checks were **not** executed in this headless VM (no device/emulator or Gradle build). Findings below are verified statically across Kotlin UI classes, XML layouts, Compose routes, and bundled HTML/JS assets.

## 1. Screens, Activities & Navigation Matrix

| Screen / Activity / Fragment | Exported? | Real vs Stub/Dead | Key Defects |
|---|---|---|---|
| `MainActivity` (`ui/home/MainActivity.kt`) | Yes (LAUNCHER) | **Real** | UTF-8 mojibake `"Checking screen captureâ€¦"` (L148); removes restored fragments in `onCreate` (L225-232); `onNewIntent` omits `TAB_ANDROLLM`; animates `GONE` `dockCurvedLine`; `setShowWhenLocked(true)`. |
| `HomeFragment` (`ui/home/HomeFragment.kt`) | N/A | **Real** | Never destroys `orbWebView` (`BUG-020`); leaks Activity context into `Jarvis3DModelBridge`; binds singleton `LocalModelManager` to `viewLifecycleOwner.lifecycleScope` (`BUG-019`); resets `"orb"`/`"ai_girl"` to `"mora_cyber"` (`BUG-039`); `btnTopChat` is 0dp/gone with no click listener; download button advertises Qwen 2.5 1.5B while default is Qwen3 4B; unescaped `evaluateJavascript`; `resolveModelFile()` on UI thread. |
| `ChatFragment` (`ui/chat/ChatFragment.kt`) | N/A | **Real** | Leaks +2 `TextWatcher`s + 2 `OnLayoutChangeListener`s on every resume/tab switch (`BUG-020`); subtitle hardcoded `"Online · $engineLabel"` even offline (`BUG-049`); `postDelayed(120)` misses `_binding != null`. |
| `SettingsFragment` (`ui/settings/SettingsFragment.kt`) | N/A | **Real + Dead Stubs** | `switchDeveloperLinks` row hidden `gone` while Kotlin still enforces stored `false` (permanent lockout — contradicts `claude.work` 4.11!); YouTube button opens generic search URL instead of Coming Soon; `btnDownloadLlama` lies `"Loaded & ready (809 MB)"` & re-triggers download; switches updated outside programmatic guard; leaked download collector; MCP token input unmasked; dead fake `showConnectorsDialog`. |
| `ApiConnectionActivity` | Yes (excessive) | **Real + False-Positive** | `checkClaudeModels` treats HTTP **404** as `"✅ Key Active!"` (L470-471); `btnFillWifi` duplicates `btnFillAdb`; plaintext fallback for 5 non-Gemini keys; stale XML hint `qwen3.8:27b`; `?key=` query param. |
| `CustomizationStudioActivity` | Yes (excessive) | **Real + Partial Stub** | Tabs mutate `selectedEntityType` on browse; prompt template cards (`architect`/`refactor`/`summary`) ignored on Save; GLB copied twice on UI thread; Reset misses 8 prefs; `homeCharacterTouched` dead flag; comment/code mismatch (`hinata_anime` vs Mora); calls missing `clearCustom3DModel` on `maya_character.html` (`BUG-028`). |
| `CodeStudioActivity` + `CodeStudioScreen` | Yes (excessive) | **Real** | `openProjectByName` misses `isInsideRoot` (`SEC-025`); main-thread `readText`/`writeText`/`ProcessBuilder`; `SyntaxHighlighter` recompiles regexes per keystroke; Replace All reports capped `5000`; `LivePreviewPanel` unvalidated `ACTION_VIEW` (`SEC-024`). |
| `BypassIdeActivity` | Yes (excessive) | **Hybrid (Simulated shell)** | Real telemetry/`su`/AI fallback; fake `jarvis@mobile:~$` prompt (9 commands); misses `PROVIDER_ONDEVICE_LOCAL`; `% 4` on 3-element list. |
| `JarvisMatrixActivity` | Yes (excessive) | **Real + Static Stub** | `setupAgentToolsSection` hardcodes 4 `"Active"` cards; JPEG save/share on main thread (always overwrites `shared_ai_image.jpg`). |
| `MoraCharacterActivity` | Yes (excessive) | **Real** | **`WebView.setWebContentsDebuggingEnabled(true)` in release** (`SEC-020`); unencoded `currentTheme` & unescaped JS; keeps evaluating JS while paused (`repeatOnLifecycle` missing). |
| `OverlayAvatarActivity` | No | **Real** | Unescaped `setSelectedAvatar('$name')` & `'$base64'` (`SEC-020`); image codec on UI thread. |
| `HandsFreeActivity` | No | **Real (broken links)** | Typo `tiwwtiroshan121`, Telegram opens GitHub, Instagram opens `mailto:` (`BUG-049`). |
| `SuperCoreActivity` | Yes (excessive) | **Real** | Substring check `setting.contains(packageName)` (unused `myComponent`). |
| `GodsEyeActivity` (WebView) | No (fixed) | **Real + Regressed API** | Origin/JS-injection/CORS/mixed-content issues (`SEC-012`, `SEC-026`); 1.5 GB `cctvMediaCache` (`BUG-032`). |
| `SpoonKnifeDemoActivity/Fragment` | No | **Dummy Demo** | GitHub tutorial HTML, missing `forkit.gif`, static `Activity` singleton ref (`BUG-05`). |
| `SubAgentsBottomSheet` / `SkillsBottomSheet` / `ApiRegistryBottomSheet` | Dialogs | **Partial Fake** | `SubAgentsBottomSheet` ignores test result & hardcodes `"14 visible screen nodes"`; `SkillsBottomSheet.btnRunWhatsAppSkill` toast-only; `ApiRegistryBottomSheet` captures RecyclerView `position` across async calls; `requireContext()` unchecked after suspend. |
| `AndroLlmFragment` + Compose `SPLASH`/`ONBOARDING`/`SETUP`/`HOME`/`CHAT`/`SETTINGS`/`PROFILE` | N/A | **Dead / Hard-Disabled** | `AndroLlmUiStyle` forces `JARVIS`, `showAiHubTab()=false`, `showSplash()=false`. Only `MODELS`, `VOICE`, `PROMPTS`, `DEVELOPER`, `CLOUD`, `TOOL_DEBUG`, and 9 Settings sections are reachable via `AndroLlmPageActivity`. |
| `VoiceOverlayWindow` | Overlay | **Dead** | Zero callers; duplicate leak & full-screen touch block if called. |
| `HubActivity` / `MacrosActivity` / `ConnectorsActivity` / `WikiActivity` / `MediaStudioActivity` / `VoiceEngineActivity` / `LicencesActivity` | No | **Real** | `HubActivity` clobbers `host:port`; `MacrosActivity` lacks `repeatOnLifecycle`; `LicencesActivity` clean. |

## 2. Bundled WebView HTML/JS/CSS Assets Audit
- **Offline Breakage (18 HTMLs + `settings.html` + `godseye/index.html`):** `ghost-avatar-v2.html` + all 17 `overlay-toys/*.html` shape files dynamically import React + unpinned `bot-avatars` from `https://esm.sh`. `godseye/avatar-engine/avatar-overlay.js` falls back to `esm.sh`/`pixiv.github.io`. `settings.html` and `godseye/index.html` load Google Fonts / Material Symbols externally (offline icon ligatures break and render literal words like `layers_clear`, `view_in_ar`!).
- **Bridge Parity Failure:** `maya_character.html` omits `clearCustom3DModel` from `window.JarvisOrb` (`BUG-028`), while `mora_character.html` has 12 no-op stubs and `maya_character.html` has 11 no-op stubs.
- **XSS Sink:** `overlay-toys/gallery.html:62-65,79` interpolates unvalidated `data:` URIs into `card.innerHTML`.
- **Stale / Dead Assets:** `mora_character.html.bak` (22.8 KB), `hinata_prototype.html` (fake 220 Hz beep + unbounded log DOM), `ghost-avatar-v2.html`, `godseye/avatar-engine/` (6 files, 12 MB unreferenced), `orb.html` (~1,000 lines dead Jett geometry + 3 duplicate `<script>` tags), `spoonknife/index.html` (missing `forkit.gif`), `hud/index.html` (hidden `#live-clock`, missing `settings-trigger-btn`, 9 coils vs comment "10", 4 empty chat stubs).
- **Double-fire / NaN bugs:** `orb.html` double-fires touch reactions; `mora_character.html` `?elbow=abc` injects `NaN`; `custom_3d.html` divides by zero `rect.width/height`.

## 3. UI Accessibility, Responsiveness, States & Layout Hygiene
- **Unused Layouts (2/42):** `dialog_edit_api_keys.xml`, `item_jarvis_chat_message.xml`.
- **Unused Drawables (81/247):** Inventoried in `DEAD_CODE_AND_DUPLICATION_AUDIT.md`.
- **Missing Loading / Error / Honest States:** `btnDownloadLlama` says "Loaded" when only on disk; `ChatFragment` says "Online" offline; `JarvisMatrixActivity` hardcodes 4 "Active" tool cards; `ApiConnectionActivity` marks Claude `404` as Active; `GodsEyeApiHubBottomSheet` Play/Stop label stays stuck on prior card; `MoraCharacterActivity` has no bridge fallback if WebGL fails early.
- **Accessibility:** Many custom clickable card containers and WebView canvases lack verified runtime TalkBack traversal (untested in headless VM); `mora_character.html` / `hud/index.html` rely on WebGL/canvas; `settings.html` / `godseye/index.html` external font loss impairs icon legibility offline.
