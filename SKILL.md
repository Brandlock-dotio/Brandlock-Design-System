# BrandLock Design System — Agent Skill

Use this skill whenever you are designing **any BrandLock surface** — landing pages, sub-pages, docs, decks, internal tools, emails, prototypes. This is the canonical design source; do not invent tokens, colors, type, or components from scratch.

---

## Entry points

1. **Read `README.md`** in the project root. It contains the full brand law: voice, color, type, spacing, shadows, motion, hover/press rules. You must skim it before making anything.
2. **Use `colors_and_type.css`** for tokens. Link it from every new HTML file:
   ```html
   <link rel="stylesheet" href="colors_and_type.css">
   ```
   Do not redefine these variables locally.
3. **Copy from `ui_kits/marketing/`** for components. Do not rebuild `Nav`, `Hero`, `ProofMarquee`, `Accordion`, `Calculator`, `InstallSteps`, `CTABanner`, `Buttons`, or `Atoms` — import them.
4. **Reuse `assets/`** for the wordmark, padlock, icons, and competitor mocks. Do not draw a new padlock; the one in `assets/brandlock-padlock.svg` is the primary brand mark.

---

## Non-negotiables (these define BrandLock)

- **Never pure white.** Page bg is `--off #f7f7fb`. Text is `--ink #0f1024`, never `#000`.
- **Bi-weight headlines.** Every display mixes weight 200–300 with 800 in the same sentence. One phrase light, one phrase bold — often orange or green.
- **Numbers are green.** Any percent or $ that represents a win renders `var(--green)` 700–900.
- **One accent per block.** Green narrates outcomes. Orange drives action. Blue is structural. Never stack them.
- **Cool-tinted shadows.** `rgba(15,16,36, .06–.12)` on light, pure black only on dark. Never warm, never black on light.
- **Mesh orbs behind every light page.** Three blurred circles, drifting 11–16s, each different duration. Fixed, pointer-events: none.
- **Nav CTA flips to ink on hover.** Color swap, not darken. Brand-specific move.
- **No photography. No emoji decoration. No gradient text outside `.gr`.**
- **Line icons only.** Stroke 2, round caps. `stroke="currentColor"`.
- **DM Sans everywhere.** JetBrains Mono only for data (step numbers, codes, URLs).
- **Default easing `cubic-bezier(.16, 1, .3, 1)`.** Nothing bounces. Nothing overshoots.

---

## Working patterns

### Headlines
```html
<h1 class="t-hero">
  <span class="light">Unlock Incremental</span>
  <span class="gr">Revenue</span>
</h1>
```
Use `.light` for the 200-weight phrase and `.gr` (green 800) or `.hl` (orange 800) for the payoff.

### Buttons
Use the kit: `BtnPrimary`, `BtnGhost`. If you must write CSS, follow:
```
primary: bg var(--orange), radius 12, shimmer sweep, hover lift -2px + CTA glow
ghost: 1.5px var(--border), hover fills var(--navy) + text #fff
```

### Sections
- Light sections: `--off` bg + mesh orbs behind.
- Dark sections: `--navy-d` bg, alpha-white text, pure-black shadows.
- Section rhythm: hero `140 0 0`, primary `100`, light `72–80`, dark CTA `120`.

### Reveal on scroll
Add `.reveal` to any block; IntersectionObserver in `Atoms.jsx` handles the fade-up (0.7s, translateY 24 → 0, children stagger 100ms).

---

## Voice

- Short, declarative. Max ~18 words. Fragments are fine.
- Specificity over superlatives. Lead with numbers.
- **Banned:** AI-powered, cutting-edge, seamless, unleash, empower, synergy, leverage (as verb), game-changer.
- Buttons are always `Verb + arrow`: `Get a Quote →`, `Estimate your Revenue Lift →`.

---

## When to ask

- If the user wants a surface that isn't a marketing page (dashboard, email template, slide deck), the kit doesn't cover it directly — extrapolate from tokens + voice + motion rules, and **flag the extrapolation** in your output.
- If source material (screenshots, live URLs, real icon SVGs) exists but wasn't uploaded, ask for it. This system was reconstructed from a written spec, not the live HTML — real source always beats a spec.

---

## Caveats in this system

- The source HTML was not provided; components were built from the 587-line spec. Mock content (customer names, stat values) is illustrative.
- Press states (button mousedown) are not specified in source; the kit approximates them.
- Fonts load from Google Fonts. `fonts/` is empty. Self-host if you need offline.
- Icon SVGs in `assets/` are hand-built to match the spec's stroke rules — swap in real ones if you have them.

---

## Before you ship

- [ ] No pure white, no pure black, no warm shadows.
- [ ] Every headline is bi-weight.
- [ ] Every win-number is green.
- [ ] Mesh orbs (or dark equivalent) present behind hero.
- [ ] Default easing used for all named transitions.
- [ ] Nav CTA flips on hover (if nav is present).
- [ ] Eyebrows are 11px / 700 / 2px tracking / blue.
- [ ] Zero emoji as decoration.
- [ ] Buttons end in `→`.
