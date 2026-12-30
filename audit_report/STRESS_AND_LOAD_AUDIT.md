# Stress, Load & Capacity Test Readiness Audit

> **Safety Rule Enforced:** Zero stress/load traffic was sent to any live service, third-party API, or local server. **No capacity figure is claimed without measurement.** Capacity for 10, 50, 100, 200, and 500 concurrent users is **UNVERIFIED**.

## 1. Environment Readiness
- **Android App:** Single-user on-device client — concurrent-user load applies primarily to its **external API quotas** (Gemini, OpenSky, TomTom, OpenAI) and **internal concurrency** (rapid voice/UI/tool/WebView/AIS message bursts), NOT multi-tenant server users.
- **PC Companion Server (`companion/server.js`):** Single-process Node.js HTTP/WS server intended for 1 local developer/phone pair — **NOT hardened for multi-user or concurrent requests**.
- **God's Eye Upstream Server (`gods-eye-view-main/server/`):** Cannot start in this repo (`build/` missing, `node_modules/` absent, Node 22 vs 24/26).

## 2. Structural Bottlenecks at 10 / 50 / 100 / 200 / 500 Concurrent Users (Code-Based Analysis — Unmeasured)

| Subsystem | 10 Concurrent | 50–500 Concurrent | Code-Evidenced Bottleneck |
|---|---|---|---|
| `companion/server.js` HTTP | Severe stalls likely | Fails / hangs / OOM | Single-threaded event loop blocked by `execSync('git --version')` on `/health`, 45 s `execSync('git clone')`, 12 s/15 s `execSync(adb)`, synchronous double-write of 541 KB+ `companion_proposals.json` on every mutation, zero concurrency lock on `/api/run-validation`, zero rate limits. |
| `companion/server.js` WS Hub | Memory/FD risk | OOM / DoS | No max `hubClients` limit, no idle timeout/heartbeat sweep, unbounded `Buffer.concat` & `fragments` array, unbounded `client.call.history`. |
| `gods-eye-view-main/server/` (if restored) | Bounded on hardened routes; quota burn on `/api/cctv/frame` | Memory/upstream exhaustion | Uncapped `.text()`/`.arrayBuffer()` in `opensky.js`, `adsb-lol.js`, `firms.js`, `traffic.js`, `cctv/media.js`; missing `AbortSignal.timeout` in 3 files; unbounded disk caches (`enrichment`, `terrain`, `traffic`); no auth on `HOST=0.0.0.0`. |
| Android `GodsEyeActivity` Proxy (high-burst map panning) | Pool exhaustion / OOM | Crash | 28+ unclosed OkHttp responses (`BUG-016`), raw `Thread` per `apiPost` & radio click, zero OpenSky TTL cache (burns 4,000/day credit budget in minutes!), `cctvMediaCache` up to **1.5 GB RAM** (`BUG-032`). |
| Android `GodsEyeAisStream` (global firehose) | High CPU | Lockout / OOM | O(N log N) `prune()` on **every single message**, `statics` never TTL-pruned, zero-backoff reconnect hits AISStream 1-conn/key limit. |
| Android `JarvisToolDispatcher` | Queue stall | Deadlock/ANR | Single global `executionMutex` held across network calls and uncapped `control_smart_home` `delay_sec` (`BUG-023`). |
| Android `LocalLlamaEngine` / `LocalPhoneProvider` | Single-slot mutex | Timeouts/OOM | Single-model/context serialized inference on mobile CPU; dual-engine fallback (`BUG-001`) risks multi-GB OOM. |
| Android `JarvisConversationService` | Race conditions | Crashes/drops | Unsynchronized `LinkedHashMap` sets (`BUG-029`), `StringBuilder` races (`BUG-030`), 500 ms infinite WS reconnect (`BUG-015`). |

## 3. Proposed Isolated Load-Test Plan (For Authorized Test Environment Only)
1. **Companion Server (Isolated `os.tmpdir()` + Mock Git + Mock `adb`):**
   - Test levels: 10, 50, 100 concurrent HTTP requests (`GET /health`, `POST /api/analyze`, `POST /api/generate-proposal`) with `autocannon` or `k6`; verify event-loop lag (<50 ms), memory plateau, 429 rate limiting, and zero `ERR_HTTP_HEADERS_SENT`.
   - WS Hub fuzz/load: 50–200 idle sockets + fragmented 5 MB frame + 100 rapid join-code attempts; verify cap enforcement, heartbeat reaping, and global lockout.
2. **Android On-Device Soak / Stress Test (Physical Device / Emulator, Airplane + Wi-Fi):**
   - 30-minute continuous God's Eye pan/zoom + AIS firehose (mock WS server feeding 500 msgs/s): measure PSS RAM (verify `< 300 MB` instead of 1.5 GB), FD count (verify zero OkHttp leaks), frame time.
   - Rapid 50× toggle of `AudioRecorder` start/stop, `EdgeTtsSpeaker` speak/stop, `orb.html` model swaps (verify zero GPU VRAM leak & zero native `AudioTrack` exhaustion).
   - 20× `HomeFragment` rotation/tab switches (verify `LocalModelManager` stays alive and `ChatFragment` listener count stays constant!).
   - Concurrent `LocalLlamaEngine` `cancel()` + `onTrimMemory()` + `generate()` stress loop (verify zero `SIGSEGV`).
   - 100× rapid `JarvisToolDispatcher` calls with unreachable network (verify mutex release, honest `isSuccess=false`, `ToolLoopGuard` stopping loops).
