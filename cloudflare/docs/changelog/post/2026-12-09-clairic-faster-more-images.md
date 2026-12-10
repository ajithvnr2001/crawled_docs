---
url: https://developers.cloudflare.com/changelog/post/2026-12-09-clairic-faster-more-images/
title: Clairic is now faster \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:55.884391+00:00
---

# Clairic is now faster · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-09-clairic-faster-more-images/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 9, 2026

## Clairic is now faster

[Workers AI](https://developers.cloudflare.com/workers-ai/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[`@cf/cloudflare/clairic`](https://developers.cloudflare.com/workers-ai/models/clairic/) and [`@cf/cloudflare/clairic-flash`](https://developers.cloudflare.com/workers-ai/models/clairic-flash/) are now faster and can read more images and pages in a single request. No code changes are required.

#### Lower latency

Inference optimizations have improved latency for both models. In our tests on invoices, pay stubs, leases, forms, and tables, median latency dropped by:

Input | Clairic | Clairic Flash  
---|---|---  
PDF with a text layer | 66% | 30%  
Scanned PDF or image | 56% | 25%  
Plain text in `state` | 49% | 22%  
  
Extraction accuracy on the same test set was unchanged.

#### Up to 32 images or PDF pages

Each request now accepts up to 32 images or PDF pages, up from 4. You can send a full multi-page document, such as a contract, a statement, or a batch of receipts, in one request.
    
    
    const response = await env.AI.run("@cf/cloudflare/clairic", {
    	model: "clairic",
    	documents: [{ content_type: "application/pdf", base64: pdfBase64 }],
    	fields: {
    		invoice_numbers: {
    			type: "list",
    			items: "text",
    			instructions: "Every invoice number in the document",
    		},
    		grand_total: {
    			type: "number",
    			decimals: 2,
    			instructions: "Total on the last page",
    		},
    	},
    });
    
    
    const response = await env.AI.run("@cf/cloudflare/clairic", {
    	model: "clairic",
    	documents: [{ content_type: "application/pdf", base64: pdfBase64 }],
    	fields: {
    		invoice_numbers: {
    			type: "list",
    			items: "text",
    			instructions: "Every invoice number in the document",
    		},
    		grand_total: {
    			type: "number",
    			decimals: 2,
    			instructions: "Total on the last page",
    		},
    	},
    });

Every image and page uses part of the 65,536-token context window. If a request is too large, reduce the image resolution or send fewer pages.

#### Launch promo has ended

The Clairic launch promo ended on December 1, 2026. `@cf/cloudflare/clairic` now costs $0.240 per M input tokens. `@cf/cloudflare/clairic-flash` stays at $0.100 per M input tokens. For details, refer to [pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/).

For more information, refer to the [Clairic model page](https://developers.cloudflare.com/workers-ai/models/clairic/), the [Clairic Flash model page](https://developers.cloudflare.com/workers-ai/models/clairic-flash/), and [extraction models](https://developers.cloudflare.com/workers-ai/concepts/extraction-models/).
