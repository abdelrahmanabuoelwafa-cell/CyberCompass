# CyberCompass — Design Guide

The single reference for every visual decision on the site. If a value is not in this
guide or in `css/global.css`, it does not belong on the page.

- **Site name:** CyberCompass
- **Tagline:** Navigate the digital world safely.
- **Stack:** HTML5 + CSS3 only
- **Design owner:** Abdelrahman Abdallah
- **Visual reference:** open `design-reference.html` in a browser

---

## 1. Design direction

A calm, modern, dark interface that feels like a trustworthy navigation tool rather than
a warning poster.

- Deep navy base with blue and cyan accents.
- Soft radial glows and a subtle CSS dot pattern instead of photographic backgrounds.
- Poppins for headings and body, with a system fallback.
- Rounded cards, thin borders, and gentle lift on hover.
- Gradient text used sparingly for one highlighted word.
- Generous spacing and short paragraphs.
- No fear imagery, no hacker clichés, no fake statistics.

---

## 2. Files and ownership

| File | Purpose | Owner |
| --- | --- | --- |
| `css/global.css` | Tokens, reset, typography, layout, shared components | Abdelrahman Abdallah |
| `css/home.css` | Home-only rules | Mohamed Gamal |
| `css/password.css` | Password-only rules | Abdelrahman Azab |
| `css/phishing.css` | Phishing-only rules | Salman |
| `css/data.css` | Data-only rules | Ziad Wael |
| `css/safe-internet.css` | Safe Internet-only rules | Abdelrahman Abdallah |
| `css/contact.css` | Contact-only rules | Ziyad Sherif |
| `css/gallery.css` | Gallery-only rules | OPEN |
| `css/before-after.css` | Before & After-only rules | OPEN |
| `css/design-reference.css` | Documentation page only | Abdelrahman Abdallah |

`design-reference.css` is **not** loaded by `index.html`. It exists only for the style
guide page.

---

## 3. Token philosophy

1. Every colour, gradient, shadow, radius, spacing value, font, and transition is a token
   in `:root` inside `css/global.css`.
2. Section stylesheets use `var(--token)` and never a raw value.
3. Section stylesheets never set `font-family`.
4. Section stylesheets never use `!important`.
5. If a token is missing, ask the design owner. Do not add a local colour.

---

## 4. Colour tokens

All values live in `css/global.css`.

### Core

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#071426` | Page background |
| `--bg-alt` | `#0A1A30` | Alternate section background |
| `--surface` | `#0D2038` | Cards, inputs, navbar fallback |
| `--surface-2` | `#112845` | Nested panels, code blocks |
| `--primary` | `#168BFF` | Primary action, links on hover |
| `--accent` | `#21C7D9` | Accent, icons, focus, eyebrows |
| `--text` | `#F5F8FC` | Headings and strong text |
| `--muted` | `#B8C6D9` | Body copy and secondary text |
| `--on-primary` | `#04121F` | Text on primary/accent surfaces |

### Status

| Token | Value | Use |
| --- | --- | --- |
| `--danger` | `#FF5D6C` | Errors, bad examples |
| `--warning` | `#F5B84B` | Caution |
| `--success` | `#2EDB8D` | Correct examples, confirmation |

### Borders and soft fills

| Token | Use |
| --- | --- |
| `--border` | Standard border |
| `--border-subtle` | Quiet dividers and card edges |
| `--border-hover` | Card hover border |
| `--accent-soft` | Tinted accent background |
| `--accent-line` | Accent border |
| `--primary-soft` | Tinted primary background |
| `--danger-soft`, `--danger-line` | Danger fill and border |
| `--warning-soft`, `--warning-line` | Warning fill and border |
| `--success-soft`, `--success-line` | Success fill and border |
| `--nav-bg` | Translucent navbar background |
| `--placeholder` | Input placeholder text |
| `--transparent` | Named transparent value |

### New required tokens

| Token | Definition | Why |
| --- | --- | --- |
| `--grad-primary` | `linear-gradient(135deg, var(--primary), var(--accent))` | Primary buttons and brand moments |
| `--grad-glow` | Two radial glows | Section and hero atmosphere |
| `--shadow-glow` | Cyan ring + blue glow | Hero image frame and featured panels |
| `--bg-alt` | `#0A1A30` | Section rhythm |
| `--border-subtle` | `rgba(184, 198, 217, 0.1)` | Quiet separation |
| `--blur` | `12px` | Sticky navbar backdrop blur |

---

## 5. Gradients and effects

