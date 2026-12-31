---
url: https://docs.comfy.org/development/comfy-router/models/qwen/qwen-image-3-5/code/
title: Use Qwen Image 3.5 with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:08:46.869748+00:00
---

# Use Qwen Image 3.5 with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/qwen/qwen-image-3-5/code/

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



Qwen

# Use Qwen Image 3.5 with Comfy Router

Copy pageCopy page

Call qwen/qwen-image-3.5 through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `qwen/qwen-image-3.5`, served by Comfy Router from Qwen. **Input:** Text, Image · **Output:** Image

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `qwen/qwen-image-3.5` **Endpoint:** `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.5`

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
            "qwen/qwen-image-3.5",
            {
                "input": {
                    "messages": [
                        {
                            "content": [
                                {
                                    "text": "A single red maple leaf on a plain white background.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("qwen/qwen-image-3.5", {
      input: {
        messages: [
          {
            content: [
              {
                text: "A single red maple leaf on a plain white background.",
              },
            ],
            role: "user",
          },
        ],
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "qwen/qwen-image-3.5",
                {
                    "input": {
                        "messages": [
                            {
                                "content": [
                                    {
                                        "text": "A single red maple leaf on a plain white background.",
                                    },
                                ],
                                "role": "user",
                            },
                        ],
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
    const handle = await comfy.models.submit("qwen/qwen-image-3.5", {
      input: {
        messages: [
          {
            content: [
              {
                text: "A single red maple leaf on a plain white background.",
              },
            ],
            role: "user",
          },
        ],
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
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

input

object

required

The input object that holds the request message

input.messages

object[]

required

The request messages. The array must contain exactly one user message. For iterative editing, include the previous output image and the new instructions in that message

input.messages[].content

object[]

required

The message content. Text-to-image contains one text object. Image editing contains 1-10 image objects and one text object

input.messages[].content[].image

string

The URL or Base64 data URI of an input image. The image order in the array is the image number to use in the prompt

input.messages[].content[].text

string

The prompt that describes the image to generate or the edit to make

input.messages[].role

string

required

The role of the message sender. Must be set to userPossible values: `user`

model

string

The model ID, qwen-image-3.5. Comfy Router fills it from the path, so a Router caller omits it

parameters

object

Additional parameters to control image generation

parameters.consistent_edit

boolean

default:"false"

Whether to enable iterative editing, which keeps the areas outside the requested edit. Needs a reference image and uses the first image as the base. Cannot be combined with force_rgba when the request has an input image. Default is false

parameters.enable_thinking

boolean

default:"true"

Whether to enable thinking during prompt rewriting. Thinking can improve image quality but increases generation time. Applies only when prompt_extend is true. Default is true

parameters.force_rgba

boolean

default:"false"

Whether to return an RGBA image with an alpha channel. Cannot be combined with consistent_edit when the request has an input image. Default is false

parameters.n

integer

default:"1"

The number of output images. Range 1-6, default is 1Range: `1` to `6`

parameters.prompt_extend

boolean

default:"true"

Whether to enable prompt rewriting. Default is true

parameters.prompt_extend_mode

string

default:"\"agent\""

The prompt rewriting method, agent (default) or direct. Both support generation and editing. Applies only when prompt_extend is truePossible values: `direct`, `agent`

parameters.seed

integer

Random number seed to control randomness. Range [0, 2147483647]Range: `0` to `2147483647`

parameters.size

string

The output image resolution in the format width _height, for example 1024_ 1024\. The pixel area is at least 262144 (512 _512). The maximum is 6553600 (2560_ 2560) for text to image and 4194304 (2048*2048) for editing. The aspect ratio is from 1:8 to 8:1. If not specified, the model selects a resolution based on the prompt. An output of up to 2250000 pixels bills the 1K price, and a larger output bills the 2K price

parameters.watermark

boolean

default:"false"

Whether to add a visible watermark. Default is false

Generated from the schema Router serves at `GET /v2/models/qwen/qwen-image-3.5/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

code

string

The error code for the failed request (not returned if request is successful)

message

string

Detailed information about the failed request (not returned if request is successful)

output

object

Contains the model generation results

output.choices

object[]

The list of result options

output.choices[].finish_reason

string

The reason why the task stopped. The value is stop when the task completes normally

output.choices[].message

object

The message returned by the model

output.choices[].message.content

object[]

The message content containing the generated image information

output.choices[].message.content[].image

string

The URL of the generated image in PNG format. The link is valid for 24 hours

output.choices[].message.content[].text

string

A textual element returned in place of an image. An element carrying only this field produced NO asset, so a caller keys completion off `image` rather than off the presence of a content element

output.choices[].message.role

string

The role of the message. Fixed as assistant

request_id

string

Unique request identifier

usage

object

The resource usage of this call. Only returned on success

usage.height

integer

The height of the output image in pixels, on models whose usage reports it in place of output_height

usage.image_count

integer

The number of output images returned, on models whose usage reports a flat image count in place of output_image_count

usage.input_image_count

integer

The number of input images in the request. Returns 0 for text-to-image

usage.input_image_type

string

The input image billing tier, qima_input_1k or qima_input_2k, determined by the output resolution pixel area

usage.output_height

integer

The height of the final output image in pixels

usage.output_image_count

integer

The actual number of output images returned

usage.output_image_type

string

The output image billing tier, qima_output_1k or qima_output_2k, determined by the output resolution pixel area

usage.output_width

integer

The width of the final output image in pixels

usage.width

integer

The width of the output image in pixels, on models whose usage reports it in place of output_width

## Examples

### Input
    
    
    {
      "input": {
        "messages": [
          {
            "content": [
              {
                "text": "A single red maple leaf on a plain white background."
              }
            ],
            "role": "user"
          }
        ]
      }
    }
    

### Output
    
    
    {
      "output": {
        "choices": [
          {
            "finish_reason": "stop",
            "message": {
              "content": [
                {
                  "image": "https://example.invalid/qwen/generated.png"
                }
              ],
              "role": "assistant"
            }
          }
        ]
      },
      "request_id": "9f2c1b3a-5d4e-4a67-8b90-1c2d3e4f5a6b",
      "usage": {
        "input_image_count": 0,
        "output_height": 512,
        "output_image_count": 1,
        "output_image_type": "qima_output_1k",
        "output_width": 512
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

Last modified on December 30, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/qwen/qwen-image-3-5/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/qwen/qwen-image-3-5/code)

[Qwen Image 3.0](https://docs.comfy.org/development/comfy-router/models/qwen/qwen-image-3-0/code)[Images Vectorize](https://docs.comfy.org/development/comfy-router/models/recraft/images-vectorize/code)
