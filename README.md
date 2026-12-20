# Portfolio site

A single-page portfolio built with plain HTML and CSS. There is no build step.

## Edit

- `index.html` holds all the text. Each section starts with an `<!-- EDIT: ... -->` comment.
- `styles.css` holds the look. Colours and fonts are the variables at the top of the file.
- To add a résumé, put `resume.pdf` next to `index.html`.

## Preview

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a public repository named `<username>.github.io` on the GitHub account whose username matches.
2. Push this folder to its `main` branch.
3. In the repository, open Settings, then Pages, and set the source to "Deploy from a branch", branch `main`, folder `/ (root)`.

The site appears at `https://<username>.github.io` a minute or two later.
