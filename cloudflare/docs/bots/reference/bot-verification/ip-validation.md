---
url: https://developers.cloudflare.com/bots/reference/bot-verification/ip-validation/
title: IP list validation \u00b7 Cloudflare bot solutions docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:50.998947+00:00
---

# IP list validation · Cloudflare bot solutions docs

> Source: https://developers.cloudflare.com/bots/reference/bot-verification/ip-validation/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Bots](https://developers.cloudflare.com/bots/)
  3. /…

Reference

  4. /Bot verification methods
  5. /IP list validation



# IP list validation

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRequirements

IP list validation identifies a bot by the IP addresses it sends requests from, together with its user agent. It is only used to verify [verified bots](https://developers.cloudflare.com/bots/concepts/bot/verified-bots/).

You host a public list of the IP addresses or ranges your bot uses (for example, [Googlebot's list ↗︎](https://developers.google.com/static/search/apis/ipranges/googlebot.json)).

If your IP addresses have reverse DNS records under your own domain, you can use [reverse DNS validation](https://developers.cloudflare.com/bots/reference/bot-verification/reverse-dns-validation/) instead.

## Requirements

To verify a bot using an IP list, provide the URL of a public list of the IP addresses or CIDR ranges your bot uses, in plain-text, `JSON`, or `CSV` format. Also provide the user agents your bot sends and user-agent patterns that match them. The user-agent patterns you provide must be distinct.

Your IP list URL must:

  * Be hosted on a domain you own. Shared hosting domains where anyone can create a site do not count.
  * Use HTTPS with a valid, publicly trusted certificate.
  * Be reachable without a login, challenge, CAPTCHA, or WAF, geographic, or IP-based blocking. If the list is hosted on a Cloudflare zone, exclude its URL from challenges and [Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/).
  * Contain at least one IP address or range, and only addresses used by this bot. Do not include example addresses or other text that looks like an IP address.
  * Stay available at a stable URL after approval. If the URL stops working, your bot may lose its verified status.



[PreviousWeb Bot Auth](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/)[NextReverse DNS validation](https://developers.cloudflare.com/bots/reference/bot-verification/reverse-dns-validation/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/bots/reference/bot-verification/ip-validation.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
