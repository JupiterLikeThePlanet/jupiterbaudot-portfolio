# COPY.md — jupiterbaudot.dev

All user-facing copy lives here. Never write copy directly in components.
Change the copy here first, then update the component to match.

---

## Meta

Page title (live, `index.html`): jupiterbaudot-portfolio

Planned, not on the site yet (no meta description or OG tags in `index.html`):
- Page title: Jupiter Baudot — Product Engineer
- Description: Senior frontend engineer based in Los Angeles. Frontend roots, full stack reach, design taste included.
- OG title: Jupiter Baudot — Product Engineer
- OG description: Senior frontend engineer · React · TypeScript · Los Angeles

---

## Boot sequences

Mac: ⌘ logo + progress bar (no text)
Win95: Starting Windows 95..._
Win95 label: Jupiter Baudot Portfolio OS

---

## Desktop hero (Mac)

Status badge: STATUS: AVAILABLE FOR HIRE
Name: Jupiter Baudot
Title: Senior Frontend Engineer · Product Engineer
Tagline: Frontend roots, full stack reach, design taste included.
Location line: Los Angeles

## Desktop welcome (Win95)

Name: Jupiter Baudot
Title: Senior Frontend Engineer · Product Engineer

---

## Menu bar (Mac)

Logo: ⌘ Jupiter Baudot
Menus: File · View · Help

File menu
- Header: Get in touch
- 📧 Email — jupiterbaudot@gmail.com
- 💼 LinkedIn — linkedin.com/in/jupiterbaudot
- 🐙 GitHub — github.com/JupiterLikeThePlanet

View menu
- Employer View (opens the "hire me" overlay)

Help menu
- Are you lost? (opens the Help & Support dialog)
- Clippy

## Taskbar (Mac)

Label: jupiterbaudot.dev — portfolio OS v1.0

## Taskbar and Start menu (Win95)

Start button: ⊞ Start
Start menu sidebar: Windows 95
Start menu name: Jupiter Baudot
Start menu role: Senior Frontend Engineer · Product Engineer
Start menu links: same Email, LinkedIn and GitHub lines as the Mac File menu

---

## Icon labels

- About Me
- Skills.txt
- Resume.pdf
- Contact
- Projects
- Minesweeper

## Window titles

- About.txt
- Skills.txt — read only
- Resume.pdf
- Contact
- Projects — in progress
- Minesweeper

---

## About modal

Heading: Jupiter Baudot
Body:
Eight years at Fox Corporation, WebMD, and three SaaS products I designed, built, and shipped solo through my own consulting practice. I write the components, design the systems, and own the full stack when the project calls for it.

Designers trust me because I speak their language. Engineers trust me because I've done the work. I mentor junior devs and bring the kind of clarity that helps teams move with confidence.

Tags: Fox Corporation · WebMD · JLP Tech · LSU CS

---

## Skills modal

Heading: Stack

Primary:
React, TypeScript, Next.js, Node.js, Tailwind, GraphQL, PostgreSQL, Supabase, Drizzle ORM, Anthropic SDK, Playwright, Stripe, Redux

AI tooling:
Claude Code CLI, Cursor, GitHub Copilot, n8n

---

## Resume modal

Heading: Jupiter Baudot
Subtitle: Senior Frontend Engineer · Product Engineer · Los Angeles

Experience lines:
- Fox Corporation · 2022–Present — UI/UX Developer, media asset management platform
- WebMD · 2020–2022 — Frontend Developer, patient scheduling + design system
- JLP Tech Consulting · 2023–Present — Full Stack Engineer, 3+ SaaS products shipped
- Tech Hire · 2018–2020 — Full Stack Developer, mentored 50+ engineers
- Speaker · 2016–2018 — Full Stack Developer, influencer platform

Download link: ⬇ download full resume (downloads `/jupiter-baudot-resume.pdf` as Jupiter_Baudot_Resume.pdf)

---

## Projects modal

Heading: Selected work

Project 1:
- Name: Jove Political Data Visualizer
- Badge: live
- Stack: React · TypeScript · Visx · Claude Skill · Anthropic SDK
- Description: A Claude skill for building political and election data visualizations. Generates complete working components — not just code snippets. Covers gubernatorial, senate, and house races. Follows NYT/Visx production standards.
- Links: demo ↗ (picturethis-jove.vercel.app) · skill ↗ (github.com/JupiterLikeThePlanet/jove-political-data-viz)

Project 2:
- Name: DCG Dental CE Platform
- Badge: live
- Stack: Next.js 14 · Supabase · Stripe · Playwright
- Description: Full-stack continuing education marketplace for dental professionals. 60+ live class listings, auth, payments, admin approval workflows. 2 engineers, 8 weeks to MVP.
- Link: dcgdental.com ↗

Project 3:
- Name: Pi Trading Dashboard
- Badge: coming soon (breaks the CLAUDE.md "no coming soon" rule — open question, see PROJECT_PLAN.md)
- Stack: React · TypeScript · Python · Anthropic SDK · Raspberry Pi
- Description: AI-powered autonomous trading agent with human-in-the-loop approval gates. Runs on two Raspberry Pis. Scheduled Claude API calls with event-driven alerts on significant market moves.

---

## Contact modal

Heading: Get in touch

Links (all open in new tab):
- 📧 Email — jupiterbaudot@gmail.com (mailto link)
- 💼 LinkedIn — linkedin.com/in/jupiterbaudot
- 🐙 GitHub — github.com/JupiterLikeThePlanet

---

## Minesweeper

Flag button tooltip: Flag mode (right-click also works)
Win message: You cleared it! 🎉
Lose message: Boom. Click 🙂 to retry.

---

## "Hire me" overlay (View → Employer View)

Floating text, repeated: HIRE ME
Dismissed by any click or key press.

## Help & Support dialog (Help → Are you lost?)

Title: Help & Support

Step 1: It looks like you're trying to hire a developer. / Would you like help with that?
- Buttons: Yes, hire Jupiter · No (wrong)

Step 2: Are you sure?
- Buttons: Yes, hire Jupiter · Still no

Step 3: ...Still sure?
- Buttons: Yes, hire Jupiter · Yes (you give up)

Every "yes" (and step 3's "no") opens the Contact modal.

## Clippy (Help → Clippy)

Opening: It looks like you're looking at a portfolio. / Would you like help getting Jupiter hired?
Buttons: Yes please · Don't show this again
After "Don't show this again": Oh... okay. 😢

---

## Win95 easter egg icons (mobile only)

- 🌐 Internet
- 🖥️ My Computer

Clicking either opens a dialog:
- Title: Error
- Text: This program is not available in this version of the OS.

---

## Screen reader labels

Text only screen readers announce. Keep it in sync with the visible copy.

- Hero section: Introduction
- Resume download: Download full resume PDF
- Jove links: View Jove Political Data Visualizer demo (opens in new tab) · View Jove Political Data Visualizer skill on GitHub (opens in new tab)
- DCG link: Visit DCG Dental CE Platform (opens in new tab)
- Contact and menu links: "<label>: <address>", e.g. "Email: jupiterbaudot@gmail.com"
- Mac window buttons: Close · Minimize (not available) · Fullscreen (not available); tooltip on the last two: not yet
- Win95 window buttons: Minimize · Maximize · Close
- Minesweeper: New game · Toggle flag mode · "<n> mines remaining" · "<n> seconds" · Minesweeper grid
