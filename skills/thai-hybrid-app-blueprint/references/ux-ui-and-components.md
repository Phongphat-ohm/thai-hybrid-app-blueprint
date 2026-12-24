# UX/UI Design System, Custom Desktop Chrome & Mandatory Component Specifications

Reproduce every visual, structural, and interactive detail below at **100% fidelity**, swapping only the **brand accent color family**, **logo**, and **domain copy** approved in Phase 2.

---

## 1. Visual Design System & Adaptive Theme Tokens

### Typography & Numeric Discipline
- **Offline Font Stack**: Bundle `@fontsource/ibm-plex-sans-thai` (`400.css`, `500.css`, `600.css`, `700.css`) imported directly in `src/main.tsx`. Never rely on external CDNs for desktop builds.
- **Global CSS (`src/index.css`)**:
  - `@import "tailwindcss";` (Tailwind CSS v4 via `@tailwindcss/vite`).
  - Set `font-family: "IBM Plex Sans Thai", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;` on `html, body, button, input, select, textarea`.
  - `.font-mono-num { font-variant-numeric: tabular-nums; }` — apply to **every** numeric value, currency total, quantity, weight, percentage, date/time, running document number, queue code, and count.
  - **Custom Slim Scrollbars**: `8px` width/height, `transparent` track, `#d6d3d1` pill thumb (`border-radius: 9999px`), `#a8a29e` hover.
  - **Optional Celebration Keyframes**: Include `@keyframes rubber-stamp-slam` (`0.65s cubic-bezier(0.22, 1, 0.36, 1)`) and `@keyframes stamp-shockwave` (`0.7s ease-out 0.28s`) with `.animate-rubber-stamp` / `.animate-stamp-ring` when documents feature paid/approved rubber stamps.

### Surface Hierarchy & Domain Theme Adapter
Keep the calm, crisp, high-contrast warm-paper desktop aesthetic while swapping `<primary>` per domain:
- **App Workspace Canvas**: `#f7f6f3` (warm paper) — or `#f8fafc` if cool-slate domain selected.
- **Recessed Desktop Chrome** (TitleBar, Sidebar, Bottom Status Bar, Mobile Header): `#efede8` (`#efede8/95` frosted on TitleBar, `#efede8/75` on Desktop Sidebar, `#efede8` solid on Bottom Status Bar & Mobile Header) with `border-stone-200/90`.
- **Elevated Surfaces** (Cards, Modals, DataTable wrapper, Settings panels): `bg-white rounded-2xl border border-stone-200/90 shadow-xs`.
- **Form Inputs**: `rounded-xl border border-stone-300 bg-white` (or `bg-stone-50/70 focus:bg-white` on Login/ForcePW), focus `focus:border-<primary>-600 focus:outline-none`, `h-10` standard or `py-1.5 text-xs` compact.
- **Brand Primary Accent (`<primary>`)** — pick ONE cohesive family:
  - Agriculture / Mill / Craft: `amber` (`amber-700` primary, `amber-800` hover, `amber-50`/`amber-100` tint, `amber-900` dark ink)
  - Village / Community / Cooperative / Civic: `emerald` (`emerald-700`/`emerald-800`) or `indigo` (`indigo-700`/`indigo-800`)
  - Healthcare / Clinic: `teal` (`teal-700`/`teal-800`) with cool slate neutral
  - Accounting / Enterprise / Warehouse: `blue` (`blue-700`/`blue-800`) or `slate`
- **Semantic Status Badges** (ALWAYS pair color with explicit Thai text label — never color-only):
  - Success / Active / Completed / Paid: `bg-emerald-100 text-emerald-800`
  - Pending / Warning / In-Progress: `bg-amber-100 text-amber-800`
  - Secondary / Outbound / Info: `bg-blue-100 text-blue-800`
  - Danger / Voided / Overdue / Error: `bg-red-100 text-red-700` (buttons `bg-red-600 hover:bg-red-700 text-white`)
  - Inactive / Neutral: `bg-stone-100 text-stone-600`

