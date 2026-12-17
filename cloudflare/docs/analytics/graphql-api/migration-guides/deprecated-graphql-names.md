---
url: https://developers.cloudflare.com/analytics/graphql-api/migration-guides/deprecated-graphql-names/
title: Migrate deprecated GraphQL names \u00b7 Cloudflare Analytics docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:42.639953+00:00
---

# Migrate deprecated GraphQL names · Cloudflare Analytics docs

> Source: https://developers.cloudflare.com/analytics/graphql-api/migration-guides/deprecated-graphql-names/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Analytics](https://developers.cloudflare.com/analytics/)
  3. /…

[GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/)

  4. /[Migration guides](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/)
  5. /Migrate deprecated GraphQL names



# Migrate deprecated GraphQL names

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewIdentify deprecated namesUpdate a query

When a query uses a deprecated field name, legacy node alias, or deprecated dataset, the GraphQL Analytics API returns migration guidance in `extensions.warnings`.

Deprecated field names and node aliases remain available as compatibility aliases.

## Identify deprecated names

Deprecation warnings are non-fatal and do not alter `data` or `errors`.

The API returns three deprecation warning codes:

Code | Format  
---|---  
`FIELDS_DEPRECATED` | Contains a `fields` array. Each entry has `deprecated`, `replacement`, and `path` properties. The path identifies where the query used the deprecated name.  
`NODE_DEPRECATED_ALIAS` | Contains `node` and `replacement` properties. The API returns this warning when a query uses a legacy node alias. The `replacement` identifies the canonical node name.  
`DATASET_DEPRECATED` | Contains `node` and `message` properties. The API returns this warning when the selected dataset is deprecated. The `message` provides migration guidance because an exact replacement may not exist.  
  
Note

`FIELDS_DEPRECATED` reports deprecated output fields, filter fields, and `orderBy` values used by the query.

To migrate from `httpRequests1mByColoGroups` or `httpRequests1dByColoGroups`, refer to [HTTP Requests by Colo Groups to HTTP Requests by Adaptive Groups](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/graphql-api-analytics/).

For example, a query that uses `clientIP` and `clientIP_neq` with `httpRequestsAdaptiveGroups` returns this warning:
    
    
    {
    	"extensions": {
    		"warnings": [
    			{
    				"code": "FIELDS_DEPRECATED",
    				"fields": [
    					{
    						"deprecated": "clientIP",
    						"replacement": "clientIp",
    						"path": "viewer.zones.httpRequestsAdaptiveGroups.dimensions"
    					},
    					{
    						"deprecated": "clientIP_neq",
    						"replacement": "clientIp_neq",
    						"path": "viewer.zones.httpRequestsAdaptiveGroups"
    					}
    				],
    				"message": "Deprecated fields were used. Please migrate to their canonical replacements."
    			}
    		]
    	}
    }

Deprecated node aliases produce a warning with this format:
    
    
    {
    	"extensions": {
    		"warnings": [
    			{
    				"code": "NODE_DEPRECATED_ALIAS",
    				"node": "<deprecated node name>",
    				"replacement": "<canonical node name>",
    				"message": "A legacy GraphQL node name was used."
    			}
    		]
    	}
    }

For example, a query that uses `httpRequests1mByColoGroups` returns this warning:
    
    
    {
    	"extensions": {
    		"warnings": [
    			{
    				"code": "DATASET_DEPRECATED",
    				"node": "httpRequests1mByColoGroups",
    				"message": "A deprecated GraphQL dataset was used. Node is replaced with more capable httpRequestsAdaptiveGroups"
    			}
    		]
    	}
    }

## Update a query

The `httpRequestsAdaptiveGroups` dataset is available on all plans. This example uses the deprecated `clientIP` selection and filter:
    
    
    httpRequestsAdaptiveGroups(
    	filter: { clientIP_neq: "192.0.2.1" }
    ) {
    	dimensions {
    		clientIP
    	}
    }

Replace both names with their canonical equivalents:
    
    
    httpRequestsAdaptiveGroups(
    	filter: { clientIp_neq: "192.0.2.1" }
    ) {
    	dimensions {
    		clientIp
    	}
    }

[PreviousHTTP Requests by Colo Groups to HTTP Requests by Adaptive Groups](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/graphql-api-analytics/)[NextZone Analytics to GraphQL Analytics](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/zone-analytics/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/analytics/graphql-api/migration-guides/deprecated-graphql-names.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
