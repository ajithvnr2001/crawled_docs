---
url: https://developers.cloudflare.com/pages/functions/examples/ab-testing/
title: A/B testing with middleware \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:45.130408+00:00
---

# A/B testing with middleware · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/examples/ab-testing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /…

[Functions](https://developers.cloudflare.com/pages/functions/)

  4. /Examples
  5. /A/B testing with middleware



# A/B testing with middleware

Set up an A/B test by controlling what page is served based on cookies. This version supports passing the request through to test and control on the origin.

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)
    
    
    const cookieName = "ab-test-cookie";
    const newHomepagePathName = "/test";
    
    const abTest = async (context) => {
    	const url = new URL(context.request.url);
    	// if homepage
    	if (url.pathname === "/") {
    		// if cookie ab-test-cookie=new, serve /test
    		// if cookie ab-test-cookie=current, serve the default homepage
    		// if no cookie is set, split 50% of traffic and set a cookie value to "current" or "new"
    
    		const cookie = context.request.headers.get("cookie");
    		if (cookie && cookie.includes(`${cookieName}=new`)) {
    			// pass the request to /test
    			url.pathname = newHomepagePathName;
    			return context.env.ASSETS.fetch(url);
    		}
    		if (cookie && cookie.includes(`${cookieName}=current`)) {
    			// keep returning visitors in the control group
    			return context.next();
    		}
    
    		const percentage = Math.floor(Math.random() * 100);
    		let version = "current"; // default version
    		// change pathname and version name for 50% of traffic
    		if (percentage < 50) {
    			url.pathname = newHomepagePathName;
    			version = "new";
    		}
    		// get the static file from ASSETS, and attach a cookie
    		const asset = await context.env.ASSETS.fetch(url);
    		const response = new Response(asset.body, asset);
    		response.headers.append("Set-Cookie", `${cookieName}=${version}; path=/`);
    		return response;
    	}
    	return context.next();
    };
    
    export const onRequest = [abTest];

[PreviousAPI reference](https://developers.cloudflare.com/pages/functions/api-reference/)[NextAdding CORS headers](https://developers.cloudflare.com/pages/functions/examples/cors-headers/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/examples/ab-testing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
