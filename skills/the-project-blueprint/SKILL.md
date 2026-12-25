---
name: the-project-blueprint
description: >-
  Blueprint and execution workflow for building production-grade Thai-language
  offline-first desktop and hybrid cloud management applications (Tauri v2 +
  Rust Workspace + SQLite WAL + React 19 + TypeScript + Tailwind v4, with
  optional Axum/PostgreSQL Cloud Sync and Browser Web View). Use when starting
  a new domain management system (e.g., village administration, cooperative,
  clinic, warehouse, school, mill, POS) modeled on this architecture, UX/UI
  component suite, custom frameless desktop chrome (title bar + bottom status
  bar), RBAC security model, and Thai document/reporting stack.
---

# Thai Hybrid Desktop & Cloud Management App Blueprint

Build production-grade, Thai-first operational management applications modeled on a proven **Tauri v2 + Rust + SQLite (Offline-First) + React 19 + Tailwind CSS v4** architecture—optionally extended with **Rust Axum + PostgreSQL Cloud Sync (SSE + Transactional Outbox)**, a **Browser Web View**, and **PDPA-masked Public QR Portals**.

This skill reproduces the full architecture, custom desktop window chrome, UX/UI component suite, micro-interactions, security model, and engineering discipline for **any target domain** (e.g., village information management, cooperative, clinic, warehouse, factory, school, POS) at 100% fidelity while adapting the brand palette, domain entities, and terminology.

---

## Core Architecture Snapshot

| Layer | Technology & Role |
| :--- | :--- |
| **Project Kind** | Offline-First Native Desktop App (Tauri v2 + SQLite WAL) + optional Multi-Station Cloud Sync (Axum + PostgreSQL + SSE) + Responsive Browser Web View (`pnpm build:web`) + optional Public QR Portal |
| **Brand Logo & Icons** | macOS/iOS squircle icon (`256×256` RGBA PNG, transparent corners, ~22–24% radius, vertical brand gradient, subtle inset highlight rim, centered minimalist warm off-white silhouette with soft shadow, 16–18% safe padding) + full Tauri icon set (`pnpm tauri icon`) + NSIS bitmaps (`150×57`, `164×314`) |
| **Desktop Chrome** | Frameless native window (`decorations: false`, `visible: false` → `show()`), inline zero-flash `#app-splash`, **custom frosted Title Bar (`h-10`)** with macOS traffic-light controls & `F11` fullscreen, and **custom recessed Bottom Status Bar (`h-8`)** showing sync/DB/station/pending/conflict state on both Login and Main shells |
| **Desktop Backend** | Rust (latest stable edition/toolchain, `src-tauri`), latest stable `tauri`, `rusqlite` (`bundled`, `backup`, WAL, `foreign_keys = ON`), `argon2`, `chrono`, `uuid` (v7), `thiserror`, `tauri-plugin-dialog`, Tokio background sync worker |
| **Shared Core Crate** | `crates/<app>-core` — Authoritative domain math/calculators, Argon2id auth, permission-based RBAC catalog (`PERMISSIONS`), validation, DTOs, state-machine & Hybrid Conflict Policy rules |
| **Cloud Server (Optional)** | `crates/<app>-server` — Latest stable `axum` + `sqlx` (PostgreSQL LTS, pure-Rust `tls-rustls`) + `tower-http` (CORS, gzip, 10 MiB limit, security headers, dual sliding-window rate limiters) + JWT HS256 + rotating SHA-256 refresh tokens + per-tenant SSE broadcaster + 1-command `postgresql_embedded` local `dev_server` |
| **Frontend UI** | Latest stable React + TypeScript (`strict: true`) + Vite + Tailwind CSS (`@tailwindcss/vite`) + `lucide-react` + `@fontsource/ibm-plex-sans-thai` *(always resolve `@latest` stable versions at scaffold time)* |
| **Mandatory Primitives** | `<DataTable<T>>`, `<Autocomplete>` (portal + flip-aware + `Esc` capture), `<Modal>` (`Enter`/`Ctrl+Enter`/`Esc` + double-submit guard), `<ThaiDateInput>` (พ.ศ. calendar), Custom-themed `SweetAlert2` (`src/lib/swal.ts`), `<TitleBar>`, `<StatusBar>` / `<SyncStatusBar>`, `<MasterDataReadinessBanner>`, `<Loading>` (`Spinner`, `PageLoader`, `TableSkeleton`) |
| **Windows Installer** | Custom Tauri v2 NSIS template (`src-tauri/nsis/`: `installer.nsi`, `maintenance-page.nsh`, `thai-strings.nsh`, `header.bmp` `150×57`, `sidebar.bmp` `164×314`) — Per-User zero-UAC (`currentUser`), LZMA, WebView2 bootstrapper, strict **No-Downgrade** SemVer guard, and interactive **Maintenance Mode** (**Update** with auto `preupdate` DB backup, **Repair** binaries/WebView2/shortcuts/Registry, **Reinstall** with guarded optional **Factory Clean** + `preclean` backup) |
| **Documents, Analytics & CLI** | `pdfmake` + lazy-loaded embedded Thai TTF + vector-exact QR (`pdfQr.ts`) + `<canvas>` rubber stamps + stamp-only alignment print mode + 58/80mm thermal slips; `recharts`; batched `xlsx`/`.csv`; optional USB HID barcode scanner + Web Audio beeps; One-Stop Docker Host Manager CLI (`pnpm host` with `@clack/prompts`, 5-group Day-1 Wizard & 9-action Day-2 Ops) |

