---
url: https://developers.cloudflare.com/changelog/post/2026-12-15-tls-client-key-exchange-group/
title: Detect post-quantum TLS connections in Workers \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:44.118193+00:00
---

# Detect post-quantum TLS connections in Workers · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-15-tls-client-key-exchange-group/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 15, 2026

## Detect post-quantum TLS connections in Workers

[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Workers can now tell whether a visitor's connection to Cloudflare used a [hybrid post-quantum key exchange](https://developers.cloudflare.com/ssl/post-quantum-cryptography/#hybrid-key-agreement). The new [`request.cf.tlsClientKeyExchangeGroup`](https://developers.cloudflare.com/workers/runtime-apis/request/#incomingrequestcfproperties) property reports the TLS key exchange group that the browser or client negotiated with Cloudflare.

Value | Meaning  
---|---  
`X25519MLKEM768` | The connection used a hybrid post-quantum key exchange that combines `X25519` with ML-KEM-768.  
`X25519`, `P-256` | The connection used a classical key exchange.  
`UNK` | TLS was used, but no group was reported. This does not prove the exchange was classical.  
`NONE` | No named group was used. For example, TLS 1.2 with RSA key exchange.  
`undefined` (not present) | Client TLS metadata is unavailable for this request.  
  
Your Worker can use the value to choose a response for each request. For example, you can show visitors a notice when their browser does not support post-quantum TLS, serve different HTML or JSON, or return a `403` on a sensitive path.

The property describes the connection between the client and Cloudflare. It does not tell you whether the client supports post-quantum TLS, only what this connection used, and it does not describe the connection from Cloudflare to your origin.

Your Worker runs after the TLS handshake

By the time your Worker reads `tlsClientKeyExchangeGroup`, the connection is already established and may have used a classical key exchange. A Worker can change its response, but it cannot upgrade the connection to post-quantum TLS.

To require post-quantum TLS for every connection, enforce it in your zone's TLS settings rather than in your Worker.

This example adds a notice to HTML pages when the visitor's connection used a classical key exchange:

index.jsjs
    
    
    export default {
    	async fetch(request) {
    		const response = await fetch(request);
    		const group = request.cf?.tlsClientKeyExchangeGroup;
    		const isClassical =
    			typeof group === "string" && group !== "UNK" && !group.includes("MLKEM");
    
    		if (
    			!isClassical ||
    			!response.headers.get("content-type")?.includes("text/html")
    		) {
    			return response;
    		}
    
    		return new HTMLRewriter()
    			.on("body", {
    				element(body) {
    					body.prepend(
    						`<div role="alert">This connection is not using post-quantum encryption. Update your browser to stay protected.</div>`,
    						{ html: true },
    					);
    				},
    			})
    			.transform(response);
    	},
    };

index.tsts
    
    
    export default {
    	async fetch(request): Promise<Response> {
    		const response = await fetch(request);
    		const group = request.cf?.tlsClientKeyExchangeGroup;
    		const isClassical =
    			typeof group === "string" && group !== "UNK" && !group.includes("MLKEM");
    
    		if (
    			!isClassical ||
    			!response.headers.get("content-type")?.includes("text/html")
    		) {
    			return response;
    		}
    
    		return new HTMLRewriter()
    			.on("body", {
    				element(body) {
    					body.prepend(
    						`<div role="alert">This connection is not using post-quantum encryption. Update your browser to stay protected.</div>`,
    						{ html: true },
    					);
    				},
    			})
    			.transform(response);
    	},
    } satisfies ExportedHandler;

![A Worker shows a notice that the connection used the classical X25519 key exchange instead of X25519MLKEM768, with Learn more and OK buttons](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1196,height=673,format=webp/_astro/tls-key-exchange-group-banner.B_FNhpgl.png)

The same value is available in Rules as the [`cf.tls_client_key_exchange_group`](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/cf.tls_client_key_exchange_group/) field, and in Logpush as `ClientTLSKeyExchangeGroup` in the [`http_requests`](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/zone/http_requests/) dataset. For a complete example that shows a notice only to browsers and lets visitors dismiss it, refer to [Warn visitors without post-quantum TLS](https://developers.cloudflare.com/workers/examples/post-quantum-tls-notice/).
