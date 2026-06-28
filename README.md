# glyphs

socius labs — **Glyphs**. Turn text into the socius visual language, a script built entirely from socius patterns (the rounded strokes and arcs in our logo).

- **Identicon** — your name becomes a single, one-way mark: a signature.
- **Encrypted message** — a sentence is encoded across three circuit-strip pieces that read back only when you hold all three.

## Structure

A single self-contained `index.html` — all logic is inline; three.js, JSZip, js-clipper and earcut load from CDN. **No build step.** The only local asset is `assets/sociuslabs_logo.png`.

## Deploy

GitHub Pages → Settings → Pages → deploy from `main` / root.
Live at https://socius-org.github.io/glyphs/
