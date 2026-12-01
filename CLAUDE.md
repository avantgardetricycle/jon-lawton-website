# Jon Lawton website

Musician site for Jon Lawton (jonlawton.net). Prefer small content, copy, and styling edits. Match the existing voice, typography, and layout.

`index.html` is the homepage (~4MB because images and videos are inlined as base64). `about.html` is the long-form About page. `contact.html` is booking and press contact. `music.html` is the catalog, videos, and liner-notes page. `shows.html` is the dates and recent-stops page. Edit surgically. Do not rewrite whole files.

New images go in `images/` (photos Jon sends through Tend land in `images/uploads/`). Reference them by path; never inline new media as base64. Never create a top-level `public/` folder: Vercel would then serve only that folder.

## Locked-in look

Do not casually revert these. They are the current client defaults on `<html>`:

- Font: Editorial (`data-font="editorial"`) — Bodoni Moda / Oswald / Lora
- Palette: Weathered (`data-palette="weathered"`)
- Video: right column YouTube embed (`data-video="right"`)
- Name: below the logo (`data-name-position="below"`)
- Hero accent: pale white + bold on “makes tradition come alive”
- Divider: gold elongated diamonds (locked)
- Logo: `.brand-mark` is cropped toward square (78×145, mobile 58×108)

Font, palette, video-position, accent, and divider dropdowns were removed on purpose.

## Page structure

1. Sticky `.controls-bar` — logo plus nav: Music (`music.html`), Shows (`shows.html`), About (`about.html`), Contact (`contact.html`)
2. `.hero` (`#top`) — concise headline + YouTube on the right
3. `.section-seam`
4. `.quote-strip` — John Hammond
5. `.section-seam`
6. `#release` — *Midnight with the Light On*
7. `.section-seam`
8. `#bio.bio-section` — cream full-bleed bio
9. `.section-seam`
10. `#shows` then `footer` (`#contact`)

Seam SVGs are injected by JS into empty `.section-seam` divs. Shapes live in the `shapes` map near the bottom of `index.html`. Colors are CSS variables (`--seam-bright` / `--seam-mid` / `--seam-dark`).

Body copy uses the full/verbose version. Hero extra phrases stay hidden (`.hero .verbose-only`). Hero CTAs are “Hear his latest release” and “Shows”.

Copy voice is first-person-adjacent, warm, and specific. Keep “6- and 12-string” as written.

## Do not

- Touch `vercel.json`, `.github/workflows`, secrets, or anything outside this site’s own files
- Expand this file — it is reread every Claude turn
- Dump or re-encode the base64 media
