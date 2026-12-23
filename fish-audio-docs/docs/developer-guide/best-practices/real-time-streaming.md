---
url: https://docs.fish.audio/developer-guide/best-practices/real-time-streaming/
title: Real-time Voice Streaming - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:42.061251+00:00
---

# Real-time Voice Streaming - Fish Audio

> Source: https://docs.fish.audio/developer-guide/best-practices/real-time-streaming/

## On this page

Back to top

  * Overview
  * When to Use Streaming
  * Getting Started
    * Web Playground
    * Using the SDK
  * Configuration Options
    * Speed vs Quality
    * Voice Control
  * Real-time Applications
    * Chatbot Integration
    * Live Translation
  * Best Practices
    * Text Buffering
    * Connection Management
    * Audio Playback
  * Common Use Cases
    * Interactive Story
    * Virtual Assistant
    * Live Commentary
  * Troubleshooting
    * Audio Gaps
    * Delayed Response
    * Choppy Playback
  * Advanced Features
    * Dynamic Voice Switching
    * Emotion Injection
    * Speed Control
  * Performance Tips
  * Get Support



Best Practices

# Real-time Voice Streaming

Copy pageCopy page

Stream voice generation in real-time for interactive applications

Copy pageCopy page

## Overview

Real-time streaming lets you generate speech as you type or speak, perfect for chatbots, virtual assistants, and live applications.

## When to Use Streaming

**Perfect for:**

  * Live chat applications
  * Virtual assistants
  * Interactive storytelling
  * Real-time translations
  * Gaming dialogue

**Not ideal for:**

  * Pre-recorded content
  * Batch processing



## Getting Started

### Web Playground

