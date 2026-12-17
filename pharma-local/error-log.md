# Quick Start Error Log

Run date: 2026-10-30 (IST)
Repository: `/home/Student/Documents/VSC/GST/pharma-local`
Source: `README.md` → **Quick Start** (all four options, in README order)

Environment at time of run:

| Item | Value |
|------|-------|
| OS | Ubuntu 22.04.1 (kernel 6.8.0-136-generic, x86_64) |
| Node.js | v24.18.0 |
| npm | 11.16.0 |
| Rust | rustc 1.99.0 / cargo 1.99.0 |
| Display | `DISPLAY=:0` |
| TypeScript | 6.0.3 (from `node_modules`) |
| Vite | 8.3.3 |
| Tailwind CSS | 4.3.3 |

Scope: only the Quick Start commands were executed. No tests were run, no source files were
edited, and nothing was committed. Raw command output was captured under
`/tmp/opencode/quickstart/`.

---

## 1. Development (web preview only, no Tauri backend)

Commands per README:

```bash
npm install
npm run dev
```

### Result summary

| Step | Exit / outcome |
|------|----------------|
| `npm install` | exit 0 — "up to date, audited 102 packages in 559ms" |
| `npm run dev` | server started, served HTTP 200 at `http://localhost:1420/` |
| Page modules | `/src/main.tsx`, `/src/App.tsx`, `/src/components/billing/BillingTerminal.tsx`, `/src/stores/useCartStore.ts`, `/src/lib/tauri-api.ts`, `/src/lib/utils.ts` all returned HTTP 200 |
| `/src/index.css` | **HTTP 500** — CSS pipeline failure (see 1.1) |

Because `src/index.css` fails, the app loads without any CSS (no Tailwind utilities, no theme
variables). The UI is expected to render unstyled; the failure is not caught by any visible
terminal error other than the PostCSS stack trace.

### 1.1 ERROR — Tailwind CSS v4 used with the v3 PostCSS plugin setup

Observed in the Vite terminal (and again as an HTTP 500 for `/src/index.css`):

```
[vite] (client) Pre-transform error: [postcss] It looks like you're trying to use `tailwindcss`
directly as a PostCSS plugin. The PostCSS plugin has moved to a separate package, so to continue
using Tailwind CSS with PostCSS you'll need to install `@tailwindcss/postcss` and update your
PostCSS configuration.
Plugin: vite:css
File: /home/Student/Documents/VSC/GST/pharma-local/src/index.css:undefined:NaN

[vite] Internal server error: [postcss] It looks like you're trying to use `tailwindcss`
directly as a PostCSS plugin. The PostCSS plugin has moved to a separate package, so to continue
using Tailwind CSS with PostCSS you'll need to install `@tailwindcss/postcss` and update your
PostCSS configuration.
```

Stack trace (first frames):

```
at mt (node_modules/tailwindcss/dist/lib.js:38:1643)
at LazyResult.runOnRoot (node_modules/postcss/lib/lazy-result.js:367:16)
at async runPostCSS (node_modules/vite/dist/node/chunks/node.js:30450:19)
at async compilePostCSS (node_modules/vite/dist/node/chunks/node.js:30434:6)
at async compileCSS (node_modules/vite/dist/node/chunks/node.js:30364:26)
...
```

- **Trigger:** requesting `http://localhost:1420/src/index.css` (i.e. every normal page load).
- **Cause:** `postcss.config.cjs` registers `tailwindcss: {}` as a PostCSS plugin, while the
  project installs `tailwindcss@4.3.3`. In Tailwind v4 the PostCSS plugin lives in the separate
  `@tailwindcss/postcss` package, and `src/index.css` correctly uses the v4 `@import "tailwindcss";`
  syntax. `@tailwindcss/postcss` is **not** installed.
- **Related config:** `postcss.config.cjs`
  ```js
  module.exports = {
    plugins: {
      tailwindcss: {},
      autoprefixer: {},
    },
  };
  ```
- **Suggested fix (not applied):** install `@tailwindcss/postcss` and change the plugin entry to
  `"@tailwindcss/postcss": {}` (or remove the PostCSS config and use the `@tailwindcss/vite`
  plugin). `autoprefixer` is unnecessary with Tailwind v4's Lightning CSS pipeline.
- **Impact:** dev server is reachable, but the app renders completely unstyled.

### 1.2 WARNING — `npm install` reports a high-severity vulnerability

Observed output:

```
up to date, audited 102 packages in 559ms

24 packages are looking for funding
  run `npm fund` for details

1 high severity vulnerability

To address all issues, run:
  npm audit fix
```

`npm audit` details:

```
happy-dom  17.0.0 - 21.0.3
Severity: high
Happy DOM: Incomplete fix for CVE-2026-33943: unsanitized import alias leads to host code
execution - https://github.com/advisories/GHSA-834v-8h66-3h79
fix available via `npm audit fix`
node_modules/happy-dom

1 high severity vulnerability
```

