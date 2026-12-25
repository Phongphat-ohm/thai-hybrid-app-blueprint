# Security, Integrity & DO/DON'T Engineering Guardrails

Every rule below is mandatory. Pair every restriction with its positive implementation pattern. Audit all items during **Phase 5** before declaring the project complete.

---

## 1. Authentication & Credential Hygiene

- **DO** hash passwords exclusively with **Argon2id** and `OsRng` random salts in `crates/<app>-core/src/auth.rs`.
- **DO** create the first organization and `super_admin` exclusively via a one-shot First-Run Setup Wizard (`complete_initial_setup` on Desktop when 0 admins exist; `POST /api/v1/setup/bootstrap` on Cloud).
- **DO** enforce `must_change_password = 1` whenever an admin creates a user with a temporary password or resets a user's password, blocking all protected backend commands (`AppError::PasswordChangeRequired`) and locking the UI onto the password-change screen until updated.
- **DO** use short-lived HS256 JWT access tokens + 32-byte cryptographically random rotating refresh tokens stored as **SHA-256 hashes** in PostgreSQL (with reuse detection revoking the token family) for Cloud/Web sessions.
- **DON'T** hardcode or seed default accounts (e.g., `admin`/`admin1234`) in migrations or startup code.
- **DON'T** store plaintext refresh tokens in the database or leak raw stack traces/SQL errors to users (map all errors cleanly via `AppError`/`CoreError` into polite Thai messages).

---

## 2. Backend-Authoritative Permission-Based RBAC

- **DO** define the canonical `PERMISSIONS` catalog once in `crates/<app>-core/src/auth.rs` (`key`, `group`, `group_label`, `label`, `description`, `default_operator`).
- **DO** support system roles (`super_admin`, default operational role), custom admin-created roles (`roles` + `role_permissions`), per-user **3-state overrides** (`user_permission_overrides`: `grant` | `deny` | inherit), and live DB resolution on **every** protected command/HTTP request (`require_permission` / `require_any_permission`).
- **DO** keep `src/lib/permissions.ts` (`hasPermission`, `hasAnyPermission`, `canAccessTab`, `TAB_PERMISSION_MAP`) strictly synchronized with Rust `PERMISSIONS`.
- **DO** enforce all three RBAC safety invariants on every role or user-override mutation:
  1. `validate_permission_keys` / `validate_overrides` (reject unknown keys).
  2. `ensure_not_escalating` (non-super-admin cannot grant permissions they do not hold).
  3. `count_active_super_admins` (never deactivate, delete, or demote the last active `super_admin`).
- **DON'T** rely on frontend permission checks alone or leave any mutating/sensitive `#[tauri::command]` or Axum route without a backend permission check.

---

## 3. Authoritative Domain Math, State Machines & Transactional Integrity

- **DO** compute all persisted financials, quantities, interest/penalties, yields, and balances exclusively in Rust (`crates/<app>-core`). Mirror formulas in `src/lib/` **only** for live UI previews and update Rust unit tests whenever a formula changes.
- **DO** validate every input in Rust before writing: trimmed non-empty strings, whitelisted enum values, finite (`is_finite()`) non-negative numbers, and valid state-machine transitions (never modifying a terminal `voided` record).
- **DO** execute all multi-step SQLite writes inside `with_transaction` (`TransactionBehavior::Immediate`) and PostgreSQL writes inside `sqlx` transactions.
- **DO** emit `write_audit_log` with `before_json` and `after_json` for sensitive mutations (voids, payments, edits, role/user changes, settings, backup/restore/reset).
- **DO** preserve historical truth via `*_snapshot` columns and append-only ledgers (use reversal/adjustment entries instead of deleting or editing posted rows).
- **DON'T** trust client-submitted computed totals, delete historical financial/stock rows, or skip audit logs on sensitive operations.

---

## 4. SQL, Filesystem, CSP & Privacy Safety

