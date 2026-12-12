---
url: https://developers.cloudflare.com/ai-gateway/features/caching/
title: Caching \u00b7 Cloudflare AI Gateway docs
method: scrapling+scrapegraph
fetched_at: 2026-12-12T16:41:42.111231+00:00
---

# Caching · Cloudflare AI Gateway docs

> Source: https://developers.cloudflare.com/ai-gateway/features/caching/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Gateway](https://developers.cloudflare.com/ai-gateway/)
  3. /[Features](https://developers.cloudflare.com/ai-gateway/features/)
  4. /Caching



# Caching

Last updated Dec 11, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBenefits of Using CachingDefault configurationHow the cache key worksPer-request caching Skip cache (cf-aig-skip-cache) Cache TTL (cf-aig-cache-ttl) Custom cache key (cf-aig-cache-key)

When caching is enabled, AI Gateway can cache responses from your AI model providers, serving them directly from Cloudflare's cache for identical requests.

To reuse prompt prefixes at the provider instead, refer to [Prompt caching](https://developers.cloudflare.com/ai-gateway/features/prompt-caching/).

## Benefits of Using Caching

  * **Reduced Latency:** Serve responses faster to your users by avoiding a round trip to the origin AI provider for repeated requests.
  * **Cost Savings:** Minimize the number of paid requests made to your AI provider, especially for frequently accessed or non-dynamic content.
  * **Increased Throughput:** Offload repetitive requests from your AI provider, allowing it to handle unique requests more efficiently.



Note

Currently caching is supported only for text and image responses, and it applies only to identical requests.

This configuration benefits use cases with limited prompt options. For example, a support bot that asks "How can I help you?" and lets the user select an answer from a limited set of options works well with the current caching configuration. We plan on adding semantic search for caching in the future to improve cache hit rates.

## Default configuration

Caching is disabled by default. To enable caching globally, set the default caching configuration:

To set the default caching configuration in the dashboard:

  1. Log into the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/) and select your account.
  2. Select **AI** > **AI Gateway**.
  3. Select **Settings**.
  4. Enable **Cache Responses**.
  5. Change the default caching to whatever value you prefer.



To set the default caching configuration using the API:

  1. [Create an API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) with the following permissions:


  * `AI Gateway - Read`
  * `AI Gateway - Edit`


  2. Get your [Account ID](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/).
  3. Using that API token and Account ID, send a [`POST` request](https://developers.cloudflare.com/api/resources/ai_gateway/methods/create/) to create a new Gateway and include a value for the `cache_ttl`.



When caching is enabled globally, the default caching behavior applies to all requests that support caching. You can also opt individual requests into caching or override their cache settings with per-request headers.

To check whether a response comes from cache or not, **cf-aig-cache-status** will be designated as `HIT` or `MISS`.

## How the cache key works

By default, AI Gateway constructs the cache key by concatenating the following and hashing the result with SHA-256:

  * **Provider** (for example, `openai`, `anthropic`)
  * **Endpoint** (the API path)
  * **Model** (for example, `gpt-4o`)
  * **Provider authentication header** (for example, the `Authorization` bearer token)
  * **Full request body**



This means caching is based on **exact match** of the entire request. Any difference in the body — including messages, tools, or model parameters — will result in a separate cache entry. To override this behavior, use the custom cache key header.

## Per-request caching

While your gateway's default cache settings provide a good baseline, you might need more granular control. These situations could include data freshness, content with varying lifespans, or dynamic or personalized responses.

To address these needs, AI Gateway allows you to override default cache behaviors on a per-request basis using specific HTTP headers. This gives you the precision to optimize caching for individual API calls.

The following headers allow you to define this per-request cache behavior:

Note

The following headers have been updated to new names, though the old headers will still function. We recommend updating to the new headers to ensure future compatibility:

`cf-cache-ttl` is now `cf-aig-cache-ttl`

`cf-skip-cache` is now `cf-aig-skip-cache`

### Skip cache (cf-aig-skip-cache)

Skip cache refers to bypassing the cache and fetching the request directly from the original provider, without utilizing any cached copy.

You can use the header **cf-aig-skip-cache** to bypass the cached version of the request.

As an example, when submitting a request to OpenAI, include the header in the following manner:

Request skipping the cachebash
    
    
    # Run `wrangler whoami` to get your account ID to replace $CLOUDFLARE_ACCOUNT_ID,
    # and `wrangler auth token` to get an auth token to replace $CLOUDFLARE_API_TOKEN.
    curl -X POST "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/v1/chat/completions" \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --header "cf-aig-skip-cache: true" \
      --data '{
        "model": "openai/gpt-4.1-mini",
        "messages": [
          {
            "role": "user",
            "content": "how to build a wooden spoon in 3 short steps? give as short as answer as possible"
          }
        ]
      }'

### Cache TTL (cf-aig-cache-ttl)

Cache TTL, or Time To Live, is the duration a cached request remains valid before it expires and is refreshed from the original source. Use `cf-aig-cache-ttl` to set the caching duration in seconds for a request. Including `cf-aig-cache-ttl` with a positive value opts the request into caching even when caching is disabled on the gateway. The minimum TTL is 60 seconds and the maximum TTL is one month.

For example, if you set a TTL of one hour, it means that a request is kept in the cache for an hour. Within that hour, an identical request will be served from the cache instead of the original API. After an hour, the cache expires and the request will go to the original API for a fresh response, and that response will repopulate the cache for the next hour.

As an example, when submitting a request to OpenAI, include the header in the following manner:

Request to be cached for an hourbash
    
    
    # Run `wrangler whoami` to get your account ID to replace $CLOUDFLARE_ACCOUNT_ID,
    # and `wrangler auth token` to get an auth token to replace $CLOUDFLARE_API_TOKEN.
    curl -X POST "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/v1/chat/completions" \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --header "cf-aig-cache-ttl: 3600" \
      --data '{
        "model": "openai/gpt-4.1-mini",
        "messages": [
          {
            "role": "user",
            "content": "how to build a wooden spoon in 3 short steps? give as short as answer as possible"
          }
        ]
      }'

