---
url: https://developers.cloudflare.com/changelog/post/2026-12-08-shallow-fork/
title: Fork a repo at one commit with shallow fork \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:12.175583+00:00
---

# Fork a repo at one commit with shallow fork · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-08-shallow-fork/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 8, 2026

## Fork a repo at one commit with shallow fork

[Artifacts](https://developers.cloudflare.com/artifacts/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Artifacts](https://developers.cloudflare.com/artifacts/) now supports [**shallow fork**](https://developers.cloudflare.com/artifacts/api/rest-api/#shallow-fork-a-repo), which copies the files of one commit into a new repo without any history.

This is great for [platforms that offer starter apps or templates](https://developers.cloudflare.com/artifacts/guides/fork-from-templates/) because it allows you to give every new customer a clean copy of a template at the exact version you choose.

The new repo starts with a single commit. Nothing else from the source is copied: no earlier commits, no other branches or tags, and no deleted files. The copy happens inside Artifacts, so you do not need to download a large repo and push it back in pieces.

For example, here is how to create a customer's repo from the latest version of a `storefront` template. First create an empty repo named `site-123`, then shallow fork the template commit into it:
    
    
    curl --request POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/customers/repos/site-123/shallow-fork" \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--header "Content-Type: application/json" \
    	--data '{
    	  "source": { "namespace": "templates", "name": "storefront" },
    	  "commit": "9f2c1e7a4b8d3f6e0a1c5b9d2e7f4a8c3b6d1e0f"
    	}'
