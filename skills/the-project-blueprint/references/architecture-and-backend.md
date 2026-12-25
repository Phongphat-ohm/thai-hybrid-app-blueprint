# Architecture, Tech Stack, Offline-First Sync & Deployment Blueprint

Use this reference in **Phase 3** and **Phase 4** to scaffold and wire the full Rust + Tauri v2 + React + optional Cloud Sync + Self-Hosting CLI stack at 100% parity.

---

## 1. Repository & 3-Crate Cargo Workspace Layout

Always use a Cargo workspace with at least `crates/<app>-core` and `src-tauri` so domain math, RBAC, and validation remain pure, fast-to-test Rust independent of Tauri/GUI. Add `crates/<app>-server` and `scripts/host-cli.mjs` when Hybrid Cloud Sync and/or Browser Web View are enabled. Always resolve the **latest stable versions** of all npm packages (`pnpm add ...@latest`), Rust crates (`cargo add ...`), Docker base images, and GitHub Actions at scaffold time—never hardcode stale versions.

```text
<project-root>/
├── Cargo.toml                        # Workspace: crates/<app>-core, [crates/<app>-server], src-tauri
├── package.json                      # pnpm scripts: dev, dev:web, build, build:web, build:installer, host, test
├── vite.config.ts                    # Dual mode (desktop: port 1420 -> dist/, web: port 5173 -> dist-web/)
├── tsconfig.json                     # strict: true, noUnusedLocals: true, noUnusedParameters: true
├── index.html                        # lang="th" + inline zero-flash #app-splash
├── plans.html                        # Interactive Thai HTML project roadmap & milestone tracker
├── CHANGELOG.md                      # Mandatory Thai release notes updated on every version / installer build
├── AGENTS.md                         # Project-specific UI, File Hygiene & Security rules for future agent sessions
├── DESIGN.md                         # Project-specific Design System tokens, chrome & component specification
├── docs/                             # Separated documentation hub (README, architecture-and-api, database-schema, user-guide, operations-guide, hosting-guide)
├── public/
│   ├── logo.png
│   ├── _headers                      # Web View strict CSP, HSTS, X-Frame-Options, immutable asset cache
│   └── _redirects                    # SPA fallback (/* /index.html 200)
├── scripts/
│   └── host-cli.mjs                  # (If Self-Hosted Cloud) Interactive @clack/prompts Docker host manager (`pnpm host`)
├── deploy/                           # (If Self-Hosted Cloud) Caddyfile template, nginx conf, compose overrides, auto-backup.sh
├── src/
│   ├── main.tsx                      # @fontsource/ibm-plex-sans-thai (400-700) + sweetalert2 CSS + React mount
│   ├── index.css                     # Tailwind v4 + .font-mono-num + scrollbars + custom Swal CSS + stamp keyframes
│   ├── App.tsx                       # Public QR -> Boot -> SetupWizard -> Login -> ForcePW -> Shell + TitleBar + StatusBar
│   ├── types/models.ts               # Shared TS DTOs mirroring Rust structs
│   ├── hooks/                        # Optional: useBarcodeScanner.ts (USB HID + Web Audio beeps)
│   ├── components/
│   │   ├── DataTable.tsx             # Mandatory dynamic table (search, Thai sort, pagination, filterSlot, skeleton)
│   │   ├── Autocomplete.tsx          # Mandatory portal combobox (z-[70], flip-aware, capture Esc)
│   │   ├── Modal.tsx                 # Mandatory Enter/Ctrl+Enter/Esc safe form modal
│   │   ├── ThaiDateInput.tsx         # Mandatory พ.ศ. date/datetime picker (portal z-[9999])
│   │   ├── TitleBar.tsx              # Desktop-only custom frameless titlebar (macOS traffic lights + F11 + user pill)
│   │   ├── SyncStatusBar.tsx         # Desktop-only custom recessed bottom status bar (Login + Main shells)
│   │   ├── Loading.tsx               # Spinner, PageLoader, TableSkeleton
│   │   ├── AppLogo.tsx               # Non-draggable logo lockup
│   │   ├── MasterDataReadinessBanner.tsx
│   │   ├── Pdf*Modal.tsx             # Debounced iframe PDF preview + Ctrl+P/Ctrl+S + paper switcher + rubber stamp
│   │   └── settings/                 # UsersManagementPanel (3-state overrides), RolesManagementPanel, Sync/Conflict/Migration
│   ├── lib/
│   │   ├── api.ts                    # Unified API facade backed by Transport Adapter
│   │   ├── transport/
│   │   │   ├── types.ts              # ApiTransport interface + RuntimeCapabilities
│   │   │   ├── runtime.ts            # isTauriRuntime(), useCapabilities() via useSyncExternalStore
│   │   │   ├── tauriTransport.ts     # Tauri invoke() implementation
│   │   │   └── httpTransport.ts      # (If Web View) HTTPS REST + JWT rotating auto-refresh + UUID<->ID registry
│   │   ├── swal.ts                   # Custom-themed SweetAlert2 wrapper
│   │   ├── format.ts                 # Thai Intl.NumberFormat / DateTimeFormat / byte formatters
│   │   ├── permissions.ts            # hasPermission, hasAnyPermission, canAccessTab, TAB_PERMISSION_MAP
│   │   ├── calculator.ts             # Live UI preview mirror of crates/<app>-core
│   │   ├── thaiPdfFonts.ts           # Lazy-loaded base64 Thai Regular & Bold TTF fonts
│   │   ├── pdfQr.ts                  # Vector-exact QR content builder for pdfmake
│   │   └── pdf*.ts                   # pdfmake document & thermal slip generators
│   └── pages/
│       ├── SetupWizardPage.tsx
│       ├── LoginPage.tsx             # Split-screen brand showcase + mockup + login card + bottom status bar
│       ├── DashboardPage.tsx         # KPI cards + MasterDataReadinessBanner + recent DataTable
│       ├── AccessControlPage.tsx     # Segmented Users + Roles RBAC management
│       ├── SettingsPage.tsx          # 2-column vertical settings nav + Audit/Error/Backup/Two-Tier Reset
│       ├── ReportsPage.tsx           # Lazy-loaded Recharts + batched SheetJS .xlsx/.csv export
│       ├── PublicStatusPage.tsx      # (If Public QR) Unauthenticated PDPA-masked mobile status tracker
│       └── <DomainPages>.tsx
├── crates/
│   ├── <app>-core/src/
│   │   ├── lib.rs
│   │   ├── error.rs                  # CoreError with polite Thai user-facing messages
│   │   ├── auth.rs                   # Argon2id hash/verify, SessionUser, PERMISSIONS catalog, RBAC helpers
│   │   ├── validation.rs             # Pure validators (trimmed strings, enums, finite non-negative numbers)
│   │   ├── models.rs                 # Shared DTOs
│   │   ├── sync_rules.rs             # State machines + Hybrid Conflict Policy (AppendOnly/StateMachine/LWW)
│   │   └── <domain_calc>.rs          # Authoritative domain calculation engines + thorough unit tests
│   └── <app>-server/                 # (Optional: Hybrid Cloud Sync & Web View)
│       ├── migrations/               # SQLx PostgreSQL migrations (0001_init.sql, ...)
│       ├── src/
│       │   ├── main.rs, lib.rs, config.rs, state.rs, error.rs
│       │   ├── security/jwt.rs       # HS256 JWT + 32-byte rotating SHA-256 refresh tokens
│       │   ├── middleware/auth.rs    # Live DB RBAC extraction + sliding-window IP rate limiter
│       │   ├── services/             # broadcaster.rs (per-tenant SSE), sync_engine.rs
│       │   └── routes/               # health, auth, sync, stream, conflicts, migration, reports, domain...
│       └── tests/                    # pg_migrations.rs, api_integration.rs, sync_simulation.rs
└── src-tauri/
    ├── Cargo.toml                    # rusqlite (bundled, backup), tauri 2, tauri-plugin-dialog, <app>-core
    ├── tauri.conf.json               # CSP, frameless hidden window, Thai/English NSIS installer
    ├── nsis/                         # Custom NSIS: installer.nsi, maintenance-page.nsh, thai-strings.nsh, header.bmp (150x57), sidebar.bmp (164x314)
    ├── capabilities/default.json     # Least-privilege window & dialog ACL
    └── src/
        ├── main.rs, lib.rs, state.rs, error.rs
        ├── db/
        │   ├── mod.rs                # resolve_data_dir (.dev), AppPaths, open_connection, with_transaction, sequences, backup
        │   ├── migrations.rs         # Additive, idempotent DDL + PRAGMA table_info column upgrades
        │   └── outbox.rs             # (If Hybrid) Atomic transactional outbox enqueue helpers
        ├── security/
        │   ├── auth.rs               # Re-exports + session auth checks
        │   └── rbac.rs               # Live SQLite permission resolver, escalation & super-admin guards
        ├── sync/                     # (If Hybrid) worker.rs, client.rs, apply.rs, migration.rs
        └── commands/                 # setup_cmd, auth_cmd, role_cmd, system_cmd, report_cmd, <domain>_cmd
```

