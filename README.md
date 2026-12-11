# Ephraim Fayez — portfolio

Single-file bilingual (EN/AR) portfolio site. `index.html` is the whole page; `assets/` holds the project images and the favicon. No build step, no dependencies.

## Publish to GitHub Pages

1. Create the repository (name still to be confirmed with Ephraim).
2. Push this folder's contents to the default branch.
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site appears at `https://<user>.github.io/<repo>/`.

## One setting at deploy time

At the top of the script in `index.html`:

    var SITE_URL="";

Set it to the published URL, e.g. `"https://ephraimfayez.github.io/portfolio/"`. That reveals the "Portfolio: <url>" line under the contact buttons, in both languages. Left empty, the line stays hidden.

Also fill, once the URL is known: `<link rel="canonical">`, `og:url`, `og:image` (point it at a 1200×630 crop of a project image).

## Not yet decided

- `LINKS.github` in `index.html` is empty, so the GitHub button does not render. Leave empty unless a profile URL is confirmed.
- Three card filenames from the original file had no matching project and were removed: `boho`, `it-mark`, `noor-ashraq`.
