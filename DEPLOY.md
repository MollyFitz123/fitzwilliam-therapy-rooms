# Deployment

**Hosting: TBD — confirm with the owner.**

This repository contains no README, CI workflow, `.github/` directory, CNAME file, or other hosting configuration. The only host-related clue is the custom domain `fitzwilliamtherapyrooms.ie` referenced in `index.html`, `sitemap.xml`, and `robots.txt`. The provider (and how files reach the web root) is not documented here, so do not assume one.

## What is known
- This is a fully static site with no build step. The deployable output is the repository contents as-is.
- Files that must be published:
  - `index.html`
  - `images/` (all seven JPGs, referenced by relative path)
  - `robots.txt`
  - `sitemap.xml`
- The site expects to be served at the domain root, because asset paths are relative (`images/room.jpg`) and canonical/OG URLs point to `https://fitzwilliamtherapyrooms.ie/`.

## Deploying to a static host / web root
1. Obtain access details from the owner (provider, credentials, and target directory or branch).
2. Upload `index.html`, the `images/` folder, `robots.txt`, and `sitemap.xml` to the web root, preserving the `images/` directory structure.
3. Ensure the site is served over HTTPS at `https://fitzwilliamtherapyrooms.ie/`.
4. Verify after upload:
   - `https://fitzwilliamtherapyrooms.ie/` loads and images render.
   - `https://fitzwilliamtherapyrooms.ie/robots.txt` is reachable.
   - `https://fitzwilliamtherapyrooms.ie/sitemap.xml` is reachable.
5. If the domain or URL structure changes, update the absolute URLs in `index.html`, `sitemap.xml`, and `robots.txt`, then update `sitemap.xml` `lastmod`.

## Repository / push access
The `origin` remote is `https://github.com/MollyFitz123/fitzwilliam-therapy-rooms.git`, owned by the client. Contributors without write access should leave commits local and ask the owner to push; do not force-push.

## Open items (TBD)
- Hosting provider and deployment method.
- Whether deployment is automatic from `main` or a manual upload.
- DNS/domain management ownership.
