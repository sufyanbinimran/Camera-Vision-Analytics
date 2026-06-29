# Camera Vision Analytics — animated story

A single, self-contained scrollytelling page that walks a viewer through the 8-beat
story: a shopper sees a long queue and leaves → how the system detects, maps, matches,
measures, and alerts → the queue dissolves before it shows.

- **One file, zero dependencies.** Everything (SVG art, CSS animations, JS) lives in
  `index.html`. No build step, no fonts or libraries to fetch.
- **Scroll to play.** Each scene animates as it enters view. A side rail (desktop) shows
  progress; on mobile, just scroll.
- **Accessible.** Respects `prefers-reduced-motion` (motion is skipped, end-states shown),
  keyboard-focusable nav, and `role="img"` labels on each illustration.

## Preview locally
Just open `index.html` in any browser (double-click it), or:
```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish on GitHub Pages
1. Create a repo and add `index.html` at its root, then push.
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick `main` and `/ (root)`, Save.
3. Wait ~1 minute — your story is live at
   `https://<your-username>.github.io/<repo-name>/`.

## Tweaks you might want
- **Numbers/copy:** the stats (`47%`, `12%`, `3:10`, `04:30`, `9 people`) are plain text /
  `data-*` attributes in the scene markup — edit in place.
- **Brand color:** change `--accent`, `--b1`, `--b2` in the `:root` block at the top.
- **Swap a font:** drop a `<link>` to your brand font in `<head>` and set it on `--sans`.
