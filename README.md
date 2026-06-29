# Astro + Vercel Utility Template

A clean, fast, SEO-friendly starter for static utility websites built with [Astro](https://astro.build/), [Tailwind CSS](https://tailwindcss.com/), and deployed to [Vercel](https://vercel.com/).

## Features

- Astro static output (`output: 'static'`)
- Tailwind CSS styling
- SEO-ready base layout with canonical, OpenGraph, and JSON-LD support
- Conditional Google AdSense and Google Analytics 4 scripts via env vars
- Reusable `AdSense.astro` and `AffiliateLink.astro` components
- Sitemap generation via `@astrojs/sitemap`
- Vercel cache headers for hashed assets

## Getting Started

1. Copy this template to a new site folder:

   ```bash
   cp -r templates/astro-vercel-utility sites/my-new-utility
   cd sites/my-new-utility
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the dev server:

   ```bash
   npm run dev
   ```

4. Build for production:

   ```bash
   npm run build
   ```

## Customization Checklist

- [ ] Update `package.json` `name` and `description`
- [ ] Update `astro.config.mjs` with your real `site` URL
- [ ] Update `public/robots.txt` with your real sitemap URL
- [ ] Update `public/ads.txt` with your AdSense publisher ID
- [ ] Replace the site name and navigation links in `src/components/Layout.astro`
- [ ] Replace homepage content in `src/pages/index.astro`
- [ ] Add real tools under `src/pages/tools/` and list them in `src/pages/tools/index.astro`
- [ ] Update `src/pages/about.astro` with your own copy
- [ ] Copy `.env.example` to `.env` and fill in `PUBLIC_ADSENSE_CLIENT` and `PUBLIC_GA4_ID`
- [ ] Add your affiliate links via the `AffiliateLink.astro` component

## Environment Variables

Create a `.env` file from `.env.example`:

```bash
cp .env.example .env
```

| Variable | Description |
| --- | --- |
| `PUBLIC_ADSENSE_CLIENT` | Your AdSense publisher ID, e.g. `ca-pub-XXXXXXXXXXXXXXXX` |
| `PUBLIC_GA4_ID` | Your Google Analytics 4 measurement ID, e.g. `G-XXXXXXXXXX` |

Both scripts are omitted when their env var is empty or unset.

## Project Structure

```
├── public/
│   ├── ads.txt
│   ├── robots.txt
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── AdSense.astro
│   │   ├── AffiliateLink.astro
│   │   ├── Layout.astro
│   │   └── ToolLayout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── tools/
│   │   │   └── index.astro
│   │   └── about.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs
├── package.json
├── tailwind.config.mjs
├── vercel.json
├── .env.example
└── README.md
```

## Deployment

This template is configured for [Vercel](https://vercel.com/). Connect your Git repository and Vercel will build and deploy on every push to `main`.

## License

MIT
