---
url: https://developers.cloudflare.com/bots/reference/bot-verification/reverse-dns-validation/
title: Reverse DNS validation \u00b7 Cloudflare bot solutions docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.453085+00:00
---

# Reverse DNS validation · Cloudflare bot solutions docs

> Source: https://developers.cloudflare.com/bots/reference/bot-verification/reverse-dns-validation/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Bots](https://developers.cloudflare.com/bots/)
  3. /…

Reference

  4. /Bot verification methods
  5. /Reverse DNS validation



# Reverse DNS validation

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRequirements Domain suffix DNS recordsCheck your records

Reverse DNS validation identifies a bot by the reverse DNS (PTR) records of the IP addresses it sends requests from, together with its user agent. It is only used to verify [verified bots](https://developers.cloudflare.com/bots/concepts/bot/verified-bots/).

You provide one or more domain suffixes, and the PTR records of the IP addresses your bot sends traffic from must resolve to one of them.

If you can publish a list of your bot's IP addresses instead, refer to [IP list validation](https://developers.cloudflare.com/bots/reference/bot-verification/ip-validation/).

## Requirements

To verify a bot using reverse DNS, provide one or more domain suffixes, for example `crawl.example.com`. Also provide the user agents your bot sends and user-agent patterns that match them. The user-agent patterns you provide must be distinct.

### Domain suffix

  * The suffix must be a domain you own and control, ideally the same domain as your bot documentation.
  * Cloudflare does not accept suffixes that belong to a cloud or hosting provider, such as default PTR names the provider assigns, because you do not control who else receives them.
  * Suffixes match whole DNS labels: `crawl1.example.com` matches the suffix `example.com`, but `badexample.com` does not. Use the most specific suffix that covers all the hostnames your bot uses.



### DNS records

  * Every IP address your bot uses, both IPv4 and IPv6, must have a PTR record under one of your suffixes.
  * PTR hostnames should be forward-confirmed: the A or AAAA record of the hostname resolves back to the same IP address. The submission form assumes forward-confirmed reverse DNS by default. Only turn off **Forward-confirmed reverse DNS** if your records are not forward-confirmed.
  * Keep your PTR records in place. If an address stops resolving to your suffix, requests from it are no longer verified.



## Check your records

You can check an address with standard DNS tools, such as `dig`, before you submit.

To check the reverse lookup, run the following command. It should return a hostname under your suffix.
    
    
    dig -x 203.0.113.10 +short
    
    
    crawl-203-0-113-10.crawl.example.com.

To check the forward lookup, run the following command. It should return the same IP address.
    
    
    dig crawl-203-0-113-10.crawl.example.com A +short
    
    
    203.0.113.10

[PreviousIP list validation](https://developers.cloudflare.com/bots/reference/bot-verification/ip-validation/)[NextBot Management variables](https://developers.cloudflare.com/bots/reference/bot-management-variables/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/bots/reference/bot-verification/reverse-dns-validation.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
