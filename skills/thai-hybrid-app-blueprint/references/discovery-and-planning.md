# Discovery Interview & Blueprint Planning Protocol

Follow this protocol strictly in **Phase 1** and **Phase 2** before creating any source files. Communicate in natural, clear **Thai** (unless the user prefers English).

---

## 1. Interview Technique (Grilling + Clickable `ask_question`)

- **Use `grilling` / `grill-me` design-tree logic**: Map every open decision as a design tree and work the **frontier** (only ask questions whose prerequisites are settled) in **2–4 structured Thai rounds (2–4 questions per round)** until the frontier is empty.
- **ALWAYS ask via clickable multiple-choice (`ask_question`)**: Never dump plain-text question lists that force the user to manually type out answers! Present every question through the interactive `ask_question` UI:
  - Put the best practical default first, prefixed with `(Recommended)`.
  - Use `is_multi_select: true` whenever the user can pick multiple features (e.g., PDFs, modules, hosting options, optional hardware).
  - Keep option labels concise, concrete, and written in natural Thai (the UI automatically adds an "Other" input for custom domain names or special cases).
- **Probe edge cases relentlessly** when a decision branches into critical business rules (e.g., voiding after payment, partial settlements, custody isolation, PDPA masking, multi-station numbering).
- **Look up facts yourself**: Never ask the user about files, tools, or configs you can inspect directly; reserve questions strictly for business and product decisions.
- **Reflect back a compact summary** after each round to confirm shared understanding before presenting the next frontier round.

---

## 2. The 9 Mandatory Discovery Dimensions

### Dimension 1 — Domain Identity & Operational Context
- ชื่อโปรเจกต์ / ชื่อโปรแกรม (ไทยและอังกฤษ) และประเภทองค์กร (เช่น หมู่บ้าน/อบต., โรงสี, คลินิก, สหกรณ์, ร้านค้า, โรงเรียน)
- ปัญหาหลักที่ต้องการแก้ และกระบวนการทำงานจริงตั้งแต่ต้นจนจบ (End-to-End Workflow)
- ใครคือผู้ใช้งานจริง (เช่น ผู้ใหญ่บ้าน, เหรัญญิก, เจ้าหน้าที่ทะเบียน, คณะกรรมการ, ชาวบ้านที่สแกน QR)

### Dimension 2 — Deployment Mode & Runtime Targets
- **โหมดการใช้งาน**:
  - **Option A — Standalone Offline Desktop**: ติดตั้งบน Windows (NSIS) ใช้ฐานข้อมูล SQLite ในเครื่อง 100% ไม่ง้ออินเทอร์เน็ต มีสำรองข้อมูลอัตโนมัติรายวัน
  - **Option B — Hybrid Offline-First + Cloud Sync + Web View**: เครื่องหน้างานทำงานออฟไลน์ได้ปกติ + ซิงค์ข้อมูลข้ามเครื่องแบบ Real-Time ผ่าน Rust Axum + PostgreSQL + SSE + มีหน้า Web View สำหรับผู้บริหาร/บัญชีดูผ่านเบราว์เซอร์ (Read-Only หรือเปิดเขียนตามสิทธิ์)
- **Public QR / Self-Service Portal** (ถ้ามี): มีหน้าสาธารณะไม่ต้องล็อกอินสำหรับประชาชน/ลูกค้าสแกน QR ดูสถานะหรือไม่? ต้องปิดบังข้อมูลส่วนบุคคล (PDPA masking เช่น เบอร์โทร/เลขบัตรประชาชน) อย่างไร?

