---
url: https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/
title: clef-2 (Cloudflare) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-12T16:41:40.793658+00:00
---

# clef-2 (Cloudflare) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Cloudflare logo](https://examples.aig.cloudflare.com/provider-icons/cloudflare/brand-e08dc59e82eb404b.svg)![Cloudflare logo](https://examples.aig.cloudflare.com/provider-icons/cloudflare/brand-dark-6a25d011c56bdd87.svg)

# clef-2

Text Generation • Cloudflare

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`@cf/cloudflare/clef-2`Copy

  * Cloudflare-hosted
  * Vision
  * Zero data retention



Clef 2 is Cloudflare's most accurate multimodal decision model. It turns a state and a schema of typed questions into decisions. It reads the state as text, JSON, or up to 32 images, and returns a probability for every allowed option of every question.

Learn how question types, probabilities, and confidence work in [Decision models](https://developers.cloudflare.com/workers-ai/concepts/decision-models/).

Model Info|   
---|---  
Context Window[ ↗](https://developers.cloudflare.com/workers-ai/platform/glossary/)| 65,536 tokens  
Terms and License| [link ↗](https://huggingface.co/Cloudflare/clef-2/blob/main/LICENSE)  
More information| [link ↗](https://huggingface.co/Cloudflare/clef-2)  
Vision| Yes  
Zero data retention| Yes  
Unit Pricing| $0.24 per M input tokens  
  
How media inputs are billed

Clef models convert media inputs to input tokens and bill them at the model's input token rate. Clef models do not charge for output tokens. For per-model rates, refer to [pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/).

Images are tokenized as follows:

  1. **Resize** : The image keeps its aspect ratio, but: 
     * Each side is rounded to a multiple of 32 pixels.
     * If the area is under about 65,000 pixels (256x256), it is scaled up to reach that.
     * If the area is over about 1 megapixel, it is scaled down to fit.
  2. **Count patches** : Each 32x32-pixel block is one token: `tokens = (width / 32) x (height / 32)`.
  3. **Add markers** : 3 tokens are added to mark where the image starts and ends.



Each image is capped at 1,024 tokens.

Media tokens count toward the model's context window, together with the questions. If they exceed the context window, the request fails. Otherwise, the text `state` is truncated to fit the remaining space.

## Usage
    
    
    export interface Env {
    	AI: Ai;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const response = await env.AI.run("@cf/cloudflare/clef-2", {
    			model: "clef-2",
    			state: "Checkout has been failing for every customer for the last hour.",
    			questions: {
    				urgent: {
    					type: "noul",
    					instructions: "Is this support request urgent?",
    				},
    				team: {
    					type: "choice",
    					instructions: "Which team should handle this request?",
    					criteria: {
    						billing: "Payments, invoices, and refunds",
    						technical: "Outages, errors, and configuration",
    						sales: "Plans and upgrades",
    					},
    				},
    				severity: {
    					type: "score",
    					instructions: "How severe is the customer impact?",
    					criteria: ["No impact", "Minor", "Major", "Critical"],
    				},
    			},
    		});
    
    		// response.answers.urgent   -> probability the request is urgent
    		// response.answers.team     -> chosen team with per-option probabilities
    		// response.answers.severity -> probability-weighted score (0 = lowest level)
    		return Response.json(response);
    	},
    } satisfies ExportedHandler<Env>;
    
    
    import os
    import requests
    
    ACCOUNT_ID = "your-account-id"
    AUTH_TOKEN = os.environ.get("CLOUDFLARE_AUTH_TOKEN")
    
    response = requests.post(
        f"https://api.cloudflare.com/client/v4/accounts/{ACCOUNT_ID}/ai/run/@cf/cloudflare/clef-2",
        headers={"Authorization": f"Bearer {AUTH_TOKEN}"},
        json={
            "model": "clef-2",
            "state": "Checkout has been failing for every customer for the last hour.",
            "questions": {
                "urgent": {
                    "type": "noul",
                    "instructions": "Is this support request urgent?",
                },
                "team": {
                    "type": "choice",
                    "instructions": "Which team should handle this request?",
                    "criteria": {
                        "billing": "Payments, invoices, and refunds",
                        "technical": "Outages, errors, and configuration",
                        "sales": "Plans and upgrades",
                    },
                },
                "severity": {
                    "type": "score",
                    "instructions": "How severe is the customer impact?",
                    "criteria": ["No impact", "Minor", "Major", "Critical"],
                },
            },
        },
    )
    print(response.json())
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run/@cf/cloudflare/clef-2 \
      -X POST \
      -H "Authorization: Bearer $CLOUDFLARE_AUTH_TOKEN" \
      -d '{
        "model": "clef-2",
        "state": "Checkout has been failing for every customer for the last hour.",
        "questions": {
          "urgent": { "type": "noul", "instructions": "Is this support request urgent?" },
          "team": {
            "type": "choice",
            "instructions": "Which team should handle this request?",
            "criteria": {
              "billing": "Payments, invoices, and refunds",
              "technical": "Outages, errors, and configuration",
              "sales": "Plans and upgrades"
            }
          },
          "severity": {
            "type": "score",
            "instructions": "How severe is the customer impact?",
            "criteria": ["No impact", "Minor", "Major", "Critical"]
          }
        }
      }'

## Parameters

model

`string`requireddefault: clef-2pattern: ^\s*clef-2\s*$Required. The model selector: "clef-2" for @cf/cloudflare/clef-2.

state

``requiredRequired. The content to evaluate: a string, or structured data (object/array) such as records, chat logs, or application state. Long text state is truncated to fit the model's token limit.

▶questions{}

`object`requiredminProperties: 1maxProperties: 64Map of question id to a typed question (noul, choice, or score). 1 to 64 questions; ids may use letters, digits, '_', '.', '-' (max 100 chars). Answers are returned under the same ids.

▶images[]

`array`maxItems: 32Clef extension to the System One API. Optional embedded PNG, JPEG, or WebP images placed before the state (max 32; 16 MiB total decoded). Remote URLs are not accepted. Audio and video are not supported; use @cf/cloudflare/clef-omni for those.

model

`string`The model that performed the evaluation.

▶answers{}

`object`One answer per question, keyed by the question ids from the request.

▶usage{}

`object`

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/@cf/cloudflare/clef-2/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/@cf/cloudflare/clef-2/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/@cf/cloudflare/clef-2/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/@cf/cloudflare/clef-2/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
