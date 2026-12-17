---
url: https://docs.comfy.org/development/comfy-router/models/gemini-decisions/gemini-decision-2/code/
title: Use Gemini Decision 2 with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:05.747683+00:00
---

# Use Gemini Decision 2 with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/gemini-decisions/gemini-decision-2/code/

## On this page

Back to top

  * Quick start
  * Schema
    * Input
    * Output
  * Examples
    * Input
    * Output
  * Before you ship



Gemini Decisions

# Use Gemini Decision 2 with Comfy Router

Copy pageCopy page

Call gemini-decisions/gemini-decision-2 through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `gemini-decisions/gemini-decision-2`, served by Comfy Router from Gemini Decisions. **Input:** Text, Image, Audio, Video · **Output:** Text

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `gemini-decisions/gemini-decision-2` **Endpoint:** `POST https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2`

  * Wait for the result

  * Queue and collect later




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Reads COMFY_API_KEY from the environment.
    # The SDK automatically creates an idempotency key and reuses it for automatic retries.
    with Comfy() as client:
        result = client.models.run(
            "gemini-decisions/gemini-decision-2",
            {
                "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
                "questions": {
                    "area": {
                        "criteria": {
                            "billing": "Payments, credits or invoices",
                            "export": "Rendering or exporting files",
                        },
                        "instructions": "Which product area is affected?",
                        "type": "choice",
                    },
                    "blocked": {
                        "instructions": "Is the customer unable to complete their work without a workaround?",
                        "type": "noul",
                    },
                    "impact": {
                        "criteria": ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
                        "instructions": "How much does this issue affect the customer's work?",
                        "type": "score",
                    },
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("gemini-decisions/gemini-decision-2", {
      input: "Video export fails for everyone on our team after today's update. We have no workaround.",
      questions: {
        area: {
          criteria: {
            billing: "Payments, credits or invoices",
            export: "Rendering or exporting files",
          },
          instructions: "Which product area is affected?",
          type: "choice",
        },
        blocked: {
          instructions: "Is the customer unable to complete their work without a workaround?",
          type: "noul",
        },
        impact: {
          criteria: ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
          instructions: "How much does this issue affect the customer's work?",
          type: "score",
        },
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Video export fails for everyone on our team after today's update. We have no workaround.\", \"questions\": {\"area\":{\"criteria\":{\"billing\":\"Payments, credits or invoices\",\"export\":\"Rendering or exporting files\"},\"instructions\":\"Which product area is affected?\",\"type\":\"choice\"},\"blocked\":{\"instructions\":\"Is the customer unable to complete their work without a workaround?\",\"type\":\"noul\"},\"impact\":{\"criteria\":[\"Cosmetic issue\",\"Work is slower, but a workaround exists\",\"Work cannot continue\"],\"instructions\":\"How much does this issue affect the customer's work?\",\"type\":\"score\"}}}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Reads COMFY_API_KEY from the environment.
    # Each submit() call mints its own Idempotency-Key and reuses it for automatic retries.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "gemini-decisions/gemini-decision-2",
                {
                    "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
                    "questions": {
                        "area": {
                            "criteria": {
                                "billing": "Payments, credits or invoices",
                                "export": "Rendering or exporting files",
                            },
                            "instructions": "Which product area is affected?",
                            "type": "choice",
                        },
                        "blocked": {
                            "instructions": "Is the customer unable to complete their work without a workaround?",
                            "type": "noul",
                        },
                        "impact": {
                            "criteria": ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
                            "instructions": "How much does this issue affect the customer's work?",
                            "type": "score",
                        },
                    },
                },
            )
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
            # Poll until the request completes, waiting the Retry-After the server names.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # The provider's own payload, the same value models.run() returns.
            # A request that failed or was cancelled raises the typed Router error here.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // Each submit() call mints its own Idempotency-Key and reuses it for automatic retries.
    const handle = await comfy.models.submit("gemini-decisions/gemini-decision-2", {
      input: "Video export fails for everyone on our team after today's update. We have no workaround.",
      questions: {
        area: {
          criteria: {
            billing: "Payments, credits or invoices",
            export: "Rendering or exporting files",
          },
          instructions: "Which product area is affected?",
          type: "choice",
        },
        blocked: {
          instructions: "Is the customer unable to complete their work without a workaround?",
          type: "noul",
        },
        impact: {
          criteria: ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
          instructions: "How much does this issue affect the customer's work?",
          type: "score",
        },
      },
    });
    console.log("requestId:", handle.requestId); // with the model ID, all another process needs
    
    // Poll until the request completes, waiting the Retry-After the server names.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // The same result models.run() returns. A request that failed or was cancelled rejects here.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Submit. Router answers 201 with request_id, status_url, response_url and cancel_url.
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Video export fails for everyone on our team after today's update. We have no workaround.\", \"questions\": {\"area\":{\"criteria\":{\"billing\":\"Payments, credits or invoices\",\"export\":\"Rendering or exporting files\"},\"instructions\":\"Which product area is affected?\",\"type\":\"choice\"},\"blocked\":{\"instructions\":\"Is the customer unable to complete their work without a workaround?\",\"type\":\"noul\"},\"impact\":{\"criteria\":[\"Cosmetic issue\",\"Work is slower, but a workaround exists\",\"Work cannot continue\"],\"instructions\":\"How much does this issue affect the customer's work?\",\"type\":\"score\"}}}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

input

object

required

The shared input. A string, one content block or an array of content blocks (text, image, audio, video, document)

model

string

Model name: ‘gemini-decision-1’ or ‘gemini-decision-2’. On the Comfy Router route it is supplied from the path and may be omitted; Comfy Router serves gemini-decision-2 only

questions

object

required

1-1,000 named questions. Each key becomes the matching key in answers

Generated from the schema Router serves at `GET /v2/models/gemini-decisions/gemini-decision-2/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

answers

object

One answer per question, keyed by question name

usage

object

Token usage of a decision request

usage.input_tokens_by_modality

object[]

Token count for one modality.

usage.input_tokens_by_modality[].modality

string

One of `text`, `image`, `audio`, `video`, `document`.

usage.input_tokens_by_modality[].tokens

integer

usage.total_input_tokens

integer

Input tokens read for this request, the shared input once plus each question. Billed per input tokenFormat: `int64`

usage.total_output_tokens

integer

Always 0Format: `int64`

usage.total_tokens

integer

Format: `int64`

## Examples

### Input
    
    
    {
      "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
      "questions": {
        "area": {
          "criteria": {
            "billing": "Payments, credits or invoices",
            "export": "Rendering or exporting files"
          },
          "instructions": "Which product area is affected?",
          "type": "choice"
        },
        "blocked": {
          "instructions": "Is the customer unable to complete their work without a workaround?",
          "type": "noul"
        },
        "impact": {
          "criteria": [
            "Cosmetic issue",
            "Work is slower, but a workaround exists",
            "Work cannot continue"
          ],
          "instructions": "How much does this issue affect the customer's work?",
          "type": "score"
        }
      }
    }
    

### Output
    
    
    {
      "answers": {
        "area": {
          "choice": "export",
          "confidence": 0.86,
          "probabilities": {
            "billing": 0.07,
            "export": 0.93
          },
          "type": "choice"
        },
        "blocked": {
          "confidence": 0.94,
          "noul": 0.97,
          "type": "noul"
        }
      },
      "usage": {
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 182
          }
        ],
        "total_input_tokens": 182,
        "total_output_tokens": 0,
        "total_tokens": 182
      }
    }
    

## Before you ship

The SDKs create an `Idempotency-Key` and reuse it for automatic retries. For manual retries, reuse the original key. Router can hold the connection for up to 10 minutes. When a request fails, Router sends an `X-Comfy-Error-Type` response header explaining why. A `422` means Router rejected the input before calling the provider, and a `413` means the request body was larger than Router accepts. Download generated assets promptly because [result URLs can expire](https://docs.comfy.org/development/comfy-router/reference#result-assets). Any size limit named in a field description above is the provider’s own bound on that field, quoted from the provider’s specification. Router applies a separate cap to the whole request body, which base64-encoded media counts against: see [request body size](https://docs.comfy.org/development/comfy-router/limitations#request-bodies-are-capped). This page documents one partner model called through Comfy Router. The same `comfy-sdk` / `@comfyorg/sdk` package also ships a second client, for running a whole ComfyUI workflow graph on Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, with `client.workflows`, `client.assets` and `client.jobs`. See [Comfy SDKs](https://docs.comfy.org/development/api-development/sdks). For this model’s price and how it compares with other models, see [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentication, idempotency, request IDs, error buckets, retry pacing, spend limits.

## Using the Router API

Model discovery, validation errors, retries, and billing.

## Limitations

What Router does not do today, and what to use instead.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/gemini-decisions/gemini-decision-2/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/gemini-decisions/gemini-decision-2/code)

[AI Skin Enhancer Flexible](https://docs.comfy.org/development/comfy-router/models/freepik/ai-skin-enhancer-flexible/code)[Gemini Omni 1.1 Flash](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-1-1-flash/code)
