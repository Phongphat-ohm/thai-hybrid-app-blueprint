# thai-hybrid-app-blueprint

Agent Skill สำหรับออกแบบและสร้างโปรแกรมบริหารจัดการภาษาไทยระดับ Production แบบ **Offline-First Desktop (Tauri v2 + Rust Workspace + SQLite WAL + React 19 + TypeScript + Tailwind CSS v4)** พร้อมตัวเลือกขยายสู่ **Cloud Sync (Rust Axum + PostgreSQL 16 + SSE + Transactional Outbox)**, **Browser Web View**, **Public QR Portal (PDPA-masked)** และ **One-Stop Docker Self-Hosting CLI (`pnpm host`)**

สามารถนำไปประยุกต์ใช้ได้กับ **ทุกโดเมนธุรกิจ/องค์กร** เช่น ระบบบริหารจัดการข้อมูลหมู่บ้านครบวงจร, สหกรณ์, คลินิก, โรงสี, คลังสินค้า, โรงเรียน หรือระบบ POS โดยรักษาคุณภาพสถาปัตยกรรม, Custom Window Chrome (TitleBar + Bottom Status Bar), UI Primitives และความปลอดภัยระดับเดียวกัน 100%

---

## การติดตั้ง (Install to Any Project or Globally)

### ติดตั้งเข้าโปรเจกต์ปัจจุบัน (Project-level)
```bash
npx skills add Phongphat-ohm/thai-hybrid-app-blueprint
```

### ติดตั้งแบบ Global (ใช้งานได้อัตโนมัติในทุกโปรเจกต์บนเครื่อง)
```bash
npx skills add Phongphat-ohm/thai-hybrid-app-blueprint -g -y
```

### อัปเดตเป็นเวอร์ชันล่าสุด
```bash
npx skills update
```

---

## วิธีเรียกใช้งาน

เมื่อเริ่มโปรเจกต์ใหม่ในโฟลเดอร์ใดก็ได้ สามารถสั่ง AI Agent ได้ทันที เช่น:

> ใช้ skill `thai-hybrid-app-blueprint` ช่วยวางแผนและสร้างโปรแกรมบริหารจัดการข้อมูลหมู่บ้านครบวงจร โทนสีเขียวอบอุ่น

ระบบจะดำเนินการตามลำดับ 5 เฟสอัตโนมัติ:
1. **Phase 1 — Interactive Grilling Interview**: สัมภาษณ์เก็บความต้องการ 9 มิติด้วยคำถามแบบกดตอบ (`ask_question`) พร้อมตัวเลือกแนะนำ ไม่ต้องพิมพ์ตอบเองยาว ๆ
2. **Phase 2 — Blueprint Plan & Project Charter Gate**: เสนอแผนให้ยืนยัน แล้วสร้าง `plans.html` (Interactive HTML Tracker), โฟลเดอร์ `docs/` (แยก 6 หมวดเอกสาร), `DESIGN.md` และ `AGENTS.md` ก่อนเขียนโค้ด
3. **Phase 3 — Foundation & Custom Chrome**: วางโครงสร้าง Cargo 3-Crate Workspace + React/Tailwind v4 + หน้าต่างไร้กรอบ (`TitleBar` สไตล์ macOS + `F11` + `Bottom Status Bar`) + Argon2id + Permission-Based RBAC + ชุด UI Primitives ครบทุกตัว (`DataTable`, `Autocomplete`, `Modal`, `ThaiDateInput`, Custom `SweetAlert2`)
4. **Phase 4 — Domain Modules, PDFs, Sync & Web View**: สร้างโมดูลงานจริงแบบแยกไฟล์ละเอียด (No God Files), เอกสารไทย `pdfmake` + Vector QR + ตราประทับ `<canvas>`, กราฟ `recharts`, ส่งออก Excel/CSV, ระบบ Cloud Sync + SSE + Docker/PaaS + CI/CD
5. **Phase 5 — Hardening & Verification Gate**: ตรวจรับความปลอดภัย/UI/เอกสารครบทุกข้อ พร้อมรัน `pnpm build`, `pnpm build:web`, `cargo test --workspace`

---

## Companion Skills ที่ทำงานร่วมกัน

Skill นี้ออกแบบให้ทำงานประสานร่วมกับชุด skill ด้านการสัมภาษณ์และคุณภาพ UX/UI ต่อไปนี้ (เรียกใช้อัตโนมัติเมื่อมีติดตั้งในเครื่อง/โปรเจกต์):
- `grilling` / `grill-me`
- `ponytail`
- `impeccable`
- `antislop` (`anti-slop`)
- `ux-ui-pro`

---

## โครงสร้างไฟล์ใน Skill

```text
skills/thai-hybrid-app-blueprint/
├── SKILL.md
└── references/
    ├── discovery-and-planning.md     # 9-Dimension Grilling, ask_question, plans.html, docs/, DESIGN.md, AGENTS.md
    ├── ux-ui-and-components.md       # Design Tokens, Custom TitleBar/StatusBar, DataTable, Autocomplete, Modal, ThaiDateInput, Swal, PDF/QR
    ├── architecture-and-backend.md   # 3-Crate Rust Workspace, Modular File Separation, Transport Adapter, SQLite WAL, Outbox Sync
    ├── server-and-deployment.md      # Axum 0.8 + SQLx Postgres, dev_server, SSE Nginx/Caddy, Docker Compose Overlays, pnpm host CLI, CI/CD
    └── security-and-guardrails.md    # Argon2id, RBAC 3-State Overrides, Escalation Guards, CSP, Backup Safety & Phase 5 Audit Checklist
```

## License

MIT
