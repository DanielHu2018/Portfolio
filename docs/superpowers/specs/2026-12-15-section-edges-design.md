# Section edges: stacked panels

**Why:** the hard color jumps between sections feel abrupt. Daniel wants the handoffs to feel smoother and intentional.

**Goal:** where the background color changes, the lower section rises over the one above as a rounded panel with a gray rim, echoing the hero's link dock. Content, layout and behavior of every section stay the same.

**Non-goals:** no motion (panels don't animate in), no change to iPod jump scrolling, no change to where the color itself changes.

## Approaches

- **A · Blend:** remove the rules and fade colors over a tall stretch. Smoothest, but blurs where sections begin.
- **B · Stacked panels (picked):** rounded, rimmed panels overlapping the previous section. Keeps sections distinct and matches the Wii-panel look and the hero dock.
- **C · Color follows scroll:** one fixed background that interpolates with scroll. No edges at all, but loses section identity and adds scroll-driven JS.

Daniel picked B from side-by-side mockups.

## Design

- Boundaries: Experience→Projects, Projects→Skills, Skills→Off the Clock, Off the Clock→Contact. Hero→About and About→Experience are unchanged.
- The lower section: top corners rounded 40px (28px under 700px), 3px `#D5DAE1` top rim, faint upward shadow, pulled up ~40px over the previous section's bottom padding, stacked above it.
- Remove the 4px rules: Projects top and bottom, Off the Clock top.
- Skills gets its own white scanline background so it covers the blue.

## Calls made (Claude's, open to override)

- Static shape only, no scroll animation.
- iPod jumps land on the panel's rim.
- Staff ribbon canvases get clipped by the rounded corners; intended.

## Constraints

- Keep canvas ids and inline styles that code matches by string.
- Port comparison scenarios that capture these edges will fail until the baseline commit is moved.

## Update (2026-12-15)

After trying the panels live, Daniel switched to **A · Blend**: each section with a color change fades in from the color above over its first 220px (Off the Clock to Contact fades through white to avoid a green midpoint). The `.panel` class is removed.
