# Genetics Garden website

Pages: `index.html` (home), `play.html`, `concept.html`, `articles.html`, `contact.html`.
The game lives in `game/index.html` (your original file, unchanged).

## Put it on GitHub Pages
1. Upload everything in this folder to the root of a GitHub repo (keep the folder structure).
2. Repo Settings > Pages > Deploy from branch > `main` / root.
3. Your site will be at `https://<username>.github.io/<repo>/`.

## Contact form (2 minutes)
GitHub Pages can't receive form submissions by itself.
- Free option: make a form at formspree.io, then in `contact.html` replace `YOUR_FORM_ID` in the form `action` with your form ID.
- Until then, Submit opens an email draft. Set your address in `contact.html` (`CONTACT_EMAIL`).

## Editing
- Colours and fonts: top of `style.css`.
- Articles: edit the list in `articles.html` (each `<article class="ac">`).
- Sprites: `assets/` (small PNGs, shown with `image-rendering: pixelated`).
