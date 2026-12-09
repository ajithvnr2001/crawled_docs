---
url: https://developers.cloudflare.com/agents/runtime/routing/authentication/
title: Authentication \u00b7 Cloudflare Agents docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:42.779145+00:00
---

# Authentication · Cloudflare Agents docs

> Source: https://developers.cloudflare.com/agents/runtime/routing/authentication/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Agents](https://developers.cloudflare.com/agents/)
  3. /…

[Runtime](https://developers.cloudflare.com/agents/runtime/)

  4. /[Routing](https://developers.cloudflare.com/agents/runtime/routing/)
  5. /Authentication



# Authentication

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewUse the routing hooksCheck the route, not the URLPick the name on the serverRestrict what a connection can do

Anyone who knows an agent's URL can send it requests. Check the caller in your Worker, before the request reaches the Durable Object. The object then only sees requests you have already allowed.

## Use the routing hooks

`routeAgentRequest()` runs `onBeforeConnect` before it forwards a WebSocket upgrade, and `onBeforeRequest` before it forwards an HTTP request. Both run in the Worker. Each hook can:

  * Return a `Response` to reject the request.
  * Return a new `Request` to replace it, for example to add a header the object trusts.
  * Return nothing to forward the request unchanged.



The `route` argument holds the binding and name the router matched. `route.className` is the matched Durable Object binding name, written as it is in `env` (for example `UserAgent`), not the kebab-case URL segment (`user-agent`). `route.name` is the object's name, exactly as it appears in the URL. The router does not percent-decode it.

Set both hooks. `onBeforeConnect` runs for WebSocket upgrades, and `onBeforeRequest` runs for other requests. If you set only one, the other kind of request is not checked. With the [`cors` option](https://developers.cloudflare.com/agents/runtime/routing/options/#cors) set, `routeAgentRequest()` answers a matched `OPTIONS` preflight request with the CORS headers before either hook runs. The request never reaches the object.

The following example checks both `route.className` and `route.name` in both hooks:

src/index.jsjs
    
    
    import { routeAgentRequest } from "agents/routing";
    
    async function authenticate(request, env) {
    	// Verify a session cookie, a JWT, or an API key here.
    	const token = request.headers.get("Authorization");
    	return token ? { id: "user-123" } : null;
    }
    
    export default {
    	async fetch(request, env) {
    		const check = async (req, route) => {
    			const user = await authenticate(req, env);
    			if (!user) {
    				return new Response("Unauthorized", { status: 401 });
    			}
    			// Each user can only reach the UserAgent named after them.
    			if (route.className !== "UserAgent" || route.name !== user.id) {
    				return new Response("Forbidden", { status: 403 });
    			}
    			const forwarded = new Request(req);
    			forwarded.headers.set("x-user-id", user.id);
    			return forwarded;
    		};
    
    		return (
    			(await routeAgentRequest(request, env, {
    				onBeforeConnect: check,
    				onBeforeRequest: check,
    			})) ?? new Response("Not found", { status: 404 })
    		);
    	},
    };

src/index.tsts
    
    
    import { routeAgentRequest } from "agents/routing";
    
    type User = { id: string };
    
    async function authenticate(request: Request, env: Env): Promise<User | null> {
    	// Verify a session cookie, a JWT, or an API key here.
    	const token = request.headers.get("Authorization");
    	return token ? { id: "user-123" } : null;
    }
    
    export default {
    	async fetch(request: Request, env: Env): Promise<Response> {
    		const check = async (
    			req: Request,
    			route: { className: string; name: string },
    		) => {
    			const user = await authenticate(req, env);
    			if (!user) {
    				return new Response("Unauthorized", { status: 401 });
    			}
    			// Each user can only reach the UserAgent named after them.
    			if (route.className !== "UserAgent" || route.name !== user.id) {
    				return new Response("Forbidden", { status: 403 });
    			}
    			const forwarded = new Request(req);
    			forwarded.headers.set("x-user-id", user.id);
    			return forwarded;
    		};
    
    		return (
    			(await routeAgentRequest(request, env, {
    				onBeforeConnect: check,
    				onBeforeRequest: check,
    			})) ?? new Response("Not found", { status: 404 })
    		);
    	},
    } satisfies ExportedHandler<Env>;

`routeAgentRequest()` matches every Durable Object binding in `env`, so a check on `route.name` alone would let a user reach an object with the same name in another class.

Browsers cannot set an `Authorization` header on a WebSocket upgrade. For WebSocket clients, read a token from a cookie or a query parameter in `onBeforeConnect`. `useAgent` and `AgentClient` accept a `query` option for this.

A header you add in the hook is only trustworthy if clients cannot reach the object any other way. Route every request to the object through the same check.

## Check the route, not the URL

Check the `className` and `name` the hooks receive instead of parsing `request.url` yourself. They are what the router resolved, so the check and the routing always agree on which object a request reaches.

A check in front of `routeAgentRequest()` that reads the pathname itself, for example with `url.pathname.startsWith("/agents/")` and `url.pathname.split("/")[3]`, must parse every URL the same way the router does. The two can disagree. In `agents` 0.35.0 and earlier, the router ignores empty path segments, so it routes `//agents/user-agent/alice` to the object `alice`. That path does not start with `/agents/`, so the pathname check does not run for it.

If your Worker checks the URL before calling `routeAgentRequest()`, move that check into `onBeforeConnect` and `onBeforeRequest`.

For routes that `routeAgentRequest()` does not handle, such as your own URLs, check the caller in the code that serves them. For more information, refer to [Custom routing](https://developers.cloudflare.com/agents/runtime/routing/custom-routing/).

## Pick the name on the server

Instead of checking the name the client sent, you can choose it yourself from the session. The client then never names the object. For more information, refer to [Custom routing](https://developers.cloudflare.com/agents/runtime/routing/custom-routing/#choose-the-object-on-the-server).

If you pick the name on the server and your Worker also calls `routeAgentRequest()`, use its hooks to reject requests for those objects. Otherwise, a client can still reach any of them by name at `/agents/...`.

## Restrict what a connection can do

Authentication decides who reaches the object. Inside the object, the [`WebSockets` capability](https://developers.cloudflare.com/agents/runtime/capabilities/websockets/) can still limit each connection. For example, make viewers' connections [readonly](https://developers.cloudflare.com/agents/runtime/capabilities/websockets/#readonly-connections), so they receive state but cannot change it.

[PreviousRouting options](https://developers.cloudflare.com/agents/runtime/routing/options/)[NextCustom routing](https://developers.cloudflare.com/agents/runtime/routing/custom-routing/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/agents/runtime/routing/authentication.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
