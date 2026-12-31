# Rune Lauritzen pitch deck on GitHub Pages

**Live site:** https://runel89.github.io/pitch-deck/

Everything is inside `index.html`: styles, scripts, fonts, portrait and illustrations. No build step, package manager or external CDN is needed. It also works offline by double-clicking `index.html`.

## Files in this zip
- `index.html` — the presentation (place this at the repository root)
- `.nojekyll` — tells GitHub Pages to serve files directly without Jekyll processing
- `README.md` — these instructions

## Publish on GitHub Pages

1. Unzip this package so `index.html` sits at the root of your repository (not inside a subfolder).
2. Push the files to a GitHub repository. You can upload them directly in the GitHub web interface, or use git:

   ```bash
   git init
   git add index.html .nojekyll
   git commit -m "Add interview pitch deck"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```

3. In the GitHub repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Source: Deploy from a branch**.
5. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
6. GitHub shows your Pages URL once it is ready (usually within one or two minutes).

## Controls
- Arrow keys or touch swipe: previous / next slide
- Keys 1–4 or bottom tabs: jump to the four sections
- G: slide overview
- N: private speaker notes (hide before screen sharing; excluded from printing)
- F: fullscreen
- P or printer icon: export a 7-page PDF
- Download icon: save a clean standalone copy of the HTML