---

## 2. Strict File Organization & Modular Separation Rules

Keep the repository cleanly modular from day one—**never create monolithic God files** that mix screens, modals, PDF generators, API wrappers, and business logic together:

1. **Frontend Pages (`src/pages/`)**: One top-level screen per file (`DashboardPage.tsx`, `SettingsPage.tsx`, `AccessControlPage.tsx`, `<Domain>Page.tsx`). Pages orchestrate data fetching, state, filters, and layout—extract every non-trivial form dialog, detail viewer, and sub-section into its own component file.
2. **Frontend Components (`src/components/`)**:
   - Keep core UI primitives at the root of `src/components/` (`DataTable.tsx`, `Autocomplete.tsx`, `Modal.tsx`, `ThaiDateInput.tsx`, `TitleBar.tsx`, `SyncStatusBar.tsx`, `Loading.tsx`, `AppLogo.tsx`, `MasterDataReadinessBanner.tsx`).
   - Extract each domain modal into its own file (`Create<Entity>Modal.tsx`, `Edit<Entity>Modal.tsx`, `<Entity>DetailModal.tsx`, `Pdf<Doc>Modal.tsx`).
   - Group multi-panel sections into dedicated subfolders (e.g., `src/components/settings/UsersManagementPanel.tsx`, `RolesManagementPanel.tsx`, `src/components/<domain>/...`).
