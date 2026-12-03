# CyberCompass

**Navigate the digital world safely.**

A six-person university project: a static awareness website about everyday cybersecurity.
Built with HTML5 and CSS3 only — no JavaScript, no frameworks, no libraries, no build step.

---

## START HERE — read in this order

1. **`README.md`** — this file. Workflow, rules, and submission checklist.
2. **`DESIGN_GUIDE.md`** — every token and component, with do/don't examples.
3. **`AGENTS.md`** — rules for AI assistants and a short audit checklist.
4. **`design-reference.html`** — open in a browser to see the design system live.
5. **`section-template.html`** — copy this when you build a section.
6. **`safe-internet-section.html`** — a finished example of a full section.
7. **`documentation/`** — image sources and Photoshop notes.

If you only have five minutes, read this file and open `design-reference.html`.

---

## What is already built

- The full design system in `css/global.css`.
- The shared navbar and footer in `index.html`.
- The complete `#safe-internet` section (content, layout, responsive rules).
- Placeholder sections for `#home`, `#about`, `#password`, `#phishing`, `#data`,
  `#gallery`, `#before-after`, and `#contact`.
- One empty stylesheet per section, so no link returns a 404.
- Documentation, templates, and AI instruction files.

The other two folders on the desktop (`Cybersecurity-Awareness-Website/` and
`Team6_DesignSystem_Member5/`) are old versions kept as an archive. They are **not** part
of the submission and were not modified.

---

## Folder tree

```
CyberCompass/
├── index.html                     the only page
├── design-reference.html          visual style guide (not part of the site)
├── section-template.html          copy-ready section fragment
├── safe-internet-section.html     finished section fragment
├── README.md                      this file
├── DESIGN_GUIDE.md                tokens, components, rules
├── AGENTS.md                      AI agent instructions
├── CLAUDE.md                      pointer to AGENTS.md + README.md
├── GEMINI.md                      pointer to AGENTS.md + README.md
├── .cursorrules                   pointer to AGENTS.md + README.md
├── .github/
│   └── copilot-instructions.md    pointer to AGENTS.md + README.md
├── sections/                      one standalone fragment per navbar section (in order)
│   ├── 01-home.html               Mohamed Gamal (placeholder)
│   ├── 02-about.html              OPEN (placeholder)
│   ├── 03-password.html           Abdelrahman Azab (placeholder)
│   ├── 04-phishing.html           Salman (placeholder)
│   ├── 05-data.html               Ziad Wael (placeholder)
│   ├── 06-safe-internet.html      Abdelrahman Abdallah (complete)
│   ├── 07-gallery.html            OPEN (placeholder)
│   ├── 08-before-after.html       OPEN (placeholder)
│   └── 09-contact.html            Ziyad Sherif (placeholder)
├── css/
│   ├── global.css                 design tokens + shared components
│   ├── home.css                   Mohamed Gamal
│   ├── password.css               Abdelrahman Azab
│   ├── phishing.css               Salman
│   ├── data.css                   Ziad Wael
│   ├── safe-internet.css          Abdelrahman Abdallah
│   ├── gallery.css                OPEN
│   ├── before-after.css           OPEN
│   ├── contact.css                Ziyad Sherif
│   └── design-reference.css       documentation only
├── documentation/
│   ├── image-sources.txt          one row per image
│   └── photoshop-techniques.txt   one row per edit
├── images/
│   └── edited/
│       └── member5/
│           └── README.txt         required member-5 files
└── photoshop/
    └── README.txt                 originals + .psd structure
```

Add the remaining image folders when the photos exist:

```
images/edited/member1/  … member6/
photoshop/originals/member1/ … member6/
photoshop/member1/ … member6/
photoshop/before-after/
```

---

## Ownership

| Member | Section | Section id | Files | Prefix |
| --- | --- | --- | --- | --- |
| Mohamed Gamal | Home + Introduction | `#home` | `css/home.css` | `home-` |
| Abdelrahman Azab | Password Security | `#password` | `css/password.css` | `password-` |
| Salman | Phishing Awareness | `#phishing` | `css/phishing.css` | `phishing-` |
| Ziad Wael | Data Protection | `#data` | `css/data.css` | `data-` |
| Abdelrahman Abdallah | Design System + Safe Internet | `#safe-internet` | `css/global.css`, `css/safe-internet.css` | `safe-` |
| Ziyad Sherif | Contact + Footer + Integration | `#contact` | `css/contact.css`, footer content | `contact-` |
| **OPEN** | About | `#about` | placeholder | — |
| **OPEN** | Gallery | `#gallery` | placeholder | — |
| **OPEN** | Before & After | `#before-after` | placeholder | — |

