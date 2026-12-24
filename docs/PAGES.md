# Finn Gabaree page guide

Reviewed December 23, 2026. All 3 canonical pages in the [XML sitemap](https://finngabaree.com/sitemap.xml) returned HTTP 200. Their HTML matched the local build after trimming surrounding whitespace. This is a release snapshot. Search engines decide separately which pages to index.

[Site operations](SITE.md) · [Project overview](../README.md)

## Core pages

| Page and route | Purpose | Editing entry point |
| --- | --- | --- |
| [Finn Gabaree](https://finngabaree.com/)<br>`/` | Finn’s site introduces creative projects, technology, games, learning and exploration. | [`src/pages/index.astro`](../src/pages/index.astro) |
| [Privacy](https://finngabaree.com/privacy)<br>`/privacy` | Explains site data use, analytics choices and the privacy contact. | [`src/pages/privacy.astro`](../src/pages/privacy.astro) |
| [Sitemap](https://finngabaree.com/sitemap)<br>`/sitemap` | Lists public pages and images so visitors can navigate without search. | [`src/pages/sitemap.astro`](../src/pages/sitemap.astro) |

## Other responses

The [404 template](../src/pages/404.astro) helps visitors recover from broken links. It stays outside the sitemap.