- **DO** use parameterized queries everywhere (`rusqlite::params!`, `sqlx` bind).
- **DO** sanitize export filenames via `Path::file_name()`, whitelist extensions strictly (`.pdf`, `.xlsx`, `.csv`), authorize extension by user permission (`reports.export` for `.xlsx`/`.csv`), and canonicalize + verify `starts_with(&canonical_exports)` before opening any file in OS (`open_file_in_os`).
- **DO** keep unauthenticated boot endpoints minimal (`get_setup_status`, `get_public_branding` returning only display name, `get_public_sync_status`, `GET /api/v1/web/config`). Require authentication for `get_settings` so tax IDs, contact details, and filesystem paths are never exposed pre-login.
- **DO** mask personal identifiers (PDPA: partial phone/ID, zero internal notes or staff usernames) and apply rate limiting on any unauthenticated Public QR status endpoint.
- **DO** keep `src-tauri/tauri.conf.json` CSP strict:
  `"default-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; frame-src 'self' blob: data:; object-src 'self' blob: data:"`
  (no `'unsafe-eval'`, no wildcard external origins) and `src-tauri/capabilities/default.json` least-privilege (only exact window controls + `dialog:default`).
- **DON'T** interpolate user input into SQL, allow `../` path traversal, expose sensitive settings unauthenticated, or loosen CSP.

---

## 5. Destructive Operations & Online Sync Protection

- **DO** protect `restore_backup` and `reset_system` with:
  1. Explicit RBAC permission (`settings.backup` / `settings.reset`).
  2. Literal `"RESET"` phrase + Admin Password re-verification (for `reset_system`).
  3. Schema validation on uploaded `.db` files before overwriting the live DB (`validate_backup_file`).
  4. Automatic SQLite Online Backup safety snapshot (`<app>_prerestore_YYYYMMDD_HHMMSS.db` / `<app>_prereset_*.db`) created *before* mutating the live DB.
  5. Re-opening connection and running `migrations::run_migrations` immediately after restore.
- **DO** block local `.db` restore and local factory reset whenever `device_config.mode == "online"`, directing admins to `resync_from_cloud` and Cloud PostgreSQL PITR instead.
- **DON'T** overwrite the live SQLite database by raw file copy while connections are open (always use `rusqlite::backup::Backup`), and never let a stale local `.db` file overwrite Cloud truth.

---

## 6. PDPA, Sensitive Personal Data (PII) & Confidential File Vault Security

Every system that stores Thai personal data (e.g., citizens, residents, patients, customers, employees) MUST comply with **Thailand PDPA (พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล พ.ศ. 2562)** across storage, access control, logging, and exports:

### 6.1 Data Minimization & High-Sensitivity PII Storage (e.g., Thai 13-Digit National ID)
- **DO** collect strictly the minimum personal fields required for the approved workflow and record consent/purpose metadata where applicable.
- **DO** validate Thai 13-digit National IDs using the official Mod-11 checksum in `crates/<app>-core/src/validation.rs`.
- **DO** protect high-sensitivity identifiers (`national_id`, passport, bank account, medical/welfare notes) at rest using:
  1. **Authenticated Encryption (AEAD)**: `AES-256-GCM` or `ChaCha20-Poly1305` with a random per-record nonce stored in `*_encrypted` (never plaintext!).
  2. **Keyed Blind Index**: `HMAC-SHA256` stored in `*_hash` (for exact duplicate checks and search without decrypting all rows).
  3. **Pre-Masked Display Column**: `*_masked` (e.g., `1-XXXX-XXXXX-89-1`, `08X-XXX-1234`) returned by default in all list/table APIs.
- **DO** store encryption/HMAC master keys strictly outside Git/source code (OS Keyring/DPAPI on Desktop; `>= 32`-byte secret env vars `PII_ENCRYPTION_KEY` / `PII_HMAC_KEY` on Cloud Server).
- **DON'T** store raw plaintext National IDs in SQLite/PostgreSQL, return unmasked PII in bulk list endpoints, or cache unmasked PII in `localStorage`/`sessionStorage`.