### Dimension 3 — UX/UI Theme, Custom Window Chrome & Visual Identity
Keep the exact structural craft (clean light neutral canvas `#f7f6f3`, crisp white cards, `IBM Plex Sans Thai`, `.font-mono-num`, **custom frameless Title Bar `h-10`** with macOS traffic-light controls + `F11` fullscreen + user pill, **custom recessed Bottom Status Bar `h-8`** on both Login and Main shells, split-screen Login showcase with product mockup, and collapsible grouped sidebar with mobile drawer), and adapt the **brand palette** to match the domain:
- **Canvas & Neutral**: Warm Stone (`#f7f6f3`, `stone-*`) or Cool Slate (`#f8fafc`, `slate-*`)
- **Primary Brand Accent** (pick one cohesive family — never rainbow gradients):
  - เกษตร / โรงสี / หัตถกรรม: Harvest Amber (`amber-700`/`amber-800`) + Warm Stone
  - หมู่บ้าน / ชุมชน / ราชการท้องถิ่น / สหกรณ์: Civic Emerald (`emerald-700`/`emerald-800`) หรือ Royal Indigo (`indigo-700`/`indigo-800`) + Warm Stone
  - การแพทย์ / คลินิก / สาธารณสุข: Clinical Teal (`teal-700`/`teal-800`) + Cool Slate
  - การเงิน / บัญชี / คลังองค์กร: Deep Slate/Blue (`blue-700`/`slate-800`)
- **Semantic Status Colors**: Always paired with Thai text labels (Emerald = สำเร็จ/ปกติ, Amber = รอดำเนินการ/แจ้งเตือน, Blue = ข้อมูล/ประเภทขาออก, Red = ยกเลิก/ค้างชำระ/อันตราย, Stone = ปิดใช้งาน).
- **Logo & Branding**: ออกแบบโลโก้แนว **macOS/iOS Squircle App Icon** (`256×256` RGBA มุมโปร่งใส โค้ง ~22–24%, พื้น gradient ไล่เฉดสีแบรนด์บน→ล่าง + ขอบ inner bevel บาง ๆ + สัญลักษณ์กลางสีครีมออฟไวท์มินิมอล + เงานุ่ม) ให้ตรงกับโดเมน หรือใช้ไฟล์โลโก้ที่ผู้ใช้มี? ชื่อหน่วยงานที่แสดงบนหัวใบเสร็จ/Splash Screen?

### Dimension 4 — Core Modules, Entities & Lifecycles
- รายการเมนูหลักและกลุ่มเมนูใน Sidebar (จัดกลุ่ม 3–5 กลุ่ม เช่น งานทะเบียน, งานการเงิน/กองทุน, งานโครงการ/สาธารณูปโภค, ข้อมูลหลัก, รายงานและตั้งค่า)
- สำหรับแต่ละ Transaction/Document หลัก:
  - มีกี่ขั้นตอน? (เช่น 1 ขั้นตอนบันทึกจบ หรือ 2 ขั้นตอนแบบ `draft/pending` → `approved/completed` → `voided`)
  - กฎการยกเลิก (Void): ยกเลิกได้เมื่อไร? ต้องระบุเหตุผล (`promptReason`) และต้องตีกลับยอดบัญชี/สต็อกหรือไม่? ถ้ารับ/จ่ายเงินแล้วต้องมีคำยืนยันพิเศษหรือไม่?
  - ฟิลด์ไหนต้องทำ **Snapshot** (เก็บชื่อ-สกุล/บ้านเลขที่/ชื่อสินค้า ณ เวลาบันทึก) เพื่อไม่ให้การแก้ไข Master Data ในอนาคตไปเปลี่ยนเอกสารย้อนหลัง?

### Dimension 5 — Master Data & Running Numbers
- ข้อมูลหลัก (Master Data) ที่ต้องเตรียมก่อนเริ่มงานจริงมีอะไรบ้าง (เพื่อสร้าง `<MasterDataReadinessBanner>` บน Dashboard และ Optional Starter Seed ใน Setup Wizard)?
  - ตัวอย่างระบบหมู่บ้าน: คุ้ม/โซน, ครัวเรือน/บ้านเลขที่, ทะเบียนลูกบ้าน/ประชากร, ประเภทกองทุน/ค่าธรรมเนียม, คณะกรรมการ
