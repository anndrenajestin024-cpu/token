# Bloomingbird Real Estate — Presentation

A single-page, scroll-driven presentation for Bloomingbird Real Estate (Dubai):
_Property. Strategy. Legacy._ Twelve full-screen slides with cinematic reveals, an
interactive "eight pillars" wheel, animated milestone metrics, and a film-grain finish.

Pure **vanilla HTML / CSS / JavaScript** — no framework, no build step.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Deployable site — 108 KB shell; images load on demand from `images/` |
| `images/` | 27 optimized photo/logo assets referenced by `index.html` |
| `Bloomingbird_Presentation_single.html` | Standalone single-file build (all images inlined, ~7 MB) — for email/offline hand-off |

Deploy `index.html` + `images/`. The single-file version is a convenience copy only.

## Deploy to Vercel

No build is required — it's a static site.

**Option A — drag & drop**
1. Vercel → **Add New → Project**
2. Drag the folder containing `index.html` + `images/`
3. Framework Preset: **Other** · no build command · output = root
4. **Deploy** (Vercel serves `index.html` at `/` automatically)

**Option B — Git integration**
Connect this repo; Vercel detects the static site and deploys on push. No config needed.

**Option C — CLI**
```bash
vercel        # from the project root
```

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
Serve over HTTP (not `file://`) so the relative `images/` paths resolve.

## Features

- Sticky-track **parallax handoff** between slides (scale / blur / opacity)
- Per-slide **particle canvases** + Ken Burns background zoom
- **Role-based entrance reveals** — labels slide in from the left, headings settle with a
  blur, body copy blur-rises, pull-quotes zoom, contact rows cascade
- Interactive **eight-pillar service wheel** (auto-rotate + hover)
- **Count-up** milestone metrics · film-grain texture overlay
- Full **keyboard navigation**, dot nav, and progress rail

## Accessibility & performance

- `prefers-reduced-motion` fully supported (all reveals flatten to a calm fade)
- `<noscript>` fallback renders all content without JavaScript
- Decorative canvases are `aria-hidden`; all images carry `alt` text
- Fonts (EB Garamond, Josefin Sans) load from Google Fonts CDN at runtime

## Note on metadata

`canonical`, `og:url`, `og:image`, and `twitter:image` currently point at
`bloomingbirdrealestate.netlify.app`. This does **not** affect how the site renders — it only
affects Google indexing and social link-preview cards. Update these four tags (and provide one
hosted `og:image`, e.g. `/images/img_00.jpg`) to the final production domain when it's live.

## Contact

Bloomingbird Real Estate · Dubai, United Arab Emirates
Web: www.bloomingbirdrealestate.ae · Email: admin@bloomingbirdre.ae
