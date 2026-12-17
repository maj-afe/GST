# Progress Tracker

## Current Status: ✅ All 105 tests passing

| Metric       | Count |
|--------------|-------|
| Total tests  | 105   |
| Passing      | 105   |
| Failing      | 0     |
| Test files   | 6     |

## Test Suite Breakdown

| File | Tests | Status |
|------|-------|--------|
| `src/stores/useCartStore.test.ts` | 31 | ✅ All passing |
| `src/components/billing/BillingTerminal.test.tsx` | 12 | ✅ All passing |
| `src/components/billing/TotalsPanel.test.tsx` | 15 | ✅ All passing |
| `src/components/billing/ItemSearchDialog.test.tsx` | 18 | ✅ All passing |
| `src/components/billing/CartTable.test.tsx` | 15 | ✅ All passing |
| `src/components/billing/CustomerPanel.test.tsx` | 15 | ✅ All passing |

## Recent Work (Session of 2026-10-30)

### 1. Store Re-render Bug Fix (Root Cause)
**Problem**: Zustand 5 silently skips notifications when `set` is called with a
callback that returns the same state reference (`return state;`). This meant
React components never re-rendered after store mutations.

**Solution**: Changed all 14 store mutation methods from `return state;` to
`return { ...state, ...recomputeGetters(state) };`. The `recomputeGetters`
function re-evaluates all derived getter values (`activeTab`, `activeCartItems`,
etc.) into static properties on the new state object. This satisfies two
requirements:
1. Component re-renders (new object reference triggers Zustand notification).
2. Direct store consumers (`const store = getState()`) get correct derived values.

**Additional fix for `reset()`**: Used Zustand replace-mode `set(makeFreshState(), true)`
to restore live getter properties on the state object after `Object.assign`
flattens them to static values.

### 2. TotalsPanel Tests (3 fixes)
- Changed `getByText(formatCurrency(9))` to `getAllByText(...).length >= 1`
  (CGST/SGST display the same value, causing duplicate matches).
- Changed `getByText(/Checkout/)` to `getByRole("button", { name: /Checkout/ })`
  to avoid matching the shortcut help text.

### 3. ItemSearchDialog Tests (2 fixes)
- Added "Expiry:" label prefix before the date in the dialog.
- Fixed test to find the first non-disabled "Add 1" button (first 2 demo items
  are expired).

### 4. BillingTerminal Tests (5 fixes)
- Added header text "PharmaLocal — Billing Terminal" to the component.
- Changed `fireEvent.keyDown(document, ...)` to `fireEvent.keyDown(window, ...)`.
- Changed `vi.spyOn(store, "checkout")` to `vi.spyOn(useCartStore.getState(), "checkout")`.
- Fixed badge test: `getByText("1")` → `getAllByText("1")` (badge + table both show "1").
- Fixed tab switch test: `store.activeTabId` → `useCartStore.getState().activeTabId`
  (data property on old state reference vs. live getter).
- Fixed F4/ESC tests: `getByText("Search items...")` → `getByPlaceholderText(...)`
  (text is in placeholder attribute, not text content).
- Fixed F9 test: wrapped `store.addItem()` and `store.setCustomer()` in `act()`
  to flush component re-renders before `fireEvent`.

### 5. PostCSS ESM Fix
- Renamed `postcss.config.js` to `postcss.config.cjs` to resolve
  "module is not defined in ES module scope" error under `"type": "module"`.

### 6. Deleted vestigial test
- Removed `debug.test.tsx` (1 test, no longer needed).

## Remaining Items

- [x] Restore `src-tauri/` folder (recovered via git checkout)
- [x] Fix PostCSS ESM issue
- [x] Fix store re-render bug (Zustand 5 same-reference)
- [x] Fix all TotalsPanel tests
- [x] Fix all ItemSearchDialog tests
- [x] Fix all BillingTerminal tests
- [x] Create README.md
- [x] Create progress.md
- [x] Create decisions.md
- [ ] Fix Tauri backend compile error (`src-tauri/src/lib.rs:43` — `setup` return type mismatch)
- [ ] Add `useKeyboardShortcuts` hook integration (F2 dialog not yet wired)
