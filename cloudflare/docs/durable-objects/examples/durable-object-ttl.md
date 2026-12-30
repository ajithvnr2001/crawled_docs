---
url: https://developers.cloudflare.com/durable-objects/examples/durable-object-ttl/
title: Durable Object Time To Live \u00b7 Cloudflare Durable Objects docs
method: scrapling+scrapegraph
fetched_at: 2026-12-30T09:06:22.569790+00:00
---

# Durable Object Time To Live · Cloudflare Durable Objects docs

> Source: https://developers.cloudflare.com/durable-objects/examples/durable-object-ttl/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Durable Objects](https://developers.cloudflare.com/durable-objects/)
  3. /Examples
  4. /Durable Object Time To Live



# Durable Object Time To Live

Implement a Time To Live (TTL) to expire persisted state in a Durable Object after inactivity.

Last updated Dec 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Use `alarms` to implement a Time To Live (TTL) that expires persisted state in a Durable Object after a period of inactivity. This example extends the TTL on every incoming request and deletes persisted storage when the alarm fires. You can adapt when the alarm resets to match your use case.

Calling [`deleteAll()`](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/#deleteall) clears persisted storage, but it does not delete or shut down the Durable Object instance. The Durable Object ID remains routable, and the object may stay warm in memory until Cloudflare evicts it for inactivity. If your Durable Object caches expiring data in class fields or other in-memory state, clear or invalidate that in-memory state in `alarm()` as well. For more information on eviction and in-memory state, refer to [Durable Object lifecycle](https://developers.cloudflare.com/durable-objects/concepts/durable-object-lifecycle/).

Be careful when calling `setAlarm` in the Durable Object class constructor

In this example the TTL is extended upon every new fetch request to the Durable Object. It might be tempting to instead extend the TTL in the constructor of the Durable Object. This is not advised because the Durable Object's constructor will be called before invoking the alarm handler if the alarm wakes the Durable Object up from hibernation. This approach will naively result in the constructor continually extending the TTL without running the alarm handler. If you must call `setAlarm` in the Durable Object class constructor be sure to check that there is no alarm previously set.
    
    
    import { DurableObject } from "cloudflare:workers";
    
    // Durable Object
    export class MyDurableObject extends DurableObject {
      // Time To Live (TTL) in milliseconds
      timeToLiveMs = 1000;
    
      constructor(ctx, env) {
        super(ctx, env);
      }
    
      async fetch(_request) {
        // Extend the persisted-state TTL on every incoming request.
        await this.ctx.storage.setAlarm(Date.now() + this.timeToLiveMs);
        ...
       }
    
      async alarm() {
        // Clear persisted storage. Also reset any cached in-memory state here.
        await this.ctx.storage.deleteAll();
      }
    }
    
    // Worker
    export default {
      async fetch(request, env) {
        const stub = env.MY_DURABLE_OBJECT.getByName("foo");
        return await stub.fetch(request);
      },
    };
    
    
    import { DurableObject } from "cloudflare:workers";
    
    export interface Env {
      MY_DURABLE_OBJECT: DurableObjectNamespace<MyDurableObject>;
    }
    
    // Durable Object
    export class MyDurableObject extends DurableObject {
      // Time To Live (TTL) in milliseconds
      timeToLiveMs = 1000;
    
      constructor(ctx: DurableObjectState, env: Env) {
        super(ctx, env);
      }
    
      async fetch(_request: Request) {
        // Extend the persisted-state TTL on every incoming request.
        await this.ctx.storage.setAlarm(Date.now() + this.timeToLiveMs);
        ...
       }
    
      async alarm() {
        // Clear persisted storage. Also reset any cached in-memory state here.
        await this.ctx.storage.deleteAll();
      }
    }
    
    // Worker
    export default {
      async fetch(request, env) {
        const stub = env.MY_DURABLE_OBJECT.getByName("foo");
        return await stub.fetch(request);
      },
    } satisfies ExportedHandler<Env>;
    
    
    from workers import DurableObject, Response, WorkerEntrypoint
    import time
    
    # Durable Object
    class MyDurableObject(DurableObject):
    	# Time To Live (TTL) in milliseconds
    	timeToLiveMs = 1000
    
    	def __init__(self, ctx, env):
    		super().__init__(ctx, env)
    
    	async def fetch(self, _request):
    		# Extend the persisted-state TTL on every incoming request.
    		await self.ctx.storage.setAlarm(int(time.time() * 1000) + self.timeToLiveMs)
    		...
    
    	async def alarm(self):
    		# Clear persisted storage. Also reset any cached in-memory state here.
    		await self.ctx.storage.deleteAll()
    
    # Worker
    class Default(WorkerEntrypoint):
    	async def fetch(self, request):
    		stub = self.env.MY_DURABLE_OBJECT.getByName("foo")
    		return await stub.fetch(request)

To test and deploy this example, configure your Wrangler file to include a Durable Object [binding](https://developers.cloudflare.com/durable-objects/get-started/#4-configure-durable-object-bindings) and [migration](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/) based on the namespace and class name chosen previously.
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "durable-object-ttl",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	"durable_objects": {
    		"bindings": [
    			{
    				"name": "MY_DURABLE_OBJECT",
    				"class_name": "MyDurableObject"
    			}
    		]
    	},
    	"migrations": [
    		{
    			"tag": "v1",
    			"new_sqlite_classes": [
    				"MyDurableObject"
    			]
    		}
    	]
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "durable-object-ttl"
    main = "src/index.ts"
    upload_source_maps = true
    
    [[durable_objects.bindings]]
    name = "MY_DURABLE_OBJECT"
    class_name = "MyDurableObject"
    
    [[migrations]]
    tag = "v1"
    new_sqlite_classes = [ "MyDurableObject" ]

[PreviousUse the Alarms API](https://developers.cloudflare.com/durable-objects/examples/alarms-api/)[NextUse Workers KV from Durable Objects](https://developers.cloudflare.com/durable-objects/examples/use-kv-from-durable-objects/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/durable-objects/examples/durable-object-ttl.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
