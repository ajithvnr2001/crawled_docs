---
url: https://developers.cloudflare.com/changelog/post/2026-12-10-artifacts-ga/
title: Artifacts is now generally available and on the Workers Free tier \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:56.092460+00:00
---

# Artifacts is now generally available and on the Workers Free tier · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-10-artifacts-ga/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 10, 2026

## Artifacts is now generally available and on the Workers Free tier

[Artifacts](https://developers.cloudflare.com/artifacts/)[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Cloudflare Artifacts](https://developers.cloudflare.com/artifacts/), Cloudflare's versioned storage that speaks Git, is now generally available (GA) to all Cloudflare customers — including those on the Workers Free plan.

#### Included on Workers Free

Unit | Workers Free | Workers Paid  
---|---|---  
Operations (1,000 operations) | 1,000 per day | First 10,000 per month + $0.15 per additional 1,000 operations  
Storage | 100 MB total (up to 32 MB per repo) | First 1 GB per month + $0.50 per additional GB-mo  
Repositories (coming soon) | Up to 1,000 repositories | First 100,000 per month + $0.01 per additional repository  
  
#### What's new with Artifacts

  * **Local development** — You can now develop and test [Artifacts locally](https://developers.cloudflare.com/artifacts/guides/local-development/). Create repos, import Git repositories over HTTPS, issue repo tokens, and clone or push with Git on your machine before deploying to Cloudflare's global network. Local development now also supports Git [event subscriptions](https://developers.cloudflare.com/artifacts/guides/event-subscriptions/) — including `cf.artifacts.repo.pushed`, `cf.artifacts.repo.cloned`, and `cf.artifacts.repo.fetched` — alongside repo lifecycle and token events.
  * **Shallow fork** — Use the [shallow fork API](https://developers.cloudflare.com/artifacts/api/rest-api/#shallow-fork-a-repo) to copy a single commit's files into an empty target repository without bringing along earlier commit history, branches, or tags. Great for platforms that start projects from [template repos](https://developers.cloudflare.com/artifacts/guides/fork-from-templates/).



To learn more, read the [announcement blog post ↗︎](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/), review [Artifacts pricing](https://developers.cloudflare.com/artifacts/platform/pricing/), or get started with the [Artifacts documentation](https://developers.cloudflare.com/artifacts/).
