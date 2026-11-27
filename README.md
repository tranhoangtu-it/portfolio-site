# AI Automation Portfolio (`tuth.site`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Next.js 15](https://img.shields.io/badge/Next.js-15-000?logo=nextdotjs&logoColor=white)](package.json)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](postcss.config.mjs)
[![Live Demo](https://img.shields.io/badge/Live-tuth.site-22c55e)](https://tuth.site)

Personal developer & AI automation portfolio website built with **Next.js 15**, **React 19**, **TypeScript**, and **Tailwind CSS v4**, statically exported for **Cloudflare Pages**.

**Live:** [https://tuth.site](https://tuth.site)

## Tech Stack

- Next.js 15 (App Router, static export)
- React 19, TypeScript
- Tailwind CSS v4
- Cloudflare Pages

## Pages

- **Home** — Hero, services, stats, how it works
- **Portfolio** — 4 project showcases with metrics
- **Contact** — Contact form and booking CTA

## Development

```bash
npm install
npm run dev     # http://localhost:3000
```

## Deploy

```bash
npm run build                                          # builds to out/
wrangler pages deploy out --project-name portfolio-site # deploy to Cloudflare
```

## License

MIT
