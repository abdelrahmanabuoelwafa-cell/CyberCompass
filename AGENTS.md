# AGENTS.md — CyberCompass

Instructions for any AI coding agent working in this repository. Read this file and
`README.md` before changing anything.

## Project

CyberCompass is a six-person university awareness website about everyday cybersecurity.
Tagline: **Navigate the digital world safely.**

Stack: HTML5 + CSS3 only. No JavaScript, no frameworks, no libraries, no build step,
no external CSS or JS. Optional Google Fonts (Poppins) is the only external request.

## Non-negotiable rules

1. **Do not use JavaScript.** No `<script>`, no `onclick`, no inline event handlers.
2. **No inline styles.** No `style="..."` attributes.
3. **No `<style>` blocks.** All CSS lives in `css/*.css`.
4. **No `!important`.**
5. **No raw colours, gradients, or `font-family` in section CSS.** Use tokens from
   `css/global.css` only.
6. **Every section selector is prefixed** with its section id or class prefix.
   No bare tag selectors in section CSS (for example `p { }` is forbidden).
7. **Only three breakpoints:** `1024px`, `768px`, `480px`.
8. **One navbar and one footer.** They live in `index.html` only. Never duplicate them
   in a section fragment.
9. **Do not edit another member's files** without asking. Ownership is listed below.
10. **No fake statistics, no invented quotes, no real company names or logos** in
    examples or images.
11. **Do not invent an owner** for `#about`, `#gallery`, or `#before-after`.
12. **Do not generate or download fake images.** Real photos are added manually by the
    team. Missing images are expected until then.

## Ownership

| Member | Section | Files | Prefix |
| --- | --- | --- | --- |
| Mohamed Gamal | Home + Introduction | `#home`, `css/home.css` | `home-` |
| Abdelrahman Azab | Password Security | `#password`, `css/password.css` | `password-` |
| Salman | Phishing Awareness | `#phishing`, `css/phishing.css` | `phishing-` |
| Ziad Wael | Data Protection | `#data`, `css/data.css` | `data-` |
| Abdelrahman Abdallah | Design System + Safe Internet | `css/global.css`, `#safe-internet`, `css/safe-internet.css` | `safe-` |
| Ziyad Sherif | Contact + Footer + Integration | `#contact`, footer content, `css/contact.css` | `contact-` |
| OPEN | About / Gallery / Before & After | placeholders only | — |

`css/global.css` is owned by Abdelrahman Abdallah. Only the owner changes tokens or
shared components. Everyone else consumes them.

## Where things are

```
index.html                  the only page
css/global.css              design tokens + shared components
css/<section>.css           one stylesheet per section
safe-internet-section.html  reference fragment for #safe-internet
section-template.html       copy this when building a new section
design-reference.html       visual documentation (not part of the site)
DESIGN_GUIDE.md             token and component reference
README.md                   team workflow and submission guide
documentation/              image sources + Photoshop techniques
images/edited/memberN/      final web images
photoshop/                  originals and layered .psd files
```

## Workflow for a section change

1. Read `README.md`, `DESIGN_GUIDE.md`, and `section-template.html`.
2. Work only inside your section in `index.html` and your `css/<section>.css`.
3. Use existing classes first: `section`, `container`, `section-title`, `eyebrow`,
   `card`, `card-grid`, `icon-badge`, `img-frame`, `caption`, `btn`, `check-list`,
   `cross-list`, `badge`, `code`.
4. Add new classes only with your prefix.
5. Test at 1280px, 1024px, 768px, and 480px.
6. Check keyboard focus and reduced motion.
7. Run the audit commands from `README.md`.
8. Commit only your files.

## Audit commands (VS Code search or PowerShell)

```powershell
# Forbidden in the whole project
Select-String -Path .\*.html,.\css\*.css -Pattern '!important|<style|style=|<script|onclick'
Select-String -Path .\css\home.css,.\css\password.css,.\css\phishing.css,.\css\data.css,.\css\safe-internet.css,.\css\gallery.css,.\css\before-after.css,.\css\contact.css -Pattern '#[0-9A-Fa-f]{3,8}|rgba?\(|hsla?\(|font-family'
```

Any match is a bug unless it is inside `:root` in `css/global.css`.

## Definition of done

- Section matches the approved content and the design system.
- No forbidden pattern above.
- Responsive at 1024 / 768 / 480.
- Visible focus states and readable contrast.
- Images have `alt`, `width`, `height`, `loading`, `decoding`.
- Sources and Photoshop notes are documented.
- The page still works with CSS-only navigation and no JavaScript.
- **PSD Check (MANDATORY FOR ANY AI OR TEAMMATE):** Every member must have their own layered `.psd` file in `photoshop/memberN/` (for example `photoshop/member5/image5-Aboelwafa.psd`), their original photo in `images/original/memberN/`, and their edited image in `images/edited/memberN/`. Whenever a member works on or submits a section, **always remind them of this folder structure and explicitly ask them for their `.psd` file** if it is not already in `photoshop/memberN/`.

## Open decisions

- Owner of `#about` is not assigned.
- Owner of `#gallery` is not assigned.
- Owner of `#before-after` is not assigned.
- Final decision on whether Google Fonts is allowed.
- Final decision on the contact form backend (the static form does not send email).
- Mobile menu stays open after a link click because there is no JavaScript. Accepted
  limitation; document it, do not "fix" it with JS.

When in doubt, ask the team instead of inventing content or an owner.
