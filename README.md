# Louis Jefferson — Portfolio

Personal site for Louis Jefferson, Gold Coast, Australia. Two static sites (plain HTML/CSS/JS,
no build step), hosted on GitHub Pages at **[louisjefferson.com](https://louisjefferson.com)**.

| Path | What it is |
| --- | --- |
| `/` | Tools and AI portfolio: case studies for Ignite Travel Group, Ahipara Luxury Travel and after-hours builds |
| `/video/` | Film portfolio: videographer and editor work, stills and clients |

## Tools and AI portfolio (root)
Google-style layout: white and soft grey rounded surfaces, Google Sans Flex, blue pill buttons.
Every case ends with a "How it got here" timeline and a "What I learned" block.

- `index.html` — the whole page. Carries `<meta name="robots" content="noindex">`, so search engines
  don't list it for now. Delete that line (here and in `book/index.html`) to let it show up in search.
- `img/` — screens and stills (webp); `img/og.jpg` is the social share card
- `media/` — lockup clips, the Compass Guides film, its stills and the voice-over sample
- `book/` — the By Sea and Air page-turner (`book/pages/p120–p133.jpg`, page-flip from jsDelivr)
- `favicon.ico`, `apple-touch-icon.png` — tab and home-screen icons (blue LJ circle)
- `404.html` — the page-not-found screen GitHub Pages shows for any missing path, linking to both portfolios

The master copy is the Claude artifact "Louis Jefferson portfolio"; copy changes from there.

## Film portfolio (`video/`)
Bone paper, big quiet type, edge-to-edge picture. Newsreader (display) + Schibsted Grotesk
(everything else), no accent colour — the photography carries all of it. ~250 words on the
whole page. Play affordance is a cursor-following disc on pointer devices, a small pill on touch.

`video/index.html` is the whole site: hero → clients → work → stills → Ahipara → about → contact.

- `video/assets/thumbs/` — film stills / covers
- `video/assets/thumbs/explorations/` — layered cover for the lead film: `deck-*.webp` is the photo,
  `deck-fg-*.webp` is a cutout of the ship's superstructure (Higgsfield background removal, with the
  mast's string lights patched in from a sky key). The title is live HTML between the two, so the mast
  and radomes pass in front of the letters. All three layers share the photo's 3:2 box (`.layers`).
- `video/assets/gallery/web/` — optimized stills for the mosaic (camera originals in
  `video/assets/gallery/` are gitignored)
- `video/assets/case/` — Ahipara screenshots
- `video/assets/logos/` — client marks, rendered as single-ink silhouettes via `filter: brightness(0)`
- `video/assets/og-image.jpg` — social share card
- `video/favicon.ico`, `video/apple-touch-icon.png` — the film site's own icons (serif LJ, ink on bone)

### Stubs waiting on assets
- `#shortform` — hidden vertical/reels section. Drop `reel-01..04.mp4` into `video/assets/shortform/`
  and remove the `hidden` attribute. Clips use `data-src`, so nothing is fetched while it's off.
- A 7th film (BVOD & DRTV) — see the comment at the end of the work section.
- Instagram / Vimeo — see the comment in the contact footer.

## Incoming
`incoming/` is git-ignored — drop camera originals there to be processed; nothing in it ships.

## Deploy
Commit and `git push origin main`; GitHub Pages rebuilds automatically.

## Local preview
```
python -m http.server 8777
```
Then open http://localhost:8777/ and http://localhost:8777/video/.
