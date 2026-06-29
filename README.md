# Recipes Calculator

A free collection of baking calculators built with [Astro](https://astro.build/) and [Tailwind CSS](https://tailwindcss.com/), deployed to [Vercel](https://vercel.com/).

Live site: https://recipescalculator.com

## Features

- **Recipe Scaler** — Scale recipes by servings or multiplier, with gram weights for common baking ingredients.
- **Pan Size Converter** — Swap round, square, and rectangular cake pans by area.
- **Baker's Percentage Calculator** — Calculate hydration and ingredient ratios for bread recipes.
- **Ingredient Substitutions** — Quick reference for common baking replacements.
- SEO-ready pages with OpenGraph, JSON-LD, and sitemaps.
- Dark mode support.
- Privacy-first: all calculations run in the browser.

## Environment Variables

Copy `.env.example` to `.env` and fill in:

| Variable | Description |
| --- | --- |
| `PUBLIC_ADSENSE_CLIENT` | AdSense publisher ID, e.g. `ca-pub-XXXXXXXXXXXXXXXX` |
| `PUBLIC_GA4_ID` | Google Analytics 4 measurement ID, e.g. `G-XXXXXXXXXX` |

## Development

```bash
npm install
npm run dev
```

## Deployment

Vercel builds and deploys automatically on every push to `main`.

## License

MIT
