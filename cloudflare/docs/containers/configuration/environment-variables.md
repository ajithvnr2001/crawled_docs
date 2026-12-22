---
url: https://developers.cloudflare.com/containers/configuration/environment-variables/
title: Environment Variables \u00b7 Cloudflare Containers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:16.688429+00:00
---

# Environment Variables · Cloudflare Containers docs

> Source: https://developers.cloudflare.com/containers/configuration/environment-variables/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Containers](https://developers.cloudflare.com/containers/)
  3. /Configuration
  4. /Environment Variables



# Environment Variables

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRuntime environment variablesUser-defined environment variables

## Runtime environment variables

The container runtime automatically sets the following variables:

  * `CLOUDFLARE_APPLICATION_ID` \- the ID of the Containers application
  * `CLOUDFLARE_COUNTRY_A2` \- the [ISO 3166-1 Alpha 2 code ↗︎](https://www.iso.org/obp/ui/#search/code/) of a country the container is placed in
  * `CLOUDFLARE_LOCATION` \- a name of a location the container is placed in
  * `CLOUDFLARE_REGION` \- a region name
  * `CLOUDFLARE_DURABLE_OBJECT_ID` \- the ID of the Durable Object instance that the container is bound to. You can use this to identify particular container instances on the dashboard.



## User-defined environment variables

Pass environment variables in the `env` option when you start a container instance with [`ctx.container.start()`](https://developers.cloudflare.com/containers/api/durable-object-container/#start):
    
    
    const container = this.ctx.container;
    container.start({
    	image: container.images.base,
    	enableInternet: false,
    	env: {
    		MY_CUSTOM_VAR: "value",
    		ANOTHER_VAR: "another_value",
    	},
    });

In production, processes that you start with [`exec()`](https://developers.cloudflare.com/containers/api/durable-object-container/#exec) do not receive these variables, except `PATH`. Local Docker development can inherit them. To make your code work in both environments, pass the variables in the `env` option of `exec()`.

Outbound HTTPS interception

If you use `NODE_EXTRA_CA_CERTS` to [trust the outbound HTTPS interception CA](https://developers.cloudflare.com/containers/configuration/outbound-traffic/#trust-the-ca-certificate), set it before Node.js starts. For the main container process, set it in your Dockerfile with `ENV`, in the entrypoint, or in the `env` option of `start()`. For a process that you launch with `exec()`, pass it in the `env` option of that call.

More details about defining environment variables and secrets can be found in [this example](https://developers.cloudflare.com/containers/examples/env-vars-and-secrets).

[PreviousConnect to Workers and Bindings](https://developers.cloudflare.com/containers/configuration/workers-connections/)[NextScaling and Routing](https://developers.cloudflare.com/containers/configuration/scaling-and-routing/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/containers/configuration/environment-variables.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
