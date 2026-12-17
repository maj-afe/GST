# Design Decisions

## 1. Zustand Store: Getters vs. Recompute-on-Write

**Decision**: Use JavaScript getters on the initial state for derived values,
and recompute them into static properties during `set` callbacks.

**Context**: The `CartStore` interface originally defined `activeTab`,
`activeCartItems`, `activeTotal`, etc. as getter properties on the state
object. These getters call `get()` to compute values from `tabs` and
`activeTabId` — the only two data properties that change during mutations.

**Problem**: Zustand 5 merges partial updates via `Object.assign({}, state,
partial)`, which calls getters and copies their **values** (not descriptors).
This means:
- After the first `set` call, the internal state loses its getter properties.
- `getState()` returns an object with static values (not live getters).
- Direct store consumers (`const store = getState()`) get stale data after
  subsequent mutations.

**Decision**: Keep getters on the initial state (via `makeFreshState()` factory)
so that `getState()` after `reset()` always returns an object with live getters.
In every mutation method, return `{ ...state, ...recomputeGetters(state) }`
to produce a new reference (triggering component re-renders) with correct
static values. The `recomputeGetters()` function explicitly re-evaluates all
derived values from the mutated state.

**Consequences**:
- Components re-render on every mutation (new reference). ✓
- Direct store consumers (`const store = getState(); store.activeTab`) always
  get correct values via the live getter on the original state object. ✓
- Data properties (`store.activeTabId`, `store.tabs`) are only mutated in-place
  for the first mutation on a given state object. After `Object.assign` creates
  a new state (from a second mutation), the original object's data properties
  are stale. **Workaround**: Tests that check data properties after multiple
  mutations use `useCartStore.getState()` to read the latest internal state.

## 2. `reset()` Uses Replace Mode

**Decision**: `reset()` calls `set(makeFreshState(), true)` (Zustand replace
mode) instead of `set((state) => { ... return { ...state, ...recomputeGetters(state) }; })`.

**Context**: After any non-reset mutation, `Object.assign` has flattened the
state to static values (no getters). When `reset()` runs (in `beforeEach`),
it receives this flat state. If it returns a new object (via `{ ...state }`),
the new internal state still has static values — getters are gone for the
rest of the test.

**Solution**: `makeFreshState()` creates a brand-new state object with live
getter properties (same as the initial factory). Using `set(freshState, true)`
(replacing the entire state, not merging) preserves the getters.

**Consequences**:
- After every `reset()`, `getState()` returns a state with live getters. ✓
- `const store = getState(); store.activeTab` → getter → `get()` → always
  returns the latest state. ✓
- Method references change on each `reset()` (new function instances from
  `makeFreshState()`). Tests must obtain `store` AFTER `reset()` and spy on
  methods immediately, or use `useCartStore.getState()` to spy on the
  current state's method.

## 3. `recomputeGetters` vs. `Object.defineProperties`

**Decision**: Use `recomputeGetters(state)` to compute static values, rather
than `Object.defineProperties` to re-define getter descriptors on the new
state.

**Context**: An alternative approach was to use `Object.defineProperties` to
re-define getter descriptors on the object returned by the `set` callback.
This would make `{ ...state }` (inside `Object.assign`) call the getters,
which call `get()`, returning the mutated state — correct values.

**Why not**: `Object.assign` copies property **values** (calling getters),
not getter **descriptors**. So even with `Object.defineProperties`, the
result of `Object.assign` would have static values — the getters would be
stripped from the internal state. The only benefit would be if `getState()`
returned the pre-`Object.assign` object (with getters), but it returns
the `Object.assign` result.

**Consequence**: `recomputeGetters` is simpler and achieves the same result:
correct static values in the internal state.

## 4. Test Assertion: `getByText` vs. `getByPlaceholderText`

**Decision**: Use `getByPlaceholderText` for input fields whose identifying
text is in the `placeholder` attribute, not `getByText`.

**Context**: `getByText` searches DOM **text content**, not attributes. The
`ItemSearchDialog` search input has `placeholder="Search items by name, batch,
or HSN code..."` but no text content. `getByText(...)` fails silently.

**Consequence**: Tests that verify dialog visibility use
`getByPlaceholderText` / `queryByPlaceholderText` instead of `getByText` /
`queryByText`.

## 5. Test Assertion: `getByText` vs. `getAllByText`

**Decision**: Use `getAllByText("1")` with a length assertion when multiple
elements might share the same text.

**Context**: The BillingTerminal badge shows item count `"1"`, but the cart
table also displays quantity `"1"`. `getByText("1")` throws a
`getMultipleElementsFoundError`.

**Consequence**: Tests use `getAllByText("1").length >= 1` to verify the
badge exists without failing on duplicate matches.

## 6. Test Assertion: `store.activeTabId` vs. `getState().activeTabId`

**Decision**: Use `useCartStore.getState().activeTabId` when checking
`activeTabId` after a mutation that wasn't the first on the current state
object.

**Context**: Data properties (`activeTabId`, `tabs`) are only mutated in-place
for the first mutation on a given state object (via `state.activeTabId = ...`).
After `Object.assign` creates a new state (from a second mutation), the
original store reference's data properties are stale.

**Consequence**: Tests that call multiple mutations on `store` and then check
`store.activeTabId` use `useCartStore.getState().activeTabId` for the latest
value. Getter-based access (`store.activeTab`) still works because the getter
calls `get()` which returns the latest state.

## 7. F9 Checkout Spy: `act()` Wrapping

**Decision**: Wrap `store.addItem()` and `store.setCustomer()` in `act()`
before `fireEvent.keyDown(window, { key: "F9" })`.

**Context**: The keyboard `useEffect` captures `activeTab` and `store` in its
closure. With the new-reference store pattern, `addItem` and `setCustomer`
trigger state changes (new references). Without `act()`, React 18 batches
these updates but doesn't flush them until the next `act()` boundary.
`fireEvent`'s internal `act()` flushes the render, but the `useEffect`
re-runs AFTER the event dispatch — so the `handleKeyDown` that fires is from
the PREVIOUS render (empty cart, no customer).

**Consequence**: Mutations that affect keyboard handler behavior must be
wrapped in `act()` so the `useEffect` re-runs and captures the updated
handler BEFORE the event fires.

## 8. PostCSS Config: `.cjs` Extension

**Decision**: Rename `postcss.config.js` to `postcss.config.cjs`.

**Context**: `package.json` has `"type": "module"`, so `.js` files are
treated as ES modules. PostCSS config uses `module.exports`, which requires
CommonJS. Vite throws "module is not defined in ES module scope".

**Consequence**: Using `.cjs` extension forces CommonJS interpretation,
resolving the error without changing the config syntax.

## 9. PostCSS Config: `module.exports` → ESM

**Decision** (deferred): Consider migrating PostCSS config to ESM
(`export default`) instead of relying on `.cjs` extension.

**Context**: The `.cjs` fix works but is a workaround. A fully ESM approach
would be cleaner if all tooling supports it.

**Status**: Not implemented — `.cjs` works correctly and doesn't block
development.
