---
url: https://docs.comfy.org/development/comfy-router/models/
title: Comfy Router models - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-30T14:56:35.195368+00:00
---

# Comfy Router models - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/

## On this page

Back to top

  * Find by output
  * Anthropic
  * Beeble
  * Black Forest Labs
  * Bria
  * BytePlus
  * Byteplusomnihuman
  * Cartwheel
  * Comfy Cloud
  * Elevenlabs
  * fal
  * Fishaudio
  * Freepik
  * Gemini Decisions
  * Gemini Interactions
  * Google
  * HeyGen
  * Hi3d
  * Higgsfield
  * Ideogram
  * Kling
  * Krea
  * LTX
  * Luma 2
  * Meshy
  * Meta
  * MiniMax
  * Moss
  * OpenAI
  * Openrouter
  * Pika
  * Pixverse
  * Pruna
  * Quiver
  * Qwen
  * Recraft
  * Runway
  * Sandbase
  * Stability
  * Synclabs
  * Tencent
  * Tripo
  * Typesafe
  * Veed
  * Veo
  * Videorebirth
  * Viggle
  * Wan
  * WaveSpeed
  * xAI



Models

# Comfy Router models

Copy pageCopy page

Every model available through Comfy Router, grouped by provider, with the input and output modality of each.

Copy pageCopy page