- `happy-dom@21.0.3` is a devDependency and is only used by the test environment
  (`vitest.config.ts` → `environment: "happy-dom"`), so it does not ship in the web build.
- A fix is available from npm but was **not** applied (no dependency changes made).

### 1.3 ANOMALY — `node_modules` was already fully populated

`npm install` reported "up to date" on the first run, so the dependency-install step could not be
observed from a clean state. Installation itself produced no errors.

---

## 2. Development (full Tauri desktop app)

Commands per README:

```bash
npm install
npm run tauri dev
```

### Result summary

| Step | Exit / outcome |
|------|----------------|
| `npm install` | not re-run separately; dependencies already up to date from step 1 |
| Vite (`beforeDevCommand`) | started successfully on port 1420 |
| Tauri CLI | launched `cargo run --no-default-features` |
| Rust build | **failed while compiling GTK/WebKit system bindings** (see 2.1–2.3) |
| Desktop window | never opened |
| Vite server | terminated when `tauri dev` exited; port 1420 was free afterwards |

No application code was compiled to the point of reporting Rust warnings; the build fails in
`build.rs` scripts of native dependency crates.

### 2.1 ERROR — missing `webkit2gtk-4.1` system library

```
error: failed to run custom build command for `webkit2gtk-sys v2.0.2`
...
  > PKG_CONFIG_ALLOW_SYSTEM_CFLAGS=1 pkg-config --libs --cflags webkit2gtk-4.1 'webkit2gtk-4.1 >= 2.40'

  Package webkit2gtk-4.1 was not found in the pkg-config search path.
  Perhaps you should add the directory containing `webkit2gtk-4.1.pc'
  to the PKG_CONFIG_PATH environment variable
  No package 'webkit2gtk-4.1' found

  The system library `webkit2gtk-4.1` required by crate `webkit2gtk-sys` was not found.
  The file `webkit2gtk-4.1.pc` needs to be installed and the PKG_CONFIG_PATH environment
  variable must contain its parent directory.
  The PKG_CONFIG_PATH environment variable is not set.
```

### 2.2 ERROR — missing `javascriptcoregtk-4.1` system library

```
warning: javascriptcore-rs-sys@1.1.1:
error: failed to run custom build command for `javascriptcore-rs-sys v1.1.1`
...
  The system library `javascriptcoregtk-4.1` required by crate `javascriptcore-rs-sys` was not found.
  The file `javascriptcoregtk-4.1.pc` needs to be installed and the PKG_CONFIG_PATH environment
  variable must contain its parent directory.
```

### 2.3 ERROR — missing `libsoup-3.0` system library

```
warning: soup3-sys@0.5.0:
error: failed to run custom build command for `soup3-sys v0.5.0`
...
  The system library `libsoup-3.0` required by crate `soup3-sys` was not found.
  The file `libsoup-3.0.pc` needs to be installed and the PKG_CONFIG_PATH environment
  variable must contain its parent directory.
```

- **Cause:** the Linux development packages for Tauri v2 are not installed system-wide.
  `pkg-config --modversion` confirms all three are absent:
  `webkit2gtk-4.1`, `javascriptcoregtk-4.1`, `libsoup-3.0`; only `gtk+-3.0` (3.24.33) is present.
- **Suggested fix (not applied):** install `libwebkit2gtk-4.1-dev`, `libjavascriptcoregtk-4.1-dev`,
  `libsoup-3.0-dev` (plus the usual Tauri Linux prerequisites such as `libgtk-3-dev`,
  `librsvg2-dev`, `patchelf`) via the system package manager.
- **Workaround present in repo (not used):** `.local-deps/` contains extracted `.deb` payloads,
  including `usr/lib/x86_64-linux-gnu/pkgconfig/webkit2gtk-4.1.pc`. Pointing `PKG_CONFIG_PATH`
  at those directories might satisfy `pkg-config`, but the shared libraries themselves still need
  to be resolvable at link/run time. This was outside the documented Quick Start and was not tried.

### 2.4 WARNING — build log ends mid-progress

The captured log ends with a progress line:

```
    Building [==============>          ] 376/596: gtk
```

There is no final `error: could not compile ...` summary line, even though multiple build
scripts had already failed. The Tauri CLI exited as soon as the command failed, truncating
cargo's final output. Also note the three failing crates were still being compiled concurrently;
cargo printed "build failed, waiting for other jobs to finish...".

### 2.5 ANOMALY — Quick Start prerequisites omit Linux system packages

The README only lists Node.js, npm, Rust, and the Tauri CLI under **Prerequisites**. The
Linux native libraries required by Tauri are never mentioned, so following the documented Quick
Start on a fresh Ubuntu 22.04 machine fails at step 2 unless those packages are installed
separately.

---

## 3. Building for production (web)

Command per README:

```bash
npm run build      # tsc type-check + vite build
```

### Result summary

| Step | Exit / outcome |
|------|----------------|
| `tsc` | **failed** with `TS5101` (see 3.1) |
| `vite build` | never executed — `tsc` failed first |
| `dist/` | not created |

`npm run build` exited with code **2**.

### 3.1 ERROR — `TS5101`: `baseUrl` is deprecated in TypeScript 6

Observed output:

```
> pharma-local@0.1.0 build
> tsc && vite build

