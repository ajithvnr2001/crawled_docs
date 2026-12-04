---
url: https://developers.cloudflare.com/pages/how-to/use-worker-for-ab-testing-in-pages/
title: Use Pages Functions for A/B testing \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:43.579189+00:00
---

# Use Pages Functions for A/B testing · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/how-to/use-worker-for-ab-testing-in-pages/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /How to
  4. /Use Pages Functions for A/B testing



# Use Pages Functions for A/B testing

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewOverviewSet up your Pages FunctionAdd middleware logicSet up conditional logicDeploy to Cloudflare Pages

In this guide, you will learn how to use [Pages Functions](https://developers.cloudflare.com/pages/functions/) for A/B testing in your Pages projects. A/B testing is a user experience research methodology applied when comparing two or more versions of a web page or application. With A/B testing, you can serve two or more versions of a webpage to users and divide traffic to your site.

## Overview

Configuring different versions of your application for A/B testing will be unique to your specific use case. For all developers, A/B testing setup can be simplified into a few helpful principles.

Depending on the number of application versions you have (this guide uses two), you can assign your users into experimental groups. The experimental groups in this guide are the base route `/` and the test route `/test`.

To ensure that a user remains in the group you have given, you will set and store a cookie in the browser and depending on the cookie value you have set, the corresponding route will be served.

## Set up your Pages Function

In your project, you can handle the logic for A/B testing using [Pages Functions](https://developers.cloudflare.com/pages/functions/). Pages Functions allows you to handle server logic from within your Pages project.

To begin:

  1. Go to your Pages project directory on your local machine.
  2. Create a `/functions` directory. Your application server logic will live in the `/functions` directory.



## Add middleware logic

Pages Functions have utility functions that can reuse chunks of logic which are executed before and/or after route handlers. These are called [middleware](https://developers.cloudflare.com/pages/functions/middleware/). Following this guide, middleware will allow you to intercept requests to your Pages project before they reach your site.

In your `/functions` directory, create a `_middleware.js` file.

Note

When you create your `_middleware.js` file at the base of your `/functions` folder, the middleware will run for all routes on your project. Learn more about [middleware routing](https://developers.cloudflare.com/pages/functions/middleware/).

Following the Functions naming convention, the `_middleware.js` file exports an `onRequest` handler that receives the request `context` (containing `request`, `env`, and `next`).
    
    
    const abTest = async (context) => {
    	/*
      Todo:
      1. Conditional statements to check for the cookie
      2. Assign cookies based on percentage, then serve
      */
    };
    
    export const onRequest = [abTest];

To set the cookie, create the `cookieName` variable and assign any value. Then create the `newHomepagePathName` variable and assign it `/test`:
    
    
    const cookieName = "ab-test-cookie";
    const newHomepagePathName = "/test";
    
    const abTest = async (context) => {
    	/*
      Todo:
      1. Conditional statements to check for the cookie
      2. Assign cookie based on percentage then serve
      */
    };
    
    export const onRequest = [abTest];

## Set up conditional logic

Based on the URL pathname, check whether the cookie is already set to `new` (serve `newHomepagePathName`) or `current` (keep the visitor in the control group by calling `context.next()`).
    
    
    const cookieName = "ab-test-cookie";
    const newHomepagePathName = "/test";
    
    const abTest = async (context) => {
    	/*
      Todo:
      1. Assign cookies based on randomly generated percentage, then serve
      */
    
    	const url = new URL(context.request.url);
    	if (url.pathname === "/") {
    		// If cookie ab-test-cookie=new, serve /test
    		// If cookie ab-test-cookie=current, serve the default homepage
    		const cookie = context.request.headers.get("cookie");
    		if (cookie && cookie.includes(`${cookieName}=new`)) {
    			url.pathname = newHomepagePathName;
    			return context.env.ASSETS.fetch(url);
    		}
    		if (cookie && cookie.includes(`${cookieName}=current`)) {
    			return context.next();
    		}
    	}
    };
    
    export const onRequest = [abTest];

If no cookie is present, assign one. Generate a percentage (from `0` to `99`) using `Math.floor(Math.random() * 100)`. Your default cookie version is given a value of `current`.

If the percentage generated is lower than `50`, assign the cookie version to `new` and update `url.pathname` to `/test`. Fetch the static asset with `context.env.ASSETS.fetch(url)`, clone the response to attach the `Set-Cookie` header, and return it. For all non-homepage routes, pass the request to `context.next()`. This results in 50% of new visitors getting the `/test` homepage while keeping returning visitors in their assigned group.

The `env.ASSETS.fetch()` function allows you to send the user to a modified path defined through the `url` parameter. `env` is the object that contains your environment variables and bindings. `ASSETS` is a default Function binding that allows communication between your Function and Pages' asset-serving resource. `fetch()` calls the Pages asset-serving resource and returns the asset (`/test` homepage) to your website's visitor.

Binding

A Function is a Worker that executes on your Pages project to add dynamic functionality. A binding is how your Function (Worker) interacts with external resources. A binding is a runtime variable that the Workers runtime provides to your code.
    
    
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

## Deploy to Cloudflare Pages

After you have set up your `functions/_middleware.js` file in your project, you are ready to deploy with Pages. Push your project changes to GitHub or GitLab.

After you have deployed your application, review your middleware Function:

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select your Pages project > **Settings** > **Functions**.




[PreviousUse Direct Upload with continuous integration](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/)[NextLimits](https://developers.cloudflare.com/pages/platform/limits/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/how-to/use-worker-for-ab-testing-in-pages.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
