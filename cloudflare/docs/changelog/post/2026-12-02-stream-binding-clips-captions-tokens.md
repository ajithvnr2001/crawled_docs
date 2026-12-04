---
url: https://developers.cloudflare.com/changelog/post/2026-12-02-stream-binding-clips-captions-tokens/
title: Clip videos, get caption files, and customize signed tokens with the Stream binding \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:41.739538+00:00
---

# Clip videos, get caption files, and customize signed tokens with the Stream binding · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-02-stream-binding-clips-captions-tokens/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 2, 2026

## Clip videos, get caption files, and customize signed tokens with the Stream binding

[Stream](https://developers.cloudflare.com/stream/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

The [Stream binding for Workers](https://developers.cloudflare.com/stream/manage-video-library/bindings/) now supports clipping videos, customizing signed URL tokens, and fetching caption files.

**Clip a video** into a new video from a time range of an existing one:
    
    
    const clip = await env.STREAM.clip("VIDEO_ID", {
    	startTimeSeconds: 10,
    	endTimeSeconds: 40,
    });
    
    
    const clip = await env.STREAM.clip("VIDEO_ID", {
    	startTimeSeconds: 10,
    	endTimeSeconds: 40,
    });

**Customize signed URL tokens** with an expiry, download access, IP and country access rules, or your own signing key, without making an API call:
    
    
    const token = await env.STREAM.video("VIDEO_ID").generateToken({
    	expiresAt: new Date(Date.now() + 30 * 60 * 1000),
    	downloadable: true,
    	accessRules: [
    		{ type: "ip.geoip.country", action: "allow", country: ["US"] },
    		{ type: "any", action: "block" },
    	],
    });
    
    
    const token = await env.STREAM.video("VIDEO_ID").generateToken({
    	expiresAt: new Date(Date.now() + 30 * 60 * 1000),
    	downloadable: true,
    	accessRules: [
    		{ type: "ip.geoip.country", action: "allow", country: ["US"] },
    		{ type: "any", action: "block" },
    	],
    });

**Fetch a caption file** as a WebVTT stream:
    
    
    const vtt = await env.STREAM.video("VIDEO_ID").captions.get("en");
    const response = new Response(vtt, {
    	headers: { "Content-Type": "text/vtt" },
    });
    
    
    const vtt = await env.STREAM.video("VIDEO_ID").captions.get("en");
    const response = new Response(vtt, {
    	headers: { "Content-Type": "text/vtt" },
    });

These methods also work in the binding's local simulation during local development. Refer to [Local development](https://developers.cloudflare.com/stream/manage-video-library/bindings/#local-development) for what the local simulation does not support.
