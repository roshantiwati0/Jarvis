# Audit Evidence & Commands Log

All commands executed during this audit were **read-only** (no source, config, dependency, or database writes; scratch scripts/JSON caches written strictly outside the repo in the agent brain scratch directory; final reports written exclusively to `audit_report/`). **No secret values were printed or stored.**

## 1. Environment & Tool Versions Recorded
- **Date:** `2026-12-29 19:22:47 UTC`
- **Repository:** `/home/antigravity/roshantiwati0/Jarvis` (`main` @ `a053c2f80c715c2c2248fc331b17444e4d57bbd6`)
- **Java:** `openjdk version "21.0.13.0.3"` (`OpenJDK 64-Bit Server VM`)
- **Android SDK:** `ANDROID_HOME=/opt/android-sdk` — platforms `android-34`, `android-35`, `android-36`; build-tools `33.0.2`, `34.0.0`, `35.0.0`; **no `ndk/` directory**.
- **Node.js:** `v22.23.5` (Note: `gods-eye-view-main/package.json` requires `>=24.14.0 <25 || >=26 <27`)
- **Cppcheck:** `Cppcheck 2.13.0`
- **Clang-tidy:** `Ubuntu LLVM version 18.1.3` (not invoked — no `compile_commands.json` / NDK headers)
- **Gradle User Cache (`~/.gradle`):** `native/`, `notifications/` only (no downloaded wrapper/Maven dependency caches).

## 2. Commands Executed & Observed Outcomes

| Command (Summarized) | Exit Code | Key Output / Evidence |
|---|---:|---|
| `ls -la` (root, `app/`, `cpp/`, `avatar-engine/`, `companion/`, `scripts/`, `.github/`, `package/`, `gods-eye-view-main/`) | `0` | Discovered 6,676 files; `app/src/main/cpp/llama.cpp/` empty; `companion/.companion_token` 48 B present. |
| `git log -n 10 --oneline`, `git status --short`, `git rev-parse HEAD`, `git branch -a` | `0` | Clean working tree at `a053c2f80c715c2c2248fc331b17444e4d57bbd6` (`main`). |
| `git submodule status` | non-zero (partial) | `-18ab62a8ec5144ae5d2f65e78374ba69652d75dd app/src/main/cpp/llama.cpp`; `fatal: no submodule mapping found in .gitmodules for path 'research_repos/antigem'`. |
| `head -n 5 package/*.apk` | `0` | Both APKs are 134-byte Git LFS pointers (`364,591,811` B and `489,750,788` B refs). |
| `git ls-files --error-unmatch companion/.companion_token && wc -c` | `0` | Confirmed tracked in git (48 bytes; value NOT printed). |
| `git check-ignore -v companion/.companion_token companion/.companion_data/companion_proposals.json` | `0` (rc=1 each) | Neither path is gitignored. |
| `python3 scan_repo.py` (brain scratch script) | `0` | Full inventory of 6,676 files + static regex counts + secret-shape-only triage + module line stats + duplicate SHA-1 check. |
| `cppcheck --enable=all --std=c++17 --suppress=missingIncludeSystem --suppress=missingInclude app/src/main/cpp/llama_jni.cpp app/src/main/cpp/whisper/` | `0` | 2 files checked; 0 errors; 11 `unusedFunction` style notices for JNI exports (expected). |
| `node --check companion/server.js && node --check companion/test.js` | `0` | Both passed (`server.js OK`, `test.js OK`). |
| `node --check avatar-engine/libs/*.js` (4 files) | `0` | All 4 passed. |
| Python loop running `node --check` over all `gods-eye-view-main/server/**/*.{js,mjs}` | `0` | **97 files checked, 0 errors.** |
| Python resource/cycle/bundle/orphan scanner (`task-57`) | `0` | **2 unused layouts**, **81 unused drawables**, **13 two-node Kotlin module cycles**, **83 heuristic unreferenced `.kt` stems**, `dist/assets` missing 13 files vs `assets/godseye/assets`. |
| `rg` bundle import check on `assets/godseye/assets/index-mG_IdKA0.js` | `0` | Confirmed active imports of `index-DGyBYY6e.js`, `places-dpiaAJAI.js`, `sdr.worker-DkgJubnS.js`, `services-B5x7BwgH.js` (refuting `gods eye problem.md` §4.2). |
| `sha256sum app/src/main/assets/models/*.glb` + `diff -rq` (`avatar-engine` vs `assets/godseye/avatar-engine`) | `0` | Confirmed identical pairs: `mora.glb` (×3), `jett.glb` ≡ `maya.glb`, `mora_animations.glb` ≡ `hinata_animations.glb`; `animations.glb` distinct; `avatar-engine/` byte-identical to `godseye/avatar-engine/`. |
| Python exact metrics script | `0` | `app/src/main/java/`: **792** files (**790 `.kt`**, **2 `.java`**), **199,343** lines; **354** `@Test` annotations; **49** declared Gradle dependencies; **3** `@Database` classes; **528** GEV `*.test.*` files; `gods-eye-view-main/build` missing. |
| `python3 gen_inventory.py` | `0` (re-run after removing trailing `EOF`) | Generated `audit_report/COMPLETE_FILE_INVENTORY.md` reconciling all **6,676** files (`495` Inspected, `37` In Progress, `2,237` Pending, `3,907` Excluded). |
| `companion_proposals.json` metadata-only parser | `0` | 29 entries, `PENDING_USER_APPROVAL`, 32-char `approvalToken` format verified (no token values emitted). |

