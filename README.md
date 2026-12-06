# Upcoming Movies Hub

Static movie updates website — no APIs, no backend, no build step. Open `index.html` in a browser, or serve the folder with any static host.

## Files
- `index.html` — homepage (Latest updates, Now Showing, Upcoming, Also coming soon)
- `hollywood.html`, `bollywood.html`, `punjabi.html`, `upcoming.html`, `now-showing.html` — category pages
- 11 movie pages: `avengers-doomsday.html`, `dune-part-three.html`, `jumanji-open-world.html`, `the-beekeeper-2.html`, `children-of-blood-and-bone.html`, `king.html`, `golmaal-5.html`, `love-and-war.html`, `saintali.html`, `gursheed-mohamad-singh.html`, `sanjog.html`
- `about.html`, `contact.html`, `privacy.html` (AdSense-ready privacy policy)
- `style.css`, `sitemap.xml`, `robots.txt`
- `images/` — 11 posters + `images/cast/` — 28 cast photos (downloaded locally, not hotlinked)

## How to update the site
1. Edit `build_site.py` (in the build folder, not deployed) — site name, base URL and all movie data live at the top of that file. Change the name in ONE place (`SITE_NAME`).
2. Run `python3 build_site.py` to regenerate every page.
3. Deploy the whole folder.

## Deploy (GitHub Pages)
1. Create a public GitHub repo (e.g. `upcoming-movies-hub`).
2. Upload ALL files in this folder to the repo root.
3. Settings → Pages → Source: Deploy from a branch → `main`, folder `/ (root)`.
4. The site will be live at `https://<username>.github.io/upcoming-movies-hub/`.
5. **Important:** if that URL is not `https://ali2827ab-blip.github.io/upcoming-movies-hub`, update `SITE_URL` at the top of `build_site.py`, re-run it, and re-upload — the sitemap, canonical links, Open Graph images and JSON-LD all use it.
6. Google Search Console: add the property, verify ownership (HTML file method), submit `https://ali2827ab-blip.github.io/upcoming-movies-hub/sitemap.xml`.
7. AdSense: apply only after the site has real traffic and more content; do not promise any approval timeline.

## Image credits
- Posters for Avengers: Doomsday, Dune: Part Three, Jumanji: Open World, The Beekeeper 2, Children of Blood and Bone and King: theatrical release posters from Wikipedia (fair use, editorial).
- Golmaal 5 poster: SensCritique. Love & War image: Filmibeat. Saintali + Gursheed Mohamad Singh posters: District.in. Sanjog poster: BookMyShow.
- Cast photos: Wikimedia Commons (where available; other cast members are shown with initials).
- All story summaries and reviews are written in original words for this site. Facts are sourced from Wikipedia / trade press and linked from each movie page.