Comfy Router serves 390 models, all listed on this page. By output: 120 video, 150 image, 79 audio, 59 3D, 58 text. A model with more than one output, such as video with audio, counts once in the total and once under each of its outputs. Every model below is served by the same route, `POST /v2/models/{provider}/{model}`, with the model’s own JSON body. Each page shows a working request in Python, TypeScript, and cURL. For discovery, schemas, errors, retries, and billing, see [Using the Comfy Router API](https://docs.comfy.org/development/comfy-router/api). Some of these models can also be served by an aggregator on the same route and the same model ID. [Serving providers](https://docs.comfy.org/development/comfy-router/providers) lists which provider covers which model, and how to select one.

## Find by output

Video (120)

  * [SwitchX](https://docs.comfy.org/development/comfy-router/models/beeble/switchx/code): `beeble/switchx`
  * [FLUX 3.1 Video](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-1-video/code): `bfl/flux-3.1-video`
  * [FLUX 3 Video](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-video/code): `bfl/flux-3-video`
  * [FLUX Video Upscale](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-video-upscale/code): `bfl/video-upscale-v1`
  * [Video Edit V1](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/video-edit-v1/code): `bfl/video-edit-v1`
  * [Video Upscale V2](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/video-upscale-v2/code): `bfl/video-upscale-v2`
  * [Video Edit Erase](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-erase/code): `bria/video-edit-erase`
  * [Video Edit Green Screen](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-green-screen/code): `bria/video-edit-green-screen`
  * [Video Edit Remove Background](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-remove-background/code): `bria/video-edit-remove-background`
  * [Video Edit Replace Background](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-replace-background/code): `bria/video-edit-replace-background`
  * [Dreamina Seedance 2.0 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code): `byteplus/dreamina-seedance-2-0-260128`
  * [Dreamina Seedance 2.0 Fast 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-fast-260128/code): `byteplus/dreamina-seedance-2-0-fast-260128`
  * [Dreamina Seedance 2.0 Mini](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-mini/code): `byteplus/dreamina-seedance-2-0-mini`
  * [Dreamina Seedance 2.5 260628](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code): `byteplus/dreamina-seedance-2-5-260628`
  * [Dreamina Seedance 2.5 Flash 261115](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-5-flash-261115/code): `byteplus/dreamina-seedance-2-5-flash-261115`
  * [Dreamina Seedance 2.6 261215](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-6-261215/code): `byteplus/dreamina-seedance-2-6-261215`
  * [Dreamina Seedance 2.6 Flash 261215](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-6-flash-261215/code): `byteplus/dreamina-seedance-2-6-flash-261215`
  * [Seed Audio 1.5 261128](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code): `byteplus/seed-audio-1-5-261128`
  * [Seedance 1.0 Pro 250528](https://docs.comfy.org/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code): `byteplus/seedance-1-0-pro-250528`
  * [Seedance 1.0 Pro Fast 251015](https://docs.comfy.org/development/comfy-router/models/byteplus/seedance-1-0-pro-fast-251015/code): `byteplus/seedance-1-0-pro-fast-251015`
  * [Omnihuman 2.0](https://docs.comfy.org/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code): `byteplusomnihuman/omnihuman-2.0`
  * [Crystal Video Upscaler](https://docs.comfy.org/development/comfy-router/models/fal/crystal-video-upscaler/code): `fal/crystal-video-upscaler`
  * [FLUX 3 Max I2V](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max-i2v/code): `fal/flux-3-max-i2v`
  * [FLUX 3 Max Keyframes](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max-keyframes/code): `fal/flux-3-max-keyframes`
  * [FLUX 3 Max](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max/code): `fal/flux-3-max`
  * [H3 Max Turbo](https://docs.comfy.org/development/comfy-router/models/fal/h3-max-turbo/code): `fal/h3-max-turbo`
  * [H3 Max](https://docs.comfy.org/development/comfy-router/models/fal/h3-max/code): `fal/h3-max`
  * [Recast Pro](https://docs.comfy.org/development/comfy-router/models/fal/recast-pro/code): `fal/recast-pro`
  * [Gemini Omni 1.1 Flash](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-1-1-flash/code): `gemini-interactions/gemini-omni-1.1-flash`
  * [Gemini Omni 1.2 Flash](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code): `gemini-interactions/gemini-omni-1.2-flash`
  * [Gemini Omni Flash Preview](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code): `gemini-interactions/gemini-omni-flash-preview`
  * [Higgsfield Genjutsu Motion Transfer V1.0](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code): `higgsfield/higgsfield-genjutsu-motion-transfer-v1.0`
  * [Higgsfield Kling 3.4k](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code): `higgsfield/higgsfield-kling-3-4k`
  * [Higgsfield Kling 3 Pro](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code): `higgsfield/higgsfield-kling-3-pro`
  * [Kling 3.0 Turbo](https://docs.comfy.org/development/comfy-router/models/kling/kling-3-0-turbo/code): `kling/kling-3.0-turbo`
  * [Kling 4.0 Flash](https://docs.comfy.org/development/comfy-router/models/kling/kling-4-0-flash/code): `kling/kling-4.0-flash`
  * [Kling 4.0](https://docs.comfy.org/development/comfy-router/models/kling/kling-4-0/code): `kling/kling-4.0`
  * [Kling 4.5 Preview](https://docs.comfy.org/development/comfy-router/models/kling/kling-4-5-preview/code): `kling/kling-4.5-preview`
  * [Kling V2.5 Turbo](https://docs.comfy.org/development/comfy-router/models/kling/kling-v2-5-turbo/code): `kling/kling-v2-5-turbo`
  * [Kling V2.6](https://docs.comfy.org/development/comfy-router/models/kling/kling-v2-6/code): `kling/kling-v2-6`
  * [Kling V3 Omni](https://docs.comfy.org/development/comfy-router/models/kling/kling-v3-omni/code): `kling/kling-v3-omni`
  * [Kling V3](https://docs.comfy.org/development/comfy-router/models/kling/kling-v3/code): `kling/kling-v3`
  * [Kling Video O1](https://docs.comfy.org/development/comfy-router/models/kling/kling-video-o1/code): `kling/kling-video-o1`
  * [Videos Avatar Image 2video](https://docs.comfy.org/development/comfy-router/models/kling/videos-avatar-image2video/code): `kling/videos-avatar-image2video`
  * [Videos Lip Sync](https://docs.comfy.org/development/comfy-router/models/kling/videos-lip-sync/code): `kling/videos-lip-sync`
  * [LTX 2.5 Fast](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-2-5-fast/code): `ltx/ltx-2-5-fast`
  * [LTX 2.5 Pro](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-2-5-pro/code): `ltx/ltx-2-5-pro`
  * [LTX Video Alpha Gen](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-alpha-gen/code): `ltx/ltx-video-alpha-gen`
  * [LTX Video Compositing](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-compositing/code): `ltx/ltx-video-compositing`
  * [LTX Video Layout To Render](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-layout-to-render/code): `ltx/ltx-video-layout-to-render`
  * [LTX Video Shot Edit](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-shot-edit/code): `ltx/ltx-video-shot-edit`
  * [LTX Video To Video Hdr](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-to-video-hdr/code): `ltx/ltx-video-to-video-hdr`
  * [LTX Video To Video Reframe](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-to-video-reframe/code): `ltx/ltx-video-to-video-reframe`
  * [LTX Video Upscale](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-upscale/code): `ltx/ltx-video-upscale`
  * [Ray 3.2](https://docs.comfy.org/development/comfy-router/models/luma_2/ray-3-2/code): `luma_2/ray-3.2`
  * [Muse Video 2.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-video-2-0/code): `meta/muse-video-2.0`
  * [MiniMax H3](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3/code): `minimax/minimax-h3`
  * [Pika 2.5 Image To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-2-5-image-to-video/code): `pika/pika-2.5-image-to-video`
  * [Pika 2.5 Text To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-2-5-text-to-video/code): `pika/pika-2.5-text-to-video`
  * [Pika H3 Flex Image To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code): `pika/pika-h3-flex-image-to-video`
  * [Pika H3 Flex Reference To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code): `pika/pika-h3-flex-reference-to-video`
  * [Pika H3 Flex Text To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-text-to-video/code): `pika/pika-h3-flex-text-to-video`
  * [Pika Soundtrack](https://docs.comfy.org/development/comfy-router/models/pika/pika-soundtrack/code): `pika/pika-soundtrack`
  * [V3.5](https://docs.comfy.org/development/comfy-router/models/pixverse/v3-5/code): `pixverse/v3.5`
  * [V6 Max](https://docs.comfy.org/development/comfy-router/models/pixverse/v6-max/code): `pixverse/v6-max`
  * [V6](https://docs.comfy.org/development/comfy-router/models/pixverse/v6/code): `pixverse/v6`
  * [V7](https://docs.comfy.org/development/comfy-router/models/pixverse/v7/code): `pixverse/v7`
  * [P Video 2 Pro Avatar](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-avatar/code): `pruna/p-video-2-pro-avatar`
  * [P Video 2 Pro Lipsync](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-lipsync/code): `pruna/p-video-2-pro-lipsync`
  * [P Video 2 Pro Reference](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-reference/code): `pruna/p-video-2-pro-reference`
  * [P Video 2 Pro Replace](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-replace/code): `pruna/p-video-2-pro-replace`
  * [P Video 2](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2/code): `pruna/p-video-2`
  * [P Video Upscale](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-upscale/code): `pruna/p-video-upscale`
  * [Aleph 2](https://docs.comfy.org/development/comfy-router/models/runway/aleph2/code): `runway/aleph2`
  * [Gen 4 Turbo](https://docs.comfy.org/development/comfy-router/models/runway/gen4-turbo/code): `runway/gen4_turbo`
  * [Magi 2 Image To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-image-to-video/code): `sandbase/magi-2-image-to-video`
  * [Magi 2 Reference To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-reference-to-video/code): `sandbase/magi-2-reference-to-video`
  * [Magi 2 Text To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-text-to-video/code): `sandbase/magi-2-text-to-video`
  * [Sync 3](https://docs.comfy.org/development/comfy-router/models/synclabs/sync-3/code): `synclabs/sync-3`
  * [Clean Audio Video](https://docs.comfy.org/development/comfy-router/models/veed/clean-audio-video/code): `veed/clean-audio-video`
  * [Fabric 1.0](https://docs.comfy.org/development/comfy-router/models/veed/fabric-1-0/code): `veed/fabric-1.0`
  * [Fabric 2.0](https://docs.comfy.org/development/comfy-router/models/veed/fabric-2-0/code): `veed/fabric-2.0`
  * [Fabric H3](https://docs.comfy.org/development/comfy-router/models/veed/fabric-h3/code): `veed/fabric-h3`
  * [Lipsync 2.0](https://docs.comfy.org/development/comfy-router/models/veed/lipsync-2-0/code): `veed/lipsync-2.0`
  * [Video Background Removal Fast](https://docs.comfy.org/development/comfy-router/models/veed/video-background-removal-fast/code): `veed/video-background-removal-fast`
  * [Video Background Removal Green Screen](https://docs.comfy.org/development/comfy-router/models/veed/video-background-removal-green-screen/code): `veed/video-background-removal-green-screen`
  * [Video Background Removal](https://docs.comfy.org/development/comfy-router/models/veed/video-background-removal/code): `veed/video-background-removal`
  * [Veo 3.1 Fast Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code): `veo/veo-3.1-fast-generate-001`
  * [Veo 3.1 Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-generate-001/code): `veo/veo-3.1-generate-001`
  * [Veo 3.1 Lite Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code): `veo/veo-3.1-lite-generate-001`
  * [Bach 1.0 Pro Ads](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-ads/code): `videorebirth/bach-1.0-pro-ads`
  * [Bach 1.0 Pro Film](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code): `videorebirth/bach-1.0-pro-film`
  * [Bach 1.0 Pro](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro/code): `videorebirth/bach-1.0-pro`
  * [Remake](https://docs.comfy.org/development/comfy-router/models/viggle/remake/code): `viggle/remake`
  * [Video Remix](https://docs.comfy.org/development/comfy-router/models/viggle/video-remix/code): `viggle/video-remix`
  * [HappyHorse 1.0 I2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-0-i2v/code): `wan/happyhorse-1.0-i2v`
  * [HappyHorse 1.0 R2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-0-r2v/code): `wan/happyhorse-1.0-r2v`
  * [HappyHorse 1.0 T2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-0-t2v/code): `wan/happyhorse-1.0-t2v`
  * [HappyHorse 1.0 Video Edit](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-0-video-edit/code): `wan/happyhorse-1.0-video-edit`
  * [HappyHorse 1.1 I2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-1-i2v/code): `wan/happyhorse-1.1-i2v`
  * [HappyHorse 1.1 R2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-1-r2v/code): `wan/happyhorse-1.1-r2v`
  * [HappyHorse 1.1 T2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-1-t2v/code): `wan/happyhorse-1.1-t2v`
  * [Happywan Prime](https://docs.comfy.org/development/comfy-router/models/wan/happywan-prime/code): `wan/happywan-prime`
  * [Happywan](https://docs.comfy.org/development/comfy-router/models/wan/happywan/code): `wan/happywan`
  * [Wan 2.5 I2V Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-i2v-preview/code): `wan/wan2.5-i2v-preview`
  * [Wan 2.5 T2V Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-t2v-preview/code): `wan/wan2.5-t2v-preview`
  * [Wan 2.6 I2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-i2v/code): `wan/wan2.6-i2v`
  * [Wan 2.6 R2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-r2v/code): `wan/wan2.6-r2v`
  * [Wan 2.6 T2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-t2v/code): `wan/wan2.6-t2v`
  * [Wan 2.7 I2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-i2v/code): `wan/wan2.7-i2v`
  * [Wan 2.7 R2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-r2v/code): `wan/wan2.7-r2v`
  * [Wan 2.7 T2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-t2v/code): `wan/wan2.7-t2v`
  * [Wan 2.7 Video Edit](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-videoedit/code): `wan/wan2.7-videoedit`
  * [Wan 3.0 Video Prime](https://docs.comfy.org/development/comfy-router/models/wan/wan3-0-video-prime/code): `wan/wan3.0-video-prime`
  * [Wan 3.0 Video](https://docs.comfy.org/development/comfy-router/models/wan/wan3-0-video/code): `wan/wan3.0-video`
  * [Flashvsr](https://docs.comfy.org/development/comfy-router/models/wavespeed/flashvsr/code): `wavespeed/flashvsr`
  * [Grok Imagine Video 1.5 Lite](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-video-1-5-lite/code): `xai/grok-imagine-video-1.5-lite`
  * [Grok Imagine Video 1.5 Preview](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-video-1-5-preview/code): `xai/grok-imagine-video-1.5-preview`
  * [Grok Imagine Video 1.5](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-video-1-5/code): `xai/grok-imagine-video-1.5`
  * [Grok Imagine Video](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-video/code): `xai/grok-imagine-video`



Image (150)

  * [SwitchX](https://docs.comfy.org/development/comfy-router/models/beeble/switchx/code): `beeble/switchx`
  * [Erase V1](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/erase-v1/code): `bfl/erase-v1`
  * [Flux 1.1 Pro Ultra Image](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code): `bfl/flux-pro-1.1-ultra`
  * [FLUX.1 Kontext](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-1-kontext/code): `bfl/flux-kontext-pro`
  * [FLUX 2 Max](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-2-max/code): `bfl/flux-2-max`
  * [FLUX 2 Pro](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-2-pro/code): `bfl/flux-2-pro`
  * [FLUX 3.1 Image](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-1-image/code): `bfl/flux-3.1-image`
  * [FLUX 3 Image](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-image/code): `bfl/flux-3-image`
  * [FLUX Pro 1.0 Expand](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-pro-1-0-expand/code): `bfl/flux-pro-1.0-expand`
  * [FLUX Pro 1.0 Fill](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-pro-1-0-fill/code): `bfl/flux-pro-1.0-fill`
  * [VTO V1](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/vto-v1/code): `bfl/vto-v1`
  * [Fibo](https://docs.comfy.org/development/comfy-router/models/bria/fibo/code): `bria/fibo`
  * [Image Edit Add Object By Text](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-add-object-by-text/code): `bria/image-edit-add-object-by-text`
  * [Image Edit Erase By Text](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-erase-by-text/code): `bria/image-edit-erase-by-text`
  * [Image Edit Erase Foreground](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-erase-foreground/code): `bria/image-edit-erase-foreground`
  * [Image Edit Erase](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-erase/code): `bria/image-edit-erase`
  * [Image Edit Expand](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-expand/code): `bria/image-edit-expand`
  * [Image Edit Gen Fill](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-gen-fill/code): `bria/image-edit-gen-fill`
  * [Image Edit Increase Resolution](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-increase-resolution/code): `bria/image-edit-increase-resolution`
  * [Image Edit Product Holding](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-product-holding/code): `bria/image-edit-product-holding`
  * [Image Edit Product Virtual Tryon](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-product-virtual-tryon/code): `bria/image-edit-product-virtual-tryon`
  * [Image Edit Relight](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-relight/code): `bria/image-edit-relight`
  * [Image Edit Remove Background Guided](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-remove-background-guided/code): `bria/image-edit-remove-background-guided`
  * [Image Edit Remove Background](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-remove-background/code): `bria/image-edit-remove-background`
  * [Image Edit Replace Background](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-replace-background/code): `bria/image-edit-replace-background`
  * [Image Edit Replace Object By Text](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-replace-object-by-text/code): `bria/image-edit-replace-object-by-text`
  * [Image Edit Reseason](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-reseason/code): `bria/image-edit-reseason`
  * [Image Edit Restore](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-restore/code): `bria/image-edit-restore`
  * [Image Upscale Exact](https://docs.comfy.org/development/comfy-router/models/bria/image-upscale-exact/code): `bria/image-upscale-exact`
  * [Image](https://docs.comfy.org/development/comfy-router/models/bria/image/code): `bria/image`
  * [Seedream 4.0 250828](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-4-0-250828/code): `byteplus/seedream-4-0-250828`
  * [Seedream 4.5 251128](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-4-5-251128/code): `byteplus/seedream-4-5-251128`
  * [Seedream 5.0 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-0-260128/code): `byteplus/seedream-5-0-260128`
  * [Seedream 5.0 Flash 260915](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-0-flash-260915/code): `byteplus/seedream-5-0-flash-260915`
  * [Seedream 5.0 Pro 260628](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-0-pro-260628/code): `byteplus/seedream-5-0-pro-260628`
  * [Seedream 5.5 261028](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-5-261028/code): `byteplus/seedream-5-5-261028`
  * [Comfy Tatami Image To Material](https://docs.comfy.org/development/comfy-router/models/comfy-cloud/comfy-tatami-image-to-material/code): `comfy-cloud/comfy-tatami-image-to-material`
  * [Comfy Tatami Text To Material](https://docs.comfy.org/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code): `comfy-cloud/comfy-tatami-text-to-material`
  * [Crystal Upscaler](https://docs.comfy.org/development/comfy-router/models/fal/crystal-upscaler/code): `fal/crystal-upscaler`
  * [Patina](https://docs.comfy.org/development/comfy-router/models/fal/patina/code): `fal/patina`
  * [AI Image Relight](https://docs.comfy.org/development/comfy-router/models/freepik/ai-image-relight/code): `freepik/ai-image-relight`
  * [AI Image Style Transfer](https://docs.comfy.org/development/comfy-router/models/freepik/ai-image-style-transfer/code): `freepik/ai-image-style-transfer`
  * [AI Image Upscaler Precision V2](https://docs.comfy.org/development/comfy-router/models/freepik/ai-image-upscaler-precision-v2/code): `freepik/ai-image-upscaler-precision-v2`
  * [AI Skin Enhancer Creative](https://docs.comfy.org/development/comfy-router/models/freepik/ai-skin-enhancer-creative/code): `freepik/ai-skin-enhancer-creative`
  * [AI Skin Enhancer Faithful](https://docs.comfy.org/development/comfy-router/models/freepik/ai-skin-enhancer-faithful/code): `freepik/ai-skin-enhancer-faithful`
  * [AI Skin Enhancer Flexible](https://docs.comfy.org/development/comfy-router/models/freepik/ai-skin-enhancer-flexible/code): `freepik/ai-skin-enhancer-flexible`
  * [Gemini 2.5 Flash Image](https://docs.comfy.org/development/comfy-router/models/google/gemini-2-5-flash-image/code): `vertexai/gemini-2.5-flash-image`
  * [Gemini Nano Banana 2.1](https://docs.comfy.org/development/comfy-router/models/google/gemini-nano-banana-2-1/code): `vertexai/gemini-nano-banana-2.1`
  * [Gemini Nano Banana Pro 3](https://docs.comfy.org/development/comfy-router/models/google/gemini-nano-banana-pro-3/code): `vertexai/gemini-nano-banana-pro-3`
  * [Nano Banana 2 Lite](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-2-lite/code): `vertexai/gemini-3.1-flash-lite-image`
  * [Nano Banana 2](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-2/code): `vertexai/gemini-3.1-flash-image`
  * [Nano Banana Pro](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-pro/code): `vertexai/gemini-3-pro-image`
  * [Embroidery](https://docs.comfy.org/development/comfy-router/models/hi3d/embroidery/code): `hi3d/embroidery`
  * [Relief](https://docs.comfy.org/development/comfy-router/models/hi3d/relief/code): `hi3d/relief`
  * [Ideogram 4.5](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-4-5/code): `ideogram/ideogram-4-5`
  * [Ideogram 4.6 Layerize](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-4-6-layerize/code): `ideogram/ideogram-4-6-layerize`
  * [Ideogram 4.6](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-4-6/code): `ideogram/ideogram-4-6`
  * [Ideogram V3](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-v3/code): `ideogram/ideogram-v3`
  * [Ideogram 4.0](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-v4/code): `ideogram/ideogram-v4`
  * [P Image Ideogram](https://docs.comfy.org/development/comfy-router/models/ideogram/p-image-ideogram/code): `ideogram/p-image-ideogram`
  * [Kling Image 4.0](https://docs.comfy.org/development/comfy-router/models/kling/kling-image-4-0/code): `kling/kling-image-4.0`
  * [Kling Image O1](https://docs.comfy.org/development/comfy-router/models/kling/kling-image-o1/code): `kling/kling-image-o1`
  * [Kling Long Image 4.0](https://docs.comfy.org/development/comfy-router/models/kling/kling-long-image-4-0/code): `kling/kling-long-image-4.0`
  * [Krea 2 Large](https://docs.comfy.org/development/comfy-router/models/krea/krea-2-large/code): `krea/krea-2-large`
  * [Krea 2 Medium Turbo](https://docs.comfy.org/development/comfy-router/models/krea/krea-2-medium-turbo/code): `krea/krea-2-medium-turbo`
  * [Krea 2 Medium](https://docs.comfy.org/development/comfy-router/models/krea/krea-2-medium/code): `krea/krea-2-medium`
  * [Krea 2](https://docs.comfy.org/development/comfy-router/models/krea/krea-2/code): `krea/krea-2`
  * [Krea 3](https://docs.comfy.org/development/comfy-router/models/krea/krea-3/code): `krea/krea-3`
  * [Uni 1 Max](https://docs.comfy.org/development/comfy-router/models/luma_2/uni-1-max/code): `luma_2/uni-1-max`
  * [Uni 1](https://docs.comfy.org/development/comfy-router/models/luma_2/uni-1/code): `luma_2/uni-1`
  * [Relief](https://docs.comfy.org/development/comfy-router/models/meshy/relief/code): `meshy/relief`
  * [Muse Image 1.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-image-1-0/code): `meta/muse-image-1.0`
  * [Muse Image 2.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-image-2-0/code): `meta/muse-image-2.0`
  * [MiniMax H3 Image Highspeed](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code): `minimax/minimax-h3-image-highspeed`
  * [MiniMax H3 Image](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3-image/code): `minimax/minimax-h3-image`
  * [Moss Image Base 1.0](https://docs.comfy.org/development/comfy-router/models/moss/moss-image-base-1-0/code): `moss/moss-image-base-1.0`
  * [Moss Image Sft 1.0](https://docs.comfy.org/development/comfy-router/models/moss/moss-image-sft-1-0/code): `moss/moss-image-sft-1.0`
  * [GPT Image 2.5 Flare](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2-5-flare/code): `openai/gpt-image-2.5-flare`
  * [GPT Image 2.5 Sunburst](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2-5-sunburst/code): `openai/gpt-image-2.5-sunburst`
  * [GPT Image 2.6 Flare](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2-6-flare/code): `openai/gpt-image-2.6-flare`
  * [GPT Image 2.6 Sunburst](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code): `openai/gpt-image-2.6-sunburst`
  * [GPT Image 2](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2/code): `openai/gpt-image-2`
  * [Images](https://docs.comfy.org/development/comfy-router/models/openrouter/images/code): `openrouter/images`
  * [Arrow 2.5 Edit SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-edit-svg/code): `quiver/arrow-2.5-edit-svg`
  * [Arrow 2.5 Icon Edit](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-icon-edit/code): `quiver/arrow-2.5-icon-edit`
  * [Arrow 2.5 Icon Set](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-icon-set/code): `quiver/arrow-2.5-icon-set`
  * [Arrow 2.5 Image To SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-image-to-svg/code): `quiver/arrow-2.5-image-to-svg`
  * [Arrow 2.5 Telos Edit SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-edit-svg/code): `quiver/arrow-2.5-telos-edit-svg`
  * [Arrow 2.5 Telos Icon Edit](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code): `quiver/arrow-2.5-telos-icon-edit`
  * [Arrow 2.5 Telos Icon Set](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code): `quiver/arrow-2.5-telos-icon-set`
  * [Arrow 2.5 Telos Image To SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code): `quiver/arrow-2.5-telos-image-to-svg`
  * [Arrow 2.5 Telos](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos/code): `quiver/arrow-2.5-telos`
  * [Arrow 2.5](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5/code): `quiver/arrow-2.5`
  * [Arrow 2 Telos](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-telos/code): `quiver/arrow-2-telos`
  * [Arrow 2](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2/code): `quiver/arrow-2`
  * [Qwen Image 3.0 Pro](https://docs.comfy.org/development/comfy-router/models/qwen/qwen-image-3-0-pro/code): `qwen/qwen-image-3.0-pro`
  * [Qwen Image 3.0](https://docs.comfy.org/development/comfy-router/models/qwen/qwen-image-3-0/code): `qwen/qwen-image-3.0`
  * [Images Vectorize](https://docs.comfy.org/development/comfy-router/models/recraft/images-vectorize/code): `recraft/images-vectorize`
  * [Recraft V2](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv2/code): `recraft/recraftv2`
  * [Recraft V3](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv3/code): `recraft/recraftv3`
  * [Recraft V4.1 Flash V2](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-flash-v2/code): `recraft/recraftv4_1_flash_v2`
  * [Recraft V4.1 Pro Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-pro-vector/code): `recraft/recraftv4_1_pro_vector`
  * [Recraft V4.1 Pro](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-pro/code): `recraft/recraftv4_1_pro`
  * [Recraft V4.1 Utility Pro Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-utility-pro-vector/code): `recraft/recraftv4_1_utility_pro_vector`
  * [Recraft V4.1 Utility Pro](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-utility-pro/code): `recraft/recraftv4_1_utility_pro`
  * [Recraft V4.1 Utility Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-utility-vector/code): `recraft/recraftv4_1_utility_vector`
  * [Recraft V4.1 Utility](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-utility/code): `recraft/recraftv4_1_utility`
  * [Recraft V4.1 Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-vector/code): `recraft/recraftv4_1_vector`
  * [Recraft V4.1](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1/code): `recraft/recraftv4_1`
  * [Recraft V4 Pro](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-pro/code): `recraft/recraftv4_pro`
  * [Recraft V4 Styles Pro Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-styles-pro-vector/code): `recraft/recraftv4_styles_pro_vector`
  * [Recraft V4 Styles Pro](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-styles-pro/code): `recraft/recraftv4_styles_pro`
  * [Recraft V4 Styles Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-styles-vector/code): `recraft/recraftv4_styles_vector`
  * [Recraft V4 Styles](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-styles/code): `recraft/recraftv4_styles`
  * [Recraft V4](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4/code): `recraft/recraftv4`
  * [Gen 4 Image](https://docs.comfy.org/development/comfy-router/models/runway/gen4-image/code): `runway/gen4_image`
  * [Control Sketch](https://docs.comfy.org/development/comfy-router/models/stability/control-sketch/code): `stability/control-sketch`
  * [Control Structure](https://docs.comfy.org/development/comfy-router/models/stability/control-structure/code): `stability/control-structure`
  * [Control Style Transfer](https://docs.comfy.org/development/comfy-router/models/stability/control-style-transfer/code): `stability/control-style-transfer`
  * [Control Style](https://docs.comfy.org/development/comfy-router/models/stability/control-style/code): `stability/control-style`
  * [Edit Erase](https://docs.comfy.org/development/comfy-router/models/stability/edit-erase/code): `stability/edit-erase`
  * [Edit Inpaint](https://docs.comfy.org/development/comfy-router/models/stability/edit-inpaint/code): `stability/edit-inpaint`
  * [Edit Outpaint](https://docs.comfy.org/development/comfy-router/models/stability/edit-outpaint/code): `stability/edit-outpaint`
  * [Edit Remove Background](https://docs.comfy.org/development/comfy-router/models/stability/edit-remove-background/code): `stability/edit-remove-background`
  * [Edit Replace Background And Relight](https://docs.comfy.org/development/comfy-router/models/stability/edit-replace-background-and-relight/code): `stability/edit-replace-background-and-relight`
  * [Edit Search And Recolor](https://docs.comfy.org/development/comfy-router/models/stability/edit-search-and-recolor/code): `stability/edit-search-and-recolor`
  * [Edit Search And Replace](https://docs.comfy.org/development/comfy-router/models/stability/edit-search-and-replace/code): `stability/edit-search-and-replace`
  * [Generate Core](https://docs.comfy.org/development/comfy-router/models/stability/generate-core/code): `stability/generate-core`
  * [Generate Ultra](https://docs.comfy.org/development/comfy-router/models/stability/generate-ultra/code): `stability/generate-ultra`
  * [Sd3.5 Flash](https://docs.comfy.org/development/comfy-router/models/stability/sd3-5-flash/code): `stability/sd3.5-flash`
  * [Sd3.5 Large Turbo](https://docs.comfy.org/development/comfy-router/models/stability/sd3-5-large-turbo/code): `stability/sd3.5-large-turbo`
  * [Sd3.5 Large](https://docs.comfy.org/development/comfy-router/models/stability/sd3-5-large/code): `stability/sd3.5-large`
  * [Sd3.5 Medium](https://docs.comfy.org/development/comfy-router/models/stability/sd3-5-medium/code): `stability/sd3.5-medium`
  * [Sdxl 1.0 Image To Image](https://docs.comfy.org/development/comfy-router/models/stability/sdxl-1-0-image-to-image/code): `stability/sdxl-1.0-image-to-image`
  * [Sdxl 1.0 Masking](https://docs.comfy.org/development/comfy-router/models/stability/sdxl-1-0-masking/code): `stability/sdxl-1.0-masking`
  * [Sdxl 1.0 Text To Image](https://docs.comfy.org/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code): `stability/sdxl-1.0-text-to-image`
  * [Upscale Conservative](https://docs.comfy.org/development/comfy-router/models/stability/upscale-conservative/code): `stability/upscale-conservative`
  * [Upscale Creative](https://docs.comfy.org/development/comfy-router/models/stability/upscale-creative/code): `stability/upscale-creative`
  * [Upscale Fast](https://docs.comfy.org/development/comfy-router/models/stability/upscale-fast/code): `stability/upscale-fast`
  * [Hunyuan Image 3.5](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-image-3-5/code): `tencent/hunyuan-image-3.5`
  * [Jst 2 Scene View](https://docs.comfy.org/development/comfy-router/models/viggle/jst-2-scene-view/code): `viggle/jst-2-scene-view`
  * [Jst 2 Scene](https://docs.comfy.org/development/comfy-router/models/viggle/jst-2-scene/code): `viggle/jst-2-scene`
  * [Wan 2.5 I2I Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-i2i-preview/code): `wan/wan2.5-i2i-preview`
  * [Wan 2.5 T2I Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-t2i-preview/code): `wan/wan2.5-t2i-preview`
  * [Seedvr 2](https://docs.comfy.org/development/comfy-router/models/wavespeed/seedvr2/code): `wavespeed/seedvr2`
  * [Ultimate Image Upscaler](https://docs.comfy.org/development/comfy-router/models/wavespeed/ultimate-image-upscaler/code): `wavespeed/ultimate-image-upscaler`
  * [Grok Imagine Image 2.0](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-image-2-0/code): `xai/grok-imagine-image-2.0`
  * [Grok Imagine Image Pro](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-image-pro/code): `xai/grok-imagine-image-pro`
  * [Grok Imagine Image Quality](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-image-quality/code): `xai/grok-imagine-image-quality`
  * [Grok Imagine Image](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-image/code): `xai/grok-imagine-image`



Audio (79)

  * [FLUX 3.1 Video](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-1-video/code): `bfl/flux-3.1-video`
  * [FLUX 3 Video](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-video/code): `bfl/flux-3-video`
  * [Dola Seed TTS 3.0](https://docs.comfy.org/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code): `byteplus/dola-seed-tts-3.0`
  * [Dreamina Seedance 2.0 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code): `byteplus/dreamina-seedance-2-0-260128`
  * [Dreamina Seedance 2.0 Fast 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-fast-260128/code): `byteplus/dreamina-seedance-2-0-fast-260128`
  * [Dreamina Seedance 2.0 Mini](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-mini/code): `byteplus/dreamina-seedance-2-0-mini`
  * [Dreamina Seedance 2.5 260628](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code): `byteplus/dreamina-seedance-2-5-260628`
  * [Dreamina Seedance 2.5 Flash 261115](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-5-flash-261115/code): `byteplus/dreamina-seedance-2-5-flash-261115`
  * [Dreamina Seedance 2.6 261215](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-6-261215/code): `byteplus/dreamina-seedance-2-6-261215`
  * [Dreamina Seedance 2.6 Flash 261215](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-6-flash-261215/code): `byteplus/dreamina-seedance-2-6-flash-261215`
  * [Seed Audio 1.0 Multilingual](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-audio-1-0-multilingual/code): `byteplus/seed-audio-1.0-multilingual`
  * [Seed Audio 1.0](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-audio-1-0/code): `byteplus/seed-audio-1.0`
  * [Seed Audio 1.5 261128](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code): `byteplus/seed-audio-1-5-261128`
  * [Omnihuman 2.0](https://docs.comfy.org/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code): `byteplusomnihuman/omnihuman-2.0`
  * [Eleven Multilingual V2](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code): `elevenlabs/eleven_multilingual_v2`
  * [Eleven Sfx V2](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code): `elevenlabs/eleven_sfx_v2`
  * [Eleven Sfx V3](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code): `elevenlabs/eleven_sfx_v3`
  * [Eleven V3](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-v3/code): `elevenlabs/eleven_v3`
  * [Eleven V4 Turbo](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code): `elevenlabs/eleven_v4_turbo`
  * [Eleven V4](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-v4/code): `elevenlabs/eleven_v4`
  * [FLUX 3 Max I2V](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max-i2v/code): `fal/flux-3-max-i2v`
  * [FLUX 3 Max Keyframes](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max-keyframes/code): `fal/flux-3-max-keyframes`
  * [FLUX 3 Max](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max/code): `fal/flux-3-max`
  * [H3 Max Turbo](https://docs.comfy.org/development/comfy-router/models/fal/h3-max-turbo/code): `fal/h3-max-turbo`
  * [H3 Max](https://docs.comfy.org/development/comfy-router/models/fal/h3-max/code): `fal/h3-max`
  * [Recast Pro](https://docs.comfy.org/development/comfy-router/models/fal/recast-pro/code): `fal/recast-pro`
  * [S2.1 Pro](https://docs.comfy.org/development/comfy-router/models/fishaudio/s2-1-pro/code): `fishaudio/s2.1-pro`
  * [S3 Pro](https://docs.comfy.org/development/comfy-router/models/fishaudio/s3-pro/code): `fishaudio/s3-pro`
  * [Lyria 3.5](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/lyria-3-5/code): `gemini-interactions/lyria-3.5`
  * [Gemini 3.8 Flash Lite TTS](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code): `vertexai/gemini-3.8-flash-lite-tts`
  * [Gemini 3.8 Flash TTS](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-8-flash-tts/code): `vertexai/gemini-3.8-flash-tts`
  * [Starfish](https://docs.comfy.org/development/comfy-router/models/heygen/starfish/code): `heygen/starfish`
  * [Higgsfield Kling 3.4k](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code): `higgsfield/higgsfield-kling-3-4k`
  * [Higgsfield Kling 3 Pro](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code): `higgsfield/higgsfield-kling-3-pro`
  * [LTX 2.5 Fast](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-2-5-fast/code): `ltx/ltx-2-5-fast`
  * [LTX 2.5 Pro](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-2-5-pro/code): `ltx/ltx-2-5-pro`
  * [LTX Video Compositing](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-compositing/code): `ltx/ltx-video-compositing`
  * [LTX Video Layout To Render](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-layout-to-render/code): `ltx/ltx-video-layout-to-render`
  * [LTX Video Shot Edit](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-shot-edit/code): `ltx/ltx-video-shot-edit`
  * [LTX Video Upscale](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-upscale/code): `ltx/ltx-video-upscale`
  * [Muse Video 2.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-video-2-0/code): `meta/muse-video-2.0`
  * [MiniMax H3](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3/code): `minimax/minimax-h3`
  * [Pika H3 Flex Image To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code): `pika/pika-h3-flex-image-to-video`
  * [Pika H3 Flex Reference To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code): `pika/pika-h3-flex-reference-to-video`
  * [Pika H3 Flex Text To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-text-to-video/code): `pika/pika-h3-flex-text-to-video`
  * [Pika Music](https://docs.comfy.org/development/comfy-router/models/pika/pika-music/code): `pika/pika-music`
  * [Pika Soundtrack](https://docs.comfy.org/development/comfy-router/models/pika/pika-soundtrack/code): `pika/pika-soundtrack`
  * [P Video 2 Pro Avatar](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-avatar/code): `pruna/p-video-2-pro-avatar`
  * [P Video 2 Pro Lipsync](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-lipsync/code): `pruna/p-video-2-pro-lipsync`
  * [P Video 2 Pro Reference](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-reference/code): `pruna/p-video-2-pro-reference`
  * [P Video 2 Pro Replace](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-replace/code): `pruna/p-video-2-pro-replace`
  * [P Video 2](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2/code): `pruna/p-video-2`
  * [P Video Upscale](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-upscale/code): `pruna/p-video-upscale`
  * [Magi 2 Image To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-image-to-video/code): `sandbase/magi-2-image-to-video`
  * [Magi 2 Reference To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-reference-to-video/code): `sandbase/magi-2-reference-to-video`
  * [Magi 2 Text To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-text-to-video/code): `sandbase/magi-2-text-to-video`
  * [Clean Audio Video](https://docs.comfy.org/development/comfy-router/models/veed/clean-audio-video/code): `veed/clean-audio-video`
  * [Clean Audio](https://docs.comfy.org/development/comfy-router/models/veed/clean-audio/code): `veed/clean-audio`
  * [Fabric 1.0](https://docs.comfy.org/development/comfy-router/models/veed/fabric-1-0/code): `veed/fabric-1.0`
  * [Fabric 2.0](https://docs.comfy.org/development/comfy-router/models/veed/fabric-2-0/code): `veed/fabric-2.0`
  * [Fabric H3](https://docs.comfy.org/development/comfy-router/models/veed/fabric-h3/code): `veed/fabric-h3`
  * [Lipsync 2.0](https://docs.comfy.org/development/comfy-router/models/veed/lipsync-2-0/code): `veed/lipsync-2.0`
  * [Veo 3.1 Fast Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code): `veo/veo-3.1-fast-generate-001`
  * [Veo 3.1 Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-generate-001/code): `veo/veo-3.1-generate-001`
  * [Veo 3.1 Lite Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code): `veo/veo-3.1-lite-generate-001`
  * [Bach 1.0 Pro Ads](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-ads/code): `videorebirth/bach-1.0-pro-ads`
  * [Bach 1.0 Pro Film](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code): `videorebirth/bach-1.0-pro-film`
  * [Bach 1.0 Pro](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro/code): `videorebirth/bach-1.0-pro`
  * [Happywan Prime](https://docs.comfy.org/development/comfy-router/models/wan/happywan-prime/code): `wan/happywan-prime`
  * [Happywan](https://docs.comfy.org/development/comfy-router/models/wan/happywan/code): `wan/happywan`
  * [Wan 2.5 I2V Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-i2v-preview/code): `wan/wan2.5-i2v-preview`
  * [Wan 2.5 T2V Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-t2v-preview/code): `wan/wan2.5-t2v-preview`
  * [Wan 2.6 I2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-i2v/code): `wan/wan2.6-i2v`
  * [Wan 2.6 R2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-r2v/code): `wan/wan2.6-r2v`
  * [Wan 2.6 T2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-t2v/code): `wan/wan2.6-t2v`
  * [Wan 2.7 I2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-i2v/code): `wan/wan2.7-i2v`
  * [Wan 2.7 T2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-t2v/code): `wan/wan2.7-t2v`
  * [Wan 3.0 Video Prime](https://docs.comfy.org/development/comfy-router/models/wan/wan3-0-video-prime/code): `wan/wan3.0-video-prime`
  * [Wan 3.0 Video](https://docs.comfy.org/development/comfy-router/models/wan/wan3-0-video/code): `wan/wan3.0-video`



3D (59)

  * [Seed 3D 3.0](https://docs.comfy.org/development/comfy-router/models/byteplus/seed3d-3-0/code): `byteplus/seed3d-3.0`
  * [Waffle Cone 3D](https://docs.comfy.org/development/comfy-router/models/byteplus/waffle-cone-3d/code): `byteplus/waffle-cone-3d`
  * [Swing Choreo](https://docs.comfy.org/development/comfy-router/models/cartwheel/swing-choreo/code): `cartwheel/swing-choreo`
  * [Swing Sketch](https://docs.comfy.org/development/comfy-router/models/cartwheel/swing-sketch/code): `cartwheel/swing-sketch`
  * [Hi3dv3.0](https://docs.comfy.org/development/comfy-router/models/hi3d/hi3dv3-0/code): `hi3d/hi3dv3.0`
  * [Multicolor](https://docs.comfy.org/development/comfy-router/models/hi3d/multicolor/code): `hi3d/multicolor`
  * [Relief](https://docs.comfy.org/development/comfy-router/models/hi3d/relief/code): `hi3d/relief`
  * [Split](https://docs.comfy.org/development/comfy-router/models/hi3d/split/code): `hi3d/split`
  * [Animations](https://docs.comfy.org/development/comfy-router/models/meshy/animations/code): `meshy/animations`
  * [Meshy 6 Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-6-image-to-3d/code): `meshy/meshy-6-image-to-3d`
  * [Meshy 6 Multi Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-6-multi-image-to-3d/code): `meshy/meshy-6-multi-image-to-3d`
  * [Meshy 6](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-6/code): `meshy/meshy-6`
  * [Meshy 7.1 Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-1-image-to-3d/code): `meshy/meshy-7.1-image-to-3d`
  * [Meshy 7.1 Multi Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-1-multi-image-to-3d/code): `meshy/meshy-7.1-multi-image-to-3d`
  * [Meshy 7.1](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-1/code): `meshy/meshy-7.1`
  * [Meshy 7.5 Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-5-image-to-3d/code): `meshy/meshy-7.5-image-to-3d`
  * [Meshy 7.5 Multi Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-5-multi-image-to-3d/code): `meshy/meshy-7.5-multi-image-to-3d`
  * [Meshy 7.5](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-5/code): `meshy/meshy-7.5`
  * [Meshy 7 Retexture](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-retexture/code): `meshy/meshy-7-retexture`
  * [Meshy 7](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7/code): `meshy/meshy-7`
  * [Meshy Latest Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-latest-image-to-3d/code): `meshy/meshy-latest-image-to-3d`
  * [Meshy Latest Multi Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-latest-multi-image-to-3d/code): `meshy/meshy-latest-multi-image-to-3d`
  * [Meshy Latest](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-latest/code): `meshy/meshy-latest`
  * [Meshy N1](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-n1/code): `meshy/meshy-n1`
  * [Meshy T2.5 Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t2-5-image-to-3d/code): `meshy/meshy-t2.5-image-to-3d`
  * [Meshy T2.5](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t2-5/code): `meshy/meshy-t2.5`
  * [Meshy T3 Preview Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code): `meshy/meshy-t3-preview-image-to-3d`
  * [Meshy T3 Preview](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview/code): `meshy/meshy-t3-preview`
  * [Model Edit](https://docs.comfy.org/development/comfy-router/models/meshy/model-edit/code): `meshy/model-edit`
  * [Relief](https://docs.comfy.org/development/comfy-router/models/meshy/relief/code): `meshy/relief`
  * [Remesh](https://docs.comfy.org/development/comfy-router/models/meshy/remesh/code): `meshy/remesh`
  * [Rigging](https://docs.comfy.org/development/comfy-router/models/meshy/rigging/code): `meshy/rigging`
  * [Video To Motion](https://docs.comfy.org/development/comfy-router/models/meshy/video-to-motion/code): `meshy/video-to-motion`
  * [Stable Fast 3D](https://docs.comfy.org/development/comfy-router/models/stability/stable-fast-3d/code): `stability/stable-fast-3d`
  * [Stable Point Aware 3D](https://docs.comfy.org/development/comfy-router/models/stability/stable-point-aware-3d/code): `stability/stable-point-aware-3d`
  * [Hunyuan 3D Part](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-3d-part/code): `tencent/hunyuan-3d-part`
  * [Hunyuan 3D Smart Topology](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code): `tencent/hunyuan-3d-smart-topology`
  * [Hunyuan 3D Texture Edit](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code): `tencent/hunyuan-3d-texture-edit`
  * [Hunyuan 3D Uv](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-3d-uv/code): `tencent/hunyuan-3d-uv`
  * [Hy 3D 3.6](https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-3-6/code): `tencent/hy-3d-3.6`
  * [Hy 3D Polygen Mesh 3.0](https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code): `tencent/hy-3d-polygen-mesh-3.0`
  * [P1 20260311 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p1-20260311-image-to-model/code): `tripo/p1-20260311-image-to-model`
  * [P1 20260311 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code): `tripo/p1-20260311-multiview-to-model`
  * [P1 20260311 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p1-20260311-text-to-model/code): `tripo/p1-20260311-text-to-model`
  * [P2 20260801 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p2-20260801-image-to-model/code): `tripo/p2-20260801-image-to-model`
  * [P2 20260801 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p2-20260801-multiview-to-model/code): `tripo/p2-20260801-multiview-to-model`
  * [P2 20260801 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p2-20260801-text-to-model/code): `tripo/p2-20260801-text-to-model`
  * [V3.0 20250812 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-0-20250812-image-to-model/code): `tripo/v3.0-20250812-image-to-model`
  * [V3.0 20250812 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-0-20250812-multiview-to-model/code): `tripo/v3.0-20250812-multiview-to-model`
  * [V3.0 20250812 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-0-20250812-text-to-model/code): `tripo/v3.0-20250812-text-to-model`
  * [V3.1 20260211 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-image-to-model/code): `tripo/v3.1-20260211-image-to-model`
  * [V3.1 20260211 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-multiview-to-model/code): `tripo/v3.1-20260211-multiview-to-model`
  * [V3.1 20260211 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-text-to-model/code): `tripo/v3.1-20260211-text-to-model`
  * [V3.5 20261108 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-5-20261108-image-to-model/code): `tripo/v3.5-20261108-image-to-model`
  * [V3.5 20261108 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-5-20261108-multiview-to-model/code): `tripo/v3.5-20261108-multiview-to-model`
  * [V3.5 20261108 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-5-20261108-text-to-model/code): `tripo/v3.5-20261108-text-to-model`
  * [Jst 2 Scene](https://docs.comfy.org/development/comfy-router/models/viggle/jst-2-scene/code): `viggle/jst-2-scene`
  * [Motion Capture](https://docs.comfy.org/development/comfy-router/models/viggle/motion-capture/code): `viggle/motion-capture`
  * [Text To Motion](https://docs.comfy.org/development/comfy-router/models/viggle/text-to-motion/code): `viggle/text-to-motion`



Text (58)

  * [Claude Fable 5.1](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-fable-5-1/code): `anthropic/claude-fable-5-1`
  * [Claude Fable 5.2](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-fable-5-2/code): `anthropic/claude-fable-5-2`
  * [Claude Fable 5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-fable-5/code): `anthropic/claude-fable-5`
  * [Claude Haiku 4.5 20251001](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code): `anthropic/claude-haiku-4-5-20251001`
  * [Claude Opus 4.6](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-4-6/code): `anthropic/claude-opus-4-6`
  * [Claude Opus 4.7](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-4-7/code): `anthropic/claude-opus-4-7`
  * [Claude Opus 4.8](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-4-8/code): `anthropic/claude-opus-4-8`
  * [Claude Opus 5.5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-5-5/code): `anthropic/claude-opus-5-5`
  * [Claude Opus 5.6](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-5-6/code): `anthropic/claude-opus-5-6`
  * [Claude Opus 5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-5/code): `anthropic/claude-opus-5`
  * [Claude Sonnet 4.6](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-sonnet-4-6/code): `anthropic/claude-sonnet-4-6`
  * [Claude Sonnet 5.5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-sonnet-5-5/code): `anthropic/claude-sonnet-5-5`
  * [Claude Sonnet 5.6](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-sonnet-5-6/code): `anthropic/claude-sonnet-5-6`
  * [Claude Sonnet 5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-sonnet-5/code): `anthropic/claude-sonnet-5`
  * [Seed 2.0 Lite 260228](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-2-0-lite-260228/code): `byteplus/seed-2-0-lite-260228`
  * [Seed 2.0 Mini 260215](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code): `byteplus/seed-2-0-mini-260215`
  * [Seed 2.0 Pro 260328](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-2-0-pro-260328/code): `byteplus/seed-2-0-pro-260328`
  * [Gemini Decision 1](https://docs.comfy.org/development/comfy-router/models/gemini-decisions/gemini-decision-1/code): `gemini-decisions/gemini-decision-1`
  * [Gemini Decision 2](https://docs.comfy.org/development/comfy-router/models/gemini-decisions/gemini-decision-2/code): `gemini-decisions/gemini-decision-2`
  * [Gemini Omni 1.1 Flash](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-1-1-flash/code): `gemini-interactions/gemini-omni-1.1-flash`
  * [Gemini Omni 1.2 Flash](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code): `gemini-interactions/gemini-omni-1.2-flash`
  * [Gemini Omni Flash Preview](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code): `gemini-interactions/gemini-omni-flash-preview`
  * [Lyria 3.5](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/lyria-3-5/code): `gemini-interactions/lyria-3.5`
  * [Gemini 2.5 Flash Image](https://docs.comfy.org/development/comfy-router/models/google/gemini-2-5-flash-image/code): `vertexai/gemini-2.5-flash-image`
  * [Gemini 3.1 Flash Lite](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-1-flash-lite/code): `vertexai/gemini-3.1-flash-lite`
  * [Gemini 3.7 Flash](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-7-flash/code): `vertexai/gemini-3.7-flash`
  * [Gemini 3.8 Flash](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-8-flash/code): `vertexai/gemini-3.8-flash`
  * [Gemini 4 Argon](https://docs.comfy.org/development/comfy-router/models/google/gemini-4-argon/code): `vertexai/gemini-4-argon`
  * [Gemini 4 Carbon](https://docs.comfy.org/development/comfy-router/models/google/gemini-4-carbon/code): `vertexai/gemini-4-carbon`
  * [Gemini 4 Hydrogen](https://docs.comfy.org/development/comfy-router/models/google/gemini-4-hydrogen/code): `vertexai/gemini-4-hydrogen`
  * [Gemini 4 Neon](https://docs.comfy.org/development/comfy-router/models/google/gemini-4-neon/code): `vertexai/gemini-4-neon`
  * [Gemini Helium](https://docs.comfy.org/development/comfy-router/models/google/gemini-helium/code): `vertexai/gemini-helium`
  * [Gemini Nano Banana 2.1](https://docs.comfy.org/development/comfy-router/models/google/gemini-nano-banana-2-1/code): `vertexai/gemini-nano-banana-2.1`
  * [Gemini Nano Banana Pro 3](https://docs.comfy.org/development/comfy-router/models/google/gemini-nano-banana-pro-3/code): `vertexai/gemini-nano-banana-pro-3`
  * [Google Gemini](https://docs.comfy.org/development/comfy-router/models/google/gemini/code): `vertexai/gemini-3.1-pro-preview`
  * [Nano Banana 2 Lite](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-2-lite/code): `vertexai/gemini-3.1-flash-lite-image`
  * [Nano Banana 2](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-2/code): `vertexai/gemini-3.1-flash-image`
  * [Nano Banana Pro](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-pro/code): `vertexai/gemini-3-pro-image`
  * [Rigging Check](https://docs.comfy.org/development/comfy-router/models/meshy/rigging-check/code): `meshy/rigging-check`
  * [GPT 4.1 Mini](https://docs.comfy.org/development/comfy-router/models/openai/gpt-4-1-mini/code): `openai/gpt-4.1-mini`
  * [GPT 4.1](https://docs.comfy.org/development/comfy-router/models/openai/gpt-4-1/code): `openai/gpt-4.1`
  * [GPT 4o](https://docs.comfy.org/development/comfy-router/models/openai/gpt-4o/code): `openai/gpt-4o`
  * [GPT 5.5 Pro](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-5-pro/code): `openai/gpt-5.5-pro`
  * [GPT 5.5](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-5/code): `openai/gpt-5.5`
  * [GPT 5.6 Luna](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-6-luna/code): `openai/gpt-5.6-luna`
  * [GPT 5.6 Sol](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-6-sol/code): `openai/gpt-5.6-sol`
  * [GPT 5.6 Terra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-6-terra/code): `openai/gpt-5.6-terra`
  * [GPT 6.1 Sol](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-1-sol/code): `openai/gpt-6.1-sol`
  * [GPT 6.1 Terra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-1-terra/code): `openai/gpt-6.1-terra`
  * [GPT 6.2 Astra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-2-astra/code): `openai/gpt-6.2-astra`
  * [GPT 6.2 Sol](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-2-sol/code): `openai/gpt-6.2-sol`
  * [GPT 6.3 Astra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-3-astra/code): `openai/gpt-6.3-astra`
  * [GPT 6 Astra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-astra/code): `openai/gpt-6-astra`
  * [GPT 6 Luna](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-luna/code): `openai/gpt-6-luna`
  * [GPT 6 Sol](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-sol/code): `openai/gpt-6-sol`
  * [Chat Completions](https://docs.comfy.org/development/comfy-router/models/openrouter/chat-completions/code): `openrouter/chat-completions`
  * [Jev 1.13.0](https://docs.comfy.org/development/comfy-router/models/typesafe/jev-1-13-0/code): `typesafe/jev-1.13.0`
  * [Jev 1.14.0](https://docs.comfy.org/development/comfy-router/models/typesafe/jev-1-14-0/code): `typesafe/jev-1.14.0`



## Anthropic

Model| ID| Input| Output  
---|---|---|---  
[Claude Fable 5.1](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-fable-5-1/code)| `anthropic/claude-fable-5-1`| Text, Image| Text  
[Claude Fable 5.2](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-fable-5-2/code)| `anthropic/claude-fable-5-2`| Text, Image| Text  
[Claude Fable 5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-fable-5/code)| `anthropic/claude-fable-5`| Text, Image| Text  
[Claude Haiku 4.5 20251001](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code)| `anthropic/claude-haiku-4-5-20251001`| Text, Image| Text  
[Claude Opus 4.6](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-4-6/code)| `anthropic/claude-opus-4-6`| Text, Image| Text  
[Claude Opus 4.7](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-4-7/code)| `anthropic/claude-opus-4-7`| Text, Image| Text  
[Claude Opus 4.8](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-4-8/code)| `anthropic/claude-opus-4-8`| Text, Image| Text  
[Claude Opus 5.5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-5-5/code)| `anthropic/claude-opus-5-5`| Text, Image| Text  
[Claude Opus 5.6](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-5-6/code)| `anthropic/claude-opus-5-6`| Text, Image| Text  
[Claude Opus 5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-opus-5/code)| `anthropic/claude-opus-5`| Text, Image| Text  
[Claude Sonnet 4.6](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-sonnet-4-6/code)| `anthropic/claude-sonnet-4-6`| Text, Image| Text  
[Claude Sonnet 5.5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-sonnet-5-5/code)| `anthropic/claude-sonnet-5-5`| Text, Image| Text  
[Claude Sonnet 5.6](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-sonnet-5-6/code)| `anthropic/claude-sonnet-5-6`| Text, Image| Text  
[Claude Sonnet 5](https://docs.comfy.org/development/comfy-router/models/anthropic/claude-sonnet-5/code)| `anthropic/claude-sonnet-5`| Text, Image| Text  
  
## Beeble

Model| ID| Input| Output  
---|---|---|---  
[SwitchX](https://docs.comfy.org/development/comfy-router/models/beeble/switchx/code)| `beeble/switchx`| Image, Video, Text| Image + Video  
  
## Black Forest Labs

Model| ID| Input| Output  
---|---|---|---  
[Erase V1](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/erase-v1/code)| `bfl/erase-v1`| Image| Image  
[Flux 1.1 Pro Ultra Image](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code)| `bfl/flux-pro-1.1-ultra`| Text, Image| Image  
[FLUX.1 Kontext](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-1-kontext/code)| `bfl/flux-kontext-pro`| Image, Text| Image  
[FLUX 2 Max](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-2-max/code)| `bfl/flux-2-max`| Text, Image| Image  
[FLUX 2 Pro](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-2-pro/code)| `bfl/flux-2-pro`| Text, Image| Image  
[FLUX 3.1 Image](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-1-image/code)| `bfl/flux-3.1-image`| Text, Image| Image  
[FLUX 3.1 Video](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-1-video/code)| `bfl/flux-3.1-video`| Text, Image, Video, Audio| Video + Audio  
[FLUX 3 Image](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-image/code)| `bfl/flux-3-image`| Text, Image| Image  
[FLUX 3 Video](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-video/code)| `bfl/flux-3-video`| Text, Image| Video + Audio  
[FLUX Pro 1.0 Expand](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-pro-1-0-expand/code)| `bfl/flux-pro-1.0-expand`| Image, Text| Image  
[FLUX Pro 1.0 Fill](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-pro-1-0-fill/code)| `bfl/flux-pro-1.0-fill`| Image, Text| Image  
[FLUX Video Upscale](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-video-upscale/code)| `bfl/video-upscale-v1`| Video| Video  
[Video Edit V1](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/video-edit-v1/code)| `bfl/video-edit-v1`| Video, Text| Video  
[Video Upscale V2](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/video-upscale-v2/code)| `bfl/video-upscale-v2`| Video| Video  
[VTO V1](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/vto-v1/code)| `bfl/vto-v1`| Image| Image  
  
## Bria

Model| ID| Input| Output  
---|---|---|---  
[Fibo](https://docs.comfy.org/development/comfy-router/models/bria/fibo/code)| `bria/fibo`| Image, Text| Image  
[Image Edit Add Object By Text](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-add-object-by-text/code)| `bria/image-edit-add-object-by-text`| Image, Text| Image  
[Image Edit Erase By Text](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-erase-by-text/code)| `bria/image-edit-erase-by-text`| Image, Text| Image  
[Image Edit Erase Foreground](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-erase-foreground/code)| `bria/image-edit-erase-foreground`| Image| Image  
[Image Edit Erase](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-erase/code)| `bria/image-edit-erase`| Image| Image  
[Image Edit Expand](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-expand/code)| `bria/image-edit-expand`| Image, Text| Image  
[Image Edit Gen Fill](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-gen-fill/code)| `bria/image-edit-gen-fill`| Image, Text| Image  
[Image Edit Increase Resolution](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-increase-resolution/code)| `bria/image-edit-increase-resolution`| Image| Image  
[Image Edit Product Holding](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-product-holding/code)| `bria/image-edit-product-holding`| Image, Text| Image  
[Image Edit Product Virtual Tryon](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-product-virtual-tryon/code)| `bria/image-edit-product-virtual-tryon`| Image, Text| Image  
[Image Edit Relight](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-relight/code)| `bria/image-edit-relight`| Image, Text| Image  
[Image Edit Remove Background Guided](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-remove-background-guided/code)| `bria/image-edit-remove-background-guided`| Image, Text| Image  
[Image Edit Remove Background](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-remove-background/code)| `bria/image-edit-remove-background`| Image| Image  
[Image Edit Replace Background](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-replace-background/code)| `bria/image-edit-replace-background`| Image, Text| Image  
[Image Edit Replace Object By Text](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-replace-object-by-text/code)| `bria/image-edit-replace-object-by-text`| Image, Text| Image  
[Image Edit Reseason](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-reseason/code)| `bria/image-edit-reseason`| Image, Text| Image  
[Image Edit Restore](https://docs.comfy.org/development/comfy-router/models/bria/image-edit-restore/code)| `bria/image-edit-restore`| Image| Image  
[Image Upscale Exact](https://docs.comfy.org/development/comfy-router/models/bria/image-upscale-exact/code)| `bria/image-upscale-exact`| Image| Image  
[Image](https://docs.comfy.org/development/comfy-router/models/bria/image/code)| `bria/image`| Text, Image| Image  
[Video Edit Erase](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-erase/code)| `bria/video-edit-erase`| Video| Video  
[Video Edit Green Screen](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-green-screen/code)| `bria/video-edit-green-screen`| Video| Video  
[Video Edit Remove Background](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-remove-background/code)| `bria/video-edit-remove-background`| Video| Video  
[Video Edit Replace Background](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-replace-background/code)| `bria/video-edit-replace-background`| Video, Text| Video  
  
## BytePlus

Model| ID| Input| Output  
---|---|---|---  
[Dola Seed TTS 3.0](https://docs.comfy.org/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code)| `byteplus/dola-seed-tts-3.0`| Text| Audio  
[Dreamina Seedance 2.0 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)| `byteplus/dreamina-seedance-2-0-260128`| Text, Image, Video, Audio| Video + Audio  
[Dreamina Seedance 2.0 Fast 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-fast-260128/code)| `byteplus/dreamina-seedance-2-0-fast-260128`| Text, Image, Video, Audio| Video + Audio  
[Dreamina Seedance 2.0 Mini](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-mini/code)| `byteplus/dreamina-seedance-2-0-mini`| Text, Image, Video, Audio| Video + Audio  
[Dreamina Seedance 2.5 260628](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code)| `byteplus/dreamina-seedance-2-5-260628`| Text, Image, Video, Audio| Video + Audio  
[Dreamina Seedance 2.5 Flash 261115](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-5-flash-261115/code)| `byteplus/dreamina-seedance-2-5-flash-261115`| Text, Image, Video, Audio| Video + Audio  
[Dreamina Seedance 2.6 261215](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-6-261215/code)| `byteplus/dreamina-seedance-2-6-261215`| Text, Image, Video, Audio| Video + Audio  
[Dreamina Seedance 2.6 Flash 261215](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-6-flash-261215/code)| `byteplus/dreamina-seedance-2-6-flash-261215`| Text, Image, Video, Audio| Video + Audio  
[Seed 2.0 Lite 260228](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-2-0-lite-260228/code)| `byteplus/seed-2-0-lite-260228`| Text, Image| Text  
[Seed 2.0 Mini 260215](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code)| `byteplus/seed-2-0-mini-260215`| Text, Image| Text  
[Seed 2.0 Pro 260328](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-2-0-pro-260328/code)| `byteplus/seed-2-0-pro-260328`| Text, Image| Text  
[Seed Audio 1.0 Multilingual](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-audio-1-0-multilingual/code)| `byteplus/seed-audio-1.0-multilingual`| Text| Audio  
[Seed Audio 1.0](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-audio-1-0/code)| `byteplus/seed-audio-1.0`| Text| Audio  
[Seed Audio 1.5 261128](https://docs.comfy.org/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code)| `byteplus/seed-audio-1-5-261128`| Text, Image, Audio, Video| Audio + Video  
[Seed 3D 3.0](https://docs.comfy.org/development/comfy-router/models/byteplus/seed3d-3-0/code)| `byteplus/seed3d-3.0`| Image| 3D  
[Seedance 1.0 Pro 250528](https://docs.comfy.org/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code)| `byteplus/seedance-1-0-pro-250528`| Text, Image| Video  
[Seedance 1.0 Pro Fast 251015](https://docs.comfy.org/development/comfy-router/models/byteplus/seedance-1-0-pro-fast-251015/code)| `byteplus/seedance-1-0-pro-fast-251015`| Text, Image| Video  
[Seedream 4.0 250828](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-4-0-250828/code)| `byteplus/seedream-4-0-250828`| Text, Image| Image  
[Seedream 4.5 251128](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-4-5-251128/code)| `byteplus/seedream-4-5-251128`| Text, Image| Image  
[Seedream 5.0 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-0-260128/code)| `byteplus/seedream-5-0-260128`| Text, Image| Image  
[Seedream 5.0 Flash 260915](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-0-flash-260915/code)| `byteplus/seedream-5-0-flash-260915`| Text, Image| Image  
[Seedream 5.0 Pro 260628](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-0-pro-260628/code)| `byteplus/seedream-5-0-pro-260628`| Text, Image| Image  
[Seedream 5.5 261028](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-5-261028/code)| `byteplus/seedream-5-5-261028`| Text, Image| Image  
[Waffle Cone 3D](https://docs.comfy.org/development/comfy-router/models/byteplus/waffle-cone-3d/code)| `byteplus/waffle-cone-3d`| Image| 3D  
  
## Byteplusomnihuman

Model| ID| Input| Output  
---|---|---|---  
[Omnihuman 2.0](https://docs.comfy.org/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)| `byteplusomnihuman/omnihuman-2.0`| Image, Audio, Text| Video + Audio  
  
## Cartwheel

Model| ID| Input| Output  
---|---|---|---  
[Swing Choreo](https://docs.comfy.org/development/comfy-router/models/cartwheel/swing-choreo/code)| `cartwheel/swing-choreo`| Text| 3D  
[Swing Sketch](https://docs.comfy.org/development/comfy-router/models/cartwheel/swing-sketch/code)| `cartwheel/swing-sketch`| Text| 3D  
  
## Comfy Cloud

Model| ID| Input| Output  
---|---|---|---  
[Comfy Tatami Image To Material](https://docs.comfy.org/development/comfy-router/models/comfy-cloud/comfy-tatami-image-to-material/code)| `comfy-cloud/comfy-tatami-image-to-material`| Image| Image  
[Comfy Tatami Text To Material](https://docs.comfy.org/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code)| `comfy-cloud/comfy-tatami-text-to-material`| Text| Image  
  
## Elevenlabs

Model| ID| Input| Output  
---|---|---|---  
[Eleven Multilingual V2](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code)| `elevenlabs/eleven_multilingual_v2`| Text| Audio  
[Eleven Sfx V2](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code)| `elevenlabs/eleven_sfx_v2`| Text| Audio  
[Eleven Sfx V3](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code)| `elevenlabs/eleven_sfx_v3`| Text| Audio  
[Eleven V3](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-v3/code)| `elevenlabs/eleven_v3`| Text| Audio  
[Eleven V4 Turbo](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code)| `elevenlabs/eleven_v4_turbo`| Text| Audio  
[Eleven V4](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-v4/code)| `elevenlabs/eleven_v4`| Text| Audio  
  
## fal

Model| ID| Input| Output  
---|---|---|---  
[Crystal Upscaler](https://docs.comfy.org/development/comfy-router/models/fal/crystal-upscaler/code)| `fal/crystal-upscaler`| Image| Image  
[Crystal Video Upscaler](https://docs.comfy.org/development/comfy-router/models/fal/crystal-video-upscaler/code)| `fal/crystal-video-upscaler`| Video| Video  
[FLUX 3 Max I2V](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max-i2v/code)| `fal/flux-3-max-i2v`| Image, Text| Video + Audio  
[FLUX 3 Max Keyframes](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max-keyframes/code)| `fal/flux-3-max-keyframes`| Image, Text| Video + Audio  
[FLUX 3 Max](https://docs.comfy.org/development/comfy-router/models/fal/flux-3-max/code)| `fal/flux-3-max`| Text| Video + Audio  
[H3 Max Turbo](https://docs.comfy.org/development/comfy-router/models/fal/h3-max-turbo/code)| `fal/h3-max-turbo`| Text, Image, Video, Audio| Video + Audio  
[H3 Max](https://docs.comfy.org/development/comfy-router/models/fal/h3-max/code)| `fal/h3-max`| Text, Image, Video, Audio| Video + Audio  
[Patina](https://docs.comfy.org/development/comfy-router/models/fal/patina/code)| `fal/patina`| Image| Image  
[Recast Pro](https://docs.comfy.org/development/comfy-router/models/fal/recast-pro/code)| `fal/recast-pro`| Video, Image, Text| Video + Audio  
  
## Fishaudio

Model| ID| Input| Output  
---|---|---|---  
[S2.1 Pro](https://docs.comfy.org/development/comfy-router/models/fishaudio/s2-1-pro/code)| `fishaudio/s2.1-pro`| Text| Audio  
[S3 Pro](https://docs.comfy.org/development/comfy-router/models/fishaudio/s3-pro/code)| `fishaudio/s3-pro`| Text| Audio  
  
## Freepik

Model| ID| Input| Output  
---|---|---|---  
[AI Image Relight](https://docs.comfy.org/development/comfy-router/models/freepik/ai-image-relight/code)| `freepik/ai-image-relight`| Text, Image| Image  
[AI Image Style Transfer](https://docs.comfy.org/development/comfy-router/models/freepik/ai-image-style-transfer/code)| `freepik/ai-image-style-transfer`| Text, Image| Image  
[AI Image Upscaler Precision V2](https://docs.comfy.org/development/comfy-router/models/freepik/ai-image-upscaler-precision-v2/code)| `freepik/ai-image-upscaler-precision-v2`| Image| Image  
[AI Skin Enhancer Creative](https://docs.comfy.org/development/comfy-router/models/freepik/ai-skin-enhancer-creative/code)| `freepik/ai-skin-enhancer-creative`| Image| Image  
[AI Skin Enhancer Faithful](https://docs.comfy.org/development/comfy-router/models/freepik/ai-skin-enhancer-faithful/code)| `freepik/ai-skin-enhancer-faithful`| Image| Image  
[AI Skin Enhancer Flexible](https://docs.comfy.org/development/comfy-router/models/freepik/ai-skin-enhancer-flexible/code)| `freepik/ai-skin-enhancer-flexible`| Image| Image  
  
## Gemini Decisions

Model| ID| Input| Output  
---|---|---|---  
[Gemini Decision 1](https://docs.comfy.org/development/comfy-router/models/gemini-decisions/gemini-decision-1/code)| `gemini-decisions/gemini-decision-1`| Text, Image, Audio, Video| Text  
[Gemini Decision 2](https://docs.comfy.org/development/comfy-router/models/gemini-decisions/gemini-decision-2/code)| `gemini-decisions/gemini-decision-2`| Text, Image, Audio, Video| Text  
  
## Gemini Interactions

Model| ID| Input| Output  
---|---|---|---  
[Gemini Omni 1.1 Flash](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-1-1-flash/code)| `gemini-interactions/gemini-omni-1.1-flash`| Text, Image, Audio, Video| Text + Video  
[Gemini Omni 1.2 Flash](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code)| `gemini-interactions/gemini-omni-1.2-flash`| Text, Image, Audio, Video| Text + Video  
[Gemini Omni Flash Preview](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code)| `gemini-interactions/gemini-omni-flash-preview`| Text, Image, Audio, Video| Text + Video  
[Lyria 3.5](https://docs.comfy.org/development/comfy-router/models/gemini-interactions/lyria-3-5/code)| `gemini-interactions/lyria-3.5`| Text, Image| Audio + Text  
  
## Google

Model| ID| Input| Output  
---|---|---|---  
[Gemini 2.5 Flash Image](https://docs.comfy.org/development/comfy-router/models/google/gemini-2-5-flash-image/code)| `vertexai/gemini-2.5-flash-image`| Text, Image| Image + Text  
[Gemini 3.1 Flash Lite](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-1-flash-lite/code)| `vertexai/gemini-3.1-flash-lite`| Text, Image, Audio, Video| Text  
[Gemini 3.7 Flash](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-7-flash/code)| `vertexai/gemini-3.7-flash`| Text, Image, Audio, Video| Text  
[Gemini 3.8 Flash Lite TTS](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-8-flash-lite-tts/code)| `vertexai/gemini-3.8-flash-lite-tts`| Text| Audio  
[Gemini 3.8 Flash TTS](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-8-flash-tts/code)| `vertexai/gemini-3.8-flash-tts`| Text| Audio  
[Gemini 3.8 Flash](https://docs.comfy.org/development/comfy-router/models/google/gemini-3-8-flash/code)| `vertexai/gemini-3.8-flash`| Text, Image, Audio, Video| Text  
[Gemini 4 Argon](https://docs.comfy.org/development/comfy-router/models/google/gemini-4-argon/code)| `vertexai/gemini-4-argon`| Text, Image, Audio, Video| Text  
[Gemini 4 Carbon](https://docs.comfy.org/development/comfy-router/models/google/gemini-4-carbon/code)| `vertexai/gemini-4-carbon`| Text, Image, Audio, Video| Text  
[Gemini 4 Hydrogen](https://docs.comfy.org/development/comfy-router/models/google/gemini-4-hydrogen/code)| `vertexai/gemini-4-hydrogen`| Text, Image, Audio, Video| Text  
[Gemini 4 Neon](https://docs.comfy.org/development/comfy-router/models/google/gemini-4-neon/code)| `vertexai/gemini-4-neon`| Text, Image, Audio, Video| Text  
[Gemini Helium](https://docs.comfy.org/development/comfy-router/models/google/gemini-helium/code)| `vertexai/gemini-helium`| Text, Image, Audio, Video| Text  
[Gemini Nano Banana 2.1](https://docs.comfy.org/development/comfy-router/models/google/gemini-nano-banana-2-1/code)| `vertexai/gemini-nano-banana-2.1`| Text, Image, Video| Image + Text  
[Gemini Nano Banana Pro 3](https://docs.comfy.org/development/comfy-router/models/google/gemini-nano-banana-pro-3/code)| `vertexai/gemini-nano-banana-pro-3`| Text, Image| Image + Text  
[Google Gemini](https://docs.comfy.org/development/comfy-router/models/google/gemini/code)| `vertexai/gemini-3.1-pro-preview`| Text, Image, Audio, Video| Text  
[Nano Banana 2 Lite](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-2-lite/code)| `vertexai/gemini-3.1-flash-lite-image`| Text, Image, Video| Image + Text  
[Nano Banana 2](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-2/code)| `vertexai/gemini-3.1-flash-image`| Text, Image, Video| Image + Text  
[Nano Banana Pro](https://docs.comfy.org/development/comfy-router/models/google/nano-banana-pro/code)| `vertexai/gemini-3-pro-image`| Text, Image| Image + Text  
  
## HeyGen

Model| ID| Input| Output  
---|---|---|---  
[Starfish](https://docs.comfy.org/development/comfy-router/models/heygen/starfish/code)| `heygen/starfish`| Text| Audio  
  
## Hi3d

Model| ID| Input| Output  
---|---|---|---  
[Embroidery](https://docs.comfy.org/development/comfy-router/models/hi3d/embroidery/code)| `hi3d/embroidery`| Image| Image  
[Hi3dv3.0](https://docs.comfy.org/development/comfy-router/models/hi3d/hi3dv3-0/code)| `hi3d/hi3dv3.0`| Image, 3D| 3D  
[Multicolor](https://docs.comfy.org/development/comfy-router/models/hi3d/multicolor/code)| `hi3d/multicolor`| 3D| 3D  
[Relief](https://docs.comfy.org/development/comfy-router/models/hi3d/relief/code)| `hi3d/relief`| Image| Image + 3D  
[Split](https://docs.comfy.org/development/comfy-router/models/hi3d/split/code)| `hi3d/split`| 3D| 3D  
  
## Higgsfield

Model| ID| Input| Output  
---|---|---|---  
[Higgsfield Genjutsu Motion Transfer V1.0](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)| `higgsfield/higgsfield-genjutsu-motion-transfer-v1.0`| Video, Image, Text| Video  
[Higgsfield Kling 3.4k](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code)| `higgsfield/higgsfield-kling-3-4k`| Text| Video + Audio  
[Higgsfield Kling 3 Pro](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code)| `higgsfield/higgsfield-kling-3-pro`| Text| Video + Audio  
  
## Ideogram

Model| ID| Input| Output  
---|---|---|---  
[Ideogram 4.5](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-4-5/code)| `ideogram/ideogram-4-5`| Text, Image| Image  
[Ideogram 4.6 Layerize](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-4-6-layerize/code)| `ideogram/ideogram-4-6-layerize`| Text, Image| Image  
[Ideogram 4.6](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-4-6/code)| `ideogram/ideogram-4-6`| Text, Image| Image  
[Ideogram V3](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-v3/code)| `ideogram/ideogram-v3`| Text| Image  
[Ideogram 4.0](https://docs.comfy.org/development/comfy-router/models/ideogram/ideogram-v4/code)| `ideogram/ideogram-v4`| Text| Image  
[P Image Ideogram](https://docs.comfy.org/development/comfy-router/models/ideogram/p-image-ideogram/code)| `ideogram/p-image-ideogram`| Text| Image  
  
## Kling

Model| ID| Input| Output  
---|---|---|---  
[Kling 3.0 Turbo](https://docs.comfy.org/development/comfy-router/models/kling/kling-3-0-turbo/code)| `kling/kling-3.0-turbo`| Text| Video  
[Kling 4.0 Flash](https://docs.comfy.org/development/comfy-router/models/kling/kling-4-0-flash/code)| `kling/kling-4.0-flash`| Text, Image, Video| Video  
[Kling 4.0](https://docs.comfy.org/development/comfy-router/models/kling/kling-4-0/code)| `kling/kling-4.0`| Text, Image, Video| Video  
[Kling 4.5 Preview](https://docs.comfy.org/development/comfy-router/models/kling/kling-4-5-preview/code)| `kling/kling-4.5-preview`| Text, Image| Video  
[Kling Image 4.0](https://docs.comfy.org/development/comfy-router/models/kling/kling-image-4-0/code)| `kling/kling-image-4.0`| Text, Image| Image  
[Kling Image O1](https://docs.comfy.org/development/comfy-router/models/kling/kling-image-o1/code)| `kling/kling-image-o1`| Text, Image| Image  
[Kling Long Image 4.0](https://docs.comfy.org/development/comfy-router/models/kling/kling-long-image-4-0/code)| `kling/kling-long-image-4.0`| Text, Image| Image  
[Kling V2.5 Turbo](https://docs.comfy.org/development/comfy-router/models/kling/kling-v2-5-turbo/code)| `kling/kling-v2-5-turbo`| Image, Text| Video  
[Kling V2.6](https://docs.comfy.org/development/comfy-router/models/kling/kling-v2-6/code)| `kling/kling-v2-6`| Image, Text| Video  
[Kling V3 Omni](https://docs.comfy.org/development/comfy-router/models/kling/kling-v3-omni/code)| `kling/kling-v3-omni`| Text, Image, Video| Video  
[Kling V3](https://docs.comfy.org/development/comfy-router/models/kling/kling-v3/code)| `kling/kling-v3`| Image, Text| Video  
[Kling Video O1](https://docs.comfy.org/development/comfy-router/models/kling/kling-video-o1/code)| `kling/kling-video-o1`| Text, Image, Video| Video  
[Videos Avatar Image 2video](https://docs.comfy.org/development/comfy-router/models/kling/videos-avatar-image2video/code)| `kling/videos-avatar-image2video`| Image, Audio| Video  
[Videos Lip Sync](https://docs.comfy.org/development/comfy-router/models/kling/videos-lip-sync/code)| `kling/videos-lip-sync`| Video, Audio| Video  
  
## Krea

Model| ID| Input| Output  
---|---|---|---  
[Krea 2 Large](https://docs.comfy.org/development/comfy-router/models/krea/krea-2-large/code)| `krea/krea-2-large`| Text| Image  
[Krea 2 Medium Turbo](https://docs.comfy.org/development/comfy-router/models/krea/krea-2-medium-turbo/code)| `krea/krea-2-medium-turbo`| Text| Image  
[Krea 2 Medium](https://docs.comfy.org/development/comfy-router/models/krea/krea-2-medium/code)| `krea/krea-2-medium`| Text| Image  
[Krea 2](https://docs.comfy.org/development/comfy-router/models/krea/krea-2/code)| `krea/krea-2`| Text| Image  
[Krea 3](https://docs.comfy.org/development/comfy-router/models/krea/krea-3/code)| `krea/krea-3`| Text, Image| Image  
  
## LTX

Model| ID| Input| Output  
---|---|---|---  
[LTX 2.5 Fast](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-2-5-fast/code)| `ltx/ltx-2-5-fast`| Text| Video + Audio  
[LTX 2.5 Pro](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-2-5-pro/code)| `ltx/ltx-2-5-pro`| Text| Video + Audio  
[LTX Video Alpha Gen](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-alpha-gen/code)| `ltx/ltx-video-alpha-gen`| Video| Video  
[LTX Video Compositing](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-compositing/code)| `ltx/ltx-video-compositing`| Video, Text| Video + Audio  
[LTX Video Layout To Render](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-layout-to-render/code)| `ltx/ltx-video-layout-to-render`| Text, Image, Video| Video + Audio  
[LTX Video Shot Edit](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-shot-edit/code)| `ltx/ltx-video-shot-edit`| Text, Image, Video| Video + Audio  
[LTX Video To Video Hdr](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-to-video-hdr/code)| `ltx/ltx-video-to-video-hdr`| Video| Video  
[LTX Video To Video Reframe](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-to-video-reframe/code)| `ltx/ltx-video-to-video-reframe`| Video| Video  
[LTX Video Upscale](https://docs.comfy.org/development/comfy-router/models/ltx/ltx-video-upscale/code)| `ltx/ltx-video-upscale`| Video| Video + Audio  
  
## Luma 2

Model| ID| Input| Output  
---|---|---|---  
[Ray 3.2](https://docs.comfy.org/development/comfy-router/models/luma_2/ray-3-2/code)| `luma_2/ray-3.2`| Text, Image, Video| Video  
[Uni 1 Max](https://docs.comfy.org/development/comfy-router/models/luma_2/uni-1-max/code)| `luma_2/uni-1-max`| Text, Image| Image  
[Uni 1](https://docs.comfy.org/development/comfy-router/models/luma_2/uni-1/code)| `luma_2/uni-1`| Text, Image| Image  
  
## Meshy

Model| ID| Input| Output  
---|---|---|---  
[Animations](https://docs.comfy.org/development/comfy-router/models/meshy/animations/code)| `meshy/animations`| 3D| 3D  
[Meshy 6 Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-6-image-to-3d/code)| `meshy/meshy-6-image-to-3d`| Image| 3D  
[Meshy 6 Multi Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-6-multi-image-to-3d/code)| `meshy/meshy-6-multi-image-to-3d`| Image| 3D  
[Meshy 6](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-6/code)| `meshy/meshy-6`| Text| 3D  
[Meshy 7.1 Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-1-image-to-3d/code)| `meshy/meshy-7.1-image-to-3d`| Image| 3D  
[Meshy 7.1 Multi Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-1-multi-image-to-3d/code)| `meshy/meshy-7.1-multi-image-to-3d`| Image| 3D  
[Meshy 7.1](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-1/code)| `meshy/meshy-7.1`| Text| 3D  
[Meshy 7.5 Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-5-image-to-3d/code)| `meshy/meshy-7.5-image-to-3d`| Image| 3D  
[Meshy 7.5 Multi Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-5-multi-image-to-3d/code)| `meshy/meshy-7.5-multi-image-to-3d`| Image| 3D  
[Meshy 7.5](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-5/code)| `meshy/meshy-7.5`| Text| 3D  
[Meshy 7 Retexture](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7-retexture/code)| `meshy/meshy-7-retexture`| Text, Image, 3D| 3D  
[Meshy 7](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-7/code)| `meshy/meshy-7`| Text| 3D  
[Meshy Latest Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-latest-image-to-3d/code)| `meshy/meshy-latest-image-to-3d`| Image| 3D  
[Meshy Latest Multi Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-latest-multi-image-to-3d/code)| `meshy/meshy-latest-multi-image-to-3d`| Image| 3D  
[Meshy Latest](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-latest/code)| `meshy/meshy-latest`| Text| 3D  
[Meshy N1](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-n1/code)| `meshy/meshy-n1`| Image, 3D| 3D  
[Meshy T2.5 Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t2-5-image-to-3d/code)| `meshy/meshy-t2.5-image-to-3d`| Image| 3D  
[Meshy T2.5](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t2-5/code)| `meshy/meshy-t2.5`| Text| 3D  
[Meshy T3 Preview Image To 3D](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code)| `meshy/meshy-t3-preview-image-to-3d`| Image| 3D  
[Meshy T3 Preview](https://docs.comfy.org/development/comfy-router/models/meshy/meshy-t3-preview/code)| `meshy/meshy-t3-preview`| Text| 3D  
[Model Edit](https://docs.comfy.org/development/comfy-router/models/meshy/model-edit/code)| `meshy/model-edit`| Text, Image, 3D| 3D  
[Relief](https://docs.comfy.org/development/comfy-router/models/meshy/relief/code)| `meshy/relief`| Image| Image + 3D  
[Remesh](https://docs.comfy.org/development/comfy-router/models/meshy/remesh/code)| `meshy/remesh`| 3D| 3D  
[Rigging Check](https://docs.comfy.org/development/comfy-router/models/meshy/rigging-check/code)| `meshy/rigging-check`| 3D| Text  
[Rigging](https://docs.comfy.org/development/comfy-router/models/meshy/rigging/code)| `meshy/rigging`| 3D| 3D  
[Video To Motion](https://docs.comfy.org/development/comfy-router/models/meshy/video-to-motion/code)| `meshy/video-to-motion`| Video| 3D  
  
## Meta

Model| ID| Input| Output  
---|---|---|---  
[Muse Image 1.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-image-1-0/code)| `meta/muse-image-1.0`| Text, Image| Image  
[Muse Image 2.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-image-2-0/code)| `meta/muse-image-2.0`| Text, Image| Image  
[Muse Video 2.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-video-2-0/code)| `meta/muse-video-2.0`| Text, Image, Video, Audio| Video + Audio  
  
## MiniMax

Model| ID| Input| Output  
---|---|---|---  
[MiniMax H3 Image Highspeed](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)| `minimax/minimax-h3-image-highspeed`| Text, Image| Image  
[MiniMax H3 Image](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3-image/code)| `minimax/minimax-h3-image`| Text, Image| Image  
[MiniMax H3](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3/code)| `minimax/minimax-h3`| Text, Image| Video + Audio  
  
## Moss

Model| ID| Input| Output  
---|---|---|---  
[Moss Image Base 1.0](https://docs.comfy.org/development/comfy-router/models/moss/moss-image-base-1-0/code)| `moss/moss-image-base-1.0`| Text| Image  
[Moss Image Sft 1.0](https://docs.comfy.org/development/comfy-router/models/moss/moss-image-sft-1-0/code)| `moss/moss-image-sft-1.0`| Text| Image  
  
## OpenAI

Model| ID| Input| Output  
---|---|---|---  
[GPT 4.1 Mini](https://docs.comfy.org/development/comfy-router/models/openai/gpt-4-1-mini/code)| `openai/gpt-4.1-mini`| Text, Image| Text  
[GPT 4.1](https://docs.comfy.org/development/comfy-router/models/openai/gpt-4-1/code)| `openai/gpt-4.1`| Text, Image| Text  
[GPT 4o](https://docs.comfy.org/development/comfy-router/models/openai/gpt-4o/code)| `openai/gpt-4o`| Text, Image| Text  
[GPT 5.5 Pro](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-5-pro/code)| `openai/gpt-5.5-pro`| Text, Image| Text  
[GPT 5.5](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-5/code)| `openai/gpt-5.5`| Text, Image| Text  
[GPT 5.6 Luna](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-6-luna/code)| `openai/gpt-5.6-luna`| Text, Image| Text  
[GPT 5.6 Sol](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-6-sol/code)| `openai/gpt-5.6-sol`| Text, Image| Text  
[GPT 5.6 Terra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-5-6-terra/code)| `openai/gpt-5.6-terra`| Text, Image| Text  
[GPT 6.1 Sol](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-1-sol/code)| `openai/gpt-6.1-sol`| Text, Image| Text  
[GPT 6.1 Terra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-1-terra/code)| `openai/gpt-6.1-terra`| Text, Image| Text  
[GPT 6.2 Astra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-2-astra/code)| `openai/gpt-6.2-astra`| Text, Image| Text  
[GPT 6.2 Sol](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-2-sol/code)| `openai/gpt-6.2-sol`| Text, Image| Text  
[GPT 6.3 Astra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-3-astra/code)| `openai/gpt-6.3-astra`| Text, Image| Text  
[GPT 6 Astra](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-astra/code)| `openai/gpt-6-astra`| Text, Image| Text  
[GPT 6 Luna](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-luna/code)| `openai/gpt-6-luna`| Text, Image| Text  
[GPT 6 Sol](https://docs.comfy.org/development/comfy-router/models/openai/gpt-6-sol/code)| `openai/gpt-6-sol`| Text, Image| Text  
[GPT Image 2.5 Flare](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2-5-flare/code)| `openai/gpt-image-2.5-flare`| Text, Image| Image  
[GPT Image 2.5 Sunburst](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2-5-sunburst/code)| `openai/gpt-image-2.5-sunburst`| Text, Image| Image  
[GPT Image 2.6 Flare](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2-6-flare/code)| `openai/gpt-image-2.6-flare`| Text, Image| Image  
[GPT Image 2.6 Sunburst](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code)| `openai/gpt-image-2.6-sunburst`| Text, Image| Image  
[GPT Image 2](https://docs.comfy.org/development/comfy-router/models/openai/gpt-image-2/code)| `openai/gpt-image-2`| Text, Image| Image  
  
## Openrouter

Model| ID| Input| Output  
---|---|---|---  
[Chat Completions](https://docs.comfy.org/development/comfy-router/models/openrouter/chat-completions/code)| `openrouter/chat-completions`| Text, Image| Text  
[Images](https://docs.comfy.org/development/comfy-router/models/openrouter/images/code)| `openrouter/images`| Text, Image| Image  
  
## Pika

Model| ID| Input| Output  
---|---|---|---  
[Pika 2.5 Image To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-2-5-image-to-video/code)| `pika/pika-2.5-image-to-video`| Text, Image| Video  
[Pika 2.5 Text To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-2-5-text-to-video/code)| `pika/pika-2.5-text-to-video`| Text| Video  
[Pika H3 Flex Image To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code)| `pika/pika-h3-flex-image-to-video`| Text, Image| Video + Audio  
[Pika H3 Flex Reference To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code)| `pika/pika-h3-flex-reference-to-video`| Text, Image, Video, Audio| Video + Audio  
[Pika H3 Flex Text To Video](https://docs.comfy.org/development/comfy-router/models/pika/pika-h3-flex-text-to-video/code)| `pika/pika-h3-flex-text-to-video`| Text| Video + Audio  
[Pika Music](https://docs.comfy.org/development/comfy-router/models/pika/pika-music/code)| `pika/pika-music`| Text, Audio| Audio  
[Pika Soundtrack](https://docs.comfy.org/development/comfy-router/models/pika/pika-soundtrack/code)| `pika/pika-soundtrack`| Video, Text| Video + Audio  
  
## Pixverse

Model| ID| Input| Output  
---|---|---|---  
[V3.5](https://docs.comfy.org/development/comfy-router/models/pixverse/v3-5/code)| `pixverse/v3.5`| Text| Video  
[V6 Max](https://docs.comfy.org/development/comfy-router/models/pixverse/v6-max/code)| `pixverse/v6-max`| Text| Video  
[V6](https://docs.comfy.org/development/comfy-router/models/pixverse/v6/code)| `pixverse/v6`| Text| Video  
[V7](https://docs.comfy.org/development/comfy-router/models/pixverse/v7/code)| `pixverse/v7`| Text| Video  
  
## Pruna

Model| ID| Input| Output  
---|---|---|---  
[P Video 2 Pro Avatar](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-avatar/code)| `pruna/p-video-2-pro-avatar`| Image, Audio, Text| Video + Audio  
[P Video 2 Pro Lipsync](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-lipsync/code)| `pruna/p-video-2-pro-lipsync`| Video, Audio| Video + Audio  
[P Video 2 Pro Reference](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-reference/code)| `pruna/p-video-2-pro-reference`| Text, Image, Video, Audio| Video + Audio  
[P Video 2 Pro Replace](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2-pro-replace/code)| `pruna/p-video-2-pro-replace`| Video, Image, Text| Video + Audio  
[P Video 2](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-2/code)| `pruna/p-video-2`| Text, Image, Audio| Video + Audio  
[P Video Upscale](https://docs.comfy.org/development/comfy-router/models/pruna/p-video-upscale/code)| `pruna/p-video-upscale`| Video| Video + Audio  
  
## Quiver

Model| ID| Input| Output  
---|---|---|---  
[Arrow 2.5 Edit SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-edit-svg/code)| `quiver/arrow-2.5-edit-svg`| Text, Image| Image  
[Arrow 2.5 Icon Edit](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-icon-edit/code)| `quiver/arrow-2.5-icon-edit`| Text, Image| Image  
[Arrow 2.5 Icon Set](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-icon-set/code)| `quiver/arrow-2.5-icon-set`| Text, Image| Image  
[Arrow 2.5 Image To SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-image-to-svg/code)| `quiver/arrow-2.5-image-to-svg`| Image| Image  
[Arrow 2.5 Telos Edit SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-edit-svg/code)| `quiver/arrow-2.5-telos-edit-svg`| Text, Image| Image  
[Arrow 2.5 Telos Icon Edit](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code)| `quiver/arrow-2.5-telos-icon-edit`| Text, Image| Image  
[Arrow 2.5 Telos Icon Set](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code)| `quiver/arrow-2.5-telos-icon-set`| Text, Image| Image  
[Arrow 2.5 Telos Image To SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code)| `quiver/arrow-2.5-telos-image-to-svg`| Image| Image  
[Arrow 2.5 Telos](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos/code)| `quiver/arrow-2.5-telos`| Text, Image| Image  
[Arrow 2.5](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5/code)| `quiver/arrow-2.5`| Text, Image| Image  
[Arrow 2 Telos](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-telos/code)| `quiver/arrow-2-telos`| Text, Image| Image  
[Arrow 2](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2/code)| `quiver/arrow-2`| Text, Image| Image  
  
## Qwen

Model| ID| Input| Output  
---|---|---|---  
[Qwen Image 3.0 Pro](https://docs.comfy.org/development/comfy-router/models/qwen/qwen-image-3-0-pro/code)| `qwen/qwen-image-3.0-pro`| Text, Image| Image  
[Qwen Image 3.0](https://docs.comfy.org/development/comfy-router/models/qwen/qwen-image-3-0/code)| `qwen/qwen-image-3.0`| Text, Image| Image  
  
## Recraft

Model| ID| Input| Output  
---|---|---|---  
[Images Vectorize](https://docs.comfy.org/development/comfy-router/models/recraft/images-vectorize/code)| `recraft/images-vectorize`| Image| Image  
[Recraft V2](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv2/code)| `recraft/recraftv2`| Text| Image  
[Recraft V3](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv3/code)| `recraft/recraftv3`| Text| Image  
[Recraft V4.1 Flash V2](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-flash-v2/code)| `recraft/recraftv4_1_flash_v2`| Text| Image  
[Recraft V4.1 Pro Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-pro-vector/code)| `recraft/recraftv4_1_pro_vector`| Text| Image  
[Recraft V4.1 Pro](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-pro/code)| `recraft/recraftv4_1_pro`| Text| Image  
[Recraft V4.1 Utility Pro Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-utility-pro-vector/code)| `recraft/recraftv4_1_utility_pro_vector`| Text| Image  
[Recraft V4.1 Utility Pro](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-utility-pro/code)| `recraft/recraftv4_1_utility_pro`| Text| Image  
[Recraft V4.1 Utility Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-utility-vector/code)| `recraft/recraftv4_1_utility_vector`| Text| Image  
[Recraft V4.1 Utility](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-utility/code)| `recraft/recraftv4_1_utility`| Text| Image  
[Recraft V4.1 Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1-vector/code)| `recraft/recraftv4_1_vector`| Text| Image  
[Recraft V4.1](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-1/code)| `recraft/recraftv4_1`| Text| Image  
[Recraft V4 Pro](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-pro/code)| `recraft/recraftv4_pro`| Text| Image  
[Recraft V4 Styles Pro Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-styles-pro-vector/code)| `recraft/recraftv4_styles_pro_vector`| Text| Image  
[Recraft V4 Styles Pro](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-styles-pro/code)| `recraft/recraftv4_styles_pro`| Text| Image  
[Recraft V4 Styles Vector](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-styles-vector/code)| `recraft/recraftv4_styles_vector`| Text| Image  
[Recraft V4 Styles](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4-styles/code)| `recraft/recraftv4_styles`| Text| Image  
[Recraft V4](https://docs.comfy.org/development/comfy-router/models/recraft/recraftv4/code)| `recraft/recraftv4`| Text| Image  
  
## Runway

Model| ID| Input| Output  
---|---|---|---  
[Aleph 2](https://docs.comfy.org/development/comfy-router/models/runway/aleph2/code)| `runway/aleph2`| Video, Text, Image| Video  
[Gen 4 Image](https://docs.comfy.org/development/comfy-router/models/runway/gen4-image/code)| `runway/gen4_image`| Text, Image| Image  
[Gen 4 Turbo](https://docs.comfy.org/development/comfy-router/models/runway/gen4-turbo/code)| `runway/gen4_turbo`| Image, Text| Video  
  
## Sandbase

Model| ID| Input| Output  
---|---|---|---  
[Magi 2 Image To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-image-to-video/code)| `sandbase/magi-2-image-to-video`| Image, Text| Video + Audio  
[Magi 2 Reference To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-reference-to-video/code)| `sandbase/magi-2-reference-to-video`| Image, Video, Audio, Text| Video + Audio  
[Magi 2 Text To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-text-to-video/code)| `sandbase/magi-2-text-to-video`| Text| Video + Audio  
  
## Stability

Model| ID| Input| Output  
---|---|---|---  
[Control Sketch](https://docs.comfy.org/development/comfy-router/models/stability/control-sketch/code)| `stability/control-sketch`| Text, Image| Image  
[Control Structure](https://docs.comfy.org/development/comfy-router/models/stability/control-structure/code)| `stability/control-structure`| Text, Image| Image  
[Control Style Transfer](https://docs.comfy.org/development/comfy-router/models/stability/control-style-transfer/code)| `stability/control-style-transfer`| Text, Image| Image  
[Control Style](https://docs.comfy.org/development/comfy-router/models/stability/control-style/code)| `stability/control-style`| Text, Image| Image  
[Edit Erase](https://docs.comfy.org/development/comfy-router/models/stability/edit-erase/code)| `stability/edit-erase`| Image| Image  
[Edit Inpaint](https://docs.comfy.org/development/comfy-router/models/stability/edit-inpaint/code)| `stability/edit-inpaint`| Text, Image| Image  
[Edit Outpaint](https://docs.comfy.org/development/comfy-router/models/stability/edit-outpaint/code)| `stability/edit-outpaint`| Text, Image| Image  
[Edit Remove Background](https://docs.comfy.org/development/comfy-router/models/stability/edit-remove-background/code)| `stability/edit-remove-background`| Image| Image  
[Edit Replace Background And Relight](https://docs.comfy.org/development/comfy-router/models/stability/edit-replace-background-and-relight/code)| `stability/edit-replace-background-and-relight`| Text, Image| Image  
[Edit Search And Recolor](https://docs.comfy.org/development/comfy-router/models/stability/edit-search-and-recolor/code)| `stability/edit-search-and-recolor`| Text, Image| Image  
[Edit Search And Replace](https://docs.comfy.org/development/comfy-router/models/stability/edit-search-and-replace/code)| `stability/edit-search-and-replace`| Text, Image| Image  
[Generate Core](https://docs.comfy.org/development/comfy-router/models/stability/generate-core/code)| `stability/generate-core`| Text| Image  
[Generate Ultra](https://docs.comfy.org/development/comfy-router/models/stability/generate-ultra/code)| `stability/generate-ultra`| Text, Image| Image  
[Sd3.5 Flash](https://docs.comfy.org/development/comfy-router/models/stability/sd3-5-flash/code)| `stability/sd3.5-flash`| Text, Image| Image  
[Sd3.5 Large Turbo](https://docs.comfy.org/development/comfy-router/models/stability/sd3-5-large-turbo/code)| `stability/sd3.5-large-turbo`| Text, Image| Image  
[Sd3.5 Large](https://docs.comfy.org/development/comfy-router/models/stability/sd3-5-large/code)| `stability/sd3.5-large`| Text, Image| Image  
[Sd3.5 Medium](https://docs.comfy.org/development/comfy-router/models/stability/sd3-5-medium/code)| `stability/sd3.5-medium`| Text, Image| Image  
[Sdxl 1.0 Image To Image](https://docs.comfy.org/development/comfy-router/models/stability/sdxl-1-0-image-to-image/code)| `stability/sdxl-1.0-image-to-image`| Text, Image| Image  
[Sdxl 1.0 Masking](https://docs.comfy.org/development/comfy-router/models/stability/sdxl-1-0-masking/code)| `stability/sdxl-1.0-masking`| Text, Image| Image  
[Sdxl 1.0 Text To Image](https://docs.comfy.org/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code)| `stability/sdxl-1.0-text-to-image`| Text| Image  
[Stable Fast 3D](https://docs.comfy.org/development/comfy-router/models/stability/stable-fast-3d/code)| `stability/stable-fast-3d`| Image| 3D  
[Stable Point Aware 3D](https://docs.comfy.org/development/comfy-router/models/stability/stable-point-aware-3d/code)| `stability/stable-point-aware-3d`| Image| 3D  
[Upscale Conservative](https://docs.comfy.org/development/comfy-router/models/stability/upscale-conservative/code)| `stability/upscale-conservative`| Text, Image| Image  
[Upscale Creative](https://docs.comfy.org/development/comfy-router/models/stability/upscale-creative/code)| `stability/upscale-creative`| Text, Image| Image  
[Upscale Fast](https://docs.comfy.org/development/comfy-router/models/stability/upscale-fast/code)| `stability/upscale-fast`| Image| Image  
  
## Synclabs

Model| ID| Input| Output  
---|---|---|---  
[Sync 3](https://docs.comfy.org/development/comfy-router/models/synclabs/sync-3/code)| `synclabs/sync-3`| Video, Image, Audio, Text| Video  
  
## Tencent

Model| ID| Input| Output  
---|---|---|---  
[Hunyuan 3D Part](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-3d-part/code)| `tencent/hunyuan-3d-part`| 3D| 3D  
[Hunyuan 3D Smart Topology](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code)| `tencent/hunyuan-3d-smart-topology`| 3D| 3D  
[Hunyuan 3D Texture Edit](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code)| `tencent/hunyuan-3d-texture-edit`| 3D, Text| 3D  
[Hunyuan 3D Uv](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-3d-uv/code)| `tencent/hunyuan-3d-uv`| 3D| 3D  
[Hunyuan Image 3.5](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-image-3-5/code)| `tencent/hunyuan-image-3.5`| Text| Image  
[Hy 3D 3.6](https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-3-6/code)| `tencent/hy-3d-3.6`| Text, Image| 3D  
[Hy 3D Polygen Mesh 3.0](https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code)| `tencent/hy-3d-polygen-mesh-3.0`| 3D| 3D  
  
## Tripo

Model| ID| Input| Output  
---|---|---|---  
[P1 20260311 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)| `tripo/p1-20260311-image-to-model`| Image| 3D  
[P1 20260311 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code)| `tripo/p1-20260311-multiview-to-model`| Image| 3D  
[P1 20260311 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p1-20260311-text-to-model/code)| `tripo/p1-20260311-text-to-model`| Text| 3D  
[P2 20260801 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p2-20260801-image-to-model/code)| `tripo/p2-20260801-image-to-model`| Image| 3D  
[P2 20260801 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p2-20260801-multiview-to-model/code)| `tripo/p2-20260801-multiview-to-model`| Image| 3D  
[P2 20260801 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p2-20260801-text-to-model/code)| `tripo/p2-20260801-text-to-model`| Text| 3D  
[V3.0 20250812 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-0-20250812-image-to-model/code)| `tripo/v3.0-20250812-image-to-model`| Image| 3D  
[V3.0 20250812 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-0-20250812-multiview-to-model/code)| `tripo/v3.0-20250812-multiview-to-model`| Image| 3D  
[V3.0 20250812 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-0-20250812-text-to-model/code)| `tripo/v3.0-20250812-text-to-model`| Text| 3D  
[V3.1 20260211 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-image-to-model/code)| `tripo/v3.1-20260211-image-to-model`| Image| 3D  
[V3.1 20260211 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-multiview-to-model/code)| `tripo/v3.1-20260211-multiview-to-model`| Image| 3D  
[V3.1 20260211 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-text-to-model/code)| `tripo/v3.1-20260211-text-to-model`| Text| 3D  
[V3.5 20261108 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-5-20261108-image-to-model/code)| `tripo/v3.5-20261108-image-to-model`| Image| 3D  
[V3.5 20261108 Multiview To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-5-20261108-multiview-to-model/code)| `tripo/v3.5-20261108-multiview-to-model`| Image| 3D  
[V3.5 20261108 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-5-20261108-text-to-model/code)| `tripo/v3.5-20261108-text-to-model`| Text| 3D  
  
## Typesafe

Model| ID| Input| Output  
---|---|---|---  
[Jev 1.13.0](https://docs.comfy.org/development/comfy-router/models/typesafe/jev-1-13-0/code)| `typesafe/jev-1.13.0`| Text, Image| Text  
[Jev 1.14.0](https://docs.comfy.org/development/comfy-router/models/typesafe/jev-1-14-0/code)| `typesafe/jev-1.14.0`| Text, Image| Text  
  
## Veed

Model| ID| Input| Output  
---|---|---|---  
[Clean Audio Video](https://docs.comfy.org/development/comfy-router/models/veed/clean-audio-video/code)| `veed/clean-audio-video`| Video| Video + Audio  
[Clean Audio](https://docs.comfy.org/development/comfy-router/models/veed/clean-audio/code)| `veed/clean-audio`| Audio| Audio  
[Fabric 1.0](https://docs.comfy.org/development/comfy-router/models/veed/fabric-1-0/code)| `veed/fabric-1.0`| Image, Audio| Video + Audio  
[Fabric 2.0](https://docs.comfy.org/development/comfy-router/models/veed/fabric-2-0/code)| `veed/fabric-2.0`| Image, Audio| Video + Audio  
[Fabric H3](https://docs.comfy.org/development/comfy-router/models/veed/fabric-h3/code)| `veed/fabric-h3`| Image, Audio, Text| Video + Audio  
[Lipsync 2.0](https://docs.comfy.org/development/comfy-router/models/veed/lipsync-2-0/code)| `veed/lipsync-2.0`| Video, Audio| Video + Audio  
[Video Background Removal Fast](https://docs.comfy.org/development/comfy-router/models/veed/video-background-removal-fast/code)| `veed/video-background-removal-fast`| Video| Video  
[Video Background Removal Green Screen](https://docs.comfy.org/development/comfy-router/models/veed/video-background-removal-green-screen/code)| `veed/video-background-removal-green-screen`| Video| Video  
[Video Background Removal](https://docs.comfy.org/development/comfy-router/models/veed/video-background-removal/code)| `veed/video-background-removal`| Video| Video  
  
## Veo

Model| ID| Input| Output  
---|---|---|---  
[Veo 3.1 Fast Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code)| `veo/veo-3.1-fast-generate-001`| Text, Image, Video| Video + Audio  
[Veo 3.1 Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-generate-001/code)| `veo/veo-3.1-generate-001`| Text, Image, Video| Video + Audio  
[Veo 3.1 Lite Generate 001](https://docs.comfy.org/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code)| `veo/veo-3.1-lite-generate-001`| Text, Image, Video| Video + Audio  
  
## Videorebirth

Model| ID| Input| Output  
---|---|---|---  
[Bach 1.0 Pro Ads](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-ads/code)| `videorebirth/bach-1.0-pro-ads`| Text, Image, Video, Audio| Video + Audio  
[Bach 1.0 Pro Film](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code)| `videorebirth/bach-1.0-pro-film`| Text, Image, Video, Audio| Video + Audio  
[Bach 1.0 Pro](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro/code)| `videorebirth/bach-1.0-pro`| Text, Image, Video, Audio| Video + Audio  
  
## Viggle

Model| ID| Input| Output  
---|---|---|---  
[Jst 2 Scene View](https://docs.comfy.org/development/comfy-router/models/viggle/jst-2-scene-view/code)| `viggle/jst-2-scene-view`| 3D| Image  
[Jst 2 Scene](https://docs.comfy.org/development/comfy-router/models/viggle/jst-2-scene/code)| `viggle/jst-2-scene`| Text, Image| 3D + Image  
[Motion Capture](https://docs.comfy.org/development/comfy-router/models/viggle/motion-capture/code)| `viggle/motion-capture`| Video| 3D  
[Remake](https://docs.comfy.org/development/comfy-router/models/viggle/remake/code)| `viggle/remake`| Image, Video, Text| Video  
[Text To Motion](https://docs.comfy.org/development/comfy-router/models/viggle/text-to-motion/code)| `viggle/text-to-motion`| Text| 3D  
[Video Remix](https://docs.comfy.org/development/comfy-router/models/viggle/video-remix/code)| `viggle/video-remix`| Image, Video| Video  
  
## Wan

Model| ID| Input| Output  
---|---|---|---  
[HappyHorse 1.0 I2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-0-i2v/code)| `wan/happyhorse-1.0-i2v`| Image, Text| Video  
[HappyHorse 1.0 R2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-0-r2v/code)| `wan/happyhorse-1.0-r2v`| Image, Text| Video  
[HappyHorse 1.0 T2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-0-t2v/code)| `wan/happyhorse-1.0-t2v`| Text| Video  
[HappyHorse 1.0 Video Edit](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-0-video-edit/code)| `wan/happyhorse-1.0-video-edit`| Video, Image, Text| Video  
[HappyHorse 1.1 I2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-1-i2v/code)| `wan/happyhorse-1.1-i2v`| Image, Text| Video  
[HappyHorse 1.1 R2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-1-r2v/code)| `wan/happyhorse-1.1-r2v`| Image, Text| Video  
[HappyHorse 1.1 T2V](https://docs.comfy.org/development/comfy-router/models/wan/happyhorse-1-1-t2v/code)| `wan/happyhorse-1.1-t2v`| Text| Video  
[Happywan Prime](https://docs.comfy.org/development/comfy-router/models/wan/happywan-prime/code)| `wan/happywan-prime`| Text, Image, Video, Audio| Video + Audio  
[Happywan](https://docs.comfy.org/development/comfy-router/models/wan/happywan/code)| `wan/happywan`| Text, Image, Video, Audio| Video + Audio  
[Wan 2.5 I2I Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-i2i-preview/code)| `wan/wan2.5-i2i-preview`| Image, Text| Image  
[Wan 2.5 I2V Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-i2v-preview/code)| `wan/wan2.5-i2v-preview`| Image, Audio, Text| Video + Audio  
[Wan 2.5 T2I Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-t2i-preview/code)| `wan/wan2.5-t2i-preview`| Text| Image  
[Wan 2.5 T2V Preview](https://docs.comfy.org/development/comfy-router/models/wan/wan2-5-t2v-preview/code)| `wan/wan2.5-t2v-preview`| Audio, Text| Video + Audio  
[Wan 2.6 I2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-i2v/code)| `wan/wan2.6-i2v`| Image, Audio, Text| Video + Audio  
[Wan 2.6 R2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-r2v/code)| `wan/wan2.6-r2v`| Image, Video, Text| Video + Audio  
[Wan 2.6 T2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-6-t2v/code)| `wan/wan2.6-t2v`| Audio, Text| Video + Audio  
[Wan 2.7 I2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-i2v/code)| `wan/wan2.7-i2v`| Image, Video, Audio, Text| Video + Audio  
[Wan 2.7 R2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-r2v/code)| `wan/wan2.7-r2v`| Image, Video, Text| Video  
[Wan 2.7 T2V](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-t2v/code)| `wan/wan2.7-t2v`| Text| Video + Audio  
[Wan 2.7 Video Edit](https://docs.comfy.org/development/comfy-router/models/wan/wan2-7-videoedit/code)| `wan/wan2.7-videoedit`| Video, Image, Text| Video  
[Wan 3.0 Video Prime](https://docs.comfy.org/development/comfy-router/models/wan/wan3-0-video-prime/code)| `wan/wan3.0-video-prime`| Text, Image, Video, Audio| Video + Audio  
[Wan 3.0 Video](https://docs.comfy.org/development/comfy-router/models/wan/wan3-0-video/code)| `wan/wan3.0-video`| Text, Image, Video, Audio| Video + Audio  
  
## WaveSpeed

Model| ID| Input| Output  
---|---|---|---  
[Flashvsr](https://docs.comfy.org/development/comfy-router/models/wavespeed/flashvsr/code)| `wavespeed/flashvsr`| Video| Video  
[Seedvr 2](https://docs.comfy.org/development/comfy-router/models/wavespeed/seedvr2/code)| `wavespeed/seedvr2`| Image| Image  
[Ultimate Image Upscaler](https://docs.comfy.org/development/comfy-router/models/wavespeed/ultimate-image-upscaler/code)| `wavespeed/ultimate-image-upscaler`| Image| Image  
  
## xAI

Model| ID| Input| Output  
---|---|---|---  
[Grok Imagine Image 2.0](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-image-2-0/code)| `xai/grok-imagine-image-2.0`| Image, Text| Image  
[Grok Imagine Image Pro](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-image-pro/code)| `xai/grok-imagine-image-pro`| Image, Text| Image  
[Grok Imagine Image Quality](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-image-quality/code)| `xai/grok-imagine-image-quality`| Image, Text| Image  
[Grok Imagine Image](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-image/code)| `xai/grok-imagine-image`| Image, Text| Image  
[Grok Imagine Video 1.5 Lite](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-video-1-5-lite/code)| `xai/grok-imagine-video-1.5-lite`| Text, Image| Video  
[Grok Imagine Video 1.5 Preview](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-video-1-5-preview/code)| `xai/grok-imagine-video-1.5-preview`| Text, Image| Video  
[Grok Imagine Video 1.5](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-video-1-5/code)| `xai/grok-imagine-video-1.5`| Text, Image| Video  
[Grok Imagine Video](https://docs.comfy.org/development/comfy-router/models/xai/grok-imagine-video/code)| `xai/grok-imagine-video`| Text, Image| Video  
  
Last modified on December 30, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models)

[Stability API migration](https://docs.comfy.org/development/comfy-router/stability-migration)[Pricing](https://docs.comfy.org/development/comfy-router/pricing)
