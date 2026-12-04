---
url: https://developers.cloudflare.com/pages/functions/plugins/hcaptcha/
title: hCaptcha \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:44.670814+00:00
---

# hCaptcha · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/plugins/hcaptcha/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /…

[Functions](https://developers.cloudflare.com/pages/functions/)

  4. /[Pages Plugins](https://developers.cloudflare.com/pages/functions/plugins/)
  5. /hCaptcha



# hCaptcha

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewInstallationUsage

The hCaptcha Pages Plugin validates hCaptcha tokens.

## Installation

npmyarnpnpmbun
    
    
    npm i @cloudflare/pages-plugin-hcaptcha
    
    
    yarn add @cloudflare/pages-plugin-hcaptcha
    
    
    pnpm add @cloudflare/pages-plugin-hcaptcha
    
    
    bun add @cloudflare/pages-plugin-hcaptcha

## Usage
    
    
    import hCaptchaPlugin from "@cloudflare/pages-plugin-hcaptcha";
    
    interface Env {
    	HCAPTCHA_SECRET: string;
    	HCAPTCHA_SITEKEY: string;
    }
    
    export const onRequestPost: PagesFunction<Env>[] = [
    	(context) =>
    		hCaptchaPlugin({
    			// Store your production secret key as an encrypted Pages secret
    			// and your matching sitekey as an environment variable.
    			secret: context.env.HCAPTCHA_SECRET,
    			sitekey: context.env.HCAPTCHA_SITEKEY,
    		})(context),
    	async (context) => {
    		// Request has been validated as coming from a human
    
    		const formData = await context.request.formData();
    
    		// Store user credentials
    
    		return new Response("Successfully registered!");
    	},
    ];

This Plugin only exposes a single route. It will be available wherever it is mounted. In the above example, because it is mounted in `functions/register.ts`, it will validate requests to `/register`. The Plugin is mounted with a single object parameter with the following properties.

[`secret` ↗︎](https://dashboard.hcaptcha.com/settings) (mandatory) and [`sitekey` ↗︎](https://dashboard.hcaptcha.com/sites) (optional) can both be found in your hCaptcha dashboard. Store `secret` as an encrypted [secret](https://developers.cloudflare.com/pages/functions/bindings/#secrets) in your Pages project.

`response` and `remoteip` are optional strings. `response` is the hCaptcha token to verify (defaults to extracting `h-captcha-response` from a `multipart/form-data` request). `remoteip` should be the requester's IP address (defaults to the `CF-Connecting-IP` header of the request).

`onError` is an optional function which takes the Pages Function context object and returns a `Promise` of a `Response`. By default, it will return a human-readable error `Response`.

`data.hCaptcha` will be populated in subsequent Pages Functions (including for the `onError` function) with [the hCaptcha response object ↗︎](https://docs.hcaptcha.com/#verify-the-user-response-server-side).

[PreviousGraphQL](https://developers.cloudflare.com/pages/functions/plugins/graphql/)[NextHoneycomb](https://developers.cloudflare.com/pages/functions/plugins/honeycomb/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/plugins/hcaptcha.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
