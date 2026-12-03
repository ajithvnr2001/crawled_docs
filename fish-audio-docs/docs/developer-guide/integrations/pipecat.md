---
url: https://docs.fish.audio/developer-guide/integrations/pipecat/
title: Pipecat - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-03T09:16:16.607690+00:00
---

# Pipecat - Fish Audio

> Source: https://docs.fish.audio/developer-guide/integrations/pipecat/

## On this page

Back to top

  * Prerequisites
  * Installation
  * Configuration
  * Basic usage
    * Key parameters
    * Prosody controls
  * Resources



Integrations

# Pipecat

Copy pageCopy page

Build voice AI agents with Fish Audio and Pipecat

Copy pageCopy page

[Pipecat](https://github.com/pipecat-ai/pipecat) is an open source framework for building voice and multimodal conversational AI. It handles the orchestration of audio, AI services, and conversation pipelines so you can focus on what makes your agent unique. Fish Audio integrates with Pipecat through `FishAudioTTSService`, which provides real-time text-to-speech synthesis using WebSocket streaming for low-latency conversational applications.

## Prerequisites

  * A [Fish Audio account](https://fish.audio) with an API key
  * Python 3.11 or higher (current `pipecat-ai` releases require it)



## Installation

Install Pipecat with Fish Audio support:
    
    
    pip install "pipecat-ai[fish]"
    

## Configuration

Set your Fish Audio API key as an environment variable:
    
    
    export FISH_API_KEY=your_api_key_here
    

## Basic usage

Add `FishAudioTTSService` to your Pipecat pipeline:
    
    
    import os
    
    from pipecat.services.fish.tts import FishAudioTTSService
    
    tts = FishAudioTTSService(
        api_key=os.getenv("FISH_API_KEY"),
        settings=FishAudioTTSService.Settings(
            model="s3-pro",
            voice="your_voice_model_id",  # Optional: use a specific voice
            latency="balanced",
            prosody_speed=1.0,
        ),
    )
    

Pipecat sends `s2.1-pro` unless you set `model`, so set it to use S3 Pro.

### Key parameters

Parameter| Description  
---|---  
`api_key`| Your Fish Audio API key  
`settings.model`| TTS model, for example `s3-pro` (Pipecat’s default is `s2.1-pro`)  
`settings.voice`| Voice model ID from the [Fish Audio library](https://fish.audio/discovery/) (the API calls it `reference_id`)  
`output_format`| Audio format: `pcm`, `mp3`, `wav`, or `opus` (default: `pcm`)  
  
Older Pipecat examples pass `reference_id`, `model_id` and `params=FishAudioTTSService.InputParams(...)`. These are deprecated since Pipecat 0.0.105 and will be removed in 2.0; `settings` replaces all three.

### Prosody controls

Customize speech characteristics with `Settings`:
    
    
    settings=FishAudioTTSService.Settings(
        latency="balanced",      # "normal" or "balanced"
        prosody_speed=1.2,       # 0.5 to 2.0
        prosody_volume=0,        # Volume adjustment in dB
        normalize=True,          # Audio normalization
    )
    

## Resources

  * [Pipecat Documentation](https://docs.pipecat.ai/server/services/tts/fish)
  * [Pipecat GitHub](https://github.com/pipecat-ai/pipecat)
  * [Fish Audio Voice Library](https://fish.audio/discovery/)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/integrations/pipecat.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/integrations/pipecat)

[Real-time Voice Streaming](https://docs.fish.audio/developer-guide/best-practices/real-time-streaming)[LiveKit](https://docs.fish.audio/developer-guide/integrations/livekit)
