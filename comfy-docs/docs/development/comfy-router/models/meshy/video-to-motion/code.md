---
url: https://docs.comfy.org/development/comfy-router/models/meshy/video-to-motion/code/
title: Use Video To Motion with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:22.144894+00:00
---

# Use Video To Motion with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/meshy/video-to-motion/code/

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

# Use Video To Motion with Comfy Router

Copy pageCopy page

Call meshy/video-to-motion through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `meshy/video-to-motion`, served by Comfy Router from Meshy. **Input:** Video · **Output:** 3D

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `meshy/video-to-motion` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/video-to-motion`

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
            "meshy/video-to-motion",
            {
                "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("meshy/video-to-motion", {
      video_url: "https://example.invalid/meshy/video-to-motion/dance.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/video-to-motion \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"video_url\": \"https://example.invalid/meshy/video-to-motion/dance.mp4\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/meshy/video-to-motion/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "meshy/video-to-motion",
                {
                    "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4",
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
    const handle = await comfy.models.submit("meshy/video-to-motion", {
      video_url: "https://example.invalid/meshy/video-to-motion/dance.mp4",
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
    curl https://api.comfy.org/v2/models/meshy/video-to-motion/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"video_url\": \"https://example.invalid/meshy/video-to-motion/dance.mp4\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/video-to-motion/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/meshy/video-to-motion/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

video_url

string

required

A public http or https URL of the video, or a data URI of it. Meshy charges 5 credits per second of video, rounded to the nearest credit.

Generated from the schema Router serves at `GET /v2/models/meshy/video-to-motion/openapi.json`, the same document it validates a call against before the request reaches the provider.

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
      "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4"
    }
    

### Output
    
    
    {
      "consumed_credits": 21,
      "created_at": 1796421600000,
      "expires_at": 1796680890000,
      "finished_at": 1796421690000,
      "id": "019ae4c1-7d2a-7b10-8c4e-5a9f3d2b6e18",
      "output": {
        "duration_ms": 4200,
        "motion_format": "glb",
        "motion_url": "https://example.invalid/meshy/video-to-motion/motion.glb"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "video-to-motion"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/meshy/video-to-motion/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/meshy/video-to-motion/code)

[Rigging](https://docs.comfy.org/development/comfy-router/models/meshy/rigging/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
