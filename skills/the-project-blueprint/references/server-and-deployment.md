# Cloud Sync Server, Reverse Proxy, Self-Hosting & PaaS Deployment Blueprint

Load this reference whenever the project enables **Hybrid Cloud Sync**, **Browser Web View**, **Public QR Portal**, or **Self-Hosted / PaaS Deployment**. Every crate, environment variable, reverse-proxy rule, Docker overlay, and CI workflow below is verified for production parity.

---

## 1. Cloud Server Crate (`crates/<app>-server`)

### 1.1 Rust Dependencies (`crates/<app>-server/Cargo.toml`) — Always Latest Stable
> **Version Rule**: Never pin outdated crate or base-image versions from old templates. Resolve the **latest stable version** of every crate via `cargo add` (and latest LTS/stable Docker base images) at scaffold time, then verify with `cargo test --workspace`.

- **Workspace Shared Core**: `<app>-core = { path = "../<app>-core" }` (Argon2id, RBAC `PERMISSIONS`, calculators, validation, `sync_rules`, `CoreError`).
- **HTTP & Async Runtime**:
  - `axum` (latest stable, `features = ["macros"]`)
  - `tokio` (latest stable, `features = ["macros", "rt-multi-thread", "signal", "sync", "time"]`)
  - `tokio-stream` (`sync`), `futures-core`
  - `tower` (`util`), `tower-http` (`cors`, `compression-gzip`, `trace`, `limit`)
- **Database (Pure-Rust TLS — zero OpenSSL dev dependency)**:
  - `sqlx` (latest stable, `default-features = false`, `features = ["runtime-tokio", "tls-rustls", "postgres", "migrate", "macros", "uuid", "chrono", "json"]`)
- **Auth & Crypto**:
  - `jsonwebtoken` (HS256 access tokens)
  - `sha2`, `base64`, `rand` (32-byte URL-safe rotating refresh tokens stored as SHA-256 hex)
- **Observability & Env**:
  - `tracing`, `tracing-subscriber` (`env-filter`, `json`), `dotenvy`
- **Dev / Integration Testing**:
  - `postgresql_embedded` (powers 1-command zero-Docker `dev_server` AND isolated Postgres tests)
  - `http-body-util`, `reqwest` (`json`, `stream`, `rustls-tls`)

### 1.2 Startup, Configuration & Graceful Shutdown (`src/main.rs`, `src/config.rs`)
- Load `.env` via `dotenvy::dotenv()` (OS environment variables take precedence).
- Initialize `tracing_subscriber` with `EnvFilter` (`RUST_LOG`) and `LOG_FORMAT=json` (Docker/PaaS) or `pretty` (local dev).
- **Bind Address Resolution Precedence**:
  1. Explicit `BIND_ADDR` (if non-empty, e.g., `127.0.0.1:8080`)
  2. Platform-injected `PORT` (`0.0.0.0:$PORT` — Railway / Fly.io / Render compatibility)
  3. Fallback `0.0.0.0:8080`
- **Complete Environment Contract (`.env.example`)**:
  - `DATABASE_URL` (**required**, non-empty; `?sslmode=require` on managed cloud Postgres)
  - `JWT_SECRET` (**required**, length `>= 32` characters)
  - `PII_ENCRYPTION_KEY` / `PII_HMAC_KEY` (**required when storing high-sensitivity PDPA PII / encrypted vault files**, `>= 32` random bytes, never committed or logged)
  - `BIND_ADDR` / `PORT`
  - `CORS_ORIGINS` (comma-separated allowlist in production; empty logs a warning and allows `*` for local dev only)
  - `BOOTSTRAP_TOKEN` (optional `X-Bootstrap-Token` header guarding one-shot `POST /api/v1/setup/bootstrap`)
  - `ACCESS_TOKEN_TTL_SECS` (default `900`s = 15 min, min `60`)
  - `REFRESH_TOKEN_TTL_DAYS` (default `30` days, min `1`)
  - `DB_MAX_CONNECTIONS` (default `16`, `PgPoolOptions::acquire_timeout(10s)`)
  - `RUN_MIGRATIONS` (default `true`; runs compile-time embedded `sqlx::migrate!("./migrations")`)
  - `AUTH_RATE_LIMIT_MAX` (`30`) / `AUTH_RATE_LIMIT_WINDOW_SECS` (`60`)
  - `PUBLIC_QR_RATE_LIMIT_MAX` (`60`) / `PUBLIC_QR_RATE_LIMIT_WINDOW_SECS` (`60`)
  - `WEB_WRITE_ENABLED` (default `false` — keeps Web View Read-Only unless explicitly enabled)
  - `LOG_FORMAT` (`pretty` | `json`), `RUST_LOG`