- รูปแบบเลขที่เอกสารอัตโนมัติ (Running Numbers):
  - เช่น `REC-256912-0001` (พ.ศ. + เดือน + เลขรัน) หรือ `REC-S1-256912-0001` เมื่อเปิด Multi-Station Online Sync
  - มีรหัสคิวรายวัน (`Q001` / `S1-Q001`) หรือรหัสเฉพาะ (เช่น รหัสครัวเรือน, เลขสมาชิก) หรือไม่?

### Dimension 6 — Domain Calculations, Ledgers & Business Invariants
- มีสูตรคำนวณทางการเงิน ปริมาณ ดอกเบี้ย ค่าปรับ ส่วนแบ่ง หรือการปัดเศษ (Rounding Mode: 2 ตำแหน่ง, ปัดเต็มบาท, ปัดลง) หรือไม่?
- มี **Append-Only Ledger** (บัญชีรายรับ-รายจ่าย, กองทุนหมู่บ้าน, คลังพัสดุ/ครุภัณฑ์, ยอดหนี้/การผ่อนชำระ) ที่ห้ามแก้แถวเก่าแต่ใช้รายการปรับปรุง/ตีกลับ (`adjust`/`void_reversal`) หรือไม่?
- กฎเหล็ก (Invariants): เช่น ห้ามยอดติดลบ, ห้ามลบข้อมูลที่มีประวัติอ้างอิง (ใช้ `is_active = 0`), แยกบัญชี/คลังขององค์กรกับของฝาก/เฉพาะกิจ

### Dimension 7 — Printable Documents, Reports, Exports & Hardware
- เอกสาร PDF ภาษาไทยที่ต้องออก:
  - ขนาดกระดาษ: A4, A5 แนวนอน/แนวตั้ง, สลิปความร้อน `58mm`/`80mm`, ป้าย/สติกเกอร์ QR
  - ต้องมีตราประทับยางอัตโนมัติ (Canvas rubber stamp เช่น "ชำระเงินแล้ว" / "อนุมัติแล้ว" + แอนิเมชันประทับตราหลังจ่าย/อนุมัติ), โหมดพิมพ์เฉพาะตราประทับทับแบบฟอร์มกระดาษ (Stamp-Only Alignment X/Y mm), หรือช่องลงลายมือชื่อที่ตั้งค่าได้ใน Settings หรือไม่?
- กราฟและรายงาน (`ReportsPage`):
  - KPI Cards บน Dashboard วันนี้/เดือนนี้มีอะไรบ้าง?
  - กราฟ (`Recharts` Bar/Pie/Line) แยกตามมิติไหน (เช่น ตามคุ้ม/หมู่, ตามช่วงอายุ, ตามประเภทกองทุน, รายเดือน)?
  - การส่งออก `.xlsx` (Excel) และ `.csv` ต้องมีคอลัมน์อะไรบ้าง?
- อุปกรณ์เสริม (ถ้ามี): เครื่องสแกนบาร์โค้ด/QR USB (Keyboard-Wedge), เครื่องอ่านบัตรประชาชน, ตาชั่ง, เครื่องพิมพ์ความร้อน

