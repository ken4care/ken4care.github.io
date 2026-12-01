# Kenneth — Personal Portfolio

A responsive, static portfolio for Kenneth, styled in cinematic charcoal and gold.

## Preview branch

- Branch: `portfolio-build`
- Intended public address: https://ken4care.github.io
- Production status: **not published**. The default `main` branch has not been changed.

## What's included

- Responsive single-page portfolio with About, Areas of Focus, Selected Projects, Approach and Contact sections.
- Accessible mobile navigation, skip link, reduced-motion support and scroll-reveal enhancement.
- Project status labels that distinguish active development from completed work.
- Search/social metadata and responsive layout.
- No external runtime dependencies; Google Fonts are progressively enhanced and have system fallbacks.

## Hosting and backend notes

This repository is intended for GitHub Pages static hosting. The frontend is plain HTML, CSS and JavaScript so it can be served without a Node.js server. GitHub Pages does not run Next.js server components, API routes or server-side code.

No Supabase project credentials or backend services have been configured by this change. Do not put service-role keys, private API keys or other secrets in browser code. If authenticated editing, persistent contact submissions or privileged actions are added later, use a backend/Edge Function and enforce authorization and row-level security server-side.

## Original site preserved

The previous Infinity AI Studio homepage has been preserved unchanged at:

`archive/infinity-ai-studio/index.html`

The historical `.github/workflows/iindex.html` file was not modified as part of this phase.

## Local preview

Open `index.html` directly in a browser, or run a local static server from the repository root:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Next steps before production

1. Review the portfolio content, project descriptions and status labels.
2. Confirm any preferred contact email or social links before adding them.
3. Verify GitHub Pages source/Actions configuration.
4. Approve a separate production change to `main` only after review.