### Brand Logo, Squircle Artwork & Desktop Icon Standard
Design every project's app logo in the exact same cohesive **native macOS / iOS Squircle App Icon** aesthetic so it looks crisp at every scale from `16px` up to `512px`:
- **Shape & Corner Geometry**: 1:1 square canvas with **transparent outer corners** (`32-bit RGBA PNG`) and smooth rounded-square / squircle corners at **~22%–24% corner radius** (e.g., `rx ≈ 56px` on `256×256`, `rx ≈ 115px` on `512×512`, `rx ≈ 230px` on `1024×1024`). Never leave white square corners or sharp `0px` edges.
- **Background Gradient & Inner Bevel Rim**:
  - Smooth **top-to-bottom vertical brand gradient** moving from bright saturated primary at the top to a deep rich shade at the bottom (e.g., Mill/Agri: `#e87a00` → `#6e2c00`; Village/Community: `#10b981` → `#064e3b` or `#6366f1` → `#312e81`; Clinic/Health: `#14b8a6` → `#134e4a`; Finance/Warehouse: `#2563eb` → `#1e3a8a`).
  - Subtle **translucent inner highlight stroke** (`~1.5–2px` inset inside the squircle perimeter, brightest along the top/top-left edge and softly fading downward) for tactile depth.
- **Foreground Motif & Breathing Room**:
  - **Single bold, centered minimalist iconic silhouette** representing the domain (e.g., stylized rice stalk for a mill, village pavilion/house+leaf for village management, cross+pulse for clinic) rendered in **warm off-white / cream (`#fffef2` / `#fefcf5`)** with a subtle downward soft drop shadow (`rgba(0,0,0,0.28)`).
  - Keep **16%–18% internal safe padding** on all 4 sides. **Never** put tiny text, busy multi-color clip-art, or hairline details that blur at `16px`–`20px`.
- **Exact File Inventory & UI Sizes**:
  - `logo.png` (root) & `public/logo.png`: **`256×256` RGBA PNG** (used by `<link rel="icon">`, `#app-splash`, and `<AppLogo>`).
  - `src/components/AppLogo.tsx`: `<img src="/logo.png" width={size} height={size} alt={decorative ? "" : "<AppName>"} draggable={false} className="shrink-0 select-none object-contain ..." />`.
  - Standard `<AppLogo size={...} />` scale across screens:
    - `16px`: Mini desktop window mockup inside `LoginPage`
    - `20px`: Custom desktop `<TitleBar>`
    - `28px`: Mobile/Tablet top bar (`lg:hidden`)
    - `32px`: `LoginPage` desktop form card header
    - `36px`: Sidebar top brand card (`drop-shadow-xs`)
    - `42px`: `LoginPage` left dark brand showcase (`drop-shadow-md`)
    - `44px`: `SetupWizardPage` header
    - `56px`: `LoginPage` narrow mobile header (`drop-shadow-md`)
    - `64px`: `index.html` `#app-splash` & React boot screen (`drop-shadow-md`)
  - **Tauri Desktop Icons (`src-tauri/icons/`)**: Generate from a `512×512` or `1024×1024` master squircle via `pnpm tauri icon` → `32x32.png`, `128x128.png`, `128x128@2x.png` (`256×256`), `icon.png` (`512×512`), `icon.ico`, `icon.icns`.
  - **Windows NSIS Installer Branding (`src-tauri/nsis/`)**: Match the logo palette in `header.bmp` (**`150×57`**) and `sidebar.bmp` (**`164×314`**), paired with `installer.nsi`, `thai-strings.nsh`, and `maintenance-page.nsh`.

---

## 2. Zero-Flash Boot & Custom Desktop Window Chrome (Title Bar + Bottom Status Bar)

### 2.1 Zero-Flash Inline Splash (`index.html`)
- `<html lang="th">` and `<body class="bg-[#f7f6f3] text-stone-900 antialiased selection:bg-<primary>-200 selection:text-stone-900">`.
- Inline `<style>` sets `html, body { margin: 0; padding: 0; background-color: #f7f6f3; color: #1c1917; overflow: hidden; }` and `#app-splash` (`position: fixed; inset: 0; background: linear-gradient(135deg, #f7f6f3 0%, #efeae0 100%); z-index: 9999;`).
- Displays `64x64` logo (`filter: drop-shadow(...)`, `user-select: none`, `-webkit-user-drag: none`), bold app title (`20px`), `14px` CSS spinner ring (`border-top-color: <primary-hex>`), Thai loading caption, and `@media (prefers-reduced-motion: reduce)` disabling spin.
- In `src-tauri/tauri.conf.json`: `"decorations": false, "visible": false, "center": true, "width": 1380, "height": 880, "minWidth": 1080, "minHeight": 720, "resizable": true`.
- In `App.tsx` mount effect: call `getCurrentWindow().show()` (only if `isTauriRuntime()`), seamlessly replacing `#app-splash` with a matching React boot state while `getSetupStatus()` resolves.