---

## Core Operating Rules (Every Phase & Maintenance Turn)

1. **Docs-First Targeted Navigation (Never Scan the Whole Codebase)**:
   - On every phase or follow-up change, **read `docs/README.md`, the relevant `docs/*.md`, `plans.html`, `DESIGN.md`, and `AGENTS.md` FIRST** to locate the exact files, tables, commands, or routes involved.
   - Open and inspect **only the specific target files** you need to modify—never waste time or context recursively reading the entire repository.
   - Keep `docs/` and `plans.html` updated in every phase so the documentation remains a reliable index.
2. **Strict Scope Discipline (Zero Unrequested Features)**:
   - **Never add functions, screens, tabs, modals, endpoints, or extra capabilities that the user did not request or approve** in Phase 1 / Phase 2 (`plans.html`).
   - If you spot a helpful enhancement or unaddressed edge case, **ask first via clickable `ask_question`**—never add it silently.
3. **Named Phase Commits + Per-Phase Test & Audit Gate**:
   - Give every implementation phase an explicit, descriptive **Phase Name** matching `plans.html` (e.g., `Phase 0: Project Charter & Docs`, `Phase 1: Core Foundation & Auth`, `Phase 2: Master Data & Readiness`, `Phase 3: Core Workflows`, ...).
   - **Before committing each phase**, run full verification for that phase: unit/integration tests (`cargo test --workspace`), typecheck/build (`pnpm build`, plus `pnpm build:web` if Web View enabled), and thorough manual/automated edge-case & UI/security checks.
   - **Commit at the end of EVERY phase** with a clear phase-named commit message (e.g., `feat(phase-2): Master Data & Readiness — warehouses, entities, and readiness banner`) including the updated `plans.html` and `docs/*.md`. Never commit an untested or failing phase.
4. **Always Latest Stable Dependencies & Tooling**:
   - **Never copy stale/outdated version pins from old templates.** When initializing or adding any npm package, Rust crate, Tauri plugin, Docker base image, or GitHub Action, always install the **latest stable version** (`pnpm add <pkg>@latest`, `cargo add <crate>`, latest LTS Postgres/Node/Nginx/Caddy/Rust images) and commit lockfiles (`pnpm-lock.yaml`, `Cargo.lock`) after confirming builds and tests pass.
5. **Mandatory Release Notes & Version Sync (`CHANGELOG.md`)**:
   - **Every time you bump a version or build a new Desktop Installer (`pnpm build:installer`) / Server Release**, synchronize SemVer across `package.json`, `Cargo.toml`, and `src-tauri/tauri.conf.json`, and **record all changes in `CHANGELOG.md`** (in Thai: เพิ่มใหม่ / ปรับปรุง / แก้ไขบั๊ก / ความปลอดภัย / ฐานข้อมูล) BEFORE building the installer or tagging `vX.Y.Z`.

---

