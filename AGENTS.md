# AGENTS.md — David Camejo Portfolio

## How you must work
- Do ONE phase at a time. Stop after each phase and wait for approval.
- Do not add sections, pages, libraries or text that are not in this file.
- Never invent clients, testimonials, numbers, awards, prices or delivery times. Unknown data goes in `src/data/site.ts` marked `TODO`.
- After each phase run `npm run build`. Do not say "done" if it fails.
- If the same error happens twice, stop and show the full error message.
- Reply to the user in Spanish. All website text is in English.

## Goal
A one-page portfolio for David Camejo, a remote video editor (wedding films, XV films, events, social video).
Audience: international wedding agencies and filmmakers who need an editing partner.
Single desired action: the visitor contacts David.
Feeling: independent film studio / editorial film journal. Dark Cinematic Editorial.

## Stack
- Astro (latest stable), static output, TypeScript, no React/Vue, no SSR adapter.
- Tailwind CSS v4 through `@tailwindcss/vite`. Theme goes in CSS with `@theme`. Do NOT create `tailwind.config.js`. Do NOT use `@astrojs/tailwind` (deprecated).
- If the build fails because of the Tailwind Vite plugin, stop and report it. Do not downgrade packages without asking.
- Fonts, self-hosted: `@fontsource/bebas-neue`, `@fontsource/cormorant-garamond`, `@fontsource-variable/instrument-sans`.
- Deploy target: Cloudflare Workers Static Assets (`wrangler.jsonc` with `assets.directory = "./dist"`).

## Files
src/layouts/Base.astro
src/pages/index.astro
src/components/{Nav,Hero,SelectedWork,ProjectCard,About,Process,Contact,Footer,VideoModal}.astro
src/data/site.ts      (all copy, links, contact data)
src/data/projects.ts  (the 5 projects)
src/styles/global.css
src/assets/           (images, optimized with `astro:assets`)

## Design tokens (use only these colors)
--color-black #0B0B0A
--color-charcoal #111110   (main background)
--color-charcoal-2 #191816
--color-paper #E8E2D6      (main text)
--color-muted #96918A      (secondary text)
--color-topaz #90240A      (button backgrounds, thin lines, hover)
--color-burnt #682B19      (gradients)
--color-terracotta #54251D (gradients)
--color-warmred #762C20    (gradients)
--color-gunmetal #182D25   (background of the Process block only)
Never use topaz or darker colors for text on the dark background: it is unreadable.

## Visual references, translated into rules
Build original compositions. Never copy titles, logos or artwork from any reference.
1. Indie film poster (hero and contact): inside a big condensed headline, ONE word is Cormorant italic. Keep faces clear of text.
2. Editorial broadsheet (Process): giant headline on top, hairline rules, narrow text columns below, visible film grain.
3. Documentary film page (project No.01 only): year in the top-left corner of the image; title and a small credits table bottom-left (ROLE, CATEGORY, YEAR) with hairline separators. This replaces the caption below the image for No.01. No star ratings or press quotes.
4. Classic footer: 3 columns (DC + one serif line / Navigation / Contact) with hairline separators. No newsletter, shop or forms.

## Typography
- Display = Bebas Neue: headlines, section titles, categories. Uppercase, line-height 0.88. Hero size `clamp(4.5rem, 14vw, 13rem)`.
- Serif = Cormorant Garamond italic: emotional phrases only. `clamp(1.5rem, 3vw, 2.5rem)`.
- Sans = Instrument Sans: nav, descriptions, buttons, metadata. Body 16px. Metadata 12px, uppercase, letter-spacing 0.18em.

## Gradients and texture
- Only radial gradients, opacity between 0.08 and 0.22, size 60vw or more, fading to transparent. No visible circles.
- Place them: hero bottom-left, Selected Work right edge, Contact bottom center.
- One very subtle film grain layer (inline SVG noise, opacity 0.04, pointer-events none).

## Page sections (in this order)

### Nav
Left: "DC" monogram. Right: Work, About, Contact. Transparent over hero. On mobile: the same 3 links, small, no hamburger.

### 1. Hero
- Height 100svh. Full-bleed wedding still with dark gradient overlay (stronger at bottom-left).
- Content aligned bottom-left, not centered.
- H1: three lines "CINEMATIC / wedding / FILMS", with "wedding" in Cormorant italic, lowercase
- Serif italic: "Turning moments into films worth remembering."
- Small sans line: "Remote video editor for wedding filmmakers and agencies."
- Play button: "WATCH MY SHOWREEL" (opens VideoModal).

### 2. Selected Work (most important section)
Title: "SELECTED WORK". Exactly 5 projects, numbered No. 01 to No. 05.
Desktop, 12-column grid, asymmetric:
- No.01 Wedding Highlight 01: columns 1-12, ratio 21:9
- No.02 Wedding Highlight 02: columns 1-7, ratio 4:5
- No.03 XV Film: columns 8-12, ratio 4:5, pushed down 8rem
- No.04 Social Media Project 01: columns 2-4, ratio 9:16
- No.05 Social Media Project 02: columns 6-8, ratio 9:16
Mobile: one column; social projects side by side in two columns.
Card: thumbnail, dark overlay, number, title, category, hairline divider. Metadata sits BELOW the image, like a magazine caption. No rounded corners, no shadows.
Hover: image scale 1.03 in 700ms, overlay lightens. Click opens VideoModal. The whole card is a `<button>`.

### 3. About
Two columns (mobile: stacked).
Left: "BEHIND THE / FRAME." + serif "A reliable creative partner behind the scenes." + one short paragraph (TODO in site.ts).
Right: David's video thumbnail with play button (30-45 s, English, Spanish subtitles).

### 3b. Process (small block, not a big section)
Title: "HOW WE WORK". Three numbered text columns, divided by hairlines, no icons:
1. "Send your footage" — "Share your files and your style references."
2. "Review the cut" — "You get a first edit and send your notes."
3. "Receive the final film" — "Delivered ready for your client."

### 4. Contact
"LET'S MAKE / SOMETHING / MEMORABLE."
Set the word "something" in Cormorant italic.
Serif italic: "Have footage? Let's create something worth remembering."
Three large text links: Email, WhatsApp (`https://wa.me/NUMBER`), Instagram. No forms.

### 5. Footer
See Visual references, rule 4.

## Video
- Videos are hosted on Vimeo or YouTube (unlisted). Never put video files in the repo.
- Do not load any iframe until the user clicks. Remove the iframe when the modal closes.
- VideoModal uses the native `<dialog>` element; closes with Esc and a visible button.

## Motion
- Only opacity and transform. Text reveals with IntersectionObserver, 600ms, once.
- Content must be visible if JavaScript fails.
- Respect `prefers-reduced-motion`.
- No parallax, custom cursor, scroll-jacking or animation libraries.

## Forbidden (this is what makes a site look generic)
Centered hero with two buttons. Three identical cards with icons. Glassmorphism. Rounded-2xl boxes. Emojis. Gold color. Purple or bright gradients. Stats counters. Words like "passionate", "elevate", "seamless", "unforgettable experiences".

## Quality checklist
- Works at 375px, 768px and 1440px with no horizontal scroll.
- Keyboard navigation with visible focus. Every image has `alt`.
- Lighthouse mobile: Performance 90+, Accessibility 95+.
- Title, meta description and Open Graph image set.