### 2.2 Custom Frameless Title Bar (`src/components/TitleBar.tsx`)
- **Desktop-only**: `if (!isTauriRuntime()) return null;` (never renders inside Browser Web View).
- **Exact Visual Chrome**:
  - `<header data-tauri-drag-region onDoubleClick={handleToggleMaximize} className="flex h-10 shrink-0 select-none items-center justify-between border-b border-stone-200/90 bg-[#efede8]/95 px-4 backdrop-blur-md">`
- **Left Lockup** (`data-tauri-drag-region pointer-events-none flex items-center gap-2 text-xs font-semibold`):
  - `<AppLogo size={20} />` + bold App Name (`text-stone-900`) + optional `•` separator + truncated Organization Name (`max-w-[360px] text-stone-600`).
- **Right Controls** (`flex items-center gap-3 z-10`):
  1. **Active User Pill** (when logged in): `rounded-full bg-white/85 border border-stone-200/80 px-2.5 py-0.5 text-xs shadow-2xs` with `h-2 w-2 rounded-full` dot (`bg-<primary>-600` for `is_super_admin`, `bg-emerald-600` for other roles) + `user.full_name` + `({user.role_name})`.
  2. **`F11` Fullscreen Toggle Pill**: `h-6 rounded-lg border px-2 text-[11px] font-semibold` (`Maximize2`/`Minimize2` icon + `F11` label; highlights in brand tint when fullscreen). Bound to global `keydown` for `F11`, showing `swal.toastInfo("เข้าสู่โหมดเต็มหน้าจอ (กด F11 เพื่อออก)")` upon entering fullscreen.
  3. **Custom macOS-Style Traffic-Light Window Controls** (`flex items-center gap-2`, icons revealed together when hovering the 3-button cluster):
     - **Minimize**: `h-3.5 w-3.5 rounded-full bg-[#febc2e] border border-[#d89e24] text-[#995700]` (`<Minus className="h-2.5 w-2.5 stroke-[3]" />` on hover) → `appWindow.minimize()`
     - **Maximize / Restore**: `h-3.5 w-3.5 rounded-full bg-[#28c840] border border-[#1aab29] text-[#006500]` (`<Plus className="h-2.5 w-2.5 stroke-[3]" />` on hover) → exits fullscreen if active, else `appWindow.toggleMaximize()`
     - **Close**: `h-3.5 w-3.5 rounded-full bg-[#ff5f57] border border-[#e0443e] text-[#4d0000]` (`<X className="h-2.5 w-2.5 stroke-[3]" />` on hover) → `appWindow.close()`

### 2.3 Custom Recessed Bottom Status Bar (`src/components/SyncStatusBar.tsx` / `<AppStatusBar>`)
- **Desktop-only** (`caps.isDesktop`): Rendered at the bottom of **both** the **Main Authenticated Shell** AND the **Login Page** (`showSyncButton={false}` on Login, fed by minimal unauthenticated `getPublicSyncStatus()` + Tauri `sync:status` event).
- **Exact Visual Chrome**:
  - `<footer role="status" aria-live="polite" className="flex h-8 shrink-0 select-none items-center justify-between border-t border-stone-200/90 bg-[#efede8] px-4 text-xs text-stone-700">`
