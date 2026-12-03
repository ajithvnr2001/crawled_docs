---
url: https://developers.cloudflare.com/changelog/post/2026-12-02-multi-provider-routing/
title: Route requests to any provider that offers a model with multi-provider routing \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:52.160915+00:00
---

# Route requests to any provider that offers a model with multi-provider routing · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-02-multi-provider-routing/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 2, 2026

## Route requests to any provider that offers a model with multi-provider routing

[AI Gateway](https://developers.cloudflare.com/ai-gateway/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

AI Gateway now supports multi-provider routing. When it is on, a request for a model can go to any provider that serves that model. For example, a request for a Claude model can go to Anthropic or to Google Vertex AI.

Starting December 9, 2026, multi-provider routing is on by default for new gateways. Gateways created before then keep using the providers they use today until you turn the setting on.

To turn on multi-provider routing for an existing gateway, go to your gateway's **Settings** and turn on **Multi-Provider Routing**. To use the API, set `multiprovider_enabled` to `true` in the request body of a [`PUT` request to update the gateway](https://developers.cloudflare.com/api/resources/ai_gateway/methods/update/):
    
    
    {
    	"multiprovider_enabled": true
    }

When the setting is off, you can still choose a provider for a single request. Name the provider in the `cf-aig-allowed-providers` header. [Model aliases](https://developers.cloudflare.com/ai-gateway/features/routing/model-aliases/) can use every provider whether the setting is on or off.

With this release, more models are available from alternate providers on gateways with multi-provider routing:

  * [`openai/gpt-oss-20b` ↗︎](https://dash.cloudflare.com/?to=/:account/ai/models/openai/gpt-oss-20b) and [`alibaba/qwen3.8-27b` ↗︎](https://dash.cloudflare.com/?to=/:account/ai/models/alibaba/qwen3.8-27b) on Groq.
  * [Anthropic Claude models ↗︎](https://dash.cloudflare.com/?to=/:account/ai/models&authors=anthropic) on Google Vertex AI.
  * [Google Gemini models ↗︎](https://dash.cloudflare.com/?to=/:account/ai/models&authors=google) on Google AI Studio.
  * [`moonshotai/kimi-k3` ↗︎](https://dash.cloudflare.com/?to=/:account/ai/models/moonshotai/kimi-k3) and [`deepseek-ai/deepseek-v4.1-flash-1017` ↗︎](https://dash.cloudflare.com/?to=/:account/ai/models/deepseek-ai/deepseek-v4.1-flash-1017) on Fireworks.



More models and providers are on the way.

#### Set the provider order

You can also control which provider AI Gateway tries first for a model. Set the `cf-aig-provider-order` header to list the providers to try first. Set the `cf-aig-provider-sort` header to `price` to order the remaining providers by their input and output token price.

For example, [`anthropic/claude-haiku-5.5` ↗︎](https://dash.cloudflare.com/?to=/:account/ai/models/anthropic/claude-haiku-5.5) is available from Anthropic and Google Vertex AI. On a gateway with multi-provider routing on, this request tries Google Vertex AI first, and falls back to Anthropic:
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/v1/messages" \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --header "cf-aig-provider-order: google-vertex-ai" \
      --data '{
        "model": "anthropic/claude-haiku-5.5",
        "messages": [{ "role": "user", "content": "Reply with a short greeting." }],
        "max_tokens": 128
      }'

The provider order is a preference. It does not remove providers from the pool, and it does not add providers that the gateway does not allow. AI Gateway can still choose a different provider if the preferred one is unhealthy.

For more information, refer to [Multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).
