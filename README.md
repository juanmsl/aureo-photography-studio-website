# Áureo · Estudio Fotográfico

Website for Áureo, the studio brand. It is a project independent from Lina Nieto's portfolio. React 19 +
TypeScript + Vite, with the [Polpo](https://ui.juanmsl.com) UI library and Tailwind CSS v4. Package manager: pnpm.

Design: Figma file `AtRQGqGP7TBk8lSKPd3WOO` ("Escritorio — Áureo" and "Móvil — Áureo" pages, dark theme only).
Brand context in `docs/CONTEXT.md` (kept in Spanish) and `docs/PRODUCT.md`.

**Language convention:** code, file names, comments and docs are in English; everything the visitor sees
(copy, URLs, aria labels, alt text) is in Spanish.

## Commands

Requires Node 24 (`.nvmrc`) and pnpm 11.10.0 (`packageManager`; `corepack enable` activates it). `engines` in
`package.json` plus `engineStrict` in `pnpm-workspace.yaml` make `pnpm install` refuse to run on other versions.

```sh
pnpm install
pnpm dev       # dev server
pnpm build     # type check + build to dist/
pnpm lint      # ESLint (polpo-eslint-config)
pnpm lint:fix  # ESLint with automatic fixes
pnpm preview   # serve dist/
```

## Deployment (Vercel)

The site is deployed on Vercel from the GitHub repository. `vercel.json` holds the whole configuration:

- **Build:** `pnpm install --frozen-lockfile`, then `pnpm lint && pnpm build`; output in `dist/`.
- **Clean URLs:** `obra.html` is served at `/obra`, with no trailing slash.
- **Routes without their own HTML** (single photos `/obra/:slug` and "Mensaje enviado") are rewritten to `404.html`,
  which loads the app with `noindex`. Any other unknown URL gets that same page with a real 404 status.
- **Cache:** hashed files in `/assets` are cached for a year; `sw.js` is always revalidated so the PWA updates.
- ESLint ignores `.vercel` (Corepack downloads pnpm into `.vercel/cache` during the build).

Every push to `main` deploys to production, and every PR gets its own preview URL (Vercel marks previews
`noindex`).

GitHub Actions also runs ESLint and TypeScript on every PR (`.github/workflows/checks.yml`).

### One-time setup

1. In Vercel: **Add New → Project → Import** `juanmsl/aureo-photography-studio-website`. Vercel reads `vercel.json`,
   so the build settings need no changes.
2. **Settings → Environment Variables:** `ENABLE_EXPERIMENTAL_COREPACK` = `1` (all environments). With it Vercel uses
   the pnpm version from `packageManager` (11.10.0); without it, it picks an older pnpm and the install fails because
   of `engines`. Node comes from `engines` (24.x).
3. **Settings → Domains:** add `aureostudio.co` and `www.aureostudio.co` (redirect `www` to the apex). Vercel shows
   the DNS records to use: replace the GitHub Pages `A` records and the `www` CNAME at the DNS provider with them.
   Keep the `google-site-verification` TXT record if Search Console is already set up.
4. In GitHub: **Settings → Pages → Source: None** (or unpublish) so GitHub Pages stops serving the old copy.

## Logo

Approved brand marks (November 2026). Sources in `public/`, React components in `src/components/Brand.tsx`:

| Mark | File | Use |
|---|---|---|
| Symbol (`Logo`) | `public/logo.svg` | The "Á" drawn as a doorway with light coming through. Loader and small spaces. |
| Logotype (`Logotype`) | `public/logotipo.svg` | The symbol's lines as the "Á" + "ureo" in script, in one color (no doorway light). Navigation (48 px tall on mobile, 64 px on desktop), footer, link preview. |
| Icon | `public/favicon.svg` | Amber symbol lines on a shadow (#120F0D) rounded square. Favicon and the PNG app icons. |
| Watermark | `public/watermark.svg` | Camera drawing with the logotype, for the studio's own photographs. On the site it is applied by Cloudinary (see below). |

Colors come from the theme: lines in `accent` (#E8A75B), the doorway in the same amber at 20 % opacity. `mono` renders the
symbol or logotype in the text color. The original exports used a masked outside stroke; the clean files draw the
same outline with a 4 px stroke, without the mask.

## Loader and page transitions

- **Initial loader:** `#splash` in `index.html` (inline CSS, so it shows before the JS arrives): the Áureo symbol
  (the "Á" as a doorway) with the light inside the door breathing and its glow on the floor, on the shadow
  background. `src/splash.ts` fades it out once the fonts and the first images are
  ready (3 s at most) and removes it.
- **Transitions between pages:** the router is a data router (`createBrowserRouter` in `src/App.tsx`) so `Link` and
  `navigate` can use `viewTransition`. The animation lives in `src/index.css` (`::view-transition-*`): the old page
  dims out, the new one emerges from the dark, and the header stays still. Browsers without the View Transitions API
  change the page without animation. Every new link or `navigate` call should pass `viewTransition`.
- Both respect `prefers-reduced-motion`.

## Installable app (PWA)

`vite-plugin-pwa` (in `vite.config.ts`) turns the site into an installable app:

- **Manifest:** name, short name, colors and icons are set in `VitePWA({ manifest })`. The build writes
  `manifest.webmanifest` and links it from `index.html`. `start_url` and `scope` follow `base`.
- **Icons:** `public/pwa-192x192.png`, `public/pwa-512x512.png`, `public/maskable-icon-512x512.png` and
  `public/apple-touch-icon.png`, made from the Áureo icon (amber lines on shadow; the maskable one leaves the
  safe margin Android needs). iOS also uses the `apple-mobile-web-app-*` tags in `index.html`.
- **Service worker:** generated by Workbox. It precaches the app shell (HTML, JS, CSS, SVG), caches fonts and photos
  the first time they load, and updates itself on the next visit (`registerType: 'autoUpdate'`). The site keeps
  working offline with what was already visited.

On Android (Chrome) the browser offers "Instalar app"; on iPhone, Safari → Compartir → "Agregar a inicio". The
service worker only runs in `pnpm build` + `pnpm preview` or in production, not in `pnpm dev`.

## Photos on Cloudinary

The photos are served from Cloudinary, never as originals:

- **Originals** are uploaded as `authenticated` assets (`aureo/obra/<name>`): they have no public URL.
- **Only these versions can be delivered**, the named transformations defined in `scripts/cloudinary/config.mjs`:
  - `aureo_page` (up to 1600 px, no watermark): photos that cannot be enlarged (hero, sections, the disciplines
    preview).
  - `aureo_thumb` (up to 1600 px, watermarked): photos that open the enlarged view (the home selection and the
    Obra grid). They are shown small, so the watermark tile is 16 % of the photo's width.
  - `aureo_page_small` and `aureo_thumb_small`: the same two, up to 900 px. `LitPhoto` picks them when the box is
    at most 900 device pixels wide.
  - `aureo_view` (up to 2560 px, watermarked): the enlarged photo on `/obra/:slug`, tile 10 % of the width.

  The watermark (`aureo/marca-de-agua`: the camera with the logotype, `scripts/cloudinary/watermark.svg`) is
  repeated as a grid over the whole photo (`fl_tiled`), rotated -30° and at 45 % opacity. The tile size is relative
  to the photo (`fl_relative`), so the mark is equally small on every photo; its transparent margin sets the gap.
- **Signed URLs**: `build/photos-plugin.ts` signs one URL per photo and size at build time with `CLOUDINARY_URL`
  and exposes them as `virtual:aureo-photos`. The secret never reaches the browser, and editing an URL (bigger
  size, no watermark) breaks the signature. When Cloudinary is on, the build also drops `public/photos` from the
  output so the originals are not published with the site.
- **Without `CLOUDINARY_URL`** (for example a local `pnpm dev` with no `.env.local`) the site uses the local files in
  `public/photos/`.
- `LitPhoto` downloads each photo with `fetch` and shows it through a `blob:` URL, so the `<img>` in the inspector
  does not point to Cloudinary (if the download fails it falls back to the direct URL). It also disables right
  click, dragging and the iOS long-press menu. All of this only discourages: the request is still visible in the
  network tab and anything shown on screen can be captured, which is why only reduced versions are public and the
  large one is watermarked.
- **Loading speed** (`src/photoLoader.ts`): each photo is downloaded once per visit and kept in memory, so it is
  never fetched twice. The enlarged view first shows the grid version if it is already loaded and swaps to the big
  one when it arrives; it also preloads the previous and next photos, and a grid photo starts loading its big
  version on hover. `pnpm cloudinary:setup` generates every version at upload time (eager), so no visitor waits
  for Cloudinary to create one.

### Setup

1. Create a Cloudinary account. In **Settings → API Keys**, copy the **API environment variable**
   (`CLOUDINARY_URL=cloudinary://<api_key>:<api_secret>@<cloud_name>`).
2. Put that line in `.env.local` at the root of this project (ignored by git; never commit it).
3. In Vercel: **Settings → Environment Variables → CLOUDINARY_URL** with the same value (Production and Preview).
4. Run `pnpm cloudinary:setup`. It creates the named transformations (and deletes retired ones), uploads the
   watermark and the photos in `public/photos/` that are not in Cloudinary yet, and generates every version of
   every photo. Run it again whenever photos are added. After changing a photo file, the watermark or a
   transformation, run `pnpm cloudinary:setup --force`: it re-uploads everything and purges the cached versions.
5. In Cloudinary: **Settings → Security → Strict transformations: enabled**. From then on only the named
   transformations can be delivered.
6. Redeploy on Vercel so the build signs the new URLs.

## Analytics

`@vercel/analytics` (Web Analytics: visits and page views, without cookies) and `@vercel/speed-insights` (Core Web
Vitals from real visitors) are rendered once in `AppLayout` (`src/App.tsx`). Speed Insights receives the route
pattern (for example `/obra/:slug`) so dynamic pages are grouped. They only send data from a Vercel deployment:
locally the `/_vercel/*` scripts answer 404, which is expected.

One-time setup in Vercel: **Project → Analytics → Enable** and **Project → Speed Insights → Enable**.

## Search engines and link previews

- `src/seo.ts`: title, description, robots, canonical, link-preview image and structured data (JSON-LD) for every
  route, built only from approved copy. It is the single source: `PageMeta` applies it while navigating, and the
  build writes it into the HTML.
- `build/seo-plugin.ts` (Vite plugin): writes one HTML file per indexable route (`obra.html`, `estudio.html`…) with
  its own head, plus `404.html` (`noindex`) and `sitemap.xml`. Every page then answers 200 with the right tags, even
  for crawlers and link previews that do not run JavaScript.
- Not indexed (`noindex, follow`, out of the sitemap): single photos (`/obra/:slug`), "Mensaje enviado" and the
  404 page.
- `public/og.jpg` (1200×630): the logotype and the slogan over a provisional moodboard photo; replace the photo
  once there are own photos. `public/robots.txt` points to the sitemap. If the domain changes, update `SITE_URL` in
  `src/content/studio.ts`, `index.html` and `robots.txt`.

Search Console setup and next steps: `docs/SEO.md`.

## Structure

```
src/
  content/studio.ts    Brand (slogan, approved statement), disciplines, photos, works, navigation
  components/          TextLink, Chip, LitPhoto (light falloff), PhotoCaption, Layout (navigation, menu, footer, conversation CTA), PageMeta (title and canonical URL per route)
  pages/               HomePage, WorkPage, WorkPhotoPage, StudioPage, DisciplinesPage, ContactPage, MessageSentPage, NotFoundPage
  index.css            Polpo theme with the "Áureo · Tema" collection
.claude/skills/polpo   Polpo instructions for agents
docs/                  CONTEXT.md (brand decisions, in Spanish), PRODUCT.md (product context) and SEO.md
```

## Theme

`src/index.css` maps the Figma variables to Tailwind tokens: `ground` #120F0D, `surface` #1C1714, `line` #2A231E,
`line-strong` #3A312A, `fg` #E9E1D6, `fg-strong` #F3DEC0, `fg-muted` #9A8F84, `accent` (amber) #E8A75B and `error`
#D9735E. `primary` is the amber accent (filled primary button, pale light on hover). Typefaces: Bricolage
Grotesque ExtraBold, Instrument Serif italic (`serif-voice`, `t-quote`, `t-subtitle`) and Hanken Grotesk.

## Status

Every screen in the design is built, for desktop and mobile. Routes stay in Spanish because visitors see them:

| Route               | Page                                                                                |
| ------------------- | ----------------------------------------------------------------------------------- |
| `/`                 | Home                                                                                |
| `/obra`             | Work, with a discipline filter (`?disciplina=retrato`) and "Cargar más fotografías" |
| `/obra/:slug`       | Work photo (arrow keys to move between photos, Esc to close)                        |
| `/estudio`          | Studio                                                                              |
| `/disciplinas`      | Disciplines (anchors `#naturaleza`, `#retrato`…)                                    |
| `/contacto`         | Contact (form)                                                                      |
| `/contacto/enviado` | Message sent                                                                        |

## Pending before launch

- **Photos**: the ones in `public/photos/` are provisional moodboard images, not the studio's own photographs.
- **Contact**: the studio's email, WhatsApp and Instagram are still to be defined (`channels` in
  `src/content/studio.ts`).
- **Form**: submission is simulated; it still needs a service that receives the messages.
- **Proposed texts** on the Studio page ("Por qué Áureo" and "Cruzar el umbral"): pending approval.
- **Work**: titles and photos are references; Paisaje, Moda, Eventos and Producto have no photos yet.
- Brand copy (slogan, secondary phrase, statement) is approved: do not change it without asking.
