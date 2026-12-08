# Offgrid Studio

A six-page Astro website for contractor web design in Foley, Alabama. It includes dedicated pages for plumbing, heating and air, fencing, flooring, and window treatment companies.

## Local development

Use Node.js 24 and run:

```sh
npm ci
npm run dev
```

Industry copy and service examples live in `src/data/industries.js`.

## Netlify

[Deploy to Netlify](https://app.netlify.com/start/deploy?repository=https://github.com/BobinFoley/Offgrid-studio)

Import this repository with `main` as the production branch. Netlify reads `netlify.toml`, runs `npm run build`, and publishes `dist`.

The inquiry links currently use `hello@example.com` as a placeholder.
