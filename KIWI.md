# Kiwi Reference App Specifications

This document captures Kiwi-specific features, components, and implementation details that belong exclusively to the Kiwi application (file conversion, camera scanning, PDF operations, and archive management).

For the shared, multi-app design system, foundations, tokens, and component primitives across all fruit apps, refer to the root [DESIGN.md](../DESIGN.md).

---

## 1. App Identity & Functional Domain

- **App Name**: Kiwi (`kiwi`)
- **Domain**: High-performance local file conversion, document scanning, perspective crop dewarping, PDF toolkit, and archive compression.
- **Reference Status**: Reference implementation and gold standard for optical glass, micro-physics, and motion styling.
- **Icon Vector Source**: `client/src/assets/kiwi-icon.svg` (Asymmetric kiwi fruit slice, 75x73 viewBox).
- **Core Accent Seeds**:
  - Primary Flesh: `#0DAA26` (L=0.6417, C=0.2047, h=143.98 deg)
  - Electric Lime: `#84DD00` (L=0.8093, C=0.2268, h=128.53 deg)
  - Pastel Flesh: `#E4FFB0` (L=0.9614, C=0.0886, h=120.35 deg)
  - Coral Accent: `#FF6767` (L=0.6865, C=0.1873, h=25.29 deg)

---

## 2. Kiwi-Specific Components & Discrepancies

### 2.1 Camera Scanner Viewport (`CameraCapture.tsx`)

A full-screen camera viewfinder modal for capturing paper documents, receipts, and book pages via live webcam or mobile back-facing camera.

- **Source File**: `client/src/components/features/CameraCapture.tsx`
- **Container Geometry**: Fixed overlay dialog, max-w-2xl (672px), rounded-3xl (24px), bg-black, shadow-2xl.
- **Viewfinder Guide Reticle**: `absolute inset-8 sm:inset-12 border-2 border-dashed border-white/50 rounded-2xl pointer-events-none`.
- **Shutter Control**:
  - Outer Tactile Ring: 80px x 80px (`w-20 h-20 rounded-full border-4 border-white/80 p-1.5 active:scale-95 transition`).
  - Inner Shutter Button: Solid white circle (`w-full h-full rounded-full bg-white flex items-center justify-center shadow-lg`).
  - Shutter Icon: `Camera` (`h-7 w-7 text-stone-900`).
- **Utility Controls**:
  - Flash / Torch Toggle: 40px x 40px circular button (`w-10 h-10 rounded-full backdrop-blur-md`). Active state: `bg-amber-400 text-stone-950`; inactive: `bg-black/40 text-white`.
  - Camera Flip Button: 48px x 48px circular button (`w-12 h-12 rounded-full bg-white/10 text-white hover:bg-white/20`).
  - Stability Badge: Dynamic status indicator (`bg-black/40 backdrop-blur-md text-xs font-semibold rounded-full px-3 py-1.5`). Renders `CheckCircle2 text-kiwi-lime` when device orientation is stable; renders `AlertCircle text-amber-400 animate-pulse` during motion settling.
- **Audio SFX Invocations**:
  - `playBack()` on cancel / close modal button click.
  - `playEnter()` on shutter snapshot capture.
  - `playEnter()` on confirm captured photo button.

---

### 2.2 4-Corner Perspective Crop Editor (`CropEditor.tsx`)

An interactive document dewarping editor allowing users to drag 4 corner control points to rectify trapezoidal perspective distortion from mobile camera angles.

- **Source File**: `client/src/components/features/CropEditor.tsx`
- **Dimmed Outer Scrim**: SVG `<mask id="crop-mask">` with `<rect width="100%" height="100%" fill="rgba(0, 0, 0, 0.45)"/>`.
- **Dewarp Boundary Polygon**: `<polygon points="..." fill="rgba(34, 197, 94, 0.12)" stroke="#22c55e" strokeWidth="2.5" strokeLinejoin="round"/>`.
  - *Contrast/Token Discrepancy*: Stroke uses hardcoded `#22c55e` (Tailwind green-500) rather than `kiwi-flesh` (`#0DAA26`). Fix: bind polygon stroke to `currentColor` or `var(--accent)`.