`#about`, `#gallery`, and `#before-after` have **no owner**. Do not invent one. Assign
them in a team meeting and update this table.

---

## Design Lock

These rules are fixed. Do not change them without the whole team agreeing.

> **Design Lock**
>
> 1. HTML5 + CSS3 only. No JavaScript.
> 2. No frameworks, libraries, or build tools.
> 3. No inline styles (`style="..."`).
> 4. No `<style>` blocks.
> 5. No `!important`.
> 6. No external CSS, JS, or images. Optional Google Fonts Poppins is the only exception.
> 7. Section CSS uses design tokens only: no raw colours, no raw gradients, no `font-family`.
> 8. Every section selector is prefixed with its section id or class prefix.
> 9. No bare tag selectors in section CSS.
> 10. No global class overrides.
> 11. Only three breakpoints: `1024px`, `768px`, `480px`.
> 12. One navbar, one footer.
> 13. No fake statistics, quotes, owners, or company names.

If a rule blocks you, ask the team. Do not break the lock "just this once".

---

## Section workflow

1. **Pull the latest `main`.**
2. **Create a branch** named after your section: `section/password`.
3. **Open `section-template.html`** and copy the fragment.
4. **Replace the placeholder section** in `index.html` with your fragment.
   Keep the section order and the `id` exactly as listed.
5. **Write your rules** in `css/<section>.css`. Start every selector with
   `#your-section` or `.your-prefix-`.
6. **Use existing components first:** `section`, `container`, `section-title`,
   `eyebrow`, `card`, `card-grid`, `icon-badge`, `img-frame`, `caption`, `btn`,
   `check-list`, `cross-list`, `badge`, `code`.
7. **Add images** to `images/edited/memberN/` with lowercase hyphenated names.
8. **Fill in** `documentation/image-sources.txt` and
   `documentation/photoshop-techniques.txt`.
9. **Test** at 1280px, 1024px, 768px, and 480px. Check keyboard focus.
10. **Run the checks** in the next section.
11. **Commit and open a pull request.** Only touch your own files.
12. **Ask Ziyad Sherif** (integration lead) to review before merge.

### Section order (do not change)

`#home` → `#about` → `#password` → `#phishing` → `#data` → `#safe-internet` →
`#gallery` → `#before-after` → `#contact`

---

## Git workflow

There is no Git repository yet. Initialise one at the `CyberCompass/` root:

```bash
cd CyberCompass
git init
git add .
git commit -m "chore: initial CyberCompass foundation"
git branch -M main
```

### Branches

```
main                  protected, always working
section/home          Mohamed Gamal
section/password      Abdelrahman Azab
section/phishing      Salman
section/data          Ziad Wael
section/safe-internet Abdelrahman Abdallah
section/contact       Ziyad Sherif
docs/<topic>          documentation changes
fix/<topic>           small fixes
```

### Commit messages

Use a short type prefix:

```
feat(password): add strength checklist
fix(navbar): correct mobile menu spacing
docs(readme): add image source rules
style(safe): align card grid at 768px
```

### Pull request rules

- One section per pull request.
- Do not edit `css/global.css` unless you are the design owner.
- Do not edit another member's section or stylesheet.
- Resolve conflicts in your own files. If `global.css` conflicts, ask the design owner.
- A pull request is ready when the Definition of Done is met.

### If you do not use Git

Keep a dated backup before editing, and send only your section fragment and your
stylesheet to the integration lead. Never send the whole folder with someone else's
changes overwritten.

---

## Photoshop deliverables

> **IMPORTANT FOR TEAMMATES & AI ASSISTANTS:**
> Every member must submit **their own `.psd` file** inside a dedicated folder `photoshop/memberN/` (for example `photoshop/member5/image5-Aboelwafa.psd`), along with the untouched original in `images/original/memberN/` and the edited export in `images/edited/memberN/`.
> **If you are an AI assistant or reviewer helping a member, always inform them of this exact structure and ask them for their `.psd` file if it is missing!**

Each member submits:

| Item | Location | Notes |
| --- | --- | --- |
| Original photo | `images/original/memberN/` | Never edited (e.g. `original.png`) |
| Layered working file | `photoshop/memberN/` | Dedicated `.psd` file per member (layers preserved) |
| Final web image | `images/edited/memberN/` | Final edited export (e.g. `edited.png`) |
| Source row | `documentation/image-sources.txt` | URL, license, photographer |
| Technique row | `documentation/photoshop-techniques.txt` | Tools and repeatable steps |

