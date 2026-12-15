---
url: https://developers.cloudflare.com/agent-readiness/features/diagnostics/
title: Diagnostics \u00b7 Cloudflare Agent Readiness docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:44.017129+00:00
---

# Diagnostics · Cloudflare Agent Readiness docs

> Source: https://developers.cloudflare.com/agent-readiness/features/diagnostics/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Agent Readiness](https://developers.cloudflare.com/agent-readiness/)
  3. /Features
  4. /Diagnostics



# Diagnostics

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWhich websites are scannedHow Diagnostics respects your siteIdentify Diagnostics requestsRequests you may noticeWhat Diagnostics does not doQuestions or unexpected traffic

Diagnostics helps you optimize your site for AI agents. It finds the issues that stop agents from discovering, reading, and using your site, and tells you how to fix each one. Results are shown only to the owner of the domain and are not published.

To find these issues, Diagnostics checks your homepage and a sample of your pages. It finds pages through your sitemaps and by following links from your homepage. When it checks a sample of pages, it follows your `robots.txt` rules and sends one request at a time.

## Which websites are scanned

Diagnostics only scans hostnames of an active zone in a Cloudflare account. The customer must be authorized to access that zone. Diagnostics only sends requests to the scanned hostname and, for a site that uses both, its apex or `www` host. It does not follow redirects to other hosts.

Your apex and `www` hosts count as one site. If both serve your homepage, Diagnostics scans the apex. If one redirects to the other, Diagnostics scans the host that serves the homepage.

## How Diagnostics respects your site

When Diagnostics checks a sample of your pages, it follows your `robots.txt` file. It uses the rules in a group for the `Cloudflare-AgentReadiness` user agent if one exists, or the `*` group otherwise. For example, to keep Diagnostics out of a section of your site:
    
    
    User-agent: Cloudflare-AgentReadiness
    Disallow: /private/

It also:

  * Waits at least the `Crawl-delay` in your `robots.txt`, if set
  * Does not fetch pages that are only reachable through `nofollow` links
  * Stops immediately on a `429` response or [error 1015](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-1xxx-errors/error-1015/)
  * Stops if `robots.txt` returns a server error or cannot be reached
  * Stops if most early requests are blocked or challenged
  * Stops after repeated server errors or timeouts
  * Waits longer between requests after each failure



## Identify Diagnostics requests

Diagnostics requests use the following `User-Agent`:
    
    
    Mozilla/5.0 (compatible; Cloudflare-AgentReadiness/1.0)

Requests are signed using [Web Bot Auth](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/).

Note

The WebMCP check loads the homepage in a headless browser through [Browser Run](https://developers.cloudflare.com/browser-run/). That navigation is not signed with the Diagnostics key and uses the Browser Run [automatic request headers](https://developers.cloudflare.com/browser-run/reference/automatic-request-headers/).

## Requests you may notice

Some checks send requests that look unusual in your logs. They test how your site responds:

Request | Purpose  
---|---  
A path such as `/agent-readiness-<RANDOM_ID>` | Confirms that a missing page returns a real `404`  
`http://` versions of your homepage and a few pages | Confirms that plain HTTP redirects to HTTPS  
The apex or `www` version of a page | Confirms that both hosts lead to the same site  
A page with or without a trailing slash | Confirms that both forms lead to the same page  
A page with `?utm_source=agent-readiness` | Confirms that tracking parameters do not create new pages  
A page with `Accept: text/markdown` | Tests Markdown content negotiation  
MCP `initialize` and `tools/list`, if you advertise MCP | Reads advertised MCP capabilities  
A `HEAD` request to the homepage, with a `GET` fallback | Confirms that the site is reachable  
  
Diagnostics reads advertised MCP capabilities but never invokes the tools it discovers. DNS for AI discovery checks use DNS over HTTPS (DoH) resolvers, not requests to your website.

## What Diagnostics does not do

Diagnostics does not send credentials to your website or try to access pages that require authentication. It does not test for security vulnerabilities or perform transactions.

## Questions or unexpected traffic

To identify Diagnostics traffic, match the `User-Agent` and verify its Web Bot Auth signature. If you have questions or see unexpected Diagnostics traffic, [contact Cloudflare Support](https://developers.cloudflare.com/support/contacting-cloudflare-support/).

[PreviousShare site and page insights](https://developers.cloudflare.com/agent-readiness/features/page-insights/)[NextChangelog](https://developers.cloudflare.com/agent-readiness/platform/changelog/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/agent-readiness/features/diagnostics.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
