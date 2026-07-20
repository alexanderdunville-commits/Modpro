# ModPro Website Rebuild

A ground-up rebuild of [modpro.ca](https://modpro.ca) — an immersive, image-forward marketing site for ModPro, a shipping-container modification company (portable offices, executive bathrooms, custom builds) based in Abbotsford, BC. The centerpiece is a "Build Your Own Office" configurator that lets visitors design a container office and submit it as a quote request.

## How to use this repo

1. Open this folder in **Claude Code**.
2. Paste the contents of `PROMPT.md` as your first message (or drop it in as `CLAUDE.md`).
3. Let Claude Code scaffold and build. It works best iteratively: design system → home page → configurator → remaining pages → polish pass. Review after each stage rather than requesting everything in one shot.
4. Once scaffolded, use the run instructions below.

`PROMPT.md` is the actual build brief — brand facts, page structure, the configurator spec, and the image-sourcing plan. This README documents the resulting project once built; update it as the build evolves so it stays accurate.

## Stack

- **Next.js 14+ (App Router)** + **TypeScript**
- **Tailwind CSS** for styling
- **Framer Motion** for scroll/entrance animation
- `next/image` for all imagery (required given how photo-heavy this site is)

## Getting started

```bash
npm install
npm run dev
```

Visit `http://localhost:3000`.

```bash
npm run build   # production build
npm run start   # serve the production build locally
```

## Project structure (expected)

```
app/
  page.tsx                  # Home
  configurator/page.tsx     # Build Your Own Office tool
  shipping-container-offices/page.tsx
  portable-offices/page.tsx
  executive-bathrooms/page.tsx
  projects/page.tsx
  contact/page.tsx
  api/quote/route.ts        # Configurator submission endpoint (stubbed)
components/
  ...                       # Header, Footer, Hero, Gallery, Configurator steps, etc.
lib/
  pricing-config.ts         # Editable estimate pricing — placeholder $ figures, clearly commented
public/
  images/site/              # Real photos pulled from modpro.ca
  images/ai/                # AI-generated photos (hero/lifestyle/configurator previews)
images-manifest.json        # Source of truth for every image: origin URL or "AI-generated"
scripts/
  fetch-site-images.*       # Script used to pull real photos from modpro.ca
```

## Content & image sourcing

- **Real photography** is pulled directly from modpro.ca's own pages (homepage, offices, portable offices, executive bathrooms, modifications) — this is ModPro's own product photography, being reused for ModPro's own rebuilt site.
- **AI-generated imagery** fills gaps the current photo library doesn't cover well: a cinematic hero shot, styled interior renders, and a consistent set of configurator preview thumbnails (one per layout option). These are flagged in `images-manifest.json` (`isAiGenerated: true`) and filenames are prefixed `ai-` so they're easy to swap for real photography later.
- Check `images-manifest.json` before publishing — it lists, for every image on the site, whether it's a real ModPro photo (with source URL) or an AI render.

## The configurator

`/configurator` is a step-through wizard: container size → use case → interior finish → windows/doors → climate control → electrical → plumbing → exterior finish → delivery region → lead capture form. It shows a running **estimated price range**, not a firm quote — ModPro doesn't publish real pricing, so `lib/pricing-config.ts` holds placeholder $/sq ft and add-on figures that need to be replaced with ModPro's actual numbers before launch. The UI carries a persistent disclaimer that the number is a planning estimate and a team member will follow up with a firm quote.

Submissions post to `app/api/quote/route.ts`, which is stubbed pending real credentials — wire it to an email service (e.g. Resend) or a webhook before launch. Env vars it expects should be documented in `.env.example` once added.

## Before launch checklist

- [ ] Replace placeholder pricing in `lib/pricing-config.ts` with ModPro's real estimate figures.
- [ ] Wire `app/api/quote/route.ts` to a real email/webhook destination and add credentials to `.env.local` (see `.env.example`).
- [ ] Review every AI-generated image against real ModPro work — swap for real photography as it becomes available.
- [ ] Run a Lighthouse pass (target 90+ performance) and an accessibility check (contrast, alt text, keyboard nav through the configurator).
- [ ] Confirm all contact info is current: (778) 652-8338 (Canada), (650) 482-8234 (USA), 5784 Glenmore Road, Abbotsford, BC V4X 1X7.
- [ ] Point the domain (modpro.ca) at the new deployment and set up redirects from old WordPress URLs (`/shipping-container-office/`, `/portable-offices/`, `/portable-executive-bathrooms/`, `/shipping-container-modifications/`, `/contact-us/`, `/get-a-quote/`) to their new equivalents to preserve SEO.

## Deployment

Recommended: [Vercel](https://vercel.com) (zero-config for Next.js). Any Node-capable host works otherwise.