### Dimension 8 — Users, RBAC Permissions, Audit Trail & PDPA Compliance
- บทบาทเริ่มต้น (Roles): `super_admin` (สิทธิ์ครบทุกอย่าง, ห้ามลบ/ระงับคนสุดท้าย) + บทบาทปฏิบัติงานเริ่มต้น (เช่น `operator` / `committee` / `treasurer`) และรองรับการสร้าง Custom Role + User 3-State Override (`inherit` / `grant` / `deny`)
- สิทธิ์ไหนถือเป็นสิทธิ์อ่อนไหว (Sensitive — ปิดไว้ในบทบาทเริ่มต้น): เช่น ยกเลิกเอกสาร (`*.void`), จัดการผู้ใช้และสิทธิ์ (`settings.users`, `settings.roles`), สำรอง/กู้คืนฐานข้อมูล (`settings.backup`), ล้างระบบ (`settings.reset`), **เปิดดูข้อมูลส่วนบุคคลแบบเต็ม (`*.pii.reveal`)**, **ดาวน์โหลดไฟล์เอกสารสำคัญ (`*.files.download`)** และ **ส่งออกข้อมูลที่มี PII (`*.pii.export`)**
- **ข้อมูลส่วนบุคคลอ่อนไหวตาม พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล (PDPA)**:
  - ระบบเก็บข้อมูลส่วนบุคคลใดบ้าง (เช่น เลขบัตรประชาชน 13 หลัก, เบอร์โทร, ที่อยู่, เลขบัญชี, ข้อมูลสุขภาพ/สวัสดิการ)?
  - มีการอัปโหลด **ไฟล์เอกสารสำคัญ** หรือไม่ (เช่น สำเนาบัตรประชาชน, ทะเบียนบ้าน, สัญญาเงินกู้, ใบรับรองแพทย์)? ต้องเก็บแบบเข้ารหัสใน Private Vault (`vault/`) และจำกัดสิทธิ์เข้าถึงเฉพาะบทบาทใดบ้าง?
  - ต้องบันทึกการเข้าถึงข้อมูลส่วนบุคคล/การเปิดดูไฟล์ลง `audit_logs` ทุกครั้ง และมีนโยบายลบ/ทำลายตัวตน (PDPA Anonymization/Retention) อย่างไร?
- การกระทำไหนบ้างที่ต้องเขียน `audit_logs` (`before_json` / `after_json` แบบคัดกรอง/ปิดบัง PII)?

### Dimension 9 — Backup, Packaging & Deployment
- การสำรองข้อมูลอัตโนมัติรายวัน + ปุ่มสำรอง/กู้คืนด้วยมือ + ล้างระบบ (ต้องยืนยันรหัสผ่าน Admin + สร้าง Safety Snapshot อัตโนมัติ)
- เป้าหมายการส่งมอบ: Windows NSIS Installer (`.exe`), Docker Compose Self-Hosted (`Caddy` HTTPS / `Cloudflare Tunnel` / Auto PG Backup + CLI จัดการแบบ Interactive `pnpm host` ด้วย `@clack/prompts`), หรือ Managed PaaS (`Railway` + Cloudflare Pages)

---

## 3. Domain Translation Example (Rice Mill → Village Management)

Use this mapping mentally to see how 100% of the blueprint transfers cleanly to any domain:

| Blueprint Pillar | Example A: Rice Mill (`The Rice`) | Example B: Village Management (`BaanThai` / ระบบบริหารหมู่บ้าน) |
| :--- | :--- | :--- |
| **Palette** | Warm Stone + Harvest Amber (`amber-700`) | Warm Stone + Civic Emerald (`emerald-700`) |
| **Master Data** | Warehouses, Products, Companies | Zones/Clusters (คุ้ม), Households (บ้านเลขที่), Residents (ลูกบ้าน), Fund/Fee Types |
| **Core Workflows** | Weigh-In/Out Tickets, Milling Batches, Custom Milling + QR | Household & Resident Registry, Village Fund Loans & Repayments, Utility/Fee Billing, Complaints/Requests + Public QR Status |
| **Append-Only Ledger** | `stock_movements` (kg per warehouse/product) | `fund_transactions` / `treasury_ledger` (baht per fund account) + `asset_movements` |
| **Authoritative Core** | `calculator.rs` (weight/moisture/price), `milling.rs` | `loan_calculator.rs` (principal/interest/penalty/installments), `fee_calculator.rs` |
| **PDFs & Thermal** | A5/A4 Weigh Receipt + Paid Stamp, 58/80mm Queue Slip + QR | A4/A5 Village Certificate / Receipt + Paid Stamp, 58/80mm Fee/Water Slip + QR, Household Summary PDF |
| **Dashboard Readiness** | Warehouses, Products, Companies count > 0 | Zones, Households, Fee/Fund Types count > 0 |
| **Public QR Page** | `/q/:token` Custom milling status (masked phone) | `/q/:token` Request/Complaint tracking or Bill verification (PDPA-masked name & national ID) |

