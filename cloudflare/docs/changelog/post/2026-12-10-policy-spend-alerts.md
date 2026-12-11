---
url: https://developers.cloudflare.com/changelog/post/2026-12-10-policy-spend-alerts/
title: Receive spend alerts for AI Gateway policies \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:11.943341+00:00
---

# Receive spend alerts for AI Gateway policies · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-10-policy-spend-alerts/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 10, 2026

## Receive spend alerts for AI Gateway policies

[AI Gateway](https://developers.cloudflare.com/ai-gateway/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now receive email or webhook alerts as spend approaches or reaches an AI Gateway [policy's](https://developers.cloudflare.com/ai-gateway/features/policies/) cap. For example, on a $100 daily cap, you can alert at 50% ($50) and 80% ($80).

You can add up to five percentage thresholds (from 1% to 100%) to any **Allow until capped** policy in the dashboard or via the API:
    
    
    {
    	"type": "limit",
    	"amount": 100,
    	"period": "daily",
    	"technique": "named-interval",
    	"alerts": [{ "percentage": 50 }, { "percentage": 80 }]
    }

To configure where alerts are delivered, go to your gateway's **Settings** > **Limits** > **Policy alert notifications** and add an email or [webhook](https://developers.cloudflare.com/notifications/get-started/configure-webhooks/) notification.

For setup steps and details about when alerts fire, refer to [Set up spend alerts](https://developers.cloudflare.com/ai-gateway/features/policies/#set-up-spend-alerts).
