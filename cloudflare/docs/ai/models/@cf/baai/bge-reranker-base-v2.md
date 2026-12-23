---
url: https://developers.cloudflare.com/ai/models/%40cf/baai/bge-reranker-base-v2/
title: bge-reranker-base-v2 (BAAI) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:46.877639+00:00
---

# bge-reranker-base-v2 (BAAI) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/%40cf/baai/bge-reranker-base-v2/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![BAAI logo](https://examples.aig.cloudflare.com/provider-icons/baai/brand-c0c532c71a33198d.svg)![BAAI logo](https://examples.aig.cloudflare.com/provider-icons/baai/brand-dark-d10c2d61a2a405de.svg)

# bge-reranker-base-v2

Text Classification • BAAI

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`@cf/baai/bge-reranker-base-v2`Copy

  * Cloudflare-hosted
  * Zero data retention



Different from embedding model, reranker uses question and document as input and directly output similarity instead of embedding. You can get a relevance score by inputting query and passage to the reranker. And the score can be mapped to a float value in [0,1] by sigmoid function. 

Model Info|   
---|---  
Zero data retention| Yes  
Unit Pricing| $0.00311 per M input tokens  
  
## Usage
    
    
    export interface Env {
      AI: Ai;
    }
    
    export default {
      async fetch(request, env): Promise<Response> {
    
        const response = await env.AI.run(
          "@cf/baai/bge-reranker-base-v2",
          {
            text: "This pizza is great!",
          }
        );
    
        return Response.json(response);
      },
    } satisfies ExportedHandler<Env>;
    
    
    API_BASE_URL = "https://api.cloudflare.com/client/v4/accounts/{ACCOUNT_ID}/ai/run/"
    headers = {"Authorization": "Bearer {API_KEY}"}
    
    def run(model, input):
        response = requests.post(f"{API_BASE_URL}{model}", headers=headers, json=input)
        return response.json()
    
    output = run("@cf/baai/bge-reranker-base-v2", { "text": "This pizza is great!" })
    print(output)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run/@cf/baai/bge-reranker-base-v2  \
      -X POST  \
      -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"  \
      -d '{ "text": "This pizza is great!" }'

## Parameters

query

`string`requiredminLength: 1A query you wish to perform against the provided contexts.

top_k

`integer`minimum: 1Number of returned results starting with the best score.

▶contexts[]

`array`requiredList of provided contexts. Note that the index in this array is important, as the response will refer to it.

▶response[]

`array`

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/@cf/baai/bge-reranker-base-v2/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/@cf/baai/bge-reranker-base-v2/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/@cf/baai/bge-reranker-base-v2/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/@cf/baai/bge-reranker-base-v2/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
