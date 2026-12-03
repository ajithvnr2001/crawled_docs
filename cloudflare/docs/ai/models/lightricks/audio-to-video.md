---
url: https://developers.cloudflare.com/ai/models/lightricks/audio-to-video/
title: LTX Audio-to-Video (lightricks) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:52.266874+00:00
---

# LTX Audio-to-Video (lightricks) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/lightricks/audio-to-video/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



l

# LTX Audio-to-Video

Image-to-Video • lightricks

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`lightricks/audio-to-video`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



LTX Audio-to-Video turns a voice, song or music track into a video that moves to it. Give it a portrait and it lip-syncs the face to the audio; add a prompt and camera move to direct the scene. Powered by LTX-2.3 Pro, up to 4K, and as long as the audio (up to 20 seconds).

Model Info|   
---|---  
More information| [link ↗](https://docs.ltx.io/models/ltx-2-3)  
Pricing| 

  * Default (per second)$0.06
  * @720p (per second)$0.06
  * @1080p (per second)$0.10
  * @2k (per second)$0.18
  * @4k (per second)$0.34

  
  
## Usage
    
    
    const response = await env.AI.run(
      'lightricks/audio-to-video',
      {
        audio_uri: 'https://v3.fal.media/files/elephant/Oz_g4AwQvXtXpUHL3Pa7u_Hope.mp3',
        image_uri: 'https://v3.fal.media/files/koala/NLVPfOI4XL1cWT2PmmqT3_Hope.png',
        prompt:
          'The person speaks warmly and directly to the camera, with natural blinks and small head movements, soft studio light',
        camera_motion: 'dolly_in',
        resolution: '1920x1080',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "lightricks/audio-to-video",
      "input": {
        "audio_uri": "https://v3.fal.media/files/elephant/Oz_g4AwQvXtXpUHL3Pa7u_Hope.mp3",
        "image_uri": "https://v3.fal.media/files/koala/NLVPfOI4XL1cWT2PmmqT3_Hope.png",
        "prompt": "The person speaks warmly and directly to the camera, with natural blinks and small head movements, soft studio light",
        "camera_motion": "dolly_in",
        "resolution": "1920x1080"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/lightricks/audio-to-video/talking-portrait.mp4"
      }
    }

## Examples

**Scene from Audio and Prompt** — No image: the prompt sets the scene and the audio drives the performance, in vertical 9:16 for social.
    
    
    const response = await env.AI.run(
      'lightricks/audio-to-video',
      {
        audio_uri: 'https://v3.fal.media/files/elephant/Oz_g4AwQvXtXpUHL3Pa7u_Hope.mp3',
        prompt:
          'A news anchor in a bright modern studio delivers this line to camera, city skyline behind them, broadcast lighting',
        camera_motion: 'static',
        resolution: '1080x1920',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "lightricks/audio-to-video",
      "input": {
        "audio_uri": "https://v3.fal.media/files/elephant/Oz_g4AwQvXtXpUHL3Pa7u_Hope.mp3",
        "prompt": "A news anchor in a bright modern studio delivers this line to camera, city skyline behind them, broadcast lighting",
        "camera_motion": "static",
        "resolution": "1080x1920"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/lightricks/audio-to-video/scene-from-audio-and-prompt.mp4"
      }
    }

## Parameters

audio_uri

`string`requiredformat: uriHTTPS URL of the driving audio: WAV, MP3, M4A or OGG. 2-20 seconds at 720p/1080p, up to 10 seconds at 1440p/4K

image_uri

`string`format: uriHTTPS URL of the first frame (PNG, JPEG or WebP). A face here is lip-synced to the audio

last_frame_uri

`string`format: uriHTTPS URL of the last frame. Requires image_uri

prompt

`string`minLength: 1maxLength: 5000Scene, action and style. Required when image_uri is not given

resolution

`string`enum: 1280x720, 720x1280, 1920x1080, 1080x1920, 2560x1440, 1440x2560, 3840x2160, 2160x3840Output resolution. Defaults to the image orientation at 1080p, else 1920x1080

▶fps

`one of`

camera_motion

`string`enum: dolly_in, dolly_out, dolly_left, dolly_right, jib_up, jib_down, static, focus_shiftCamera movement

video

`string`format: uriURL to the generated video

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/lightricks/audio-to-video/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/lightricks/audio-to-video/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/lightricks/audio-to-video/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/lightricks/audio-to-video/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
