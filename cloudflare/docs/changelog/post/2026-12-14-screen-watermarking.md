---
url: https://developers.cloudflare.com/changelog/post/2026-12-14-screen-watermarking/
title: Use screen watermarking with Browser Isolation to protect sensitive data (beta) \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:43.910037+00:00
---

# Use screen watermarking with Browser Isolation to protect sensitive data (beta) · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-14-screen-watermarking/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 14, 2026

## Use screen watermarking with Browser Isolation to protect sensitive data (beta)

[Browser Isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Browser Isolation now supports visible [watermarks](https://developers.cloudflare.com/cloudflare-one/reusable-components/watermarks/) in beta. When a page matches an HTTP isolation policy with a watermark, Browser Isolation overlays identifying information on the page. The watermark tiles across the full viewport and stays fixed on the browser window, so even a cropped screenshot is traceable.

![Watermark configuration in the Cloudflare dashboard with a preview of the watermark tiled across an isolated page](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2930,height=1610,format=webp/_astro/screen-watermarking.BipKeoZN.png)

Watermark text supports template variables such as `{{user.email}}`, `{{timestamp}}`, and `{{rule.id}}`. You can also add a company logo and adjust opacity and rotation. If a watermark cannot be loaded, the page is blocked instead of served without a watermark.

Watermarks apply to what users see on screen. If a policy allows printing, users can still print the page, but the printed copy does not include the watermark.

To get started, go to **Zero Trust** > **Reusable components** > **Watermarks** and create a watermark. Then select it under **Isolation settings** > **Watermarks** in an HTTP policy with the _Isolate_ action.

For more information, refer to [Watermarks](https://developers.cloudflare.com/cloudflare-one/reusable-components/watermarks/).