## Companion Skills & Interactive Questioning Protocol

Whenever working on a project using this blueprint, actively orchestrate these **5 companion skills** alongside this skill (check which are installed in the workspace or global `~/.agents/skills` / `~/.gemini/config/skills` at kickoff):

| Companion Skill | When & How to Activate |
| :--- | :--- |
| **`grilling` / `grill-me`** | **Phase 1 (Discovery)**: Drive relentless design-tree interviewing round by round until the decision frontier is empty—zero silent assumptions. |
| **`ponytail`** | Load and follow its workflow/guidelines throughout design & implementation whenever installed. |
| **`impeccable`** | **Phase 2–5 (UI/UX Craft)**: Shape visual hierarchy, typography, layout rhythm, polish, accessibility, and author `DESIGN.md`. |
| **`antislop` / `anti-slop`** | **Phase 3–5 (UI/Copy/Code Hygiene)**: Enforce anti-slop UI, Thai copywriting, contrast/a11y, mobile reflow, and comment hygiene (resolve its mode first). |
| **`ux-ui-pro`** | **Phase 2–5 (UX/UI Architecture)**: Apply pro-grade UX flows, component craft, and visual review across all screens and modals. |

- If any companion skill is **installed**, load and apply it at its phase automatically.
- If any companion skill is **not installed** in the current environment, inform the user via a clickable multiple-choice prompt offering to install it (`npx skills add ...`) or proceed using the built-in specs in `references/ux-ui-and-components.md`.
- **Mandatory Clickable Questions (`ask_question`)**: Whenever interviewing the user, grilling decisions, or requesting choices (Phase 1, Phase 2 gates, ambiguity resolution), **ALWAYS use the interactive clickable multiple-choice tool (`ask_question`)** with clear Thai options and a `(Recommended)` default first—**never** force the user to manually type long plain-text answers when clickable choices fit (the UI automatically provides an "Other" box if they want custom input).

---

## Mandatory Execution Workflow

Execute these 5 phases **in strict order**. Never skip Phase 1 or Phase 2.

### Phase 1 — Relentless Discovery Interview via Clickable Choices (Before Any Code or Plan)

Load **`grilling` / `grill-me`** (if installed) and read [`references/discovery-and-planning.md`](./references/discovery-and-planning.md). Interview the user in **structured Thai rounds (2–4 rounds, 2–4 clickable questions per round using `ask_question`)** until every ambiguity across all **9 discovery dimensions** is resolved:
1. **Domain Identity & Actors** (org type, app name, roles, end-to-end workflows)
2. **Deployment Topology** (Standalone Offline Desktop vs Hybrid Cloud Sync + Web View + Public QR Portal)
3. **Visual Theme & Brand Palette** (warm stone vs cool slate canvas + domain accent family + logo + window chrome details)
4. **Core Entities, Lifecycles & State Machines** (stages, statuses, void/refund rules, snapshot fields)
5. **Master Data & Running Numbers** (prerequisite registries for `<MasterDataReadinessBanner>`, Thai Buddhist Year-Month & station-scoped codes)
6. **Domain Calculations, Ledgers & Invariants** (authoritative formulas, rounding modes, append-only ledgers, non-negative/custody rules)
7. **Documents, Reports, Exports & Hardware** (A4/A5 PDFs, 58/80mm thermal slips, QR, canvas rubber stamps, stamp-only overlay printing, Recharts dimensions, Excel/CSV columns, USB scanner)
8. **RBAC Permission Matrix, Audit & PDPA** (`<module>.view/create/edit/void/export/manage`, separate `*.pii.reveal` & `*.files.download` permissions, Thai 13-digit National ID & sensitive PII encryption/masking, confidential attachment vault, public QR masking, retention/anonymization)
9. **Backup, Packaging & Hosting** (daily auto backup, Windows NSIS installer, Docker Compose + `pnpm host` CLI / PaaS)

**Completion criterion**: All 9 dimensions have explicit user answers (or confirmed defaults) and zero core domain rules are left guessed.

---

### Phase 2 — Architecture & Domain Blueprint Plan + Project Charter Artifacts (Approval Gate)