### 6.2 Confidential File Vault & Magic-Byte Validation (สำเนาบัตร, ทะเบียนบ้าน, สัญญา)
- **DO** store all sensitive attachments inside a dedicated private vault (`AppPaths.vault_dir` / `vault/` on Desktop; private non-public storage/bucket on Cloud), encrypted at rest (`AES-256-GCM` / `ChaCha20-Poly1305`), using **opaque UUIDv7 filenames (`<uuid>.enc`)** — never original filenames or person IDs on disk.
- **DO** record attachment metadata in DB (`id`, `uuid`, `entity_type`, `entity_id`, `original_name`, `mime_type`, `size_bytes`, `sha256`, `sensitivity_level`, `uploaded_by`, `created_at`).
- **DO** validate every file upload in Rust by **inspecting magic bytes** (file header signature), enforcing a strict MIME/extension whitelist (`.pdf`, `.jpg`, `.png`, `.webp`), enforcing a hard size limit, and canonicalizing paths (`canonical_target.starts_with(&canonical_vault)`).
- **DO** stream/serve confidential files **only** through authenticated, RBAC-verified Rust commands/routes setting `Cache-Control: no-store, private`, `X-Content-Type-Options: nosniff`, and safe `Content-Disposition`.
- **DON'T** save confidential user documents in `public/`, Nginx static roots, world-readable temp folders, or expose unauthenticated direct file URLs.

### 6.3 Every-Step Authorization, Reveal Audit Trail & Log Redaction
- **DO** enforce explicit backend RBAC permissions at **every single step** (never rely on UI hiding):
  - List / routine view → returns masked PII only (`<module>.view`).
  - Reveal full unmasked PII → dedicated on-demand backend endpoint guarded by `<module>.pii.reveal` (disabled in default operator roles).
  - Upload / preview / download / delete confidential files → guarded by `<module>.files.view`, `<module>.files.download`, `<module>.files.manage`.
  - Export containing unmasked PII → guarded by `<module>.pii.export` (default exports mask PII!).
- **DO** write an immutable `audit_logs` record on every `PII_REVEAL`, `FILE_VIEW`, `FILE_DOWNLOAD`, `FILE_UPLOAD`, `FILE_DELETE`, and `PII_EXPORT` event (recording `user_id`, `username`, `entity_type`, `entity_id`, timestamp, and optional reason).
- **DO** redact/mask all sensitive PII (`national_id`, passwords, tokens, bank accounts) before writing `audit_logs` (`before_json`/`after_json`), `error_logs`, `logs/error.log`, or `tracing` server logs.
- **DO** support PDPA data-subject rights (retention periods & safe anonymization/erasure that scrubs PII + deletes encrypted vault files while keeping non-personal aggregate financial/ledger integrity intact).
- **DON'T** log plaintext National IDs/phones/tokens into error logs or console traces, or allow any authenticated user to read another role's restricted attachments by guessing a file ID or UUID.

---

## 7. Exhaustive UI/UX & Custom Chrome Audit Checklist (Phase 5)