Try real-time streaming instantly:

  1. Visit [fish.audio](https://fish.audio)
  2. Enable “Streaming Mode”
  3. Start typing and hear voice generation in real-time



### Using the SDK

Stream text as it’s being written: Install the SDK first: `pip install fish-audio-sdk` or `npm install fish-audio`.

  * Python

  * JavaScript



    
    
    from fishaudio import FishAudio
    
    # Initialize client (reads FISH_API_KEY)
    client = FishAudio()
    
    # Stream text word by word
    def stream_text():
        text = "[warmly] Hello, this is being generated in real time."
        for word in text.split():
            yield word + " "
    
    # Generate speech as text streams
    audio_stream = client.tts.stream_websocket(
        stream_text(),
        model="s3-pro",
        latency="balanced",
    )
    
    with open("output.mp3", "wb") as f:
        for audio_chunk in audio_stream:
            f.write(audio_chunk)
    
    
    
    // Save as stream.mjs: import needs an ES module
    import { FishAudioClient, RealtimeEvents } from "fish-audio";
    import { writeFile } from "fs/promises";
    import path from "path";
    
    const client = new FishAudioClient({ apiKey: process.env.FISH_API_KEY });
    
    async function* makeTextStream() {
      const chunks = [
        "Hello from Fish Audio! ",
        "This is a realtime text-to-speech test. ",
        "We are streaming multiple chunks over WebSocket.",
      ];
      for (const chunk of chunks) {
        yield chunk;
        await new Promise((r) => setTimeout(r, 200));
      }
    }
    
    async function main() {
      // For realtime, set text to "" and stream content via makeTextStream.
      // Add reference_id to speak in a voice from the Voice Library or your clone.
      const request = {
        text: "",
      };
    
      const connection = await client.textToSpeech.convertRealtime(
        request,
        makeTextStream()
      );
    
      // Collect audio and write to a file when the stream ends
      const chunks = [];
      let failed = false;
      connection.on(RealtimeEvents.OPEN, () => console.log("WebSocket opened"));
      connection.on(RealtimeEvents.AUDIO_CHUNK, (audio) => {
        if (audio instanceof Uint8Array || Buffer.isBuffer(audio)) {
          chunks.push(Buffer.from(audio));
        }
      });
      // Needs fish-audio 0.5.0 or later, which also reports a text source that throws.
      connection.on(RealtimeEvents.ERROR, (err) => {
        failed = true; // for example "Reference not found"; CLOSE follows
        console.error("WebSocket error:", err);
      });
      connection.on(RealtimeEvents.CLOSE, async () => {
        if (failed) {
          process.exitCode = 1;
          return; // write nothing for a failed stream
        }
        const outPath = path.resolve(process.cwd(), "out.mp3");
        await writeFile(outPath, Buffer.concat(chunks));
        console.log("Saved to", outPath);
      });
    }
    
    main().catch((err) => {
      console.error(err);
      process.exit(1);
    });
    

## Configuration Options

### Speed vs Quality

**Latency Modes:**

  * **Normal:** Best quality, higher latency
  * **Balanced:** Good quality, lower latency
  * **Low:** Earliest first audio on `s3-pro`; on `s3-pro-free`, accepted without error and runs at `balanced` latency



  * Python

  * JavaScript



    
    
    # Use latency parameter with stream_websocket
    audio_stream = client.tts.stream_websocket(
        text_chunks(),
        latency="balanced"  # For faster response
    )
    
    
    
    const request = {
      text: "",
      latency: "balanced", // For faster response
    };
    

### Voice Control

On `s3-pro` the service sets the sampling: `temperature` and `top_p` are accepted but don’t change the audio. Steer the delivery with `[bracket]` directions in the text instead, as in the example above. On older models, pass them in `TTSConfig`. `stream_websocket()` has no `temperature` or `top_p` argument of its own. **Temperature** (0.0 - 1.0, default 0.7):

  * Lower: More consistent, predictable
  * Higher: More varied, expressive

**Top-p** (0.0 - 1.0, default 0.7):

  * Lower: More focused
  * Higher: More diverse


    
    
    from fishaudio.types import TTSConfig
    
    audio_stream = client.tts.stream_websocket(
        stream_text(),
        model="s2.1-pro",
        config=TTSConfig(temperature=0.5, top_p=0.7),
    )
    

## Real-time Applications

### Chatbot Integration

Stream responses as they’re generated:

  * Python

  * JavaScript



    
    
    def chatbot_response(user_input):
        # Get AI response (streaming): your function, yielding text chunks
        ai_text = get_ai_response(user_input)
    
        # Convert to speech in real-time: one stream for the whole reply
        audio_stream = client.tts.stream_websocket(ai_text)
        for audio_chunk in audio_stream:
            play_audio(audio_chunk)  # your player
    
    
    
    // client: a FishAudioClient, as in the first example
    async function chatbotResponse(userInput) {
      // Get AI response (streaming): your function, an async iterable of strings
      const aiTextStream = getAiResponse(userInput);
    
      // Convert to speech in real-time: one stream for the whole reply
      const connection = await client.textToSpeech.convertRealtime(
        { text: "" },
        aiTextStream
      );
      connection.on(RealtimeEvents.AUDIO_CHUNK, (audioChunk) => {
        playAudio(audioChunk); // your player
      });
      connection.on(RealtimeEvents.ERROR, (err) => console.error(err));
      // Wait until the whole reply has arrived
      await new Promise((done) => connection.on(RealtimeEvents.CLOSE, done));
    }
    

### Live Translation

Translate and speak simultaneously:

  * Python

  * JavaScript



    
    
    def live_translate(source_audio, target_language):
        # transcribe, translate and play_audio are your functions
        # Transcribe source audio
        text = transcribe(source_audio)
        
        # Translate text
        translated = translate(text, target_language)
        
        # Stream translated speech
        for chunk in client.tts.stream(text=translated):
            play_audio(chunk)
    
    
    
    // client: a FishAudioClient, as in the first example
    async function liveTranslate(sourceAudio, targetLanguage) {
      // transcribe, translate and playAudio are your functions
      // Transcribe source audio
      const text = await transcribe(sourceAudio);
    
      // Translate text
      const translated = await translate(text, targetLanguage);
    
      // Stream translated speech
      const audio = await client.textToSpeech.convert({ text: translated });
      for await (const chunk of audio) {
        playAudio(chunk);
      }
    }
    

## Best Practices

### Text Buffering

**Do:**

  * Send complete words with spaces
  * Use punctuation for natural pauses
  * Buffer 5-10 words for smoothness

**Don’t:**

  * Send individual characters
  * Forget spaces between words
  * Send huge chunks at once



### Connection Management

  1. **Keep connections alive** for multiple generations
  2. **Handle disconnections** gracefully
  3. **Implement retry logic** for reliability



### Audio Playback

For smooth playback:

  * Buffer 2-3 audio chunks
  * Use cross-fading between chunks
  * Handle network delays gracefully



## Common Use Cases

### Interactive Story

  * Python

  * JavaScript



    
    
    def interactive_story():
        story_parts = [
            "Once upon a time,",
            "in a land far away,",
            "there lived a brave knight..."
        ]
        
        for part in story_parts:
            # Generate and play each part
            stream_speech(part)
            # Wait for user input
            user_choice = get_user_input()
            # Continue based on choice
    
    
    
    function interactiveStory() {
      const storyParts = [
        "Once upon a time,",
        "in a land far away,",
        "there lived a brave knight...",
      ];
    
      for (const part of storyParts) {
        // Generate and play each part
        streamSpeech(part);
        // Wait for user input
        const userChoice = getUserInput();
        // Continue based on choice
      }
    }
    

### Virtual Assistant

  * Python

  * JavaScript



    
    
    def virtual_assistant():
        while True:
            # Listen for wake word
            if detect_wake_word():
                # Start streaming response
                response = process_command()
                stream_speech(response)
    
    
    
    async function virtualAssistant() {
      while (true) {
        // Listen for wake word
        if (detectWakeWord()) {
          // Start streaming response
          const response = processCommand();
          streamSpeech(response);
        }
      }
    }
    

### Live Commentary

  * Python

  * JavaScript



    
    
    def live_commentary(event_stream):
        for event in event_stream:
            # Generate commentary
            commentary = generate_commentary(event)
            # Stream immediately
            stream_speech(commentary)
    
    
    
    async function liveCommentary(eventStream) {
      for await (const event of eventStream) {
        // Generate commentary
        const commentary = generateCommentary(event);
        // Stream immediately
        streamSpeech(commentary);
      }
    }
    

## Troubleshooting

### Audio Gaps

**Problem:** Gaps between audio chunks  
**Solution:**

  * Increase buffer size
  * Use balanced latency mode
  * Check network connection



### Delayed Response

**Problem:** Long wait before audio starts  
**Solution:**

  * Use balanced latency mode
  * Send initial text immediately
  * Reduce chunk size



### Choppy Playback

**Problem:** Audio cuts in and out  
**Solution:**

  * Buffer more chunks before playing
  * Check network stability
  * Use consistent chunk sizes



## Advanced Features

### Dynamic Voice Switching

The set of voices is fixed when a stream starts: one `reference_id`, or, in JavaScript (`fish-audio` 0.5.0), a list of them for a multi-speaker dialogue. The Python SDK (`fish-audio-sdk` 1.8.1) officially supports one id per stream. To speak in a voice outside that set, start a new stream with its `reference_id`. These fragments use `client` from the examples above; `play_audio` and `streamSpeech` stand for your own playback and stream functions; `streamSpeech` returns a promise that resolves when its audio has finished playing, so each turn waits for the one before it.

  * Python

  * JavaScript



    
    
    # Start with one voice
    def text1():
        yield "Hello from voice one."
    
    # Public voices from the Voice Library; replace them with your own voice ids
    audio1 = client.tts.stream_websocket(text1(), reference_id="9a9cf47702da476aa4629e2506d4a857")
    for chunk in audio1:
        play_audio(chunk)
    
    # Switch to another
    def text2():
        yield "And now voice two!"
    
    audio2 = client.tts.stream_websocket(text2(), reference_id="933563129e564b19a115bedd57b7406a")
    for chunk in audio2:
        play_audio(chunk)
    
    
    
    // Fragment: streamSpeech(text, request) stands for your own function that runs
    // one realtime stream, like the example above, and resolves after playback ends.
    // Start with one voice
    // Public voices from the Voice Library; replace them with your own voice ids
    const request1 = { reference_id: "9a9cf47702da476aa4629e2506d4a857" };
    await streamSpeech("Hello from voice one.", request1);
    
    // Switch to another
    const request2 = { reference_id: "933563129e564b19a115bedd57b7406a" };
    await streamSpeech("And now voice two!", request2);
    

### Emotion Injection

Add emotions dynamically:

  * Python

  * JavaScript



    
    
    def emotional_speech(text, emotion):
        emotional_text = f"[{emotion}] {text}"
        stream_speech(emotional_text)
    
    
    
    function emotionalSpeech(text, emotion) {
      const emotionalText = `[${emotion}] ${text}`;
      streamSpeech(emotionalText);
    }
    

### Speed Control

Adjust speaking speed:

  * Python

  * JavaScript



    
    
    from fishaudio.types import Prosody
    
    # Use speed and volume with stream_websocket
    audio_stream = client.tts.stream_websocket(
        text_chunks(),
        speed=1.5  # 1.5x speed
    )
    # Note: For full prosody control including volume, use TTSConfig
    
    
    
    const request = {
      text: "",
      prosody: {
        speed: 1.5, // 1.5x speed
        volume: 0,  // Normal volume
      },
    };
    

## Performance Tips

  1. **Pre-load voices** for instant start
  2. **Use connection pooling** for multiple streams
  3. **Monitor latency** and adjust settings
  4. **Cache common phrases** for instant playback



## Get Support

Need help with streaming?

  * **Discord Community:** [Join our Discord](https://discord.gg/fish-audio)
  * **Email Support:** [support@fish.audio](mailto:support@fish.audio)
  * **Status Page:** [status.fish.audio](https://status.fish.audio)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/best-practices/real-time-streaming.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/best-practices/real-time-streaming)

[Emotion & Expression Control](https://docs.fish.audio/developer-guide/best-practices/emotion-control)[Going to Production](https://docs.fish.audio/developer-guide/best-practices/going-to-production)
