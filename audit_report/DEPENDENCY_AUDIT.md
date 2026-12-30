# Dependency & Configuration Audit

> **Safety Note:** No dependencies were upgraded, installed, uninstalled, or modified. Vulnerability checks against online CVE registries (OSV/NVD/`npm audit`) were **not executed** (no network egress used / `node_modules` absent / no Gradle cache).

## 1. Android / Gradle Dependencies (`app/build.gradle.kts` — 49 Declared Dependencies)

| Category | Key Dependencies & Versions | Audit Observations |
|---|---|---|
| Build Toolchain | Gradle `8.9`, AGP `8.7.2`, Kotlin `2.2.10`, KSP `2.2.10-2.0.2`, NDK `26.1.10909125`, CMake `3.22.1`, `compileSdk=36`, `targetSdk=36`, `minSdk=28` | **Config drift:** `gradle.properties:9` sets `android.suppressUnsupportedCompileSdk=36`; `app/build.gradle.kts` contains **two separate `android { }` blocks** (L24–105 and L199–209); `gradle.properties:6` hardcodes Windows `org.gradle.java.home=C:\\Users\\rosha\\...` breaking Linux/macOS/CI unless stripped! |
| Overlapping LLM Runtimes (**3+**) | `net.ladenthin:llama-android:5.1.0` (`jllama`), custom `cpp/llama.cpp` JNI submodule, `com.google.ai.edge.litertlm:litertlm-android:0.16.0`, `com.google.ai.edge.litert:litert:2.2.0` | Heavy APK/RAM duplication; `llama.cpp` submodule is **empty**; `tools:overrideLibrary="net.ladenthin.llama.android"` in `AndroidManifest.xml:5` bypasses minSdk check! |
| Overlapping Voice/ASR/TTS Runtimes (**4**) | `com.github.k2-fsa:sherpa-onnx:1.13.4` (JitPack), `com.alphacephei:vosk-android:0.3.75@aar`, `net.java.dev.jna:jna:5.13.0@aar`, vendored `third_party/whisper.cpp`, bundled `libpockettts_jni.so` + `libonnxrt120.so` | **Confirmed ABI conflict (`WARN-002`):** `sherpa-onnx:1.13.4` expects `OrtGetApiBase@VERS_1.27.0`, while `jniLibs/arm64-v8a/libonnxrt120.so` ships ORT `1.20.0` (16.76 MB) → Sherpa disables itself at runtime! |
| Overlapping JSON Libraries (**2**) | `com.google.code.gson:gson:2.10.1` + `org.jetbrains.kotlinx:kotlinx-serialization-json:1.6.3` + Android `org.json` | Three JSON stacks coexist across modules (causing type-drift bugs like `MacroRepository` `Double`/`Int` mismatch). |
| Security / Crypto | `androidx.security:security-crypto:1.1.0-alpha06` | **Unstable alpha** dependency (`WARN-011`) protecting all API keys. |
| UI & Jetpack | `compose-bom:2024.10.00`, `activity-compose:1.9.3`, `lifecycle-*:2.8.6`, `navigation-compose:2.8.3`, `core-ktx:1.13.1`, `appcompat:1.7.0`, `material:1.12.0`, `constraintlayout:2.1.4`, `webkit:1.12.0`, `biometric:1.1.0` | `NullSafeMutableLiveData` lint check disabled (`app/build.gradle.kts:99`, comment cites Kotlin 2.0 UAST while project is on Kotlin 2.2.10). |
| Database / Async / Network | `room-runtime/ktx/compiler:2.8.4`, `work-runtime-ktx:2.9.1`, `datastore-preferences:1.1.1`, `kotlinx-coroutines-android:1.8.1`, `okhttp:4.12.0` | All 3 Room DBs set `exportSchema = false`. |
| ML / Media / Misc | `pdfbox-android:2.0.27.0`, `mlkit:text-recognition:16.0.1`, `mlkit:face-detection:16.1.7`, `zxing:core:3.5.3` | `jniLibs/` duplicates `libbarhopper_v3.so` (4.72 MB arm64 + 3.09 MB v7a), `libtensorflowlite_jni.so` (3.24 MB + 2.14 MB), and unused `armeabi-v7a/*.so` (5.26 MB total despite `abiFilters = ["arm64-v8a"]`). |
| Tests | `junit:4.13.2`, `org.json:json:20231013` | **ZERO `androidTestImplementation` dependencies!** |
| Missing Dependencies | `app/src/main/cpp/llama.cpp/` (empty submodule), `research_repos/antigem` (broken gitlink) | Native build fails on fresh clone. |
| `ggml` Collision Risk | `cpp/CMakeLists.txt:22` + `cpp/whisper/CMakeLists.txt:86-92` | `whisper/CMakeLists.txt` skips its own `ggml` when `TARGET ggml` exists (defined by `llama.cpp`), risking ABI mismatch. |
| Native Packaging | `packaging { jniLibs { pickFirsts += "**/libc++_shared.so" } }` | Masks potential `libc++_shared.so` version mismatches between NDK 26, LiteRT, Sherpa, and jllama. |

## 2. Node.js Dependencies

