# Prompts para OpenCode (en orden)

Antes de empezar: crea una carpeta vacía, copia `AGENTS.md` dentro y abre OpenCode ahí.

## Prompt 1: plan (usa el modo Plan, tecla Tab)
```
Read AGENTS.md completely. Do not write any code yet.
Reply in Spanish with:
1. A summary of the project in 5 lines.
2. The list of files you will create in Phase 1.
3. The exact terminal commands you will run.
4. Anything in AGENTS.md that is unclear or contradictory.
Then stop.
```

## Prompt 2: base (modo Build)
```
Execute Phase 1 only: project base.
- Create the Astro project in this folder without deleting AGENTS.md or PROMPTS.md.
- Install Tailwind v4 and the three fonts.
- Create global.css with all design tokens in @theme.
- Create Base.astro, Nav.astro, site.ts and projects.ts with TODO values.
- index.astro shows only the Nav and a type test: one headline, one serif phrase, one paragraph.
Run npm run build. Tell me how to open it. Stop.
```

## Prompt 3: hero
```
Phase 2 only: build Hero.astro exactly as described in AGENTS.md.
Use a placeholder image that is a plain dark gradient labeled "HERO STILL". No stock photos.
Run npm run build and stop.
```

## Prompt 4: trabajos y video
```
Phase 3 only: SelectedWork.astro, ProjectCard.astro and VideoModal.astro.
Follow the grid positions and ratios exactly. Check 375px and 1440px.
Run npm run build and stop.
```

## Prompt 5: resto de la página
```
Phase 4 only: About.astro, Process.astro, Contact.astro and Footer.astro.
Run npm run build and stop.
```

## Prompt 6: pulido
```
Phase 5 only: add gradients, film grain and motion as described.
Then check every item in "Quality checklist" and "Forbidden".
Report each one as PASS, FAIL or NOT CHECKED. Fix the FAIL items. Stop.
```

## Prompt 7: publicar
```
Phase 6 only: create wrangler.jsonc for Cloudflare Workers Static Assets, a .gitignore and a short README.
Give me step by step instructions in Spanish to push to GitHub and connect the repo to Cloudflare.
Do not run git push or deploy without asking me.
```