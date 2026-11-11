# Portfolio Audit — `venkopi4a/procreate`

Audit date: 2026-11-11 · Branch audited: `claude/krisi-portfolio-audit-sua9ul` (identical to `main`, commit `2074ce4`)
Scope: read-only. The only file I added is this one.

---

## 0. Inventory

| Item | Finding |
|---|---|
| File tree | One file: `web` (22,474 bytes, 325 lines). No extension. Nothing else. |
| Git log | 1 commit: `2074ce4 Create web`. |
| README / config / `.gitignore` / license | None. |
| Built with | A single HTML page: Tailwind **Play CDN** (runtime JIT in the browser), Feather Icons from unpkg, Google Fonts (Manrope + Lora), inline `<style>` and inline `<script>`. No build step. |
| Deployment | None configured (no Pages/Netlify/Vercel config, no CNAME). Unknown — see Questions. |
| Local images | **Zero.** No `images/` folder. |

**External dependencies (all loaded at runtime):**

| Line | Resource | Pinned? | SRI? |
|---|---|---|---|
| `web:12` | `https://cdn.tailwindcss.com` (Tailwind Play CDN, dev-only tool) | No | No |
| `web:13` | `https://unpkg.com/feather-icons` (resolves to *latest*) | No | No |
| `web:17` | Google Fonts: Manrope 300/400/700, Lora 400 + 400 italic | n/a | n/a |
| `web:46` | Unsplash hero background (`w=2574`) | — | — |
| `web:95` | Unsplash "portrait of Elara" (`w=2574`, displayed at 256–320 px) | — | — |
| `web:122,128,134,140,146,152` | 6 Unsplash "portfolio" images (`w=2574`/`2576`/`2672`) | — | — |
| `web:169` | YouTube embed `g2s_0S113aE` (unknown video) | — | — |

**Images:** 8 images, all hotlinked stock photos from Unsplash, all requested at ~2574 px wide, JPEG/auto-format via Unsplash CDN, no `width`/`height`, no `srcset`, no `loading="lazy"`, 6 of 8 without `alt`. Actual file weights and dimensions could not be measured — `images.unsplash.com` is blocked in this sandbox (see §7).

**The single most important inventory fact:** nothing in this repo is Krisi's. The page is a Gemini template for a fictional Procreate illustrator called **"Elara Vance"** (`web:6`, `web:60`, `web:78`, `web:100`, `web:218`), using stock photos as "her" artwork. The positioning ("Procreate artist", "iPad Pro, Apple Pencil") is an illustrator's, not a graphic designer's.

---

## 1. Executive summary

**Verdict: this is not yet a portfolio — it's a generic AI template with zero real content, and several of its features are broken in ways a visitor will notice in the first 30 seconds.** The code is small enough that a clean rebuild in plain HTML/CSS/JS is cheaper than patching it. Don't polish this file; use it as a reference for layout ideas and rebuild.

The 5 highest-impact problems:

