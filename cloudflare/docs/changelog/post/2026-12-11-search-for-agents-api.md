---
url: https://developers.cloudflare.com/changelog/post/2026-12-11-search-for-agents-api/
title: Turn on Search for Agents with the API \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:11.922037+00:00
---

# Turn on Search for Agents with the API · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-11-search-for-agents-api/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 11, 2026

## Turn on Search for Agents with the API

[AI Search](https://developers.cloudflare.com/ai-search/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now turn on [Search for Agents](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/) with the Cloudflare API. Turn on the `search_for_agents` zone setting, then set the new `search_for_agents` field when you create or update an AI Search instance. The instance works in any namespace, and you can send `null` to remove the link.

Turn on the zone setting:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zone Settings Write`

Edit zone settingbash
    
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/search_for_agents" \
    	--request PATCH \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"value": "on"
    	}'

Then link an instance, replacing the example zone ID in the request body with your zone ID:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `AI Search Write`

Update an AI Search instance.bash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/default/instances/$INSTANCE_NAME" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"search_for_agents": {
    				"zone_id": "023e105f4ecef8ad9ca31a8372d0c353",
    				"zone_name": "example.com",
    				"hostname": "example.com"
    		}
    	}'

Learn more in [Turn on Search for Agents with the API](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/#turn-on-search-for-agents-with-the-api).
