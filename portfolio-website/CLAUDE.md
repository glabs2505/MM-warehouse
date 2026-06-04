# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project
Portfolio cá nhân của Adam — giới thiệu dịch vụ AI automation (VietTech Automation).
Static site thuần HTML/CSS/JS, không có build step hay framework.

## Structure
```
index.html   — single-page layout (Home, About, Skills, Projects, Contact)
style.css    — dark theme, CSS variables, responsive (mobile-first breakpoints: 900px, 640px, 400px)
script.js    — vanilla JS: navbar scroll, mobile menu, scroll reveal, skill bars, counter animation, contact form
```

---

## Figma / Design System Integration Rules

### 1. Design Tokens

All tokens live in `:root` in `style.css` (lines 4–26). Map Figma styles directly to these variables — never hard-code color or radius values in components.

#### Color Tokens
```css
/* Backgrounds */
--bg-primary:    #0a0a0a   /* Page background */
--bg-secondary:  #111111   /* Alternate sections (.section-alt) */
--bg-card:       #161616   /* Card surfaces */
--bg-card-hover: #1c1c1c   /* Card hover state */

/* Borders */
--border:        #2a2a2a   /* Default border */
--border-hover:  #404040   /* Hover/active border */

/* Text */
--text-primary:  #f0f0f0   /* Body copy, headings */
--text-secondary:#888888   /* Subtitles, descriptions */
--text-muted:    #555555   /* Labels, placeholders, footers */

/* Accent (indigo) */
--accent:        #6366f1   /* Primary CTA, links, icons */
--accent-hover:  #818cf8   /* Accent hover state */
--accent-glow:   rgba(99,102,241,0.15)  /* Glow/background tints */
```

#### Typography Tokens
```css
--font: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif
/* Weights used: 300, 400, 500, 600, 700 (loaded from Google Fonts) */
/* Base size: 16px — all sizing relative to this */
```

Fluid type sizes (use `clamp()` for responsive headings):
| Element | CSS |
|---------|-----|
| Section title | `clamp(2rem, 5vw, 3rem)`, weight 700, letter-spacing -0.03em |
| Hero name | `clamp(3rem, 8vw, 5.5rem)`, weight 700, letter-spacing -0.04em |
| Hero subtitle | `clamp(1.2rem, 3vw, 1.8rem)`, weight 400 |
| Body | 1rem / 1.05rem, line-height 1.6–1.8 |
| Small labels | 0.75rem–0.85rem, letter-spacing 0.05–0.1em, uppercase |

#### Spacing & Shape Tokens
```css
--radius:    12px   /* Cards, image frames */
--radius-sm:  8px   /* Buttons, inputs, badges */
```

Section padding: `100px 0` (desktop), `72px 0` (≤640px).
Container: max-width `1100px`, padding `0 24px` (0 16px at ≤400px).

#### Motion Tokens
```css
--transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1)  /* All hover transitions */
/* Scroll reveal: opacity+translateY(28px) → 0, duration 0.7s, same easing */
/* Skill bar fill: width 0 → data-width%, duration 1.2s, same easing */
/* Counter: cubic ease-out (1 - (1-t)³), duration 1500ms */
```

#### Shadow Tokens
```css
--shadow:    0 4px 24px rgba(0,0,0,0.4)    /* Card hover */
--shadow-lg: 0 12px 48px rgba(0,0,0,0.6)   /* Project card hover */
```

---

### 2. Component Inventory

No JS framework — components are semantic HTML + CSS class patterns.

#### Button
```html
<!-- Primary -->
<a href="#" class="btn btn-primary">Label</a>

<!-- Ghost / secondary -->
<a href="#" class="btn btn-ghost">Label</a>

<!-- Full-width (forms) -->
<button type="submit" class="btn btn-primary btn-full">
  <span class="btn-text">Label</span>
  <span class="btn-loading" hidden>Loading…</span>
</button>
```
- Padding: `13px 28px`, border-radius: `--radius-sm`, font-size: `0.9rem`, weight 500
- Primary: bg `--accent`, hover bg `--accent-hover` + `box-shadow 0 0 24px --accent-glow` + `translateY(-1px)`
- Ghost: transparent bg, border `--border`, hover border `--border-hover`

#### Card (Skill / Project)
```html
<!-- Skill card -->
<div class="skill-card" data-reveal>
  <div class="skill-icon"><!-- inline SVG, 44×44, color: --accent --></div>
  <h3>Title</h3>
  <p>Description</p>
  <div class="skill-bar"><div class="skill-fill" data-width="85"></div></div>
</div>

<!-- Project card -->
<article class="project-card" data-reveal>
  <div class="project-tag">Category</div>
  <h3>Project Name</h3>
  <p>Description</p>
  <div class="project-tech"><span>Tech</span></div>
  <div class="project-links">
    <a href="#" class="project-link">Live Demo →</a>
    <a href="#" class="project-link project-link-ghost">GitHub</a>
  </div>
</article>
```
- Card bg: `--bg-card`, border: `1px solid --border`, border-radius: `--radius`, padding: 28–32px
- Hover: `translateY(-4px)` + `--shadow` / `--shadow-lg`
- Project card has a `::before` accent line (top edge, gradient through `--accent`, opacity 0→1 on hover)

#### Badge / Tag
```html
<div class="project-tag">Featured</div>  <!-- accent-colored pill -->
<span>Tech name</span>                   <!-- inside .project-tech, muted pill -->
```
- Tag: font-size 0.72rem, uppercase, letter-spacing 0.1em, bg `--accent-glow`, border `rgba(99,102,241,0.2)`, border-radius 99px
- Tech pill: font-size 0.75rem, bg `--bg-secondary`, border `--border`, border-radius 99px

