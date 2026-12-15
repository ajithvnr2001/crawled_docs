---
url: https://developers.cloudflare.com/observability/logs/log-explorer/api/
title: Log Explorer API \u00b7 Cloudflare Observability docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:46.437520+00:00
---

# Log Explorer API · Cloudflare Observability docs

> Source: https://developers.cloudflare.com/observability/logs/log-explorer/api/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Observability](https://developers.cloudflare.com/observability/)
  3. /…

[Logs](https://developers.cloudflare.com/observability/logs/)

  4. /[Log Explorer (Legacy)](https://developers.cloudflare.com/observability/logs/log-explorer/)
  5. /Log Explorer API



# Log Explorer API

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAuthenticationQuery data

Configuration and Log searches are also available via a public API.

## Authentication

Authentication with the API can be done via an API token or API key with an email. Refer to [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) for further instructions.

For detailed information on permissions required for each feature, refer to the [Permissions](https://developers.cloudflare.com/observability/logs/log-explorer/#permissions) section.

## Query data

Log Explorer includes a SQL API for submitting queries.

Note

Each API query returns a maximum of 10,000 records. This limit cannot be increased. To retrieve more records, run multiple queries with narrower filters (such as shorter time ranges), or use [Logpush](https://developers.cloudflare.com/logs/logpush/) for bulk export.

For example, to find an HTTP request with a specific [Ray ID](https://developers.cloudflare.com/fundamentals/reference/cloudflare-ray-id/), use the following SQL query:
    
    
    curl https://api.cloudflare.com/client/v4/zones/{zone_id}/logs/explorer/query/sql \
    --header "Authorization: Bearer <API_TOKEN>" \
    --url-query query="SELECT clientRequestScheme, clientRequestHost, clientRequestMethod, edgeResponseStatus, clientRequestUserAgent FROM http_requests WHERE RayID = '806c30a3cec56817' LIMIT 1"

This command returns the following HTTP request details:
    
    
    {
    	"result": [
    		{
    			"clientrequestscheme": "https",
    			"clientrequesthost": "example.com",
    			"clientrequestmethod": "GET",
    			"clientrequestuseragent": "curl/7.88.1",
    			"edgeresponsestatus": 200
    		}
    	],
    	"success": true,
    	"errors": [],
    	"messages": []
    }

As another example, you could find Cloudflare Access requests with selected columns from a specific timeframe by performing the following SQL query:
    
    
    curl https://api.cloudflare.com/client/v4/accounts/{account_id}/logs/explorer/query/sql \
    --header "Authorization: Bearer <API_TOKEN>" \
    --url-query query="SELECT CreatedAt, AppDomain, AppUUID, Action, Allowed, Country, RayID, Email, IPAddress, UserUID FROM access_requests WHERE Date >= '2025-02-06' AND Date <= '2025-02-06' AND CreatedAt >= '2025-02-06T12:28:39Z' AND CreatedAt <= '2025-02-06T12:58:39Z'"

This command returns the following request details:
    
    
    {
    	"result": [
    		{
    			"createdat": "2025-01-14T18:17:55Z",
    			"appdomain": "example.com",
    			"appuuid": "a66b4ab0-ccdf-4d60-a6d0-54a59a827d92",
    			"action": "login",
    			"allowed": true,
    			"country": "us",
    			"rayid": "90fbb07c0b316957",
    			"email": "user@example.com",
    			"ipaddress": "1.2.3.4",
    			"useruid": "52859e81-711e-4de0-8b31-283336060e79"
    		}
    	],
    	"success": true,
    	"errors": [],
    	"messages": []
    }

[PreviousManage datasets](https://developers.cloudflare.com/observability/logs/log-explorer/manage-datasets/)[NextPricing and managing usage](https://developers.cloudflare.com/observability/logs/log-explorer/pricing/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/observability/logs/log-explorer/api.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
