# Spec: desktop foundation

**Status:** Approved by Jupiter, 2026-12-09
**Date:** 2026-12-09
**Job folder:** `docs/work/desktop-foundation/`

## Intent and why

jupiterbaudot.dev is moving from "a portfolio with a retro skin" to **a retro desktop that is a portal for ideas**. Each icon opens a piece: playful experiments (a three.js model of Jupiter's dog), informative work (Jove political maps, an earthquake data map), and UI tools (a music player, a YouTube-to-MP4 desktop app). Pieces start here and may later grow into standalone sites.

The audience is people who are both designers and engineers, plus marketing and brand people. The bar, in Jupiter's words: it should look like Jupiter could work at Saatchi & Saatchi and make 3D work for Hadrian. **Everything has to be polished**, icons most of all.

This spec covers only the **foundation** every piece sits on. The pieces themselves are separate jobs, brainstormed one at a time in this order: dog → maps → music player → downloader.

## Goals

1. **Aqua icons.** The Mac desktop's icons become 2000s Mac OS X "Aqua"-style image icons, replacing today's emoji on gradient squares.
2. **Real windows.** On the Mac desktop, apps open in a medium-sized window that can be moved by dragging the title bar, resized from its edges and corners, and expanded to fill the desktop.
3. **Get Info.** Each app's window can show a "Get Info" panel (the Aqua-era ⌘-I panel) with process notes: what it was built with, how it was made, and what it could become.
4. **App registry.** One file lists every app; both desktops and the window system read from it. Adding a future piece means one registry entry plus its component.
5. **Themeable.** Icons, window chrome and colors are organized by theme so the desktop can later switch to a Vista / Frutiger Aero look without rewriting components.
6. **Basics stay one click away.** About, Skills, Resume, Contact and Projects keep working as they do today.

## Non-goals (later phases, design for them but don't build them)

- **Several windows open at once.** MVP is one window at a time (Jupiter's decision). Build so that allowing several is a contained change in the window manager, not a rewrite.
- **The Vista / Frutiger Aero desktop theme.** Planned for later. This job only sets up the theme folders and seams.
- **The pieces themselves** (dog, maps, music player, downloader).
- **Copy rewrite** (About wording, the Pi Trading Dashboard "coming soon" badge). Separate job; tracked in `PROJECT_PLAN.md` Open questions.
- **Minimize.** The yellow traffic light stays decorative ("not yet") in MVP; with one window at a time there is nothing to minimize to.

## Anti-goals (would make this a failure even if it works)

- Anything that looks unpolished or "programmer art": blurry, mismatched or inconsistently sized icons; janky drag; windows that can be lost off-screen.
- A Get Info panel that reads like a blog post bolted on rather than part of the OS.
- Breaking the Win95 phone experience or accessibility (Escape to close, focus return, `aria-*`; the focus trap stays on the Win95 phone, while Mac windows become non-modal per §3).

## Constraints (from CLAUDE.md and project files)

- No new npm packages without asking Jupiter (`CLAUDE.md`, Hallucination prevention).
- No raw hex in component files; colors come from `src/styles/tokens.css` (`CLAUDE.md`, Anti-patterns).
- No inline styles except dynamic values. Window position and size count as dynamic values.
- All copy, including Get Info notes, lives in `docs/COPY.md` first.
- Accessibility rules in `CLAUDE.md`: `role="dialog"`, `aria-labelledby`, focus trap, focus returns to the triggering icon, `aria-label` on icons, `prefers-reduced-motion`, 44×44px minimum targets.
- Breakpoints (`Desktop.tsx:9`): `<768px` Win95, `≥768px` Mac (tablet 768–1023 is the Mac layout, scaled).
- After the UI change, run the design-review agent before calling it done (`CLAUDE.md`, Agent workflow).

## Approaches considered

| | Approach | Trade-off |
|---|---|---|
| A | Upgrade `ModalWindow` in place; keep hand-wired icon lists in `MacDesktop.tsx` and `WinDesktop.tsx` | Smallest change, but each future piece means editing ~4 places, and the theme switch and multi-window get harder |
| **B** | **App registry + upgraded `ModalWindow`** | **Picked by Jupiter.** A bit more work now; each future piece is a drop-in, theme switch and multi-window are contained changes |
| C | Window library (`react-rnd` or similar) | Drag/resize for free, but new npm dependencies and the interesting engineering isn't Jupiter's |

## Decisions made by Jupiter

- Mac desktop icons: **2000s Aqua** style. Candidate sources: the Macintosh Repository "retro mac os/os x pack" (10.0–10.9, ~2,500 icons, https://www.macintoshrepository.org/73220-retro-mac-os-os-x-pack) and "Icons for MacOSX" (2003, publisher fasticon.com, https://www.macintoshrepository.org/84342-icons-for-macosx).
- Using original Apple/Microsoft icon art is acceptable to Jupiter for this non-commercial site.
- Phone stays **Windows 95**. Desktop may later become **Vista / Frutiger Aero**.
- Windows: **medium size, drag by the title bar, resize, expand**, like a regular computer window.
- **One window open at a time** in MVP.
- **Mac window chrome: Aqua gloss in the lavender palette** (option C of three: icons-only, full Aqua, or Aqua materials in the existing colors). Not a copy of Mac OS X blue/white.
- **Add the `motion` npm package** (Motion, formerly Framer Motion), approved by Jupiter as the one new dependency for this job. Scope below in §3c.
- Process notes use the **Get Info** panel.
- Build approach **B** (app registry).

## Design

### 1. App registry

A single file, `src/apps/registry.ts`, exports the list of apps. Each entry:

| Field | Purpose |
|---|---|
| `id` | Replaces today's `ModalId` (`src/types/index.ts:1`) |
| `label` | Icon label, e.g. "Resume.pdf" |
| `title` | Window title, e.g. "Resume.pdf" (today duplicated in `MacDesktop.tsx:24-31` and `WinDesktop.tsx:24-31`) |
| `icon` | Per-theme icon reference (see §2) |
| `defaultSize` | Window's opening width × height on the Mac desktop |
| `component` | The app's content component (today's `AboutModal`, `MinesweeperModal`, …) |
| `info` | Optional Get Info notes (see §4); text comes from `COPY.md` |
| `platforms` | Which desktops show it (mac, win, or both) |

`MacDesktop.tsx` and `WinDesktop.tsx` render their icon lists and window content from the registry instead of their own `ICONS`, `MODAL_TITLES` and `MODAL_CONTENT` constants. The Win95 decorative easter eggs (Internet, My Computer) stay as they are.

### 2. Icons and theme folders

- Icon images live in `src/assets/icons/<theme>/`. MVP themes: `aqua/` (Mac desktop) and `win95/` (phone). A later `aero/` folder adds the Vista look.
- `DesktopIcon` renders an image (`<img>` with empty `alt`, since the button already carries `aria-label`) instead of an emoji in a gradient square. The `gradient` prop and the gradient hex values in `MacDesktop.tsx` go away.
- Icons need a sharp source at **at least 2× the displayed size** (the icon area is 44px per `--icon-area`, so ≥88px source; prefer 128px+). Use one consistent size and visual weight across the set.
- **Getting the Aqua icons (Claude's call):** the builder downloads the Macintosh Repository packs, extracts them (classic Mac archives such as `.sit`/`.dmg` holding `.icns`), and converts the picks to PNG at 128px or larger. If extraction needs a tool installed on the machine (e.g. `unar` via Homebrew), ask Jupiter first. Show Jupiter a side-by-side sheet of the candidate icons per app before committing any. Jupiter's okay on non-commercial use covers both packs, including the third-party "Icons for MacOSX" (fasticon.com) pack.
- **Win95 phone icons (Claude's call):** use the original Win95 PNGs from the React95 repo, `github.com/React95/React95/tree/master/packages/icons/png` (`Name_32x32_4.png` files; My Computer, Recycle Bin, Notepad, Internet Explorer, Minesweeper, CD Player, Media Player and more). Copy the PNG files only; do **not** add the `@react95/icons` npm package. Display at a whole-number scale (2×, 64px) with `image-rendering: pixelated` so the pixels stay crisp. Backup sources: `windowsicons.alexmeub.com` (Win98, up to 48×48) and archive.org "Windows 95 Original Icons" (`archive.org/details/windows-95-c-icons`).

### 3. Window system (Mac desktop, ≥768px)

`ModalWindow` is upgraded and a small window manager hook replaces `useModal`:

- **Opens** at the app's `defaultSize`, centered in the space between the menu bar and taskbar, clamped to fit the viewport.
- **Move:** pointer-drag on the title bar (pointer events, so mouse, pen and touch all work).
- **Resize:** from all four edges and corners, with a minimum size per app (default ~320×240).
- **Expand:** the green traffic light toggles between the current size and filling the desktop area (menu bar and taskbar stay visible). Double-clicking the title bar does the same.
- **Never lost:** the title bar can't be dragged fully off-screen; at least part of it always stays reachable.
- **One at a time:** opening another app replaces the current window (today's behavior). The manager keeps an ordered list internally so allowing several windows later only lifts that limit and adds click-to-front.
- **Desktop stays live (Claude's call, from Jupiter's "like a regular window on any computer"):** a movable window sits on the desktop with no dimming overlay. Clicking outside the window does **not** close it; clicking another desktop icon replaces it.
- **Non-modal window (Claude's call):** because the desktop stays usable, the window is a non-modal dialog: `role="dialog"` with `aria-labelledby`, but no `aria-modal` and no focus trap. On open, focus moves into the window; Tab can leave it to reach the desktop, menu bar and taskbar, so keyboard and mouse users can do the same things. Escape and the red light close it and return focus to the triggering icon. When one window replaces another, focus moves into the new window. This is a deliberate change from today's modal behavior; update the `CLAUDE.md` accessibility section to match. The Win95 phone keeps today's modal behavior (centered, overlay, focus trap).
- **Kept as-is:** red light closes; Escape closes; focus returns to the triggering icon; open/close animation (respecting `prefers-reduced-motion`; drag and resize themselves are not animated).
- **Accessibility:** the expand button gives a non-drag way to change size. Moving by keyboard is not required in MVP.
- **Not persisted:** position and size reset each time an app opens.

### 3b. Mac window chrome (Jupiter's decision: Aqua gloss, lavender colors)

- Aqua *materials* (glossy gel traffic lights, a subtle pinstriped title bar, glassy highlights) rendered in the existing lavender/violet palette, so the chrome matches the Aqua icons and the Get Info panel without becoming stock Mac OS X.
- Replaces today's dark purple title bar (`VISUAL_DIRECTION.md:78`, `--color-bg-deep`). Update `VISUAL_DIRECTION.md` and the `CLAUDE.md` "ModalWindow — Mac variant" section to match.
- All colors come from `tokens.css`; add new tokens for the gloss and pinstripe (OKLCH with hex fallback). Built in CSS (gradients, box-shadow), no images.
- Respect the `CLAUDE.md` anti-patterns: no neon glow or text-shadow on type, weights 400/500 only.
- Expect a few rounds of visual iteration with Jupiter; run the design-review agent and `/impeccable critique` on it.

### 3c. Motion (Jupiter's decision: add it, scoped)

- Use Motion (`motion/react`) for exactly three things: (1) window open/close, via `AnimatePresence`, replacing the `isClosing` flag and 140ms timer in `src/hooks/useModal.ts:13-25` and the `isClosing` prop threaded through `MacDesktop.tsx`, `WinDesktop.tsx` and `ModalWindow.tsx`; (2) the expand/restore size change from the green light; (3) the Get Info panel opening.
- Drag and resize stay hand-written with pointer events (Motion has no resize; keep both in one system).
- Respect reduced motion through Motion's `MotionConfig reducedMotion="user"`.
- Record the build size before and after adding it, and note both in the job's `review.md`.
- Existing CSS keyframes elsewhere (boot screens, Clippy, menus, hire-me) stay as they are.

### 4. Get Info panel

- An ⓘ button in the Mac window's title bar, shown only for apps that have `info`. It opens a Get Info panel attached to the right side of the window (on the left if there isn't room). It toggles closed and closes with the window.
- Styled as the Aqua-era Get Info window: small, brushed/pinstriped, collapsible sections with disclosure triangles.
- Sections (all optional per app): **Built with**, **How I made it**, **What it could become**, **Made** (date).
- **Ships with one real example (Claude's call):** Minesweeper gets Get Info notes in this job, so the panel can be seen and design-reviewed. Claude drafts the notes into `docs/COPY.md`; Jupiter approves the wording before it ships. Other apps get notes later; the dog piece will be the first new one.
- **Phone:** the notes show as a section below the app's content (no side panel).

### 5. Phone (Win95, <768px)

- No drag or resize. Windows open centered, as today (`CLAUDE.md`, Mobile).
- The □ (Maximize) button, decorative today (`ModalWindow.tsx:99`), makes the window full screen and toggles back.
- Reads from the same registry.

## Left to the builder

- Exact registry types and file layout beyond `src/apps/registry.ts`.
- The hook's name and API (e.g. `useWindowManager`).
- Pointer-event details, resize handle size, minimum sizes, the `defaultSize` for each existing app.
- Get Info visual details, within the Aqua reference and the `CLAUDE.md` design rules.
- Which Aqua icon maps to which app (show Jupiter the picks before finalizing).
- Write `docs/ADR/ADR-007-app-registry-window-manager.md` recording approach B, and update the `CLAUDE.md` file structure and `useModal` section.

## Open questions

None.
