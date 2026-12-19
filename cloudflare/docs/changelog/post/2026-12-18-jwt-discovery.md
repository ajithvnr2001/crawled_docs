---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-jwt-discovery/
title: JWT discovery analytics for post-quantum readiness \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.713226+00:00
---

# JWT discovery analytics for post-quantum readiness · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-jwt-discovery/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## JWT discovery analytics for post-quantum readiness

[SSL/TLS](https://developers.cloudflare.com/ssl/)[GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/)[Analytics](https://developers.cloudflare.com/analytics/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

JSON Web Tokens (JWTs) carry claims about users or services that applications use for sign-in and API access, and are authenticated and integrity-protected via a signature from their issuer. JWTs support a range of signature algorithms, including `HS256` (which uses HMAC), `RS256` (which uses RSA), `ES256` (which uses P-256 ECDSA), and `ML-DSA-44` (which uses the post-quantum ML-DSA signature algorithm).

To support migration from RSA and ECDSA to post-quantum cryptography, the GraphQL Analytics API now exposes JWT discovery through `accounts.jwtDiscoveryAdaptiveGroups`. This allows you to inventory the issuers and the signing algorithms they use in JWTs across your account.

Identify JWTs by hostname, token location, signing algorithm, and audience, then track usage over time. For tokens issued by third-party identity providers or partners, use this inventory to identify dependencies and coordinate post-quantum migration plans.

This query groups estimated occurrences by declared issuer and algorithm:
    
    
    query JwtIssuerInventory($accountTag: string, $start: string, $end: string) {
    	viewer {
    		accounts(filter: { accountTag: $accountTag }) {
    			jwtDiscoveryAdaptiveGroups(
    				limit: 100
    				filter: { datetime_geq: $start, datetime_lt: $end }
    				orderBy: [count_DESC]
    			) {
    				count
    				dimensions {
    					issuer
    					algorithm
    				}
    			}
    		}
    	}
    }

Discovery samples **1% of all requests** and reports JWT occurrences only from sampled requests receiving **2xx responses**. Returned counts already account for sampling. Queries support a 15-day lookback, seven-day windows, and up to 1,000 result groups.

A successful response does not establish that the application processed or authenticated the JWT. Issuer and algorithm declarations remain unverified; discovery does not verify signatures or certify post-quantum readiness.

For setup instructions and migration workflows, refer to [Assess JWT post-quantum readiness](https://developers.cloudflare.com/ssl/post-quantum-cryptography/jwt-discovery/).
