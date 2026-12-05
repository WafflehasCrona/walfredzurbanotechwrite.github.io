# Walfred Wayne Zurbano — E-Portfolio

ENG 220 e-portfolio, built as a plain HTML/CSS static site (no build step).

## Structure

```
index.html        About me (landing page) + contact
resume.html       Resume / CV (embedded PDF + download)
projects.html     Mechanism Description, Written Instructions, Instructional Video, Innovation Proposal
reflection.html   Overall AI reflection + per-assignment AI declarations
assets/
  style.css       All styling (colors are at the top in :root)
  img/            Photos and figures
  docs/           PDFs of each assignment and the CV
  video/          Instructional video (compressed MP4)
```

## Publishing on GitHub Pages

1. Create a new public repository (for example `walfredzurbano.github.io` or `eportfolio`).
2. Upload everything in this folder to the root of the repository (keep the `assets` folder structure).
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`
   (or `https://<your-username>.github.io/` if the repo is named `<your-username>.github.io`).

## Editing tips

- Swap the portrait: replace `assets/img/profile.jpg` (square image works best).
- Swap the hero background: replace `assets/img/hero.jpg`.
- Change the accent color: edit `--accent` in `assets/style.css`.
- Preview locally: open `index.html` in a browser, or run `python -m http.server` in this folder and visit http://localhost:8000.