| Token | Use |
| --- | --- |
| `--grad-primary` | Primary button, banner |
| `--grad-text` | Highlighted hero word, inside `@supports` |
| `--grad-icon` | Icon badge fill |
| `--grad-glow` | Hero and section glow |
| `--grad-divider` | Thin divider between sections |
| `--grad-overlay` | Image bottom overlay |
| `--grad-pattern` | CSS dot pattern (radial dots) |

**Rule:** gradients are only used through these tokens. Never write
`linear-gradient(...)` in a section stylesheet.

**Fallback:** gradient text is wrapped in
`@supports (background-clip: text) or (-webkit-background-clip: text)`. Without support,
the word keeps `--accent` colour.

---

## 6. Typography

| Token | Value | Use |
| --- | --- | --- |
| `--font-head` | Poppins, Segoe UI, Arial, sans-serif | Headings, buttons, brand |
| `--font-body` | Poppins, Segoe UI, Arial, sans-serif | Body copy |
| `--font-mono` | Cascadia Code, Consolas, Courier New | Code and URLs |
| `--text-xs` | `0.75rem` | Labels, badges, footnotes |
| `--text-sm` | `0.875rem` | Captions, nav links |
| `--text-base` | `1rem` | Body |
| `--text-lg` | `1.125rem` | Lead paragraph |
| `--text-xl` | `1.25rem` | Large labels |
| `--text-2xl` | `1.5rem` | Sub-headings |
| `--text-3xl` | `1.875rem` | Section headings |
| `--text-4xl` | `2.25rem` | Large headings |
| `--text-5xl` | `3rem` | Display headings |
| `--text-hero` | `clamp(2.6rem, 6vw, 4.5rem)` | Hero h1 |
| `--text-h2` | `clamp(1.8rem, 3.6vw, 2.75rem)` | Section h2 |
| `--text-h3` | `clamp(1.15rem, 2vw, 1.4rem)` | Card h3 |
| `--leading-tight` | `1.12` | Headings |
| `--leading-normal` | `1.65` | Body |
| `--leading-relaxed` | `1.8` | Lead paragraphs |
| `--tracking-tight` | `-0.02em` | Large headings |
| `--tracking-wide` | `0.14em` | Eyebrows and badges |
| `--measure` | `65ch` | Maximum paragraph width |

**Rules**

- One `h1` per page. It is the hero title.
- Sections use `h2`. Cards use `h3`. Sub-blocks use `h4`.
- Never skip a heading level for visual size. Use the token instead.
- Body paragraphs are capped at `--measure`.
- Do not justify text.
- Do not use all caps for sentences. All caps is only for short eyebrows and badges.

---

## 7. Spacing

| Token | Value |
| --- | --- |
| `--space-1` | `0.25rem` |
| `--space-2` | `0.5rem` |
| `--space-3` | `0.75rem` |
| `--space-4` | `1rem` |
| `--space-5` | `1.5rem` |
| `--space-6` | `2rem` |
| `--space-7` | `2.5rem` |
| `--space-8` | `3rem` |
| `--space-9` | `4rem` |
| `--space-10` | `5rem` |
| `--space-11` | `6rem` |
| `--space-12` | `8rem` |

Use the scale. Do not write `margin: 13px` or `padding: 1.7rem`.

---

## 8. Layout

| Token | Value | Use |
| --- | --- | --- |
| `--container-max` | `1200px` | Content width |
| `--container-pad` | `--space-5` | Side padding (responsive) |
| `--section-pad` | `clamp(72px, 10vw, 120px)` | Section vertical padding |
| `--nav-height` | `72px` | Navbar height and scroll offset |
| `--card-min` | `260px` | Card grid minimum |
| `--split-media` | `52%` | Feature image share |
| `--split-content` | `48%` | Feature content share |
| `--media-height` | `340px` | Feature image height |
| `--media-height-sm` | `220px` | Small image height |
| `--icon-badge-size` | `52px` | Circle badge |
| `--icon-size` | `24px` | Inline SVG |
| `--check-size` | `22px` | Checklist marker |
| `--pattern-size` | `28px` | Dot pattern tile |
| `--textarea-min` | `--space-12` | Textarea minimum height |

Page shell:

```html
<section id="section-id" class="section section--alt" aria-labelledby="section-id-title">
  <div class="section-glow" aria-hidden="true"></div>
  <div class="container">
    <div class="section-title">
      <span class="eyebrow">03 / PASSWORD SECURITY</span>
      <h2 id="section-id-title">Section heading</h2>
      <p class="section-subtitle">One short sentence.</p>
    </div>
  </div>
</section>
```

