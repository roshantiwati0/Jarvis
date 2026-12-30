# Build, Release & Deployment Audit

> **Safety Rule:** No APK build, deployment, publishing, dependency install, or file modification was executed.

## 1. End-to-End Build Path Analysis

| Stage | Configuration / Script | Status in This Checkout | Issues Found |
|---|---|---|---|
| **Source Checkout & Submodules** | `.gitmodules`, `app/src/main/cpp/llama.cpp`, `research_repos/antigem` | **BROKEN / BLOCKED** | `app/src/main/cpp/llama.cpp/` is **empty** (`-18ab62a8...`); `research_repos/antigem` has **no `.gitmodules` entry** (`git submodule status` exits fatal); `package/*.apk` are unhydrated 134-byte Git LFS pointers. |
| **Local Linux/macOS Gradle Build** | `gradle.properties`, `gradlew`, `app/build.gradle.kts` | **BLOCKED** | (1) `gradle.properties:6` hardcodes Windows `org.gradle.java.home=C:\\Users\\rosha\\AppData\\Local\\Programs\\jdk-17\\...`; (2) `/opt/android-sdk/ndk` is **not installed** (project pins `26.1.10909125`); (3) `~/.gradle` has **no offline caches**; (4) `parallel=false`, `caching=false`, `kotlin.incremental=false` (plus obsolete `kapt.incremental.apt=false`). |
| **Native CMake Build** | `app/src/main/cpp/CMakeLists.txt`, `whisper/CMakeLists.txt` | **BLOCKED** | `add_subdirectory(${LLAMA_DIR})` fails on empty `llama.cpp/`; `whisper/CMakeLists.txt:86-92` skips its own `ggml` if `TARGET ggml` already exists (risks version/ABI skew with `llama.cpp`!); `app/build.gradle.kts` has **two `android {}` blocks** (L24–105, L199–209). |
| **GitHub Actions CI** | `.github/workflows/build-apk.yml` | **BROKEN / HIGH RISK** | (1) Line 18: `actions/checkout@v4` **omits `submodules: recursive`**, so `llama.cpp/` is empty in CI! (2) Line 77 mutates `gradle.properties` with `sed -i`. (3) Line 78 **swallows Gradle exit code** via `... \| tee build.log \|\| true`! (4) Line 90 only checks file existence. (5) Line 147 sets `continue-on-error: true` on `publish_release`. (6) Grants `permissions: contents: write` on every push to `main` and builds debug APK with temporary keystore (`storepass android`). (7) Never runs unit tests or Android Lint! |
| **Release Build & ProGuard/R8** | `app/build.gradle.kts:68-76`, `app/proguard-rules.pro`, `scripts/build-release.ps1` | **BROKEN (`BUG-002`)** | (1) `isMinifyEnabled = true`, `isShrinkResources = true`, `-repackageclasses 'jarvis'`, **NO `-keep` rule for `com.jarvis.brain.LlamaNative`** → guaranteed `UnsatisfiedLinkError` in release! (2) No explicit `-keep` for `WhisperLibKt` (`BUG-045`). (3) `build-release.ps1:38` passes **`-x :app:lintVitalAnalyzeRelease`** (skips release lint!). (4) Windows-only PowerShell using DPAPI `Import-Clixml`. (5) `Log.w`/`Log.e` kept in release (leaks OAuth URIs / WS URLs!). (6) `verifyReleaseSecurityInputs` task checks signing inputs + 64-hex SHA-256 fingerprint (good control!). |
| **Packaging & Asset Inclusion** | `app/src/main/assets/`, `app/src/main/jniLibs/` | **BLOATED / BUGGY** | Bundles ~23+ MB duplicate GLBs & unreferenced `godseye/avatar-engine/`, `5.26 MB` unused `armeabi-v7a/*.so`, `mora_character.html.bak`, `hinata_prototype.html`, `spoonknife/` (missing `forkit.gif`), stale chunks in `godseye/assets/`. |
| **Phone Deployment Script** | `install_to_phone.bat` | **BROKEN / WINDOWS-ONLY** | Hardcodes `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe`; uses `-r -d -t` (allows downgrade & test-only APK); points to `%~dp0Jarvis-Latest-Debug.apk` (root path doesn't exist in git — LFS pointer is in `package/Jarvis-Latest-Debug.apk`). |
| **God's Eye Web / Vite Build** | `gods-eye-view-main/package.json`, `vite.config.js`, `dist/` | **BROKEN / BLOCKED** | `gods-eye-view-main/build/` (`allowedHosts.js`, `vite.js`) is **missing**; `node_modules/` absent; Node `v22.23.5` < required `>=24.14.0`; `dist/assets/` missing 13 files referenced by `dist/index.html` (`index-mG_IdKA0.js`, etc.). |
| **Companion Server Deployment** | `companion/server.js` | **MANUAL / UNHARDENED** | No `package.json`, no Dockerfile/systemd/service wrapper, no graceful shutdown, hardcoded `adb.exe` & `.\gradlew.bat`, binds `0.0.0.0:8766` plaintext by default, commits `.companion_token` & `.companion_data/`! |
| **Health Checks, Monitoring & Rollback** | Companion `/health`, `companion/server.js` `/api/rollback` | **WEAK** | `/health` runs blocking `execSync('git --version')`; `/api/rollback` lacks jail re-check; Android app has **no crash-reporting SDK / update / rollback mechanism**. |

## 2. Commands Executed & Environment Versions (This Audit)
- `java -version`: OpenJDK `21.0.13.0.3` (note `gradle.properties` pins Windows JDK 17)
- `ANDROID_HOME`: `/opt/android-sdk` (platforms: `android-34`, `35`, `36`; build-tools: `33.0.2`, `34.0.0`, `35.0.0`; **no `ndk/`**)
- `node --version`: `v22.23.5`
- `cppcheck --version`: `2.13.0` (`exit 0` on `llama_jni.cpp` + `whisper/jni.c`)
- `clang-tidy --version`: Ubuntu LLVM `18.1.3` (not run because `compile_commands.json` / NDK headers unavailable)
- `gradle` / `./gradlew`: **NOT run** (would download dependencies from network + fail on Windows `java.home`, empty `llama.cpp`, and missing NDK).
