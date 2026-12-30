# Backend & API Audit (God's Eye Proxies, Companion Server, External APIs & IPC)

Jarvis has **no central remote cloud backend owned by the repo** — instead its "backend" layer consists of:
1. **Android-side God's Eye Standalone HTTP Proxy** (`GodsEyeActivity`, `GodsEyeApiHub`, `GodsEyeStandaloneApi`, `GodsEyeBridgeApi`, `GodsEyeMcpClient`, `GodsEyeAisStream`).
2. **PC Companion Node.js Server** (`companion/server.js`, HTTP `:8765` + WS `:8766`).
3. **Upstream `gods-eye-view-main/server/`** (Vite middleware + MCP stdio/HTTP, 97 JS/MJS files).
4. **Outbound Client Integrations** (Gemini Live WS, Gemini REST, OpenAI/Claude/DeepSeek/Grok/OpenRouter, Ollama, MCP HTTP JSON-RPC, GitHub REST, GitLab REST, Notion/Linear/Todoist/Vercel/Telegram/Drive OAuth, TomTom, OpenSky, AISStream, FIRMS, Mapillary, Open-Meteo, CelesTrak, adsb.lol, Overpass, GBFS, Radio Browser, Yahoo Finance, Google PageSpeed/Suggest, YouTube Data v3, Pollinations, EdgeTTS WS, HuggingFace, Home Assistant, ESP32/Maya Home, Webhooks).
5. **Android `CodeStudio` `PreviewServer`** (`127.0.0.1:8080-8099`).

## 1. Companion Server (`companion/server.js`) Endpoint Matrix

| Method & Route | Auth Check | Validation / Jail | Status & Issues |
|---|---|---|---|
| `GET /health` | None | N/A | **Real**, runs blocking `execSync('git --version')` on every hit (`BUG-058`). |
| `GET\|POST /api/pair` | **NONE** | **NONE** | **CRITICAL (`SEC-007`)**: Wildcard CORS `*` + returns live `authToken` on unauthenticated `GET`/`POST`! |
| `POST /api/analyze` | `x-jarvis-token` / `?token=` (non-const-time) | **NO `isInsideWorkspace`** | **CRITICAL (`SEC-009`)**: Arbitrarily enumerates host dirs; unbounded `max_depth`; blocking 45 s `execSync('git clone')` without `--`. |
| `POST /api/inspect-integration` | Token (non-const-time) | **NO `isInsideWorkspace`** | **CRITICAL (`SEC-009`)**: Calls `scanRepositoryStructure(body.repo_path)` unchecked. |
| `POST /api/generate-proposal` | Token (non-const-time) | **NO `isInsideWorkspace`**; wrong `cwd` | **CRITICAL (`SEC-009`, `SEC-011`)**: Reads `index.html`/`styles.css`/`README.md` from arbitrary `repo_path`; returns secret `approvalToken` in response! |
| `POST /api/review-proposal` | Token | Loose `findProposal` substring | **HIGH (`SEC-011`)**: Returns raw `proposal` **including `approvalToken`**! |
| `GET /api/proposal` | Token | Loose `findProposal` | **HIGH (`SEC-011`)**: Returns raw `proposal` **including `approvalToken`**! |
| `GET /api/proposals` | Token | N/A | **OK** (omits `approvalToken`). |
| `POST /api/apply-proposal` | Token + `approvalToken` (`===`) | **Symlink escape + `proposal_id` traversal** | **HIGH (`SEC-022`)**: Non-timing-safe; raw `proposal_id` injected into backup path; arbitrary workspace file overwrite if self-approved via `SEC-011`. |
| `POST /api/rollback` | Token | **NO jail re-check** | **HIGH (`SEC-022`)**: Copies/unlinks `item.targetFile`/`backupPath` loaded from JSON without `isInsideWorkspace()`. |
| `POST /api/run-validation` | Token | None | **MEDIUM (`BUG-058`)**: Hardcodes `.\gradlew.bat testDebugUnitTest` (fails Linux/macOS); zero concurrency lock/rate limit. |
| `WS /jarvis` (`:8765` & LAN `0.0.0.0:8766`) | `?token=` / 6-digit join code | **NO Origin check (CSWSH)**; per-socket rate limit only | **CRITICAL (`SEC-008`, `SEC-022`)**: `open_url` OS command injection; plaintext `ws://` LAN; unbounded `buffer`/`fragments`/`history`; optional raw `shell` (`JARVIS_HUB_ALLOW_SHELL=1`); `memory_push` overwrites JSON unvalidated. |