3. **Frontend Utilities, Hooks, Transport & Types**:
   - `src/hooks/`: Dedicated file per custom hook (`useBarcodeScanner.ts`, etc.).
   - `src/lib/`: One single-responsibility module per concern (`api.ts`, `swal.ts`, `format.ts`, `permissions.ts`, `calculator.ts`, `thaiPdfFonts.ts`, `pdfQr.ts`) and **one file per PDF template** (`pdfReceipt.ts`, `pdfQueueSlip.ts`, `pdf<Report>.ts`).
   - `src/lib/transport/`: Separate `types.ts`, `runtime.ts`, `tauriTransport.ts`, `httpTransport.ts`.
   - `src/types/`: Separate domain DTOs (`models.ts`) and ambient declarations (`*.d.ts`).
4. **Rust Shared Core (`crates/<app>-core/src/`)**: Separate pure modules by responsibility (`error.rs`, `auth.rs`, `validation.rs`, `models.rs`, `sync_rules.rs`, and one file per domain calculation engine with co-located `#[cfg(test)]` unit tests).
5. **Desktop Backend (`src-tauri/src/`)**:
   - `commands/`: One file per domain command group (`setup_cmd.rs`, `auth_cmd.rs`, `role_cmd.rs`, `system_cmd.rs`, `report_cmd.rs`, `sync_cmd.rs`, `<domain>_cmd.rs`)—never dump all `#[tauri::command]` handlers into `lib.rs`.
   - `db/`: Separate `mod.rs` (connection/transactions/sequences/backup), `migrations.rs` (DDL), and `outbox.rs` (sync enqueue helpers).
   - `security/`: Separate `auth.rs` and `rbac.rs`.
   - `sync/`: Separate `mod.rs`, `worker.rs`, `client.rs`, `apply.rs`, `migration.rs`.
