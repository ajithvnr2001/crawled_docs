---
url: https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/
title: Turnstile in China \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:52.322118+00:00
---

# Turnstile in China · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 2, 2026

## Turnstile in China

[Turnstile](https://developers.cloudflare.com/turnstile/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Turnstile in China is now available. Challenges and token validation use endpoints within Mainland China, eliminating cross-border network calls and making Turnstile 10x faster. For businesses serving customers in China, that means less waiting during signups, logins, and other protected interactions.

Turnstile in China is included with the [Turnstile Enterprise plan](https://developers.cloudflare.com/turnstile/plans/). To get Turnstile Enterprise, contact your account team. A China Network subscription is not required.

When creating a widget, select **China** as its region via the [dashboard](https://developers.cloudflare.com/turnstile/get-started/widget-management/dashboard/), [API](https://developers.cloudflare.com/turnstile/get-started/widget-management/api/), or [Terraform](https://developers.cloudflare.com/turnstile/get-started/widget-management/terraform/). You cannot change the region after creating the widget.

For example, select **China** for your **Widget region** in the dashboard:

![Widget region options in the dashboard and a warning that the region cannot be changed after creation](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=622,height=325,format=webp/_astro/china-widget-region.l_ACJ1Fx.png)

Or set `region` to `china` if using the API:
    
    
    {
    	"name": "Widget for China Domains",
    	"domains": ["example.cn"],
    	"mode": "managed",
    	"region": "china"
    }

During implementation, use the China-hosted script for client-side rendering and the China Siteverify endpoint on the same domain for server-side token validation.

China client-side scripthtml
    
    
    <script
    	src="https://challenges.cloudflare-cn.com/turnstile/v0/api.js"
    	async
    	defer
    ></script>

China Siteverify requestshell
    
    
    curl https://challenges.cloudflare-cn.com/turnstile/v0/siteverify \
      --request POST \
      --data-urlencode "secret=YOUR_SECRET_KEY" \
      --data-urlencode "response=TOKEN_FROM_WIDGET"

For implementation guidance, refer to [Turnstile in China](https://developers.cloudflare.com/turnstile/get-started/turnstile-in-china/).
