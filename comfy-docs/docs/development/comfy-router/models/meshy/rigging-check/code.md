---
url: https://docs.comfy.org/development/comfy-router/models/meshy/rigging-check/code/
title: Use Rigging Check with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:59.140804+00:00
---

# Use Rigging Check with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/meshy/rigging-check/code/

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

# Use Rigging Check with Comfy Router

Copy pageCopy page

Call meshy/rigging-check through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `meshy/rigging-check`, served by Comfy Router from Meshy. **Input:** 3D · **Output:** Text

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `meshy/rigging-check` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/rigging-check`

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
            "meshy/rigging-check",
            {
                "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("meshy/rigging-check", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/rigging-check \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/meshy/rigging-check/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "meshy/rigging-check",
                {
                    "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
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
    const handle = await comfy.models.submit("meshy/rigging-check", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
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
    curl https://api.comfy.org/v2/models/meshy/rigging-check/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/rigging-check/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/meshy/rigging-check/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

input_task_id

string

required

The ID of a succeeded Meshy task that has a preview image, such as a Text to 3D, Image to 3D, Remesh or Retexture task.

Generated from the schema Router serves at `GET /v2/models/meshy/rigging-check/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

consumed_credits

integer

Meshy credits the task used. 1 for a check, 0 for a failed task. Null if Meshy could not read the charge yet.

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

The Rigging Check answer. Null until the task succeeds. It has no file URLs.

output.animatable

boolean

True if the Animation API can animate the rigged model. Never true when riggable is false.

output.animation_type

string

The body type to rig and animate as, such as biped, quadruped or other.

output.reasons

object[]

Why the model cannot be rigged or animated, and how to fix it. Empty when riggable and animatable are both true.

output.reasons[].code

string

The reason code, such as not_a_character, unsupported_body_type, multiple_subjects, has_base, not_standing, limbs_not_separated, facing_away or too_many_faces. Meshy may add codes.

output.reasons[].message

string

The reason and how to fix it.

output.riggable

boolean

True if the model can be rigged.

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

Type of the task, rig-check.

## Examples

### Input
    
    
    {
      "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07"
    }
    

### Output
    
    
    {
      "consumed_credits": 1,
      "created_at": 1796421600000,
      "expires_at": 1796680811000,
      "finished_at": 1796421611000,
      "id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e08",
      "output": {
        "animatable": true,
        "animation_type": "biped",
        "reasons": [],
        "riggable": true
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421602000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "rig-check"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/meshy/rigging-check/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/meshy/rigging-check/code)

[Remesh](https://docs.comfy.org/development/comfy-router/models/meshy/remesh/code)[Rigging](https://docs.comfy.org/development/comfy-router/models/meshy/rigging/code)
