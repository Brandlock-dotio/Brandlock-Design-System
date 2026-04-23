# BrandLock — Design System

A design system for **BrandLock** — an enterprise revenue-recovery product that protects brand margin from leaked coupons, competing browser extensions, and unauthorized offers. The brand reads **enterprise-trustworthy, but alive**: built like a financial product, moves like a modern SaaS.

This repo is the canonical design source for any BrandLock surface: landing pages, sub-pages, docs, internal dashboards, decks. Use the tokens in `colors_and_type.css`, the components in `ui_kits/marketing/`, and the rules in this README.

---

## Sources

All material in this system was derived from the files the user uploaded:

- `uploads/brandlock-design-system.md` — a 587-line spec extracted from the live BrandLock marketing pages (`index.html`, `block-extensions.html`, `coupon-intelligence.html`, `intelligent-offers.html`).
- `uploads/brandlock-design-tokens.json` — the same system as structured JSON tokens.

The source HTML files themselves were not provided — every value here traces back to those two spec files. If you have the live HTML, check it in and I can tighten pixel-level fidelity.

---

## Products represented

Based on the uploaded pages, BrandLock has **one primary product surface**: a marketing website. Every page shares the same chrome (ticker → nav → scroll progress) and the same vocabulary of components. The three sub-pages each represent a product pillar:

| Page | Product pillar |
|---|---|
| `index.html` | Flagship landing — overview, ROI calculator, install |
| `block-extensions.html` | Blocking competing browser extensions (Honey, Rakuten, etc) at checkout |
| `coupon-intelligence.html` | Detecting leaked coupons and calculating margin recovery |
| `intelligent-offers.html` | Replacing third-party offers with first-party ones |

There is no dashboard/app UI in the source material. If one exists, flag it and we'll add a second UI kit.

---

## Folder index

```
README.md                    ← you are here
SKILL.md                     ← Agent-Skill entry point (also Claude Code compatible)
colors_and_type.css          ← CSS variables for all color + type tokens
fonts/                       ← webfonts (currently loaded from Google; see caveats)
assets/                      ← logos, icons, generic illustrations
preview/                     ← cards rendered in the Design System tab
ui_kits/
  marketing/
    README.md
    index.html               ← interactive click-thru of the site
    Nav.jsx                  ← ticker + glass nav + scroll progress
    Hero.jsx                 ← bi-weight headline + lock scene
    ProofMarquee.jsx         ← scrolling proof cards
    Accordion.jsx            ← how-it-works synced accordion
    Calculator.jsx           ← dark ROI calculator
    InstallSteps.jsx         ← dark install step cards
    CTABanner.jsx            ← dark CTA band
    Footer.jsx               ← footer (5-col)
    Buttons.jsx              ← primary / ghost / nav CTA
    Atoms.jsx                ← eyebrow, tag, chip, mesh-bg, ticker
```

---

## 1. Content Fundamentals

### Voice

**Enterprise-trustworthy, but alive.** The writing sounds like a financial product's spec sheet, not a growth-hacked SaaS landing page. It earns trust through **specificity**, never superlatives.

### Rules

1. **Short, declarative sentences.** Max ~18 words. Fragments are fine.
2. **Technical but plain.** Exact specifics, then a full stop. Example: *"Drop one line of JavaScript via GTM or Adobe. Done."*
3. **Number-forward.** Every benefit lands on a **green bolded percentage or dollar figure**. Example: *"recovering **2–6% of lost margin**."*
4. **Second person, sparingly.** "Your funnel." "Your margin." Never "our AI does X for your customers."
5. **Casing.** Sentence case for body. `UPPERCASE` only for eyebrows, tags, stat labels, microcopy — always paired with tight letter-spacing.
6. **No emoji as decoration.** Emoji only when they *represent* something real (e.g. the 🍯 inside a mocked-up Honey popup).

### Headline architecture

Every hero/section title is **[lightweight context] + [bold payoff]**, often with the payoff colored orange (action) or green (outcome).

```
Unlock Incremental [Revenue]         ← 200 + 800, payoff green
How we [drive revenue]                ← 300 + 800, payoff ink
How much can we [drive] for you?      ← 300 + 800, payoff orange
Install to revenue lift [in minutes]  ← 300 + 800, payoff orange
Enterprise brands see [+3–20% lift]   ← 300 + 800, payoff green
```

### Banned words & phrases

> AI-powered, cutting-edge, revolutionary, best-in-class, game-changer, seamless, unleash, empower, synergy, leverage (as a verb).

### Microcopy patterns

- **Buttons:** Action verb + arrow. `Get a Quote →` `Estimate your Revenue Lift` `Learn more →`
- **Eyebrows:** Short category labels. `HOW IT WORKS` · `REVENUE CALCULATOR` · `INSTALL`
- **Stat labels:** Uppercase, 10–11px, tight tracking. Single word or very short phrase.
- **Italics:** Exist once — inside rotating-word animations in orange. A signal, not a style.