---

## 4. Required Blueprint Plan Format (Phase 2 Deliverable)

Before writing code, present a structured Blueprint Plan document (or markdown artifact) containing:
1. **Project Identity & Topology**: App name, identifier (`com.<app>.app`), Offline vs Hybrid Cloud + Web View, crate names.
2. **Design System Tokens**: Exact color tokens (canvas, surface, border, primary, hover, danger, semantic badges), typography (`IBM Plex Sans Thai`), custom Swal CSS prefix.
3. **Database Schema & Invariants**: Tables, key columns, snapshot columns, append-only ledgers, indexes, running number formats, state-machine transition diagrams.
4. **RBAC Permission Catalog & Sidebar Map**: Grouped sidebar navigation + `PERMISSIONS` list + `TAB_PERMISSION_MAP` + default roles.
5. **UI Component & Page Inventory**: Every page, its `<DataTable>` columns/filters, `<Autocomplete>` pickers, `<Modal>` dialogs, `<ThaiDateInput>` fields, PDFs, charts, and Excel/CSV exports.
6. **Implementation Milestones & Verification Plan**: Ordered phases with exact test and build commands.

**Gate**: Ask the user to review and approve (or edit) the Blueprint Plan. Immediately upon approval—and **before writing application source code**—create the **4 Mandatory Project Charter Artifacts** below.

---

## 5. Mandatory First-Time Project Charter Artifacts (Before Coding)

When initializing a new project for the first time with this skill, create these 4 persistent artifacts in the repository root and `docs/` folder, and keep them synchronized through Phase 5:

### 5.1 Interactive Project Plan Board (`plans.html`)
Create a self-contained, single-file Thai HTML planning & progress tracker at `<project-root>/plans.html` (zero build step, opens cleanly in any browser):
- **Visual Style**: Matches the project's warm stone/neutral + domain brand accent palette, `IBM Plex Sans Thai` + `JetBrains Mono` (`tabular-nums`), sticky topbar with overall progress bar and KPI counters (`ทั้งหมด`, `เสร็จแล้ว`, `กำลังทำ`, `ติดขัด`, `รอดำเนินการ`).
- **Interactive Controls**: Search box, Phase filter, Layer tag filter (`Core`, `SQLite`, `Tauri IPC`, `Server/PG`, `UI/UX`, `PDF/Reports`, `Sync/Web`, `Deploy/CI`), Status filter, and Reset / Export-Import JSON progress.
- **Structured Phase & Task Cards**: Each task row displays checkbox, `task-id` (e.g., `P1-01`), bold title, `layer-tag`, concise description, target `file-chips` (exact file paths to create/modify), editable note input, and 4-state status dropdown (`pending`, `in_progress`, `done`, `blocked`) persisted in `localStorage`.
- **Living Document Rule**: Update default task statuses in `plans.html` at the end of every completed milestone until Phase 5 reaches 100%.

