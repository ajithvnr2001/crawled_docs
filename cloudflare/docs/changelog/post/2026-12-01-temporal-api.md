---
url: https://developers.cloudflare.com/changelog/post/2026-12-01-temporal-api/
title: The Temporal API is now available in Workers \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:36.623924+00:00
---

# The Temporal API is now available in Workers · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-01-temporal-api/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 1, 2026

## The Temporal API is now available in Workers

[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Workers now support the [Temporal API ↗︎](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal), the modern JavaScript standard for dates and times. You can convert between time zones, do calendar-correct date arithmetic, and work with plain dates and times, without bundling a date library such as Moment.js, Luxon, or date-fns.

Temporal will be turned on for Workers with a [compatibility date](https://developers.cloudflare.com/workers/configuration/compatibility-dates/) of `2026-12-01` or later. To use it with an earlier compatibility date, add the [`temporal`](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#enable-the-temporal-api) compatibility flag:
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "compatibility_flags": [
        "temporal"
      ]
    }
    
    
    compatibility_flags = ["temporal"]

This example shows the time a meeting starts in the visitor's time zone, using the time zone Cloudflare detects for the request:

src/index.jsjs
    
    
    export default {
    	async fetch(request) {
    		const timeZone = request.cf?.timezone ?? "UTC";
    
    		const meeting = Temporal.ZonedDateTime.from(
    			"2026-12-15T09:30[America/New_York]",
    		);
    		const local = meeting.withTimeZone(timeZone);
    
    		return new Response(
    			`The meeting starts at ${local.toPlainTime()} on ${local.toPlainDate()} (${timeZone}).`,
    		);
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(request): Promise<Response> {
    		const timeZone = request.cf?.timezone ?? "UTC";
    
    		const meeting = Temporal.ZonedDateTime.from(
    			"2026-12-15T09:30[America/New_York]",
    		);
    		const local = meeting.withTimeZone(timeZone);
    
    		return new Response(
    			`The meeting starts at ${local.toPlainTime()} on ${local.toPlainDate()} (${timeZone}).`,
    		);
    	},
    } satisfies ExportedHandler;

For the full API, refer to the [Temporal documentation on MDN ↗︎](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal).
