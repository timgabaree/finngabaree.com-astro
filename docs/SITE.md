# Finn Gabaree · Design and operations

[Overview](../README.md) · [Page guide](PAGES.md) · [Release workflow](../WEBSITE-WORKFLOW/00-START-HERE.md)

## What a visitor needs

Finn’s site introduces creative projects, technology, games, learning and exploration. The three-page design gives readers a quick introduction and a direct route to privacy information.

Shared site data keeps the homepage description and preview image aligned. Review future photos, anecdotes and project links for privacy before adding them. Use the existing consent controls and avoid collecting personal details through new interactions.

### Adding a project without losing the way back

Start with the [homepage](../src/pages/index.astro) and [site data](../src/data/site.json). If a project later needs a full page, give it a descriptive title and link it from both home and the human sitemap. Keep the privacy page easy to find. A sitemap entry alone would leave a visitor dependent on a search engine to reach the project.

## How it works

[The Worker](../worker/index.ts) normalizes production host and protocol and keeps staging behind authentication. Error responses carry a noindex instruction. The [robots endpoint](../src/pages/robots.txt.ts) advertises the XML feed. The [sitemap generator](../src/pages/sitemap.xml.ts) lists the canonical routes and an image reference. These serve different audiences from the HTML site map, which a person can browse.

Use the pinned Node version and run `npm run site:check`. Exercise the homepage, privacy controls and sitemap on a narrow screen. Verify that a missing URL returns a 404 and that redirects land on the canonical HTTPS hostname. After a release, `npm run site:verify` checks production and runs the [IndexNow comparison](../WEBSITE-WORKFLOW/indexnow.mjs). The verified snapshot lets later notifications focus on changed URLs. There is no client intake or agent service in this project.

### Testing the privacy boundary

On the first visit, inspect network requests before making an analytics choice. Decline analytics, reload and verify that the decision persists. Then test opt-in and withdrawal on a clean profile. A passing markup test confirms the controls exist. Only the browser exercise checks the sequence of requests a visitor actually experiences.

### Focused verification

Check consent UI and Worker behavior. Run from the project root with the pinned Node version and dependencies installed.

```sh
node --test tests/privacy-ui.test.mjs tests/worker.test.mjs
```

## What the checks establish

On December 23, 2026, all 3 entries in [the live sitemap](https://finngabaree.com/sitemap.xml) returned 200 without following redirects. Canonical URLs matched and the HTML matched the local output after trimming surrounding whitespace. This check covers the page response. It cannot establish ranking, inbox delivery or whether an assistant will cite a page.

When a page changes, update [the page guide](PAGES.md), its inbound links, metadata and sitemap together. Verify publication before notifying search engines. Compare sitemap processing with individual URL inspection. Keep historical results dated and record any exceptions separately.

## Dependency security

Astro 7.5.3 includes fixes for [dynamic tag handling](https://github.com/advisories/GHSA-mh32-jxcr-mh9f) and [Node image paths](https://github.com/advisories/GHSA-r3h5-4585-7x3w). Overrides within SVGO keep its CSS selector dependencies on patched versions. Reassess these pins when upgrading SVGO. Verify with `npm ci --ignore-scripts`, `npm audit`, `node --test tests/svg-security.test.mjs` and the production build before release.
