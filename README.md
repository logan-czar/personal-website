# Logan Czarnecki — personal website

A small, no-build static website: plain HTML, CSS, and a little JavaScript.
No dependencies, no build step. Just open the files or serve the folder.

## Structure

```
index.html      About — intro, resume download, CV dropdown (the landing page)
projects.html   Projects — one card per project
cat.html        Cat — photo gallery
contact.html    Contact — Venmo, email, GitHub, LinkedIn
styles.css      All styling (edit the CSS variables at the top to re-theme)
script.js       Mobile nav toggle, CV dropdown, cat gallery lightbox
assets/         resume.pdf (the download button links to it)
images/         favicon + site images
images/cat/     your cat photos go here
images/projects/  2:1 banner for each project card
```

## Run it locally

Open `index.html` directly in a browser, or serve the folder so links behave
exactly like in production:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Things to fill in

- **Resume** — it lives in two places: `assets/resume.pdf` and the CV section of `index.html`.
  Update both together.
- **About text** — in `index.html`, replace the `TODO` bio paragraph.
- **Cat photos** — drop images into `images/cat/` named `cat1.jpg`, `cat2.jpg`, … (up to
  `cat6.jpg` are wired up). To add more, copy a `<figure>` line in `cat.html`. Missing
  images are hidden automatically, and an empty-state shows if there are none.

## Adding a project

Add a 1600x800 banner to `images/projects/`, then copy a `.project-card` block in `projects.html`.
Use an `<a>` when the project has a link and a `<div>` when it doesn't yet.

## After changing `styles.css` or `script.js`

Raise the number in `styles.css?v=2` and `script.js?v=2` on all four pages. Browsers and Cloudflare keep the
old files for up to four hours, so without a new number visitors get new pages with old styling.

## Notes

- The nav and footer are intentionally duplicated in each page (no build step to share them).
  If you change one, update all four pages.
- Dark mode follows the visitor's system setting automatically (`prefers-color-scheme`).

## Deploy (GitHub Pages)

This is a static site, so GitHub Pages works with zero config: in the repo on GitHub, go to
**Settings → Pages**, set the source to the `main` branch and the root (`/`) folder, and save.
The site publishes at `https://logan-czar.github.io/personal-website/`.
