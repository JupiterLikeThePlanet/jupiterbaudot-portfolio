# Desktop Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the Mac desktop's fixed modals into real movable, resizable, expandable windows driven by one app registry, with Aqua-gloss lavender chrome, a Get Info panel, real icon art, and Motion for open/close/expand/panel animation. The Win95 phone keeps its modal windows.

**Architecture:** Pure window maths (`src/windows/geometry.ts`) and a pure state reducer (`src/windows/windowsReducer.ts`) are unit-tested with Node's built-in test runner. A `useWindowManager` hook wraps the reducer and replaces `useModal`. `src/apps/registry.ts` is the single list of apps that both desktops render from. `MacWindow` is a new non-modal window component; `ModalWindow` becomes Win95-only.

**Tech Stack:** Vite 8, React 19, TypeScript 6, Tailwind v4 + `global.css`/`tokens.css`, Motion (`motion/react`, new), Node 22 `node --test` (no test packages).

**Spec:** `docs/work/desktop-foundation/spec.md` (approved 2026-12-09). Read it before starting.

**Execution (Jupiter's choice, 2026-12-09):** subagent-driven (`superpowers:subagent-driven-development`), with the option to switch to native (`superpowers:executing-plans`) when Jupiter says so. Tasks 6, 7 and 8 have stops where Jupiter must approve before continuing; the main session handles those, not a subagent.

## Global Constraints

- Only one new npm package: `motion`. No other packages, including test frameworks (spec §Decisions; `CLAUDE.md` Hallucination prevention).
- No raw hex in component files; every color is a token in `src/styles/tokens.css`, OKLCH with a hex fallback (`CLAUDE.md` Palette, Browser support).
- No inline styles except dynamic values. Window `left/top/width/height` count as dynamic.
- Font weights 400 and 500 only. No gradient text, no neon glow or text-shadow on type, no `!important` in new code.
- All user-visible text, including Get Info notes, is written in `docs/COPY.md` first and approved by Jupiter.
- Breakpoint: `<768px` Win95, `≥768px` Mac (`Desktop.tsx:9`).
- Mac windows are non-modal: `role="dialog"`, `aria-labelledby`, no `aria-modal`, no focus trap, no overlay; Escape and red light close and return focus to the trigger. Win95 windows stay modal (overlay, `aria-modal="true"`, focus trap) (spec §3).
- Respect `prefers-reduced-motion`: `MotionConfig reducedMotion="user"`; drag and resize are never animated (spec §3, §3c).
- Desktop bounds come from tokens `--menubar-height` (28px) and `--taskbar-height` (36px) (`tokens.css:65-66`), read at runtime, not hard-coded.
- Files in `src/windows/` use explicit `.ts` extensions on value imports and `import type` for types, so `node --test` can load them (verified: Node v22.22.3 runs `.ts` tests without flags).
- Git: Claude never pushes or merges. Commit steps mean "propose the message; commit only when Jupiter says so."
- Lint baseline: `npm run lint -- --ignore-pattern '**/._*'` reports exactly 2 errors today, both `HireMeOverlay.tsx:56` (pre-existing, out of scope). "Lint clean" below means still exactly those 2.
- After every UI task, run the design-review agent (`.claude/agents/design-review.md`) before calling it done; save screenshots to `docs/work/desktop-foundation/screens/`.

## Review Focus

1. **Browser window shrinks while a window is open** → the window is re-clamped so its title bar stays reachable; an expanded window re-fills the new desktop area. (Test: Task 2 `clampAll`.)
2. **Dragging an expanded window** → it stops being "expanded"; the green light then expands again rather than "restoring" to a stale size. (Test: Task 2 `setRect clears restoreRect`.)
3. **Pointer-down on a traffic light or ⓘ starts a drag** → it must not; buttons in the title bar click normally. (Check: Task 5 Playwright step.)
4. **Resizing from the left/top edge past the minimum** → the opposite edge stays put and size stops at the minimum, no jumping. (Test: Task 1 `resizeRect w/n edges`.)
5. **Window wider than the desktop on a 768px tablet** → opens clamped to fit with a margin, never larger than the desktop. (Test: Task 1 `centeredRect clamps`.)

## File map

| File | Status | Responsibility |
|---|---|---|
| `src/windows/geometry.ts` | Create | Pure rect maths: bounds, center, clamp, move, resize, maximize, panel side |
| `src/windows/windowsReducer.ts` | Create | Pure open/close/move/expand state, `MAX_OPEN_WINDOWS = 1` |
| `tests/windows/geometry.test.ts`, `tests/windows/windowsReducer.test.ts` | Create | `node --test` unit tests |
| `src/types/index.ts` | Modify | `ModalId` → `AppId`; add `Size`, `AppInfo`, `AppDefinition`, `IconTheme` |
| `src/apps/registry.ts` | Create | `APPS: Record<AppId, AppDefinition>`, `APP_ORDER: AppId[]` |
| `src/hooks/useWindowManager.ts` | Create | Hook around the reducer + focus return + Escape; replaces `useModal` |
| `src/hooks/useModal.ts` | Delete (after Jupiter approves) | Replaced |
| `src/components/windows/MacWindow.tsx` | Create | Non-modal Aqua window: drag, resize, expand, Motion, ⓘ |
| `src/components/windows/GetInfoPanel.tsx` | Create | Get Info notes; `layout="panel" | "inline"` |
| `src/components/modals/ModalWindow.tsx` | Modify | Win95 only; □ maximize toggle; drop Mac branch and `isClosing` |
| `src/components/desktop/MacDesktop.tsx`, `WinDesktop.tsx` | Modify | Render from registry + `useWindowManager` |
| `src/components/desktop/DesktopIcon.tsx` | Modify | `<img>` icon instead of emoji + gradient |
| `src/components/desktop/Desktop.tsx` | Modify | Wrap in `MotionConfig reducedMotion="user"` |
| `src/assets/icons/aqua/*.png`, `src/assets/icons/win95/*.png` | Create | Icon art |
| `src/styles/tokens.css`, `src/styles/global.css` | Modify | Aqua gloss tokens, window/panel/icon styles |
| `docs/COPY.md` | Modify | Minesweeper Get Info notes |
| `docs/ADR/ADR-007-app-registry-window-manager.md` | Create | Records approach B + Motion |
| `CLAUDE.md`, `docs/VISUAL_DIRECTION.md`, `docs/PROJECT_PLAN.md` | Modify | Match the new system |

---

### Task 0: Branch

- [ ] **Step 1:** Ask Jupiter to commit `docs/COPY.md` and `docs/work/` on `setup/agent-toolkit` (suggested message: `docs: desktop-foundation spec and plan, COPY.md resync`).
- [ ] **Step 2:** After that commit, run `git switch -c feat/desktop-foundation`. Expected: `Switched to a new branch 'feat/desktop-foundation'`.

---

### Task 1: Window geometry + test runner

**Files:**
- Create: `src/windows/geometry.ts`, `tests/windows/geometry.test.ts`
- Modify: `package.json` (scripts), `tsconfig.node.json` (`include`)

**Interfaces:**
- Produces (all exported from `src/windows/geometry.ts`):
  - `interface Rect { x: number; y: number; width: number; height: number }`
  - `interface Bounds { left: number; top: number; right: number; bottom: number }`
  - `type ResizeEdge = 'n' | 's' | 'e' | 'w' | 'ne' | 'nw' | 'se' | 'sw'`
  - `const TITLEBAR_HEIGHT = 36` (matches `.modal-chrome` height, `global.css:813`), `const MIN_VISIBLE = 80`, `const OPEN_MARGIN = 24`
  - `desktopBounds(viewportWidth: number, viewportHeight: number, menubarHeight: number, taskbarHeight: number): Bounds`
  - `centeredRect(size: Size, bounds: Bounds): Rect`
  - `clampRect(rect: Rect, bounds: Bounds): Rect`
  - `moveRect(rect: Rect, dx: number, dy: number, bounds: Bounds): Rect`
  - `resizeRect(rect: Rect, edge: ResizeEdge, dx: number, dy: number, min: Size, bounds: Bounds): Rect`
  - `maximizedRect(bounds: Bounds): Rect`
  - `infoPanelSide(rect: Rect, bounds: Bounds, panelWidth: number, gap?: number): 'right' | 'left'` (gap default 8)
  - `Size` is `{ width: number; height: number }`, defined in `src/types/index.ts` (Task 3) — for this task define and export it from `geometry.ts`; Task 3 re-exports it from types.

- [ ] **Step 1: Test runner wiring.** Add `"test": "node --test \"tests/**/*.test.ts\""` to `package.json` scripts. Add `"tests"` to `tsconfig.node.json` `include` (it already has `"types": ["node"]`), so `tsc -b` type-checks tests.

- [ ] **Step 2: Write the failing tests** in `tests/windows/geometry.test.ts` (import from `'../../src/windows/geometry.ts'`). Use `bounds = { left: 0, top: 28, right: 1440, bottom: 864 }` (1440×900 viewport, 28 menubar, 36 taskbar).

```ts
test('desktopBounds', () => assert.deepEqual(desktopBounds(1440, 900, 28, 36), bounds));
test('centeredRect centers', () =>
  assert.deepEqual(centeredRect({ width: 560, height: 420 }, bounds), { x: 440, y: 236, width: 560, height: 420 }));
test('centeredRect clamps to bounds minus OPEN_MARGIN', () => {
  const small = { left: 0, top: 28, right: 768, bottom: 600 };
  assert.deepEqual(centeredRect({ width: 900, height: 800 }, small), { x: 24, y: 52, width: 720, height: 524 });
});
test('clampRect keeps title bar reachable', () => {
  assert.equal(clampRect({ x: 2000, y: 10, width: 400, height: 300 }, bounds).x, 1440 - MIN_VISIBLE);
  assert.equal(clampRect({ x: -900, y: 10, width: 400, height: 300 }, bounds).x, -400 + MIN_VISIBLE);
  assert.equal(clampRect({ x: 0, y: 10, width: 400, height: 300 }, bounds).y, 28);
  assert.equal(clampRect({ x: 0, y: 5000, width: 400, height: 300 }, bounds).y, 864 - TITLEBAR_HEIGHT);
});
test('moveRect adds delta then clamps', () =>
  assert.deepEqual(moveRect({ x: 100, y: 100, width: 400, height: 300 }, 50, -20, bounds), { x: 150, y: 80, width: 400, height: 300 }));
test('resizeRect se grows, capped at bounds', () =>
  assert.deepEqual(resizeRect({ x: 1000, y: 500, width: 400, height: 300 }, 'se', 100, 100, { width: 320, height: 240 }, bounds),
    { x: 1000, y: 500, width: 440, height: 364 }));
test('resizeRect w edge stops at min, right edge fixed', () =>
  assert.deepEqual(resizeRect({ x: 100, y: 100, width: 400, height: 300 }, 'w', 200, 0, { width: 320, height: 240 }, bounds),
    { x: 180, y: 100, width: 320, height: 300 }));
test('resizeRect n edge stops at bounds.top, bottom edge fixed', () =>
  assert.deepEqual(resizeRect({ x: 100, y: 100, width: 400, height: 300 }, 'n', 0, -200, { width: 320, height: 240 }, bounds),
    { x: 100, y: 28, width: 400, height: 372 }));
test('maximizedRect fills bounds', () =>
  assert.deepEqual(maximizedRect(bounds), { x: 0, y: 28, width: 1440, height: 836 }));
test('infoPanelSide', () => {
  assert.equal(infoPanelSide({ x: 100, y: 100, width: 400, height: 300 }, bounds, 260), 'right');
  assert.equal(infoPanelSide({ x: 1100, y: 100, width: 300, height: 300 }, bounds, 260), 'left');
});
```

- [ ] **Step 3:** Run `npm test`. Expected: FAIL (module not found / not exported).
- [ ] **Step 4: Implement `src/windows/geometry.ts`** to the signatures above. Rules the tests pin:
  - centering rounds with `Math.round`;
  - `clampRect`: `x ∈ [left − width + MIN_VISIBLE, right − MIN_VISIBLE]`, `y ∈ [top, bottom − TITLEBAR_HEIGHT]`;
  - `resizeRect`: each moving edge is clamped first to the bounds edge and then to the minimum size (`Math.max(min, Math.min(candidate, limit))`), and the opposite edge never moves.
- [ ] **Step 5:** Run `npm test`. Expected: all pass. Run `npm run build`. Expected: exits 0.
- [ ] **Step 6: Commit** (propose): `feat(windows): pure window geometry with node --test`.

---

### Task 2: Window state reducer

**Files:** Create `src/windows/windowsReducer.ts`, `tests/windows/windowsReducer.test.ts`

**Interfaces:**
- Consumes: Task 1 `Rect`, `Bounds`, `clampRect`, `maximizedRect` (import from `'./geometry.ts'`); `AppId` from `src/types/index.ts` via `import type` (until Task 3 renames it, use `ModalId`; Task 3 updates this import).
- Produces:
  - `const MAX_OPEN_WINDOWS = 1`
  - `interface WindowState { appId: AppId; rect: Rect; restoreRect: Rect | null }` (`restoreRect !== null` means expanded)
  - `type WindowsAction = { type: 'open'; appId: AppId; rect: Rect } | { type: 'close'; appId: AppId } | { type: 'setRect'; appId: AppId; rect: Rect } | { type: 'toggleExpand'; appId: AppId; bounds: Bounds } | { type: 'clampAll'; bounds: Bounds }`
  - `windowsReducer(state: WindowState[], action: WindowsAction): WindowState[]` (last item = frontmost)

- [ ] **Step 1: Write the failing tests:**
  - `open adds window`: from `[]`, open `about` → length 1, `restoreRect` null.
  - `open another replaces when at MAX_OPEN_WINDOWS`: open `about` then `skills` → `[skills]`.
  - `open same app twice keeps one`: open `about` twice → length 1, rect unchanged from the first open.
  - `close removes`: → `[]`; closing an id not open returns the same array reference.
  - `toggleExpand stores restoreRect and fills bounds`: rect = `maximizedRect(bounds)`, `restoreRect` = the old rect; toggling again restores the old rect, `restoreRect` null.
  - `setRect clears restoreRect` (Review Focus 2): expand, then setRect → `restoreRect` null.
  - `clampAll re-clamps and re-fills` (Review Focus 1): a normal window at `x: 1300` with bounds `right: 1000` → `x === 1000 − MIN_VISIBLE`; an expanded window gets `maximizedRect(newBounds)` and keeps its `restoreRect`.
- [ ] **Step 2:** `npm test`. Expected: FAIL.
- [ ] **Step 3: Implement** `windowsReducer`. On `open` of a new id when `state.length === MAX_OPEN_WINDOWS`, drop the oldest (`state.slice(1)`), then append.
- [ ] **Step 4:** `npm test` passes; `npm run build` exits 0.
- [ ] **Step 5: Commit** (propose): `feat(windows): window state reducer, one window at a time`.

---

### Task 3: App registry

**Files:**
- Modify: `src/types/index.ts`
- Create: `src/apps/registry.ts`
- Modify: `MacDesktop.tsx` and `WinDesktop.tsx` (remove `ICONS`, `MODAL_TITLES`, `MODAL_CONTENT`, `MacDesktop.tsx:15-40`, `WinDesktop.tsx:15-40`), `src/windows/windowsReducer.ts` (import `AppId`)

**Interfaces:**
- Produces in `src/types/index.ts`:
  - `type AppId = 'about' | 'skills' | 'resume' | 'contact' | 'projects' | 'minesweeper'` (replaces `ModalId`; no alias kept)
  - `type DesktopVariant` (unchanged)
  - `type IconTheme = 'aqua' | 'win95'`
  - `type Size` (moved here from geometry; `geometry.ts` uses `import type { Size }` from here)
  - `interface AppInfo { builtWith?: string[]; howIMadeIt?: string; couldBecome?: string; made?: string }`
  - `interface AppDefinition { id: AppId; label: string; title: string; emoji: string; icon?: Partial<Record<IconTheme, string>>; defaultSize: Size; minSize?: Size; component: ComponentType<{ variant: DesktopVariant }>; info?: AppInfo; platforms: DesktopVariant[] }`
  - `emoji` is temporary; Task 8 removes it.
- Produces in `src/apps/registry.ts`: `APPS: Record<AppId, AppDefinition>`, `APP_ORDER: AppId[]` (`about, skills, resume, contact, projects, minesweeper`), `DEFAULT_MIN_SIZE: Size = { width: 320, height: 240 }`.

- [ ] **Step 1:** Fill the registry with today's exact values:
  - labels from `MacDesktop.tsx:16-21`;
  - titles from `MacDesktop.tsx:24-31`;
  - emoji from `WinDesktop.tsx:16-21`, keeping `platformEmoji('🪪')`;
  - `platforms: ['mac', 'win']` for all.
  
  `defaultSize` values:

  | App | defaultSize |
  |---|---|
  | about | 560×420 |
  | skills | 560×440 |
  | resume | 560×480 |
  | contact | 480×360 |
  | projects | 640×440 |
  | minesweeper | 400×460, provisional; Task 5 measures the real size |

  The modal components take no props today. `MinesweeperModal` takes `variant`, so `component: MinesweeperModal` works as is.
- [ ] **Step 2:** Make both desktops map `APP_ORDER.filter(id => APPS[id].platforms.includes(variant))` for icons, and use `APPS[id].title` and `<Component variant=…/>` for windows. They still use `useModal` (Task 4 swaps it). Drop the gradient strings; Mac icons fall back to the default gradient in `global.css:452` until Task 8.
- [ ] **Step 3: Verify.**
  - `npm test` and `npm run build` pass.
  - Lint is clean.
  - `npm run dev`, then in Playwright at 1440 and 375 wide:
    - all 6 icons open the right window with the same titles as before;
    - the Win95 easter eggs still show the error dialog.
- [ ] **Step 4: Commit** (propose): `refactor: app registry replaces per-desktop icon/title/content lists`.

---

### Task 4: Motion + `useWindowManager`; Win95 maximize

**Files:**
- `package.json`
- Create: `src/hooks/useWindowManager.ts`
- Modify:
  - `Desktop.tsx`
  - `MacDesktop.tsx`
  - `WinDesktop.tsx`
  - `ModalWindow.tsx`
  - `src/components/desktop/MenuBar.tsx` (only if its `onOpenContact` type needs it)
  - `global.css` (remove `.modal-window--closing` and `@keyframes modal-out`, `global.css:787-801`)
- Propose deletion: `src/hooks/useModal.ts`

**Interfaces:**
- Consumes: Task 2 reducer, Task 1 `centeredRect`, `desktopBounds`, Task 3 `APPS`.
- Produces: `useWindowManager(): { windows: WindowState[]; openWindow(id: AppId, triggerEl?: HTMLElement): void; closeWindow(id: AppId): void; setRect(id: AppId, rect: Rect): void; toggleExpand(id: AppId): void; bounds: Bounds }`. `bounds` is computed from `window.innerWidth/innerHeight` and the two tokens read with `getComputedStyle(document.documentElement)`. It is recomputed on `resize`, which also dispatches `clampAll`.

- [ ] **Step 1: Record the size before.** Run `npm run build` and copy the `dist/assets/*.js` size line into `docs/work/desktop-foundation/review.md` under "Bundle size: before Motion".
- [ ] **Step 2:** `npm install motion`. Run `npm run build` again and record "after Motion" (the size will only change once something imports it; record it again after Task 5).
- [ ] **Step 3: Implement `useWindowManager`.**
  - Escape closes the frontmost window. The listener is attached only while a window is open, as `useModal.ts:35-42` does today.
  - Focus returns to the stored trigger element right after `close` is dispatched.
  - `openWindow` uses `centeredRect(APPS[id].defaultSize, bounds)`.
- [ ] **Step 4: Win95 path.**
  - `WinDesktop` uses `useWindowManager` and renders only `windows.at(-1)`.
  - `ModalWindow` loses its `isClosing` prop. Its Mac branch (lines 42-83) stays for now, so the Mac side keeps working until Task 5 replaces it; it closes with no exit animation in between.
  - The □ button (`ModalWindow.tsx:99`) toggles local `isMaximized` state, which adds `.modal-window--win-max`: full viewport above the Win taskbar, no border radius. Give □ `aria-pressed={isMaximized}`.
  - The overlay, `aria-modal` and focus trap stay.
- [ ] **Step 5: Mac path for now.** `MacDesktop` uses `useWindowManager` and renders `windows.at(-1)` through the existing Mac branch of `ModalWindow`. Wrap `Desktop.tsx`'s return in `<MotionConfig reducedMotion="user">`.
- [ ] **Step 6:** Run `grep -rn "useModal\|isClosing" src`. Expected: no matches. Propose deleting `src/hooks/useModal.ts` to Jupiter; delete only on a yes.
- [ ] **Step 7: Verify.**
  - Test, build and lint pass.
  - In Playwright at 375px:
    - open, then close with ✕ and with Escape → focus is back on the icon (`document.activeElement` has the icon's aria-label);
    - □ toggles full screen and back;
    - Tab stays inside the window.
- [ ] **Step 8: Commit** (propose): `feat: add motion, useWindowManager replaces useModal, Win95 maximize`.

---

### Task 5: `MacWindow`: non-modal, drag, resize, expand

**Files:**
- Create: `src/components/windows/MacWindow.tsx`
- Modify: `MacDesktop.tsx`, `ModalWindow.tsx` (remove the Mac branch, lines 42-83, and the `variant` prop), `global.css`, `src/apps/registry.ts` (minesweeper size)

**Interfaces:**
- Consumes: `useWindowManager` (Task 4); `moveRect`, `resizeRect`, `ResizeEdge` (Task 1); `AppDefinition` (Task 3).
- Produces:
  - `MacWindow` props: `{ app: AppDefinition; state: WindowState; bounds: Bounds; onClose(): void; onRectChange(rect: Rect): void; onToggleExpand(): void }`.
  - Root element: `data-window={app.id}`, which replaces `data-modal`; update `global.css:858` `[data-modal="projects"]` to match.

- [ ] **Step 1: Structure.**
  - Root is a `motion.div` with `position: fixed`, `role="dialog"`, `aria-labelledby={`${app.id}-title`}` and `tabIndex={-1}`.
  - No `aria-modal`, no overlay, no focus trap.
  - On mount, focus the root.
  - z-index 100, the same as `.modal-overlay` today (`global.css:766`).
- [ ] **Step 2: Motion.**
  - Open/exit keep today's values:
    - initial `{opacity: 0, scale: 0.94, y: 8}`;
    - animate `{opacity: 1, scale: 1, y: 0}`, 0.18s ease;
    - exit `{opacity: 0, scale: 0.96, y: 6}`, 0.14s ease-out (`global.css:776-799`).
  - `left/top/width/height` are in `animate`, with their own transition: 0.22s ease-out only while a `geometryAnimates` ref is true. `onToggleExpand` sets the ref to true, and pointer-down on any drag or resize surface sets it to false (duration 0).
  - `MacDesktop` wraps `windows.map(...)` in `<AnimatePresence>`.
- [ ] **Step 3: Drag.**
  - `onPointerDown` on the title bar calls `setPointerCapture`; `pointermove` calls `onRectChange(moveRect(start, dx, dy, bounds))`.
  - Ignore pointer-downs whose target is inside a `button` (Review Focus 3).
  - Double-click on the title bar (not on a button) calls `onToggleExpand`.
- [ ] **Step 4: Resize.** Add 8 handle elements (`data-edge` = n/s/e/w/ne/nw/se/sw) with matching `cursor`. Edges are 6px thick and corners 12×12px. Use the same pointer-capture pattern with `resizeRect` and `app.minSize ?? DEFAULT_MIN_SIZE`.
- [ ] **Step 5: Green light.**
  - Becomes a real button: `aria-label="Expand"` or `"Restore"` depending on `restoreRect`, `onClick={onToggleExpand}`.
  - Remove the `title="not yet"`. Yellow keeps `title="not yet"` (spec non-goal).
- [ ] **Step 6:** Body scrolls (`overflow: auto`) and fills the window below the chrome. Remove the fixed `.modal-window--mac` width and max-height rules, since size now comes from state.
- [ ] **Step 7:** Measure Minesweeper's natural content size in the browser and set its `defaultSize` and `minSize` to that size, because the grid doesn't reflow.
- [ ] **Step 8: Verify** in Playwright at 1440 and 768. Each check is an `evaluate` reading `getBoundingClientRect()`.
  - **Drag:** dragging the title bar by (+200, +100) moves the rect by exactly that.
  - **Drag limit:** dragging far right leaves `left === innerWidth − 80`.
  - **Resize:** dragging the `se` handle grows the window. Dragging `w` past the minimum stops at width 320 with the right edge unchanged.
  - **Expand:** the green light makes the window fill 0, 28 → innerWidth, innerHeight − 36. Clicking again restores it.
  - **Live desktop:** clicking the wallpaper does **not** close the window; clicking another icon replaces it, and focus is inside the new window.
  - **Tab** from the last control leaves the window.
  - **Escape** closes and focus returns to the icon.
  - **Resizing the browser** from 1440 to 800 keeps the title bar on screen.
  - **Reduced motion:** with `browser_emulate_media` set to reduced motion, open/close shows no scale.
  - Record the bundle size "after Motion, in use" in `review.md`.
- [ ] **Step 9:** Run the design-review agent. Fix "fail" items.
- [ ] **Step 10: Commit** (propose): `feat: draggable, resizable, expandable non-modal Mac windows`.

---

### Task 6: Aqua gloss chrome in lavender

**Files:** Modify `src/styles/tokens.css`, `global.css` (`.modal-chrome`, `.traffic-light*`, `.modal-title` at `global.css:812-849`)

- [ ] **Step 1: Tokens.** In `tokens.css`, in both the hex fallback block and the OKLCH block, add:
  - `--aqua-chrome-top`, `--aqua-chrome-bottom` (a light lavender gloss gradient pair);
  - `--aqua-pinstripe` (a low-contrast lavender line);
  - `--aqua-chrome-border`;
  - `--aqua-highlight` (white at low alpha);
  - `--traffic-*-gel-hi` (one per light).
  
  Keep `--traffic-red/yellow/green` as the base gel colors. `--color-bg-deep` stays (it's used elsewhere); only the window chrome stops using it.
- [ ] **Step 2: CSS.**
  - **Title bar:** a vertical gloss gradient plus a `repeating-linear-gradient` pinstripe (1px line every 2px, low alpha), a top inner highlight and a bottom border.
  - **Traffic lights:** radial-gradient gel with a top highlight crescent and an inset shadow rim.
  - **Title text:** `--color-text` at weight 500, no text-shadow.
  - **Window:** a soft larger shadow and a 1px `--aqua-chrome-border`.
  - **Contrast:** the title must reach at least 4.5:1 against the chrome.
- [ ] **Step 3: Checkpoint with Jupiter.** Take 1440px screenshots (window closed and open) into `screens/` and show them to Jupiter. Iterate on the token values until Jupiter approves. Expect 2–3 rounds (spec §3b).
- [ ] **Step 4:** Run the design-review agent, then `/impeccable critique`, and fix what they find.
- [ ] **Step 5: Commit** (propose): `style: Aqua gloss window chrome in lavender palette`.

---

### Task 7: Get Info panel + Minesweeper notes

**Files:**
- Create: `src/components/windows/GetInfoPanel.tsx`
- Modify: `docs/COPY.md`, `src/apps/registry.ts`, `MacWindow.tsx`, `ModalWindow.tsx` (or `WinDesktop.tsx`), `global.css`, `tokens.css`

**Interfaces:**
- Consumes: `AppInfo` (Task 3), `infoPanelSide` (Task 1).
- Produces: `GetInfoPanel` props `{ info: AppInfo; appTitle: string; layout: 'panel' | 'inline' }`.

- [ ] **Step 1: Draft the notes.**
  - Read `MinesweeperModal.tsx` and `git log -- src/components/modals/MinesweeperModal.tsx`. The file was first added in commit `275aaec` on 2026-06-01.
  - Draft the Minesweeper Get Info notes from what the code actually does (Built with, How I made it, What it could become, Made). Add them to `docs/COPY.md` under a new "Get Info" section.
  - **Stop and get Jupiter's approval of the wording.**
- [ ] **Step 2:** Put the approved text into `APPS.minesweeper.info`.
- [ ] **Step 3: Panel.**
  - Each present section renders as `<details open><summary>Heading</summary>…</details>`, so you get native disclosure triangles and keyboard support.
  - Panel width 260px, with pinstripe and brushed styling from the Task 6 tokens.
- [ ] **Step 4: Mac.**
  - Add an ⓘ button in the title bar, at the right edge and only when `app.info` exists. It has `aria-expanded`, `aria-controls`, and `aria-label="Get Info"`.
  - The panel sits outside the window rect, on the side from `infoPanelSide(state.rect, bounds, 260)`.
  - It animates open/closed with `AnimatePresence`: opacity plus `x: ±8`, 0.16s.
  - It closes with the window.
- [ ] **Step 5: Phone.** In the Win95 window, render `layout="inline"` below the content, as a Win95-styled section, when `app.info` exists.
- [ ] **Step 6: Verify.**
  - Playwright, Mac: ⓘ toggles the panel. The panel is on the left when the window is dragged to the right edge.
  - Playwright, phone: Minesweeper shows the notes below the game.
  - Apps without `info` show no ⓘ.
  - Run the design-review agent.
- [ ] **Step 7: Commit** (propose): `feat: Get Info panel with Minesweeper notes`.

---

### Task 8: Icon art (Win95 + Aqua)

**Files:**
- Create: `src/assets/icons/win95/*.png`, `src/assets/icons/aqua/*.png`, `docs/work/desktop-foundation/screens/icon-sheet.html`
- Modify: `DesktopIcon.tsx`, `registry.ts`, `WinDesktop.tsx` (easter eggs), `global.css`, `src/utils/platformEmoji.ts` (only if it becomes unused: propose removal, don't delete)

**Interfaces:**
- Consumes: `AppDefinition.icon` (Task 3).
- Produces: `DesktopIcon` props `{ label: string; iconSrc: string; variant: DesktopVariant; onClick?; decorative? }`. The `emoji` and `gradient` props are removed, and so is `AppDefinition.emoji`.

- [ ] **Step 1: Win95 candidates.**
  - List `packages/icons/png` in the React95 repo with `gh api repos/React95/React95/contents/packages/icons/png --jq '.[].name' | grep '_32x32_4.png'`.
  - Download the candidates with `curl -L -o` into a new empty scratchpad folder. That's raw GitHub file URLs only; no npm.
  - Include candidates for: each of the 6 apps, Internet, and My Computer.
- [ ] **Step 2: Aqua candidates.**
  - Download the two Macintosh Repository packs (spec §2) into a new empty scratchpad folder.
  - If they're `.sit`/`.hqx`/`.dmg` and macOS can't open them with built-in tools (`hdiutil`, `ditto`, `unzip`), **ask Jupiter before installing `unar`** (`brew install unar`).
  - Convert the chosen `.icns` files with `sips -s format png --resampleHeightWidthMax 256 in.icns --out out.png`. `sips` is built into macOS.
  - Sources must be at least 128px.
- [ ] **Step 3: Contact sheet.** Build `screens/icon-sheet.html`: per app, the 3–5 candidates for each theme, shown at display size on the real wallpaper colors. Open it for Jupiter. **Stop until Jupiter picks.**
- [ ] **Step 4: Copy the picks** to `src/assets/icons/<theme>/<appId>.png`, plus `internet.png` and `my-computer.png` for Win95. Import them in `registry.ts` into `icon`.
- [ ] **Step 5: `DesktopIcon` changes.**
  - Render `<img src alt="" draggable={false}>` inside the box.
  - **Mac:** display at 64px and drop the gradient, `::before` and `::after` treatment (`global.css:426-467`). Keep hover/focus states that suit image icons: a subtle lift, plus a lavender label highlight on focus.
  - **Win95:** display at 64px (2× of 32) with `image-rendering: pixelated`.
  - **Easter eggs:** switch to the image too.
- [ ] **Step 6: Verify.**
  - Run `grep -rn "gradient\|emoji" src/components/desktop/DesktopIcon.tsx src/apps`. Expected: no matches.
  - Playwright screenshots at 1440, 768 and 375 into `screens/`. Run the design-review agent.
  - Check that icons look sharp at 2× device pixel ratio (`browser_resize` + `deviceScaleFactor` screenshot).
- [ ] **Step 7: Commit** (propose): `feat: Aqua and Win95 icon art replaces emoji`.

---

### Task 9: Docs and final review

**Files:**
- Create: `docs/ADR/ADR-007-app-registry-window-manager.md`
- Modify: `CLAUDE.md`, `docs/VISUAL_DIRECTION.md`, `docs/PROJECT_PLAN.md`, `docs/work/desktop-foundation/review.md`

- [ ] **Step 1: ADR-007,** in ADR-006's format (Status, Date, Context, Decision, Alternatives considered, Consequences). It records:
  - approach B, using the spec's approaches table;
  - non-modal Mac windows;
  - Motion and its scoped use, including the bundle sizes from `review.md`;
  - the `node --test` choice.
- [ ] **Step 2: `CLAUDE.md`.**
  - **File structure:** add `apps/`, `windows/`, `components/windows/`, `assets/icons/<theme>/` and `tests/`; replace `useModal.ts` with `useWindowManager.ts`.
  - **Rewrite these sections:** "useModal hook", "ModalWindow — Mac variant" (now MacWindow, Aqua gloss chrome) and DesktopIcon (image icons, no emoji).
  - **Accessibility:** Mac windows are non-modal; the Win95 modal keeps its focus trap.
  - **Stack:** add Motion.
- [ ] **Step 3: `VISUAL_DIRECTION.md`.** Line 78 ("Window chrome | `var(--color-bg-deep)` bar") and line 11 ("traffic lights") change to the Aqua gloss lavender chrome and its tokens.
- [ ] **Step 4: `PROJECT_PLAN.md`.** Add ADR-007 to the ADR log and mark the Foundation done.
- [ ] **Step 5: Final checks.**
  - Run `npm test`, `npm run build`, lint and `/impeccable audit`.
  - Run the design-review agent at 1440, 768 and 375, and save its verdict to `review.md`.
- [ ] **Step 6: Commit** (propose): `docs: ADR-007, CLAUDE.md and visual direction for the window system`. Then tell Jupiter the branch is ready for their review; Claude doesn't merge or push.
