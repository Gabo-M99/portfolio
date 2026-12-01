# Gabo Moraes · Portfolio

A first-person dungeon crawler portfolio in a 4-shade handheld palette, shown on a 16:9 screen behind a CRT filter. Walk the dungeon to find three things: a shop that sells every job (hover one to see its picture), a mirror with the about, and a chest with the awards. "All works" and "About" in the header are shortcuts, and `#shop`, `#about`, `#awards` or `#<slug>` links open a view directly.

- `index.html` is the whole site: markup, styles and script in one file.
- Job content lives in the `JOBS` array inside `index.html`; about text and awards are `ABOUT` and `AWARDS`; the dungeon is the small `MAP` array, a crossroads with the shop ahead and the mirror and chest to each side (L shop, M mirror, C chest).
- Images load from Framer's CDN (`framerusercontent.com/images/<file>`) and films from Vimeo (`player.vimeo.com/video/<id>`).

Hosted with GitHub Pages from the `main` branch.
