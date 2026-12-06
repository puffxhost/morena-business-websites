# Morena Business Websites

A reusable home for simple, mobile-friendly websites for Morena businesses. Each business gets a separate folder under `sites/` and a public URL.

## Live pages
- [Madhu Agency](sites/madhu-agency/) — electronics showroom, Morena

## Add another business
1. Create `sites/<business-slug>/index.html` (lowercase, hyphens; no spaces).
2. Add a card linking to `sites/<business-slug>/` in the root `index.html`.
3. Commit and push to `main`. GitHub Pages deploys the update automatically.

Example URL: `https://<github-username>.github.io/<repository>/sites/<business-slug>/`

## Publish
This repository uses GitHub Pages with the included Actions workflow. In the repository settings, set **Pages → Build and deployment → Source: GitHub Actions** once. After the first successful workflow, the root page and all business pages are live.

## Business info
Pages may contain publicly visible contact information. Verify phone, hours, address, claims and permission to use the details before sharing each demo with a business. The supplied Madhu Agency page uses its provided business listing details; timings and ratings can change.

