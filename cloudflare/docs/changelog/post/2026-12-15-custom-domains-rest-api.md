---
url: https://developers.cloudflare.com/changelog/post/2026-12-15-custom-domains-rest-api/
title: Use the REST API with AI Gateway custom domains \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:18.824527+00:00
---

# Use the REST API with AI Gateway custom domains · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-15-custom-domains-rest-api/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 15, 2026

## Use the REST API with AI Gateway custom domains

[AI Gateway](https://developers.cloudflare.com/ai-gateway/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now call the [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/) endpoints through an AI Gateway [custom domain](https://developers.cloudflare.com/ai-gateway/configuration/custom-domains/), such as `ai.example.com`. Previously, custom domains only served the routes available on `gateway.ai.cloudflare.com`: provider-native routes (such as `/openai/v1/chat/completions`) and the OpenAI-compatible `/compat` routes.

The following endpoints are available on your custom domain:

  * `POST /run`
  * `POST /v1/chat/completions`
  * `POST /v1/responses`
  * `POST /v1/messages`



Request bodies and model names are the same as on `api.cloudflare.com`. Because the hostname identifies your account and gateway, you do not need the account ID in the URL or the `cf-aig-gateway-id` header. Point the OpenAI or Anthropic SDK at your domain:
    
    
    import OpenAI from "openai";
    
    const openai = new OpenAI({
    	apiKey: CF_AIG_TOKEN,
    	baseURL: "https://ai.example.com/v1",
    });
    
    const response = await openai.chat.completions.create({
    	model: "anthropic/claude-sonnet-5.5",
    	messages: [{ role: "user", content: "What is Cloudflare?" }],
    });

Combined with [Cloudflare Access](https://developers.cloudflare.com/ai-gateway/configuration/cloudflare-access/), this lets you give your team a single branded endpoint for every model, protected by your identity provider.

For setup steps and examples, refer to [Custom domains](https://developers.cloudflare.com/ai-gateway/configuration/custom-domains/).
