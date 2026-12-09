---
url: https://developers.cloudflare.com/changelog/post/2026-12-08-manage-snapshots/
title: List, get, and delete Container snapshots \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:12.119711+00:00
---

# List, get, and delete Container snapshots · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-08-manage-snapshots/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 8, 2026

## List, get, and delete Container snapshots

[Containers](https://developers.cloudflare.com/containers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now list, get, and delete [Container snapshots](https://developers.cloudflare.com/containers/guides/snapshots/) with the Cloudflare CLI (`cf`) and the Cloudflare API. Previously, you could create and restore snapshots from a Durable Object, but had to track snapshot IDs yourself and could not delete snapshots before they expired.

List the snapshots in your account, optionally for one Container application, and delete the ones you no longer need:
    
    
    cf containers snapshots list --application-id <APPLICATION_ID>
    cf containers snapshots delete <SNAPSHOT_ID>
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/snapshots?application_id=$APPLICATION_ID" \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/snapshots/$SNAPSHOT_ID" \
    	--request DELETE \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

Deleting a snapshot is permanent. A snapshot that other snapshots are built on cannot be deleted until its child snapshots are deleted.

To learn more, refer to [Manage snapshots](https://developers.cloudflare.com/containers/guides/snapshots/#manage-snapshots).
