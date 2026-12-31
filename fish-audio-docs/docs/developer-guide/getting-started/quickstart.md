---
url: https://docs.fish.audio/developer-guide/getting-started/quickstart/
title: Quick Start - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:32:54.215337+00:00
---

# Quick Start - Fish Audio

> Source: https://docs.fish.audio/developer-guide/getting-started/quickstart/

## On this page

Back to top

  * Overview
  * Prerequisites
  * Your first request
  * If your first request fails
  * Customizing Your Voice
  * Support



Get Started

# Quick Start

Copy pageCopy page

Generate your first AI voice with Fish Audio in under 5 minutes

Copy pageCopy page

## Overview

This guide will walk you through generating your first text-to-speech audio with Fish Audio. By the end, you’ll have converted text into natural-sounding speech using our API.

**Using a coding agent?** Run `npx skills add fishaudio/docs` to install the Fish Audio skills ([AI Coding Agents](https://docs.fish.audio/developer-guide/resources/coding-agents)), set `FISH_API_KEY`, then ask: _“Use the Fish Audio skill to turn ‘Hello! Welcome to Fish Audio.’ into speech and save it as welcome.mp3.”_

**Already using the OpenAI, OpenRouter, ElevenLabs, or Groq SDK?** Swap in a Fish Audio base URL and API key and it keeps working. [Migrate to Fish Audio](https://docs.fish.audio/developer-guide/getting-started/migration) has the URL for each SDK.

## Prerequisites

Create a Fish Audio account

Sign up for a free Fish Audio account to get started with our API.

  1. [Sign up on fish.audio](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=prerequisites&utm_content=sign-up)
  2. Fill in your details to create an account, complete steps to verify your account.
  3. Log in to your account and open [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=prerequisites&utm_content=developer-dashboard)



Get your API key

Once you have an account, you’ll need an API key to authenticate your requests.

  1. Log in and open [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=prerequisites&utm_content=get-api-key)
  2. Click “Get your API key”: the key is created in one click and shown only once
  3. Copy your key and store it securely



Keep your API key secret! Never commit it to version control or share it publicly.

## Your first request

Try S3 Pro for free: send `model: s3-pro-free`. It is the same model at $0 under fair-use limits, for testing, prototyping, and development. On `s3-pro-free`, `latency: "low"` is accepted without error and runs at `balanced` latency.

The examples on this page use [`s3-pro`](https://docs.fish.audio/developer-guide/models-pricing/models-overview), our recommended model. Requests are billed to your API credit: new developer accounts may receive a one-time free API credit on [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=quickstart&utm_content=signup-credit), which works with every model. Otherwise, add API credit on [API Billing](https://fish.audio/app/developers/billing/?utm_source=docs&utm_medium=content&utm_content=quickstart) first. To try the API on a $0 balance, send `model: s3-pro-free` instead: the same model, free under fair-use limits.

1

Set your API key

Store your API key as an environment variable. Every example reads it from `FISH_API_KEY`:

macOS or Linux

Windows PowerShell
    
    
    export FISH_API_KEY="replace_me"
    
    
    
    $env:FISH_API_KEY = "replace_me"
    

2

Generate speech

Choose how you want to call the API:

  * cURL

  * Python

  * JavaScript

  * Go

  * CLI




Run this [cURL](https://curl.se/) command:
    
    
    curl https://api.fish.audio/v1/tts \
      --fail \
      -H "Authorization: Bearer $FISH_API_KEY" \
      -H "Content-Type: application/json" \
      -H "model: s3-pro" \
      -d '{"text": "Hello! Welcome to Fish Audio.", "format": "mp3"}' \
      --output welcome.mp3
    

`--fail` makes curl stop with an error instead of saving an error response as `welcome.mp3`. `returned error: 401` means the API key is missing or invalid. See If your first request fails.

In a new directory, create a virtual environment and install the SDK:

macOS or Linux

Windows PowerShell
    
    
    python3 -m venv .venv
    source .venv/bin/activate
    pip install fish-audio-sdk
    
    
    
    python -m venv .venv
    .venv\Scripts\python.exe -m pip install fish-audio-sdk
    

Save this as `first_request.py`:
    
    
    from fishaudio import FishAudio
    from fishaudio.utils import save
    
    client = FishAudio()  # reads FISH_API_KEY
    
    audio = client.tts.convert(
        text="Hello! Welcome to Fish Audio.",
        model="s3-pro",
    )
    
    save(audio, "welcome.mp3")
    print("Saved welcome.mp3")
    

Then run it:

macOS or Linux

Windows PowerShell
    
    
    python first_request.py
    
    
    
    .venv\Scripts\python.exe first_request.py
    

In a new directory, install the SDK (Node.js 20 or later):
    
    
    npm install fish-audio
    

Save this as `first_request.mjs`:
    
    
    import { writeFile } from "node:fs/promises";
    import { FishAudioClient } from "fish-audio";
    
    const client = new FishAudioClient(); // reads FISH_API_KEY
    
    const audio = await client.textToSpeech.convert(
      { text: "Hello! Welcome to Fish Audio." },
      "s3-pro",
    );
    
    const bytes = await new Response(audio).arrayBuffer();
    await writeFile("welcome.mp3", Buffer.from(bytes));
    console.log("Saved welcome.mp3");
    

Then run it:
    
    
    node first_request.mjs
    

In a new directory, create a module and add the SDK (Go 1.22 or later):
    
    
    go mod init first-request
    go get github.com/fishaudio/fish-audio-go
    

Save this as `main.go`:
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    	"os"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	defer client.Close()
    
    	ctx := context.Background()
    	audio, err := client.TTS.Convert(ctx, &fishaudio.ConvertParams{
    		Text:  "Hello! Welcome to Fish Audio.",
    		Model: "s3-pro",
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	if err := os.WriteFile("welcome.mp3", audio, 0o644); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Saved welcome.mp3")
    }
    

Then run it:
    
    
    go run .
    

Install the [Fish Audio CLI](https://docs.fish.audio/cli/quickstart) (`fa`). On Windows, see [installation](https://docs.fish.audio/cli/installation).
    
    
    curl -fsSL https://fish.audio/install.sh | sh
    export PATH="$HOME/.local/bin:$PATH"
    

Then generate speech with your key:
    
    
    fa tts "Hello! Welcome to Fish Audio." \
      --model s3-pro --use-api-key -o welcome.mp3
    

The CLI does not overwrite an existing file: delete `welcome.mp3` first if you made one in another tab.

3

Play your audio

The audio is saved as `welcome.mp3`. Double-click it, or open it from the terminal:
    
    
    # macOS
    afplay welcome.mp3
    
    # Linux
    xdg-open welcome.mp3
    
    # Windows
    start welcome.mp3
    

## If your first request fails

Status| Likely cause| Fix  
---|---|---  
`401`| Invalid or missing API key| Check `FISH_API_KEY` and your key on [API Keys](https://fish.audio/app/api-keys?utm_source=docs&utm_medium=content&utm_content=quickstart).  
`402`| No API credit for the model you called, or the API key reached its USD spend limit| On a $0 balance, use the model `s3-pro-free`. For paid models, add API credit on [API Billing](https://fish.audio/app/developers/billing/?utm_source=docs&utm_medium=content&utm_content=quickstart). New developer accounts may receive a one-time free API credit on [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=quickstart&utm_content=signup-credit), which works with every model. For a spend limit, raise or reset it on [API Keys](https://fish.audio/app/api-keys?utm_source=docs&utm_medium=content&utm_content=quickstart).  
`403`| A Scoped key without the `tts:write` scope| Create a key with `tts:write`, or use a Classic key.  
`400`| Bad `reference_id` / parameters| Verify the voice id; read the error `message`.  
`429`| Rate limit| Wait and retry with backoff.  
  
See [Errors](https://docs.fish.audio/api-reference/errors) for the full table and retry handling.

## Customizing Your Voice

The examples above do not set a voice. To choose one and keep it on every request, add the `reference_id` parameter with a model ID from [fish.audio](https://fish.audio?utm_source=docs&utm_medium=content&utm_content=quickstart). You can find the model ID in the URL or use the copy button when viewing any voice. A voice you created or cloned is used the same way: pass its ID as `reference_id`. To find the ID, open [My Voices](https://fish.audio/app/my-voices/?utm_source=docs&utm_medium=content&utm_content=quickstart), open the voice’s menu, and choose **Copy Model Id**. To list your own voices from code, call `GET /model?self=true` (Python: `client.voices.list(self_only=True)`; JavaScript: `client.voices.search({ self: true })`; Go: `client.Voices.List(ctx, &fishaudio.ListVoicesParams{SelfOnly: true})`); see [Manage Voices](https://docs.fish.audio/features/manage-voices). Choose a voice to try:

  * E-Girl Voice

  * Hannah




From: <https://fish.audio/m/ca3007f96ae7499ab87d27ea3599956a>
    
    
    export REFERENCE_ID="ca3007f96ae7499ab87d27ea3599956a"
    

From: <https://fish.audio/m/9a9cf47702da476aa4629e2506d4a857>
    
    
    export REFERENCE_ID="9a9cf47702da476aa4629e2506d4a857"
    

Then generate speech with your chosen voice:

  * cURL

  * Python

  * JavaScript

  * Go



    
    
    curl -X POST https://api.fish.audio/v1/tts \
      -H "Authorization: Bearer $FISH_API_KEY" \
      -H "Content-Type: application/json" \
      -H "model: s3-pro" \
      -d '{
        "text": "This is a custom voice from Fish Audio! You can explore hundreds of different voices on the platform, or even create your own.",
        "reference_id": "'"$REFERENCE_ID"'",
        "format": "mp3"
      }' \
      --fail \
      --output custom_voice.mp3
    
    
    
    import os
    from fishaudio import FishAudio
    from fishaudio.utils import save
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Generate speech with custom voice
    audio = client.tts.convert(
        text="This is a custom voice from Fish Audio! You can explore hundreds of different voices on the platform, or even create your own.",
        reference_id=os.environ["REFERENCE_ID"],
        model="s3-pro",
    )
    save(audio, "custom_voice.mp3")
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "fs/promises";
    
    const fishAudio = new FishAudioClient({ apiKey: process.env.FISH_API_KEY });
    if (!process.env.REFERENCE_ID) throw new Error("Set REFERENCE_ID first");
    
    const audio = await fishAudio.textToSpeech.convert(
      {
        text: "This is a custom voice from Fish Audio! You can explore hundreds of different voices on the platform, or even create your own.",
        reference_id: process.env.REFERENCE_ID,
      },
      "s3-pro",
    );
    
    const buffer = Buffer.from(await new Response(audio).arrayBuffer());
    await writeFile("custom_voice.mp3", buffer);
    
    console.log("✓ Audio saved to custom_voice.mp3");
    

Replace `main.go` with:
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    	"os"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	referenceID := os.Getenv("REFERENCE_ID")
    	if referenceID == "" {
    		log.Fatal("Set REFERENCE_ID first")
    	}
    
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	defer client.Close()
    
    	ctx := context.Background()
    	audio, err := client.TTS.Convert(ctx, &fishaudio.ConvertParams{
    		Text:        "This is a custom voice from Fish Audio! You can explore hundreds of different voices on the platform, or even create your own.",
    		ReferenceID: referenceID,
    		Model:       "s3-pro",
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	if err := os.WriteFile("custom_voice.mp3", audio, 0o644); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Saved custom_voice.mp3")
    }
    

## Support

Need help? Check out these resources:

  * [API Reference](https://docs.fish.audio/api-reference/introduction) \- Complete API documentation
  * [Create a Voice Clone](https://docs.fish.audio/api-reference/endpoint/model/create-model) \- Create a voice clone model
  * [Generate Speech](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech) \- Generate realistic speech
  * [Streaming Text to Speech](https://docs.fish.audio/features/text-to-speech/realtime) \- Stream audio over HTTP or WebSocket
  * [Discord Community](https://discord.com/invite/dF9Db2Tt3Y) \- Get help from the community
  * [Support Email](mailto:support@fish.audio) \- Contact our support team



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/getting-started/quickstart.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/getting-started/quickstart)

[Get Your API Key](https://docs.fish.audio/developer-guide/getting-started/api-key)[Migrate to Fish Audio](https://docs.fish.audio/developer-guide/getting-started/migration)