*Rate limiting:* **None** on HTTP endpoints. *Body limit:* checks UTF-16 `length` instead of bytes + `ERR_HTTP_HEADERS_SENT` risk. *Secrets:* `redactSecrets` misses `sk-proj-`, `github_pat_`, JWTs, `authToken`, `approvalToken`, logs `phone_code` & raw voice transcripts.

## 2. God's Eye Android Proxy Route Audit (`GodsEyeActivity` + `GodsEyeApiHub`)

**Systemic Architecture Bug (`BUG-017`):** `GodsEyeActivity.kt:1061` calls `GodsEyeApiHub.handleProxyRequest()` **before** its own handlers, silently shadowing **12 routes** into unreachable dead code:

| Route | Actually Executes | Auth / Validation | Truthful Status? | Major Defects |
|---|---|---|---|---|
| `/api/flights` | `GodsEyeActivity.kt:1219` | OpenSky OAuth2 Bearer | **Yes** (502 on fail) | Zero TTL cache & zero 429 cooldown; unsynced `openSkyBearer()`; `"alt_baro":"ground"` → 9,000 m flying (`BUG-033`). |
| `/api/flights/track` | **`GodsEyeApiHub.kt:273`** (SHADOWED!) | **Anonymous** (OAuth2 dropped!) | No | Raw `$icao24` JSON injection; drops hex check. |
| `/api/military/track` | **`GodsEyeApiHub.kt:336`** (SHADOWED!) | None | **NO (Fake)** | Fabricates 180-point fake 3D orbital loops (`adsb-lol-reconstructed`) HTTP 200! |
| `/api/launches` / `/api/space/launches` | **`GodsEyeApiHub.kt:221`** (SHADOWED!) | None | **NO (Fake)** | Hardcoded fake launches (claims `count: 3`, only 2 objects), HTTP 200! |
| `/api/weather-effects` | **`GodsEyeApiHub.kt:585`** (SHADOWED!) | None | **NO (Fake)** | Wrong JSON shape + fake `22.0°C` HTTP 200 on error! |
| `/api/transit/vehicles` | **`GodsEyeApiHub.kt:711`** (SHADOWED!) | None | **Broken JSON** | Fallback emits syntax-invalid `{"fetchedAt":,}`! |
| `/api/adsbdb/` | **`GodsEyeApiHub.kt:250`** (SHADOWED!) | Unvalidated `subPath` | **NO (Fake)** | Drops query string, fake `UNKNOWN` HTTP 200. |
| `/api/regional-brief` | **`GodsEyeApiHub.kt:543`** (SHADOWED!) | None | **NO** | `"status":"nominal"` HTTP 200 on error. |
| `/api/military-installations` | **`GodsEyeApiHub.kt:513`** (SHADOWED!) | Unvalidated bbox | Partial | Drops `geom`, cap 120 vs 200. |
| `/api/cyclones` | **`GodsEyeApiHub.kt:490`** (SHADOWED!) | None | Partial | Missing `attribution`/`coverage`/`storms`. |
| `/api/overpass` | **`GodsEyeApiHub.kt:607`** (SHADOWED!) | Unvalidated QL | Partial | No spatial/timeout/size limits. |
| `/api/gbfs/` | **`GodsEyeApiHub.kt:625`** (SHADOWED!) | **NO host/path allowlist** | **SSRF (`SEC-013`)** | Accepts any `https://` URL post-decode! |
| `/api/radio/stations`, `/click/` | **`GodsEyeApiHub.kt:417`** (SHADOWED!) | Unvalidated `stationUuid` | Partial | Raw `Thread` per click. |
| `/api/cctv/hls_segment`, manifest | `GodsEyeActivity.kt:2666,2706` | Broken blocklist | **SSRF (`SEC-013`)** | `.m3u8` branch runs BEFORE blocklist; misses IPv6/RFC1918/redirects. |
| `/api/tomtom/flow/` | `GodsEyeActivity.kt:1321` | Unvalidated `tilePath` | Likely broken | Missing `/relative/` segment; `dailyCount=0` (no budget cap). |
| `/api/mapillary/tiles/` | `GodsEyeActivity.kt:1576` | Unvalidated `subPath` | Likely broken | Uses `/instances/` + `OAuth` header vs upstream `?access_token=`. |
| `/api/google/tiles-token`, `/geocode` | `GodsEyeActivity.kt:1644,1736` | Unescaped key / query | Partial | JSON injection risk & URL parameter injection with key! |
| `/api/route`, `/api/terrain/heights` | `GodsEyeActivity.kt:1601,1818` | Unvalidated params | Fake `0.0` | Terrain returns fake `0.0` HTTP 200 on fail. |
| `/api/setup/status`, `POST /keys` | `GodsEyeStandaloneApi.kt:49`; `GodsEyeBridgeApi.kt:208` | **No origin check** | Real (`readOnly:false`) | Exposed via `JarvisVoiceBridge.apiPost` (`SEC-012`); contradicts `gods eye problem.md` G2. |
| `/api/realtime/token` | `GodsEyeStandaloneApi.kt` | OpenAI key required | Real (untested) | 30 tools (`jarvis-realtime-session.json`). |
| `/api/wind/*` | `GodsEyeBridgeApi.kt:470-559` | None | Real (current only) | Open-Meteo 10 m grid served for both `gfs` & `ifs`. |
| `/api/vessels`, `/track` | `GodsEyeAisStream.kt` | AISStream key | Real (503 no key) | Reconnect/leak bugs (`BUG-018`). |
| `/api/firms/*` | `GodsEyeActivity.kt:1338` | FIRMS key | Real (503/502) | Only `VIIRS_SNPP_NRT`, no 24 h filter; `GodsEyeMcpClient.kt:1407` lies active! |
| `GET /api/openai/hud-summary` | `GodsEyeActivity.kt:1931` | None | **NO (Fake)** | 7 hardcoded `tacticalBriefs` + `configured:true` HTTP 200. |
| Catch-all `/api/*` | `GodsEyeActivity.kt:2048` | N/A | **Yes (501)** | Fixed; residual `"nominal"` remain on 3 routes. |
| Termux `:4173` forward | `GodsEyeActivity.kt:1039` | 30 s memo | Broken POST | `method(request.method, null)` drops POST bodies (`BUG-056`). |

