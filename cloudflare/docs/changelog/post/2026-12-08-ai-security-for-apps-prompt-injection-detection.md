---
url: https://developers.cloudflare.com/changelog/post/2026-12-08-ai-security-for-apps-prompt-injection-detection/
title: Updated prompt injection detection for AI Security for Apps \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.725659+00:00
---

# Updated prompt injection detection for AI Security for Apps · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-08-ai-security-for-apps-prompt-injection-detection/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 8, 2026

## Updated prompt injection detection for AI Security for Apps

[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

We have deployed an updated prompt injection detection model for AI Security for Apps, with improved detection of prompt injection attempts.

As a result of this improvement, some changes in observed values of [`cf.llm.prompt.injection_score`](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/cf.llm.prompt.injection_score/) are expected.

For more information, refer to [Prompt injection detection](https://developers.cloudflare.com/waf/detections/ai-security-for-apps/prompt-injection/).