Alternate `.section` and `.section--alt` down the page for rhythm. Do not stack two
`.section--alt` sections next to each other.

---

## 9. Borders, radius, shadows

### Borders

| Token | Value | Use |
| --- | --- | --- |
| `--border-width` | `1px` | Default |
| `--border-width-strong` | `2px` | Accent underline |
| `--focus-width` | `2px` | Focus outline |
| `--focus-offset` | `3px` | Focus gap |

### Radius

| Token | Value | Use |
| --- | --- | --- |
| `--radius-sm` | `8px` | Chips, small controls |
| `--radius-md` | `12px` | Buttons, inputs |
| `--radius-lg` | `20px` | Cards, image frames |
| `--radius-pill` | `999px` | Badges, pills |

### Shadows

| Token | Use |
| --- | --- |
| `--shadow-sm` | Subtle lift |
| `--shadow-card` | Default card |
| `--shadow-card-hover` | Card hover |
| `--shadow-glow` | Featured frame, hero image |
| `--shadow-btn` | Primary button |
| `--shadow-btn-hover` | Primary button hover |
| `--shadow-badge` | Icon badge and focus ring |
| `--shadow-badge-pulse` | Hero badge pulse |
| `--shadow-image` | Image frame |

---

## 10. Motion

| Token | Value |
| --- | --- |
| `--transition-fast` | `0.2s ease` |
| `--transition-base` | `0.3s ease` |
| `--transition-slow` | `0.6s ease` |
| `--ease-in-out` | `ease-in-out` |
| `--pulse-duration` | `4s` |
| `--lift-card` | `-6px` |
| `--lift-btn` | `-2px` |
| `--zoom-img` | `1.04` |
| `--delay-1` … `--delay-4` | `0.08s` … `0.32s` |

Animation utilities:

- `.fade-up` — fade and rise once on load.
- `.delay-1` … `.delay-4` — stagger children.
- Hero badge pulses continuously with `hero-pulse`.

Reduced motion:

```css
@media (prefers-reduced-motion: reduce) {
  :root {
    --transition-fast: 0s;
    --transition-base: 0s;
    --transition-slow: 0s;
    --delay-1: 0s;
    --delay-2: 0s;
    --delay-3: 0s;
    --delay-4: 0s;
  }

  html {
    scroll-behavior: auto;
  }

  .fade-up,
  .hero-badge {
    animation: none;
  }
}
```

This is done with token overrides, not `!important`.

---

## 11. Layering and blur

| Token | Value | Use |
| --- | --- | --- |
| `--z-base` | `0` | Base |
| `--z-glow` | `1` | Decorative glow |
| `--z-content` | `2` | Section content |
| `--z-nav` | `100` | Navbar |
| `--blur` | `12px` | Navbar backdrop blur |

The navbar uses `backdrop-filter: blur(var(--blur))`. A `@supports not (...)` fallback
switches it to a solid `--bg` background.

---

## 12. Components

### 12.1 Navbar

- One shared navbar in `index.html`.
- Sticky, blurred, thin bottom border.
- Inline SVG compass logo, no image file.
- Active link uses `aria-current="page"`.
- Mobile menu is a pure CSS checkbox technique.

```html
<header class="navbar">
  <div class="container navbar-inner">
    <a class="brand" href="#home">…</a>
    <input class="nav-toggle" type="checkbox" id="nav-toggle" aria-label="Toggle navigation menu">
    <label class="nav-burger" for="nav-toggle">…</label>
    <nav class="nav" aria-label="Main navigation">
      <ul class="nav-links">…</ul>
    </nav>
  </div>
</header>
```

Do not create a second navbar. Do not add JavaScript to close the menu. The menu stays
open after a link click; this is a documented limitation.

### 12.2 Hero

Classes: `hero`, `hero-inner`, `hero-copy`, `hero-badge`, `hero-badge-dot`,
`hero-title`, `hero-title-accent`, `hero-text`, `hero-actions`, `hero-media`,
`hero-placeholder`.

- Two-column grid on desktop, one column at 1024px.
- Glowing frame around the media.
- Highlighted word uses `--grad-text` with an `--accent` fallback.
- Member 1 replaces the placeholder block with a local image.

**Replacing the hero placeholder:** remove `role="img"` and `aria-label` from the
container, replace the inner placeholder with a real `<img>` that has `alt`, `width`,
`height`, `loading`, and `decoding`, and keep the `hero-media` frame.

### 12.3 Section title and eyebrow