## 3. Upstream `gods-eye-view-main/server/` (97 Files)
- **Syntax verified:** 97/97 files pass `node --check` (0 errors).
- **Strong security baseline:** `key-setup-hardening.mjs`, `mcp/plugin.js`, `gbfs.js`, `radio/transport.js`, `cctv/stream.js`, `overpass/query.js`, `common/same-site.js` enforce loopback/Origin/DNS-pinning/body-caps/manual-redirects.
- **Gaps identified:**
  - `build/allowedHosts.js` & `build/vite.js` missing → server cannot start.
  - `/api/cctv/frame/:id` (`cctv.js:472`): client `lat/lon/heading/fov/pitch` fed to paid Google Street View Static API with no `sameSiteGated`, no rate limit, uncapped `arrayBuffer()`.
  - `HOST=0.0.0.0` exposes paid OpenAI/Google/TomTom routes with **zero auth**; `traffic.js` lacks `sameSiteGated` + per-IP limiter.
  - Uncapped `.text()`/`.arrayBuffer()` and missing `AbortSignal.timeout` across `opensky.js`, `adsb-lol.js`, `firms.js`, `traffic.js`, `cctv/media.js`, `hud-summary.js`, `places/google.js`; retired Basic auth still in `opensky.js`.
  - Unbounded disk/RAM caches in `enrichment.js`, `terrain.js`, `traffic.js`; `key-setup.js:264` uses UTF-16 length + destroys socket before 413.

## 4. `CodeStudio` `PreviewServer` (`127.0.0.1:8080-8099`)
- CORS `*` (`SEC-024`), open redirect / bare-`\r` `Location` header, global mutable `rootDir` overwritten across concurrent previews.

## 5. External Client Integrations (Android)
- **Gemini Live WS (`GeminiLiveWebSocket.kt`):** Infinite 500 ms reconnect (`BUG-015`), missing socket-id check, forgets `isSetupComplete.set(false)`.
- **REST Clients (`RealLifeDataHub`, `PlanetaryApiRegistry`, `McpClient`, `LocalHostLlmClient`, `ChatGptClient`, `GitHubDevManager`, `WebhookDispatcher`, `ConnectorHttp`):** 50+ unclosed OkHttp `Response` leaks (`BUG-016`), unbounded body reads, missing timeouts/cancellation, `GitLabClient` `PRIVATE-TOKEN` cross-origin redirect leak (`SEC-023`), `McpClient` 404/`sessionId` order bug & non-matching SSE fallback (`BUG-055`), `RealLifeDataHub` fake HTTP 200 fallbacks.
- **No Embedded MCP Server:** Verified `mcp/McpServer.kt` is strictly a client-side config `data class`.