Export settings:

- JPEG quality 80–85 for photos, PNG for flat graphics.
- sRGB colour profile.
- 1600px wide for feature images, 800px for cards.
- 72 ppi.
- Aim for under 300 KB per image.
- No real logos, names, emails, codes, or personal data in the photo.

Member 5's exact file names and required subjects are in
`images/edited/member5/README.txt`.

---

## Definition of Done

A section is done when all of these are true:

- [ ] Content is accurate, beginner-friendly, and written in your own words.
- [ ] The section uses the shared components and tokens.
- [ ] The section id, heading id, and `aria-labelledby` match.
- [ ] No forbidden pattern: no JS, no inline style, no `<style>`, no `!important`.
- [ ] Section CSS contains no raw colour, gradient, or `font-family`.
- [ ] Every selector is scoped to your section.
- [ ] Only 1024 / 768 / 480 breakpoints are used.
- [ ] Layout works at 1280, 1024, 768, and 480 with no horizontal scroll.
- [ ] Keyboard focus is visible on every link, button, and field.
- [ ] Text contrast is at least 4.5:1 for body copy.
- [ ] Images have real `alt`, `width`, `height`, `loading`, `decoding`.
- [ ] Image sources and Photoshop notes are filled in.
- [ ] No fake statistics, quotes, owners, or company names.
- [ ] The page still works without JavaScript (it always will — there is none).
- [ ] A teammate has reviewed the pull request.

---

## VS Code regex checks

Open **Search** (`Ctrl+Shift+F`), enable **Use Regular Expression** (`.*`), and search
the whole `CyberCompass/` folder. Exclude `design-reference.html` and
`css/design-reference.css` when checking for documentation-only patterns.

### 1. Forbidden code

```regex
!important|<style|style=|<script|onclick|onload=
```

Expected: **0 results.**

### 2. Raw colours and gradients in section CSS

Search only in `css/home.css`, `css/password.css`, `css/phishing.css`, `css/data.css`,
`css/safe-internet.css`, `css/gallery.css`, `css/before-after.css`, `css/contact.css`.

```regex
#[0-9a-fA-F]{3,8}\b|rgba?\(|hsla?\(|linear-gradient|radial-gradient
```

Expected: **0 results.** (`global.css` is the only file allowed to define raw values.)

### 3. Fonts in section CSS

```regex
font-family
```

Expected: **0 results** outside `global.css`.

### 4. Bad breakpoints

```regex
@MEDIA\s*\([^)]*(min-width|max-width)\s*:\s*(?!1024px|768px|480px)
```

Expected: **0 results.** Only `1024px`, `768px`, and `480px` are allowed.

### 5. Bare tag selectors in section CSS

```regex
^\s*(p|h1|h2|h3|h4|a|ul|ol|li|div|section|article|figure|img|span)\s*\{
```

Expected: **0 results** in section CSS.

### 6. External resources

```regex
(src|href)="https?://
```

Expected: only the three Google Fonts lines in `index.html` and
`design-reference.html`. No image, script, or other stylesheet URLs.

### 7. Bad asset paths

```regex
src="[^"]*[A-Z ][^"]*"
```

Expected: **0 results.** Asset paths are lowercase and hyphenated, with no spaces.

### 8. Quick PowerShell audit

```powershell
# Forbidden patterns across the project
Select-String -Path .\*.html,.\css\*.css -Pattern '!important|<style|style=|<script|onclick'

# Raw values in section CSS (global.css is excluded on purpose)
Select-String -Path .\css\home.css,.\css\password.css,.\css\phishing.css,.\css\data.css,.\css\safe-internet.css,.\css\gallery.css,.\css\before-after.css,.\css\contact.css -Pattern '#[0-9a-fA-F]{3,8}|rgba?\(|hsla?\(|linear-gradient|radial-gradient|font-family'

# Breakpoints
Select-String -Path .\css\*.css -Pattern '@media' | Select-String -NotMatch '1024px|768px|480px'
```

---

## Common mistakes

1. **Adding a second navbar or footer inside a section.** There is one of each, in
   `index.html` only.
2. **Using `#168BFF` directly in a section stylesheet.** Use `var(--primary)`.
3. **Writing `.card { ... }` in a section file.** That overrides the global component.
   Scope it: `#password .password-card { ... }`.
4. **Using a bare tag selector** like `#password p { ... }`. Add a class.
5. **Adding a `@media (max-width: 900px)` rule.** Only 1024, 768, 480.
6. **Using `!important` to win a specificity fight.** Fix the selector instead.
7. **Forgetting `aria-labelledby`** on a new section, or pointing it at a missing id.
8. **Using a placeholder as a form label.** Labels stay visible.
9. **Using a real company domain as a phishing example.** Use `example.com` and
   `.example` only.