- **Hybrid Cloud Mode Contents**:
  - **Left cluster**:
    - Mode/state indicator button (`Cloud`/`CloudOff` icon + `h-2 w-2` status dot + Thai label: `"โหมดออฟไลน์ล้วน"` stone / `"กำลังซิงค์ข้อมูล..."` amber / `"ออนไลน์"` emerald / `"ขาดการเชื่อมต่อ Cloud"` red). Clickable to jump to `Settings -> sync` if user has `settings.general`.
    - Station badge (when online): `rounded bg-white/80 border border-stone-300/80 px-1.5 py-0.5 font-mono-num text-[11px] font-semibold` (e.g., `สถานี S1`).
    - Pending outbox badge (`pending_count > 0`): `rounded bg-amber-100 border border-amber-300 px-1.5 py-0.5 font-mono-num text-[11px] font-semibold text-amber-900` (`ค้างส่ง N รายการ`).
    - Clickable Conflict alert badge (`conflict_count > 0`): `bg-red-100 border-red-300 text-red-800` + `<AlertTriangle>` (`พบข้อขัดแย้ง N รายการ`) jumping straight to `Settings -> conflicts`.
    - Truncated error detail (`max-w-[360px] truncate text-[11px] text-red-700` with `title` tooltip) when `state === "error"`.
  - **Right cluster**:
    - Last sync time (`hidden sm:inline text-[11px] text-stone-600 font-mono-num`, e.g., `ซิงค์ล่าสุด: 14:25:10`).
    - Manual `"ซิงค์เดี๋ยวนี้"` button (`rounded-md border border-stone-300 bg-white px-2 py-0.5 text-[11px] font-semibold` with spinning `<RefreshCw>`), OR `"ตั้งค่า Online Sync"` button when offline and permitted.
- **Offline-Only Mode Adaptation**:
  - Keep the exact same `h-8 bg-[#efede8] border-t border-stone-200/90` bottom bar so the desktop chrome stays visually balanced! Display: green dot + `"โหมดออฟไลน์ (SQLite พร้อมใช้งาน)"`, last daily backup badge, and app version / keyboard hint on the right.

---

## 3. App Shell, Navigation & Screen Layouts

### 3.1 Top-Level State Flow (`src/App.tsx`)
1. **Public QR Route Interceptor** (if enabled): Intercept `/q/:token` or `/status/:token` before auth and render lazy-loaded `<PublicStatusPage token={token} />` (mobile-first `max-w-md`, progress stepper, PDPA-masked personal info, rate-limit friendly refresh).
2. **Boot Screen**: `<TitleBar />` + centered `<AppLogo size={64} />` + spinner while resolving `getSetupStatus()`, `getCurrentUser()`, `getPublicBranding()`.
3. **First-Run Setup Wizard (`SetupWizardPage.tsx`)**: Rendered when `!isInitialized`. Allows selecting Offline vs Online Cloud mode, then 3-step card wizard (1. Org Profile → 2. Super Admin Account → 3. Document Prefixes, Paper/Rounding Defaults, First Prerequisite Master Record, Optional Starter Data checkbox).
4. **Split-Screen Login Showcase (`LoginPage.tsx`)**:
   - Full-height `flex h-screen flex-col overflow-hidden bg-[#f7f6f3]` with `<TitleBar />` on top and `<SyncStatusBar />` on bottom.
   - `grid flex-1 min-h-0 grid-cols-1 lg:grid-cols-12`:
     - **Left Showcase (`hidden lg:flex lg:col-span-7`)**: Dark rich brand gradient (e.g., `from-[#1c1917] via-[#261e17] to-[#362413]` adapted to domain hue), top brand lockup + `Desktop Edition`/`Web View` pill, bold 2-line Thai headline, **layered product UI preview mockup** (mini desktop window with traffic lights + mini sidebar + live-style domain summary card + overlapping floating secondary card), and a 3-column bottom capability strip (`grid-cols-3 border-t`).
     - **Right Form (`lg:col-span-5`)**: Compact mobile logo header (`lg:hidden`), clean white `rounded-2xl` login card (`max-w-sm`), icon-prefixed inputs (`User`, `Lock`), password show/hide toggle (`Eye`/`EyeOff`), `min-h-[44px]` submit button with `<Spinner />`, and subtle footer badge.
