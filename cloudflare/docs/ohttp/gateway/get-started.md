---
url: https://developers.cloudflare.com/ohttp/gateway/get-started/
title: Get Started \u00b7 Cloudflare Oblivious HTTP Suite docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:48.847175+00:00
---

# Get Started · Cloudflare Oblivious HTTP Suite docs

> Source: https://developers.cloudflare.com/ohttp/gateway/get-started/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Oblivious HTTP Suite](https://developers.cloudflare.com/ohttp/)
  3. /[OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/)
  4. /Get Started



# Get Started

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewEnsure your zone is on a Pro, Business, or Enterprise planTurn on an OHTTP Gateway on your zoneConfigure your relayConfigure your client ResourcesReview your application

A Cloudflare OHTTP Gateway implementation consists of four main parts:

  1. A client, configured to send and receive OHTTP
  2. An OHTTP relay, operated by a non-Cloudflare entity
  3. The Cloudflare OHTTP Gateway
  4. Your app backend



## Ensure your zone is on a Pro, Business, or Enterprise plan

OHTTP Gateway is a [zone-level product](https://developers.cloudflare.com/fundamentals/concepts/accounts-and-zones/). Today, OHTTP Gateway is available only on paid zones. If you do not yet have a Pro, Business, or Enterprise Contract CDN plan for the zone on which you would like to use OHTTP Gateway, upgrade your zone subscription in the [Cloudflare Dashboard ↗︎](https://dash.cloudflare.com/).

## Turn on an OHTTP Gateway on your zone

Option 1: In the Cloudflare dashboard, go to the zone on which you would like to use OHTTP Gateway. Find the OHTTP Gateway page, and select **Enable OHTTP Gateway**.

Option 2: Enable OHTTP Gateway with an [API call](https://developers.cloudflare.com/api/ohttp-gateway/enablement/methods/create/?lang=cf).
    
    
    cf ohttp-gateway enablement create

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zone Settings Write`

Enable OHTTP Gatewaybash
    
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/ohttp-gateway" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
    
    
    import Cloudflare from "cloudflare";
    
    const client = new Cloudflare({
    	apiToken: process.env["CLOUDFLARE_API_TOKEN"], // This is the default and can be omitted
    });
    
    const ohttpGateway = await client.zones.ohttpGateway.create({
    	zone_id: "023e105f4ecef8ad9ca31a8372d0c353",
    });
    
    console.log(ohttpGateway);
    
    
    import Cloudflare from "cloudflare";
    
    const client = new Cloudflare({
    	apiToken: process.env["CLOUDFLARE_API_TOKEN"], // This is the default and can be omitted
    });
    
    const ohttpGateway = await client.zones.ohttpGateway.create({
    	zone_id: "023e105f4ecef8ad9ca31a8372d0c353",
    });
    
    console.log(ohttpGateway);
    
    
    import os
    from cloudflare import Cloudflare
    
    client = Cloudflare(
        api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
    )
    ohttp_gateway = client.zones.ohttp_gateway.create(
        zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    )
    print(ohttp_gateway)
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"os"
    
    	"github.com/cloudflare/cloudflare-go/v7"
    	"github.com/cloudflare/cloudflare-go/v7/option"
    	"github.com/cloudflare/cloudflare-go/v7/zones"
    )
    
    func main() {
    	client := cloudflare.NewClient(
    		option.WithAPIToken(os.Getenv("CLOUDFLARE_API_TOKEN")),
    	)
    	ohttpGateway, err := client.Zones.OhttpGateway.New(context.TODO(), zones.OhttpGatewayNewParams{
    		ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    	})
    	if err != nil {
    		panic(err.Error())
    	}
    	fmt.Printf("%+v\n", ohttpGateway)
    }

Response example
    
    
    {
    	"errors": [],
    	"messages": [],
    	"result": "on",
    	"success": true
    }

You can also confirm that the OHTTP Gateway is enabled on your zone via the [API](https://developers.cloudflare.com/api/ohttp-gateway/enablement/methods/get/?lang=cf):
    
    
    cf ohttp-gateway enablement get

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zone Settings Read`

Get OHTTP Gateway enablementbash
    
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/ohttp-gateway" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
    
    
    import Cloudflare from "cloudflare";
    
    const client = new Cloudflare({
    	apiToken: process.env["CLOUDFLARE_API_TOKEN"], // This is the default and can be omitted
    });
    
    const ohttpGateway = await client.zones.ohttpGateway.get({
    	zone_id: "023e105f4ecef8ad9ca31a8372d0c353",
    });
    
    console.log(ohttpGateway);
    
    
    import Cloudflare from "cloudflare";
    
    const client = new Cloudflare({
    	apiToken: process.env["CLOUDFLARE_API_TOKEN"], // This is the default and can be omitted
    });
    
    const ohttpGateway = await client.zones.ohttpGateway.get({
    	zone_id: "023e105f4ecef8ad9ca31a8372d0c353",
    });
    
    console.log(ohttpGateway);
    
    
    import os
    from cloudflare import Cloudflare
    
    client = Cloudflare(
        api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
    )
    ohttp_gateway = client.zones.ohttp_gateway.get(
        zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    )
    print(ohttp_gateway)
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"os"
    
    	"github.com/cloudflare/cloudflare-go/v7"
    	"github.com/cloudflare/cloudflare-go/v7/option"
    	"github.com/cloudflare/cloudflare-go/v7/zones"
    )
    
    func main() {
    	client := cloudflare.NewClient(
    		option.WithAPIToken(os.Getenv("CLOUDFLARE_API_TOKEN")),
    	)
    	ohttpGateway, err := client.Zones.OhttpGateway.Get(context.TODO(), zones.OhttpGatewayGetParams{
    		ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    	})
    	if err != nil {
    		panic(err.Error())
    	}
    	fmt.Printf("%+v\n", ohttpGateway)
    }

Response example
    
    
    {
    	"errors": [],
    	"messages": [],
    	"result": "on",
    	"success": true
    }

## Configure your relay

Configure your OHTTP relay to forward requests from clients onto your gateway. Your gateway URL will be `https://example.com/.well-known/ohttp-gateway`.

Cloudflare OHTTP Gateway will only accept requests forwarded from a non-Cloudflare relay, and will reject requests from a Cloudflare-run relay, like our managed [OHTTP Relay](https://developers.cloudflare.com/ohttp/relay/) or a relay run on Workers. This helps protect your OHTTP implementation’s separation of trust.

## Configure your client

As a Cloudflare OHTTP Gateway customer, you need to set up client-side support for OHTTP. Clients are responsible for:

  1. Obtaining key configuration by sending a GET request to your domain's `https://example.com/.well-known/ohttp-gateway`, conforming to [RFC 9458 ↗︎](https://datatracker.ietf.org/doc/rfc9458/)
  2. Sending encrypted requests to the OHTTP relay you configured as a POST request to your domain's `https://example.com/.well-known/ohttp-gateway`, conforming to [RFC 9458 ↗︎](https://datatracker.ietf.org/doc/rfc9458/)
  3. Decrypting corresponding responses



### Resources

Check out <https://ohttp.info/>[ ↗︎](https://ohttp.info/) and [github.com/thibmeu/ohttp-ts ↗︎](http://github.com/thibmeu/ohttp-ts) for help with client configuration.

## Review your application

After you have configured your client, relay, and OHTTP Gateway, review your application to make sure you are only sending intended data to Cloudflare and the application backend. In particular, application data should not contain anything unique to an end-user, as this would invalidate the privacy benefits that OHTTP provides.

  * Applications should scrub identifying user data from requests sent with OHTTP. This includes, for example, names, email addresses, phone numbers, and so on.
  * Applications should encourage users to disable crash reporting when using OHTTP. Crash reports can contain sensitive user information and data, including email addresses.
  * Where possible, application data should be encrypted on the client device with a key known only to the client. For example, iOS generally has good support for [client-side encryption (and key synchronization via the KeyChain) ↗︎ ↗︎](https://developer.apple.com/documentation/security/certificate_key_and_trust_services/keys). Android likely has similar features available.



Check out <https://github.com/cloudflareresearch/pvcli>[ ↗︎](https://github.com/cloudflareresearch/pvcli) for our open-source, [curl-like debugger ↗︎](https://blog.cloudflare.com/open-sourcing-our-privacy-proxy-cli/) for privacy proxies.

[PreviousOverview](https://developers.cloudflare.com/ohttp/gateway/)[NextOverview](https://developers.cloudflare.com/ohttp/gateway/reference/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ohttp/gateway/get-started/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