### 5.2 Structured Documentation Hub (`docs/`)
Create a dedicated `docs/` directory separated cleanly by audience and topic (never cram everything into a single giant README):
- `docs/README.md` — Documentation index table linking every guide, audience, and root artifacts (`README.md`, `plans.html`, `DESIGN.md`, `AGENTS.md`).
- `docs/architecture-and-api.md` — System architecture diagram, shared Core formulas, 3-layer RBAC model, complete inventory of Tauri IPC commands, Cloud REST/SSE/Public QR endpoints, and Transport Adapter contract.
- `docs/database-schema.md` — Complete SQLite DDL, indexes, station-scoped sequences, snapshot columns, append-only ledgers, Sync Outbox/Conflicts tables, and PostgreSQL migrations (`0001`..`000N`).
- `docs/user-guide.md` — Thai end-user manual organized by role (First-run Setup Wizard, daily workflows, printing/PDF, reports, keyboard shortcuts, Online Sync & Web View).
- `docs/operations-guide.md` — Desktop & Web build commands, Windows NSIS packaging, OS AppData directory layout (Dev `.dev` vs Production isolation), Backup/Restore, and Disaster Recovery runbook.
- `docs/hosting-guide.md` *(when Hybrid Cloud / Web View is enabled)* — Docker self-hosting via `pnpm host`, Managed PaaS (`Railway` + Cloudflare Pages), SSE proxy requirements, Public QR & rate limiting, Station Onboarding, and troubleshooting.

### 5.3 Design System Specification (`DESIGN.md`)
Create `<project-root>/DESIGN.md` as the single source of truth for the project's visual language and UX rules:
- Brand Identity, Squircle Logo Spec (`256×256` RGBA PNG, ~22–24% corner radius, vertical brand gradient, inset highlight bevel, centered minimalist off-white motif with `16–18%` padding, `16px`–`64px` UI scale, Tauri icons & NSIS `150×57`/`164×314` bitmaps) & Domain Color Palette (exact Tailwind tokens + hex values for canvas `#f7f6f3`, recessed chrome `#efede8`, white surfaces, borders, primary accent + hover + tint, danger, and semantic status badges).
- Typography (`IBM Plex Sans Thai` 400–700 offline `@fontsource`, `.font-mono-num` `tabular-nums`, heading/body/label scale).
- Custom Frameless Desktop Chrome spec (`#app-splash`, `TitleBar` `h-10` with macOS traffic lights & `F11`, recessed `Bottom Status Bar` `h-8` on Login & Main shells, Collapsible Sidebar & Mobile Drawer).
- Mandatory Component Contracts (`DataTable`, `Autocomplete` vs `<select>`, `Modal`, `ThaiDateInput`, custom `SweetAlert2`, `MasterDataReadinessBanner`, PDF Preview Modals & Rubber Stamps).
- Accessibility & Layout Rules (WCAG contrast, color-never-alone Thai status labels, minimum `44px` mobile tap targets, `prefers-reduced-motion`).

### 5.4 AI Engineering Rules (`AGENTS.md`)
Create `<project-root>/AGENTS.md` encoding the project's exact non-negotiable guardrails so every future coding session preserves 100% architectural consistency:
- **Project UI Rules (`src/`)**: `<DataTable>`, `<Autocomplete>` vs `<select>`, `<Modal>`, `<ThaiDateInput>`, `swal`, and Design Tokens.
- **File Organization Rules**: Modular separation boundaries (no God files, strict per-concern file layout).
- **Workflow & Discipline Rules**:
  - **Docs-First Targeted Navigation**: Always read `docs/` + `plans.html` + `DESIGN.md` first and open only the exact files to edit—never scan the entire codebase unnecessarily.
  - **Strict Scope Discipline**: Never add unrequested functions, screens, or features; ask via `ask_question` before expanding scope.
  - **Named Phase Commits & Per-Phase Verification**: Every phase has its own name, must pass thorough tests/builds/checks, updates `plans.html` & `docs/`, and ends with its own named Git commit.
- **Security & Backend Rules (`crates/`, `src-tauri/`)**: Backend-authoritative RBAC (`require_permission` + 3 safety invariants), Authoritative Rust domain math, `IMMEDIATE` transactions + `audit_logs` + dual error logs, parameterized SQL, export filename/path canonicalization, Argon2id + Setup Wizard, pre-restore/pre-reset safety snapshots, strict Tauri CSP & least-privilege capabilities.