## 3. Subagent Audit Delegations (8 Parallel Read-Only `research` Agents)
1. **Offline Brain & AI Auditor** (`c674d4f6...`): 48/48 `ai/` + `brain/` files + `llama_jni.cpp`, `CMakeLists.txt`, `fix they problem.md`, `claude.work`.
2. **Core DB, Security & Services Auditor** (`f1bc84ea...`): 41 core files (incl. `JarvisConversationService.kt` 4,582 L, `GeminiLiveWebSocket.kt` 2,200 L) + 10 cross-ref files.
3. **God's Eye Android & Server Auditor** (`d98ab031...`): 7/7 `ui/godseye/` Kotlin files + bundled assets + ~40 `gods-eye-view-main/server/` files + `gods eye problem.md`.
4. **UI, Studio & CodeStudio Auditor** (`1bb3690b...`): 65 full Kotlin files (44 `ui/` + all 21 `codestudio/`) + 11 cross-ref files.
5. **Automation, Vision, Connectors, Telemetry, Finance & Marketing Auditor** (`6cf8e69f...`): 92/92 target files + 11 cross-ref files.
6. **Maya, AndroLLM & Compose Auditor** (`fcf1ce60...`): ~47 key files read in full + 11 partial + full survey of 97 `maya/`, 306 `androllm/`, 79 `ui/compose/`.
7. **Companion Server & Assets Auditor** (`421e2924...`): `companion/server.js`, `test.js`, `orb.html`, `mora_character.html`, `maya_character.html`, `hud`, `settings`, `overlay-toys`, `avatar-engine`, `spoonknife`, `build-release.ps1`.
8. **Tests, Debug & Voice Auditor** (`ec3d9f80...`): 88/88 target files (all 45 `app/src/test/`, 1 `androidTest`, 6 `debug`, 7 `audio`, 29 `voice`) + 4 cross-ref files.

## 4. Redactions & Safety Confirmations
- All secrets/tokens/pairing codes encountered in `companion/.companion_token`, `companion_proposals.json`, `EdgeTtsClient.kt:49`, `claude.work` (wireless ADB codes), and unit-test fixtures are **strictly redacted** across all 24 audit reports.
- **No** existing repository files (`AGENTS.md`, `PENDING_WORK.md`, `claude.work`, `WORK_LOG.md`, source, XML, Gradle, JSON, or Git history) were modified.
- **No** external network traffic, package installs, builds, migrations, or side-effecting tests were executed.
