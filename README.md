# Sakib's portfolio

A static portfolio for [skb-hssn.github.io](https://skb-hssn.github.io), built with HTML and CSS. No dependencies or build step are required.

## Local development

From the repository root, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000>. Refresh the browser after editing files. Press `Ctrl+C` to stop the server.

## Files

- `index.html` — page content, navigation, and metadata.
- `assets/css/style.css` — responsive layout and visual styles.
- `assets/favicon.svg` — site icon.
- `.nojekyll` — tells GitHub Pages to serve the static files directly.

## Personalize

Edit the introduction and replace the projects placeholder in `index.html` with your work. Update the page title, description, and social links when adding your details.

## GitHub Pages

The site is structured to publish directly from the repository root. In the repository's **Settings → Pages**, use **Deploy from a branch**, select the branch containing these files, and select **/ (root)**. No GitHub Actions workflow or generated output is needed.

Changes become public after they are committed and pushed to the branch configured for GitHub Pages.
