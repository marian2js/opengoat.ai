# OpenGoat.ai Landing

Landing site for OpenGoat, built with Astro.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Static output is generated in `dist/`.

## Cloudflare Pages

This project is configured for Cloudflare Pages static hosting.

- Build command: `npm run build`
- Build output directory: `dist`
- Node version: `20+`

`wrangler.toml` includes:

- `pages_build_output_dir = "dist"`
- `compatibility_date`

You can preview/deploy with Wrangler:

```bash
npm run build
npm run dev:cf
```

```bash
npm run build
npm run deploy:cf
```

If this is your first deploy, pass the Pages project explicitly:

```bash
npm run deploy:cf -- --project-name <your-pages-project>
```
