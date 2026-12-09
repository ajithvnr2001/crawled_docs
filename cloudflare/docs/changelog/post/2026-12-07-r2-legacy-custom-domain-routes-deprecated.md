---
url: https://developers.cloudflare.com/changelog/post/2026-12-07-r2-legacy-custom-domain-routes-deprecated/
title: Legacy R2 custom domain API routes deprecated \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.796964+00:00
---

# Legacy R2 custom domain API routes deprecated · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-07-r2-legacy-custom-domain-routes-deprecated/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 7, 2026

## Legacy R2 custom domain API routes deprecated

[R2](https://developers.cloudflare.com/r2/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

The legacy R2 custom domain API routes under `/accounts/{account_id}/r2/buckets/{bucket_name}/custom_domains` are deprecated and will stop working on June 30, 2027. The [R2 custom domains API](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/domains/subresources/custom/) under `/domains/custom` replaces them. It also returns whether each domain is enabled and lets you set TLS options.

#### What you need to do

Update the URL path from `/custom_domains` to `/domains/custom` for listing, attaching, and removing custom domains.

The replacement attach route also requires `enabled` and `zoneId` in the request body. The legacy route never enabled the domain, so send `enabled: false` to keep the previous behavior. If you sent `zoneTag`, send `zoneId` instead:

Attach Custom Domain To Bucketbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/domains/custom" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"domain": "assets.example.com",
    		"zoneId": "<ZONE_ID>",
    		"enabled": false
    	}'

Successful responses from the legacy routes now include a `Deprecation` header and a `Link` header (`rel="successor-version"`) that points to the replacement's API documentation.

For the full list of affected endpoints, refer to [API deprecations](https://developers.cloudflare.com/fundamentals/api/reference/deprecations/). To set up a custom domain for a bucket, refer to [Public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/#custom-domains).
