# Jon Hillis personal website

Preview for migrating jonhillis.com from Carrd to GitHub Pages.

- `/`: current homepage, preserving its content, styling, portrait, and responsive layout.
- `/angel/`: angel investment portfolio, linked from the homepage.
- Local fonts, portrait, and logos; no JavaScript, dependencies, or build step.

## Editing

Homepage: `index.html` and `home.css`. Investment page: `angel/index.html`. Images and fonts: `assets/`.

GitHub Pages publishes the root of the `main` branch automatically.

## Before domain cutover

Review the preview. Remove the `noindex` meta tag from both HTML files, add `jonhillis.com` as the Pages custom domain, update DNS, and verify HTTPS. DNS has not been changed during preview preparation.

Company logos belong to their respective owners. Inconsolata is distributed under the SIL Open Font License; see `assets/Inconsolata-LICENSE.txt`.
