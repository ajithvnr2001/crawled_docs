---
url: https://developers.cloudflare.com/china-network/reference/available-products/
title: Available products and features \u00b7 Cloudflare China Network docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:05:07.890469+00:00
---

# Available products and features · Cloudflare China Network docs

> Source: https://developers.cloudflare.com/china-network/reference/available-products/

  1. [Home](https://developers.cloudflare.com/)
  2. /[China Network](https://developers.cloudflare.com/china-network/)
  3. /Reference
  4. /Available products and features



# Available products and features

Last updated Dec 1, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewApplication ServicesDeveloper ServicesNetwork ServicesZero Trust ServicesOther Services

The following products and features are available on the Cloudflare China Network operated by JD Cloud:

## Application Services

Product/Feature | Description  
---|---  
[Authoritative DNS](https://developers.cloudflare.com/china-network/concepts/china-dns/) | Authoritative DNS resolution inside Mainland China.  
[CDN/Cache](https://developers.cloudflare.com/cache/) | Core cache features. Static cache only. Does not support Cache Reserve or Tiered Cache.  
[Image Transformations](https://developers.cloudflare.com/images/) | Optimize image format at the edge to fit a domain's layout.  
[DDoS Protection](https://developers.cloudflare.com/ddos-protection/) | Layer 7 (application layer) protection against DDoS attacks such as HTTP flood attacks, WordPress Pingback attacks, HULK attacks, and LOIC attacks.  
[Managed rules](https://developers.cloudflare.com/waf/managed-rules/) | Pre-configured OWASP rulesets and Cloudflare managed rulesets.  
[Custom rules](https://developers.cloudflare.com/waf/custom-rules/) | Custom WAF rules. Supports uploaded content scanning and managed challenges.  
[Rate limiting rules](https://developers.cloudflare.com/waf/rate-limiting-rules/) | Define rate limits for incoming requests matching an expression, and the action to take when those rate limits are reached.  
[Content scanning](https://developers.cloudflare.com/waf/detections/malicious-uploads/) | Attempts to detect content objects, such as uploaded files, and scans them for malicious signatures like malware.  
[Client-side security](https://developers.cloudflare.com/client-side-security/) (formerly Page Shield) | Simplifies external script management by tracking loaded resources like scripts and providing alerts when it detects new resources or malicious scripts.  
[Bot Management](https://developers.cloudflare.com/bots/) | Provides bot identification and protection for a domain. Only supports certain Machine Learning (ML) models.  
[Turnstile](https://developers.cloudflare.com/turnstile/get-started/) | Serves challenges and validates tokens through endpoints within Mainland China for Turnstile Enterprise accounts. To get Turnstile Enterprise, contact your account team. A China Network subscription is not required.  
[Argo Smart Routing](https://developers.cloudflare.com/argo-smart-routing/) | Layer 7 (application layer) traffic smart-routed more efficiently to origin.  
[Rules](https://developers.cloudflare.com/rules/)1 | Make adjustments to requests and responses, configure Cloudflare settings, and trigger specific actions for matching requests.  
[Load Balancing](https://developers.cloudflare.com/load-balancing/additional-options/load-balancing-china/) | Maximize application performance and availability.  
  
## Developer Services

Product/Feature | Description  
---|---  
[Workers](https://developers.cloudflare.com/workers/) | A serverless execution environment running on the Cloudflare global network.  
[Workers KV](https://developers.cloudflare.com/kv/) | Configuration data, service routing metadata, personalization (A/B testing).  
[R2](https://developers.cloudflare.com/r2/)2 | Object storage for all your data.  
[Assets](https://developers.cloudflare.com/workers/static-assets/) | Upload static assets (HTML, CSS, images and other files) as part of your Worker — Cloudflare will handle caching and serving them to web browsers.  
[Environment variables](https://developers.cloudflare.com/workers/configuration/environment-variables/) | Attach text strings or JSON values to your Worker.  
[Images](https://developers.cloudflare.com/images/optimization/binding/)3 | Store, transform, optimize, and deliver images at scale.  
[Rate Limiting](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/) | Define rate limits and write code around them in your Worker.  
[Secrets](https://developers.cloudflare.com/workers/configuration/secrets/) | Attach encrypted text values to your Worker.  
[Service bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/) | Service bindings allow one Worker to call into another, without going through a publicly-accessible URL.  
[Tail Workers](https://developers.cloudflare.com/workers/observability/logs/tail-workers/) | Receives information about the execution of other Workers.  
[Version metadata](https://developers.cloudflare.com/workers/runtime-apis/bindings/version-metadata/) | Access metadata associated with a version from inside the Workers runtime.  
[Workers for Platforms](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/) | Deploy custom code on behalf of your users or let your users directly deploy their own code to your platform, managing infrastructure.  
  
## Network Services

Feature | Description  
---|---  
[IPv6](https://developers.cloudflare.com/network/ipv6-compatibility/) | All data centers have IPv6 support by default.  
[SSL/TLS](https://developers.cloudflare.com/ssl/) | Customer Certificate, Dedicated Certificate, Universal Certificate, Custom, ACM (Dedicated), Universal SSL.  
mTLS4 | Mutual TLS authentication between clients and the Cloudflare edge, and between the Cloudflare edge and your origin.  
[HTTP/3 (QUIC) ↗︎](https://www.cloudflare.com/learning/performance/what-is-http3/) | The latest version of the HTTP protocol to optimize page loading performance.  
[WebSockets](https://developers.cloudflare.com/workers/runtime-apis/websockets/) | Real-time communication with Cloudflare Workers serverless functions.  
  
## Zero Trust Services

Refer to [Global Acceleration](https://developers.cloudflare.com/china-network/concepts/global-acceleration/) for more information.

## Other Services

Feature | Description  
---|---  
[Instant Logs](https://developers.cloudflare.com/logs/instant-logs/) | Live Tail your Cloudflare HTTP logs in the Cloudflare dashboard.  
[Logpush](https://developers.cloudflare.com/logs/logpush/) | Push your Cloudflare HTTP logs to a storage service.  
  
For more details or specific product features, refer to the [FAQ](https://developers.cloudflare.com/china-network/faq/#products-and-features) page or contact your account team.

## Footnotes

  1. [Origin Rules](https://developers.cloudflare.com/rules/origin-rules/) require that China Network is enabled on the original zone (the one visitors are accessing). The target zone does not need to be on the China Network, but it must be accessible from Mainland China. Otherwise, visitors will receive a [1016 error](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-1xxx-errors/error-1016/) along with an [HTTP 530 status code](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-530/). ↩

  2. R2 buckets cannot be created within Mainland China and [custom domains](https://developers.cloudflare.com/r2/buckets/public-buckets/#add-your-domain-to-cloudflare) are not supported within Mainland China. However, R2 can be extended into Mainland China through [Global Acceleration](https://developers.cloudflare.com/china-network/concepts/global-acceleration/). ↩

  3. Image Resizing works [within Workers](https://developers.cloudflare.com/images/optimization/transformations/transform-via-workers/), but may not be available [through URL format](https://developers.cloudflare.com/images/optimization/features/). ↩

  4. mTLS on the China Network is supported in two configurations: client-to-edge, using [mTLS with Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/mutual-tls-authentication/) (including Client Certificate Forwarding); and edge-to-origin, using [Authenticated Origin Pulls](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/). ↩




[PreviousGlobal Acceleration](https://developers.cloudflare.com/china-network/concepts/global-acceleration/)[NextInfrastructure](https://developers.cloudflare.com/china-network/reference/infrastructure/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/china-network/reference/available-products.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