- **Graceful Shutdown**: `axum::serve(listener, app).with_graceful_shutdown(...)` listening via `tokio::select!` for both `ctrl_c` and Unix `SIGTERM`.

### 1.3 Router, Middleware, Rate Limiter & Error Contract (`src/lib.rs`, `src/state.rs`, `src/error.rs`)
- **Router Layer Stack**:
  - `GET /health`: executes `SELECT 1` against `PgPool`; returns `{ status: "ok", version, db: "ok" }` or `503 Service Unavailable`.
  - `GET /api/v1/web/config`: minimal unauthenticated boot endpoint exposing ONLY `{ is_initialized, <org>_name, read_only_mode, version, capabilities }` (`WebFeatureCapabilities::from_write_flag(web_write_enabled)`).
  - Global middleware layers on `Router`:
    1. `security_headers_middleware`: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`
    2. `RequestBodyLimitLayer::new(10 * 1024 * 1024)` (10 MiB max for migration/sync batches)
    3. `CompressionLayer::new()` (gzip)
    4. `CorsLayer` (methods `GET/POST/PUT/DELETE/OPTIONS`; headers `Authorization`, `Content-Type`, `Accept`, `X-Bootstrap-Token`; explicit origin list in production)
    5. `TraceLayer::new_for_http()`
- **3 Typed Axum Auth Extractors (`src/middleware/auth.rs`)**:
  1. `AuthContext`: Parses `Authorization: Bearer <jwt>` → live DB query joining `users` + `roles` + `role_permissions` + `user_permission_overrides` (verifying `is_active = true`, `deleted_at IS NULL`, `must_change_password = false`). Exposes:
     - `require_permission(perm)` / `require_any_permission(perms)`
     - **`ensure_web_write_allowed(web_write_enabled)`**: permits Desktop stations (`device_id.is_some()`), blocks Browser Web View (`device_id.is_none()`) with `403` when `WEB_WRITE_ENABLED=false`.
  2. `AuthContextAllowPasswordChange`: Used strictly on `/auth/me`, `/auth/logout`, `/auth/change-password`.
  3. `SseAuthContext`: Accepts `Authorization: Bearer` header **or** `?access_token=` query param (required for browser `EventSource`).
- **Dual Sliding-Window `RateLimiter` (`src/state.rs`)**: Separate `auth_limiter` and `public_qr_limiter` instances using `Mutex<HashMap<String, VecDeque<Instant>>>` with periodic stale-bucket eviction whenever `buckets.len() > 4096`.
- **Structured Thai JSON Errors (`src/error.rs`)**: Every failure returns `{ "error": { "code": "<UPPER_SNAKE>", "message": "<polite Thai message>" } }`. Automatically maps PostgreSQL SQLSTATE codes (`23505` unique → `409 CONFLICT`, `23503` FK → `400 BAD_REQUEST`, `23514` check → `400 BAD_REQUEST`) and logs internal/DB details only to `tracing::error!`.

### 1.4 Real-Time SSE & Sync Routes (`services/broadcaster.rs`, `routes/stream.rs`, `routes/sync.rs`)
- **Per-Tenant Broadcaster**: `RwLock<HashMap<Uuid, broadcast::Sender<SyncNotification>>>` (capacity `256` per tenant).
- **Push → Broadcast**: `POST /api/v1/sync/push` processes idempotent batches via `sync_engine::process_push_batch`; whenever `applied_count > 0`, calls `state.broadcaster.notify(tenant_id, latest_seq, device_id)`.
- **Pull**: `GET /api/v1/sync/pull?cursor=<seq>&limit=<200>` returns ordered delta events after `cursor`.
- **SSE Stream (`GET /api/v1/sync/stream`)**:
  - Sends initial `event: connected` with `{ tenant_id, latest_seq }`.
  - Streams `event: sync_update` for every broadcast notification.
  - Emits `event: resync` on `RecvError::Lagged(skipped)` so clients recover cleanly without missing deltas.
  - Configures `KeepAlive::new().interval(Duration::from_secs(20)).text("heartbeat")` to keep proxies/tunnels alive.

### 1.5 One-Command Zero-Docker Local Dev Server (`examples/dev_server.rs`)
- Provide `pnpm server:dev` (`cargo run -p <app>-server --example dev_server`):
  - Uses `DATABASE_URL` if set; otherwise auto-downloads/starts persistent `postgresql_embedded` locally, creates `<app>_dev` database, runs `MIGRATOR`, serves `127.0.0.1:8080`, and stops Postgres cleanly on `Ctrl+C`.

---

## 2. Containerization & Reverse Proxy Specifications

### 2.1 API Multi-Stage `Dockerfile`
1. **Builder (`rust:1-slim-bookworm`)**:
   - Generate a container-scoped `Cargo.toml` including **only** `crates/<app>-core` and `crates/<app>-server` (excluding `src-tauri` so GUI/WebKit packages are never built!).
   - Copy `crates/<app>-core` and `crates/<app>-server` (including `migrations/`).
   - Run `cargo build --release -p <app>-server --bin <app>-server && strip /app/target/release/<app>-server`.
2. **Runtime (`debian:bookworm-slim`)**:
   - Install `ca-certificates` + `curl`; create dedicated non-root system group/user (`<app>`).
   - Copy stripped binary to `/usr/local/bin/<app>-server`, switch to `USER <app>`.
   - `ENV PORT=8080 RUN_MIGRATIONS=true LOG_FORMAT=json RUST_LOG=<app>_server=info,tower_http=info`.
   - `HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 CMD curl -fsS "http://127.0.0.1:${PORT:-8080}/health" || exit 1`.

### 2.2 Web View Multi-Stage `Dockerfile.web`
1. **Builder (`node:22-slim`)**:
   - `corepack enable && corepack prepare pnpm@10 --activate`, `pnpm install --frozen-lockfile`.
   - Set **`ENV VITE_API_BASE_URL=""`** so the Web View makes same-origin `/api/v1/*` requests through Nginx (eliminating cross-origin CORS complexity in self-hosted stacks).
   - Run `pnpm build:web` (outputs `dist-web/`).
2. **Runtime (`nginx:1.27-alpine`)**:
   - Replace default config with `deploy/nginx/default.conf`, copy `dist-web` to `/usr/share/nginx/html`.
   - `HEALTHCHECK` via `wget -qO- http://127.0.0.1:80/health`.

### 2.3 Mandatory Reverse Proxy SSE & Cache Rules
- **Nginx (`deploy/nginx/default.conf`)**:
  - `client_max_body_size 12m;` (gives headroom above the 10 MiB API limit for migration batches).
  - `gzip on;` for text/css/json/js/xml/svg (`gzip_min_length 1024`).
  - **CRITICAL — SSE Location (`location = /api/v1/sync/stream`)**:
    - `proxy_pass http://api:8080; proxy_http_version 1.1; proxy_set_header Connection "";`
    - `proxy_buffering off; proxy_cache off; add_header X-Accel-Buffering no;`
    - `proxy_read_timeout 3600s; proxy_send_timeout 3600s;`
  - `location /api/` → `http://api:8080` (`proxy_read_timeout 120s`, forward `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`).
  - `location = /health` → `http://api:8080/health`.
  - `location /assets/` → `expires 1y; add_header Cache-Control "public, immutable"; try_files $uri =404;`
  - `location = /index.html` & `location /` (SPA `try_files $uri $uri/ /index.html`) → **`Cache-Control: no-cache, no-store, must-revalidate`** so browsers immediately pick up newly deployed Vite asset hashes!
- **Caddy (`deploy/caddy/Caddyfile.template`)**:
  - `encode gzip`
  - **CRITICAL — SSE Handler**: `@sse path /api/v1/sync/stream` → `reverse_proxy api:8080 { flush_interval -1 }`
  - `handle /api/*` and `handle /health` → `reverse_proxy api:8080`
  - Fallback `handle` → `reverse_proxy web:80`

---

## 3. Composable Self-Hosted Docker Stack & Automated DB Backups

### 3.1 Base `docker-compose.yml` + 3 Overlays + 4 Profiles
Structure the self-hosted stack modularly so one codebase serves LAN HTTP, Public HTTPS (Caddy), Zero-Port Cloudflare Tunnel, Local Postgres, and External Managed Postgres (Supabase/Neon/RDS):
- **Base services (`docker-compose.yml`)**:
  - `api`: defaults to GHCR image (`${API_IMAGE:-ghcr.io/<owner>/<app>-api:latest}`), `env_file: .env.docker`, `extra_hosts: ["host.docker.internal:host-gateway"]` (allows reaching host-installed Postgres), `/health` healthcheck.
  - `web`: defaults to GHCR image (`${WEB_IMAGE:-ghcr.io/<owner>/<app>-web:latest}`), `depends_on: api (service_healthy)`, `/health` healthcheck.
- **Profiles**:
  - `local-db`: `postgres:16-alpine` with named volume `<app>_pgdata` + `pg_isready` healthcheck.
  - `https`: `caddy:2-alpine` mounting `./deploy/caddy/Caddyfile:ro` on ports `80`, `443`, `443/udp`.
  - `tunnel`: `cloudflare/cloudflared:latest` (`tunnel --no-autoupdate run --token "${CLOUDFLARE_TUNNEL_TOKEN}"`) — zero open firewall ports!
  - `auto-backup`: `postgres:16-alpine` running `deploy/scripts/auto-backup.sh` with `./deploy/backups:/backups`.
- **Overlay Files (`deploy/`)**:
  - `deploy/docker-compose.build.yml`: builds `api` (`Dockerfile`) & `web` (`Dockerfile.web`) locally (`IMAGE_SOURCE=build`).
  - `deploy/docker-compose.http.yml`: publishes `${HOST_PORT:-8080}:80` on `web` (`PROXY_MODE=http`).
  - `deploy/docker-compose.local-db.yml`: adds `api.depends_on.postgres: service_healthy` (`DB_MODE=local`).

### 3.2 Atomic Scheduled PostgreSQL Backups (`deploy/scripts/auto-backup.sh`)
- Runs `pg_dump "$DATABASE_URL" --clean --if-exists | gzip -9 > "$TMP_FILE" && mv "$TMP_FILE" "$OUT_FILE"` (atomic write; deletes `.tmp` on failure).
- Prunes files older than `BACKUP_RETENTION_DAYS` (default `14`).
- Supports `--once` for immediate manual backup; otherwise schedules via BusyBox `crond -f -l 6` using `BACKUP_CRON` (default `0 2 * * *`).

### 3.3 One-Stop Service Docker Host Manager (`pnpm host` / `scripts/host-cli.mjs`) & 1-Line Installers

Build the complete interactive Thai terminal host manager with `@clack/prompts`, cleanly split across `scripts/host-cli.mjs` + `scripts/host-cli/{docker,env,network,operations,wizard}.mjs` + `env.test.mjs`:

#### System Pre-Flight Gate (`runSystemPreflight`)
Runs automatically on every `pnpm host` launch before showing the menu:
1. Checks **Node.js `>= 18`**, **Docker CLI**, **Docker Compose v2**, **Docker Daemon**, and presence of all **9 required Docker/deploy files** (`Dockerfile`, `Dockerfile.web`, `docker-compose.yml`, `deploy/nginx/default.conf`, `deploy/docker-compose.{http,local-db,build}.yml`, `deploy/caddy/Caddyfile.template`, `deploy/scripts/auto-backup.sh`).
2. When Docker CLI exists but Daemon is stopped on Windows/macOS, offers **1-click auto-start Docker Desktop** (`Docker Desktop.exe` / `open -a Docker`) with a `waitForDockerDaemon(45000, 2000)` spinner.

#### Day-1 Setup & Deploy Wizard (5 Interactive Groups in `wizard.mjs`)
1. **Group 1 — Docker Image Source (`IMAGE_SOURCE`)**:
   - `prebuilt` *(Recommended)*: Pulls pre-built `ghcr.io/<owner>/<app>-api:latest` + `<app>-web:latest` (~30s deploy even on a **1 GB RAM VPS**; offers automatic fallback to local `build` if GHCR pull fails).
   - `build`: Applies `-f deploy/docker-compose.build.yml` overlay to build `<app>-api:local` & `<app>-web:local` from local source.
2. **Group 2 — PostgreSQL Database + Live Connection Test + Auto Daily Backup**:
   - **`external` PostgreSQL**: Supports either field-by-field input (`Host`, `Port`, `Database`, `Username`, `Password`, `sslmode: prefer|require|disable`) OR full `DATABASE_URL` paste. Auto-detects `localhost`/`127.0.0.1`/`::1` and offers rewriting to `host.docker.internal` (URL-encoding credentials). Runs a **real live test from inside Docker's network** (`docker run --rm --add-host=host.docker.internal:host-gateway -e PGCONNECT_TIMEOUT=8 postgres:16-alpine psql <url> -tAc "SELECT version();"`) with retry / edit / fallback-to-local loop!
   - **`local` Docker PostgreSQL 16**: Generates strong password; inspects `findLocalPostgresVolume()` for an existing `<app>_pgdata` volume and warns/offers volume removal if the password changed (preventing silent `unhealthy` API crashes).
   - **Auto Daily Backup**: Prompts `AUTO_BACKUP_ENABLED` (`0 2 * * *` default, configurable retention `1–365` days, default `14`, writing atomic `deploy/backups/<app>_auto_*.sql.gz`).
3. **Group 3 — Access Mode, Domain & HTTPS (`PROXY_MODE`, 3 Modes with Live Preflight)**:
   - **`https` (VPS + Domain via Caddy Auto-HTTPS)**: Auto-fetches server Public IPv4 (`api.ipify.org` → `ipv4.icanhazip.com` → `ifconfig.me/ip`), displays required DNS `A` record, **verifies live DNS via `dns.resolve4(domain)`** until matched, checks ports `80`/`443` via `checkPortAvailable()`, detects **Linux UFW (`detectLinuxUfw`)** and offers automatic `ufw allow 80/tcp` & `443/tcp`, generates `deploy/caddy/Caddyfile` from template (`flush_interval -1` on SSE).
   - **`tunnel` (LAN/NAT behind router, zero port forwarding)**: Prompts for `CLOUDFLARE_TUNNEL_TOKEN` + public hostname pointing to `http://web:80`.
   - **`http` (LAN / Localhost)**: Prompts `HOST_PORT` (default `8080`), validates TCP port availability via `net.createServer()`, adds `-f deploy/docker-compose.http.yml`, exposes single-port Nginx proxy on `http://localhost:<port>` and all detected LAN IPv4 addresses (`os.networkInterfaces()`).
4. **Group 4 — Security, Tokens & Web Capabilities**: Auto-generates 48-char alphanumeric `JWT_SECRET`, configures `WEB_WRITE_ENABLED` (Read-Only vs Read/Write), optional `BOOTSTRAP_TOKEN`, `CORS_ORIGINS`, and `LOG_FORMAT`.
5. **Group 5 — Deploy, Health Poll, First-Tenant Bootstrap & Station Onboarding Card**:
   - Writes `.env.docker` with `mode: 0o600` (masking DB passwords in terminal output).
   - Brings up stack via composable `buildComposeArgs(config, ...)` (selecting overlays & profiles automatically) and polls `waitForHealth(url, 60000, 2000)`.
   - Queries `/api/v1/web/config`; if `!is_initialized`, runs interactive **First-Tenant Bootstrap** (`POST /api/v1/setup/bootstrap` with `X-Bootstrap-Token`).
   - Prints the **Station Onboarding Card** showing Web URL, Desktop Sync URL, LAN IPs, and exact steps to connect Desktop stations (`S1`, `S2`, ...).

#### Day-2 Operations Menu (9 Actions in `operations.mjs`)
1. `setup`: Re-run full Setup & Deploy Wizard.
2. `edit_settings`: Granular single-setting editor (toggle `WEB_WRITE_ENABLED`, switch `IMAGE_SOURCE`, toggle Auto Backup, change port/domain/tunnel, edit `CORS_ORIGINS`, switch DB, rotate tokens, change `LOG_FORMAT`) → saves `.env.docker` and restarts immediately.
3. `station_card`: Reprint Station Onboarding Card (URL, LAN IPs, Desktop setup steps).
4. `status`: Runs `docker compose ps` + live `/health` + `/api/v1/web/config` summary box.
5. `logs`: Service picker (`all`, `api`, `web`, `postgres`, `caddy`, `cloudflared`, `db-backup`) running `logs -f --tail=100`.
6. `services`: `Start (up -d)`, `Restart`, `Stop`, `Down` (with confirmation clarifying DB volumes remain preserved).
7. `backup`: Manual `.sql` dump (`pg_dump --clean --if-exists` via `exec -T postgres` for local OR ephemeral `postgres:16-alpine` container for external DB) + **Restore** supporting **both** `.sql` and gzipped `.sql.gz` files from Auto Daily Backup!
8. `bootstrap`: Standalone idempotent First-Tenant Bootstrap (checks `is_initialized` first).
9. `update`: Update & Rebuild supporting GHCR pull (`pull && up -d --force-recreate`), Cached Local Build (`up -d --build --force-recreate`), or Clean No-Cache Build (`build --no-cache && up -d --force-recreate`).

#### Zero-Manual-Install 1-Line GitHub Bootstrap Installers (With System Pre-Flight & Explicit User Consent)
Enable standing up the entire server on a **completely blank machine** straight from GitHub without manually installing Git, Docker, Node.js, or pnpm beforehand:
- **Linux VPS (`deploy/install.sh`)**:
  ```bash
  curl -fsSL https://raw.githubusercontent.com/<owner>/<repo>/main/deploy/install.sh | bash
  ```
- **Windows Server / Desktop (`deploy/install.ps1`)**:
  ```powershell
  irm https://raw.githubusercontent.com/<owner>/<repo>/main/deploy/install.ps1 | iex
  ```
- **Mandatory Consented Pre-Flight & Auto-Install Flow** (both `install.sh` and `install.ps1`):
  1. **System Readiness Check First**: Inspect the host and display a clear `[✓] / [✗]` report for `git`, `curl` (Linux), `Docker Engine / Docker Desktop`, `Docker Compose v2`, `Docker Daemon` status, `Node.js LTS`, and `pnpm`—listing **exactly** which components are missing.
  2. **Explicit User Permission Gate**: Before installing ANY missing OS package, starting Docker Desktop, or modifying firewall rules (`ufw allow 80/443`), show the exact actions to be performed and **ask for explicit user confirmation** (`[Y/n]` reading from `/dev/tty` on Linux so `curl | bash` stays interactive; `Read-Host` on Windows). If the user declines, print clean manual install commands and exit safely without altering the host.
  3. **Automated Install & Handoff**: Once approved, install **only** the missing prerequisites at their **latest LTS/stable versions** (`winget` on Windows; `apt`/`dnf`/`get.docker.com`/NodeSource LTS on Linux; `corepack enable` for latest `pnpm`), clone (or `git pull --ff-only`) the repository from GitHub, run `pnpm install`, and seamlessly launch `pnpm host < /dev/tty` into the 5-group Day-1 Setup Wizard!

---

## 4. Managed PaaS, Static Web View & GitHub Actions CI/CD

### 4.1 Managed PaaS Option (Railway / Fly.io + Cloudflare Pages)
- **`railway.toml`** (API): `builder = "DOCKERFILE"`, `dockerfilePath = "Dockerfile"`, `healthcheckPath = "/health"`, `healthcheckTimeout = 30`, `restartPolicyType = "ON_FAILURE"`, `restartPolicyMaxRetries = 5`. Leave `BIND_ADDR` unset so the server binds `0.0.0.0:$PORT`.
- **Static Web View Hosting** (Cloudflare Pages / Netlify): Build command `pnpm build:web`, output directory `dist-web`, env `VITE_API_BASE_URL=https://api.<domain>`, automatically shipping:
  - `public/_headers`: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`, `Strict-Transport-Security: max-age=31536000; includeSubDomains`, strict `Content-Security-Policy` (`frame-ancestors 'none'`, `blob:`/`data:` for PDF/img/font only), immutable `/assets/*`, `no-cache` `/index.html`.
  - `public/_redirects`: `/* /index.html 200`.

### 4.2 GitHub Actions Workflows (`.github/workflows/`)
1. **`ci.yml`** (on push to `main` & PRs, `concurrency` cancel-in-progress):
   - `frontend`: `pnpm install --frozen-lockfile` → `pnpm build` → `pnpm build:web` → verify `dist-web/{index.html,_headers,_redirects}`.
   - `rust-core-and-server`: PostgreSQL 16 service container → `cargo test -p <app>-core` → `cargo test -p <app>-server --lib` → isolated test DBs for `pg_migrations`, `api_integration`, and `sync_simulation` (`--include-ignored`).
   - `tauri-backend`: `windows-latest` → `cargo test -p <app>`.
   - `docker-build`: Buildx verification of `./Dockerfile`.
2. **`docker-publish.yml`** (on `main`, `v*` tags, `workflow_dispatch`; `packages: write`):
   - Matrix publishing BOTH `api` (`Dockerfile` → `ghcr.io/<owner>/<app>-api`) and `web` (`Dockerfile.web` → `ghcr.io/<owner>/<app>-web`) with `docker/metadata-action@v5` (`latest`, semver, `sha-`) and per-image GHA cache scopes.

---

## 5. Custom Windows NSIS Desktop Installer (`src-tauri/nsis/`)

Configure `src-tauri/tauri.conf.json` (`bundle.windows.nsis`) with `installMode: "currentUser"` (zero Admin UAC prompt, installs to `%LOCALAPPDATA%\Programs\<ProductName>`), `languages: ["Thai", "English"]`, `displayLanguageSelector: false`, `compression: "lzma"`, `webviewInstallMode: { "type": "downloadBootstrapper" }`, `installerIcon`, `headerImage: "nsis/header.bmp"`, `sidebarImage: "nsis/sidebar.bmp"`, `template: "nsis/installer.nsi"`, and `startMenuFolder`.

### 5.1 Required Installer Files (`src-tauri/nsis/`)
1. **`installer.nsi`**: Custom Tauri v2 Handlebars NSIS template (`ManifestDPIAware true`, `PerMonitorV2`, LZMA solid compression, `CheckIfAppIsRunning` auto-close before install/uninstall, Desktop Shortcut + immediate non-elevated Launch via `nsis_tauri_utils::RunAsUser` on Finish Page).
2. **`maintenance-page.nsh`**: Custom `nsDialogs` Maintenance Mode GUI page displayed automatically when an existing installation is detected in interactive mode.
3. **`thai-strings.nsh`**: UTF-8 bilingual `${LANG_THAI}` + `${LANG_ENGLISH}` `LangString` catalog for every warning, maintenance option, backup status line, and finish checkbox.
4. **`header.bmp` (`150×57`)** & **`sidebar.bmp` (`164×314`)**: Branded installer bitmaps matching the app's squircle logo palette.

### 5.2 Existing-Install Detection, Strict No-Downgrade & 3 Maintenance Modes
In `.onInit`, read `DisplayVersion` from `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\<ProductName>` and compare via `nsis_tauri_utils::SemverCompare "${VERSION}" $ExistingVersion`:
- **Older installer (`-1`) — Strict No-Downgrade Block**: Immediately displays localized `MB_ICONSTOP` warning (or writes console error in silent mode) and executes `Abort` so an older installer can never corrupt a newer database schema.
- **Newer installer (`1`)**: Sets `$IsExistingInstall = 1` and pre-selects **Update**.
- **Same version (`0`)**: Sets `$IsExistingInstall = 1` and pre-selects **Repair**.
- **Fresh machine**: Skips Maintenance Page and runs normal first-time install.

When `$IsExistingInstall = 1` (interactive mode), show `maintenance-page.nsh` with 3 radio modes + 1 guarded checkbox:
1. **Update (`อัปเดตโปรแกรม — แนะนำสำหรับเวอร์ชันใหม่`)**:
   - Automatically skips Directory & Start Menu pages (`DirectoryPagePre`) and reuses the previous install directory.
   - Auto-closes running app (`CheckIfAppIsRunning`).
   - **Automatic Pre-Update DB Backup**: Copies `%LOCALAPPDATA%\<bundle_id>\db\<app>.db` to `backups\<app>_preupdate_YYYYMMDD_HHMMSS.db` before replacing binaries; preserves 100% of user data.
2. **Repair (`ซ่อมแซมโปรแกรม — แก้ไขไฟล์หรือทางลัดที่เสียหาย`)**:
   - Skips Directory & Start Menu pages.
   - Auto-closes running app, re-extracts binaries, verifies/repairs WebView2 Runtime, and **automatically recreates Desktop & Start Menu shortcuts + Uninstall Registry keys** without touching `%LOCALAPPDATA%\<bundle_id>\` data.
3. **Reinstall (`ติดตั้งใหม่ — เลือกโฟลเดอร์ได้`)**:
   - Re-enables Directory & Start Menu pages; keeps `<app>.db` intact by default.
   - Unlocks optional **Factory Clean checkbox (`ล้างข้อมูลฐานข้อมูลเดิมทั้งหมด`)** (disabled/unchecked for Update & Repair!):
     - Requires explicit `MB_YESNO | MB_ICONEXCLAMATION | MB_DEFBUTTON2` confirmation dialog.
     - **Always creates a safety backup FIRST** (`backups\<app>_preclean_YYYYMMDD_HHMMSS.db`) before deleting `<app>.db`, `<app>.db-wal`, and `<app>.db-shm` so the app boots fresh into Setup Wizard.

### 5.3 Enterprise CLI Flags & Safe Uninstaller
- Support `/S` (Silent), `/P` (Passive auto-close), `/UPDATE` (headless update), `/NS` (no shortcut), `/R` + `/ARGS` (relaunch via `RunAsUser`), and uninstaller `/DELETEAPPDATA` (optional checkbox on uninstall; **never** deletes AppData when `$UpdateMode = 1`).

---

## 6. Release Versioning & Installer Changelog Protocol (`CHANGELOG.md`)

Every new release or Desktop Installer build (`pnpm build:installer`) MUST follow this strict release log discipline:
1. **Synchronize SemVer** across `package.json`, workspace `Cargo.toml`, and `src-tauri/tauri.conf.json`.
2. **Update `CHANGELOG.md`** (root) BEFORE building the installer or tagging `vX.Y.Z`, documenting in clear Thai (Keep-a-Changelog format) under `## [vX.Y.Z] — YYYY-MM-DD`:
   - `### เพิ่มใหม่ (Added)`
   - `### ปรับปรุง (Changed)`
   - `### แก้ไขบั๊ก (Fixed)`
   - `### ความปลอดภัย (Security)`
   - `### ฐานข้อมูล / การอัปเกรด (Database & Migration Notes)` *(if schema/env changed)*
3. Keep GitHub Releases (`gh release create vX.Y.Z`) and `docs/operations-guide.md` aligned with the corresponding `CHANGELOG.md` entry so users and admins know exactly what each installer version delivers.
