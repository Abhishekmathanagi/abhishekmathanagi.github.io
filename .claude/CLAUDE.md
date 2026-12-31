# Portfolio site — website info (for Claude / future reference)

Single-page portfolio for Abhishek Mathangi (AI/ML Engineer). One self-contained
`index.html`, no build step, no framework, no backend. Deployed via GitHub Pages
from `Abhishekmathanagi/abhishekmathanagi.github.io` — any push to `main` auto-rebuilds
the live site at https://abhishekmathanagi.github.io/ within ~30-60 seconds.

Full spec doc (architecture diagram, data model, deployment detail): see the
Claude Docs artifact this project keeps a link to, or regenerate from this file.

## File structure (flat, repo root — all paths are relative in index.html)

- `index.html` — the entire site
- `hero.jpg` — hero background photo
- `profile.jpg` — About section photo
- `logo.svg` — nav bar / preloader logo ("AM" text wordmark)
- `resume.pdf` — downloadable resume

## Architecture — index.html, top to bottom

1. **Head**: title, meta tags (including Open Graph/Twitter link previews), Google Fonts link, one big `<style>` block.
   The top of that block is `:root { }` — the entire theming system.
2. **Preloader + safety-net script**: inline `<script>` guaranteeing the
   loading screen never gets stuck even if CDN libraries fail (handles
   slow networks, ad-blockers, restrictive live-preview environments).
   Forces a reveal at 2.5s (if GSAP never loaded) and 5s (absolute fallback).
3. **Nav + Hero**: fixed nav bar, full-screen hero with background photo,
   `<canvas>` for the Three.js particle field, three stacked copies of the
   headline text (`.copy.base` / `.copy.left` / `.copy.right`) used for the
   scroll-split effect (GSAP ScrollTrigger, pinned section).
4. **`#projects-data`**: a `<script type="application/json">` block — the
   single source of truth for the Projects section (see Data model below).
5. **Content sections** (all inside one `.reveal-anchor` div):
   Journey → About → Skills → Projects → Education → Contact → footer.
6. **CDN scripts**: Three.js r128, GSAP 3.12.5, GSAP ScrollTrigger 3.12.5
   (all from cdnjs.cloudflare.com).
7. **Main script**: one IIFE driving the preloader timeline, scroll
   animations, the particle field, and rendering Skills + Projects from
   JS data arrays. Wrapped in `if (typeof gsap === 'undefined') { forceReveal } else { try {...} catch { forceReveal } }`
   so a script error never leaves the page stuck.

## Theming — THIS IS WHAT TO EDIT WHEN CHANGING THE THEME

Every color/font is a CSS custom property declared once in `:root` at the
top of the `<style>` block. Every use of the accent color reads from these
tokens, including the translucent hover/glow effects (`color-mix()` on
`--accent`) and the Three.js hero colors (read from `--accent` at load).
A few neutral shades are still written directly in the CSS: card hover
backgrounds, the scrollbar thumb, the hero photo overlay, dark text on
light buttons, and the green status dot. `logo.svg` has its own colors.

| Token | Current value | Controls |
|---|---|---|
| `--bg` | `#07070a` | Page background (near-black) |
| `--bg-alt` | `#0d0d13` | Alternating section bg (Skills, Education) |
| `--surface` | `#121219` | Card backgrounds |
| `--border` | `rgba(255,255,255,.09)` | All hairline borders |
| `--fg` | `#f3f1f8` | Primary text color |
| `--fg-dim` | `#9a95ab` | Secondary/muted text |
| `--fg-faint` | `#5e5a6c` | Faintest text (labels, numbers) |
| `--accent` | `#b294f0` | Light-purple accent — links, highlights, glow |
| `--accent-soft` | `#8a7ab8` | Dimmer accent variant |
| `--accent-glow` | `color-mix(in srgb, var(--accent) 35%, transparent)` | Glow/shadow effects |
| `--font-display` | `'Space Grotesk', ui-sans-serif, sans-serif` | Headings (h1–h4) |
| `--font-body` | `'Inter', ui-sans-serif, sans-serif` | Body text |

- **To re-theme the accent color**: change `--accent` and `--accent-soft`.
  `--accent-glow` and every button, link, glow and highlight follow automatically.
- **To re-theme backgrounds/text**: change `--bg`, `--bg-alt`, `--fg`,
  `--fg-dim`, `--fg-faint`.
- **To swap fonts**: update the Google Fonts `<link>` tag near the top of
  the file, then update `--font-display` / `--font-body` to match.