---

## 2. Visual Foundations

### Color

**One accent per block. Green narrates outcomes. Orange drives action.**

- Default page background is `--off #f7f7fb`. **Never pure white.**
- Text is `--ink #0f1024` (cool near-black). Shadows are cool-tinted (`rgba(15,16,36, .06–.12)`) — never black.
- The `--ink` color is **never used as a background for long reading.** For dark surfaces, use `--navy-d #0d1130` — it has a subtle blue cast that feels less oppressive.
- Dark-section text uses **alpha whites**, not the ink tokens: `rgba(150,165,200,.8)` for body, `#fff` for headings, `rgba(150,180,255,.9)` for eyebrows.
- Global `::selection` is `--blue-l` on `#fff`.
- **Numbers are green.** Any percent or $ that represents a win is `var(--green) 700–900`.

### Type

- **DM Sans** for everything. Variable axis with weights 200–800 and `opsz 9..40`. The full tonal range is actively used.
- **JetBrains Mono** reserved for data — step numbers, coupon codes, URLs, code. Never body.
- **Bi-weight headlines.** Every display mixes 200–300 with 800 in the same sentence.
- **Letter-spacing tightens as size grows.** 48px+ = `-1.8px` to `-3px`. Body never negative.
- **Line-height drops at display sizes.** H1 `0.95`, H2 `1.08`, body `1.7`.
- **Eyebrows** always: uppercase, 11px, 700, `2px` tracking, `--blue` on light / `--d-eyebrow` on dark.

### Spacing

- Container: `max-width 1280px`, `padding 0 56px` desktop, `24px` mobile.
- Section rhythm (padding-y): hero `140 0 0`, primary `100`, light `72–80`, dark CTA `120`, footer `64/32`.
- Not strict 4/8. Card interiors freely use `14, 18, 22px`. **Multiples of 4 at layout scale; looser at component scale.**

### Backgrounds & atmosphere

- **Mesh orbs (signature).** Every light page has three absolutely-positioned blurred circles (80–90px blur), drifting on `translate + scale` over 11–16s, each a different duration so they never sync. Fixed behind content, `pointer-events: none`. On dark sections use navy/green radials at higher opacity.
- **Point cloud (homepage only).** `<canvas>` with ~180 drifting dots in the five brand colors. Runs at `opacity .45`. Sparingly — hero pages only.
- **No photography.** Every "visual" is built from CSS/SVG primitives: browser chrome, extension popup recreations, mono-font code stand-ins, orbit rings, pure-CSS bar charts.

### Corner radii (nested)

Larger containers get larger radii, and the nesting is preserved:

`24px panel → 14px card → 8px button`

| Radius | For |
|---|---|
| 4–5 | tag chips, tiny pills |
| 6–8 | secondary buttons, nav CTA |
| 10–12 | primary buttons, inputs, small cards |
| 14–16 | browser mockups, inner panels |
| 18–22 | proof cards, install cards |
| 24 | hero-level panels |
| 50% / pill | dots, orbs, range thumbs |

### Shadow system (5 tiers, cool-tinted)

```
tier 1  chip         0 4px  16px rgba(15,16,36,.08)
tier 2  card         0 8px  32px rgba(15,16,36,.06)
tier 3  elevated     0 12px 48px rgba(15,16,36,.06)  / 0 16px 48px .08
tier 4  hover        0 28px 60px rgba(15,16,36,.12)
tier 5  dark float   0 20px 60px rgba(0,0,0,.4)
special CTA glow     0 16px 48px rgba(249,115,22,.35)
special success glow 0 8px  32px rgba(34,175,70,.1)
```

**Rule:** light bg → ink-tinted shadow. Dark bg → pure-black shadow. Colored glows only for CTA hover and outcome states.

### Borders & hairlines

Always `1px solid var(--border)` on light, `1px solid var(--d-border)` on dark. **1.5px** only where deliberate (ghost button outline, inner browser-mockup chrome). Never dashed.

### Animation & motion

- **Default easing** `cubic-bezier(.16, 1, .3, 1)` — "snappy-enter, soft-land." Use for nearly everything.
- Linear only for infinite scrolls (ticker, marquee).
- `ease-in-out` only for the mesh orbs and floating chips.
- **Nothing bounces. Nothing overshoots. Nothing spins gratuitously.**
- **Everything resolves.** Loops return cleanly to frame 1.
- Standard patterns:
  - Fade-up entrance: `0.7s` default-ease, `translateY(24 → 0)` + `opacity 0 → 1`, `.reveal` class + IntersectionObserver, children staggered 100ms.
  - Hover lift: `-1px` small / `-2px` button / `-8px + scale(1.02)` card, `0.25–0.35s`.
  - Accordion expand: `max-height 0 → ~220px`, `0.5s`.
  - Ticker / marquee: `22s` / `38–44s` linear infinite (marquee pauses on hover).
  - Mesh orb drift: `11–16s` ease-in-out infinite alternate.
  - Status pulse: `1.2–3.2s` expanding box-shadow ring.
  - Shimmer sweep on button hover: gradient bar translates `-100% → 100%` in `0.5s`.
  - Popup slide (competitor mockups): `6s` translateX + scale + opacity loop.
  - Cursor blink in code mocks: `0.8s step-end infinite`.

