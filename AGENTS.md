# Project Guide for AI Agents

## What this is
A static marketing site for **Fitzwilliam Therapy Rooms** — consulting rooms to rent at 7 Fitzwilliam Street Upper, Dublin 2. It is a client site (remote owner: `MollyFitz123`), so make conservative, minimal changes.

## Stack
- Plain HTML: a single `index.html` with inline `<style>` and a small inline `<script>`.
- Static assets: photos in `images/` (JPG).
- SEO files: `sitemap.xml` and `robots.txt`.
- No build step, no package manager, no framework, no tests, no CI.
- One external dependency: Google Fonts (Lato) loaded via `<link>`.

## Preview locally
Open `index.html` directly in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

A local server is preferable so relative image paths resolve consistently.

## Structure
```
index.html      # the entire page (markup, styles, form script)
images/         # room.jpg, couch.jpg, chairs.jpg, desk.jpg, waiting.jpg, door.jpg, street.jpg
robots.txt      # allows all crawlers, points to sitemap.xml
sitemap.xml     # single URL for https://fitzwilliamtherapyrooms.ie/
```

## Conventions
- SEO is handled in `index.html` via canonical link, Open Graph/Twitter tags, and `LocalBusiness` JSON-LD.
- Absolute URLs use the production domain `https://fitzwilliamtherapyrooms.ie/`. Keep `index.html`, `sitemap.xml`, and `robots.txt` consistent if the domain ever changes.
- Business details (address, phones, email, rates, opening hours) appear both in visible content and in JSON-LD. Update both together.
- Images are referenced with relative paths like `images/room.jpg`.

## Gotchas (verified)
- The contact form has no backend: its script builds a `mailto:` link and opens the visitor's email app. Do not assume server-side handling.
- The form script reads `form.first`, `form.last`, `form.email`, etc. by name; renaming inputs breaks it.
- Images are full-size JPGs (roughly 68–256 KB each) with no `srcset`/responsive variants.
- `sitemap.xml` has a hardcoded `lastmod`; update it when page content changes materially.
- There is no `.github/`, README, or deploy config in the repo.
