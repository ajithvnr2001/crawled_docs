---
url: https://developers.cloudflare.com/pages/functions/plugins/turnstile/
title: Turnstile \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:43.895049+00:00
---

# Turnstile · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/plugins/turnstile/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /…

[Functions](https://developers.cloudflare.com/pages/functions/)

  4. /[Pages Plugins](https://developers.cloudflare.com/pages/functions/plugins/)
  5. /Turnstile



# Turnstile

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewInstallationUsageProperties

[Turnstile](https://developers.cloudflare.com/turnstile/) is Cloudflare's smart CAPTCHA alternative.

The Turnstile Pages Plugin validates Cloudflare Turnstile tokens.

## Installation

npmyarnpnpmbun
    
    
    npm i @cloudflare/pages-plugin-turnstile
    
    
    yarn add @cloudflare/pages-plugin-turnstile
    
    
    pnpm add @cloudflare/pages-plugin-turnstile
    
    
    bun add @cloudflare/pages-plugin-turnstile

## Usage
    
    
    import turnstilePlugin from "@cloudflare/pages-plugin-turnstile";
    
    interface Env {
    	TURNSTILE_SECRET_KEY: string;
    }
    
    /**
     * POST /register (when mounted in functions/register.ts)
     */
    export const onRequestPost: PagesFunction<Env>[] = [
    	(context) =>
    		turnstilePlugin({
    			// Store your production secret key as an encrypted Pages secret.
    			// For local testing, use a Turnstile dummy test secret key such as
    			// "1x0000000000000000000000000000000AA".
    			secret: context.env.TURNSTILE_SECRET_KEY,
    		})(context),
    	async (context) => {
    		// Request has been validated as coming from a human
    		const formData = await context.request.formData();
    		// Additional solve metadata is available at context.data.turnstile
    		return new Response(
    			`Successfully verified! ${JSON.stringify(context.data.turnstile)}`,
    		);
    	},
    ];

This Plugin only exposes a single route to verify an incoming Turnstile response in a `POST` request as the `cf-turnstile-response` parameter. It is available wherever it is mounted. In the example above, mounting it in `functions/register.ts` validates requests to `/register`.

For local development and automated tests, refer to [Turnstile dummy secret keys](https://developers.cloudflare.com/turnstile/troubleshooting/testing/).

## Properties

The Plugin is mounted with a single object parameter with the following properties:

  * `secret` (mandatory): Found in the [Turnstile dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/turnstile). Store this value as an encrypted [secret](https://developers.cloudflare.com/pages/functions/bindings/#secrets) in your Pages project.
  * `response` (optional): The Turnstile token string to verify. If omitted, the plugin extracts the `cf-turnstile-response` value from a `multipart/form-data` request.
  * `remoteip` (optional): The requester's IP address string. Defaults to the `CF-Connecting-IP` header of the request.
  * `onError` (optional): A function that takes the Pages Function context object and returns a `Promise` of a `Response`. By default, it returns a human-readable error `Response`.



`context.data.turnstile` is populated in subsequent Pages Functions (including for the `onError` function) with [the Turnstile Siteverify response object](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/).

[PreviousStytch](https://developers.cloudflare.com/pages/functions/plugins/stytch/)[NextCommunity Plugins](https://developers.cloudflare.com/pages/functions/plugins/community-plugins/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/plugins/turnstile.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