6. **Cloud Server (`crates/<app>-server/`)**: Separate `config.rs`, `state.rs`, `error.rs`, `security/jwt.rs`, `middleware/auth.rs`, `services/` (`broadcaster.rs`, `sync_engine.rs`), `routes/` (one file per resource group), numbered SQL migrations (`0001_init.sql`, ...), and separated integration test suites (`pg_migrations.rs`, `api_integration.rs`, `sync_simulation.rs`).
7. **Deployment, CLI & Documentation**:
   - Separate Docker/proxy configs cleanly under `deploy/` (`nginx/`, `caddy/`, `scripts/`, `docker-compose.*.yml`, `install.ps1`, `install.sh`).
   - Split interactive CLI (`scripts/host-cli.mjs`) into focused modules under `scripts/host-cli/` (`docker.mjs`, `env.mjs`, `network.mjs`, `operations.mjs`, `wizard.mjs`, plus `env.test.mjs`).
   - Split documentation cleanly under `docs/` (`README.md`, `architecture-and-api.md`, `database-schema.md`, `user-guide.md`, `operations-guide.md`, `hosting-guide.md`) alongside root `plans.html`, `DESIGN.md`, and `AGENTS.md`.

---

## 3. Frontend Build & Transport Adapter Pattern

### Vite Dual-Target Configuration (`vite.config.ts`)
- **Desktop mode** (`pnpm dev` / `pnpm build`):
  - Dev server strictly on port `1420` (`strictPort: true`), `watch.ignored: ["**/src-tauri/**"]`.
  - Output to `dist/` (`frontendDist: "../dist"` in `tauri.conf.json`).
- **Web View mode** (`pnpm dev:web` / `pnpm build:web`, `--mode web`):
  - Defines `import.meta.env.VITE_APP_TARGET = "web"`.
  - Dev server on port `5173` with `/api` and `/health` proxy to local Rust server (`http://127.0.0.1:8080`).
  - Output to `dist-web/` (automatically copies `public/_headers` & `public/_redirects`).
- **Manual Vendor Chunk Splitting** (fast cold start):
  - `vendor-react`: `["react", "react-dom", "lucide-react"]`
  - `vendor-charts`: `["recharts"]`
  - `vendor-excel`: `["xlsx"]`
  - `vendor-pdf`: `["pdfmake"]`
  - `vendor-swal`: `["sweetalert2"]`

### Dual-Target Runtime & Capability Gates (`src/lib/transport/`)
- `isTauriRuntime()` returns `false` when `VITE_APP_TARGET === "web"`, otherwise checks `"__TAURI_INTERNALS__" in window`.
- Reactive `RuntimeCapabilities` via `useSyncExternalStore` (`useCapabilities()`):
  - **Desktop**: all capabilities enabled (`isDesktop: true`, `readOnlyMode: false`).
  - **Web View**: defaults to `readOnlyMode: true` (`canExportFiles: true`, write flags `false`) until hydrated from `GET /api/v1/web/config` (`WEB_WRITE_ENABLED`).
  - Lock Web View API base URL strictly to `VITE_API_BASE_URL` (same-origin relative `""` by default); purge any legacy user-editable server URL from `localStorage`.
- **`HttpApiTransport`** (Web View):
  - Keeps access token in memory only; persists rotating refresh token; retries `401` once after `/api/v1/auth/refresh`, else dispatches `<app>:auth-expired` to return cleanly to `LoginPage`.
  - Uses a bidirectional `UuidRegistry` if desktop pages use numeric IDs while Cloud PostgreSQL uses UUIDv7.
  - Subscribes to SSE (`/api/v1/sync/stream`) to trigger live UI refresh (`<app>:sync-updated`) and live permission reload (`refreshCurrentUser`) across tabs.

---

## 4. Desktop SQLite Persistence Patterns (`src-tauri/src/db/`)

