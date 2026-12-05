# Jon Hillis personal website

Static website for https://jonhillis.com and https://jonhillis.com/angel/.

- `/`: current homepage, preserving its content, styling, portrait, and responsive layout.
- `/angel/`: angel investment portfolio, linked from the homepage.
- Local fonts, portrait, and logos; no JavaScript, dependencies, or build step.

## Editing

Homepage: `index.html` and `home.css`. Investment page: `angel/index.html`. Images and fonts: `assets/`.

GitHub Pages publishes the root of the `main` branch automatically.

## Domain

GitHub Pages serves `jonhillis.com` using the `CNAME` file. HTTPS is enabled, and `www.jonhillis.com` redirects to the main domain.

Namecheap DNS uses four apex A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`. The `www` CNAME points to `hillisj.github.io`. Other subdomains retain their existing DNS settings.

To update the site, edit the files and push to `main`. GitHub publishes automatically; no DNS changes are needed for content updates. Keep the domain registration renewed.

Company logos belong to their respective owners. Inconsolata is distributed under the SIL Open Font License; see `assets/Inconsolata-LICENSE.txt`.
