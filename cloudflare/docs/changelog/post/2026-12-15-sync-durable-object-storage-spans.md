---
url: https://developers.cloudflare.com/changelog/post/2026-12-15-sync-durable-object-storage-spans/
title: Workers tracing \u2014 synchronous Durable Object storage calls no longer emit spans \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:42.545830+00:00
---

# Workers tracing — synchronous Durable Object storage calls no longer emit spans · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-15-sync-durable-object-storage-spans/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 15, 2026

## Workers tracing — synchronous Durable Object storage calls no longer emit spans

[Workers](https://developers.cloudflare.com/workers/)[Durable Objects](https://developers.cloudflare.com/durable-objects/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Workers tracing](https://developers.cloudflare.com/workers/observability/traces/) no longer creates spans for synchronous calls to the [SQLite storage API](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/) in Durable Objects. These calls run against the Durable Object's local database without waiting on I/O, so their spans almost always lasted 0 ms and added many spans to every trace without showing where a request spent its time.

The following spans are no longer emitted:

  * `durable_object_storage_exec`, from `ctx.storage.sql.exec()`
  * `durable_object_storage_ingest`, from `ctx.storage.sql.ingest()`
  * `durable_object_storage_getDatabaseSize`, from `ctx.storage.sql.databaseSize`
  * `durable_object_storage_kv_get`, `durable_object_storage_kv_put`, `durable_object_storage_kv_delete`, and `durable_object_storage_kv_list`, from the synchronous `ctx.storage.kv` methods



Their attributes, including `db.query.text`, `cloudflare.durable_object.response.rows_read`, and `cloudflare.durable_object.response.rows_written`, are no longer recorded either. Spans for asynchronous Durable Object storage calls and alarms are unchanged.

If you relied on these spans, wrap the queries you care about in a [custom span](https://developers.cloudflare.com/workers/observability/traces/custom-spans/). The cursor returned by `sql.exec()` still reports `rowsRead` and `rowsWritten`, so you can record them as attributes:

src/index.jsjs
    
    
    import { DurableObject, tracing } from "cloudflare:workers";
    
    export class Receipts extends DurableObject {
    	getReceipt(id) {
    		const query = "SELECT * FROM receipts WHERE id = ?";
    		return tracing.enterSpan("receipts.get", (span) => {
    			span.setAttribute("db.query.text", query);
    			const cursor = this.ctx.storage.sql.exec(query, id);
    			const row = cursor.toArray()[0];
    			span.setAttribute("db.response.rows_read", cursor.rowsRead);
    			span.setAttribute("db.response.rows_written", cursor.rowsWritten);
    			return row;
    		});
    	}
    }

src/index.tsts
    
    
    import { DurableObject, tracing } from "cloudflare:workers";
    
    export class Receipts extends DurableObject {
    	getReceipt(id: string) {
    		const query = "SELECT * FROM receipts WHERE id = ?";
    		return tracing.enterSpan("receipts.get", (span) => {
    			span.setAttribute("db.query.text", query);
    			const cursor = this.ctx.storage.sql.exec(query, id);
    			const row = cursor.toArray()[0];
    			span.setAttribute("db.response.rows_read", cursor.rowsRead);
    			span.setAttribute("db.response.rows_written", cursor.rowsWritten);
    			return row;
    		});
    	}
    }

For the full list of spans Workers creates automatically, refer to [Spans and attributes](https://developers.cloudflare.com/workers/observability/traces/spans-and-attributes/).