Synthesize Phase 1 into a complete Blueprint Plan covering:
- **System Topology & Crate/Folder Structure** (exact crate names, `com.<app>.app` identifier, data dir, optional Cloud/Web/CLI modules)
- **Design System Token Sheet** (canvas, chrome `#efede8`, surface, border, primary accent, danger, status badges, font stack, custom Swal class prefix)
- **Database Schema & State Machines** (SQLite + optional PostgreSQL tables, UUIDv7/sync columns, indexes, snapshot columns, append-only ledgers, running numbers)
- **RBAC Permission Catalog & Navigation Map** (`PERMISSIONS`, `TAB_PERMISSION_MAP`, collapsible sidebar groups, keyboard shortcuts `Alt+1..0`, `F2`, `F3`, `F11`)
- **Complete Page, Modal & Document Inventory** (every `<DataTable>`, `<Autocomplete>`, `<Modal>`, `<ThaiDateInput>`, PDF template, chart, and export)
- **Phased Implementation Roadmap & Verification Plan**

Present the Blueprint Plan and **wait for explicit user approval** before creating code.

**Mandatory First-Time Project Charter Artifacts** (create immediately upon approval, before feature coding, per [`references/discovery-and-planning.md`](./references/discovery-and-planning.md)):
1. **`plans.html`** (root) — Standalone interactive Thai HTML project tracker board (Phases, Task IDs, layer tags, target file chips, status dropdown `pending`/`in_progress`/`done`/`blocked`, live progress bar, filters, `localStorage` persistence). Update task statuses in `plans.html` as phases complete.
2. **`docs/` folder** — Structured documentation hub initialized early and kept synchronized with real code: `docs/README.md`, `docs/architecture-and-api.md`, `docs/database-schema.md`, `docs/user-guide.md`, `docs/operations-guide.md`, and `docs/hosting-guide.md` (if Hybrid/Web).
3. **`DESIGN.md`** (root) — Authoritative Design System specification for the target domain (brand tokens, surface hierarchy, `IBM Plex Sans Thai` + `.font-mono-num`, custom TitleBar & Bottom Status Bar chrome, component rules, status badge semantics, print/PDF rules, contrast targets).
4. **`AGENTS.md`** (root) — Project-specific AI engineering rules (`Project UI Rules` + `Security & Backend Rules` + `File Organization Rules`) so every future session maintains 100% parity.

**Completion criterion**: User approves the Blueprint Plan; `plans.html`, `docs/`, `DESIGN.md`, and `AGENTS.md` exist in the repository; and **Phase 0 (`chore(phase-0): Project Charter, Plans & Docs`)** is committed before application code is written.

---

### Phase 3 — Scaffold, Custom Chrome, Design System & Core Foundation

Read all applicable implementation references before writing foundation code:
- UI/UX, custom chrome, pages, modals, PDFs & micro-interactions: [`references/ux-ui-and-components.md`](./references/ux-ui-and-components.md)
- Workspace, Rust core/Tauri, SQLite, transport adapter & offline-first sync: [`references/architecture-and-backend.md`](./references/architecture-and-backend.md)
- Cloud server internals, reverse proxy SSE rules, Docker/PaaS/CLI & CI/CD (when Hybrid/Web enabled): [`references/server-and-deployment.md`](./references/server-and-deployment.md)
- Security, integrity & DO/DON'T audit checklist: [`references/security-and-guardrails.md`](./references/security-and-guardrails.md)

