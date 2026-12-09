---
url: https://docs.comfy.org/development/comfy-router/models/meshy/model-edit/code/
title: Use Model Edit with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:59.204082+00:00
---

# Use Model Edit with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/meshy/model-edit/code/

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



Meshy

# Use Model Edit with Comfy Router

Copy pageCopy page

Call meshy/model-edit through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `meshy/model-edit`, served by Comfy Router from Meshy. **Input:** Text, Image, 3D · **Output:** 3D

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `meshy/model-edit` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/model-edit`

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
            "meshy/model-edit",
            {
                "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                "prompt": "Make the cube taller.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("meshy/model-edit", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      prompt: "Make the cube taller.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/model-edit \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\", \"prompt\": \"Make the cube taller.\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/meshy/model-edit/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "meshy/model-edit",
                {
                    "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                    "prompt": "Make the cube taller.",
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
    const handle = await comfy.models.submit("meshy/model-edit", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      prompt: "Make the cube taller.",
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
    curl https://api.comfy.org/v2/models/meshy/model-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\", \"prompt\": \"Make the cube taller.\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/model-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/meshy/model-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

input_task_id

string

The ID of a succeeded, untextured Meshy task, such as a Text to 3D preview task, an Image to 3D task with should_texture false, a Remesh task or an earlier Model Edit task. Required if model_url is not provided.

model_url

string

A public URL whose path ends in .glb (at most 400 MB) or a data URI of a GLB (at most 100 MB). The model must be untextured and watertight, without Draco compression. Required if input_task_id is not provided.

prompt

string

required

One sentence that describes the change, at most 600 characters.

reference_image_urls

string[]

Up to 5 reference images, each a public URL or a data URI of a PNG, JPEG or WebP image of at most 20 MB.

selection_face_indices

integer[]

The indices of the faces to edit. Leave it out to edit the whole model.

Generated from the schema Router serves at `GET /v2/models/meshy/model-edit/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

consumed_credits

integer

Meshy credits the task used. 0 for a failed task. Null if Meshy could not read the charge yet.

created_at

integer

Timestamp of when the task was created, in milliseconds.Format: `int64`

expires_at

integer

Timestamp of when the task result expires, in milliseconds. Null if not finished.Format: `int64`

finished_at

integer

Timestamp of when the task was finished, in milliseconds. Null if not finished.Format: `int64`

id

string

required

Unique identifier for the task.

input

object

The task input, as Meshy echoes it.

output

object

The task result. Null until the task succeeds.

output.model_urls

object

Downloadable URLs to the model files. Model Edit gives one untextured GLB.

output.model_urls.glb

string

Downloadable URL to the GLB file.

output.thumbnail_url

string

Downloadable URL to the preview image.

preceding_tasks

integer

The count of preceding tasks. Only meaningful when status is PENDING.

progress

integer

Progress of the task. 0 if not started, 100 when succeeded.

started_at

integer

Timestamp of when the task was started, in milliseconds. Null if not started.Format: `int64`

status

string

required

Possible values: `SUCCEEDED`

task_error

object

The reason a task failed. Null unless status is FAILED.

task_error.code

string

The error code.

task_error.doc_url

string

A link to the documentation for the error.

task_error.message

string

Detailed error message.

task_error.type

string

The error type.

type

string

Type of the task, such as model-edit.

## Examples

### Input
    
    
    {
      "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      "prompt": "Make the cube taller."
    }
    

### Output
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": 1796680872000,
      "finished_at": 1796421672000,
      "id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      "output": {
        "model_urls": {
          "glb": "https://example.invalid/meshy/model-edit/model.glb"
        },
        "thumbnail_url": "https://example.invalid/meshy/model-edit/preview.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "model-edit"
    }
    

## Before you ship

The SDKs create an `Idempotency-Key` and reuse it for automatic retries. For manual retries, reuse the original key. Router can hold the connection for up to 10 minutes. When a request fails, Router sends an `X-Comfy-Error-Type` response header explaining why. A `422` means Router rejected the input before calling the provider, and a `413` means the request body was larger than Router accepts. Download generated assets promptly because [result URLs can expire](https://docs.comfy.org/development/comfy-router/reference#result-assets). Any size limit named in a field description above is the provider’s own bound on that field, quoted from the provider’s specification. Router applies a separate cap to the whole request body, which base64-encoded media counts against: see [request body size](https://docs.comfy.org/development/comfy-router/limitations#request-bodies-are-capped). This page documents one partner model called through Comfy Router. The same `comfy-sdk` / `@comfyorg/sdk` package also ships a second client, for running a whole ComfyUI workflow graph on Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, with `client.workflows`, `client.assets` and `client.jobs`. See [Comfy SDKs](https://docs.comfy.org/development/api-development/sdks).

## Headers

Authentication, idempotency, request IDs, error buckets, retry pacing, spend limits.

## Using the Router API

Model discovery, validation errors, retries, and billing.

## Limitations

What Router does not do today, and what to use instead.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/meshy/model-edit/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/meshy/model-edit/code)

[Meshy N1](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-n1/code)[Relief](https://docs.comfy.org/development/comfy-router/models/meshy/relief/code)
