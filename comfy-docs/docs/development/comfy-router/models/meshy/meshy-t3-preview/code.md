---
url: https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview/code/
title: Use Meshy T3 Preview with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-13T22:41:48.355541+00:00
---

# Use Meshy T3 Preview with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview/code/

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

# Use Meshy T3 Preview with Comfy Router

Copy pageCopy page

Call meshy/meshy-t3-preview through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `meshy/meshy-t3-preview`, served by Comfy Router from Meshy. **Input:** Text · **Output:** 3D

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `meshy/meshy-t3-preview` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview`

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
            "meshy/meshy-t3-preview",
            {
                "mode": "preview",
                "prompt": "a red cube",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("meshy/meshy-t3-preview", {
      mode: "preview",
      prompt: "a red cube",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "meshy/meshy-t3-preview",
                {
                    "mode": "preview",
                    "prompt": "a red cube",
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
    const handle = await comfy.models.submit("meshy/meshy-t3-preview", {
      mode: "preview",
      prompt: "a red cube",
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
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-t3-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

add_low_poly

boolean

default:"false"

Not supported on meshy-t3-preview, which accepts only `false`. The low-poly model requires ai_model meshy-7.5 or latest.Possible values: `false`

geometry_resolution

string

default:"\"standard\""

Geometry resolution of the generated mesh. meshy-t3-preview supports `standard` only.Possible values: `standard`

mode

string

meshy-t3-preview accepts `preview` only. Omit `mode` to send the one-call body.Possible values: `preview`

target_polycount

integer

Target face count. A quad mesh takes 100 to 15,000 (default 7,500). A triangle mesh takes 100 to 30,000 (default 15,000).Range: `100` to `30000`

topology

string

default:"\"quad\""

Topology of the generated mesh. meshy-t3-preview gives quads by default. Send `triangle` for triangles.Possible values: `quad`, `triangle`

ultra_mode

boolean

default:"false"

Not supported on meshy-t3-preview, which accepts only `false`.Possible values: `false`

Generated from the schema Router serves at `GET /v2/models/meshy/meshy-t3-preview/openapi.json`, the same document it validates a call against before the request reaches the provider.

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

The task result. Null until the task succeeds. Which fields are set depends on the task type. A field the task did not produce is null.

output.alpha_thumbnail_url

string

Downloadable URL to the preview image with a transparent background. Text to 3D only.

output.animation_fbx_url

string

Downloadable URL to the animation in FBX format. Animation only.

output.animation_glb_url

string

Downloadable URL to the animation in GLB format. Animation only.

output.basic_animations

object

The walking and running animations Meshy adds to a rigged character.

output.basic_animations.running_armature_glb_url

string

Downloadable URL to the running armature in GLB format.

output.basic_animations.running_fbx_url

string

Downloadable URL to the running animation in FBX format.

output.basic_animations.running_glb_url

string

Downloadable URL to the running animation in GLB format.

output.basic_animations.walking_armature_glb_url

string

Downloadable URL to the walking armature in GLB format.

output.basic_animations.walking_fbx_url

string

Downloadable URL to the walking animation in FBX format.

output.basic_animations.walking_glb_url

string

Downloadable URL to the walking animation in GLB format.

output.depth_map_url

string

Downloadable URL to the depth map image. Relief only.

output.duration_ms

integer

The length of the input video in milliseconds, as Meshy measured it when the task was created. Video to Motion only.

output.low_poly

object

The baked low-poly model a task returns when the request set add_low_poly true. Send its id as input_task_id to Retexture to add color.

output.low_poly.id

string

Task id of the low-poly model. Null when status is FAILED.

output.low_poly.model_urls

object

Downloadable URLs to the low-poly model files. glb is always present; fbx and usdz appear when low_poly_target_formats asked for them.

output.low_poly.model_urls.fbx

string

Downloadable URL to the FBX file.

output.low_poly.model_urls.glb

string

Downloadable URL to the GLB file.

output.low_poly.model_urls.usdz

string

Downloadable URL to the USDZ file.

output.low_poly.status

string

SUCCEEDED or FAILED. On FAILED the parent task still succeeds and Meshy refunds the low-poly credits.

output.low_poly.task_error

object

Error object that contains the error message if the task failed.

output.low_poly.task_error.message

string

Detailed error message.

output.low_poly.thumbnail_url

string

Downloadable URL to the untextured preview image of the low-poly model.

output.model_urls

object

Downloadable URLs to the model files, one per format the task made. Model Edit gives one untextured GLB. Relief can give an empty object when it made only a depth map.

output.model_urls.3mf

string

Downloadable URL to the 3MF file.

output.model_urls.blend

string

Downloadable URL to the Blender file. Remesh only.

output.model_urls.fbx

string

Downloadable URL to the FBX file.

output.model_urls.glb

string

Downloadable URL to the GLB file.

output.model_urls.mtl

string

Downloadable URL to the MTL material file of a textured OBJ.

output.model_urls.obj

string

Downloadable URL to the OBJ file.

output.model_urls.pre_remeshed_glb

string

Downloadable URL to the GLB file from before the remesh step, when save_pre_remeshed_model was true.

output.model_urls.stl

string

Downloadable URL to the STL file.

output.model_urls.usdz

string

Downloadable URL to the USDZ file.

output.motion_format

string

The format of the motion clip, always glb. Video to Motion only.

output.motion_url

string

Downloadable URL to the GLB motion clip, at 30 frames per second. Video to Motion only.

output.processed_animation_fps_fbx_url

string

Downloadable URL to the FBX file of the change_fps post-process. Animation only.

output.processed_armature_fbx_url

string

Downloadable URL to the armature FBX file of the extract_armature post-process. Animation only.

output.processed_usdz_url

string

Downloadable URL to the USDZ file of the fbx2usdz post-process. Animation only.

output.rigged_character_fbx_url

string

Downloadable URL to the rigged character in FBX format. Rigging only.

output.rigged_character_glb_url

string

Downloadable URL to the rigged character in GLB format. Rigging only.

output.target_polycount

integer

The polygon count of a Smart Topology model.

output.texture_urls

object[]

The texture maps of the model. Empty when the task made no textures.

output.texture_urls[].base_color

string

Downloadable URL to the base color map.

output.texture_urls[].emission

string

Downloadable URL to the emission map.

output.texture_urls[].metallic

string

Downloadable URL to the metallic map.

output.texture_urls[].metallic_roughness

string

Downloadable URL to the combined metallic and roughness map.

output.texture_urls[].normal

string

Downloadable URL to the normal map.

output.texture_urls[].roughness

string

Downloadable URL to the roughness map.

output.thumbnail_url

string

Downloadable URL to the preview image.

output.thumbnail_urls

object

Preview images from four sides, when multi_view_thumbnails was true.

output.thumbnail_urls.back

string

Downloadable URL to the back preview image.

output.thumbnail_urls.front

string

Downloadable URL to the front preview image.

output.thumbnail_urls.left

string

Downloadable URL to the left preview image.

output.thumbnail_urls.right

string

Downloadable URL to the right preview image.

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
      "mode": "preview",
      "prompt": "a red cube"
    }
    

### Output
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": null,
      "finished_at": 1796421719000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "output": {
        "low_poly": null,
        "model_urls": {
          "fbx": "https://example.invalid/meshy/text-to-3d/model.fbx",
          "glb": "https://example.invalid/meshy/text-to-3d/model.glb",
          "mtl": "https://example.invalid/meshy/text-to-3d/model.mtl",
          "obj": "https://example.invalid/meshy/text-to-3d/model.obj",
          "stl": "https://example.invalid/meshy/text-to-3d/model.stl",
          "usdz": "https://example.invalid/meshy/text-to-3d/model.usdz"
        },
        "texture_urls": [],
        "thumbnail_url": "https://example.invalid/meshy/text-to-3d/thumbnail.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "text-to-3d-preview"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/meshy/meshy-t3-preview/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/meshy/meshy-t3-preview/code)

[Meshy T3 Preview Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code)[Model Edit](https://docs.comfy.org/development/comfy-router/models/meshy/model-edit/code)