tsconfig.json(16,5): error TS5101: Option 'baseUrl' is deprecated and will stop functioning in
TypeScript 7.0. Specify compilerOption '"ignoreDeprecations": "6.0"' to silence this error.
  Visit https://aka.ms/ts6 for migration information.
```

- **Location:** `tsconfig.json` line 16 (`"baseUrl": "."`).
- **Cause:** the project installs `typescript@6.0.3`, where `baseUrl` is deprecated (removal
  planned for TypeScript 7). The README does not pin or mention a TypeScript version.
- **Suggested fix (not applied):** drop `baseUrl` and use `"paths": { "@/*": ["./src/*"] }`
  relative to the config file, or add `"ignoreDeprecations": "6.0"` as a stop-gap, or pin
  TypeScript to 5.x.
- **Impact:** blocks the entire production web build; `vite build` is never reached.

### 3.2 ANOMALY — the failure also masks the Tailwind/PostCSS error from step 1

Because `tsc` short-circuits the `&&` chain, `vite build` never ran. Given that the same
`postcss.config.cjs` + `src/index.css` combination fails at transform time in dev (1.1), the
production CSS step would be expected to fail as well, but this was not observed directly in
this run.

---

## 4. Building for production (Tauri desktop)

Command per README:

```bash
npm run tauri build
```

### Result summary

| Step | Exit / outcome |
|------|----------------|
| Tauri CLI | checked Tauri package versions (no mismatch warning printed) |
| `beforeBuildCommand` → `npm run build` | **failed** with exit code 2 |
| Rust release build | never started |
| Bundles | none produced |

`npm run tauri build` exited with code **1**.

### 4.1 ERROR — `beforeBuildCommand` fails with the same `TS5101` error

Observed output:

```
> pharma-local@0.1.0 tauri
> tauri build

        Info Looking up installed tauri packages to check mismatched versions...
     Running beforeBuildCommand `npm run build`

> pharma-local@0.1.0 build
> tsc && vite build

tsconfig.json(16,5): error TS5101: Option 'baseUrl' is deprecated and will stop functioning in
TypeScript 7.0. Specify compilerOption '"ignoreDeprecations": "6.0"' to silence this error.
  Visit https://aka.ms/ts6 for migration information.
beforeBuildCommand `npm run build` failed with exit code 2
       Error beforeBuildCommand `npm run build` failed with exit code 2
```

- This is the same root cause as 3.1, surfaced a second time by the Tauri build pipeline.
- **Impact:** the desktop production build aborts before cargo is invoked at all.

### 4.2 ANOMALY — native library failure would block the build even if `tsc` passed

The Rust build was never reached in this procedure. However, step 2 proved that this machine
cannot compile `webkit2gtk-sys`, `javascriptcore-rs-sys`, or `soup3-sys` because
`webkit2gtk-4.1`, `javascriptcoregtk-4.1`, and `libsoup-3.0` are absent (2.1–2.3). Those same
crates are part of the release graph, so `npm run tauri build` would fail at the Rust stage after
the TypeScript problem is fixed, unless the system packages are installed.

---

## Consolidated issue list

| # | Procedure | Type | Summary |
|---|-----------|------|---------|
| 1.1 | `npm run dev` | Error | Tailwind v4 + legacy PostCSS plugin config → `/src/index.css` HTTP 500, app unstyled |
| 1.2 | `npm install` | Warning | 1 high-severity advisory in `happy-dom@21.0.3` (dev-only dependency) |
| 1.3 | `npm install` | Anomaly | `node_modules` already present; clean-install path not exercised |
| 2.1 | `npm run tauri dev` | Error | Missing `webkit2gtk-4.1` pkg-config package |
| 2.2 | `npm run tauri dev` | Error | Missing `javascriptcoregtk-4.1` pkg-config package |
| 2.3 | `npm run tauri dev` | Error | Missing `libsoup-3.0` pkg-config package |
| 2.4 | `npm run tauri dev` | Warning | Cargo output truncated; no final compile-summary line |
| 2.5 | README | Anomaly | Linux system prerequisites missing from documentation |
| 3.1 | `npm run build` | Error | `TS5101` — `baseUrl` deprecated under TypeScript 6, blocks build |
| 3.2 | `npm run build` | Anomaly | PostCSS failure masked because `vite build` never runs |
| 4.1 | `npm run tauri build` | Error | `beforeBuildCommand` fails with `TS5101` (same as 3.1) |
| 4.2 | `npm run tauri build` | Anomaly | Native library failure would block build after TypeScript fix |

Note: every item above is reported as observed. Suggested fixes are recommendations only;
no files, dependencies, or configuration were changed, and no tests were run.
