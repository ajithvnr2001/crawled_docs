---
url: https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code/
title: Use Meshy T3 Preview Image To 3D with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-13T22:41:48.078735+00:00
---

# Use Meshy T3 Preview Image To 3D with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code/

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

# Use Meshy T3 Preview Image To 3D with Comfy Router

Copy pageCopy page

Call meshy/meshy-t3-preview-image-to-3d through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `meshy/meshy-t3-preview-image-to-3d`, served by Comfy Router from Meshy. **Input:** Image · **Output:** 3D

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `meshy/meshy-t3-preview-image-to-3d` **Endpoint:** `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d`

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
            "meshy/meshy-t3-preview-image-to-3d",
            {
                "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
                "should_texture": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("meshy/meshy-t3-preview-image-to-3d", {
      image_url: "https://example.invalid/meshy/image-to-3d/input.png",
      should_texture: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/image-to-3d/input.png\", \"should_texture\": false}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "meshy/meshy-t3-preview-image-to-3d",
                {
                    "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
                    "should_texture": False,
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
    const handle = await comfy.models.submit("meshy/meshy-t3-preview-image-to-3d", {
      image_url: "https://example.invalid/meshy/image-to-3d/input.png",
      should_texture: false,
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
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/image-to-3d/input.png\", \"should_texture\": false}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

add_low_poly

boolean

default:"false"

Also give a baked low-poly model in output.low_poly. Needs ai_model meshy-7.5 or latest.

ai_model

string

The Meshy model. On the Comfy Router route the path (`/v2/models/meshy/{model}`) supplies it, so it may be omitted or sent as null. Router writes the model the path names here after validation.

auto_polycount

boolean

Let Meshy choose the face count from the input image. It applies only to meshy-t2.5 and meshy-t3-preview. With any other ai_model, or together with target_polycount, Meshy refuses the request with a 400.

auto_size

boolean

default:"false"

Estimate the real-world height of the object and scale the model to it.

decimation_mode

integer

Face reduction level. 1 is ultra, 2 is high, 3 is medium, 4 is low.Possible values: `1`, `2`, `3`, `4`

enable_pbr

boolean

default:"false"

Make metallic, roughness and normal maps in addition to the base color.

geometry_resolution

string

default:"\"standard\""

Geometry resolution of the mesh. 2k and 4k run the Ultra pass and need ai_model meshy-7.5, meshy-7.1 or latest.Possible values: `standard`, `2k`, `4k`

image_enhancement

boolean

default:"true"

Let Meshy improve the input image first.

image_url

string

A public URL or data URI of a jpg, jpeg or png image. Required if input_task_id is not provided.

input_task_id

string

The ID of a succeeded Meshy task whose image Meshy uses. Required if image_url is not provided.

low_poly_detail

string

default:"\"low\""

Face count of the low-poly model. Needs add_low_poly true.Possible values: `high`, `low`

low_poly_target_formats

`glb`, `fbx`, `usdz`[]

Formats of the low-poly model. glb is always included. Needs add_low_poly true.

moderation

boolean

Screen the input for harmful content.

multi_view_thumbnails

boolean

Also give preview images from four sides in output.thumbnail_urls.

origin_at

string

Position of the origin.Possible values: `bottom`, `center`

pose_mode

string

Generate the model in an A pose or a T pose.Possible values: `a-pose`, `t-pose`

remove_lighting

boolean

Meshy v2 ignores this parameter.

save_pre_remeshed_model

boolean

Also keep a GLB file from before the remesh step.

should_remesh

boolean

Run the remesh step.

should_texture

boolean

default:"true"

When false, Meshy gives a mesh with no textures and ignores the texture parameters.

target_formats

`glb`, `obj`, `fbx`, `stl`, `usdz`, `3mf`[]

The model formats to make. Image to 3D, Multi-Image to 3D, Retexture and Relief give only glb when this is left out.

target_polycount

integer

The target polygon count of the mesh.

texture_image_url

string

An image that guides the texture. Do not send it with texture_prompt.

texture_model

string

The texture model, meshy-7 or meshy-n1. Required unless should_texture is false.

texture_prompt

string

A text prompt that guides the texture. Do not send it with texture_image_url.

texture_resolution

string

default:"\"2k\""

Texture resolution. 4k and 8k need texture_model meshy-7.Possible values: `2k`, `4k`, `8k`

thumbnail_resolution

integer

default:"512"

The size of the preview image in pixels.Possible values: `512`, `1024`

topology

string

default:"\"triangle\""

Specify the topology of the generated model.Possible values: `quad`, `triangle`

Generated from the schema Router serves at `GET /v2/models/meshy/meshy-t3-preview-image-to-3d/openapi.json`, the same document it validates a call against before the request reaches the provider.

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
      "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
      "should_texture": false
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
          "glb": "https://example.invalid/meshy/image-to-3d/model.glb"
        },
        "texture_urls": [],
        "thumbnail_url": "https://example.invalid/meshy/image-to-3d/thumbnail.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "image-to-3d"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code)

[Meshy T2.5](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t2-5/code)[Meshy T3 Preview](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview/code)