- **Dark/light mode**: currently single-theme (dark only) by design — the
  photo hero is built around a dark overlay. No light-mode toggle exists.
  Adding one would need a second token block under
  `@media (prefers-color-scheme: light)` plus a `[data-theme]` override,
  neither of which exists today.

## Sections & features

| Section | id | What it does |
|---|---|---|
| Hero | `#heroSection` | Full-bleed photo bg, 3D particle field, scroll-split headline |
| Journey | `#journey` | Parallax ghost text + horizontal-scroll rail of 5 milestone cards |
| About | `#about` | Bio, stat row, tilt avatar card, 8 interest tags |
| Skills | `#skills` | 7 skill-category cards, rendered from the `skillGroups` JS array |
| Projects | `#projects` | Cards rendered from `#projects-data` JSON, expandable, tech tags + GitHub link |
| Education | `#education` | Timeline (10th → Intermediate → B.Tech) with scroll-fill animation, honors list |
| Contact | `#contact` | Copy-email button, social links, resume download |

Cross-cutting: GSAP preloader w/ percentage counter, scroll progress bar,
`IntersectionObserver` fade-up reveals, cursor-following glow, tilt-on-hover
on every card.

Performance rules: animate only `transform`/`opacity`, wrap scroll/pointer
handlers in `perFrame()`, and keep the Three.js loop paused while the hero is
off screen. Tilt is off for touch, and motion is reduced for visitors with
`prefers-reduced-motion`.

## Projects data model

Lives in `<script type="application/json" id="projects-data">` near the top
of the body. Currently 13 entries. Shape:

```json
{
  "title": "Project Name",
  "tag": "Short category label",
  "desc": "One-sentence summary shown on the card.",
  "tech": ["Python", "FastAPI", "etc"],
  "bullets": ["Detail point 1", "Detail point 2", "Detail point 3"],
  "link": "https://github.com/Abhishekmathanagi/repo-name"
}
```

- Add a project: insert a new object anywhere in the array.
- Remove: delete its object.
- Reorder: array order = display order (first = shown first).
- No other code needs to change — `loadProjects()` / `renderProjects()`
  read this array at load time and build the cards automatically.

## Libraries (all CDN, no npm/build step)

| Library | Version | Source | Used for |
|---|---|---|---|
| Three.js | r128 | cdnjs | 3D particle field + wireframe icosahedron in hero |
| GSAP | 3.12.5 | cdnjs | Preloader timeline, entrance animations, tweening |
| ScrollTrigger | 3.12.5 | cdnjs | Scroll-driven animations (hero split, pinning, fills) |
| Space Grotesk | — | Google Fonts | Display/heading font |
| Inter | — | Google Fonts | Body font |

## Deployment

Repo: `Abhishekmathanagi/abhishekmathanagi.github.io` (special GH Pages name
→ serves at root domain, not a subpath). Push to `main` → auto rebuild/deploy,
live in ~30-60s. No GitHub Actions workflow needed — Pages' built-in deploy
handles it. To deploy a change: clone, edit, `git add -A && git commit -m "..." && git push`.

## Common changes — quick reference

| I want to... | Edit this |
|---|---|
| Change the accent color | `--accent`, `--accent-soft` in `:root` |
| Change the link preview | `og:*` and `twitter:*` meta tags in `<head>` |
| Change background/text colors | `--bg`, `--bg-alt`, `--fg`, `--fg-dim`, `--fg-faint` |
| Change fonts | Google Fonts `<link>` tag, then `--font-display` / `--font-body` |
| Add/remove/reorder a project | `#projects-data` JSON array |
| Change the hero photo | Replace `hero.jpg` (same filename) |
| Change the About photo | Replace `profile.jpg` (same filename) |
| Update the logo | Replace `logo.svg` (same filename) |
| Update the resume | Replace `resume.pdf` (same filename) |
| Edit bio text | `.about-text` paragraphs inside `#about` |
| Add/edit a skill category | `skillGroups` JS array in the main script |
| Edit education/timeline entries | `.timeline-item` blocks inside `#education` |
| Change social/contact links | `.social-row` links + `emailText` span inside `#contact` |

## Not yet built (known gaps)

- **Contact form / email**: site is 100% static, no backend. A real
  "visitor submits → you get an email" flow needs a third-party form
  service (Formspree, Web3Forms, EmailJS, Getform/Basin) since GitHub
  Pages can't run server code. `mailto:` form actions are unreliable
  (depend on a configured desktop mail client).
- **Custom domain**: GitHub Pages supports one free — add a `CNAME` file,
  point DNS at GitHub's servers.
- **Analytics**: no visitor tracking yet — would need a client-side script
  (Plausible, Simple Analytics, or Google Analytics) in `<head>`.
