---
url: https://developers.cloudflare.com/changelog/post/2026-12-22-custom-response-headers/
title: Add response headers to block responses and custom errors \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:46.971931+00:00
---

# Add response headers to block responses and custom errors · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-22-custom-response-headers/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 16, 2026

## Add response headers to block responses and custom errors

[Rules](https://developers.cloudflare.com/rules/)[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now add HTTP headers to the responses that Cloudflare returns when a rule blocks a request or serves a custom error:

  * Custom responses for the _Block_ action in [WAF custom rules](https://developers.cloudflare.com/waf/custom-rules/create-api/#example-c) and [rate limiting rules](https://developers.cloudflare.com/waf/rate-limiting-rules/parameters/#response-headers-for-block-action)
  * [Custom error rules](https://developers.cloudflare.com/rules/custom-errors/reference/parameters/#response-headers)



Each header has either a literal `value` or an `expression` that returns a string. Cloudflare adds headers in the order you list them, up to 30 headers per rule. Use them to tell API clients why a request was blocked, or to point visitors to a support page.

For example, this custom response for a block action adds a static header and a header built from the request path:
    
    
    "action_parameters": {
      "response": {
        "status_code": 403,
        "content": "{\"error\": \"Request blocked\"}",
        "content_type": "application/json",
        "headers": [
          { "name": "X-Block-Reason", "value": "waf-attack-score" },
          { "name": "X-Request-Path", "expression": "http.request.uri.path" }
        ]
      }
    }

Response headers are available in the API on any plan that supports custom block responses or custom error rules.