#### Form Group
```html
<div class="form-group">
  <label for="field">Label</label>
  <input type="text" id="field" />  <!-- or <textarea> -->
</div>
```
- Input bg: `--bg-card`, border `--border`, border-radius `--radius-sm`, padding `13px 16px`
- Focus: border `--accent`, box-shadow `0 0 0 3px --accent-glow`
- Error state: border `#ef4444`

#### Status Message
```html
<p class="form-status success" hidden>…</p>
<p class="form-status error-msg" hidden>…</p>
```
- Success: bg `rgba(34,197,94,0.1)`, color `#22c55e`
- Error: bg `rgba(239,68,68,0.1)`, color `#ef4444`

---

### 3. Frameworks & Libraries

| Layer | Choice |
|-------|--------|
| Framework | None — vanilla HTML/CSS/JS |
| CSS methodology | Global stylesheet + utility classes, CSS custom properties |
| Build system | None — open `index.html` directly in browser |
| Font | Inter (Google Fonts CDN, weights 300/400/500/600/700) |
| Icons | Inline SVGs only (no library) |

---

### 4. Asset Management

- **No external images** — profile photo is an SVG placeholder (`.image-placeholder`) inside `.image-frame`
- **No CDN** — all assets are local (single CSS file, single JS file)
- **SVG icons** are inline in `index.html` inside `.skill-icon` divs — 24×24 viewBox, `stroke="currentColor"`, `stroke-width="1.5"`, `fill="none"`
- To add a real profile photo: replace `.image-placeholder` SVG with `<img src="photo.jpg" alt="…">` inside `.image-frame`

---

### 5. Icon System

All icons are inline SVGs — no icon font or sprite sheet.

**Convention:**
```html
<div class="skill-icon">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
    <!-- path data -->
  </svg>
</div>
```
- Container size: 44×44px, color inherited from `--accent` via `color: var(--accent)` on `.skill-icon`
- SVG uses `stroke="currentColor"` — it inherits the container color automatically
- No icon naming convention beyond the section context (skill-icon, social link text abbreviations)

Social links in footer use text abbreviations (`GH`, `LI`, `TW`) — not SVG icons.

---

### 6. Styling Approach

- **No CSS Modules, no Styled Components, no utility framework (Tailwind)**
- Single `style.css` — structured by section with comment banners
- CSS custom properties for the entire design system (see Token Definitions above)
- BEM-inspired naming (`.section-title`, `.skill-card`, `.project-link-ghost`) but not strict BEM
- Global reset via `*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0 }`
- Smooth scroll via `html { scroll-behavior: smooth }`

**Responsive breakpoints:**
| Breakpoint | Change |
|------------|--------|
| ≤900px | Grids collapse: skills/projects 3→2 col; about 2→1 col |
| ≤640px | Nav links become fullscreen overlay; grids go 1 col; hero CTA stacks |
| ≤400px | Container padding tightens to 16px |

---

### 7. JS Interaction Patterns

When implementing new sections from Figma, apply these patterns:

**Scroll reveal** — add `data-reveal` to any element; JS handles the rest automatically:
```html
<div class="new-section-card" data-reveal>…</div>
```

**Animated counter** — add `data-count="N"` to a `<span>`:
```html
<span class="stat-number" data-count="42">0</span>
```

**Skill bar** — add `data-width="N"` to `.skill-fill` (N = percent):
```html
<div class="skill-bar"><div class="skill-fill" data-width="90"></div></div>
```

**Contact form** — wire to real endpoint at `script.js:142` (replace the `setTimeout` mock with a `fetch` to Formspree or n8n webhook URL).

---

### 8. Figma → Code Translation Guide

| Figma concept | How it maps here |
|---------------|-----------------|
| Color styles | CSS custom property in `:root` (see Color Tokens) |
| Text styles | `clamp()` font-size + weight class on existing HTML elements |
| Component / Frame | Semantic HTML element + CSS class (no JS component system) |
| Auto Layout (row) | `display: flex; gap: Npx` |
| Auto Layout (column) | `display: flex; flex-direction: column; gap: Npx` |
| Grid layout | `display: grid; grid-template-columns: repeat(N, 1fr); gap: Npx` |
| Border radius | Use `--radius` (12px) or `--radius-sm` (8px); pills use `border-radius: 99px` |
| Hover/focus state | Add CSS on `:hover` / `:focus` using transition `var(--transition)` |
| Glow effect | `box-shadow: 0 0 24px var(--accent-glow)` |
| Accent line (top of card) | `::before` pseudo-element with `background: linear-gradient(90deg, transparent, var(--accent), transparent)` |
| New section | Copy pattern: `<section id="X" class="section [section-alt]">` with `data-reveal` on children |

---

## Preview locally
Mở `index.html` trực tiếp trong browser — không cần server.
Hoặc dùng VS Code Live Server extension.

## Customization Checklist
Những chỗ cần thay trước khi deploy:
- `index.html`: thay `Your Name` → tên thật, cập nhật `<meta>` description/keywords
- Projects section: thay `href="#"` → link thật (Live Demo, GitHub)
- Contact form: thay mock `setTimeout` (dòng 142 `script.js`) → fetch thật (Formspree hoặc n8n webhook)
- Footer: cập nhật social links (GH, LI, TW)