5. **Mandatory Password Change Gate (`user.must_change_password`)**: Locks user onto a centered `max-w-md` card requiring Current/Temp Password + New Password + Confirm Password before loading Settings or Main Shell.
6. **Main Authenticated Shell (`flex h-dvh flex-col overflow-hidden`)**:
   - `<TitleBar />` (Desktop) + Mobile/Tablet Top Bar (`lg:hidden h-14 bg-[#efede8] border-b`, `44x44` menu toggle button, `<AppLogo size={28} />`, Org + User name, Web Read-Only badge).
   - **Desktop Sidebar (`hidden lg:flex w-64 shrink-0 flex-col border-r border-stone-200/90 bg-[#efede8]/75`)** & **Mobile Slide-Over Drawer (`fixed inset-0 z-50 lg:hidden`, `w-72 max-w-[85vw]`, `Esc` closes)**:
     - Top Brand Card (`rounded-2xl border bg-white/95 p-3 shadow-2xs`): Logo, App & Org Name, Thai date (`CalendarDays`), and `"พร้อมใช้งาน"` emerald dot (or `"ดูข้อมูลเท่านั้น"` amber badge on Read-Only Web View).
     - Standalone Dashboard button (`min-h-[42px]`) + horizontal divider + **Collapsible Module Groups** (`openGroups` accordion using CSS grid `grid-rows-[1fr]` ↔ `grid-rows-[0fr]`, vertical child guide rail `ml-4 border-l-2 border-stone-300/70 pl-2.5`, active accent dot on collapsed group header when active child is inside).
     - Sidebar Footer: User card (`full_name` + `role_name`), Logout button (`min-h-[40px]` + `swal.confirm`), and desktop shortcut hint (`Alt+1-0 เปลี่ยนหน้า • F2 เพิ่มรายการ • F11 เต็มจอ`).
   - **Main Content Area (`flex-1 min-w-0 overflow-y-auto p-4 sm:p-6`)**: Heavy pages (Charts, Reports, Complex Operations) wrapped in `React.lazy` + `<Suspense fallback={<PageLoader />}>`.
   - **Bottom `<SyncStatusBar />` / `<AppStatusBar />`** (Desktop).

### 3.2 Global & Page Keyboard Shortcuts
- `Alt + 1..0`: Jump directly to permitted tabs (`canAccessTab` checked).
- `F11`: Toggle Desktop Fullscreen (in `TitleBar.tsx`).
- `F2` or `Ctrl/Cmd + N`: Open primary create modal on operational pages (disabled while any modal is open).
- `F3` or `Ctrl/Cmd + K`: Focus & select quick-lookup / barcode / queue scan input.
- `Esc`: Close topmost layer safely (Dropdown/DatePicker capture-phase → Modal → Mobile Drawer).
- `Enter` / `Ctrl+Enter`: Submit active `<Modal>` form (guarded by `!saving`).
- `Ctrl + P` / `Ctrl + S`: Print/Open or Save PDF inside PDF Preview Modals (with `<kbd>Ctrl+P</kbd>` badge on the button).

---

## 4. Mandatory Reusable UI Components (100% Parity Spec)

### 4.1 Dynamic Data Table (`src/components/DataTable.tsx`)
- **Rule**: Render **all** list, history, master-data, audit, error-log, backup, and report tables with `<DataTable<T>>`. Reserve hand-built `<table>` strictly for inline multi-row editors (like `MillingOutputRowsEditor`) or print layouts.
- **Props**: `data`, `columns: ColumnDef<T>[]`, `rowKey`, `loading?` (`<TableSkeleton rows={5} cols={columns.length} />`), `searchable?` (`true`), `searchPlaceholder?`, `filterSlot?`, `emptyText?`, `defaultPageSize?` (`10`), `rowClassName?`.
- **`ColumnDef<T>`**: `key`, `header`, `align?: "left" | "right" | "center"`, `sortable?`, `sortValue?: (row: T) => string | number`, `searchValue?: (row: T) => string`, `render: (row: T) => ReactNode`, `className?`.
  - Always set `sortValue` for numbers/dates/computed cells (numeric `av - bv` vs Thai `String(av).localeCompare(String(bv), "th")`).
  - Always set `searchValue` when `render()` formats or combines nested fields.
  - Right-align (`align: "right"`) + `className: "font-mono-num"` for all quantities, weights, prices, fees, and totals.
  - Place status, date-range, and entity filters inside `filterSlot` rather than duplicating outer toolbars.
- **Built-in UI**: Toolbar (`bg-stone-50/50`), 3-state sort toggle (`asc` → `desc` → `null` with `ArrowUp`/`ArrowDown`/`ArrowUpDown`), row hover `hover:bg-<primary>-50/35`, pagination footer (`แสดง X–Y จากทั้งหมด Z รายการ`, page size `<select>` `[10, 25, 50, 100]` แถว/หน้า, `ก่อนหน้า` / `หน้า X / Y` / `ถัดไป`).

