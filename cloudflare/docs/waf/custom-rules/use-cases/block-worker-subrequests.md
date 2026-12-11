---
url: https://developers.cloudflare.com/waf/custom-rules/use-cases/block-worker-subrequests/
title: Block Worker subrequests from other zones \u00b7 Cloudflare Web Application Firewall (WAF) docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:14.013447+00:00
---

# Block Worker subrequests from other zones · Cloudflare Web Application Firewall (WAF) docs

> Source: https://developers.cloudflare.com/waf/custom-rules/use-cases/block-worker-subrequests/

  1. [Home](https://developers.cloudflare.com/)
  2. /[WAF](https://developers.cloudflare.com/waf/)
  3. /…

[Custom rules](https://developers.cloudflare.com/waf/custom-rules/)

  4. /Common use cases
  5. /Block Worker subrequests from other zones



# Block Worker subrequests from other zones

Last updated Dec 11, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview Block subrequests from a specific zone Block all Worker subrequests except from your own zone Regional hostnames

The [`cf.worker.upstream_zone`](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/cf.worker.upstream_zone/) field identifies the zone that spawned a [Workers subrequest](https://developers.cloudflare.com/workers/platform/limits/#subrequests). You can use this field in [custom rules](https://developers.cloudflare.com/waf/custom-rules/) to mitigate unwanted Worker traffic.

Caution

Do not use the [`CF-Worker`](https://developers.cloudflare.com/fundamentals/reference/http-headers/#cf-worker) request header in WAF rules. The header is added after rule evaluation, so it is not available when WAF rules run. Use the `cf.worker.upstream_zone` field instead, which holds the same value. The only exception is regional hostnames.

### Block subrequests from a specific zone

  * **When incoming requests match** :

If you are using the expression editor:  
`(cf.worker.upstream_zone eq "example.com")`

  * **Then take action** : _Block_




### Block all Worker subrequests except from your own zone

  * **When incoming requests match** :

If you are using the expression editor:  
`(not cf.worker.upstream_zone in {"" "your-zone.com"})`

  * **Then take action** : _Block_




The empty string matches requests that did not come from a Worker, so this expression only blocks subrequests from other zones. Direct visitor traffic is not affected.

### Regional hostnames

When a Worker on another zone sends a subrequest to a [regional hostname](https://developers.cloudflare.com/data-localization/regional-services/regional-hostnames/), Cloudflare routes the subrequest to the hostname's region. The request is then processed in that region as a new request from a Cloudflare IP address, and `cf.worker.upstream_zone` is empty. Rules that only check `cf.worker.upstream_zone` do not match these subrequests.

On this path, the `CF-Worker` request header is available when WAF rules run, and Cloudflare sets it to the zone of the Worker that sent the subrequest, replacing any value set by the Worker. To block Worker subrequests from other zones on regional hostnames too, check the header only when `cf.worker.upstream_zone` is empty:

  * **When incoming requests match** :

If you are using the expression editor:  
`(cf.worker.upstream_zone ne "" and not cf.worker.upstream_zone in {"your-zone.com"}) or (cf.worker.upstream_zone eq "" and len(http.request.headers["cf-worker"]) > 0 and not any(http.request.headers["cf-worker"][*] in {"your-zone.com"}))`

  * **Then take action** : _Block_




Snippets subrequests do not carry the `CF-Worker` header, so this expression does not match Snippets subrequests from other zones to regional hostnames.

[PreviousBlock traffic from specific countries](https://developers.cloudflare.com/waf/custom-rules/use-cases/block-traffic-from-specific-countries/)[NextBuild a sequence rule within custom rules](https://developers.cloudflare.com/waf/custom-rules/use-cases/sequence-custom-rules/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/waf/custom-rules/use-cases/block-worker-subrequests.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