Verify **every single item** across `index.html`, `src/`, and `src-tauri/`:
- [ ] **Custom Windows NSIS Installer (`src-tauri/nsis/`)**: Includes `installer.nsi`, `maintenance-page.nsh`, `thai-strings.nsh` (Thai+English), `header.bmp` (`150×57`), and `sidebar.bmp` (`164×314`); uses `currentUser` zero-UAC install + WebView2 bootstrapper; enforces strict SemVer **No-Downgrade** block; provides **Update** (auto `preupdate` DB backup), **Repair** (binaries + WebView2 + shortcuts + Registry without touching data), and **Reinstall** (optional guarded Factory Clean creating `preclean` DB backup first); uninstaller preserves AppData during `/UPDATE`.
- [ ] **Latest Dependencies, Release Changelog & Consented One-Stop Installer**: All npm packages, Rust crates, Docker base images, and CI Actions use their latest stable versions locked in `pnpm-lock.yaml`/`Cargo.lock`; SemVer is synced across `package.json`, `Cargo.toml`, and `tauri.conf.json` with every new version/installer build documented in `CHANGELOG.md`; and `deploy/install.sh` + `deploy/install.ps1` run a system readiness check and **require explicit user consent** before auto-installing missing OS prerequisites and launching `pnpm host`.
- [ ] **Phase Commits, Testing, Docs-First & Strict Scope**: Every phase in `plans.html` has its own descriptive name, passed thorough unit/integration tests + builds + verification before committing, has its own clean Git commit (`feat(phase-N): ...`), navigated via `docs/` to target files without full-repo scanning, and contains zero unrequested functions or out-of-scope features.
- [ ] **Companion Skills & Interactive Process**: Companion skills (`grilling`/`grill-me`, `ponytail`, `impeccable`, `antislop`, `ux-ui-pro`) were applied where installed, and all discovery/decision questions used clickable `ask_question` choices rather than forcing manual text replies.
- [ ] **Project Charter, Docs & Modular File Hygiene**: `plans.html` exists and reflects completed milestones (100%); `docs/` (`README.md`, `architecture-and-api.md`, `database-schema.md`, `user-guide.md`, `operations-guide.md`, plus `hosting-guide.md` if Hybrid/Web) matches actual implemented schema/APIs; `DESIGN.md` and `AGENTS.md` exist at root; source files are cleanly separated by responsibility (1 file per page, modal, PDF generator, Rust command/route module — zero monolithic God files).
- [ ] **Brand Logo & Desktop Icons**: `logo.png` & `public/logo.png` are `256×256` RGBA squircle PNGs (~22–24% rounded transparent corners, vertical brand gradient, subtle inset highlight rim, centered minimalist off-white motif with `16–18%` padding, zero tiny text); `<AppLogo>` sizes match (`16`–`64px`); full Tauri icon set generated in `src-tauri/icons/` and NSIS bitmaps (`150×57`, `164×314`) match brand theme.
- [ ] **Custom Frameless Window**: `tauri.conf.json` sets `decorations: false`, `visible: false`; `index.html` renders zero-flash `#app-splash` (`prefers-reduced-motion` safe); `App.tsx` calls `getCurrentWindow().show()` on desktop mount.
- [ ] **Custom Title Bar (`TitleBar.tsx`)**: Desktop-only (`null` on Web), `h-10 bg-[#efede8]/95 backdrop-blur-md`, `data-tauri-drag-region`, double-click maximize, `<AppLogo size={20} />` + App/Org name, active user status pill, `F11` fullscreen button + shortcut + toast, macOS-style traffic-light controls (`#febc2e`, `#28c840`, `#ff5f57`) revealing icons on hover.
- [ ] **Custom Bottom Status Bar (`SyncStatusBar.tsx` / `AppStatusBar.tsx`)**: Desktop-only, `h-8 bg-[#efede8] border-t`, `role="status" aria-live="polite"`, rendered on **both** LoginPage and Main Shell, displays connection/DB status dot + Thai label, station badge, pending outbox badge, clickable conflict alert badge, last sync/backup time, and manual sync/settings trigger.
- [ ] **Responsive Navigation Shell**: Collapsible grouped Desktop Sidebar (`w-64 bg-[#efede8]/75` with CSS grid accordion + left guide rail + collapsed active dot) + Mobile top bar (`h-14`) & slide-over drawer (`Esc` closes) + `Alt+1..0` / `F2` / `F3` / `F11` shortcuts.
- [ ] **Dynamic Tables**: Every list/history/master/audit/error/backup/report table uses `<DataTable<T>>` with `rowKey`, Thai `emptyText`, `loading` (`<TableSkeleton>`), `sortValue`, `searchValue`, `filterSlot`, and right-aligned `.font-mono-num` numbers. Hand-built `<table>` appears only in inline multi-row editors or print layouts.
- [ ] **Portal Pickers & Dates**: Every dynamic/master entity picker uses `<Autocomplete>` (`z-[70]`, flip-aware, capture-phase `Esc`, `sublabel`/`keywords`); `<select>` strictly for 2–6 closed enums; every date/datetime field uses `<ThaiDateInput>` (พ.ศ. display, ISO storage); zero `<input type="date">`.
- [ ] **Modals & SweetAlert2**: Every dialog uses `<Modal>` (`!saving` double-submit guard, `Enter`/`Ctrl+Enter`/`Esc`); every notification/confirm/reason prompt uses custom-themed `swal.*`; zero `window.alert`/`confirm`/`prompt`.
- [ ] **Login & Onboarding Polish**: Split-screen `LoginPage` with dark brand showcase + app preview mockup + eye-toggle password input; `SetupWizardPage` first-run wizard; `DashboardPage` `<MasterDataReadinessBanner>` auto-hiding when prerequisites exist.
- [ ] **Documents & Exports**: Lazy-loaded `pdfmake` + Thai TTF + vector-exact `pdfQr.ts` + `<canvas>` rubber stamp + `Ctrl+P`/`Ctrl+S` preview modal; lazy-loaded `recharts`; batched `xlsx`/`.csv` exports.
- [ ] **PDPA, PII & Confidential File Security**: High-sensitivity PII (e.g., 13-digit National ID) is validated (Mod-11), encrypted at rest (AEAD) with keyed HMAC blind index, and masked by default in list APIs/exports; confidential attachments live encrypted under UUIDv7 names inside private `vault/` (never `public/`) with magic-byte upload checks; every list/reveal/preview/download/delete/export step enforces backend RBAC (`*.pii.reveal`, `*.files.download`, etc.) and writes redacted `audit_logs`; zero plaintext PII appears in `logs/error.log`, `error_logs`, or `tracing` output.
- [ ] **Server & One-Stop Docker Host Guardrails (if Hybrid/Web enabled)**: `JWT_SECRET >= 32` chars enforced; `BIND_ADDR`/`PORT` PaaS precedence works; dual rate limiters (`auth_limiter`, `public_qr_limiter`) active; `ensure_web_write_allowed` enforces Read-Only Web View when `WEB_WRITE_ENABLED=false`; Nginx disables buffering (`proxy_buffering off`, `X-Accel-Buffering no`) and Caddy sets `flush_interval -1` on `/api/v1/sync/stream`; `/index.html` is `no-cache`; `Dockerfile` runs as non-root user; `.env.docker` written with `0o600` and gitignored; `pnpm host` supports `prebuilt`/`build`, live external Postgres container test, existing local volume password warning, live `dns.resolve4` + UFW helper, `.sql`/`.sql.gz` restore, Station Onboarding Card, and `--force-recreate` updates.
- [ ] **Accessibility & Thai Polish**: Color is always paired with Thai text labels; all error messages, empty states, placeholders, and documents use natural, consistent Thai.

---

## 8. Per-Phase & Final Automated Verification Gate

Run and pass all applicable checks **at the end of EVERY named phase before committing** (as well as in Phase 5):

```bash
# 1. Frontend typecheck + Desktop production bundle
pnpm build

# 2. Web View bundle + security headers (if Web View enabled)
pnpm build:web
# Verify dist-web/index.html, dist-web/_headers, dist-web/_redirects exist

# 3. Rust workspace unit + SQLite + core math/RBAC tests
cargo test --workspace

# 4. PostgreSQL integration & multi-device sync simulation tests (if Hybrid Cloud enabled)
cargo test -p <app>-server -- --include-ignored
```
