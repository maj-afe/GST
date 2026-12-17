# PharmaLocal — Offline-First Pharma ERP Billing Terminal

A 3-column billing terminal for pharmaceutical retailers built with
**React 19**, **Zustand 5**, **Tauri**, **TypeScript (strict)**, **Vite**,
**Tailwind CSS**, and **Radix UI**.  The app is designed for offline-first
operation: all billing state lives in a Zustand store, and Tauri backend
commands are invoked only during checkout to persist invoices and deduct stock.

## Project Structure

```
src/
  main.tsx              — Tauri entry point
  App.tsx               — Root component
  vite-env.d.ts
  vitest.setup.ts       — Jest DOM matchers
  tests/setup.ts        — Vitest environment (happy-dom)
  types/index.ts        — Shared TypeScript types (CartTab, CartItem, Item, Batch, Customer, etc.)
  hooks/
    useKeyboardShortcuts.ts — F2/F4/F9/Esc key binding helper
  stores/
    useCartStore.ts     — Zustand store (multi-tab billing state + tax calculation)
    useCartStore.test.ts — 31 unit tests for the store
  components/
    ui/                 — Reusable primitives (Button, Badge, Input, etc.)
    billing/
      BillingTerminal.tsx   — Main 3-column grid UI, keyboard shortcuts
      CustomerPanel.tsx     — Column 1: customer selection
      CartTable.tsx         — Column 2: cart items table with quick-add
      TotalsPanel.tsx       — Column 3: totals, discounts, checkout
      ItemSearchDialog.tsx  — F4 item search dialog
      *.test.tsx            — Component tests (74 tests)
  lib/
    tauri-api.ts        — Wrapper for Tauri invoke calls
    utils.ts            — Utility helpers
  postcss.config.cjs  — PostCSS config (CommonJS, ES module compatible)
```

## Prerequisites

- **Node.js** >= 18
- **npm** (tested with npm 10+)
- **Rust** (for the Tauri backend) — `rustup` recommended
- **Tauri CLI** — `npm install -g @tauri-apps/cli` or use `npx tauri`
- **Linux only** — Tauri requires system libraries (see below). Windows and
  macOS ship with the required WebView runtime; no extra packages needed.

#### Linux System Prerequisites (Ubuntu / Debian)

Tauri v2 bundles a WebView2/WebKit-based webview that needs native dev
libraries. Install them before running `npm run tauri dev` or
`npm run tauri build`:

```bash
sudo apt-get update
sudo apt-get install -y \
  libwebkit2gtk-4.1-dev \
  libjavascriptcoregtk-4.1-dev \
  libsoup-3.0-dev \
  libgtk-3-dev \
  librsvg2-dev \
  patchelf
```

## Quick Start

### Development (web preview only, no Tauri backend)

```bash
npm install       # install dependencies
npm run dev       # start Vite dev server at http://localhost:1420
```

### Development (full Tauri desktop app)

```bash
npm install
npm run tauri dev  # runs Vite first, then launches the Tauri window
```

### Building for production (web)

```bash
npm run build      # tsc type-check + vite build
```

### Building for production (Tauri desktop)

```bash
npm run tauri build
```

## Testing

```bash
npm test                    # run vitest in watch mode
npm run test:run            # run all tests once (CI mode)
npm run test:ui             # run vitest with a browser-based UI
npm run test:coverage       # run tests with coverage report
```

**Test suites:**

| File                         | Tests | Description                    |
|------------------------------|-------|--------------------------------|
| `stores/useCartStore.test.ts`| 31    | Tax logic, CRUD, tabs, checkout|
| `components/billing/BillingTerminal.test.tsx` | 12 | 3-col layout, tab bar, keyboard shortcuts |
| `components/billing/TotalsPanel.test.tsx` | ~15 | Totals, discounts, Checkout button |
| `components/billing/ItemSearchDialog.test.tsx` | ~18 | Search, filtering, Add to cart |
| `components/billing/CartTable.test.tsx` | ~15 | Cart table rendering and interactions |
| `components/billing/CustomerPanel.test.tsx` | ~15 | Customer selection panel |

## Keyboard Shortcuts

| Key | Action                         |
|-----|--------------------------------|
| F2  | Open customer dialog           |
| F4  | Open item search dialog        |
| F9  | Checkout (with items + customer) |
| Esc | Clear cart (or close dialog)   |

## Technology Stack

| Layer       | Technology                              |
|-------------|-----------------------------------------|
| UI          | React 19, Tailwind CSS, Radix UI, lucide-react |
| State       | Zustand 5 (devtools + subscribeWithSelector)   |
| Build       | Vite 8                                  |
| Backend     | Rust + Tauri 2                            |
| Testing     | Vitest 5, React Testing Library, happy-dom |
| Language    | TypeScript (strict mode)                  |

## Tax Logic

The store's `tax.rs` mirror logic follows Indian GST rules:

- **Intra-state (same state)**: CGST + SGST, split equally
- **Inter-state (different state)**: IGST (single rate)
- **Tax calculation**: `taxable = quantity × rate − discount; tax = taxable × gst_rate / 100`
- **Rounding**: 2-decimal-place rounding after each calculation step
- **Cart discount**: Can be `FLAT` (fixed amount) or `PERCENTAGE` (of subtotal − tax)

All calculations mirror the Rust backend's `tax.rs` module to ensure
consistency between the offline UI and persisted data.

## Architecture Notes

- **Offline-first**: All billing state lives in Zustand. Tauri backend
  (`invoke("checkout_invoice")`) is only called during checkout. If the
  backend is unavailable (e.g., in web dev mode), checkout falls back to a
  simulated success.
- **Multi-tab**: Each tab is an independent invoice. The active tab is
  tracked via `activeTabId` in the store. Switching tabs preserves cart
  contents per tab.
- **Getters vs. data properties**: The store uses JavaScript getters
  (`get activeTab()`, `get activeTotal()`, etc.) on the initial state
  for live derived values. When mutations occur, `recomputeGetters()`
  re-evaluates all derived values into static properties on the new state
  object, ensuring both component re-renders (new reference) and correct
  data for direct store consumers.

## Recommended IDE Setup

- [VS Code](https://code.visualstudio.com/) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