### 4.2 Portal Autocomplete (`src/components/Autocomplete.tsx`)
- **Rule**: Use `<Autocomplete>` for **every** dynamic or master-data picker (residents, households, companies, products, warehouses, zones, users, roles). Reserve native `<select>` strictly for small closed enums (2–6 fixed options: page size, status filter, payment method, paper size, rounding mode, category).
- **Spec**:
  - `options: { value: string | number; label: string; sublabel?: string; keywords?: string }[]` (include code, phone, ID, or category in `sublabel`/`keywords`).
  - ARIA combobox (`role="combobox"`, `aria-expanded`, `aria-controls`, `aria-autocomplete="list"`, `ariaLabel` or paired `id`).
  - `createPortal(..., document.body)` at `z-[70]`, **viewport flip-aware** (flips upward if `spaceBelow < 180 && spaceAbove > spaceBelow`), tracks `scroll` (capture) & `resize`.
  - **Capture-phase `Escape` listener** (`e.stopImmediatePropagation()`) so `Esc` closes only the dropdown and never closes a parent `<Modal>`.
  - Full keyboard navigation (`ArrowDown`, `ArrowUp`, `Enter`, `Tab`) with `scrollIntoView({ block: "nearest" })`, `clearable` clear button (`X`), `size="sm"` (compact for `filterSlot`/inline grids) and `size="md"` (`h-10` for forms/modals).

### 4.3 Safe Form Modal (`src/components/Modal.tsx`)
- `createPortal(..., document.body)` at `z-50`, `bg-stone-950/45 backdrop-blur-xs`, click-outside close (`e.target === e.currentTarget`).
- Wraps content in `<form onSubmit>` with hidden `<button type="submit" tabIndex={-1} aria-hidden="true" />` when `onSubmit` is passed + `Ctrl/Cmd+Enter` & `Esc` key listeners.
- Sticky header (`bg-stone-50/60`, title + optional subtitle + `Esc` hint badge + `X` button), scrollable body (`max-h-[90vh]`), sticky footer (`bg-stone-50/70`).
- `maxWidth`: `"sm" | "md" | "lg" | "xl" | "2xl" | "4xl"`.
- Callers **must** guard `onSubmit` with `if (!saving) ...` and disable submit buttons while `saving`.

### 4.4 Thai Buddhist Era Date/Datetime Picker (`src/components/ThaiDateInput.tsx`)
- **Rule**: Use `<ThaiDateInput>` for **all** user-facing date/datetime fields—never raw `<input type="date">`.
- Accepts/emits ISO (`YYYY-MM-DD` for `mode="date"`, `YYYY-MM-DDTHH:mm` for `mode="datetime"`), displays Thai พ.ศ. (`DD ม.ค. 2569` / `DD ม.ค. 2569  14:30 น.`).
- `createPortal` popover (`z-[9999]`, `w-[368px]`), flip-aware, `composedPath()` outside-click detection, capture-phase `Escape` interception.
- Searchable Thai month input (matches full name, short name, or `01`–`12`), searchable พ.ศ./ค.ศ. year input (converts typed `2400..2700` พ.ศ. to CE), 7-column Thai weekday grid (`อา จ อ พ พฤ ศ ส`), today highlight vs selected highlight, Hour/Minute selects in `datetime` mode, `"วันนี้"`/`"เวลาปัจจุบัน"` + `"ตกลง"` footer.

### 4.5 Custom-Themed SweetAlert2 (`src/lib/swal.ts` + `src/index.css`)
- **Rule**: Replace every `window.alert`, `window.confirm`, and `window.prompt` with `swal.*`.
- Import `"sweetalert2/dist/sweetalert2.min.css"` in `src/main.tsx`. Configure `Swal.mixin` with `buttonsStyling: false`, `reverseButtons: true`, and custom CSS classes (`.*-swal-popup` rounded `1.25rem`, `1px solid #e7e5e4`, `IBM Plex Sans Thai`, `.*-swal-confirm` brand primary, `.*-swal-danger` `#dc2626`, `.*-swal-cancel` `#f5f5f4` bordered, `.*-swal-toast` compact).
- Required API: `toastSuccess` (`3200ms`, bottom-end, progress bar), `toastError` (`4500ms`), `toastInfo`, `alertSuccess` (`"ตกลง"`), `alertError` (`"รับทราบ"`), `confirm({ title, text, confirmText?, danger? })`, `promptReason(title, placeholder)` (required non-empty textarea validator `"กรุณาระบุเหตุผลก่อนดำเนินการ"`).

