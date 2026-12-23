---
url: https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech-stream-with-timestamps/
title: Text to Speech Stream with Timestamps - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:47.850765+00:00
---

# Text to Speech Stream with Timestamps - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech-stream-with-timestamps/

cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    # Prints the events as they arrive.
    curl --fail --no-buffer --request POST \
      https://api.fish.audio/v1/tts/stream/with-timestamp \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: s3-pro" \
      --data '{
        "text": "Hello! Welcome to Fish Audio.",
        "reference_id": "933563129e564b19a115bedd57b7406a",
        "format": "opus"
      }'
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    result = client.tts.stream_with_timestamps(
        text="Hello! Welcome to Fish Audio.",
        reference_id="933563129e564b19a115bedd57b7406a",
        model="s3-pro",
        format="opus",
    ).collect()
    Path("speech.opus").write_bytes(result.audio)
    # Times are on the complete audio's timeline.
    for segment in result.segments:
        print(f"{segment.start:.2f}-{segment.end:.2f} s  {segment.text}")
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Alignment = {
      segments: { text: string; start: number; end: number }[];
    };
    type StreamEvent = {
      audio_base64: string;
      alignment: Alignment | null;
      chunk_seq: number;
      chunk_audio_offset_sec: number;
    };
    
    // The SDK has no method for this endpoint yet; client.request() sends it
    // and returns the whole event stream once it has ended.
    // Sarah is a public voice from the Voice Library.
    const { body } = await client
      .request(
        "POST",
        "/v1/tts/stream/with-timestamp",
        {
          body: {
            text: "Hello! Welcome to Fish Audio.",
            reference_id: "933563129e564b19a115bedd57b7406a",
            format: "opus",
          },
        },
        { headers: { model: "s3-pro" } }
      )
      .withRawResponse();
    
    const audio: Buffer[] = [];
    // The latest alignment of each text chunk replaces the one before.
    const latest = new Map<number, StreamEvent>();
    const text = new TextDecoder().decode(body).replace(/\r\n/g, "\n");
    for (const frame of text.split("\n\n")) {
      let name = "message";
      let data = "";
      for (const line of frame.split("\n")) {
        if (line.startsWith("event:")) name = line.slice(6).trim();
        if (line.startsWith("data:")) data += line.slice(5).trimStart();
      }
      if (name === "error") throw new Error(`Stream failed: ${data}`);
      if (name !== "message" || data === "") continue;
      const event: StreamEvent = JSON.parse(data);
      audio.push(Buffer.from(event.audio_base64, "base64"));
      if (event.alignment !== null) latest.set(event.chunk_seq, event);
    }
    await writeFile("speech.opus", Buffer.concat(audio));
    for (const event of latest.values()) {
      const offset = event.chunk_audio_offset_sec;
      for (const s of event.alignment!.segments) {
        const start = (s.start + offset).toFixed(2);
        const end = (s.end + offset).toFixed(2);
        console.log(`${start}-${end} s  ${s.text}`);
      }
    }
    
    
    
    package main
    
    import (
    	"bytes"
    	"context"
    	"encoding/base64"
    	"encoding/json"
    	"fmt"
    	"log"
    	"os"
    	"strings"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    type streamEvent struct {
    	AudioBase64 string `json:"audio_base64"`
    	Alignment   *struct {
    		Segments []struct {
    			Text  string  `json:"text"`
    			Start float64 `json:"start"`
    			End   float64 `json:"end"`
    		} `json:"segments"`
    	} `json:"alignment"`
    	ChunkSeq            int     `json:"chunk_seq"`
    	ChunkAudioOffsetSec float64 `json:"chunk_audio_offset_sec"`
    }
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for this endpoint yet; client.Request sends it
    	// and returns the whole event stream once it has ended.
    	// Sarah is a public voice from the Voice Library.
    	resp, err := client.Request(ctx, "POST", "/v1/tts/stream/with-timestamp", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"text":         "Hello! Welcome to Fish Audio.",
    			"reference_id": "933563129e564b19a115bedd57b7406a",
    			"format":       "opus",
    		},
    	}, fishaudio.RequestOptions{AdditionalHeaders: map[string]string{"model": "s3-pro"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	var audio bytes.Buffer
    	// The latest alignment of each text chunk replaces the one before.
    	latest := map[int]streamEvent{}
    	order := []int{}
    	text := strings.ReplaceAll(string(resp.Body), "\r\n", "\n")
    	for _, frame := range strings.Split(text, "\n\n") {
    		name, data := "message", ""
    		for _, line := range strings.Split(frame, "\n") {
    			if v, ok := strings.CutPrefix(line, "event:"); ok {
    				name = strings.TrimSpace(v)
    			}
    			if v, ok := strings.CutPrefix(line, "data:"); ok {
    				data += strings.TrimLeft(v, " ")
    			}
    		}
    		if name == "error" {
    			log.Fatalf("stream failed: %s", data)
    		}
    		if name != "message" || data == "" {
    			continue
    		}
    		var event streamEvent
    		if err := json.Unmarshal([]byte(data), &event); err != nil {
    			log.Fatal(err)
    		}
    		chunk, err := base64.StdEncoding.DecodeString(event.AudioBase64)
    		if err != nil {
    			log.Fatal(err)
    		}
    		audio.Write(chunk)
    		if event.Alignment != nil {
    			if _, seen := latest[event.ChunkSeq]; !seen {
    				order = append(order, event.ChunkSeq)
    			}
    			latest[event.ChunkSeq] = event
    		}
    	}
    	if err := os.WriteFile("speech.opus", audio.Bytes(), 0o644); err != nil {
    		log.Fatal(err)
    	}
    	for _, seq := range order {
    		event := latest[seq]
    		for _, s := range event.Alignment.Segments {
    			start := s.Start + event.ChunkAudioOffsetSec
    			end := s.End + event.ChunkAudioOffsetSec
    			fmt.Printf("%.2f-%.2f s  %s\n", start, end, s.Text)
    		}
    	}
    }
    

200

400 Unknown reference_id

400 Missing text

401
    
    
    event: message
    data: {"audio_base64":"T2dnUwAEgOcBAAAAAADT3CPj…","content":"Hello! Welcome to Fish Audio.","alignment":{"segments":[{"text":"Hello","start":0.0,"end":0.48},{"text":"Welcome","start":0.8,"end":1.28},{"text":"to","start":1.28,"end":1.36},{"text":"Fish","start":1.36,"end":1.76},{"text":"Audio","start":1.76,"end":2.4}],"audio_duration":2.6006349206349206},"chunk_seq":0,"chunk_audio_offset_sec":0.0}
    
    
    
    {
      "message": "Reference not found",
      "status": 400
    }
    
    
    
    {
      "message": "Failed to parse json request body: missing field `text` at line 1 column 51",
      "status": 400
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid Token"
    }
    

TTS (v1)

# Text to Speech Stream with Timestamps

Copy pageCopy page

Stream generated speech with timestamp alignment snapshots

Copy pageCopy page

POST

/

v1

/

tts

/

stream

/

with-timestamp

Try it

cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    # Prints the events as they arrive.
    curl --fail --no-buffer --request POST \
      https://api.fish.audio/v1/tts/stream/with-timestamp \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: s3-pro" \
      --data '{
        "text": "Hello! Welcome to Fish Audio.",
        "reference_id": "933563129e564b19a115bedd57b7406a",
        "format": "opus"
      }'
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    result = client.tts.stream_with_timestamps(
        text="Hello! Welcome to Fish Audio.",
        reference_id="933563129e564b19a115bedd57b7406a",
        model="s3-pro",
        format="opus",
    ).collect()
    Path("speech.opus").write_bytes(result.audio)
    # Times are on the complete audio's timeline.
    for segment in result.segments:
        print(f"{segment.start:.2f}-{segment.end:.2f} s  {segment.text}")
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Alignment = {
      segments: { text: string; start: number; end: number }[];
    };
    type StreamEvent = {
      audio_base64: string;
      alignment: Alignment | null;
      chunk_seq: number;
      chunk_audio_offset_sec: number;
    };
    
    // The SDK has no method for this endpoint yet; client.request() sends it
    // and returns the whole event stream once it has ended.
    // Sarah is a public voice from the Voice Library.
    const { body } = await client
      .request(
        "POST",
        "/v1/tts/stream/with-timestamp",
        {
          body: {
            text: "Hello! Welcome to Fish Audio.",
            reference_id: "933563129e564b19a115bedd57b7406a",
            format: "opus",
          },
        },
        { headers: { model: "s3-pro" } }
      )
      .withRawResponse();
    
    const audio: Buffer[] = [];
    // The latest alignment of each text chunk replaces the one before.
    const latest = new Map<number, StreamEvent>();
    const text = new TextDecoder().decode(body).replace(/\r\n/g, "\n");
    for (const frame of text.split("\n\n")) {
      let name = "message";
      let data = "";
      for (const line of frame.split("\n")) {
        if (line.startsWith("event:")) name = line.slice(6).trim();
        if (line.startsWith("data:")) data += line.slice(5).trimStart();
      }
      if (name === "error") throw new Error(`Stream failed: ${data}`);
      if (name !== "message" || data === "") continue;
      const event: StreamEvent = JSON.parse(data);
      audio.push(Buffer.from(event.audio_base64, "base64"));
      if (event.alignment !== null) latest.set(event.chunk_seq, event);
    }
    await writeFile("speech.opus", Buffer.concat(audio));
    for (const event of latest.values()) {
      const offset = event.chunk_audio_offset_sec;
      for (const s of event.alignment!.segments) {
        const start = (s.start + offset).toFixed(2);
        const end = (s.end + offset).toFixed(2);
        console.log(`${start}-${end} s  ${s.text}`);
      }
    }
    
    
    
    package main
    
    import (
    	"bytes"
    	"context"
    	"encoding/base64"
    	"encoding/json"
    	"fmt"
    	"log"
    	"os"
    	"strings"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    type streamEvent struct {
    	AudioBase64 string `json:"audio_base64"`
    	Alignment   *struct {
    		Segments []struct {
    			Text  string  `json:"text"`
    			Start float64 `json:"start"`
    			End   float64 `json:"end"`
    		} `json:"segments"`
    	} `json:"alignment"`
    	ChunkSeq            int     `json:"chunk_seq"`
    	ChunkAudioOffsetSec float64 `json:"chunk_audio_offset_sec"`
    }
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for this endpoint yet; client.Request sends it
    	// and returns the whole event stream once it has ended.
    	// Sarah is a public voice from the Voice Library.
    	resp, err := client.Request(ctx, "POST", "/v1/tts/stream/with-timestamp", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"text":         "Hello! Welcome to Fish Audio.",
    			"reference_id": "933563129e564b19a115bedd57b7406a",
    			"format":       "opus",
    		},
    	}, fishaudio.RequestOptions{AdditionalHeaders: map[string]string{"model": "s3-pro"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	var audio bytes.Buffer
    	// The latest alignment of each text chunk replaces the one before.
    	latest := map[int]streamEvent{}
    	order := []int{}
    	text := strings.ReplaceAll(string(resp.Body), "\r\n", "\n")
    	for _, frame := range strings.Split(text, "\n\n") {
    		name, data := "message", ""
    		for _, line := range strings.Split(frame, "\n") {
    			if v, ok := strings.CutPrefix(line, "event:"); ok {
    				name = strings.TrimSpace(v)
    			}
    			if v, ok := strings.CutPrefix(line, "data:"); ok {
    				data += strings.TrimLeft(v, " ")
    			}
    		}
    		if name == "error" {
    			log.Fatalf("stream failed: %s", data)
    		}
    		if name != "message" || data == "" {
    			continue
    		}
    		var event streamEvent
    		if err := json.Unmarshal([]byte(data), &event); err != nil {
    			log.Fatal(err)
    		}
    		chunk, err := base64.StdEncoding.DecodeString(event.AudioBase64)
    		if err != nil {
    			log.Fatal(err)
    		}
    		audio.Write(chunk)
    		if event.Alignment != nil {
    			if _, seen := latest[event.ChunkSeq]; !seen {
    				order = append(order, event.ChunkSeq)
    			}
    			latest[event.ChunkSeq] = event
    		}
    	}
    	if err := os.WriteFile("speech.opus", audio.Bytes(), 0o644); err != nil {
    		log.Fatal(err)
    	}
    	for _, seq := range order {
    		event := latest[seq]
    		for _, s := range event.Alignment.Segments {
    			start := s.Start + event.ChunkAudioOffsetSec
    			end := s.End + event.ChunkAudioOffsetSec
    			fmt.Printf("%.2f-%.2f s  %s\n", start, end, s.Text)
    		}
    	}
    }
    

200

400 Unknown reference_id

400 Missing text

401
    
    
    event: message
    data: {"audio_base64":"T2dnUwAEgOcBAAAAAADT3CPj…","content":"Hello! Welcome to Fish Audio.","alignment":{"segments":[{"text":"Hello","start":0.0,"end":0.48},{"text":"Welcome","start":0.8,"end":1.28},{"text":"to","start":1.28,"end":1.36},{"text":"Fish","start":1.36,"end":1.76},{"text":"Audio","start":1.76,"end":2.4}],"audio_duration":2.6006349206349206},"chunk_seq":0,"chunk_audio_offset_sec":0.0}
    
    
    
    {
      "message": "Reference not found",
      "status": 400
    }
    
    
    
    {
      "message": "Failed to parse json request body: missing field `text` at line 1 column 51",
      "status": 400
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid Token"
    }
    

This endpoint returns `text/event-stream`. Each SSE `message` event contains one JSON payload with a base64-encoded audio chunk.

Use this endpoint when you need both progressive audio delivery and text-to-audio alignment data, such as karaoke-style highlighting, word or phrase progress indicators, captions synchronized to generated speech, or timeline editing.

The Python SDK (`fish-audio-sdk` 1.6.0 or later) parses this stream for you: `client.tts.convert_with_timestamps()` and `client.tts.stream_with_timestamps()` return the audio with every segment already on the complete audio timeline. See [Word timestamps](https://docs.fish.audio/features/text-to-speech#word-timestamps).

## How the Stream Works

The response is a Server-Sent Events stream. Every event includes:

Field| Type| Description  
---|---|---  
`audio_base64`| `string`| One base64-encoded audio chunk. Concatenate all chunks in arrival order to reconstruct the complete audio.  
`content`| `string`| Text content described by this event’s latest alignment snapshot. Long input can be split into multiple content chunks.  
`alignment`| `object | null`| Latest cumulative timestamp snapshot for `chunk_seq`. When present, replace the previous snapshot for that `chunk_seq`; do not append segments.  
`chunk_seq`| `integer`| Sequence number of the text chunk described by `alignment`. Bucket alignment snapshots by this value.  
`chunk_audio_offset_sec`| `number`| Absolute start time of this text chunk within the full audio, in seconds. Add this to segment-local `start` and `end` values for a global audio timeline.  
  
`audio_base64` is the transport stream. `alignment` is a metadata snapshot for `chunk_seq`. They are delivered together in the same SSE event, but the alignment is not a per-audio-packet delta. When `latency` is set to `balanced`, long input can be split into several text chunks. A chunk may produce multiple non-null alignment snapshots as more audio is rendered. Each newer snapshot supersedes the previous snapshot for the same `chunk_seq`.

Store alignments in a map keyed by `chunk_seq`. On every non-null `alignment`, replace the stored value for that key. Do not collect every non-null alignment as a separate final result.

## Alignment Shape

Each non-null `alignment` contains the current cumulative timing segments for a single text chunk:
    
    
    {
      "audio_base64": "SUQzBAAAAAAA...",
      "content": "Hello world",
      "chunk_seq": 0,
      "chunk_audio_offset_sec": 0.0,
      "alignment": {
        "audio_duration": 0.86,
        "segments": [
          {
            "text": "Hello",
            "start": 0,
            "end": 0.42
          },
          {
            "text": "world",
            "start": 0.42,
            "end": 0.86
          }
        ]
      }
    }
    

`start` and `end` are measured in seconds from the start of that text chunk’s generated audio. Add `chunk_audio_offset_sec` to get timestamps on the complete audio timeline. `alignment` can be `null` before the first snapshot is available or when alignment is unavailable. After a snapshot exists, later audio events may repeat the latest snapshot so clients can continue using a simple latest-wins update model.

## Minimal Request
    
    
    curl --no-buffer --request POST \
      --url https://api.fish.audio/v1/tts/stream/with-timestamp \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header 'Content-Type: application/json' \
      --header 'model: s3-pro' \
      --data '{
        "text": "Hello! Welcome to Fish Audio.",
        "reference_id": "933563129e564b19a115bedd57b7406a",
        "format": "opus",
        "latency": "balanced"
      }'
    

## Parsing the Stream

The stream payload uses standard SSE framing. Parse each `data:` line as JSON, append every decoded `audio_base64` chunk to your audio buffer, and replace the latest alignment snapshot for `chunk_seq` whenever `alignment` is non-null.

  * Python

  * Node.js



    
    
    import base64
    import json
    import os
    
    import requests
    
    response = requests.post(
        "https://api.fish.audio/v1/tts/stream/with-timestamp",
        headers={
            "Authorization": f"Bearer {os.environ['FISH_API_KEY']}",
            "Content-Type": "application/json",
            "model": "s3-pro",
        },
        json={
            "text": "Hello! Welcome to Fish Audio.",
            "reference_id": "933563129e564b19a115bedd57b7406a",
            "format": "opus",
            "latency": "balanced",
        },
        stream=True,
    )
    
    audio_chunks = []
    alignment_by_chunk = {}
    
    for line in response.iter_lines(decode_unicode=True):
        if not line or not line.startswith("data: "):
            continue
    
        event = json.loads(line.removeprefix("data: "))
        audio_chunks.append(base64.b64decode(event["audio_base64"]))
    
        if event["alignment"] is not None:
            alignment_by_chunk[event["chunk_seq"]] = {
                "content": event["content"],
                "offset": event["chunk_audio_offset_sec"],
                "alignment": event["alignment"],
            }
    
    audio = b"".join(audio_chunks)
    
    
    
    const response = await fetch(
      "https://api.fish.audio/v1/tts/stream/with-timestamp",
      {
        method: "POST",
        headers: {
          Authorization: `Bearer ${process.env.FISH_API_KEY}`,
          "Content-Type": "application/json",
          model: "s3-pro",
        },
        body: JSON.stringify({
          text: "Hello! Welcome to Fish Audio.",
          reference_id: "933563129e564b19a115bedd57b7406a",
          format: "opus",
          latency: "balanced",
        }),
      }
    );
    
    const audioChunks = [];
    const alignmentByChunk = new Map();
    const decoder = new TextDecoder();
    let buffer = "";
    
    for await (const chunk of response.body) {
      buffer += decoder.decode(chunk, { stream: true });
      const events = buffer.split("\n\n");
      buffer = events.pop() ?? "";
    
      for (const eventText of events) {
        const dataLine = eventText
          .split("\n")
          .find((line) => line.startsWith("data: "));
    
        if (!dataLine) continue;
    
        const event = JSON.parse(dataLine.slice(6));
        audioChunks.push(Buffer.from(event.audio_base64, "base64"));
    
        if (event.alignment !== null) {
          alignmentByChunk.set(event.chunk_seq, {
            content: event.content,
            offset: event.chunk_audio_offset_sec,
            alignment: event.alignment,
          });
        }
      }
    }
    
    const audio = Buffer.concat(audioChunks);
    

## Handling Split Content Chunks

Long input can produce multiple text chunks. Treat audio and alignment as two related streams:

  1. Append every decoded `audio_base64` chunk in event order. Do this even when `alignment` is `null`.
  2. For non-null `alignment`, replace the stored snapshot for `chunk_seq`.
  3. Convert each snapshot’s local segment times into global times by adding `chunk_audio_offset_sec`.



`audio_base64` chunks are transport chunks, not sentence or word boundaries. Do not try to align each audio chunk individually. Use `alignment.segments` plus `chunk_audio_offset_sec` for text timing.

For example, if an event has `chunk_audio_offset_sec: 16.24`, add `16.24` seconds to every segment in that event’s `alignment` before rendering it on the complete audio timeline.

  * Python

  * Node.js



    
    
    def build_global_timeline(alignment_by_chunk):
        timeline = []
    
        for chunk_seq, item in sorted(alignment_by_chunk.items()):
            offset_seconds = item["offset"]
            alignment = item["alignment"]
    
            for segment in alignment["segments"]:
                timeline.append({
                    "text": segment["text"],
                    "start": segment["start"] + offset_seconds,
                    "end": segment["end"] + offset_seconds,
                    "chunk_seq": chunk_seq,
                })
    
        return timeline
    
    
    
    function buildGlobalTimeline(alignmentByChunk) {
      const timeline = [];
    
      for (const [chunkSeq, item] of [...alignmentByChunk.entries()].sort(
        ([a], [b]) => a - b
      )) {
        for (const segment of item.alignment.segments) {
          timeline.push({
            text: segment.text,
            start: segment.start + item.offset,
            end: segment.end + item.offset,
            chunk_seq: chunkSeq,
          });
        }
      }
    
      return timeline;
    }
    

## Format Guidance

For timestamped streaming, we recommend `opus` with the default 48 kHz sample rate when your client supports it. Opus is designed for streaming and gives the best balance of quality, latency, and bandwidth for this endpoint. `wav` and `pcm` avoid lossy codec artifacts and are straightforward to align, but they produce much larger payloads. Use them when you need uncompressed audio, direct sample-level processing, or a playback pipeline that already expects raw audio.

Use `mp3` only when broad playback compatibility is more important than the cleanest streaming boundaries. MP3 encoding uses overlapping audio windows, so its encoded chunks may not line up as neatly with timestamp snapshot updates as Opus.

This endpoint accepts the same TTS request fields as the [Text to Speech API](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech), including `reference_id`, `references`, `prosody`, `temperature`, `top_p`, `chunk_length`, `format`, and `latency`.

cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    # Prints the events as they arrive.
    curl --fail --no-buffer --request POST \
      https://api.fish.audio/v1/tts/stream/with-timestamp \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: s3-pro" \
      --data '{
        "text": "Hello! Welcome to Fish Audio.",
        "reference_id": "933563129e564b19a115bedd57b7406a",
        "format": "opus"
      }'
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    result = client.tts.stream_with_timestamps(
        text="Hello! Welcome to Fish Audio.",
        reference_id="933563129e564b19a115bedd57b7406a",
        model="s3-pro",
        format="opus",
    ).collect()
    Path("speech.opus").write_bytes(result.audio)
    # Times are on the complete audio's timeline.
    for segment in result.segments:
        print(f"{segment.start:.2f}-{segment.end:.2f} s  {segment.text}")
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Alignment = {
      segments: { text: string; start: number; end: number }[];
    };
    type StreamEvent = {
      audio_base64: string;
      alignment: Alignment | null;
      chunk_seq: number;
      chunk_audio_offset_sec: number;
    };
    
    // The SDK has no method for this endpoint yet; client.request() sends it
    // and returns the whole event stream once it has ended.
    // Sarah is a public voice from the Voice Library.
    const { body } = await client
      .request(
        "POST",
        "/v1/tts/stream/with-timestamp",
        {
          body: {
            text: "Hello! Welcome to Fish Audio.",
            reference_id: "933563129e564b19a115bedd57b7406a",
            format: "opus",
          },
        },
        { headers: { model: "s3-pro" } }
      )
      .withRawResponse();
    
    const audio: Buffer[] = [];
    // The latest alignment of each text chunk replaces the one before.
    const latest = new Map<number, StreamEvent>();
    const text = new TextDecoder().decode(body).replace(/\r\n/g, "\n");
    for (const frame of text.split("\n\n")) {
      let name = "message";
      let data = "";
      for (const line of frame.split("\n")) {
        if (line.startsWith("event:")) name = line.slice(6).trim();
        if (line.startsWith("data:")) data += line.slice(5).trimStart();
      }
      if (name === "error") throw new Error(`Stream failed: ${data}`);
      if (name !== "message" || data === "") continue;
      const event: StreamEvent = JSON.parse(data);
      audio.push(Buffer.from(event.audio_base64, "base64"));
      if (event.alignment !== null) latest.set(event.chunk_seq, event);
    }
    await writeFile("speech.opus", Buffer.concat(audio));
    for (const event of latest.values()) {
      const offset = event.chunk_audio_offset_sec;
      for (const s of event.alignment!.segments) {
        const start = (s.start + offset).toFixed(2);
        const end = (s.end + offset).toFixed(2);
        console.log(`${start}-${end} s  ${s.text}`);
      }
    }
    
    
    
    package main
    
    import (
    	"bytes"
    	"context"
    	"encoding/base64"
    	"encoding/json"
    	"fmt"
    	"log"
    	"os"
    	"strings"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    type streamEvent struct {
    	AudioBase64 string `json:"audio_base64"`
    	Alignment   *struct {
    		Segments []struct {
    			Text  string  `json:"text"`
    			Start float64 `json:"start"`
    			End   float64 `json:"end"`
    		} `json:"segments"`
    	} `json:"alignment"`
    	ChunkSeq            int     `json:"chunk_seq"`
    	ChunkAudioOffsetSec float64 `json:"chunk_audio_offset_sec"`
    }
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for this endpoint yet; client.Request sends it
    	// and returns the whole event stream once it has ended.
    	// Sarah is a public voice from the Voice Library.
    	resp, err := client.Request(ctx, "POST", "/v1/tts/stream/with-timestamp", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"text":         "Hello! Welcome to Fish Audio.",
    			"reference_id": "933563129e564b19a115bedd57b7406a",
    			"format":       "opus",
    		},
    	}, fishaudio.RequestOptions{AdditionalHeaders: map[string]string{"model": "s3-pro"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    
    	var audio bytes.Buffer
    	// The latest alignment of each text chunk replaces the one before.
    	latest := map[int]streamEvent{}
    	order := []int{}
    	text := strings.ReplaceAll(string(resp.Body), "\r\n", "\n")
    	for _, frame := range strings.Split(text, "\n\n") {
    		name, data := "message", ""
    		for _, line := range strings.Split(frame, "\n") {
    			if v, ok := strings.CutPrefix(line, "event:"); ok {
    				name = strings.TrimSpace(v)
    			}
    			if v, ok := strings.CutPrefix(line, "data:"); ok {
    				data += strings.TrimLeft(v, " ")
    			}
    		}
    		if name == "error" {
    			log.Fatalf("stream failed: %s", data)
    		}
    		if name != "message" || data == "" {
    			continue
    		}
    		var event streamEvent
    		if err := json.Unmarshal([]byte(data), &event); err != nil {
    			log.Fatal(err)
    		}
    		chunk, err := base64.StdEncoding.DecodeString(event.AudioBase64)
    		if err != nil {
    			log.Fatal(err)
    		}
    		audio.Write(chunk)
    		if event.Alignment != nil {
    			if _, seen := latest[event.ChunkSeq]; !seen {
    				order = append(order, event.ChunkSeq)
    			}
    			latest[event.ChunkSeq] = event
    		}
    	}
    	if err := os.WriteFile("speech.opus", audio.Bytes(), 0o644); err != nil {
    		log.Fatal(err)
    	}
    	for _, seq := range order {
    		event := latest[seq]
    		for _, s := range event.Alignment.Segments {
    			start := s.Start + event.ChunkAudioOffsetSec
    			end := s.End + event.ChunkAudioOffsetSec
    			fmt.Printf("%.2f-%.2f s  %s\n", start, end, s.Text)
    		}
    	}
    }
    

200

400 Unknown reference_id

400 Missing text

401
    
    
    event: message
    data: {"audio_base64":"T2dnUwAEgOcBAAAAAADT3CPj…","content":"Hello! Welcome to Fish Audio.","alignment":{"segments":[{"text":"Hello","start":0.0,"end":0.48},{"text":"Welcome","start":0.8,"end":1.28},{"text":"to","start":1.28,"end":1.36},{"text":"Fish","start":1.36,"end":1.76},{"text":"Audio","start":1.76,"end":2.4}],"audio_duration":2.6006349206349206},"chunk_seq":0,"chunk_audio_offset_sec":0.0}
    
    
    
    {
      "message": "Reference not found",
      "status": 400
    }
    
    
    
    {
      "message": "Failed to parse json request body: missing field `text` at line 1 column 51",
      "status": 400
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid Token"
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Headers

model

enum<string>

default:s3-pro

Specify which TTS model to use. Use `s3-pro-free` for the free developer tier. If omitted or set to an unrecognized value, the request falls back to `s3-pro`.

Available options: 

`s1`, 

`s2-pro`, 

`s2.1-pro`, 

`s2.1-pro-free`, 

`drama-3`, 

`s3-pro`, 

`s3-pro-free`

#### Body

application/jsonapplication/msgpackapplication/jsonapplication/msgpack

Request body for streaming text-to-speech synthesis with timestamp alignment. The request fields match the standard TTS endpoint, but the response is delivered as a Server-Sent Events stream. Each SSE payload includes an audio chunk and, when available, the latest cumulative alignment snapshot for a `chunk_seq`. Clients should concatenate `audio_base64` chunks in arrival order and replace the stored alignment for each `chunk_seq` whenever a newer snapshot is received.

text

string

required

Text to convert to speech.

temperature

number

default:0.7

Controls expressiveness. Higher is more varied, lower is more consistent.

Required range: `0 <= x <= 1`

top_p

number

default:0.7

Controls diversity via nucleus sampling.

Required range: `0 <= x <= 1`

references

ReferenceAudio · object[]ReferenceAudio · object[][]ReferenceAudio · object[]ReferenceAudio · object[][]

Single speaker: array of reference audio samples

Show child attributes

reference_id

stringstring[]stringstring[]

Single speaker: voice model ID string

prosody

ProsodyControl · object | null

Speed and volume adjustments for the output.

Show child attributes

chunk_length

integer

default:300

Text segment size for processing.

Required range: `100 <= x <= 300`

normalize

boolean

default:true

Rewrites numbers, dates, units and symbols as spoken words before synthesis, improving stability. Uses `language` when it is set and otherwise detects the language of each text chunk.

language

string | null

BCP-47 language tag of the text, for example `en`, `es-MX` or `zh-CN`. Case-insensitive, and `_` is read as `-`. Used only by text normalization (how numbers, dates, units and symbols are spelled out before synthesis) and by word-timestamp alignment. It is not passed to the speech model and does not change the voice, accent or audio quality; a wrong tag only changes how those tokens are spelled out. Omit it, or send `auto` or an empty string, to detect the language per chunk. A tag without dedicated normalization rules skips normalization instead of failing. Without a region, Spanish follows Spain conventions; send `es-MX` for Mexican readings. When `normalize` is false it only affects word timestamps. For text that mixes languages, leave it unset.

Maximum string length: `35`

Pattern: `^[A-Za-z0-9_-]*$`

Example:

`"en"`

format

enum<string>

default:mp3

Output audio format.

Available options: 

`wav`, 

`pcm`, 

`mp3`, 

`opus`

sample_rate

integer | null

Audio sample rate in Hz. When null, uses the format's default (44100 Hz for most formats, 48000 Hz for opus).

mp3_bitrate

enum<integer>

default:128

MP3 bitrate in kbps. Only applies when format is mp3.

Available options: 

`64`, 

`128`, 

`192`

opus_bitrate

enum<integer>

default:-1000

Opus bitrate in bps. -1000 for automatic. Only applies when format is opus.

Available options: 

`-1000`, 

`24000`, 

`32000`, 

`48000`, 

`64000`

latency

enum<string>

default:balanced

Latency-quality trade-off. normal: best quality, balanced: reduced latency, low: lowest latency.

Available options: 

`low`, 

`normal`, 

`balanced`

max_new_tokens

integer

default:1024

Maximum audio tokens to generate per text chunk.

repetition_penalty

number

default:1.2

Penalty for repeating audio patterns. Values above 1.0 reduce repetition.

min_chunk_length

integer

default:50

Minimum characters before splitting into a new chunk.

Required range: `0 <= x <= 100`

condition_on_previous_chunks

boolean

default:true

Use previous audio as context for voice consistency.

early_stop_threshold

number

default:1

Early stopping threshold for batch processing.

Required range: `0 <= x <= 1`

features

string[]

Optional request-scoped TTS feature flags forwarded verbatim to the inference backend. Use ["quality-guard"] to enable the quality guard for this synthesis request. Feature availability is determined by the inference backend.

pronunciation_dictionary

PronunciationDictionaryRef · object

Reference to a server-managed pronunciation dictionary. The server resolves contents via the platform pronunciation-dictionaries API and forwards the full merged dictionary to the inference engine, which performs the substitution.

  * PronunciationDictionaryRef · object[]

  * PronunciationDictionaryInline · object[]




Show child attributes

#### Response

200

text/event-stream

Server-Sent Events stream. Each `message` event contains a JSON payload with one base64 audio chunk. Concatenate every `audio_base64` chunk in arrival order to reconstruct the complete audio. `alignment` is the latest cumulative timestamp snapshot for `chunk_seq`; clients should replace the previous snapshot for that chunk instead of appending segments. `chunk_audio_offset_sec` can be added to segment times to derive absolute timestamps in the full audio.

One Server-Sent Events message payload for streaming TTS with timestamps. Each event contains one audio chunk. Concatenate all `audio_base64` chunks in arrival order to reconstruct the complete audio. `alignment` is the latest cumulative timestamp snapshot for the reported `chunk_seq`; clients should replace the previous snapshot for that chunk instead of appending segments.

audio_base64

string

required

Base64 encoded audio chunk. Concatenate every chunk in event order to reconstruct the full audio.

content

string

required

Text content described by this event's latest alignment snapshot. Long input may be split into multiple content chunks in one stream.

alignment

TTSTimestampAlignment · object | null

required

Latest cumulative timestamp snapshot for `chunk_seq`. When present, replace the previous alignment for the same `chunk_seq`; do not append segments. Null means no alignment snapshot has been produced yet or alignment is unavailable.

Show child attributes

chunk_seq

integer

required

Sequence number of the text chunk described by `alignment`. Clients should bucket alignment snapshots by this value.

Required range: `x >= 0`

chunk_audio_offset_sec

number

required

Absolute start time of this text chunk within the full audio, in seconds.

Required range: `x >= 0`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/openapi-v1/text-to-speech-stream-with-timestamps.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/openapi-v1/text-to-speech-stream-with-timestamps)

[Text to Speech](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech)[WebSocket TTS Streaming](https://docs.fish.audio/api-reference/endpoint/websocket/tts-live)
