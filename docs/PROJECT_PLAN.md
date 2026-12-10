# PROJECT_PLAN.md — jupiterbaudot.dev

## Current phase: MVP shipped — V2 next

Live at jupiterbaudot.dev (redirects to www.jupiterbaudot.dev), deployed on Vercel.

---

## Shipped

### MVP
- Vite + React + TypeScript scaffold, Tailwind v4, `tokens.css` with full palette (OKLCH + hex fallbacks for Safari < 15.4)
- `Desktop.tsx` switches between `MacDesktop` (≥1024px) and `WinDesktop` (<768px)
- Menu bar, Mac taskbar, Win95 taskbar
- `DesktopIcon` and `ModalWindow` (mac + win variants)
- `useClock`, `useModal` (one modal at a time, Escape to close)
- About, Skills, Resume, Contact and Projects modals
- Resume PDF in `/public`, download button wired up
- Email `mailto:` link (menu bar and Win95 desktop)
- Accessibility: `role="dialog"`, `aria-modal`, focus trap
- `prefers-reduced-motion` handling, `backdrop-filter` solid fallback
- Deployed to Vercel with the custom domain

### Beyond the MVP
- Boot sequences (Mac and Win95)
- Easter eggs: Minesweeper (mac + win), Clippy, "hire me" overlay, "Are you lost?" dialog, My Computer dialog
- Projects: DCG Dental CE Platform, Jove Political Data Visualizer, Pi Trading Dashboard

---

## V2

### Design
- [ ] Custom SVG desktop icons replacing emoji (go in `src/assets/icons/`)
- [ ] Real wallpaper — illustrated or textured, not CSS gradients
- [ ] Refined scanline texture
- [ ] Favicon — pixel art style, matches aesthetic (`public/favicon.svg` is still the Vite default)
- [ ] OG image for LinkedIn/social sharing

### Content
- [ ] Copy overhaul — About wording and the rest of the modal copy (to be planned)
- [ ] DCG Dental case study page — problem, solution, stack, outcomes, screenshots
- [ ] Fox Corporation case study — NDA-safe framing

### Technical
- [ ] useModal supports multiple open modals with z-index stacking
- [ ] Keyboard navigation complete
- [ ] React Router for case study sub-pages
- [ ] Vercel OG image generation

### Mobile
- [ ] Win95 easter eggs polished (My Computer exists; Recycle Bin not built yet)
- [ ] Touch gesture: swipe down to close modal

---

## V3 — post-employment or with time

### Full Mac OS window manager
- [ ] Draggable windows (custom hook or react-draggable)
- [ ] Resizable windows
- [ ] Window focus / z-index stacking on click
- [ ] Minimize to taskbar — icon appears in taskbar when minimized
- [ ] Multiple windows open simultaneously
- [ ] Right-click context menu on desktop
- [ ] Finder-style case study browser

---

## Open questions

- Pi Trading Dashboard shows a "coming soon" badge (`ProjectsModal.tsx`), which breaks the CLAUDE.md rule "No placeholder/coming soon sections". Decide during the copy overhaul: ship it, reword it, or hide the card.

---

## ADR log

| # | Decision | Status |
|---|----------|--------|
| ADR-001 | Vite over Next.js | Accepted |
| ADR-002 | Dual OS responsive: Mac OS ≥1024px, Windows 95 <768px | Accepted |
| ADR-003 | System fonts only in MVP | Accepted |
| ADR-004 | Cross-platform emoji fallbacks via `platformEmoji()` | Accepted |
| ADR-006 | CLAUDE.md is the only agent instruction file | Accepted |

ADR-005 was never written as a file. Its decision, one modal open at a time, lives in CLAUDE.md (useModal hook).