### 2.1 `companion/`
- **No `package.json` or lockfile!** Relies purely on Node built-in modules (`http`, `fs`, `path`, `crypto`, `child_process`, `url`, `os`, `dgram`/raw WS framing) — zero third-party npm dependencies (good for supply chain, **bad** because hand-rolled RFC 6455 WS framing `wsDecodeFrames` has security/DoS gaps!).

### 2.2 `gods-eye-view-main/package.json` (v0.2.1)
- **Engine mismatch:** Declares `"node": ">=24.14.0 <25 || >=26 <27"`, while this VM runs **Node `v22.23.5`**.
- **Missing install:** `node_modules/` is absent; lockfile `package-lock.json` is present (112 KB, excluded from line-by-line review).
- **Direct runtime deps (11):** `@jtarrio/signals`, `@jtarrio/webrtlsdr`, `@mapbox/vector-tile`, `@meri-imperiumi/eccodes-wasm`, `cesium ^1.124.0`, `egm96-universal`, `hls.js ^1.7.3`, `mapillary-js ^4.1.2`, `mgrs`, `pbf`, `satellite.js ^6.0.2`.
- **DevDeps (6):** `prettier 3.9.6`, `puppeteer ^25.10.0`, `sharp ^0.35.4`, `vite ^6.0.0`, `vite-plugin-cesium ^1.2.23`, `ws ^8.21.0`.
- **Missing local module:** `gods-eye-view-main/build/` (`allowedHosts.js`, `vite.js`) imported by `server/standalone/vite.config.js:3-4` does **not exist** in checkout.

## 3. External Runtime CDN Dependencies (Unpinned / Offline-Breaking)
- 18 HTML assets (`ghost-avatar-v2.html` + 17 `overlay-toys/*.html`): `https://esm.sh/react@18.3.1`, `react-dom@18.3.1`, **unpinned `bot-avatars`** (no SRI!).
- `godseye/avatar-engine/avatar-overlay.js`: fallback to `https://esm.sh/three@0.169.0`, `@pixiv/three-vrm@3.3.4`, `pixiv.github.io/...`.
- `WebsiteSandboxManager.kt:57`: unpinned `https://cdn.tailwindcss.com`.
- `assets/settings/settings.html` & `assets/godseye/index.html`: `fonts.googleapis.com` / `fonts.gstatic.com` (Material Symbols ligatures break offline!).

## 4. Configuration Drift & Environment-Variable Audit
- **`.gitignore` gaps:** Does NOT ignore `companion/.companion_token`, `companion/.companion_data/`, `.hub_state.json`, or `.hub_memory.json` (actively committed tokens!).
- **Windows-only assumptions:** `gradle.properties:6` (`org.gradle.java.home`), `companion/server.js:126,1018` (`adb.exe`, `.\gradlew.bat`), `scripts/build-release.ps1` (DPAPI `Import-Clixml`), `install_to_phone.bat` (references missing root `Jarvis-Latest-Debug.apk`).
- **Default model / URL drift:**
  - `AppPreferences.kt:277` `"models/gemini-3.8-live"` vs `GeminiLiveModels.kt:7` `"models/gemini-3.1-flash-live-preview"`.
  - `ModelRouter.kt:47` & `AppPreferences.kt:53` `"qwen3:8b"` vs `MultiModelAiRouter.kt:522,529` `"llama3.2"` vs `activity_api_connection.xml:1964` stale hint `"qwen3.8:27b"`.
  - `LocalAiConfig.DEFAULT_MODEL_ID` = `MODEL_QWEN3_4B` (2.33 GB) vs `HomeFragment.kt:1733` button text `"Qwen 2.5 1.5B · 940MB"` vs `SettingsFragment.kt:170` `"809 MB"`.
- **Debug vs Release config:** `MoraCharacterActivity.kt:109` enables WebView debugging unconditionally in release; `proguard-rules.pro` strips `Log.d/v/i` (not `Log.w/e`), misses `LlamaNative` (`BUG-002`) and explicit `WhisperLibKt` (`BUG-045`).
- **`gods-eye-view-main/.env.example`:** 24 active + 40+ commented env vars audited by **name only** (no secrets); notably `LL2_API_TOKEN` has no corresponding preference in Android.
- **No env validation** at startup in `companion/server.js` for `JARVIS_HUB_LAN` / `JARVIS_HUB_ALLOW_SHELL` / `WORKSPACE_ROOT`.
- **Repository identity drift:** `README.md` and `claude.work` reference `allproject121/Jarvis`, `SecurityManager.kt` / `GitHubConnector.kt` hardcode `tiwariroshan121`, while this git remote is `roshantiwati0/Jarvis`.
- **Duplicate/stale `gradle.properties` flags:** `kapt.incremental.apt=false` (project uses KSP, not kapt); `parallel=false`, `caching=false`, `kotlin.incremental=false` slow down builds.
- **Outdated CVE check status:** **Unverified** — run `./gradlew dependencyCheckAnalyze` (or Gradle lockfile + OSV scan) and `npm audit` (after restoring `node_modules` & upgrading Node 24) in an authorized networked environment.