- **Crosshair Guides**: Bisecting dashed lines between opposite corner midpoints: `stroke="rgba(34, 197, 94, 0.3)" strokeDasharray="4 4" strokeWidth="1.5"`.
- **Corner Handles (TL, TR, BR, BL)**:
  - Bounding Hit Box: 36px x 36px centered on corner coordinate (`-translate-x-1/2 -translate-y-1/2`).
  - Visible Pin: 24px x 24px (`w-6 h-6 rounded-full bg-white dark:bg-stone-900 border-2 border-kiwi-flesh dark:border-kiwi-lime shadow-xs`).
  - Label: Micro corner label (`text-[9px] font-extrabold text-stone-900 dark:text-stone-100 select-none`).
  - Hover State: `scale-110 z-20 shadow-md`.
  - Active Dragging State: `scale-125 z-30 shadow-lg ring-4 ring-kiwi-lime/50 cursor-grabbing`. Pointer capture is locked via `setPointerCapture`.
- **Coordinate System**: Normalized coordinates [0.0, 1.0] mapped to natural image dimensions.

---

### 2.3 Auto-Marquee Overflow Text (`MarqueeText.tsx`)

A ping-pong scrolling text label that animates long filenames on hover to prevent layout breakage or awkward truncation.

- **Source File**: `client/src/components/ui/MarqueeText.tsx`
- **Measurement Mechanics**: Measures text `scrollWidth` vs container `clientWidth` via `ResizeObserver`.
- **Activation Threshold**: Overflow must exceed 2px (`scrollWidth - clientWidth > 2px`).
- **Timing & Velocity**:
  - Hover Delay: 2200ms resting pause before initial movement begins.
  - Constant Speed: 28px/s linear velocity.
  - Trip Duration: max(1.8s, overflowDistance / 28).
  - Total Cycle Time: singleTrip * 2 + 1.2s (15% resting pause at each limit).
  - Resting Recovery: Mouse leave instantly returns text to origin via `transition: transform 0.25s ease-out`.

---

### 2.4 Error Boundary Fallback View (`ErrorBoundary.tsx`)

Full-view crash fallback ensuring unhandled runtime exceptions fail gracefully with clear recovery actions.

- **Source File**: `client/src/components/ui/ErrorBoundary.tsx`
- **Container**: `glass-panel rounded-3xl p-8 sm:p-10 shadow-lift border border-rose-200/60 dark:border-rose-900/40 max-w-2xl mx-auto`.
- **Alert Badge**: `w-14 h-14 rounded-2xl bg-rose-100 dark:bg-rose-950/60 text-rose-600 dark:text-rose-400 flex items-center justify-center`.
- **Heading**: `font-heading text-xl sm:text-2xl font-bold text-stone-900 dark:text-stone-100`.
- **Stack Container**: `rounded-2xl bg-stone-100 dark:bg-stone-900 p-4 font-mono text-xs text-rose-700 dark:text-rose-300 max-h-48 overflow-auto`.
- **Actions**:
  - Reload Action: `.btn-glass-primary` with `RotateCcw` icon (h-4 w-4).
  - Home Navigation: Secondary pill button (`rounded-full border border-stone-200/90 dark:border-white/[0.08] bg-white/70 dark:bg-[#1C1D18]/70 px-5 py-2.5 text-sm font-bold`).

---

### 2.5 Global Keyboard Navigation Hook (`useKeyboardNav.ts`)

Facilitates rapid multi-page navigation across conversion tools via desktop keyboard shortcuts.

- **Source File**: `client/src/hooks/useKeyboardNav.ts`
- **Route Array**: `['/', '/convert/documents', '/convert/images', '/compress', '/pdf', '/scanner', '/archives']`.
- **Key Mappings**:
  - `Ctrl + ArrowRight`: Navigates to next route in index sequence; loops from `/archives` back to `/`.
  - `Ctrl + ArrowLeft`: Navigates to previous route in index sequence; loops from `/` to `/archives`.
