---
url: https://docs.fish.audio/developer-guide/sdk-guide/quickstart/
title: SDK Quickstart - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:59:58.862515+00:00
---

# SDK Quickstart - Fish Audio

> Source: https://docs.fish.audio/developer-guide/sdk-guide/quickstart/

## On this page

Back to top

  * 1\. Install
  * 2\. Authenticate
  * 3\. Generate your first audio
  * Next steps



Get Started

# SDK Quickstart

Copy pageCopy page

Install a Fish Audio SDK, authenticate, and generate your first audio in under a minute

Copy pageCopy page

The fastest path from zero to playable audio with the official Fish Audio SDKs. By the end you’ll have a script that turns text into an MP3.

The JavaScript SDK (`fish-audio` on npm) requires Node.js 20 or later and works with both `import` and `require`. See the [JavaScript SDK reference](https://docs.fish.audio/api-reference/sdk/javascript/api-reference) for its full surface.

The Go SDK (`github.com/fishaudio/fish-audio-go`) requires Go 1.22 or later. See the [Go SDK reference](https://docs.fish.audio/api-reference/sdk/go/client) for its full surface.

## 1\. Install

For Python, install in a virtual environment. On Windows, in later examples, `python` means `.venv\Scripts\python.exe` and `pip` means `.venv\Scripts\python.exe -m pip`.

Python (macOS or Linux)

Python (Windows PowerShell)

JavaScript

Go
    
    
    python3 -m venv .venv
    source .venv/bin/activate
    pip install fish-audio-sdk
    
    # optional: local audio playback (needs ffmpeg)
    pip install "fish-audio-sdk[utils]"
    
    
    
    python -m venv .venv
    .venv\Scripts\python.exe -m pip install fish-audio-sdk
    
    # optional: local audio playback (needs ffmpeg)
    .venv\Scripts\python.exe -m pip install "fish-audio-sdk[utils]"
    
    
    
    npm install fish-audio
    
    
    
    go mod init first-request
    go get github.com/fishaudio/fish-audio-go
    

## 2\. Authenticate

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

All three SDKs read your key from the `FISH_API_KEY` environment variable:

macOS or Linux

Windows PowerShell
    
    
    export FISH_API_KEY=your_api_key_here
    
    
    
    $env:FISH_API_KEY = "your_api_key_here"
    

## 3\. Generate your first audio

The examples use [`s3-pro`](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro), our recommended model, and are the same as in the [Quick Start](https://docs.fish.audio/developer-guide/getting-started/quickstart). Requests are billed to your API credit: new developer accounts may receive a one-time free API credit on [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=sdk-quickstart&utm_content=signup-credit); otherwise add API credit on [API Billing](https://fish.audio/app/developers/billing/?utm_source=docs&utm_medium=content&utm_content=sdk-quickstart).

  * Python

  * JavaScript

  * Go




Save as `first_request.py` and run `python first_request.py` (Windows: `.venv\Scripts\python.exe first_request.py`):
    
    
    from fishaudio import FishAudio
    from fishaudio.utils import save
    
    client = FishAudio()  # reads FISH_API_KEY
    
    audio = client.tts.convert(
        text="Hello! Welcome to Fish Audio.",
        model="s3-pro",
    )
    
    save(audio, "welcome.mp3")
    print("Saved welcome.mp3")
    

Save as `first_request.mjs` and run `node first_request.mjs`:
    
    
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
    

Save as `main.go` in the module directory and run `go run .`:
    
    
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
    

Each example saves `welcome.mp3` in the current directory. Open it in any media player.

Want async in Python? Every method mirrors onto `AsyncFishAudio`: `async with AsyncFishAudio() as client: audio = await client.tts.convert(text="...", model="s3-pro")`.

## Next steps

## Text-to-Speech

Voices, formats, prosody, and model selection

## Voice Cloning

Instant cloning and persistent voice models

## Streaming Text to Speech

Stream LLM tokens to speech as they arrive

## Errors & Retries

Error types and retries in Python, JavaScript, and Go

## Cookbook

Task-focused recipes

## Python SDK Reference

Full Python SDK reference

## JavaScript SDK Reference

Full JavaScript SDK reference

## Go SDK Reference

Full Go SDK reference

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/sdk-guide/quickstart.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/sdk-guide/quickstart)

[Authentication](https://docs.fish.audio/developer-guide/sdk-guide/python/authentication)
