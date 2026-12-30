# Snappy Slicer website

The landing page for Snappy Slicer: a single static page with no build step and no dependencies.

## Files

- `index.html` — page content
- `styles.css` — styles and responsive layout
- `script.js` — mobile menu and header border on scroll
- `assets/logo.svg` — Snappy Slicer logo

## Preview locally

Open `index.html` in a browser, or run:

```bash
python -m http.server 5173 --bind 127.0.0.1
```

Then open http://127.0.0.1:5173/.

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then click **Save**.
5. The site goes live at `https://reworksstudios.github.io/SnappySlicer/` after a short wait.

## Links

The GitHub and download buttons point to `https://github.com/ReworksStudios/SnappySlicer` and its releases page. Releases appear there after you publish a release with the installers.