- **Input Exclusions**: Keydown listeners ignore events originating from `INPUT`, `TEXTAREA`, `SELECT`, or `[contenteditable="true"]`.
- **Audio Pairing**: Calls `playScroll()` upon every successful route transition.

---

### 2.6 Multi-Format Category Chip Palette (`formatUtils.ts`)

Kiwi categorizes hundreds of convertible file extensions into 10 semantic buckets. Each category has a dedicated pastel background, text, and border styling.

- **Source File**: `client/src/components/features/formatUtils.ts` (Symbol: `CATEGORY_CLASSES`)

| Category | Typical Formats | Light Mode Tailwind Class | Dark Mode Tailwind Class |
| :--- | :--- | :--- | :--- |
| **`pdf`** | `pdf` | `bg-red-50 text-red-600 border-red-100` | `dark:bg-red-950/40 dark:text-red-400 dark:border-red-900/50` |
| **`image`** | `jpg, png, webp, avif, svg, tiff, heic` | `bg-sky-50 text-sky-600 border-sky-100` | `dark:bg-sky-950/40 dark:text-sky-400 dark:border-sky-900/50` |
| **`document`** | `doc, docx, odt, rtf, epub` | `bg-blue-50 text-blue-600 border-blue-100` | `dark:bg-blue-950/40 dark:text-blue-400 dark:border-blue-900/50` |
| **`spreadsheet`**| `xls, xlsx, ods, csv` | `bg-emerald-50 text-emerald-600 border-emerald-100` | `dark:bg-emerald-950/40 dark:text-emerald-400 dark:border-emerald-900/50` |
| **`presentation`**| `ppt, pptx, odp` | `bg-orange-50 text-orange-600 border-orange-100` | `dark:bg-orange-950/40 dark:text-orange-400 dark:border-orange-900/50` |
| **`archive`** | `zip, 7z, tar, gz, bz2, xz` | `bg-violet-50 text-violet-600 border-violet-100` | `dark:bg-violet-950/40 dark:text-violet-400 dark:border-violet-900/50` |
| **`text`** | `txt, md, html, tex, rst, xml` | `bg-slate-50 text-slate-600 border-slate-100` | `dark:bg-slate-800/60 dark:text-slate-300 dark:border-slate-700/50` |
| **`audio`** | `mp3, wav, flac, ogg, m4a, aac` | `bg-fuchsia-50 text-fuchsia-600 border-fuchsia-100` | `dark:bg-fuchsia-950/40 dark:text-fuchsia-400 dark:border-fuchsia-900/50` |
| **`video`** | `mp4, mkv, webm, avi, mov` | `bg-rose-50 text-rose-600 border-rose-100` | `dark:bg-rose-950/40 dark:text-rose-400 dark:border-rose-900/50` |
| **`generic`** | Unrecognized extensions | `bg-stone-50 text-stone-600 border-stone-100` | `dark:bg-stone-800 dark:text-stone-300 dark:border-stone-700/50` |

---

### 2.7 Format Picker Grid (`FormatPicker.tsx`)

- **Source File**: `client/src/components/features/FormatPicker.tsx`
- **Search Tray**: Search input with leading search icon and trailing `X` clear button.
- **Category Filter Pills**: `All`, `Documents`, `Images`, `Spreadsheets`, `Presentations`, `Media`, `Archives`. Active category uses solid stone capsule (`bg-stone-900 text-white dark:bg-stone-100 dark:text-stone-900`).
- **Format Tiles**: Grid `grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5` with category glyph, uppercase extension label, and engine badges (`Engine` amber badge when native backend required; `Tables` badge when content dependent).

---

### 2.8 Compression Level Selector (`CompressionLevelSelector.tsx`)

- **Source File**: `client/src/components/features/CompressionLevelSelector.tsx`
- **Grid Layout**: 4 columns (`grid-cols-2 sm:grid-cols-4 gap-2`).
- **Level Cards**:
  - `low`: "Low" (Best quality)
  - `medium`: "Medium" (Balanced)
  - `high`: "High" (Smaller size)
  - `extreme`: "Extreme" (Smallest size)