### Hover & press states

- Buttons translate up (`-1px` to `-2px`) and gain tier-4 shadow or CTA glow on hover.
- **Nav orange CTA flips to `--ink` on hover** — switches color, does not darken. This is a brand-specific move.
- Cards: translateY `-8px` + `scale(1.02)` + a diagonal sheen sweep (`::after`).
- Ghost button hover: fills with `--navy`, text → `#fff`.
- Press states are not explicitly specified in source. **Assumption:** release `translateY` back to 0 and drop one shadow tier. Flag for confirmation.
- Links darken toward `--ink` or drop opacity to `0.9`.

### Transparency & blur

- The nav uses `rgba(247,247,251,.82)` + `backdrop-filter: blur(24px) saturate(1.8)` — the only routine use of blur.
- The calculator result card uses `backdrop-filter: blur(12px)` over dark.
- Elsewhere, transparency is an alpha white/black on dark surfaces only, never a glassmorphism treatment.

### Layout rules

- Fixed chrome stack, top to bottom: ticker (36px) → scroll progress (2px) → nav (64px).
- Z-index discipline: bg 0, content 1, nav 100, ticker 200, scroll progress 300.
- Hero layout is **2-column, left-aligned text, right-side kinetic visual**. Never centered heroes.
- On mobile (`≤768px`), right-side visuals `display: none`, not stacked — they're supplementary.
- Single breakpoint: **768px**.

### Imagery vibe

- No stock photography.
- If imagery is ever introduced, it must be muted, desaturated, technical (abstract data viz) — not lifestyle.
- Color vibe leans **cool and technical**: navy, blue, off-white. Orange and green are surgical highlights.

---

## 3. Iconography

See `assets/` for the full set.

### Approach

- **Line icons only.** Stroke `2`, `linecap: round`, `linejoin: round`. No filled icons.
- **No icon library in source.** BrandLock ships inline custom SVGs per use. To keep tonal consistency, prefer custom or Lucide (matching stroke style) over Heroicons/Feather mixes.
- **Color inherits from parent** (`stroke="currentColor"`). Typically `--ink` on light, `#fff` on dark.
- **Size:** 22×22 inline; 44×44 padded container inside install step cards (12px radius, translucent white bg).
- **Emoji:** never as decoration. Only when the emoji *is* the content (e.g. 🍯 inside the Honey popup mockup).
- **Unicode glyphs:** used sparingly as separators — the ticker uses `★` between proof items. Arrows `→` are routine in CTAs.

### The padlock mark

The homepage hero features a **bespoke** padlock SVG: two colors (`--navy` body, `--blue` shackle + keyhole), sitting inside a scene of three orbit rings, three colored orbiting dots (orange/blue/green), two expanding pulse rings, three floating chip labels. **This is the primary brand illustrative mark.** Do not substitute with a library lock icon.

### Included assets

- `assets/brandlock-wordmark.svg` — "BrandLock" wordmark (Brand in ink, Lock in blue)
- `assets/brandlock-padlock.svg` — the bespoke hero padlock
- `assets/favicon.svg` — tiny padlock for tabs
- `assets/icon-*.svg` — install-step and nav icons (line, stroke 2)
- `assets/mock-honey.svg` / `mock-rakuten.svg` — stylized competitor extension popup stand-ins

### Caveats

- **Source icon files were not provided.** The SVGs in `assets/` are hand-built in this project to match the spec's visual rules (line, stroke 2, inheritable color). If you have the real inline SVGs from the live site, drop them in `assets/` and we'll swap.

---

## 4. Fonts

- **DM Sans** and **JetBrains Mono** are loaded from Google Fonts via `colors_and_type.css`. No local `.ttf` files were provided, so nothing lives in `fonts/` yet.
- If you need offline / self-hosted fonts, download from [fonts.google.com/specimen/DM+Sans](https://fonts.google.com/specimen/DM+Sans) and [fonts.google.com/specimen/JetBrains+Mono](https://fonts.google.com/specimen/JetBrains+Mono) and place under `fonts/`. **No substitution was required** — both fonts match the source spec exactly.

---

## 5. Using this system

```html
<link rel="stylesheet" href="colors_and_type.css">

<h1 class="t-hero">
  <span class="light">Unlock Incremental</span>
  <span class="gr">Revenue</span>
</h1>

<p class="t-hero-sub">Enterprise brands see +3–20% revenue lift…</p>

<button class="btn-primary">Get a Quote →</button>
```

For a full example, open `ui_kits/marketing/index.html`.
