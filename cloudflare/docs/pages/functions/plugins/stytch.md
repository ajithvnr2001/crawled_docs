---
url: https://developers.cloudflare.com/pages/functions/plugins/stytch/
title: Stytch \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:44.109137+00:00
---

# Stytch · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/plugins/stytch/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /…

[Functions](https://developers.cloudflare.com/pages/functions/)

  4. /[Pages Plugins](https://developers.cloudflare.com/pages/functions/plugins/)
  5. /Stytch



# Stytch

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewInstallationUsage

The Stytch Pages Plugin is a middleware which validates all requests and their `session_token`.

## Installation

npmyarnpnpmbun
    
    
    npm i @cloudflare/pages-plugin-stytch
    
    
    yarn add @cloudflare/pages-plugin-stytch
    
    
    pnpm add @cloudflare/pages-plugin-stytch
    
    
    bun add @cloudflare/pages-plugin-stytch

## Usage
    
    
    import stytchPlugin from "@cloudflare/pages-plugin-stytch";
    import { envs } from "@cloudflare/pages-plugin-stytch/api";
    
    interface Env {
    	STYTCH_PROJECT_ID: string;
    	STYTCH_SECRET: string;
    }
    
    export const onRequest: PagesFunction<Env> = (context) => {
    	return stytchPlugin({
    		project_id: context.env.STYTCH_PROJECT_ID,
    		secret: context.env.STYTCH_SECRET,
    		env: envs.live,
    	})(context);
    };

Store `STYTCH_SECRET` as an encrypted [secret](https://developers.cloudflare.com/pages/functions/bindings/#secrets) in your Pages project rather than hardcoding it in source code or storing it in KV.

The Stytch Plugin takes a single argument, an object with several properties. `project_id` and `secret` are mandatory strings and can be found in [Stytch's dashboard ↗︎](https://stytch.com/dashboard/api-keys). `env` is also a mandatory string, and can be populated with the `envs.test` or `envs.live` variables in the API. By default, the Plugin validates a `session_token` cookie of the incoming request, but you can also optionally pass in a `session_token` or `session_jwt` string yourself if you are using some other mechanism to identify user sessions. Finally, you can also pass in a `session_duration_minutes` in order to extend the lifetime of the session. More information on these parameters can be found in [Stytch's documentation ↗︎](https://stytch.com/docs/api/session-auth).

The validated session response containing user information is made available to subsequent Pages Functions on `data.stytch.session`.

[PreviousStatic Forms](https://developers.cloudflare.com/pages/functions/plugins/static-forms/)[NextTurnstile](https://developers.cloudflare.com/pages/functions/plugins/turnstile/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/plugins/stytch.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