### 4.6 Loading, Readiness, Inline Editor & Formatting Patterns
- **`Loading.tsx`**: `<Spinner />` (`Loader2 animate-spin`), `<PageLoader />`, `<TableSkeleton rows cols />`.
- **`MasterDataReadinessBanner.tsx`**: Rendered on `DashboardPage` when any prerequisite active master registry has `count === 0`, showing status cards (`emerald` ready count vs `amber` missing) with one-click navigation buttons. Auto-hides once ready.
- **Inline Editable Grid Exception** (when multi-line items are entered in one modal, e.g., line items / milling outputs / fund allocations): Quick-Preset chips (`+ ...`), compact `<Autocomplete size="sm" />` per cell, live right-aligned summary KPI strip below the table, and inline `AlertCircle` rose warning banner if balance invariants are exceeded.
- **2-Column Settings Layout (`SettingsPage.tsx`)**: `lg:grid-cols-12` (`lg:col-span-3` grouped vertical nav with danger red highlight on destructive sections + `lg:col-span-9` content card). Reset modal enforces literal `"RESET"` confirmation text + Admin Password + automatic safety backup.
- **Access Control Layout (`AccessControlPage.tsx`)**: Segmented tab pill (`bg-stone-200/80 p-1 rounded-xl`) switching between **Users** (`DataTable` + Create/Edit modal with collapsible **3-State Permission Override Matrix**: `inherit` / `grant` / `deny` + search + "changed only" filter) and **Roles** (master-detail role list + searchable grouped permission checkbox matrix with group select-all/clear-all + `super_admin` read-only lock).

---

## 5. Thai PDF Preview Modals, Charts, Exports & Hardware

### Thai PDF Engine & Preview Modal (`pdfmake` + `pdfQr.ts` + `Pdf*Modal.tsx`)
- Dynamically `import("pdfmake/build/pdfmake")` and `import("./thaiPdfFonts")` (base64 Regular + Bold TTF) on demand; register `ThaiFont` as `defaultStyle.font`.
- **Vector-Exact QR (`src/lib/pdfQr.ts`)**: Measure `pdfmake/js/qrEnc` at `fit: 1000` and scale vector `canvas` rects uniformly to target PDF points so QR codes fill their exact box cleanly without integer-floor shrinking.
- **Paper Formats**: Support A4, A5 landscape/portrait, and exact thermal widths (`58mm = 164.41pt`, `80mm = 226.77pt`).
- **Canvas Rubber Stamps & Overlay Alignment**: Render angled bilingual stamps (e.g., `จ่ายเงินแล้ว / PAID` or `อนุมัติแล้ว / APPROVED` with date & method) on an offscreen HTML5 `<canvas>` as PNG data URL. Optionally support `printMode: "full" | "stamp_only"` with per-paper-size X/Y millimeter calibration persisted in `localStorage` (`-30..+30 mm`) and optional alignment guides for pre-printed paper forms.
- **Preview Modal UX**: Debounced (`200ms`) Blob regeneration in `<iframe>` (always `URL.revokeObjectURL` on cleanup), live paper-size `<select>`, `Ctrl+P` (save & open in OS on Desktop / new tab on Web), `Ctrl+S` (save/download), and optional **Rubber-Stamp Slam Animation** overlay (`150ms` after iframe `onLoad`) immediately following payment/approval!

### Charts, Batched Excel/CSV & Optional USB Scanner
- **Charts (`recharts`)**: Lazy-load pages containing charts; use `<ResponsiveContainer>`, coordinated domain palette, `.font-mono-num`, and Thai tooltips.
- **Excel/CSV (`xlsx` SheetJS)**: Paginated batched fetch (`pageSize = 2000`, safety cap `100_000` rows with Thai truncation toast), clean Thai column headers, saved via `api.saveExportFile` (Desktop) or Blob download (Web).
- **Optional USB HID Barcode/QR Scanner (`src/hooks/useBarcodeScanner.ts`)**: Global keydown listener capturing fast keyboard-wedge bursts (`maxInterKeyMs = 65ms`, ending in `Enter`, `minLength = 4`), ignoring focused inputs by default, `1500ms` duplicate cooldown, and offline **Web Audio API** feedback tones (`success` rising double beep, `duplicate` dual triangle warning, `error` sawtooth buzz).