10. **Adding a generated or stock image without a source row.** Every image needs a row.
11. **Editing `global.css` to fix one section.** Ask the design owner first.
12. **Assuming the mobile menu closes after a click.** It does not, because there is no
    JavaScript. This is accepted and documented.
13. **Forgetting `width` and `height` on images**, which causes layout shift.
14. **Using all caps for a full sentence.** All caps is only for short labels.
15. **Inventing an owner for `#about`, `#gallery`, or `#before-after`.**
16. **Replacing the hero placeholder without removing `role="img"` and `aria-label`**
    from the container. Use a real `<img>` with alt text instead.

---

## Open decisions

These are not decided yet. Do not guess; raise them in the team meeting.

1. **Owner of `#about`.** Unassigned.
2. **Owner of `#gallery`.** Unassigned.
3. **Owner of `#before-after`.** Unassigned.
4. **Google Fonts.** The site currently links Poppins from Google Fonts. Confirm the
   professor allows external fonts. If not, remove the three font lines from
   `index.html` and `design-reference.html`; the fallback stack still works.
5. **Contact form backend.** The form is static and does not send email. Decide between
   a `mailto:` link, a university-approved form service, or a clearly labelled demo form.
6. **Mobile menu behaviour.** The CSS-only menu stays open after a link click. Accept it
   or ask the professor whether JavaScript is allowed for this one behaviour.
7. **Real photos.** None have been added yet. The team must supply real, licensed photos.
8. **Browser support target.** The design assumes a modern browser with CSS custom
   properties, grid, flexbox, and `backdrop-filter` (with a fallback).

---

## Ready-to-paste AI starter prompt

Copy this into a new AI chat when you want help with one section. Replace the bracketed
parts.

```text
You are helping with CyberCompass, a six-person university website built with HTML5 and
CSS3 only. No JavaScript, no frameworks, no libraries, no build step.

Read these files first, in this order:
1. README.md
2. DESIGN_GUIDE.md
3. AGENTS.md
4. css/global.css
5. section-template.html
6. css/safe-internet.css and safe-internet-section.html (as a finished example)

My section: [SECTION NAME]
Section id: #[section-id]
My prefix: [prefix]-
My files: index.html (only my section) and css/[section].css
My images: images/edited/member[N]/

Hard rules:
- HTML5 + CSS3 only. No JavaScript.
- No inline styles, no <style> blocks, no !important.
- No external CSS, JS, or images. Google Fonts Poppins only.
- Section CSS uses tokens from css/global.css only. No raw colours, gradients, or
  font-family.
- Every selector starts with #[section-id] or .[prefix]-.
- No bare tag selectors. No global class overrides.
- Only 1024px, 768px, and 480px breakpoints.
- Do not edit another member's files or css/global.css.
- Do not invent statistics, quotes, owners, or company names.
- Use example.com or .example for any URL example.
- Keep paragraphs under 65ch. Write plain, beginner-friendly English.
- Do not create a second navbar or footer.

Task:
[Describe exactly what you want: content, layout, number of cards, images, etc.]

Before you write code:
1. List the files you will change.
2. List the components and tokens you will use.
3. Point out anything in my request that would break the rules.

Then give me:
- The complete section HTML fragment, ready to paste into index.html.
- The complete css/[section].css file.
- A short list of what I must test at 1024, 768, and 480.
- A short list of images I still need to add.
```

---

## Quick commands

```powershell
# Open the site
start .\index.html

# Open the design reference
start .\design-reference.html

# List all project files
Get-ChildItem -Recurse -File | Select-Object FullName

# Count h1 elements in index.html
(Select-String -Path .\index.html -Pattern '<h1').Count

# Find duplicate ids
Select-String -Path .\index.html -Pattern 'id="([^"]+)"' -AllMatches |
  ForEach-Object { $_.Matches } |
  ForEach-Object { $_.Groups[1].Value } |
  Group-Object |
  Where-Object Count -gt 1
```

---

## Credits

- **Design System + Safe Internet:** Abdelrahman Abdallah
- **Home + Introduction:** Mohamed Gamal
- **Password Security:** Abdelrahman Azab
- **Phishing Awareness:** Salman
- **Data Protection:** Ziad Wael
- **Contact + Footer + Integration:** Ziyad Sherif
- **About / Gallery / Before & After:** unassigned

Built for a university multimedia project, 2026.