Build the foundation completely before domain features:
1. Initialize Cargo Workspace (`crates/<app>-core`, `src-tauri`, and `crates/<app>-server` if hybrid) + Vite 6 / React 19 / TS 5.8 / Tailwind CSS v4 (`pnpm`).
2. Configure Tauri v2 (`tauri.conf.json`: strict CSP, frameless hidden window, Thai+English NSIS config; least-privilege `capabilities/default.json`).
3. Build SQLite layer (`WAL`, `foreign_keys = ON`, dev/release `.dev` isolation, `AppPaths` including `vault/` for encrypted confidential files, additive `migrations.rs`, `with_transaction` `IMMEDIATE`, dual error logging `logs/error.log` + `error_logs` with PII redaction, `audit_logs`, daily online backup thread).
4. Build Argon2id auth, permission-based RBAC (`PERMISSIONS`, `roles`, `role_permissions`, `user_permission_overrides`, escalation + last-super-admin guards), and First-Run Setup Wizard (zero seeded passwords).
5. Build the complete frontend design system, custom desktop chrome (`index.html` `#app-splash`, frameless `<TitleBar>`, recessed bottom `<StatusBar>` / `<SyncStatusBar>`), split-screen `<LoginPage>`, mandatory `must_change_password` gate, collapsible Sidebar + Mobile Drawer, Transport Adapter, and **all** mandatory primitives (`DataTable`, `Autocomplete`, `Modal`, `ThaiDateInput`, `swal.ts`, `format.ts`, `permissions.ts`, `Loading`, `AppLogo`)—strictly following the **Modular File Separation Rules** in [`references/architecture-and-backend.md`](./references/architecture-and-backend.md) (separate files per page, modal, PDF generator, Rust command group, route group, and doc; zero God files).
6. Keep `plans.html`, `docs/`, `DESIGN.md`, and `AGENTS.md` synchronized as foundation files land.

**Completion criterion**: App boots with zero flash into custom frameless chrome, completes First-Run Setup Wizard, logs in with Argon2id + RBAC, enforces `must_change_password`, displays both custom TitleBar and Bottom StatusBar, passes `pnpm build` + `cargo test --workspace`, updates `plans.html` & `docs/`, and is committed as its named Foundation Phase commit.

---

### Phase 4 — Domain Modules, Documents, Access Control, Sync & Web View (Iterative Named Phases)

Break Phase 4 into explicit named delivery phases in `plans.html` (e.g., Master Data, Core Workflows, Documents & Reports, Access Control & Settings, Hybrid Sync & Web View). For **each** named phase:
- Consult `docs/` & `plans.html` first, then open **only** the target files required for that phase.
- Implement **strictly** the approved scope (no unrequested functions or extra features).
- Run thorough unit/integration tests + `pnpm build` (+ `pnpm build:web` if enabled) + edge-case & UI/security inspection.
- Update `plans.html` and affected `docs/*.md`, then create a dedicated **named phase Git commit** (`feat(phase-N): <Phase Name> — <summary>`) before starting the next phase.

Core milestone groups (only build what was approved in Phase 2):
1. **Master Data & Readiness Banner**: Soft-deactivation (`is_active`), unique uppercase codes, `<DataTable>`, `<Autocomplete>`, and Dashboard `<MasterDataReadinessBanner>`.
2. **Core Operational Workflows**: Authoritative Rust calculators & state machines in `crates/<app>-core` (TS preview mirror only), `F2`/`Ctrl+N` primary entry & `F3`/`Ctrl+K` quick-lookup/scan bar, transactional writes + `audit_logs` + snapshot columns + station-scoped running numbers, multi-stage void guards.
3. **PDF Preview Modals, Charts & Exports**: Lazy-loaded `pdfmake` + Thai TTF + vector-exact `pdfQr.ts` + `<canvas>` rubber stamps + slam animation + optional stamp-only alignment mode + thermal 58/80mm modal (`Ctrl+P`/`Ctrl+S`), `recharts`, and batched `xlsx`/`.csv` exports confined to `exports/`.
4. **Access Control & Settings**: Dedicated `AccessControlPage` (Users + 3-state Override Matrix + Roles grouped checkbox matrix) and 2-column `SettingsPage` (General, Printing/Signers, Password, Audit Log, Error Log, Backup/Restore with native `.db` dialog, Two-Tier Reset requiring `"RESET"` + Admin Password + safety snapshot).
5. **Hybrid Cloud Sync, Web View & Hosting Stack (if selected)**: Follow [`references/server-and-deployment.md`](./references/server-and-deployment.md) to implement Transactional Outbox (`db/outbox.rs`), Tokio sync worker (Immediate Push + SSE + 30s fallback), Hybrid Conflict Policy + Conflict Queue UI, 4-step Legacy Migration Wizard with parity checks, `crates/<app>-server` (with `dev_server` example, 3 auth extractors, dual rate limiters, SSE broadcaster), `HttpApiTransport` + `RuntimeCapabilities` (`readOnlyMode` default on Web), dual multi-stage Dockerfiles (`Dockerfile` + `Dockerfile.web`), SSE-safe Nginx/Caddy configs, composable `docker-compose.yml` overlays/profiles + `auto-backup.sh`, `pnpm host` CLI + OS installers, `railway.toml` / `public/_headers`, and GitHub Actions (`ci.yml` + `docker-publish.yml`).

