# David Camejo — Wedding Film Editor

One-page portfolio for David Camejo, a remote video editor (wedding films, XV films, events, social video).

**Stack:** Astro (static), Tailwind CSS v4, TypeScript, self-hosted fonts.
**Deploy:** Cloudflare Workers Static Assets.

## Structure

```
src/
  components/   Nav, Hero, SelectedWork, ProjectCard, About, Process, Contact, Footer, VideoModal
  data/         site.ts, projects.ts
  layouts/      Base.astro
  pages/        index.astro
  styles/       global.css (design tokens in @theme)
```

## Commands

```bash
npm install        # Install dependencies
npm run dev        # Start dev server at http://localhost:4321
npm run build      # Build static output to dist/
npm run preview    # Preview the build locally
```

## Deploy to Cloudflare

1. Build the project: `npm run build`
2. Make sure `wrangler.jsonc` has `assets.directory = "./dist"`
3. Connect this repo to Cloudflare Pages or Workers Static Assets via the Cloudflare dashboard.
4. Set the build command to `npm run build` and the output directory to `dist`.

## Notes

- Several projects are marked **not published** (awaiting client permission). They render with a "NO PUBLICADO" badge and no video link.
- All copy lives in `src/data/site.ts` and `src/data/projects.ts` (see `CONTENT.md` for source).