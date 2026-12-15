# Section Edges (Stacked Panels) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Where the background color changes, the lower section rises over the previous one as a rounded, gray-rimmed panel instead of meeting it at a hard 4px rule.

**Architecture:** One shared CSS class `.panel` in `src/styles/global.css` carries the shape (radius, rim, shadow, overlap). Projects, Skills, Off the Clock and Contact add it to their root element and drop their inline 4px rules. Later sections already paint over earlier ones (DOM order, all `position: relative`).

**Tech Stack:** Vite + React + TypeScript, plain CSS.

**Spec:** `docs/superpowers/specs/2026-12-15-section-edges-design.md`

## Global Constraints

- Radius 40px; 28px under 700px (`@media (max-width:699px)`, the site's phone breakpoint).
- Rim: `border-top: 3px solid #D5DAE1`. Shadow: `0 -6px 14px rgba(60,64,70,.05)`.
- Overlap: `margin-top: -40px` (section roots use `zoom: var(--z)`, so it scales with the page on phones).
- No animation. Keep canvas ids and other inline styles untouched.
- Hero, About, Experience unchanged.

## Review Focus

- Phone width (390px): panels still overlap cleanly and centered columns don't shift. Check by screenshot.
- iPod MENU jump to Projects/Skills/Off/Contact lands with the rim at the top of the viewport, and the section highlight in the navigator is still correct.
- Avatar walking / focus views (`poseBeside`, concert card) still position beside their targets; they measure rects, so they should be unaffected. Spot-check one focus view.
- Staff ribbon canvases (`stf-*`) still draw inside each panel and are clipped by the rounded corners, not by the previous section.
- Skills' scanline background covers the blue of Projects underneath its rounded corners.

---

### Task 1: Panel edges

**Files:**
- Modify: `src/styles/global.css` (add `.panel` rules next to `.shift` at line ~71, and a phone override)
- Modify: `src/components/Projects.tsx:7` — className `shift panel`; remove `borderTop` and `borderBottom`
- Modify: `src/components/Skills.tsx:7` — className `shift panel`; add `backgroundColor: '#FFFFFF'` and `backgroundImage: 'repeating-linear-gradient(0deg, #F3F5F8 0px, #F3F5F8 2px, #FFFFFF 2px, #FFFFFF 6px)'` (the root's scanline, copied from `App.tsx:49`)
- Modify: `src/components/OffTheClock.tsx:9` — className `shift panel`; remove `borderTop`
- Modify: `src/components/Contact.tsx:7` — className `shift panel`

**Interfaces:**
- Produces: CSS class `.panel` (border-radius 40px 40px 0 0, rim, shadow, margin-top -40px).

- [ ] **Step 1: Add `.panel` to `global.css`** with the Global Constraints values; add `.panel{border-radius:28px 28px 0 0}` inside a `@media (max-width:699px)` rule.
- [ ] **Step 2: Update the four components** as listed under Files.
- [ ] **Step 3: Build.** Run `npm run build`. Expected: `✓ built`, no TypeScript errors.
- [ ] **Step 4: Visual check.** Serve `dist/` (`npx vite preview`), click past the boot screen, screenshot each of the four boundaries at 1440px and 390px wide. Expected: rounded rimmed top on Projects, Skills, Off the Clock, Contact; no 4px gray rules; no blue showing through Skills except behind its rounded corners.
- [ ] **Step 5: Review Focus checks.** Use the iPod MENU to jump to Skills and Contact; open one concert focus view. Expected: rim at viewport top after a jump, navigator highlight matches, avatar beside the focused card.
- [ ] **Step 6: Commit.**

```bash
git add src/styles/global.css src/components/Projects.tsx src/components/Skills.tsx src/components/OffTheClock.tsx src/components/Contact.tsx docs/superpowers
git commit -m "Soften section color changes with stacked panel edges"
```

Note: port comparison scenarios covering these sections will now differ from the baseline; that's expected until the baseline commit is moved.