**Completion criterion**: Every approved module works end-to-end, has passed its per-phase test & audit gate, updated `plans.html`/`docs/`, and has its own clean named Git commit.

---

### Phase 5 — Hardening, Documentation Sync, DO/DON'T Audit & Finish Gate

Audit every file against [`references/security-and-guardrails.md`](./references/security-and-guardrails.md) and [`references/ux-ui-and-components.md`](./references/ux-ui-and-components.md), update `plans.html` (all completed tasks marked `done`) and `docs/*.md` to reflect final implemented schema/commands/APIs, then pass all verification commands:
- `pnpm build` (Desktop TS + Vite)
- `pnpm build:web` (if Web View enabled — verify `dist-web/_headers` & `_redirects`)
- `cargo test --workspace` (Core math, RBAC, SQLite transactions/backups, and PG/Sync simulation if hybrid)

**Completion criterion**: Zero build/type/test failures, `plans.html` (100%) + `docs/` + `DESIGN.md` + `AGENTS.md` are up to date, 100% compliance across all checklists, and the final named Hardening & Release Verification phase commit is created.

---

## High-Level DO THIS / DON'T DO THIS Quick Card

> Full rules and checklists live in [`references/ux-ui-and-components.md`](./references/ux-ui-and-components.md) and [`references/security-and-guardrails.md`](./references/security-and-guardrails.md).

