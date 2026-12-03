---
url: https://developers.cloudflare.com/turnstile/get-started/turnstile-in-china/
title: Turnstile in China \u00b7 Cloudflare Turnstile docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:55.137268+00:00
---

# Turnstile in China · Cloudflare Turnstile docs

> Source: https://developers.cloudflare.com/turnstile/get-started/turnstile-in-china/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Turnstile](https://developers.cloudflare.com/turnstile/)
  3. /[Get started](https://developers.cloudflare.com/turnstile/get-started/)
  4. /Turnstile in China



# Turnstile in China

Last updated Dec 1, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWidget regionClient-side renderingServer-side validation

Turnstile in China serves challenges and validates tokens through endpoints within China. For China domain widgets, send [**Siteverify requests**](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/#siteverify-api-overview) from a backend with a source IP address in Mainland China. Cross-border token validation from outside Mainland China is not supported.

For Cloudflare customers on the China Network, China-native challenge pages require no configuration changes.

Turnstile in China is included in the [**Turnstile Enterprise entitlement**](https://developers.cloudflare.com/turnstile/plans/). To get Turnstile Enterprise, contact your account team.

## Widget region

Select **China** when creating a widget for visitors in Mainland China. You cannot change a widget's region after creation. You can create a widget using the [Cloudflare dashboard](https://developers.cloudflare.com/turnstile/get-started/widget-management/dashboard/), [API](https://developers.cloudflare.com/turnstile/get-started/widget-management/api/), or [Terraform](https://developers.cloudflare.com/turnstile/get-started/widget-management/terraform/).

## Client-side rendering

Load the China-hosted Turnstile script for a China domain widget:
    
    
    <script
    	src="https://challenges.cloudflare-cn.com/turnstile/v0/api.js"
    	async
    	defer
    ></script>

Refer to [Embed the widget](https://developers.cloudflare.com/turnstile/get-started/client-side-rendering/) for rendering methods and examples.

## Server-side validation

Send the token to the China Siteverify endpoint from a backend with a Mainland China source IP address:

China Siteverify endpointshell
    
    
    POST https://challenges.cloudflare-cn.com/turnstile/v0/siteverify

Refer to [Validate the token](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/) for request parameters and server-side examples.

[PreviousValidate the token](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/)[NextMobile implementation](https://developers.cloudflare.com/turnstile/get-started/mobile-implementation/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/turnstile/get-started/turnstile-in-china.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
