# Áureo · Estudio Fotográfico

Website of Áureo Estudio Fotográfico, a photography studio brand: https://aureostudio.co, hosted on Vercel. Juan
designs and develops it. It is independent from Lina Nieto's personal portfolio (separate repo, brand and design);
the two should coexist as complementary identities, and how they link to each other is still undecided.

- Repo: github.com/juanmsl/aureo-photography-studio-website
- Figma: file `AtRQGqGP7TBk8lSKPd3WOO`, pages "Escritorio — Áureo" and "Móvil — Áureo"

## Read first

- `docs/CONTEXT.md`: brand decisions (name, slogan, statement, tone, what is confirmed and what is pending). In Spanish.
- `README.md`: commands, deployment, logo files, Cloudinary, SEO, PWA, theme, routes, pending items.
- `docs/PRODUCT.md`: audience, positioning, constraints, product principles.
- `docs/SEO.md`: indexing and link previews.
- `.claude/skills/polpo`: how to use the Polpo UI library. Use it for any React UI work, not shadcn or MUI.

## Stack

React 19, TypeScript, Vite 8, Polpo UI, Tailwind v4, react-router (view transitions). Node 24 and pnpm 11.10.0 are
enforced by `engines`. Lint is ESLint with `polpo-eslint-config`.

## Language

- Code, file names, comments, docs and commits: English. Exception: `docs/CONTEXT.md` is in Spanish.
- Anything the visitor sees or hears (copy, routes, `alt`, `aria-*`, error messages): Spanish.

## Workflow

- Every change goes on a new branch from an up-to-date `main`. Check `git branch --show-current` and
  `git status` before every commit, and never overwrite uncommitted changes.
- Commit as Juan: `git -c user.name="Juan" -c user.email="juanmsl.pk@gmail.com" commit`. Short imperative subject in
  English, body when the why is not obvious.
- Juan pushes and opens the PR himself (the remote is SSH). End each piece of work by giving him the commands:
  `git push -u origin <branch>` and `gh pr create --base main --head <branch> --fill`.
- Before handing work over, run `pnpm lint`, `pnpm exec tsc -b` and `pnpm build`, and look at the result in a browser
  (screenshots) when the change is visual.
- Never print or commit secrets. `CLOUDINARY_URL` lives in `.env.local` and Vercel only.
- Brand work is iterative and consultative: do not treat a proposal as approved because Juan has only seen it. Keep
  confirmed decisions, suggestions and pending items apart.

## Decisions (final unless Juan says otherwise)

Brand
- Name "Áureo", descriptor "Estudio Fotográfico". The slogan, secondary phrase and brand statement are approved:
  never change them without asking. The golden ratio may inspire the visuals but is never named in the copy.
- Logo set approved (November 2026): symbol (the "Á" as a doorway with light), logotype, app icon and watermark
  (camera with the logotype). Files and rules are in the README, "Logo"; components in `src/components/Brand.tsx`.

Design
- Direction "Cámara oscura": a darkroom with a single amber light (`accent` #E8A75B). Dark theme only, no light
  theme. Typefaces from "Cuarto oscuro": Bricolage Grotesque ExtraBold, Instrument Serif italic, Hanken Grotesk.
- Theme tokens are mapped from Figma in `src/index.css` (see README, "Theme").
- Photos are lit with a light falloff (`LitPhoto`), not shown flat.

Routes: `/`, `/obra` (filter `?disciplina=<slug>`), `/obra/:slug` (enlarged photo), `/estudio`, `/disciplinas`,
`/contacto`, `/contacto/enviado`. Routes stay in Spanish.

Photos (Cloudinary, see README)
- Originals are `authenticated`; only named transformations are served. URLs are signed at build time.
- Sizes: `page` (no watermark: hero, sections, disciplines preview), `thumb` (watermark: photos that open the enlarged
  view), `view` (watermark, enlarged view). Small variants (900 px) are picked by `LitPhoto`.
- Watermark: amber camera at 45 %, tiled on a -30° grid, sized relative to the photo.
- Photos load through `blob:` URLs with right click, drag and iOS long-press blocked (this only discourages).
  `src/photoLoader.ts` downloads each photo once per visit and preloads neighbors in the enlarged view.
- New photos: put them in `public/photos/` (flat, kebab-case), register them in `src/content/studio.ts`, then run
  `pnpm cloudinary:setup`.

## Pending (do not invent these)

- The photos in `public/photos/` are moodboard references, not the studio's own work.
- The studio's email, WhatsApp and Instagram are undefined (`channels` in `src/content/studio.ts`).
- The contact form only simulates sending. The portfolio's version (`api/contact.ts`, Resend) is the model to follow
  when this one is done.
- The Studio page texts "Por qué Áureo" and "Cruzar el umbral" await approval.
- Paisaje, Moda, Eventos and Producto have no photos yet.
- How Áureo links to Lina's site, the final palette and typography, and trademark, domain and handle availability.

## Gotchas

- Tailwind v4: class names must be literal (no string-built classes). `scale-*` and `translate-*` use the CSS
  `scale` and `translate` properties, so keyframes that animate `translate` override `-translate-*` classes.
- `vite build` needs `CLOUDINARY_URL`; without it the site falls back to the local files in `public/photos/`.
- SEO: `src/seo.ts` is the single source; `build/seo-plugin.ts` writes one HTML per indexable route, `404.html` and
  `sitemap.xml`. The service worker must keep excluding `.xml` and `.txt`.

## Keeping this file current

When a decision is made or changed in a session (brand, design, behavior, tooling), update the matching section above
in the same branch and say so in the PR. Brand decisions also go in `docs/CONTEXT.md`. Put long explanations in `docs/`
or the README and link them here; keep this file short enough to read in one minute. Remove a line when the decision
is reversed.
