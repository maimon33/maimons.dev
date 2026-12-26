# AI State

## Purpose & stack
- Personal portfolio site for Assi Maimon (DevOps engineer): home page + one detail page per project.
- Static multi-page HTML styled with Tailwind CSS v3 (CLI build), deployed to S3 (`www.maimons.dev`) via GitHub Actions.

## Key files
- `index.html` — business home page (promoted from /demo on 2026-12-21). Sections: hero (`#top`), problems (`#help`), engagements (`#engagements`), experience timeline + testimonial (`#experience`), 4 featured projects (`#projects`), about (`#about`), contact + form (`#contact`). Nav/footer sit between `<!-- NAV -->`/`<!-- FOOTER -->` markers and are repeated in projects.html and lab.html.
- `projects.html` — infrastructure projects + open-source tools. Project detail pages link back here ("← Projects").
- `lab.html` — hobby apps (Cookbook, Games, Piano, do); cards open the live sites.
- `archive.html` — the previous portfolio home page, kept reachable but unlinked and `noindex`.
- `demo/index.html` — redirect to `/` for old preview links.
- `*.html` (others) — project detail pages, self-contained.
- Contact form (`#contact-form` in index.html): posts to the `contact-form-maimons-dev` Lambda (lambdas repo, `contact-form/`) via `data-endpoint`; hCaptcha site key in `data-sitekey`. Both are public values; the captcha secret is in SSM.
- `src/input.css` — Tailwind entry + shared CSS: default color/radius variables, `color-scheme`, cross-document view transitions.
- `tailwind.config.js` — maps every color token to `rgb(var(--c-<name>) / <alpha-value>)` and radii to `var(--r*)`.
- `styles.css` — **generated** by `npx -y tailwindcss@3.4.17 -i src/input.css -o styles.css --minify`. Committed for local preview; CI rebuilds it before deploying.
- `.github/workflows/deploy.yml` — builds CSS, `aws s3 sync` (excludes `src/`, `*.md`, config, `scaler/`), then purges the Cloudflare cache (push to main only; secrets `CLOUDFLARE_ZONE_ID`, `CLOUDFLARE_API_TOKEN`).

## Conventions
- Rebuild `styles.css` after adding Tailwind classes to any HTML, or local preview will lack them.
- Per-page themes: `kube-man`, `scaler`, `settings` (own palettes) and `dmarcer` override `--c-*` / `--r*` in a `:root {}` inside the page's inline `<style>`. Other pages use the defaults from `src/input.css`.
- `styles.css` link must come **after** the Google Fonts links, otherwise the icon font's `font-size: 24px` overrides Tailwind `text-*` on icons.
- Material Symbols are loaded per page with `&icon_names=` (subset, ~11 KB instead of ~1.1 MB). When adding an icon, add its name to that page's link (alphabetical order) or it renders as plain text.
- Every Material Symbols `<span>` is decorative and carries `aria-hidden="true"`; adjacent text provides the meaning.
- Motion is opt-in: CSS animations live inside `@media (prefers-reduced-motion: no-preference)`; Tailwind scale/spin utilities use `motion-safe:`.
- Each page has `color-scheme`/`theme-color` meta, OG/Twitter tags, and a `speculationrules` prerender (moderate) for same-origin links.
- Images: local WebP with explicit `width`/`height`; hero image has `fetchpriority="high"`; below-fold images `loading="lazy"`.

## Home page patterns (2026-12-21)
- Accent colours: each section sets `style="--accent: var(--c-<token>)"`; `.eyebrow`, `.icon-tile`, `.card-accent`, `.swipe-hint`, timeline dots and the section menu read `rgb(var(--accent))`. New tokens `--c-violet`, `--c-rose` (src/input.css + tailwind.config.js colorNames).
- Mobile: no horizontal carousels (tried and rejected: they made the page feel wider than the screen). Everything stacks vertically. Service cards are `<details class="svc" data-desktop-open>`: one tappable row on phones, full card from 768px. `<details data-desktop-open>` blocks are forced open at >=768px by the inline script (`data-mobile-open` keeps one open on phones). `.hide-mobile` hides decorative bits below 640px.
- No sideways scrolling: `html, body { overflow-x: clip }` in src/input.css (all pages). hCaptcha uses `data-size="compact"` below 400px; the honeypot uses `.honeypot` (clip-path), not a far-off-screen offset.
- `#section-nav`: floating section menu with IntersectionObserver scroll-spy; bottom pill below 1440px, right-side dot rail at >=1440px; appears after the hero, hides while typing in the contact form on phones. When adding a home section, add it here too.