1. **No real content.** Name, bio, project titles, descriptions, "process" text, toolkit, footer and all 8 images are placeholder/stock (Unsplash) — for a designer, presenting stock photos as "my works" is a credibility killer and a misrepresentation risk. There is also no case-study structure at all: six thumbnails with one-sentence captions. (F01, F02, F20)
2. **No working contact path.** The form posts to `#` with no field names (verified: submitting sends an empty `POST /` and reloads), and all four social/email links are `href="#"`. A client who wants to hire her literally cannot reach her. (F03, F04)
3. **The dark-mode toggle breaks the page.** Tailwind Play CDN defaults to `darkMode: 'media'`, but the toggle adds a `.dark` class. Result (verified, screenshot `toggle-dark-on-light-os.png`): clicking the toggle on a light-mode OS gives light-grey headings on a light-grey section — the "My Works" heading becomes invisible — and the sun/moon icon never switches. (F05)
4. **Phone experience is weak.** No navigation at all below 768 px (`hidden md:flex`, no menu); project titles only appear on hover so they are never visible on touch; in light mode the header text is dark grey on the dark hero overlay (screenshot `light-390-fold.png`). (F06, F07, F08)
5. **Not production-grade plumbing.** The file is named `web` with no extension, so a static host serves it as a download, not a page (verified with a local server). It depends on Tailwind's Play CDN (explicitly not for production), an unpinned unpkg script, ~2574 px images for 300–480 px tiles, a process video that renders as a 300×150 box because the `aspect-*` plugin isn't loaded, and a missing icon (`sparkles` doesn't exist in Feather). Lighthouse accessibility: **61/100**. (F09–F15)

---

## 2. Findings

Severity is judged by impact on a client/recruiter, especially on a phone. "Verified" = I observed it by running the page; "Code" = read from source, not observed at runtime.

| ID | Severity | Area | Location | Problem | Why it matters | Concrete fix | Effort |
|---|---|---|---|---|---|---|---|
| F01 | Critical | Content | `web:6-8, 60, 78-79, 98-107, 117-118, 121-156, 164-186, 194-195, 218-219` | All copy is a Gemini placeholder for a fictional "Elara Vance, Procreate artist". Nothing is Krisi's. | Visitors see a stranger's name and a different discipline. Can't go live. | Replace with Krisi's name, positioning line, bio, real projects. Content checklist is in §6. **I won't write her copy; she supplies it.** | M (her time) |
| F02 | Critical | Content / Legal | `web:46, 95, 122, 128, 134, 140, 146, 152` | All 8 images are Unsplash stock photos, presented as "My Works" and as her portrait. | Passing off others' work as hers is a credibility and ethics problem; hotlinking also breaks if Unsplash changes the URL. | Replace with her own exported work, self-hosted in `/images/`. Hero should be her best piece, not a stock photo. | M |
| F03 | Critical | UX / Contact | `web:196-205` | `<form action="#" method="POST">`; inputs have no `name` attributes. Verified: submit sends `POST /` with no data, URL becomes `/#`. | The main CTA on the page silently does nothing; enquiries are lost. | Either (a) replace with a `mailto:` link + visible email, or (b) use a form service (Formspree / Netlify Forms / Web3Forms) with `name="name"`, `name="email"`, `name="message"`, a honeypot field, and a success/error message. | S |
| F04 | Critical | UX / Contact | `web:209-210` | Instagram, "pen-tool", "briefcase" and email icons all link to `href="#"`. | Dead links; clicking jumps to the top of the page. The email icon is the most likely thing a recruiter clicks. | Real URLs (Behance/Dribbble/LinkedIn/Instagram — whichever she uses), `mailto:` for email, `aria-label` on each, `rel="noopener"` + `target="_blank"` for externals. Remove platforms she doesn't use. | S |
| F05 | High | JS / CSS bug | `web:12` (no `tailwind.config`), `web:25-28`, `web:68-69`, `web:247-261` | Toggle adds `html.dark`, but Tailwind Play CDN uses `darkMode: 'media'` by default, so all `dark:` utilities follow the OS, not the toggle. Only the custom `.dark body` rule follows the toggle. **Verified:** after clicking toggle on a light OS, body bg = `#1c1917`, portfolio bg still `#e7e5e4`, `h2` color `#e7e5e4` (invisible); sun icon still shown. Screenshot `toggle-dark-on-light-os.png`. | Broken, unreadable page after one click. | Either drop the toggle and use `prefers-color-scheme` only (simplest — recommended for a portfolio where the work should be shown on one controlled background), or define dark tokens on `:root.dark` in your own CSS. Also move the theme-detection snippet into `<head>` (the comment on `web:246` already says so) to avoid flash. | S |
| F06 | High | Responsive / Nav | `web:61` | `<nav class="hidden md:flex">` with no mobile alternative. Verified at 360/390: nav `display:none`; only logo + theme icon visible. | Most portfolio traffic from Instagram/LinkedIn is on phones; they get no navigation. | Single-page site with 3–4 sections: show a compact inline nav (Work · About · Contact) at all widths, or a `<details>`/button-toggled menu with `aria-expanded`. Inline links are simpler and fit at 360 px. | S |
| F07 | High | UX / Touch | `web:123-124` (same pattern ×6 to `web:153-154`) | Project titles are `opacity-0` and only shown on `:hover`. | On touch devices titles never appear; the grid is anonymous images. | Show title (and client/category) below each thumbnail permanently; keep hover only as an enhancement. | S |
| F08 | High | Visual / Contrast | `web:22-23, 58-60`, `web:76` | Header is transparent at page top with inherited text `#292524` over a 50% black overlay on the hero. Verified in `light-390-fold.png` / `light-1440-full.png`: logo and nav are barely visible. (Dark-OS mode is fine: text is `#e7e5e4`.) | First thing a visitor sees is an unreadable header. | Give the header a solid background from the start, or white text while over the hero. Simplest: solid `--bg` header always. | S |
| F09 | High | Deploy | file `web` (whole repo) | The page has no `.html` extension and isn't named `index.html`. Verified with a static server: `/web` triggers a **download** (`application/octet-stream`) instead of rendering. | Will not work on GitHub Pages / Netlify / any static host as-is. | Rename to `index.html` (in the implementation phase). | S |
| F10 | High | Performance / Security | `web:12` | Tailwind Play CDN generates CSS in the browser at runtime. Tailwind's docs say it is for development only, and it logs a production warning in the console. It's render-blocking JS (~400 KB uncompressed, per Tailwind's published bundle — not measured here, host blocked). | Slower first paint on phones, flash of unstyled content, third-party JS with full page access and no version pin. | Replace with a hand-written `assets/css/style.css` using CSS custom properties (the page needs ~150–250 lines of CSS). No build step required. | M |
| F11 | High | Performance | `web:46, 95, 122-152` | Every image requested at `w=2574`. Tiles render at max 309–480 CSS px (verified: 312×208 at 360, 480×320 at 1920); the portrait renders at 256–320 px. No `srcset`, `sizes`, `loading="lazy"`, `width`/`height`. | Estimated several MB of images on first load on mobile data (estimate — real weights not measurable here). Missing dimensions → layout shift. | Self-host at 3 widths (e.g. 640/1280/2000) in AVIF + WebP + JPEG fallback via `<picture>` with `sizes`, `width`/`height` attributes, `loading="lazy"` on everything below the fold, `fetchpriority="high"` on the hero. See §4. | M |
| F12 | High | Accessibility | `web:122, 128, 134, 140, 146, 152`; `web:228` | Portfolio `<img>`s have no `alt` (axe: `image-alt` critical ×6; html-validate `wcag/h37` ×6). Lightbox image always gets `alt=""` (verified). | Screen-reader users get nothing; also lost SEO for her work. | Each project image gets descriptive alt, e.g. `alt="Packaging for [client]: three tea boxes in a pastel palette"`; lightbox copies the thumbnail's alt. | S |
| F13 | High | Accessibility / Keyboard | `web:121-156`, `web:294-321` | Portfolio items are clickable `<div>`s (verified `tabIndex = -1` for all 6 — unreachable by keyboard). Lightbox: no `role="dialog"`, focus not moved into it (verified: focus stays on `BODY`), no focus trap, **Escape doesn't close it** (verified), close button has no accessible name (`web:224`). | Keyboard and screen-reader users can't open the work; anyone can't dismiss with Esc. | Make each tile an `<a href="work/slug/">` (case study) or `<button>`. If keeping a lightbox, use native `<dialog>` + `showModal()` — gives focus handling, Esc and backdrop for free. `aria-label="Close"` on the close button. | M |
| F14 | Medium | Layout bug | `web:168-169` | `aspect-w-16 aspect-h-9` require the `@tailwindcss/aspect-ratio` plugin, which isn't loaded (verified: classes not generated; iframe renders at **300×150**, left-aligned — see `light-1440-full.png`). | The "process" video looks broken. | Replace wrapper with `aspect-ratio: 16/9; width:100%` on the iframe. Also add `title`, drop deprecated `frameborder`, add `loading="lazy"`, use `youtube-nocookie.com`. **Better:** decide whether a third-party video belongs here at all (see Q7). | S |
| F15 | Medium | JS / Visual | `web:184` | `data-feather="sparkles"` — no such icon in Feather (verified console: `feather: 'sparkles' is not a valid icon`). Step 3 renders with no icon and its heading sits ~24 px higher than steps 1–2 (`light-1440-full.png`). | Visible misalignment; obvious template tell. | Use an existing icon (`star`, `zap`) or drop the icons entirely (see F21). | S |
| F16 | Medium | Accessibility / Contrast | `web:81`, `web:203` | White text on `amber-500` (#f59e0b): **2.14:1** (axe, needs 4.5:1). Also `text-stone-500` on `#F5F5F4`: 4.39:1 at `web:107`, `web:217-219`. | Primary CTA text fails WCAG AA. | Dark text on amber (`#1c1917` on `#f59e0b` ≈ 9:1), or a darker accent (amber-700 `#b45309` with white ≈ 5:1). Footer/toolkit text: stone-600 `#57534e`. Final palette is her call (Q4). | S |
| F17 | Medium | Accessibility | `web:67`, `web:209-210`, `web:169` | Theme toggle has no accessible name/type (axe `button-name` critical); 4 icon links have no names (axe `link-name`); iframe has no `title` (axe `frame-title`). | Unlabelled controls. | `aria-label` on toggle and icon links (+ `aria-hidden="true"` on the SVGs), `type="button"`, `title` on iframe. | S |
| F18 | Medium | Accessibility / Motion | `web:36-44`, `web:274-284`, `web:2` | Fade-in ignores `prefers-reduced-motion` (verified: transition still active with reduce). With JS off/failing, **all four sections stay at `opacity:0`** (verified) — the page is blank below the hero. `scroll-smooth` (`web:2`) also ignores reduced motion. | If a CDN script fails (e.g. feather on a bad connection throws at `web:240` before the observer is created), the content is invisible. | Add `.js` class on `<html>` from JS and scope the hidden state to `.js .fade-in`; wrap animation and smooth scroll in `@media (prefers-reduced-motion: no-preference)`. | S |
| F19 | Medium | Forms / A11y | `web:198-201` | Inputs rely on placeholders only; no `<label>`, no `name`, no `autocomplete`. | Placeholder disappears on typing; poor autofill on phones. | Visible `<label>`s, `name`, `autocomplete="name"`/`"email"`. | S |
| F20 | Medium | UX / Project presentation | `web:114-159`, `web:222-235` | Work = 6 thumbnails + 1-sentence lightbox caption. No client, year, role, brief, outcome, multiple images per project. | Clients and recruiters hire designers on thinking (brief → process → result), not single images. | Per project: cover + 3–8 images + short structure (Client · Year · Role · Brief · Solution · Result). Either a page per project (`work/<slug>/index.html`) or an expanded modal. Recommend pages (shareable URLs, SEO). | M–L |
| F21 | Medium | Visual / Template feel | `web:75-89`, `web:161-190`, `web:219` | Full-screen stock hero + 50% black overlay + giant all-caps name + amber pill buttons + "1. 2. 3." icon process + "Crafted with 🧡" footer is the default AI-template look; the hero pushes the actual work a full screen down (first project thumbnail starts at y≈2200 px on a 390×800 phone — measured). | The work must be the hero; right now the template is. | Suggestion (her call): shorter intro (name + one-line positioning + 1 CTA, ~50–60vh or less), work grid directly below, remove generic process section unless she has real process material. | M |
| F22 | Medium | Responsive / iOS | `web:49`, `web:75` | `background-attachment: fixed` is ignored on iOS Safari and costs repaint on every scroll elsewhere; `h-screen` = `100vh` overflows behind the iOS toolbar. | Jank and hero cut-off on iPhone. (Code — not tested in WebKit, see §7.) | Drop `fixed`; use `min-height: 100svh` (fallback `100vh`) or a shorter hero (F21). | S |
| F23 | Medium | Layout | `web:120-122` | Tiles have no fixed aspect ratio; tile height = image's natural ratio (`w-full h-full object-cover` with no height on the parent). | Real work has mixed ratios (posters, square social, wide banners) → ragged grid. (Code — placeholders were uniform 3:2.) | `aspect-ratio: 4/3` (or 1/1) + `object-fit: cover` on tiles, with a per-project `focal` (object-position) value if needed. | S |
| F24 | Medium | Lightbox | `web:223, 227-228` | Image column `w-2/3` with `h-full` inside a `max-h-[90vh]` + `overflow-hidden` box: tall portrait images will be cropped on short laptop screens. (Code-inferred; not reproduced — placeholders were landscape.) On 390 px, verified the panel is 413 px tall and fits. | Portrait posters are typical for graphic designers. | `max-height: 80vh; width:auto; object-fit:contain` on the image itself. | S |
| F25 | Medium | SEO / Sharing | `web:6-10` | No Open Graph/Twitter tags, no canonical, emoji favicon only, no `theme-color`, no structured data; `keywords` meta is ignored by search engines. No `robots.txt`/`sitemap.xml`. Lighthouse SEO 91 (only failure: image alt). | Links shared on LinkedIn/Instagram/WhatsApp show no preview image — a big miss for a visual portfolio. | Add `og:title/description/image(1200×630)/url/type`, `twitter:card=summary_large_image`, `<link rel="canonical">`, real favicon set (SVG + 180 px apple-touch-icon), JSON-LD `Person` (name, jobTitle, url, sameAs). Add `robots.txt` + `sitemap.xml` once the domain is known. | S |
| F26 | Medium | Privacy / GDPR | `web:15-17`, `web:169` | Google Fonts loaded from Google's servers and a standard YouTube embed (sets tracking cookies on load). | If she's in the EU (Q8): German courts have fined Google-Fonts hotlinking (LG München, 2022); YouTube embeds need consent or `youtube-nocookie` + click-to-load. `localStorage` for theme is fine (functional). | Self-host the two font families (woff2, `font-display: swap`); YouTube → `youtube-nocookie.com` behind a click-to-play poster, or remove. Then no cookie banner is needed. | S |
| F27 | Medium | Code structure | `web:19-54`, `web:238-323`, `web:121-156` | Inline CSS + JS, six copy-pasted ~6-line tile blocks with 400+ chars of repeated utility classes each, colors hardcoded in two places (`web:22-27` hex + Tailwind `stone-*/amber-*` everywhere). No design tokens. | Adding a project = copy-pasting a block and editing 4 places; restyling = find/replace across 60+ class strings. | `assets/css/style.css` with tokens (`--color-*`, `--space-*`, `--step-*` type scale), `assets/js/main.js`, projects rendered from one data array (§4). | M |
| F28 | Low | Typography | `web:17`, `web:78` | Manrope 300 is loaded but never used; `font-extrabold` (800) is used on the h1 but 800 isn't loaded (browser falls back to 700). Lora only used for 3 italic lines. | Wasted font request; heading weight isn't what the class says. | Load only the weights used (e.g. Manrope 400/700 or a variable font file). Pairing choice is hers. | S |
| F29 | Low | Typography | `web:97-104` | About text column is ~800 px wide at 1440 → ~95–100 characters per line at 18 px. | Above the ~60–75 ch comfortable range. | `max-width: 65ch` on body copy. | S |
| F30 | Low | Touch targets | `web:209-210`, `web:67`, `web:224` | Social icons 28×28 px, theme toggle 40×40 px (verified at all widths); lightbox close = bare 32 px icon. | Below the 44×44 recommended target. | Pad links to ≥44×44 (`padding: 8px` around a 28 px icon). | S |
| F31 | Low | JS robustness | `web:265-271` | Header style only updates on `scroll`; reloading mid-page leaves it transparent until the user scrolls. Non-passive listener running every scroll event. | Minor visual glitch. | Run the check once on load; or use an `IntersectionObserver` on the hero; or make the header solid always (F08) and delete this code. | S |
| F32 | Low | JS / iOS | `web:306, 313` | `body.style.overflow='hidden'` doesn't prevent background scroll on iOS Safari; resetting to `'auto'` instead of `''` overrides any stylesheet value. | Background scrolls behind the lightbox on iPhone. (Code.) | Native `<dialog>` (F13) or toggle a class on `<html>` with `overflow:hidden`; reset with `''`. | S |
| F33 | Low | HTML validity | `web:67, 224` (no `type`), `web:180` (raw `&`), `web:169` (`frameborder`), `web:228` (`src=""`), `web:231` (empty `<h3>`) | html-validate: 19 errors total (most duplicate the a11y items above). | Hygiene. | `type="button"`, `&amp;`, drop `frameborder`, don't render `src=""`, fill heading on open. | S |
| F34 | Low | Content | `web:218` | `© 2025` hardcoded; today is 2026. | Looks abandoned. | Update the year (static, or set via JS). | S |
| F35 | Low | Repo hygiene | repo root | No README, no `.gitignore`, one-word commit message, no license notice for her work. | Hard to hand over/maintain; no statement that the artwork is all-rights-reserved. | Add README (how to add a project, how to process images, how to deploy), `.gitignore` (`.DS_Store`, `node_modules/`, `/originals/` if large), a short `© Krisi — all rights reserved` notice for images. | S |

**Areas that are fine:** `lang="en"` and viewport meta are present (`web:2, 5`); heading order is h1→h2→h3 with no skips; `header`/`main`/`footer` landmarks exist; no horizontal overflow at any tested width (verified `scrollWidth == viewport` at 360–1920); hero buttons fit on one row at 360 px; no exposed personal data (there's none to expose yet); no cookies set by the site's own code.

---

## 3. Quick wins (≤30 min each, biggest visible impact)

These are worth doing **only if** the current file is kept briefly as a staging page; otherwise fold them into Phase 1–2.

1. Rename `web` → `index.html` (F09). 2 min.
2. Make the contact path real: visible email as a `mailto:` link + correct social URLs with `aria-label`s (F03, F04, F17). 15 min once she gives the details.
3. Fix dark mode: remove the toggle and rely on `prefers-color-scheme`, or add `tailwind.config = { darkMode: 'class' }` before the CDN script (F05). 10 min.
4. Solid header background from the top (F08). 5 min.
5. Always-visible project titles under tiles (F07). 10 min.
6. Fix video sizing with `aspect-ratio:16/9` + `title`, and the missing `sparkles` icon (F14, F15). 10 min.
7. CTA contrast: dark text on amber (F16). 5 min.
8. Escape closes lightbox + `aria-label` on close (F13 partial). 10 min.
9. `prefers-reduced-motion` + no-JS fallback for `.fade-in` (F18). 10 min.
10. Add `alt` text and `loading="lazy"` + `width`/`height` to every image (F11 partial, F12). 20 min.

---

## 4. Proposed target structure (no build step for pages)

**Why no framework:** it's one page plus a handful of project pages, no state, no data fetching beyond a static list. Plain HTML/CSS/JS handles that; a framework adds a toolchain she'd have to maintain. The *one* place a small script earns its keep is image resizing (generating 9 files per image by hand is error-prone). **Revisit** a static site generator (Eleventy — still outputs plain HTML) only if she ends up with >8–10 full case-study pages and keeping their shared header/footer in sync by hand becomes painful.

```
/
├── index.html                  # home: intro, work grid, about, contact
├── work/
│   ├── _template.html          # copy this to start a new case study
│   └── <project-slug>/index.html
├── assets/
│   ├── css/style.css           # tokens at :root, then base, layout, components
│   ├── js/main.js              # renders grid from projects.js, dialog, nav
│   ├── js/projects.js          # THE single list of projects (see below)
│   └── fonts/                  # self-hosted woff2
├── images/
│   └── <project-slug>/
│       ├── <project-slug>-01-640.avif / .webp / .jpg
│       ├── <project-slug>-01-1280.avif / ...
│       └── <project-slug>-01-2000.avif / ...
├── originals/                  # full-res exports (gitignored if large; keep elsewhere)
├── scripts/optimize-images.mjs # sharp: originals → images/ (3 widths × 3 formats)
├── og-image.jpg  favicon.svg  apple-touch-icon.png
├── robots.txt  sitemap.xml
├── README.md  .gitignore  package.json (only for the image script)
```

**Adding a project (target workflow, ~5 minutes + export time):**
1. Export images from her design tool into `originals/<slug>/` named `<slug>-01.jpg`, `<slug>-02.jpg`… (lowercase, kebab-case, no spaces — Linux hosts are case-sensitive, so `Cover.JPG` ≠ `cover.jpg`).
2. Run `npm run images` → writes resized AVIF/WebP/JPEG to `images/<slug>/`.
3. Add one object to `assets/js/projects.js`:
   ```js
   { slug: "acme-rebrand", title: "Acme Rebrand", client: "Acme", year: 2026,
     category: "Branding", cover: "acme-rebrand-01", alt: "Acme logo on business cards",
     ratio: "4/3", featured: true }
   ```
   (`projects.js` sets `window.PROJECTS = [...]` instead of a `.json` fetch, so it also works when opening `index.html` directly from disk.)
4. Optional case study: copy `work/_template.html` to `work/acme-rebrand/index.html`, fill text, list images.
5. Commit, push → host redeploys.

Trade-off to note: a JS-rendered grid is invisible without JS. Mitigation: `<noscript>` link list, and each case-study page is plain static HTML (that's what search engines and link previews index).

**Image processing:** `scripts/optimize-images.mjs` using `sharp` (only dev dependency): for each original, output widths 640/1280/2000, AVIF (q≈50), WebP (q≈75), JPEG (q≈78, progressive), strip metadata, keep sRGB. Markup uses `<picture>` + `srcset` + `sizes="(min-width:1024px) 33vw, (min-width:640px) 50vw, 100vw"` + `width`/`height`. Zero-tooling alternative for her if she won't run Node: Squoosh web app with a written preset in the README.

---

## 5. Phased roadmap (each phase = one reviewable commit or small PR)

| Phase | Content | Fixes | Effort | Blocked on |
|---|---|---|---|---|
| **1. Make it servable & fix outright bugs** | Rename to `index.html`; fix dark-mode (F05); header contrast (F08); mobile nav (F06); always-visible titles (F07); video sizing + icon (F14, F15); Esc/aria on lightbox; reduced-motion + no-JS fallback (F18); validity fixes (F33). Keep current look. | F05–F09, F14, F15, F18, F33 | S | Nothing |
| **2. Extract structure, drop Play CDN** | Move CSS to `assets/css/style.css` with design tokens; JS to `assets/js/main.js`; replace Tailwind CDN + unpkg feather with own CSS + inline SVG icons; self-host fonts; `projects.js` data-driven grid; native `<dialog>`. Visual result should be pixel-close to Phase 1. | F10, F13, F26 (fonts), F27, F28, F31, F32 | M | Nothing |
| **3. Accessibility & contact** | Alt text, labels, contrast, touch targets, aria-labels; working form (service of her choice) or mailto; real social links. | F03, F04, F12, F16, F17, F19, F30 | S | Q2, Q3 (contact details, form choice) |
| **4. Real content & images** | Replace all placeholder copy and stock images with hers; image pipeline script; folder/naming convention; fixed tile aspect ratios. | F01, F02, F11, F23, F24, F34 | M | Her assets + copy |
| **5. Case studies & layout direction** | Project pages from a template; shorter hero so work is above the fold; decide on process section. *Visual direction changes are proposals for her approval.* | F20, F21, F22, F29 | M–L | Q1, Q4, Q5 |
| **6. SEO, sharing, deploy, repo** | OG/Twitter, favicon set, JSON-LD Person, canonical, robots/sitemap; README, `.gitignore`; hosting + custom domain; branch workflow (`main` = live, feature branches + PRs, conventional commit messages). | F25, F26 (YouTube), F35 | S | Q6, Q9 |

After each phase: re-run the Step-2 verification (screenshots at all 6 widths, console/network, axe, html-validate, Lighthouse).

---

## 6. Questions for me

1. **Goal of the site:** freelance clients, full-time jobs, or both? (Decides CTA wording, whether to add a CV/PDF download, and what case studies emphasise.)
2. **Her specialty:** branding / social / print / UI / mixed? The template says "Procreate digital illustrator" — is that accurate at all, or purely Gemini's invention? The repo is named `procreate`; should it be renamed?
3. **Contact:** which public email, which platforms (Behance, Dribbble, LinkedIn, Instagram)? Does she want her email visible, or form-only? Phone — show or not?
4. **Brand:** does she have her own logo, colors and fonts? If yes, they replace the amber/stone palette and Manrope/Lora entirely.
5. **Content:** how many projects at launch, and does she have the story for each (client, brief, role, result)? Any client work under NDA that can't be shown?
6. **Live URL / domain / hosting:** is there one? GitHub Pages, Netlify, Cloudflare Pages? (Affects form handling and canonical URLs.)
7. **The YouTube video (`g2s_0S113aE`):** is it hers? If not, remove the process section's video.
8. **Location:** is she in the EU (e.g. Bulgaria)? Determines GDPR handling of fonts, embeds and the form.
9. **Who maintains it day-to-day:** Krisi herself (needs the simplest possible "add a project" path, maybe no Node at all) or you?
10. **Is "Elara Vance" just a placeholder for Krisi**, or is any of the existing copy meant to be kept? I've assumed all of it is placeholder but changed nothing.
11. **Language:** English only, or also Bulgarian?
12. **Dark mode:** does she want a toggle at all? For showing design work, a single controlled background is usually better.

---

## 7. Not verified — and why

**How testing was done.** The sandbox network blocks `cdn.tailwindcss.com`, `unpkg.com`, `cdn.jsdelivr.net`, `images.unsplash.com`, `youtube.com` and `validator.w3.org` (proxy returns 403). Google Fonts and the npm registry were reachable. So I served the original file unchanged on a local server and, in headless Chromium (Playwright), intercepted the blocked requests and answered them with local equivalents:
- Tailwind → CSS compiled from this exact file with **Tailwind CLI 3.4.17, default config** (the Play CDN also uses v3 defaults, incl. `darkMode: 'media'`), injected the same way the CDN does;
- Feather → `feather-icons@4.29.2` from npm (current release);
- Unsplash → a 2574×1716 grey placeholder JPEG;
- YouTube → a blank placeholder page;
- Google Fonts → real files.

Run: screenshots at 360/390/768/1024/1440/1920 (light) and 390/1440 (dark OS), fold + full page; console + failed-request capture; theme toggle; keyboard tab order; lightbox open/Esc on desktop and 390 px touch; reduced-motion; JS disabled; form submit; serving the raw `web` file. axe-core 4.x (light + dark), html-validate (recommended preset), Lighthouse (mobile) against a copy with CDN URLs pointed at the local files.

Screenshots referenced above (`light-390-fold.png`, `light-1440-full.png`, `toggle-dark-on-light-os.png`, etc.) are in the session scratchpad, **not committed**, because this audit was limited to adding `AUDIT.md`. I can commit them under `audit/screenshots/` if you want them in the repo.

**Not verified:**
- **Real image weights, dimensions and whether the 8 Unsplash URLs still resolve** — host blocked. Gemini frequently invents Unsplash IDs; some of these may be 404s on the live page. Page-weight numbers in F10/F11 are estimates.
- **Lighthouse Performance (99)** is **not representative** — it ran with tiny local placeholders and pre-compiled CSS instead of the runtime Tailwind JS and multi-MB images. Accessibility (61), Best Practices (100) and SEO (91) scores are representative of the markup.
- **The real Play CDN script** (its console warning, exact size and any behavior differences from compiled v3 CSS) — host blocked. If `cdn.tailwindcss.com` has since started serving a different major version, F05/F14 behavior could differ.
- **The YouTube video's content/availability** — host blocked.
- **Safari/iOS and Firefox** — only Chromium is installed in this sandbox; WebKit/Firefox not available. F22 and F32 (iOS `100vh`, `background-attachment: fixed`, body scroll-lock) are from known WebKit behavior, not observed. Cross-browser feature notes from code: `backdrop-filter` (`backdrop-blur-sm`, added at `web:267`) needs `-webkit-` prefix in Safari < 18 (Play CDN/autoprefixer normally adds it); `aspect-ratio`, `IntersectionObserver`, `:focus-visible`, `<dialog>`, `svh` units are all supported in current Chrome/Safari/Firefox (Safari ≥ 15.4 for `<dialog>`/`svh`). Nothing used has a meaningful gap in current versions.
- **W3C Nu HTML validator** — `validator.w3.org` blocked, and no Java runtime for the `vnu.jar` alternative; html-validate was used instead.
- **Portrait-image lightbox cropping (F24) and mixed-ratio grid (F23)** — inferred from CSS; placeholders were all 3:2.
- **Live site** — no URL was given.
