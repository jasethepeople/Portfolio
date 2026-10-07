# Portfolio — MODERN STACK // Digital Exhibition

A config-driven, long-scroll portfolio site with a brutalist exhibition aesthetic: a shader-distorted hero image, a 16-piece "Selected Works" gallery, and a kinetic-text section over a looping ambient video. All copy and gallery entries live in `src/config.ts`.

## Features

- **Hero**: static painting distorted by a simplex-noise UV WebGL shader, typewritten subtitle, CTA
- **Selected Works**: parallax card grid; each card opens a detail page (`/work/:id`) with large image + article (artist, location, medium, prose)
- **The Instant**: three staggered kinetic text lines over a looping background video (`ambient.mp4`)
- Custom cursor, generative canvas sections (DeepSpaceFold, FluidSubconscious, GenerativeCascade)
- 16 gallery works themed on the modern stack: Rust (BORROW_CHECKER, ZERO_COST, CARGO_BUILD, MEMORY_SAFE), Go (GOROUTINES, CHANNELS, CLOUD_NATIVE, FAST_COMPILE), Next.js (APP_ROUTER, SERVER_COMP, FULL_STACK, VERCEL_EDGE), Bun (FAST_RUNTIME, ALL_IN_ONE, ZIG_ENGINE, BUN_INSTALL)
- Production build committed under `app/dist/`

## Tech stack

- React + TypeScript + Vite, Tailwind CSS, shadcn/ui components, react-router
- WebGL shaders for the hero/gallery distortion effects
- Build output uses relative paths (`base: './'`) for static hosting

## Getting started

```bash
cd app
npm install
npm run dev      # Vite dev server
npm run build    # tsc -b && vite build  (outputs to dist/)
```

Content is edited in `app/src/config.ts` (site config, hero, gallery works, nav, footer); per the repo's `info.md`, components are generated and should not be edited by hand.

## Project structure

```
app/
├── src/
│   ├── config.ts          # all site content
│   ├── pages/             # Home, WorkDetail
│   ├── sections/          # HeroOverlay, FluidSubconscious, DeepSpaceFold, ...
│   └── components/ui/     # shadcn component library
├── public/images/         # hero + 16 work images
├── public/videos/         # ambient.mp4
├── dist/                  # committed production build
└── info.md                # template documentation
```

## Status

**Complete static site.** The site is fully built out and populated with the "Modern Stack" exhibition content; the underlying code is an agent-generated template (its `info.md` documents it as a generic "Shader Painting Frontend Template"). Note the app package name is the Vite default `my-app`.