### Data Directory Isolation
- Resolve `app_local_data_dir` via Tauri.
- **Dev/Release Isolation (`resolve_data_dir`)**:
  - Release (`!cfg!(debug_assertions)`): `<base_dir>` (e.g., `%LOCALAPPDATA%\com.<app>.app\`).
  - Debug (`cfg!(debug_assertions)`): sibling `<base_dir>.dev` so dev/test runs never corrupt production installs.
- Subdirectories initialized on boot: `db/`, `backups/`, `exports/`, `logs/`, and `vault/` (private encrypted storage for confidential PDPA attachments such as ID scans, household registrations, or contracts—never placed in `public/`).

### Connection & Transaction Discipline
- Open SQLite with `WAL`, `foreign_keys = ON`, `synchronous = NORMAL`, `busy_timeout = 5s`, followed immediately by `migrations::run_migrations(&conn)`.
- Migrations MUST be additive and idempotent (`CREATE TABLE IF NOT EXISTS` + `PRAGMA table_info` checks before `ALTER TABLE ADD COLUMN`) so older `.db` backups always restore and upgrade cleanly.
- Wrap every multi-step write in `with_transaction(conn, logs_dir, operation, username, |tx| ...)`:
  - Uses `TransactionBehavior::Immediate` (avoids `SQLITE_BUSY` write-upgrade deadlocks under WAL).
  - On error: rolls back and calls `record_error_log`, appending to `logs/error.log` **first** (survives DB locks) and inserting into `error_logs`.
- Spawn a background OS thread on startup (`lib.rs`) to run `ensure_daily_backup` using `rusqlite::backup::Backup` (`<app>_auto_YYYYMMDD_HHMMSS.db`).

### Station-Scoped Running Numbers & Snapshots
- Offline format: `<PREFIX>-<THAI_YYYYMM>-<0001>` (e.g., `REC-256912-0001`).
- Online Sync format: `<PREFIX>-<STATION>-<THAI_YYYYMM>-<0001>` (e.g., `REC-S1-256912-0001`) backed by `station_sequences` so concurrent offline stations never collide.
- Always store `*_name_snapshot` (and relevant code/category snapshots) on historical documents and ledger rows so future master-data edits never alter history.

---

## 5. Hybrid Offline-First Cloud Sync Architecture (When Enabled)

- **Sync Columns**: Every syncable table carries `uuid TEXT UNIQUE` (UUIDv7), `tenant_id`, `origin_device_id`, `version INTEGER DEFAULT 1`, `updated_at TEXT`.
- **Atomic Outbox (`db/outbox.rs`)**: Inside `with_transaction`, call `enqueue_<entity>(tx, id, op)` (fast no-op when `mode == "offline"`). Notify the Tokio sync worker via `Arc<Notify>` after commit.
- **Tokio Background Worker (`src-tauri/src/sync/worker.rs`)**:
  - Immediate Push on local writes (`POST /api/v1/sync/push` — idempotent by `event_id`).
  - Real-Time Pull via SSE (`GET /api/v1/sync/stream`) + 30s fallback polling (`GET /api/v1/sync/pull?cursor=<seq>`).
  - Auto-refreshes JWT access tokens with rotating refresh tokens on `401`.
  - Emits Tauri events (`sync:status`, `sync:data_updated`, `sync:conflict`) updating `<SyncStatusBar>` and open React pages in real time.
- **Hybrid Conflict Policy (`crates/<app>-core/src/sync_rules.rs`)**:
  1. **`AppendOnly`** (ledgers, audit logs, revisions): Deduplicate by UUID/`event_id`; never overwrite history.
  2. **`StateMachine`** (tickets, orders, loans, requests): Enforce monotonic transitions; exact replays → `IgnoreDuplicate`; concurrent terminal/value divergences (e.g., `paid` vs `voided` or divergent totals at same version) → route to `sync_conflicts` queue for admin resolution.
  3. **`LastWriteWins`** (master data, settings, users, roles): Newer RFC3339 `updated_at` wins with deterministic `origin_device_id` tie-breaker.
- **4-Step Legacy Migration Wizard**: `preflight` → chunked `upload` → `verify_parity` (row counts & financial/stock sums) → `finalize_online`.

---

## 6. Cloud Server, Packaging, Hosting CLI & CI/CD

- **Custom Windows NSIS Desktop Installer (`src-tauri/nsis/` + `tauri.conf.json`)**: `currentUser` zero-UAC install, `languages: ["Thai", "English"]`, LZMA solid compression, `downloadBootstrapper` for WebView2, strict SemVer No-Downgrade guard, and custom Maintenance Mode (`Update` + auto `preupdate` DB backup, `Repair` binaries/WebView2/shortcuts/Registry, `Reinstall` + guarded `Factory Clean` with `preclean` backup) — see full specification in [`server-and-deployment.md`](./server-and-deployment.md) Section 5.
- **Full Cloud Server & Deployment Specification**: When building `crates/<app>-server`, Dockerfiles, Nginx/Caddy SSE proxies, composable `docker-compose.yml` overlays/profiles, `auto-backup.sh`, `pnpm host` CLI, `install.ps1`/`install.sh`, `railway.toml`, `public/_headers`, and GitHub Actions (`ci.yml` + `docker-publish.yml`), read [`server-and-deployment.md`](./server-and-deployment.md) for the exact production blueprint.
