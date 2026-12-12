# Moeki Kawakami - Personal Website & Blog

This is my personal website and blog built with Astro.

## 🚀 Project Structure

```
.
├── public/           # Static assets
├── src/
│   ├── components/   # Astro/React/Vue/Svelte/Preact components
│   ├── content/      # Content collections (blog posts)
│   │   └── blog/    # Blog posts in Markdown
│   ├── layouts/      # Page layouts
│   ├── pages/        # Pages and routes
│   └── styles/       # Global styles
├── astro.config.mjs  # Astro configuration
├── tailwind.config.js # Tailwind CSS configuration
└── package.json
```

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |

## Deployment

A push to `main` installs dependencies, builds the site, and deploys the Cloudflare Worker in `wrangler.jsonc` (assets from `./dist`, domains `moeki.org` and `www.moeki.org`). The same **Deploy** workflow can be started by hand from the Actions tab.

Add these repository secrets before the first deploy (Settings → Secrets and variables → Actions). No credentials are stored in the repo.

| Secret | Value |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | API token with the **Edit Cloudflare Workers** permission |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID |

Create the token in the Cloudflare dashboard under My Profile → API Tokens, using the Edit Cloudflare Workers template. Scope it to this account and the `moeki.org` zone. The account ID is on the Workers & Pages overview.

## ✍️ Writing Blog Posts

Create new blog posts in `src/content/blog/`:

```markdown
---
title: 'My Blog Post Title'
description: 'A brief description of my post'
pubDate: 2025-01-30
---

Your content here...
```

## 🎨 Styling

This project uses Tailwind CSS for styling. The configuration is in `tailwind.config.js`.

## 📝 License

© 2025 Moeki Kawakami. All rights reserved.