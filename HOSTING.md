# Hosting your homepage (free, via GitHub Pages)

This folder is **ready to publish**: `index.html` + `amarnath-photo.png`.

## Option A — user site (cleanest URL): `https://amarnathreddy5950.github.io`
1. On GitHub, create a **new public repo named exactly**: `amarnathreddy5950.github.io`
2. Upload the two files in this folder (`index.html`, `amarnath-photo.png`) to the repo root
   (drag-and-drop in the GitHub web UI, or push with git).
3. Wait ~1 minute. Your site is live at: **https://amarnathreddy5950.github.io**
   (GitHub Pages serves `index.html` automatically for this repo name; no settings needed.)

## Option B — project site: `https://amarnathreddy5950.github.io/portfolio`
1. Create a public repo, e.g., `portfolio`, and upload the two files.
2. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `/root` → Save.
3. Live at: `https://amarnathreddy5950.github.io/portfolio`

## After it's live — close the last gaps (link everything)
Once you have the URL, update these so nothing says "coming soon":
1. **GitHub profile README** (`amarnathreddy5950/amarnathreddy5950`): change
   `Portfolio (coming soon)` to your real URL, e.g.
   `[Portfolio](https://amarnathreddy5950.github.io)`.
2. **Verdict repo** (optional): add the portfolio URL to the repo's "Website" field
   (repo home → the gear next to About) and/or the README.
3. **LinkedIn**: add the portfolio URL to your profile's "Website"/"Contact info".

## Notes
- The site loads Three.js from a CDN, so the 3D hero needs an internet connection
  (fine for a hosted site). Everything else is self-contained.
- Keep `index.html` and `amarnath-photo.png` together at the repo root (the photo is
  referenced by relative path).
- Do NOT upload `hero-playground.html` (that's the local sandbox) — it's intentionally
  not in this folder.