```html
<div class="section-title">
  <span class="eyebrow">04 / PHISHING AWARENESS</span>
  <h2 id="phishing-title">Phishing awareness</h2>
  <p class="section-subtitle">One short sentence.</p>
</div>
```

- Eyebrow is uppercase, `--text-xs`, wide tracking, with a short accent line.
- The number matches the section order: 01 Home … 09 Contact.

### 12.4 Buttons

| Class | Use |
| --- | --- |
| `.btn` | Base, required on every button |
| `.btn-primary` | Main action, gradient, dark text |
| `.btn-secondary` | Quiet action, outline |
| `.btn-sm` | Compact button |

```html
<a class="btn btn-primary" href="#contact">Ask a question</a>
<a class="btn btn-secondary" href="#safe-internet">Check your habits</a>
```

- One primary button per section.
- Primary text is `--on-primary` for contrast.
- Buttons lift `-2px` on hover.
- Never use a `<div>` as a button.

### 12.5 Cards and grid

```html
<div class="card-grid">
  <article class="card">
    <div class="icon-badge" aria-hidden="true">…svg…</div>
    <h3>Card title</h3>
    <p>Two or three short sentences.</p>
  </article>
</div>
```

- `.card-grid` uses `auto-fit` and `minmax`, so it wraps without extra breakpoints.
- Cards lift `-6px` and glow on hover.
- Do not change card padding or radius per section.

### 12.6 Icon badge

- 52px circle, gradient fill, accent border, glow.
- Inline SVG only, `stroke="currentColor"`, `aria-hidden="true"`, `focusable="false"`.
- Icons are decorative; the heading carries the meaning.

### 12.7 Image frame and caption

```html
<figure>
  <div class="img-frame">
    <img src="images/edited/member5/image1-edited.jpg"
         alt="Describe what is visible"
         width="1200" height="800" loading="lazy" decoding="async">
  </div>
  <figcaption class="caption">Short context, not a repeat of the alt text.</figcaption>
</figure>
```

- Always set `width`, `height`, `loading`, and `decoding`.
- Alt text describes the photo, not the lesson.
- Local images only. No hotlinking.
- The frame adds a bottom overlay and a slow zoom on hover.

### 12.8 Badges

`.badge`, `.badge--success`, `.badge--warning`, `.badge--danger`.

Use badges for status labels only, not for decoration.

### 12.9 Code and URLs

`.code` for inline technical text, `.code--danger` for a bad example.

- Use fake domains only: `example.com`, `example.org`, `.example`.
- Never show a real company domain as a "bad" example.

### 12.10 Lists

- `.check-list` — good habits, accent check marks.
- `.cross-list` — mistakes, danger cross marks.
- Both reset list styling; keep `role="list"` on the `<ul>`.

### 12.11 Forms

```html
<div class="form-grid">
  <div class="field">
    <label for="email">Email address</label>
    <input id="email" name="email" type="email" autocomplete="email">
  </div>
  <div class="field full">
    <label for="message">Message</label>
    <textarea id="message" name="message"></textarea>
  </div>
</div>
```

- Labels are always visible. Placeholders are hints, not labels.
- `.full` spans both columns.
- Focus uses the accent border and badge shadow.
- The static form does not send email. Say so in the contact copy.

### 12.12 Footer

- One shared footer in `index.html`.
- Three columns on desktop, one at 768px.
- Content owner: Ziyad Sherif.
- Includes brand, short description, two link groups, and a bottom bar.

### 12.13 Utilities

| Class | Use |
| --- | --- |
| `.container` | Max width and side padding |
| `.measure` | 65ch limit |
| `.center` | Text centre |
| `.stack` | Vertical flex with gap |
| `.mt-1` … `.mt-4` | Top margin scale |
| `.visually-hidden` | Screen-reader-only text |
| `.skip-link` | Skip to content |
| `.fade-up` | Entrance animation |
| `.text-accent`, `.text-muted` | Text colour |

---

## 13. Naming rules

- Section wrapper: `id="section-id"` and `class="section prefix-section"`.
- Every custom class starts with the section prefix: `safe-feature`, `password-card`,
  `phishing-warning`, `data-table`, `contact-form`, `gallery-item`.
- Use lowercase and hyphens. No camelCase, no underscores.
- State and variation use a double hyphen: `badge--danger`, `section--alt`.
- Do not create a class that matches a global class name.
- Do not style another section's prefix.
- Section CSS selectors must start with `#section-id` or `.prefix-`.

Good:

```css
#safe-internet .safe-feature { … }
#safe-internet .safe-card-title { … }
```

Bad:

