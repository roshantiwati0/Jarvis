# Database & Data-Integrity Audit

## 1. Storage Inventory
Jarvis persists data across **3 Room SQLite databases**, **7+ SharedPreferences stores**, and **unencrypted JSON/Markdown files** on internal and public external storage:

| Store | Engine / Path | Schema Version | `exportSchema` | Migration Policy | Encryption |
|---|---|---:|---|---|---|
| `MemoryDatabase` | Room (`jarvis_memory.db`) | 1 | **`false`** | **`.fallbackToDestructiveMigration()`** | **None (plaintext)** |
| `AndroMemoryDatabase` | Room (`androllm_memory_meta.db`) | explicit `VERSION` | **`false`** | Explicit `AndroMemoryMigrations.ALL` (non-destructive) | **None (plaintext)** |
| `AndroLlmChatDatabase` | Room (`androllm_chat.db`) | 1 | **`false`** | None yet | **None (plaintext)** |
| `AppPreferences` (`jarvis_prefs`) | SharedPreferences | N/A | N/A | Ad-hoc | **Plaintext** (8 God's Eye keys, SMTP, voiceprint, fallback for 6 keys!) |
| `secureApiPrefs` | `EncryptedSharedPreferences` | N/A | N/A | Keystore AES256-SIV/GCM | Encrypted (`security-crypto:1.1.0-alpha06`; silent fallback on non-Gemini keys!) |
| `jarvis_mcp_servers` | SharedPreferences | N/A | N/A | JSON array | **Plaintext** (incl. MCP `authToken`s!) |
| `jarvis_github_prefs`, `maya_connectors_fallback`, `maya_media_secure_fallback`, `companion_auth_token` | SharedPreferences | N/A | N/A | Ad-hoc | **Plaintext** (always or on Keystore failure) |
| `offline_brain.md` | `/sdcard/Documents/Jarvis/` | Markdown | N/A | Append-only | **None (public shared storage, unredacted!)** |
| `crm_leads.json`, `custom_macros.json`, `maya_recording.json`, `wiki/*`, `healing_history.log` | `filesDir` | JSON / text | N/A | Ad-hoc | **None (plaintext)** |
| `companion/.companion_data/companion_proposals.json` | Git-tracked JSON | JSON | N/A | Full overwrite | **None (541 KB, 29 pending tokens committed!)** |

## 2. Schema, Migration & Integrity Findings

### `DB-001` (MEDIUM) — `MemoryDatabase` Destructive Migration & Missing Indexes/Limits
- **Location:** `data/memory/MemoryDatabase.kt:8,26`; `data/memory/MemoryEntity.kt:9-18`; `data/memory/MemoryDao.kt:9-23,45-46`
- **Findings:**
  1. `.fallbackToDestructiveMigration()` wipes ALL user memories on any future version bump (contrast `AndroMemoryDatabase`, which explicitly forbids destructive migrations).
  2. `exportSchema = false` on **all 3 Room DBs** prevents schema diff auditing and automated Room `MigrationTestHelper` verification.
  3. `MemoryEntity` has **zero `@Index`** annotations on `category`, `timestamp`, or `key` (every filtered/sorted query performs a full table scan).
  4. `getAllMemoriesFlow()`, `getAllMemories()`, `getMemoriesByCategoryFlow()`, and `searchMemories()` have **no `LIMIT`**; `MemoryManager.kt:1010,1119,1128,1218,1366,1399` repeatedly load the entire table into RAM (`CursorWindow`/OOM risk).
  5. `LIKE '%' || :query || '%'` does not escape `%`, `_`, or `\` (`forgetFact("%")` deletes **every** memory!).
- **Fix:** Enable `exportSchema = true`, remove `fallbackToDestructiveMigration()`, add explicit `Migration`s, add indexes on `(category, timestamp)` & `timestamp`, add paginated queries, escape LIKE wildcards with `ESCAPE '\'`.

### `DB-002` (MEDIUM) — Non-Atomic Cross-Table & Cross-DB Mutations (Orphaned Metadata)
- **Location:** `data/memory/MemoryRepository.kt:134-157,202-214,262-272,278-291`
- **Findings:**
  - `deleteMeta` deletes across 4 DAOs in chunks of 500 **without `@Transaction`** and swallows partial failures with `runCatching`.
  - `deleteProject` and `deleteTag` read `metaDao.getAll()`, filter in RAM, and `upsertAll` **outside `graphMutex`** and without a transaction (lost-update race with `syncGraph`/`upsertMeta`).
  - `jarvis_memory.db` and `androllm_memory_meta.db` are **separate SQLite databases**, so SQLite cannot enforce foreign-key `ON DELETE CASCADE`; direct `deleteMemoryById`/`clearAll` callers orphan metadata, tag, relationship, and embedding rows.
- **Fix:** Wrap multi-DAO writes in `metaDb.withTransaction {}` under `graphMutex`; centralize memory+metadata deletion.

### `DB-003` (HIGH) — Unintended Permanent Data Loss Paths
- **`MemoryManager.kt:467,374,515,282`:** `deleteMemoriesByKeyword("birthday")` wipes **all** memories containing `"birthday"` (friends/family/party notes) whenever the user updates their own birthday; same for `"favorite_song"`.
- **`VoiceAssistantService.kt:1085-1088` (`BUG-024`):** `VoiceCommand.StartNewChat` calls `chatManager.deleteConversation(it.id)` — permanently destroying the user's active chat!
- **`LeadCrmManager.kt:55-58` (`BUG-057`):** Corrupt JSON parse returns `mutableListOf()`; the next `addLead()` overwrites `crm_leads.json`, wiping all prior leads!
- **`AppPreferences.kt:431-437`; `YouTubePreferences.kt:54-60` (`WARN-015`):** Keystore migration deletes legacy plaintext key even when `secureApiPrefs == null`, permanently losing the key on transient Keystore failure.

### `DB-004` (HIGH) — Memory Privacy / Secret Filtering Bypass & Backup Contract Violation
- **`MemoryManager.kt:417-575` & `JarvisConversationService.kt:3899-3907`:** `learnPreferencesFromConversation` (called on every streaming chunk!) and `finalizeTurn` unconditionally write spoken passwords, OTPs, API keys, and prompt-injection payloads into plaintext `jarvis_memory.db`, bypassing incognito mode, `MemoryWritePolicy`, and `MemoryContentValidator`.
- **`Mem0ToolBridge.kt:124-130`:** Saves to Room **before** `vectorEngine.indexMemory()` runs `MemorySecurityFilter.containsSecret()`.
- **`BackupManager.kt:63-76,150-163` (`SEC-015`):** Exports plaintext MCP `authToken`s, 4 God's Eye keys, SMTP config, and biometric voiceprints despite KDoc claiming they are never exported.

### `DB-005` (MEDIUM) — Duplicate Chat Storage & Concurrency / Memory Hazards
- **Duplicate Chat DBs:** `ChatRepository` (SharedPrefs JSON up to 100 turns synchronously serialized on caller thread inside `@Synchronized` + unbounded `Channel.UNLIMITED` `mirrorQueue`) coexists alongside `AndroLlmChatDatabase` (`androllm_chat.db`).
- **Races:** `ChatRepository.lastLiveReply` is global across conversations; `clearHistory()` uses millisecond `discardMirrorsBefore` timestamp (drops new same-ms turn); `MemoryManager.shortTermSummary`/`_shortTermHistory` non-atomic; `MacroRepository` deduplicates builtins via `data class` equality (Gson `Double`/`Int` mismatch risks duplicating builtins).
- **Unbounded file reads / writes (OOM & disk exhaustion):** `BackupManager.restoreFromUri`, `MayaBackup.restore`, `MemoryManager.importMemories`, `ChatGptImporter.readText`, `DeviceMisc.readDocument`, `OfficeParsers.readEntry`, `CodeStudioAi.kt:187`, `companion/server.js` `memory_push` / `pendingProposals` (sync double-write on every mutation), `offline_brain.md` & `healing_history.log` (no rotation).

### `DB-006` (INFO) — Tenant Isolation / Backup & Restore Readiness
- Single-user mobile app (no multi-tenant server DB). `android:allowBackup="false"` prevents OS ADB/Google Drive backup extraction.
- `MayaBackup.restore()` has dead `contacts` export/restore (always empty).
- `AndroMemoryMigrationTest.kt` only records SQL strings via a Java `Proxy` — **does NOT execute SQLite**, so migration syntax and schema equivalence remain **unverified** against real SQLite.