### Custom cache key (cf-aig-cache-key)

The `cf-aig-cache-key` header lets you override the default cache key for a cached request.

`cf-aig-cache-key` does not enable caching on its own. To cache a request with a custom key, either enable default caching on the gateway or include the `cf-aig-cache-ttl` header on the request. If neither a gateway cache TTL nor `cf-aig-cache-ttl` is set, the request is not cached.

Choose a custom key that groups only requests with equivalent responses. Requests with the same custom key share a cached response. When you send a request with a custom key for the first time, you receive a response from the provider. Subsequent requests with the same custom key value return the cached response. If you include `cf-aig-cache-ttl`, the request uses that value for its cache TTL. Otherwise, the request uses the default cache TTL configured for the gateway.

As an example, when submitting a request to OpenAI, include `cf-aig-cache-key` along with `cf-aig-cache-ttl` (or enable default caching on your gateway):

Request with custom cache keybash
    
    
    # Run `wrangler whoami` to get your account ID to replace $CLOUDFLARE_ACCOUNT_ID,
    # and `wrangler auth token` to get an auth token to replace $CLOUDFLARE_API_TOKEN.
    curl -X POST "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/v1/chat/completions" \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --header "cf-aig-cache-key: responseA" \
      --header "cf-aig-cache-ttl: 3600" \
      --data '{
        "model": "openai/gpt-4.1-mini",
        "messages": [
          {
            "role": "user",
            "content": "how to build a wooden spoon in 3 short steps? give as short as answer as possible"
          }
        ]
      }'

AI Gateway caching behavior

Cache in AI Gateway is volatile. If two identical requests are sent simultaneously, the first request may not cache in time for the second request to use it, which may result in the second request retrieving data from the original source.

[PreviousMachine Payments (x402)](https://developers.cloudflare.com/ai-gateway/features/machine-payments/)[NextPrompt caching](https://developers.cloudflare.com/ai-gateway/features/prompt-caching/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-gateway/features/caching.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
