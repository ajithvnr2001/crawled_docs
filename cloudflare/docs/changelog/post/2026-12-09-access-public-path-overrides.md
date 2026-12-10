---
url: https://developers.cloudflare.com/changelog/post/2026-12-09-access-public-path-overrides/
title: Make paths public without a standalone Access Bypass app \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:55.972207+00:00
---

# Make paths public without a standalone Access Bypass app · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-09-access-public-path-overrides/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 9, 2026

## Make paths public without a standalone Access Bypass app

[Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can make a health check or webhook endpoint public without creating a second Access application. Add a public path override to a hostname on your existing self-hosted application. For example, make `app.example.com/health` public while keeping the rest of the application protected.

Matching requests skip Access authentication and policy checks, even if a catch-all Access application would otherwise match. Use an exact pattern such as `/health` for a single path or `/assets/*` for paths under `/assets/`. An exact pattern does not include a trailing slash or any subpaths.

To get started, edit a self-hosted application and go to **Destinations** > **Manage public paths**.

![Manage public paths dialog with /health and /assets/* listed for app.example.com](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=600,height=388,format=webp/_astro/public-path-overrides.Bo9i-B2V.png)

For setup and verification steps, refer to [Make specific paths public](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/#make-specific-paths-public).