```css
.safe-feature { … }          /* not scoped */
#safe-internet p { … }       /* bare tag */
.card { … }                  /* global override */
```

---

## 14. Do and don't

### Do

- Use tokens for every value.
- Use existing components before adding new ones.
- Keep paragraphs under 65ch.
- Write short, plain sentences.
- Test at 1024, 768, and 480.
- Keep focus visible.
- Use fake domains in examples.
- Document image sources and edits.

### Don't

- Don't add JavaScript.
- Don't use inline styles or `<style>` blocks.
- Don't use `!important`.
- Don't hard-code colours, gradients, or fonts in section CSS.
- Don't use bare tag selectors in section CSS.
- Don't add breakpoints other than 1024, 768, 480.
- Don't edit `global.css` without the design owner.
- Don't duplicate the navbar or footer.
- Don't invent statistics, quotes, owners, or company names.
- Don't use real logos or personal data in images.
- Don't replace missing photos with generated fakes.

---

## 15. Contrast

Measured with the WCAG relative-luminance formula.

| Foreground | Background | Ratio | Result |
| --- | --- | --- | --- |
| `--text` `#F5F8FC` | `--bg` `#071426` | 17.34:1 | AAA |
| `--muted` `#B8C6D9` | `--bg` `#071426` | 10.66:1 | AAA |
| `--muted` `#B8C6D9` | `--surface` `#0D2038` | 9.46:1 | AAA |
| `--accent` `#21C7D9` | `--bg` `#071426` | 9.00:1 | AAA |
| `--primary` `#168BFF` | `--bg` `#071426` | 5.43:1 | AA |
| `--on-primary` `#04121F` | `--primary` `#168BFF` | 5.55:1 | AA |
| `--on-primary` `#04121F` | `--accent` `#21C7D9` | 9.21:1 | AAA |
| `--danger` `#FF5D6C` | `--bg` `#071426` | 6.19:1 | AA |
| `--warning` `#F5B84B` | `--bg` `#071426` | 10.41:1 | AAA |
| `--success` `#2EDB8D` | `--bg` `#071426` | 10.23:1 | AAA |

Rules:

- Body text must reach 4.5:1.
- Large text (24px+ or 19px bold) must reach 3:1.
- Never put `--primary` text on `--surface` for small copy without checking.
- Never rely on colour alone. Pair colour with a label or icon.

---

## 16. Responsive rules

Only three breakpoints exist.

### 1024px

- Navbar collapses to the CSS-only menu.
- Hero becomes one column.
- Safe Internet feature becomes one column.
- Footer becomes 1.5fr / 1fr / 1fr.

### 768px

- Section padding drops to 72px.
- Hero actions stack and go full width.
- Footer becomes one column.
- Form grid becomes one column.
- Safe Internet grids become one column.

### 480px

- Section padding drops to 56px.
- Hero type shrinks.
- Card padding drops to `--space-5`.
- Section title margin tightens.

Test order: 1280 → 1024 → 768 → 480. Check horizontal scroll at every step.

---

## 17. Accessibility

- One `h1`, then `h2` per section, `h3` inside cards.
- Every section has `aria-labelledby` pointing to its heading id.
- Decorative SVG: `aria-hidden="true"` and `focusable="false"`.
- Every image has meaningful `alt` text, or `alt=""` if purely decorative.
- Focus is always visible: 2px accent outline with 3px offset.
- Skip link is the first focusable element.
- The mobile menu checkbox has an accessible label.
- Colour is never the only signal.
- Motion respects `prefers-reduced-motion`.
- Target size for links and buttons is at least 44px where practical.
- Forms use real `<label for="...">`.
- No content is hidden behind hover only.

---

## 18. Visual QA checklist

- [ ] Dark navy background, blue/cyan accents, no stray colours.
- [ ] Poppins loads, fallback looks acceptable if it does not.
- [ ] Hero glow, dot pattern, and badge pulse are visible but subtle.
- [ ] Navbar is sticky and blurred; mobile menu opens and closes.
- [ ] Eyebrows, headings, and subtitles align on every section.
- [ ] Cards share radius, border, padding, and hover lift.
- [ ] Icon badges are perfect circles with inline SVG.
- [ ] Images fill their frames without distortion.
- [ ] Paragraphs stop at 65ch.
- [ ] Buttons have readable dark text on the gradient.
- [ ] Focus ring is visible on every interactive element.
- [ ] Reduced motion disables animation.
- [ ] No horizontal scroll at 1024, 768, or 480.
- [ ] No `!important`, inline styles, `<style>`, or JavaScript.
