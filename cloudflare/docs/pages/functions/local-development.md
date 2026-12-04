---
url: https://developers.cloudflare.com/pages/functions/local-development/
title: Local development \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:44.876942+00:00
---

# Local development · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/local-development/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /[Functions](https://developers.cloudflare.com/pages/functions/)
  4. /Local development



# Local development

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewInstall WranglerRun your Pages project locally HTTPS supportAttach bindings to local developmentAdditional Wrangler configuration

Run your Pages application locally with our Wrangler Command Line Interface (CLI).

## Install Wrangler

To get started with Wrangler, refer to the [Install/Update Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/).

## Run your Pages project locally

The main command for local development on Pages is `wrangler pages dev`. This will let you run your Pages application locally, which includes serving static assets and running your Functions.

With your folder of static assets set up, run the following command to start local development:
    
    
    npx wrangler pages dev <DIRECTORY-OF-ASSETS>

This starts serving your Pages project. You can press `b` to open the browser on your local site (available by default at `http://localhost:8788`).

Note

If you have a [Wrangler configuration file](https://developers.cloudflare.com/pages/functions/wrangler-configuration/) configured for your Pages project, you can run [`wrangler pages dev`](https://developers.cloudflare.com/workers/wrangler/commands/pages/#pages-dev) without specifying a directory.

### HTTPS support

To serve your local development server over HTTPS with a self-signed certificate, set `local_protocol` in your [Wrangler configuration file](https://developers.cloudflare.com/pages/functions/wrangler-configuration/#local-development-settings) or pass the `--local-protocol=https` argument to [`wrangler pages dev`](https://developers.cloudflare.com/workers/wrangler/commands/pages/#pages-dev):
    
    
    npx wrangler pages dev --local-protocol=https <DIRECTORY-OF-ASSETS>

## Attach bindings to local development

To attach a binding to local development, refer to [Bindings](https://developers.cloudflare.com/pages/functions/bindings/) and find the Cloudflare Developer Platform resource you want to work with.

## Additional Wrangler configuration

If you are using a Wrangler configuration file in your project, you can configure dev server values such as `ip`, `port`, and `local_protocol`. For more information, refer to [configuring local development settings](https://developers.cloudflare.com/pages/functions/wrangler-configuration/#local-development-settings).

[PreviousConfiguration](https://developers.cloudflare.com/pages/functions/wrangler-configuration/)[NextBindings](https://developers.cloudflare.com/pages/functions/bindings/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/local-development.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
