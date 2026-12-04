---
url: https://developers.cloudflare.com/changelog/post/2026-12-03-event-subscriptions/
title: Subscribe to Stream events with Queues \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:41.856886+00:00
---

# Subscribe to Stream events with Queues · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-03-event-subscriptions/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 3, 2026

## Subscribe to Stream events with Queues

[Stream](https://developers.cloudflare.com/stream/)[Queues](https://developers.cloudflare.com/queues/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now subscribe to [Stream](https://developers.cloudflare.com/stream/) events through [Queues event subscriptions](https://developers.cloudflare.com/queues/event-subscriptions/) and receive them on a queue. Process them with a Worker or an [HTTP pull consumer](https://developers.cloudflare.com/queues/configuration/pull-consumers/) to publish videos when they are ready, react to live broadcasts starting or stopping, or track caption and download progress.

Unlike webhooks, which send a fixed set of events to one URL, event subscriptions let you choose which events you receive and route them to multiple destinations. Create one subscription per queue to send different events to different consumers.

Stream publishes 14 event types across your account:

  * **Videos** : `video_state.ready`, `video_state.updated`, `video_state.errored`
  * **Live inputs** : `live_input.connected`, `live_input.disconnected`, `live_input.errored`
  * **Captions** : `caption.created`, `caption.updated`, `caption.ready`, `caption.deleted`
  * **Downloads** : `download.created`, `download.updated`, `download.ready`, `download.deleted`



To create a subscription, run the following command:

npmyarnpnpm
    
    
    npx wrangler queues subscription create <QUEUE_NAME> --source stream --events video_state.ready,live_input.connected
    
    
    yarn wrangler queues subscription create <QUEUE_NAME> --source stream --events video_state.ready,live_input.connected
    
    
    pnpm wrangler queues subscription create <QUEUE_NAME> --source stream --events video_state.ready,live_input.connected

Refer to [Stream event subscriptions](https://developers.cloudflare.com/stream/event-subscriptions/) for all event types and example payloads.
