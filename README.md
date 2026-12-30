# Yuyang Wang — Personal Homepage

A local, single-page academic/personal homepage built with a Minimal Mistakes-style theme:
sticky sidebar, anchor navigation, research entries, and a responsive layout.

Chinese editing guide for future updates: [EDITING.md](EDITING.md).
Deployment guide for `robotunl.github.io`: [DEPLOY.md](DEPLOY.md).

## Preview locally

From this folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Before publishing

1. The profile photo and all favicon/app icons are generated from the supplied photo as a
   circular crop.
2. Research is intentionally text-only; no project images are used.

## Files

- `index.html` — all page content
- `assets/css/main.css` — theme styling
- `assets/css/custom.css` — additions for internships, research, and competitions
- `assets/js/main.min.js` — responsive navigation and smooth scrolling
- `assets/icons/` — Zhihu and NetEase Cloud Music brand icons
- `images/` — avatar, favicons, and manifest

No analytics, tracker, Google Scholar widget, or external account data has been included.
