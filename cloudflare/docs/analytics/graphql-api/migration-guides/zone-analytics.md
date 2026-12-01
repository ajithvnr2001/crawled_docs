---
url: https://developers.cloudflare.com/analytics/graphql-api/migration-guides/zone-analytics/
title: Zone Analytics to GraphQL Analytics \u00b7 Cloudflare Analytics docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:51.698882+00:00
---

# Zone Analytics to GraphQL Analytics · Cloudflare Analytics docs

> Source: https://developers.cloudflare.com/analytics/graphql-api/migration-guides/zone-analytics/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Analytics](https://developers.cloudflare.com/analytics/)
  3. /…

[GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/)

  4. /[Migration guides](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/)
  5. /Zone Analytics to GraphQL Analytics



# Zone Analytics to GraphQL Analytics

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewQuery zone HTTP analytics with GraphQLLegacy Zone Analytics comparison

Zone Analytics API is sunset

The legacy Zone Analytics REST endpoint (`GET /zones/{zone_id}/analytics/dashboard`) is sunset and returns API error `1015`. Use the [GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/) instead.

## Query zone HTTP analytics with GraphQL

Unlike the retired Zone Analytics API, the GraphQL Analytics API lets you request only the metrics and dimensions you need.

Before running a query:

  * Choose `$start` and `$end` timestamps within your zone plan's retention window.
  * Confirm dataset availability for your zone. `httpRequestsAdaptiveGroups` is available on all plans with at least 31 days of retention, while aggregated rollup datasets such as `httpRequests1mGroups` and `httpRequests1hGroups` have per-plan availability and retention limits.
  * Query the [Settings node](https://developers.cloudflare.com/analytics/graphql-api/features/discovery/settings/) to inspect `enabled`, `maxDuration`, and `notOlderThan` for your zone, or review [GraphQL Analytics limits](https://developers.cloudflare.com/analytics/graphql-api/limits/#node-limits-and-availability).



To retrieve the same set of metrics and dimensions that Zone Analytics previously returned, query `httpRequests1mGroups`:
    
    
    query ZoneAnalyticsMigrationSample($zoneTag: string, $start: Time, $end: Time) {
    	viewer {
    		zones(filter: { zoneTag: $zoneTag }) {
    			httpRequests1mGroups(
    				orderBy: [datetimeFiveMinutes_ASC]
    				limit: 100
    				filter: { datetime_geq: $start, datetime_lt: $end }
    			) {
    				dimensions {
    					datetimeFiveMinutes
    				}
    				sum {
    					browserMap {
    						pageViews
    						uaBrowserFamily
    					}
    					bytes
    					cachedBytes
    					cachedRequests
    					contentTypeMap {
    						bytes
    						requests
    						edgeResponseContentTypeName
    					}
    					clientSSLMap {
    						requests
    						clientSSLProtocol
    					}
    					countryMap {
    						bytes
    						requests
    						threats
    						clientCountryName
    					}
    					encryptedBytes
    					encryptedRequests
    					ipClassMap {
    						requests
    						ipType
    					}
    					pageViews
    					requests
    					responseStatusMap {
    						requests
    						edgeResponseStatus
    					}
    					threats
    					threatPathingMap {
    						requests
    						threatPathingName
    					}
    				}
    				uniq {
    					uniques
    				}
    			}
    		}
    	}
    }

Response (illustrative sample timestamps)
    
    
    {
    	"data": {
    		"viewer": {
    			"zones": [
    				{
    					"httpRequests1mGroups": [
    						{
    							"dimensions": {
    								"datetimeFiveMinutes": "2019-09-08T20:00:00Z"
    							},
    							"sum": {
    								"browserMap": [
    									{
    										"pageViews": 1,
    										"uaBrowserFamily": "PingdomBot"
    									}
    								],
    								"bytes": 312740,
    								"cachedBytes": 309930,
    								"cachedRequests": 12,
    								"clientSSLMap": [
    									{
    										"clientSSLProtocol": "none",
    										"requests": 2
    									},
    									{
    										"clientSSLProtocol": "TLSv1.2",
    										"requests": 13
    									}
    								],
    								"contentTypeMap": [
    									{
    										"bytes": 280590,
    										"edgeResponseContentTypeName": "png",
    										"requests": 3
    									},
    									{
    										"bytes": 32150,
    										"edgeResponseContentTypeName": "html",
    										"requests": 12
    									}
    								],
    								"countryMap": [
    									{
    										"bytes": 10797,
    										"clientCountryName": "CN",
    										"requests": 6,
    										"threats": 6
    									},
    									{
    										"bytes": 98224,
    										"clientCountryName": "IE",
    										"requests": 1,
    										"threats": 0
    									},
    									{
    										"bytes": 185176,
    										"clientCountryName": "US",
    										"requests": 3,
    										"threats": 0
    									},
    									{
    										"bytes": 18543,
    										"clientCountryName": "VN",
    										"requests": 5,
    										"threats": 0
    									}
    								],
    								"encryptedBytes": 309276,
    								"encryptedRequests": 13,
    								"ipClassMap": [
    									{
    										"ipType": "monitoringService",
    										"requests": 4
    									},
    									{
    										"ipType": "noRecord",
    										"requests": 11
    									}
    								],
    								"pageViews": 1,
    								"requests": 15,
    								"responseStatusMap": [
    									{
    										"edgeResponseStatus": 200,
    										"requests": 4
    									},
    									{
    										"edgeResponseStatus": 403,
    										"requests": 11
    									}
    								],
    								"threatPathingMap": [
    									{
    										"requests": 6,
    										"threatPathingName": "user.ban.ctry"
    									}
    								],
    								"threats": 6
    							},
    							"uniq": {
    								"uniques": 11
    							}
    						},
    						{
    							"dimensions": {
    								"datetimeFiveMinutes": "2019-09-08T20:01:00Z"
    							},
    							"sum": {
    								"browserMap": [
    									{
    										"pageViews": 1,
    										"uaBrowserFamily": "PingdomBot"
    									}
    								],
    								"bytes": 283399,
    								"cachedBytes": 280590,
    								"cachedRequests": 1,
    								"clientSSLMap": [
    									{
    										"clientSSLProtocol": "TLSv1.2",
    										"requests": 4
    									}
    								],
    								"contentTypeMap": [
    									{
    										"bytes": 280590,
    										"edgeResponseContentTypeName": "png",
    										"requests": 3
    									},
    									{
    										"bytes": 2809,
    										"edgeResponseContentTypeName": "html",
    										"requests": 1
    									}
    								],
    								"countryMap": [
    									{
    										"bytes": 101033,
    										"clientCountryName": "CA",
    										"requests": 2,
    										"threats": 0
    									},
    									{
    										"bytes": 182366,
    										"clientCountryName": "US",
    										"requests": 2,
    										"threats": 0
    									}
    								],
    								"encryptedBytes": 283399,
    								"encryptedRequests": 4,
    								"ipClassMap": [
    									{
    										"ipType": "monitoringService",
    										"requests": 4
    									}
    								],
    								"pageViews": 1,
    								"requests": 4,
    								"responseStatusMap": [
    									{
    										"edgeResponseStatus": 200,
    										"requests": 4
    									}
    								],
    								"threatPathingMap": [],
    								"threats": 0
    							},
    							"uniq": {
    								"uniques": 4
    							}
    						}
    					]
    				}
    			]
    		}
    	},
    	"errors": null
    }

Specify the request time period using a dataset filter (refer to [Filtering](https://developers.cloudflare.com/analytics/graphql-api/features/filtering/)). The legacy `continuous` parameter is no longer needed because GraphQL Analytics provides data as soon as it is available.

To retrieve totals for a period rather than a time-series breakdown, remove the `datetimeFiveMinutes` field under `dimensions`.

## Legacy Zone Analytics comparison

For reference when migrating existing integrations, the retired Zone Analytics API accepted optional `since`, `until`, and `continuous` query parameters and returned a fixed payload of metrics across all dimensions. Do not use this endpoint for new queries — it is sunset and returns API error `1015`.
    
    
    # Sunset endpoint — shown for historical migration comparison only
    curl "https://api.cloudflare.com/client/v4/zones/<ZONE_ID>/analytics/dashboard?since=2019-09-08T20:00:00Z&until=2019-09-08T20:02:00Z&continuous=false" \
    --header "Authorization: Bearer <API_TOKEN>" --silent | jq .

Historical response
    
    
    {
    	"success": true,
    	"query": {
    		"since": "2019-09-08T20:00:00Z",
    		"until": "2019-09-08T20:02:00Z",
    		"time_delta": 1
    	},
    	"errors": [],
    	"messages": [],
    	"result": {
    		"timeseries": [
    			{
    				"since": "2019-09-08T20:00:00Z",
    				"until": "2019-09-08T20:01:00Z",
    				"requests": {
    					"all": 15,
    					"cached": 12,
    					"uncached": 3,
    					"ssl": {
    						"encrypted": 13,
    						"unencrypted": 2
    					},
    					"http_status": {
    						"200": 4,
    						"403": 11
    					},
    					"content_type": {
    						"html": 12,
    						"png": 3
    					},
    					"country": {
    						"CN": 6,
    						"IE": 1,
    						"US": 3,
    						"VN": 5
    					},
    					"ip_class": {
    						"monitoringService": 4,
    						"noRecord": 11
    					},
    					"ssl_protocol": {
    						"TLSv1.2": 13,
    						"none": 2
    					}
    				},
    				"bandwidth": {
    					"all": 312740,
    					"cached": 309930,
    					"uncached": 2810,
    					"ssl": {
    						"encrypted": 309276,
    						"unencrypted": 3464
    					},
    					"ssl_protocol": {
    						"TLSv1.2": 13,
    						"none": 2
    					},
    					"content_type": {
    						"html": 32150,
    						"png": 280590
    					},
    					"country": {
    						"CN": 10797,
    						"IE": 98224,
    						"US": 185176,
    						"VN": 18543
    					}
    				},
    				"threats": {
    					"all": 6,
    					"type": {
    						"user.ban.ctry": 6
    					},
    					"country": {
    						"CN": 6
    					}
    				},
    				"pageviews": {
    					"all": 1,
    					"search_engine": {
    						"pingdom": 1
    					}
    				},
    				"uniques": {
    					"all": 11
    				}
    			},
    			{
    				"since": "2019-09-08T20:01:00Z",
    				"until": "2019-09-08T20:02:00Z",
    				"requests": {
    					"all": 4,
    					"cached": 1,
    					"uncached": 3,
    					"ssl": {
    						"encrypted": 4,
    						"unencrypted": 0
    					},
    					"http_status": {
    						"200": 4
    					},
    					"content_type": {
    						"html": 1,
    						"png": 3
    					},
    					"country": {
    						"CA": 2,
    						"US": 2
    					},
    					"ip_class": {
    						"monitoringService": 4
    					},
    					"ssl_protocol": {
    						"TLSv1.2": 4
    					}
    				},
    				"bandwidth": {
    					"all": 283399,
    					"cached": 280590,
    					"uncached": 2809,
    					"ssl": {
    						"encrypted": 283399,
    						"unencrypted": 0
    					},
    					"ssl_protocol": {
    						"TLSv1.2": 4
    					},
    					"content_type": {
    						"html": 2809,
    						"png": 280590
    					},
    					"country": {
    						"CA": 101033,
    						"US": 182366
    					}
    				},
    				"threats": {
    					"all": 0,
    					"type": {},
    					"country": {}
    				},
    				"pageviews": {
    					"all": 1,
    					"search_engine": {
    						"pingdom": 1
    					}
    				},
    				"uniques": {
    					"all": 4
    				}
    			}
    		],
    		"totals": {
    			"since": "2019-09-08T20:00:00Z",
    			"until": "2019-09-08T20:02:00Z",
    			"requests": {
    				"all": 19,
    				"cached": 13,
    				"uncached": 6,
    				"ssl": {
    					"encrypted": 17,
    					"unencrypted": 2
    				},
    				"http_status": {
    					"200": 8,
    					"403": 11
    				},
    				"content_type": {
    					"html": 13,
    					"png": 6
    				},
    				"country": {
    					"CA": 2,
    					"CN": 6,
    					"IE": 1,
    					"US": 5,
    					"VN": 5
    				},
    				"ip_class": {
    					"monitoringService": 8,
    					"noRecord": 11
    				},
    				"ssl_protocol": {
    					"TLSv1.2": 17,
    					"none": 2
    				}
    			},
    			"bandwidth": {
    				"all": 596139,
    				"cached": 590520,
    				"uncached": 5619,
    				"ssl": {
    					"encrypted": 592675,
    					"unencrypted": 3464
    				},
    				"ssl_protocol": {
    					"TLSv1.2": 17,
    					"none": 2
    				},
    				"content_type": {
    					"html": 34959,
    					"png": 561180
    				},
    				"country": {
    					"CA": 101033,
    					"CN": 10797,
    					"IE": 98224,
    					"US": 367542,
    					"VN": 18543
    				}
    			},
    			"threats": {
    				"all": 6,
    				"type": {
    					"user.ban.ctry": 6
    				},
    				"country": {
    					"CN": 6
    				}
    			},
    			"pageviews": {
    				"all": 2,
    				"search_engine": {
    					"pingdom": 2
    				}
    			},
    			"uniques": {
    				"all": 15
    			}
    		}
    	}
    }

[PreviousHTTP Requests by Colo Groups to HTTP Requests by Adaptive Groups](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/graphql-api-analytics/)[NextZone Analytics Colos Endpoint to GraphQL Analytics](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/zone-analytics-colos/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/analytics/graphql-api/migration-guides/zone-analytics.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