- **As-Built Discrepancy**: Selected card currently uses `border-kiwi-flesh bg-kiwi-flesh text-white` in light mode and `dark:border-kiwi-lime dark:bg-kiwi-flesh` in dark mode.
  - *Contrast Violation*: White text on `bg-kiwi-flesh` is 3.09:1 (fails WCAG AA 4.5:1), and dark mode uses `dark:bg-kiwi-flesh` instead of `dark:bg-kiwi-lime`.
  - *Resolution / Fix*: Light active state must use `bg-[#007200] text-white` (accent_strong_light, 6.16:1) or dark ink `#1C1917` on `bg-kiwi-flesh`; dark active state must use `dark:bg-kiwi-lime dark:text-stone-900` (10.94:1).

---

### 2.9 PDF Operation Tiles (`PdfOperationTile.tsx`)

- **Source File**: `client/src/components/features/PdfOperationTile.tsx`
- **Tile Geometry**: Vertical card (`flex flex-col items-center gap-2 rounded-2xl border px-3 py-4 text-center`).
- **Operations**: Merge, Split, Compress, Watermark, OCR, Extract Images.
- **As-Built Discrepancy**: Active tile uses `border-kiwi-flesh bg-kiwi-flesh text-white` in light and `dark:border-kiwi-lime dark:bg-kiwi-flesh` in dark.
  - *Resolution / Fix*: Light active state must use `bg-[#007200] text-white` (accent_strong_light) to achieve 4.5:1 contrast; dark active state must use `dark:bg-kiwi-lime dark:text-stone-900`.

---

## 3. Kiwi Audio SFX Call-Site Matrix

Concrete mapping of every sound trigger in the Kiwi codebase:

| Sound Function | File Path | Source Symbol / Hook | UI Trigger Event |
| :--- | :--- | :--- | :--- |
| **`playEnter()`** | `client/src/pages/DocumentConvertPage.tsx` | `handleConvert` | Clicking "Convert Documents" submit button |
| **`playEnter()`** | `client/src/pages/ImageConvertPage.tsx` | `handleConvert` | Clicking "Convert Images" submit button |
| **`playEnter()`** | `client/src/components/ui/CustomSelect.tsx` | `selectOption` | Selecting an item in format dropdown |
| **`playEnter()`** | `client/src/components/features/CameraCapture.tsx` | `handleCapture` | Pressing camera shutter button |
| **`playEnter()`** | `client/src/components/features/CameraCapture.tsx` | `handleConfirm` | Confirming and accepting captured document scan |
| **`playBack()`** | `client/src/components/features/CameraCapture.tsx` | `onClose` | Closing camera viewport modal |
| **`playBack()`** | `client/src/components/features/FileChip.tsx` | `onRemove` | Clicking delete icon on file chip |
| **`playBack()`** | `client/src/components/features/ResultPanel.tsx` | `onReset` | Clicking "Convert another file" / "Scan another" |
| **`playNotification()`** | `client/src/components/ui/ToastProvider.tsx` | `push('success' | 'info')` | Emitting success or info feedback toast |
| **`playNotification()`** | `client/src/components/features/ResultPanel.tsx` | `handleDownloadSingle` | Successfully completing single file download |
| **`playNotification()`** | `client/src/components/features/ResultPanel.tsx` | `handleDownloadAll` | Successfully completing batch zip download |
| **`playFailed()`** | `client/src/components/ui/ToastProvider.tsx` | `push('error')` | Emitting error alert toast |
| **`playFailed()`** | `client/src/components/features/ResultPanel.tsx` | `handleDownloadSingle` | Single download fails or jobId is missing |
| **`playFailed()`** | `client/src/components/features/ResultPanel.tsx` | `handleDownloadAll` | Batch download fails or network error occurs |
| **`playScroll()`** | `client/src/hooks/useKeyboardNav.ts` | `useKeyboardNav` | Pressing Ctrl + ArrowRight or Ctrl + ArrowLeft |
