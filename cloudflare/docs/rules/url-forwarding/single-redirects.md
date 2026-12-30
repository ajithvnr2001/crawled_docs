---
url: https://developers.cloudflare.com/rules/url-forwarding/single-redirects/
title: Single Redirects \u00b7 Cloudflare Rules docs
method: scrapling+scrapegraph
fetched_at: 2026-12-30T09:06:23.286095+00:00
---

# Single Redirects · Cloudflare Rules docs

> Source: https://developers.cloudflare.com/rules/url-forwarding/single-redirects/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Rules](https://developers.cloudflare.com/rules/)
  3. /[Redirects](https://developers.cloudflare.com/rules/url-forwarding/)
  4. /Single Redirects



# Single Redirects

Last updated Dec 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRelated resources

Single Redirects allow you to create static or dynamic URL redirects. Static redirects send users to a fixed target URL, while dynamic redirects build the target URL from components of the original request. A [wildcard-based](https://developers.cloudflare.com/ruleset-engine/rules-language/operators/#wildcard-matching) interface allows you to define source and target URL patterns without complex functions or regular expressions, efficiently handling thousands of URLs with a single rule. Dynamic URL redirects also support advanced features such as string replacement operations and [regular expressions](https://developers.cloudflare.com/ruleset-engine/rules-language/values/#string-values-and-regular-expressions) (depending on your Cloudflare plan).

For more complex and customized redirect logic, consider using [Snippets](https://developers.cloudflare.com/rules/snippets/).

Cloudflare applies the first matching Single Redirect rule. If a request matches both a Single Redirect and a Bulk Redirect, the Single Redirect takes precedence. For details, refer to [Execution order](https://developers.cloudflare.com/rules/url-forwarding/#execution-order).

* * *

## Related resources

  * [Availability](https://developers.cloudflare.com/rules/url-forwarding/#availability): Information on the Single Redirects quotas and features per Cloudflare plan.
  * [Execution order](https://developers.cloudflare.com/rules/url-forwarding/#execution-order): Execution order of the different Rules products.
  * [Simulate a request](https://developers.cloudflare.com/rules/simulator/): Use Rules simulator to determine if a redirect rule is triggering for a specific URL.



[PreviousOverview](https://developers.cloudflare.com/rules/url-forwarding/)[NextCreate rule in the dashboard](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/create-dashboard/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/rules/url-forwarding/single-redirects/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
