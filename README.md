# Sales Tax Solutions website

Static site for https://salestaxsolutions.com, deployed by Netlify from the `main` branch of this repository.

## URL format

Every page lives in its own folder as `index.html`, so URLs have no `www` and no `.html`:

| File | URL |
| --- | --- |
| `index.html` | `/` |
| `pages/services/index.html` | `/pages/services/` |
| `pages/blog/cdtfa-audit-notice/index.html` | `/pages/blog/cdtfa-audit-notice/` |

Old `.html` addresses and `www.` addresses are 301-redirected in `netlify.toml`.

## Adding a page

1. Create `pages/<section>/<new-page>/index.html` (copy an existing page in the same section as a starting point).
2. Set its `<link rel="canonical">` and `og:url` to `https://salestaxsolutions.com/pages/<section>/<new-page>/`.
3. Link to it with `/pages/<section>/<new-page>/` (trailing slash, no `.html`).
4. Add it to `sitemap.xml`.

## Shared pieces

- `js/layout.js`: navigation menu and footer used on every page (phone, hours, menus).
- `css/style.css`: all styles.
- `netlify.toml`: redirects and security/cache headers.
- `robots.txt` and `sitemap.xml`: search engine files.
