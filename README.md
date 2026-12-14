# riotpet.com landing page

The "coming soon" page for Riot Pet, a street-culture pet accessories brand: collars, tags, bandanas and apparel. It's a single static HTML page with no build step, served by GitHub Pages at https://riotpet.com.

The full store will launch on Shopify later, with riotpet.com as its primary domain. When that happens, this repo is retired. See "Before the Shopify move" in [todo.md](todo.md).

## Preview locally

```bash
python3 -m http.server 8001 --bind 127.0.0.1
```

Run it from the repo root, then open http://127.0.0.1:8001/. You need a server rather than opening the file directly, because icon and manifest paths are root-relative (`/favicon.ico`).

## Deploy

Push to `main`. GitHub Pages publishes the repo root. The custom domain is set by `CNAME` (`riotpet.com`, apex), and `www` redirects to the apex.

DNS is at GoDaddy and email runs on Google Workspace; don't change the MX, SPF, DKIM or DMARC records as part of site work. `_config.yml` keeps internal notes (`todo.md`, this README) out of the published site, so add any new notes file to its `exclude` list.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page: markup, inline CSS and JS, meta tags, Organization JSON-LD |
| `robots.txt`, `sitemap.xml` | Crawl rules and the one-URL sitemap. Update `<lastmod>` when page content changes |
| `favicon.svg` | Source brand mark: an "R" drawn as a path, so it doesn't depend on a font |
| `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Generated from `favicon.svg` (see below) |
| `site.webmanifest` | Web app manifest: name, colours, icons |
| `bg-texture.jpg` | Page background texture, tiled from the top centre over `#0a0a0a` |
| `og-image.jpeg` | 1200×630 social share image used by `og:image` and `twitter:image` |
| `og-image.svg`, `favicon.png` | Older source art, no longer linked from the page |
| `CNAME` | GitHub Pages custom domain |
| `_config.yml` | Excludes internal files from the Pages build |
| `todo.md` | Open setup tasks, placeholders to fill in, and DNS/redirect check results |

## Waitlist form

Signups go to Formcarry (`https://formcarry.com/s/kJx_psbYZGf`), and submissions appear in the Formcarry dashboard. To switch providers, change the form's `action` URL in `index.html`.

The form posts `email` (plus a `_gotcha` honeypot) with `Accept: application/json`. It shows the success message only on a 2xx response, and an error message otherwise. Formspree and Formcarry work as-is; Kit, Buttondown and Mailchimp may need a different field name.

## Placeholders

Search `index.html` for `TODO` before publishing. Each placeholder is listed in [todo.md](todo.md) under "Placeholders to fill in the code".

- `TODO_INSTAGRAM_URL`, `TODO_TIKTOK_URL`, `TODO_FACEBOOK_URL`: the `sameAs` social profiles in the JSON-LD block. Replace them or delete them before publishing.
- `FATHOM_SITE_ID_TODO`: in the commented-out analytics block in `<head>`. Google Analytics (`G-JEEXJBQC89`) is live separately.

## Regenerating the icons

You need `rsvg-convert` (`brew install librsvg`).

```bash
rsvg-convert -w 180 -h 180 favicon.svg -o apple-touch-icon.png
rsvg-convert -w 192 -h 192 favicon.svg -o icon-192.png
rsvg-convert -w 512 -h 512 favicon.svg -o icon-512.png
```

`favicon.ico` bundles 16, 32 and 48 px PNGs rendered the same way. Any ICO tool works, for example ImageMagick: `magick favicon.svg -define icon:auto-resize=48,32,16 favicon.ico`.

## SEO checklist when editing the page

- Keep the `<title>` under 60 characters and the meta description at 140–160. Both should match the visible copy.
- Keep `<link rel="canonical" href="https://riotpet.com/">`.
- If you change the JSON-LD, check that it still parses, e.g. with Google's Rich Results Test.
