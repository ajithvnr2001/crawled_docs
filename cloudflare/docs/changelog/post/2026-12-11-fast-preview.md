---
url: https://developers.cloudflare.com/changelog/post/2026-12-11-fast-preview/
title: Faster, higher-quality previews for new Stream uploads \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:11.901757+00:00
---

# Faster, higher-quality previews for new Stream uploads · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-11-fast-preview/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 11, 2026

## Faster, higher-quality previews for new Stream uploads

[Stream](https://developers.cloudflare.com/stream/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare Stream customers can now request a faster, higher-quality preview while Stream processes newly uploaded videos. Set the new `encodingMode` property to `previewFirst` when you define an upload. For eligible videos, Stream prioritizes an original-quality preview that is ready for playback while the video finishes encoding. Overall, previews are ready to play 20% to 30% faster and start at maximum quality instead of a more compressed rendition.

#### What viewers see

Preview-first encoding is opt-in. You set it when you start an upload or create a direct creator upload. When you apply this setting, viewers who play the video as soon as it is ready see higher-quality playback, which can use more bandwidth. While the preview is available, the quality selector in the Stream player shows "preview", and the HLS manifest names the track `preview`.

Stream's standard encoding continues in the background. When it finishes, Stream replaces the preview with the standard set of quality levels, so each viewer's device can select the best quality for its screen size, capabilities, and network conditions.

#### Get started

You can upload a video to Stream with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) or the API, and set `encodingMode` in the request. You can use this setting with any upload method. For simplicity, these examples copy a video from a URL:

Cloudflare CLIsh
    
    
    cf stream videos copy \
      --input "https://pub-2da57dbfcf5f4369863991d59747d686.r2.dev/preview_first.mp4" \
      --meta '{"name":"My First Stream Video"}' \
      --encoding-mode previewFirst

To use the API, send a `POST` request to the copy endpoint:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Stream Write`

Upload videos from a URLbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/copy" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"input": "https://pub-2da57dbfcf5f4369863991d59747d686.r2.dev/preview_first.mp4",
    		"meta": {
    				"name": "My First Stream Video"
    		},
    		"encodingMode": "previewFirst"
    	}'

#### Supported videos

To be eligible for preview-first encoding, a video must meet all of these requirements:

  * MP4 or MOV container
  * H.264 video, and either AAC audio or no audio
  * Maximum resolution of 1920x1080 (landscape) or 1080x1920 (portrait)
  * Combined video and audio bitrate of 10 Mbps or less
  * `yuv420p` pixel format
  * Keyframe interval of 10 seconds or less
  * No empty edits in the edit list



Stream still accepts videos that do not meet these requirements and processes them with the standard encoding flow. To transcode a video that meets these requirements with FFmpeg, run a command like the following:

Transcode a video for preview-first encodingsh
    
    
    ffmpeg -i input.mp4 \
      -vf "scale=w='if(gte(iw,ih),min(iw,1920),min(iw,1080))':h='if(gte(iw,ih),min(ih,1080),min(ih,1920))':force_original_aspect_ratio=decrease:force_divisible_by=2" \
      -c:v libx264 -profile:v high -pix_fmt yuv420p \
      -b:v 8M -maxrate 8M -bufsize 8M \
      -force_key_frames "expr:gte(t,n_forced*4)" \
      -c:a aac -b:a 128k -ac 2 \
      -movflags +faststart \
      output.mp4

If a video is not eligible for a preview, the `previewStatus` field in the API response gives the reason, as in this excerpt.

API response excerptjson
    
    
    {
    	"result": {
    		"encodingMode": "previewFirst",
    		"previewStatus": "not-eligible-pixel-format"
    	}
    }

For more information, refer to [Preview-first encoding](https://developers.cloudflare.com/stream/uploading-videos/#preview-first-encoding).