## Decisions
- `font-size-adjust` was tried for font-fallback stability and removed: values from font metadata shrank the loaded fonts in Chrome and the inherited value shrank icons.
- `images/3d-logo.jpeg` is kept for `og:image` (broadest crawler support); `favicon.jpeg` is no longer referenced.

## Session Log
### 2026-11-16 — Modern web guidance pass
- Replaced Tailwind Play CDN with CLI build (`styles.css`), CSS-variable theming; verified pixel-identical render before other changes.
- Added color-scheme, view transitions, speculation rules, OG tags, icon subsetting + aria-hidden, reduced-motion gating, landmark/heading fixes, aria-current breadcrumbs, 11px minimum label size, local WebP images, PNG favicons, deploy workflow build step and `images/**` trigger.
- Follow-up: `.DS_Store` and `favicon.jpeg` may still exist in the S3 bucket (excluded files aren't removed by `--delete`).
### 2026-12-03 — "Off the clock" section, Cookbook card
- New home section `#off-the-clock` (nav label "Fun") with Cookbook (cookbook.maimons.dev + GitHub), Games and Piano moved from Tools.
- Icons `celebration`, `restaurant_menu` added to the index icon subset.
- Open: Tools grid now has 4 cards in a 3-column layout (Settings alone on row 2).
- 2026-12-03: uptime.html no longer links the S3 quick-create (TLS fails on the dotted bucket host, objects return 403); template links point to GitHub. Screenshot placeholders removed. trufo.html encryption claim now says KMS at rest (app-level content is only base64).
### 2026-12-16 — Business redesign preview at /demo (branch `business-redesign`, uncommitted)
- New landing page lives in `demo/` (index, projects, lab) and is served at https://www.maimons.dev/demo/ once merged; root pages are unchanged. Demo pages use `../` for styles, images and project detail pages, and carry `noindex`.
- `tailwind.config.js` content now includes `./demo/*.html`.
- Demo contact form posts to the reusable Lambda in the `lambdas` repo (`contact-form/`). Turn it on by setting `data-endpoint` (Terraform output `endpoint_url`) and `data-sitekey` (hCaptcha) on `#contact-form`; until then it tells visitors to email.
### 2026-12-21 — Business home page promoted
- demo/index.html, projects.html, lab.html moved to the root (paths and noindex removed). Old home page moved to archive.html (noindex, no links to it). /demo/ now redirects to /.
- Tailwind content back to `./*.html` only.
### 2026-12-21 — Threads project page
- New `threads.html` detail page (Always-Clock layout) and a Threads card in projects.html `#tools`; images `images/threads-hero.webp`, `images/threads-expanded.webp` come from the threads repo's `docs/screenshots` (regenerate there with `scripts/screenshots.js`).
- Tools grid now has 5 cards (3 + 2).
### 2026-12-25 — Libero project pages
- New `libero.html` (overview), `libero-install.html` and `libero-security.html`, linked from a full-width card in projects.html `#architecture` and a fourth featured card on the home page (grid is now 2 x 2 from 768px).
- `images/libero-hub.webp` is a screenshot of the libero repo's hub page with made-up data. Longer docs live in that repo (`docs/hub.md`).
- These three pages have a solid nav bar, because code blocks scroll under it.
- Updated for agents v0.2.0: several jobs, website monitor, read-only checks, history. New `images/libero-agent.webp`, also with made-up data.
- Updated for agents v0.3.0: AWS agent on Lambda, one line per job (`allow.sh`). New `images/libero-aws.webp`, also with made-up data.
- Updated for agents v0.4.0: a page for each report with a discussion, outcomes and notes. New `images/libero-report.webp`, also with made-up data. Never use names from real servers in examples.