| Area | DO THIS | DON'T DO THIS |
| :--- | :--- | :--- |
| **Interview & Companion Skills** | Always use **`grilling`/`grill-me`**, **`ponytail`**, **`impeccable`**, **`antislop`**, and **`ux-ui-pro`** at their phases, and ask all Phase 1 / decision questions via **clickable multiple-choice (`ask_question`)** with `(Recommended)` first. | Dump long plain-text question walls that force the user to type answers manually, or skip installed companion UI/UX skills. |
| **Planning & Docs** | On first-time project start, run the 9-dimension Thai Discovery Interview, get Blueprint approval, and create `plans.html`, `docs/` (`README`, `architecture-and-api`, `database-schema`, `user-guide`, `operations-guide`, `hosting-guide`), `DESIGN.md`, and `AGENTS.md` before coding. | Jump straight into coding with guessed domain rules, skip `plans.html`/`docs/`/`DESIGN.md`/`AGENTS.md`, or leave docs stale at the end. |
| **File Organization** | Enforce strict modular file separation: 1 file per page, per modal, per PDF generator, per hook, per Rust command/route module, and per doc category. | Dump multiple modals, PDF generators, calculators, API types, or Rust command domains into giant monolithic God files. |
| **Phase Commits & Testing** | Give every phase an explicit name in `plans.html`, run thorough tests + builds + audit checks at the end of EVERY phase, update `plans.html`/`docs/`, and create a dedicated phase-named Git commit. | Batch multiple phases into one giant commit, skip per-phase testing, or commit failing/unverified code. |
| **Docs-First Navigation** | Read `docs/`, `plans.html`, `DESIGN.md`, and `AGENTS.md` first, then open only the exact target files to change. | Recursively scan or read the entire codebase before making targeted edits. |
| **Strict Scope** | Build strictly the functions and features approved by the user; propose any new idea via `ask_question` first. | Add unrequested functions, extra pages, buttons, endpoints, or speculative features the user never asked for. |
| **Latest Dependencies & Changelog** | Install the **latest stable version** of every npm package, Rust crate, Docker image, and CI Action at scaffold time; synchronize SemVer across manifests and record every change in `CHANGELOG.md` before every new version or installer build (`pnpm build:installer`). | Hardcode outdated dependency versions from old templates, or ship a new version/installer without documenting what changed in `CHANGELOG.md`. |
| **Windows NSIS Installer** | Ship a custom bilingual Thai/English NSIS template (`src-tauri/nsis/`) supporting `currentUser` install, strict SemVer No-Downgrade block, **Update** (auto `preupdate` DB backup), **Repair** (binaries + WebView2 + shortcuts + Registry without touching data), and **Reinstall** (optional guarded Factory Clean with `preclean` backup). | Ship a bare default installer that allows silent downgrades, lacks Repair/Update maintenance choices, or wipes SQLite data without creating a `preupdate`/`preclean` backup first. |
| **One-Stop Server Bootstrap** | Provide GitHub 1-line installers (`deploy/install.sh` / `install.ps1`) that run a pre-flight readiness check, **ask explicit user consent** before auto-installing missing OS prerequisites (Git, Docker, Node, pnpm), clone the repo, and launch `pnpm host`. | Require manual pre-installation of Docker/Node/Git on a blank server, or silently install OS packages / alter firewall rules without user permission. |
| **Brand Logo & Chrome** | Craft a macOS/iOS squircle RGBA logo (`256×256` `logo.png`/`public/logo.png` + `512×512` Tauri icons, ~22–24% rounded corners, vertical brand gradient, inset highlight bevel, centered minimalist off-white glyph); pair with frameless `<TitleBar>` (traffic lights, `F11`) and recessed bottom `<StatusBar>` on both Login and Main shells. | Use rectangular non-transparent logos, cluttered clip-art/tiny text inside the icon, default OS window borders, skip the bottom status bar, or flash a blank WebView on boot. |
| **Tables** | Render every list/history/master/audit/report table with `<DataTable<T>>` (`sortValue`, `searchValue`, `filterSlot`, pagination, `<TableSkeleton>`, `.font-mono-num`). | Hand-build `<table>` for list views (reserve raw `<table>` strictly for inline multi-row editors or print layouts). |
| **Pickers** | Use portal `<Autocomplete>` (`z-[70]`, flip-aware, capture-phase `Esc`, `sublabel`/`keywords`) for all dynamic entities; use `<select>` only for 2–6 closed enums. | Put master/dynamic data in `<select>` or allow dropdown `Esc` to close a parent `<Modal>`. |
| **Dates & Dialogs** | Use `<ThaiDateInput>` (พ.ศ. display, ISO storage), `<Modal>` (Enter/Ctrl+Enter/Esc + `!saving` guard), and custom-themed `swal.*`. | Use `<input type="date">`, `window.alert`, `window.confirm`, `window.prompt`, or unguarded submit handlers. |
| **Documents & QR** | Lazy-load `pdfmake` + Thai TTF, use vector-exact `pdfQr.ts`, `<canvas>` stamps, `Ctrl+P`/`Ctrl+S` preview modal, and batched `xlsx` export. | Bundle giant font files eagerly on startup or rely on `pdfmake`'s shrunk default QR sizing. |
| **Domain Math & State** | Compute persisted math & state machines authoritatively in Rust `crates/<app>-core`; mirror in TS only for live preview; store `*_snapshot` columns. | Trust client-computed totals, allow invalid state jumps, or mutate historical ledger rows. |
| **Auth & RBAC** | Enforce `require_permission` in Rust on every protected command/route; Argon2id; First-Run Setup Wizard; 3-state overrides; escalation & last-super-admin guards. | Seed `admin`/`admin1234`, rely on frontend-only permission checks, or allow deleting the last `super_admin`. |
| **PDPA, PII & Confidential Files** | Encrypt high-sensitivity PII (e.g., 13-digit National ID) with AEAD (`AES-256-GCM`) + keyed HMAC blind index + masked display; store sensitive files encrypted under UUIDv7 names in private `vault/` (never `public/`); enforce backend RBAC (`*.pii.reveal`, `*.files.download`) + `audit_logs` on every view/reveal/download; redact PII from logs. | Store plaintext National IDs in DB/logs, preload unmasked PII in list APIs, place confidential attachments in public/static folders, or skip permission checks on file download/preview endpoints. |
| **DB & Filesystem** | Use parameterized SQL, `IMMEDIATE` transactions, additive migrations, dual error log, `audit_logs`, sanitized filenames, canonicalized `exports/` open check, and pre-restore/pre-reset safety backups. | Interpolate SQL, overwrite live DBs without safety snapshots, allow `../` paths, or let local `.db` restore overwrite Cloud in Online mode. |
