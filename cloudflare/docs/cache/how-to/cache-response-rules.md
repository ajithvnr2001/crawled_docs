---
url: https://developers.cloudflare.com/cache/how-to/cache-response-rules/
title: Cache Response Rules \u00b7 Cloudflare Cache (CDN) docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:50.727207+00:00
---

# Cache Response Rules · Cloudflare Cache (CDN) docs

> Source: https://developers.cloudflare.com/cache/how-to/cache-response-rules/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cache / CDN](https://developers.cloudflare.com/cache/)
  3. /Cache configuration
  4. /Cache Response Rules



# Cache Response Rules

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAvailabilityTroubleshootingRelationship with Cache Rules Example: OCC precedence over Edge TTLDifference from Workers and Transform RulesNotes

Cache Response Rules allow you to configure cache settings based on request and response attributes. These rules execute prior to caching in the `http_response_cache_settings` phase, which runs after Cloudflare receives the origin response.

Note

Cache Response Rules evaluate the request as it is sent to your origin. If an [Origin Rule](https://developers.cloudflare.com/rules/origin-rules/) rewrites the `Host` header, expressions that match on `http.host` must use the rewritten hostname. The equivalent Cache Rule still sees the original hostname because Cache Rules run before Origin Rules are applied.

With Cache Response Rules you can:

  * Modify `Cache-Control` directives sent by your origin.
  * Modify cache tags on responses for targeted [cache purging](https://developers.cloudflare.com/cache/how-to/purge-cache/).
  * Strip headers (`ETag`, `Set-Cookie`, `Last-Modified`) from origin responses before caching.



Cache Response Rules apply to both cached and non-cached (dynamic) responses from the origin. For example, you can strip Set-Cookie headers from responses that are not eligible for caching.

Cache Response Rules can be created in the [dashboard](https://developers.cloudflare.com/cache/how-to/cache-response-rules/create-dashboard/), via [API](https://developers.cloudflare.com/cache/how-to/cache-response-rules/create-api/), or [Terraform](https://developers.cloudflare.com/cache/how-to/cache-response-rules/terraform-example/).

Note

Cache Response Rules require that you [proxy the DNS records](https://developers.cloudflare.com/dns/proxy-status/) of your domain (or subdomain) through Cloudflare.

## Availability

The following table describes Cache Response Rules availability per plan.

| Free | Pro | Business | Enterprise  
---|---|---|---|---  
Availability | Yes | Yes | Yes | Yes  
Number of rules | 10 | 25 | 50 | 300  
  
## Troubleshooting

When troubleshooting Cache Response Rules, use [Rules simulator](https://developers.cloudflare.com/rules/simulator/) to determine if a rule is triggering for a specific URL.

## Relationship with Cache Rules

Cache Response Rules operate on the origin response, while [Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/) operate on the incoming request. When settings from both rule types conflict, Cache Response Rules take precedence.

Key differences:

  * **Cache eligibility** : Cache Rules remain the only mechanism to decide whether content is eligible for caching. However, Cache Response Rules can make a cacheable asset non-cacheable by setting the `no-store` directive using the `set_cache_control` action.
  * **Origin Cache Control (OCC)** : If any rule in the `http_response_cache_settings` phase matches, Cloudflare defaults to Origin Cache Control behavior (`origin_cache_control = true`).
  * **CDN-Cache-Control precedence** : `Cache-Control` directives set by Cache Response Rules take precedence over origin-set `Cloudflare-CDN-Cache-Control` and `CDN-Cache-Control` headers. For more information, refer to [CDN-Cache-Control header precedence](https://developers.cloudflare.com/cache/concepts/cdn-cache-control/#header-precedence).
  * **Stacking** : Cache Response Rules stack the same way as Cache Rules. For most settings, the last matching rule wins. For [cache tags](https://developers.cloudflare.com/cache/how-to/cache-response-rules/settings/#action-set_cache_tags), Cloudflare applies each matching operation in rule order.



### Example: OCC precedence over Edge TTL

Consider the following scenario:

  1. A Cache Rule sets **Edge TTL** to `override_origin` with a value of `7200` seconds (2 hours).
  2. A Cache Response Rule uses `set_cache_control` to set `s-maxage` to `3600` seconds (1 hour) with `cloudflare_only` enabled.
  3. The origin responds with `Cache-Control: s-maxage=600`.



In this case, the Cache Response Rule takes precedence. Cloudflare caches the asset for `3600` seconds (1 hour) based on the `s-maxage` directive set by the Cache Response Rule, while visitors still receive the original `s-maxage=600` from the origin because `cloudflare_only` is enabled.

## Difference from Workers and Transform Rules

Changes that a Worker or a [Response Header Transform Rule](https://developers.cloudflare.com/rules/transform/response-header-modification/) makes to the returned response do not affect the cached response.

A Worker can also set [`cf.cacheTags`](https://developers.cloudflare.com/workers/runtime-apis/request/#the-cf-property-requestinitcfproperties) when it calls `fetch()`. These tags take precedence over [cache tag changes](https://developers.cloudflare.com/cache/how-to/cache-response-rules/settings/#action-set_cache_tags) from Cache Response Rules.

If you need to override `Cache-Control` directives from the origin (for example, remove `private` or add `s-maxage`), use a [Cache Response Rule](https://developers.cloudflare.com/cache/how-to/cache-response-rules/) — not a Worker or Transform Rule.

## Notes

  * If you strip last modified then Smart Edge Revalidation will be turned off.
  * Cache Response Rules ignore [`1xx` HTTP response status codes](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/1xx-informational/) as they are treated as informational responses.
  * Cache Response Rules can be versioned. Refer to the [Version Management](https://developers.cloudflare.com/version-management/) documentation for more information.



[PreviousPurge zone versions via API](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-zone-versions/)[NextCreate a rule in the dashboard](https://developers.cloudflare.com/cache/how-to/cache-response-rules/create-dashboard/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cache/how-to/cache-response-rules/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
