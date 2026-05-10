# Khayat App — Marketing Website

This folder is the source for the Khayat App website, served via GitHub Pages.

## Enable GitHub Pages

After this branch is merged to `main`:

1. Go to **Settings → Pages** in the GitHub repo.
2. Under **Build and deployment**, set:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` and folder `/docs`.
3. Click **Save**. After ~1 minute the site is live at:
   - `https://ahmadgul12.github.io/khayat_app/`

## Editing the site

The site is plain HTML / CSS / JS — no build step.

| File | What lives there |
| --- | --- |
| `index.html` | English homepage |
| `ps/index.html` | Pashto homepage (پښتو, RTL) |
| `fa/index.html` | Dari homepage (دری, RTL) |
| `styles.css` | All styles, including a `[dir="rtl"]` block for Pashto/Dari |
| `script.js`  | Mobile-nav toggle + footer year |
| `assets/`    | App icon, Google logo, Play Store QR |

The three pages share `styles.css` and `script.js` — translations only touch
`index.html` content. A language switcher (EN / پښتو / دری) appears in the
navbar of every page.

To preview locally, just open `docs/index.html` in a browser, or run any static
server from this folder, e.g.:

```bash
cd docs
python3 -m http.server 8000
# open http://localhost:8000
```

## Updating download links

- **Google Play** — `index.html`, search for `play.google.com`
- **App Store** — search for `apps.apple.com` (currently a placeholder ID)
- **Windows** — search for `releases`. Currently points to
  `https://github.com/ahmadgul12/khayat_app/releases`. Once you publish a
  Windows installer there, the link works automatically.

## Custom domain (optional)

To use a custom domain, create `docs/CNAME` containing the domain (e.g.
`khayatapp.com`) and configure DNS as described in
[GitHub's docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
