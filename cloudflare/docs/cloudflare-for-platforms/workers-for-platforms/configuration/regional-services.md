---
url: https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/configuration/regional-services/
title: Regional Services \u00b7 Cloudflare for Platforms docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:44.329600+00:00
---

# Regional Services · Cloudflare for Platforms docs

> Source: https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/configuration/regional-services/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare for Platforms](https://developers.cloudflare.com/cloudflare-for-platforms/)
  3. /…

[Workers for Platforms](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/)

  4. /Configuration
  5. /Regional Services



# Regional Services

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesConfigure Regional ServicesLimitations and caveatsRelated resources

Workers for Platforms supports [Regional Services](https://developers.cloudflare.com/data-localization/regional-services/), part of the [Data Localization Suite](https://developers.cloudflare.com/data-localization/). When you configure Regional Services on the hostname bound to your [dynamic dispatch Worker](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/configuration/dynamic-dispatch/), Cloudflare restricts Transport Layer Security (TLS) termination and request processing to data centers within your chosen region.

Because your dynamic dispatch Worker invokes user Workers in your dispatch namespace on the same Cloudflare data center, both the dispatch Worker and the user Workers it calls execute only within the configured region.

## Prerequisites

Before you configure Regional Services for Workers for Platforms, ensure that you have:

  * An Enterprise plan with [Regional Services](https://developers.cloudflare.com/data-localization/regional-services/) turned on for your account. Contact your account team if you need this entitlement.
  * A Cloudflare zone where you will bind your dynamic dispatch Worker to a [Custom Domain](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/) or a [proxied](https://developers.cloudflare.com/dns/proxy-status/) hostname with a [Workers Route](https://developers.cloudflare.com/workers/configuration/routing/routes/).
  * A [dispatch namespace](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/get-started/) and a dynamic dispatch Worker ready to deploy.



## Configure Regional Services

Regional Services is configured per hostname using [Regional Hostnames](https://developers.cloudflare.com/data-localization/regional-services/regional-hostnames/). To regionalize your dynamic dispatch Worker and the user Workers it invokes, bind your dispatch Worker to a hostname on your zone, then assign a region to that hostname. If you bind your dispatch Worker to multiple hostnames, configure a Regional Hostname for each hostname you want to regionalize.

  1. **Bind your dynamic dispatch Worker to a hostname on your zone.**

Attach your dispatch Worker to a hostname using either a Custom Domain or a Workers Route with a proxied DNS record.

A Custom Domain automatically creates the DNS record for your hostname.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
         
         import { bindings, defineConfig } from "cf/config";
         import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
         
         export default defineConfig({
         	worker: {
         		name: "my-dispatch-worker",
         		entrypoint,
         		// Set this to today's date
         		compatibilityDate: "2026-12-15",
         		env: {
         			DISPATCHER: bindings.dispatchNamespace({
         				namespace: "my-dispatch-namespace",
         			}),
         		},
         		domains: ["eu.example.com"],
         	},
         });

Wrangler
         
         {
         	"name": "my-dispatch-worker",
         	"main": "src/index.js",
         	// Set this to today's date
         	"compatibility_date": "2026-12-15",
         	"dispatch_namespaces": [
         		{
         			"binding": "DISPATCHER",
         			"namespace": "my-dispatch-namespace"
         		}
         	],
         	"routes": [
         		{
         			"pattern": "eu.example.com",
         			"custom_domain": true
         		}
         	]
         }
         
         name = "my-dispatch-worker"
         main = "src/index.js"
         # Set this to today's date
         compatibility_date = "2026-12-15"
         
         [[dispatch_namespaces]]
         binding = "DISPATCHER"
         namespace = "my-dispatch-namespace"
         
         [[routes]]
         pattern = "eu.example.com"
         custom_domain = true

Create a [proxied](https://developers.cloudflare.com/dns/proxy-status/) DNS record for the hostname on your zone (for example, `eu.example.com`), then bind your dispatch Worker to that route:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
         
         import { bindings, defineConfig, triggers } from "cf/config";
         import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
         
         export default defineConfig({
         	worker: {
         		name: "my-dispatch-worker",
         		entrypoint,
         		// Set this to today's date
         		compatibilityDate: "2026-12-15",
         		env: {
         			DISPATCHER: bindings.dispatchNamespace({
         				namespace: "my-dispatch-namespace",
         			}),
         		},
         		triggers: [
         			triggers.fetch({
         				pattern: "eu.example.com/*",
         				zone: "example.com",
         			}),
         		],
         	},
         });

Wrangler
         
         {
         	"name": "my-dispatch-worker",
         	"main": "src/index.js",
         	// Set this to today's date
         	"compatibility_date": "2026-12-15",
         	"dispatch_namespaces": [
         		{
         			"binding": "DISPATCHER",
         			"namespace": "my-dispatch-namespace"
         		}
         	],
         	"routes": [
         		{
         			"pattern": "eu.example.com/*",
         			"zone_name": "example.com"
         		}
         	]
         }
         
         name = "my-dispatch-worker"
         main = "src/index.js"
         # Set this to today's date
         compatibility_date = "2026-12-15"
         
         [[dispatch_namespaces]]
         binding = "DISPATCHER"
         namespace = "my-dispatch-namespace"
         
         [[routes]]
         pattern = "eu.example.com/*"
         zone_name = "example.com"

  2. **Assign a region to the hostname.**

Configure a Regional Hostname for the hostname bound to your dispatch Worker via the dashboard or the API.

     1. In the Cloudflare dashboard, go to the **DNS** > **Records** page for your zone.

[ Go to **Records** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/dns/records)
     2. Locate or create the proxied DNS record for your dispatch Worker hostname (for example, `eu.example.com`).

     3. From the **Region** dropdown, select the region where you want traffic decrypted and processed (for example, _European Union_ or _United States of America_).

     4. Select **Save**.

First, list the regions available to your account:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `DLS: Write`
     * `DLS: Read`
     * `DNS Read`
     * `DNS Write`
List Regionsbash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/regional_hostnames/regions" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

Then create a Regional Hostname entry for the hostname bound to your dispatch Worker (for example, `eu` for the European Union or `us` for the United States):

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `DLS: Write`
     * `DNS Write`
Create Regional Hostnamebash
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/addressing/regional_hostnames" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"hostname": "eu.example.com",
    		"region_key": "eu"
    	}'

  3. **Verify regionalization.**

Confirm that traffic is processed in your configured region by following [Verify Regional Services behavior](https://developers.cloudflare.com/data-localization/how-to/#verify-regional-services-behavior).




## Limitations and caveats

  * **Code and secrets distribution** : Regional Services restricts where TLS termination and Worker execution occur. Dispatch Worker and user Worker code and secrets are still deployed globally across the Cloudflare network.
  * **Subrequests** : Regional Services applies to incoming requests on your regionalized hostname. It does not regionalize outgoing [subrequests](https://developers.cloudflare.com/workers/platform/limits/#subrequests) made by your dispatch Worker or user Workers to external origins or other services. Refer to [Data Localization limitations](https://developers.cloudflare.com/data-localization/limitations/#regional-services) for details.
  * **Non-HTTP triggers** : Regional Services applies only to HTTP/HTTPS requests arriving on a regionalized hostname. It does not apply to other triggers such as [Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/) or [Queues](https://developers.cloudflare.com/queues/).
  * **Incompatible features** : Regional Services is not compatible with `*.workers.dev` subdomains, [Smart Placement](https://developers.cloudflare.com/workers/configuration/placement/), or [Orange-to-Orange (O2O)](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/saas-customers/how-it-works/).
  * **Storage bindings** : Regional Services controls where Workers execute, not where bound storage services persist data. To restrict storage location, configure jurisdiction settings separately where supported, such as [Durable Objects jurisdictions](https://developers.cloudflare.com/durable-objects/reference/data-location/#restrict-durable-objects-to-a-jurisdiction) or [R2 Jurisdictional Restrictions](https://developers.cloudflare.com/r2/reference/data-location/#jurisdictional-restrictions).
  * **Customer Metadata Boundary** : When using [Customer Metadata Boundary](https://developers.cloudflare.com/data-localization/metadata-boundary/) outside the US, Workers dashboard Metrics and Analytics are unavailable. Use [Logpush](https://developers.cloudflare.com/data-localization/metadata-boundary/logpush-datasets/) to export logs instead.



## Related resources

  * [Regional Services overview](https://developers.cloudflare.com/data-localization/regional-services/)
  * [Configure Regional Hostnames](https://developers.cloudflare.com/data-localization/regional-services/regional-hostnames/)
  * [Configure Workers with Data Localization](https://developers.cloudflare.com/data-localization/how-to/workers/)
  * [Data Localization product compatibility](https://developers.cloudflare.com/data-localization/compatibility/)



[PreviousBindings](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/configuration/bindings/)[NextCustom limits](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/configuration/custom-limits/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-for-platforms/workers-for-platforms/configuration/regional-services.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
