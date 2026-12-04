---
url: https://developers.cloudflare.com/pages/functions/middleware/
title: Middleware \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:44.971634+00:00
---

# Middleware · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/middleware/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /[Functions](https://developers.cloudflare.com/pages/functions/)
  4. /Middleware



# Middleware

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAdd middlewareChain middleware

Middleware is reusable logic that can be run before your [`onRequest`](https://developers.cloudflare.com/pages/functions/api-reference/#onrequests) function. Middlewares are typically utility functions. Error handling, user authentication, and logging are typical candidates for middleware within an application.

## Add middleware

Middleware is similar to standard Pages Functions, but middleware is always defined in a `_middleware.js` (or `_middleware.ts`) file in your project's `/functions` directory. A `_middleware.js` file exports an [`onRequest`](https://developers.cloudflare.com/pages/functions/api-reference/#onrequests) function. The middleware runs on requests that match the route prefix corresponding to its directory under `/functions`, including nested paths. For example, a `functions/users/_middleware.js` file matches requests for `/users`, `/users/nevi`, and `/users/nevi/123`.

If you want to run a middleware on your entire application, including in front of static files, create a `functions/_middleware.js` file.

In `_middleware.js` files, you may export an `onRequest` handler or any of its method-specific variants. The following is an example middleware that handles errors thrown in your project's Pages Functions using the `next()` method available on the request handler's context object:
    
    
    export async function onRequest(context) {
    	try {
    		return await context.next();
    	} catch (err) {
    		return new Response(`${err.message}\n${err.stack}`, { status: 500 });
    	}
    }

## Chain middleware

You can export an array of Pages Functions as your middleware handler. This allows you to chain together multiple middlewares that you want to run. In the following example, `errorHandling` captures errors and `authentication` checks a header before continuing:
    
    
    async function errorHandling(context) {
    	try {
    		return await context.next();
    	} catch (err) {
    		return new Response(`${err.message}\n${err.stack}`, { status: 500 });
    	}
    }
    
    function authentication(context) {
    	if (context.request.headers.get("x-email") !== "admin@example.com") {
    		return new Response("Unauthorized", { status: 403 });
    	}
    
    	return context.next();
    }
    
    export const onRequest = [errorHandling, authentication];

In this example, the `errorHandling` function runs first. It captures any errors in the `authentication` function and any errors in subsequent Pages Functions. (In production, validate signed credentials or use [Cloudflare Access](https://developers.cloudflare.com/pages/functions/plugins/cloudflare-access/) rather than trusting a plain request header.)

[PreviousAdding CORS headers](https://developers.cloudflare.com/pages/functions/examples/cors-headers/)[NextConfiguration](https://developers.cloudflare.com/pages/functions/wrangler-configuration/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/middleware.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
