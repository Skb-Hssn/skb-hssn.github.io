# Sakib's portfolio

A static portfolio for [skb-hssn.github.io](https://skb-hssn.github.io), built with HTML and CSS. A small Python script assembles the page from HTML partials. No third-party dependencies or browser JavaScript are required.

## Local development

With Python 3.9 or newer, build the HTML and start a local server from the repository root:

```sh
python3 scripts/build.py
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000>. After editing HTML source files, rerun `python3 scripts/build.py` and refresh the browser. CSS changes only need a refresh. Press `Ctrl+C` to stop the server.

## Files

- `src/index.html` — page metadata, layout, and section order.
- `src/components/` — shared header and footer markup.
- `src/sections/` — introduction, about, experience, awards, achievements, research, and contact markup, each in its own file.
- `scripts/build.py` — assembles the HTML partials into the root page.
- `index.html` — generated page served by GitHub Pages; edit its source files instead.
- `assets/css/style.css` — stylesheet entry point importing the style modules.
- `assets/css/base.css` — theme variables, resets, and typography.
- `assets/css/layout.css` — page shell, header, navigation, and footer.
- `assets/css/components.css` — shared cards, labels, and section headings.
- `assets/css/sections/` — section-specific styles and their responsive rules.
- `assets/favicon.svg` — site icon.
- `.nojekyll` — tells GitHub Pages to serve the static files directly.

## Personalize

The page includes About, Work experience, Awards, Achievements, Research, and Contacts. Content is intentionally placeholder text until personal details are available.

- Edit `src/sections/intro.html` and `src/sections/about.html` for the introduction and biography. Optionally replace the monogram with a portrait.
- Fill in `src/sections/experience.html` with an organization, role, dates, and description. Duplicate the article for more roles.
- Replace or duplicate the articles in `awards.html`, `achievements.html`, and `research.html` under `src/sections/`.
- In `src/sections/contact.html`, GitHub is linked to `Skb-Hssn`. Email and LinkedIn are inactive text placeholders; replace them with real links using the examples in the HTML comment.
- Update the page title and description in `src/index.html`.

The template uses `<!-- include: sections/about.html -->` directives. Include paths are relative to `src/`; the build expands them before deployment. To add a section, create its partial and add an include in `src/index.html`. Add its stylesheet to the imports in `assets/css/style.css`.

The layout uses system fonts, inline SVG icons, and local assets, with no external font or script requests.

## GitHub Pages

Run `python3 scripts/build.py` and commit the generated `index.html` together with your source changes. GitHub Pages serves the built page directly; it does not run the Python script.

Check that the generated page is current before committing:

```sh
python3 scripts/build.py --check
```

In the repository's **Settings → Pages**, use **Deploy from a branch**, select the branch containing these files, and select **/ (root)**. No GitHub Actions workflow is needed.

Changes become public after they are committed and pushed to the branch configured for GitHub Pages.
