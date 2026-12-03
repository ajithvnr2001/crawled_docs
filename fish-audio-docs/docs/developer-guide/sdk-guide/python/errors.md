---
url: https://docs.fish.audio/developer-guide/sdk-guide/python/errors/
title: Errors & Retries - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-03T09:16:16.481838+00:00
---

# Errors & Retries - Fish Audio

> Source: https://docs.fish.audio/developer-guide/sdk-guide/python/errors/

## On this page

Back to top

  * Prerequisites
  * Exception hierarchy
  * Handling errors
  * Retries
  * Timeouts
  * Related



Set Up the SDK

# Errors & Retries

Copy pageCopy page

Exception types, retry strategy, and timeouts in the Fish Audio Python SDK

Copy pageCopy page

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

## Exception hierarchy

Every SDK error inherits from [`FishAudioError`](https://docs.fish.audio/api-reference/sdk/python/exceptions#fishaudioerror-objects). HTTP failures raise [`APIError`](https://docs.fish.audio/api-reference/sdk/python/exceptions#apierror-objects) or one of its subclasses, which expose `.status`, `.message`, and `.body`.

Exception| Raised when| Notes  
---|---|---  
`AuthenticationError`| `401`| Missing or invalid API key  
`PermissionError`| `403`| Key lacks permission for the resource  
`NotFoundError`| `404`| Voice model id not found, for example in `client.voices.get()`  
`RateLimitError`| `429`| Rate limit / quota exceeded  
`ServerError`| `5xx`| Transient server-side failure  
`APIError`| any other non-2xx| Base for the above; e.g. `status == 400` for an invalid text-to-speech parameter or an unknown `reference_id`, `422` for an invalid query parameter such as `voices.list(page_size=0)`  
`WebSocketError`| realtime stream failed mid-session| Reconnect rather than retrying the same socket  
`ASRRealtimeError`| a realtime speech-to-text session ended with an error| Subclass of `WebSocketError`; carries `.error_type`, `.code`, `.request_id`, and `.close_code`, each `None` when not sent  
`DependencyError`| a required system tool is missing (e.g. ffmpeg for `play()`)| Carries `.dependency` and `.install_command`  
  
Invalid input fails in one of two places. Values the SDK checks itself, such as `TTSConfig(format="bad")` or `TTSConfig(chunk_length=99)`, raise pydantic’s `ValidationError` before any request is sent; it is not a `FishAudioError`. Values the SDK passes on, such as `format="bad"` given straight to `tts.convert()`, are checked by the API and come back as an `APIError`: `400` from text to speech (also for a `reference_id` that doesn’t exist), `422` for an invalid query parameter such as `voices.list(page_size=0)`. Catch `APIError`, not `fishaudio.exceptions.ValidationError` (none is raised at runtime).

## Handling errors

Install the Python SDK first: `pip install fish-audio-sdk`.

Synchronous

Asynchronous
    
    
    from fishaudio import FishAudio
    from fishaudio.exceptions import (
        AuthenticationError,
        RateLimitError,
        NotFoundError,
        APIError,
        FishAudioError,
    )
    
    client = FishAudio()
    
    try:
        audio = client.tts.convert(text="Hello!", reference_id="maybe-missing", model="s3-pro")
    except AuthenticationError:
        print("Invalid API key")
    except RateLimitError:
        print("Rate limited: back off and retry")
    except NotFoundError:
        print("Not found")  # 404, e.g. client.voices.get() with an unknown id
    except APIError as e:
        print(f"API error {e.status}: {e.message}")  # 400: invalid parameters or unknown reference_id
    except FishAudioError as e:
        print(f"SDK error: {e}")  # e.g. WebSocketError, DependencyError
    
    
    
    import asyncio
    from fishaudio import AsyncFishAudio
    from fishaudio.exceptions import RateLimitError, APIError, FishAudioError
    
    async def main():
        async with AsyncFishAudio() as client:
            try:
                audio = await client.tts.convert(text="Hello!", model="s3-pro")
            except RateLimitError:
                print("Rate limited: back off and retry")
            except APIError as e:
                print(f"API error {e.status}: {e.message}")
            except FishAudioError as e:
                print(f"SDK error: {e}")
    
    asyncio.run(main())
    

## Retries

The Python client does **not** retry automatically. Add your own backoff where it matters, typically around `RateLimitError` and `ServerError`:
    
    
    import time
    from fishaudio import FishAudio
    from fishaudio.exceptions import RateLimitError, ServerError
    
    client = FishAudio()
    
    def convert_with_retry(text: str, max_retries: int = 3) -> bytes:
        for attempt in range(max_retries):
            try:
                return client.tts.convert(text=text, model="s3-pro")
            except (RateLimitError, ServerError):
                if attempt == max_retries - 1:
                    raise
                time.sleep(2 ** attempt)  # exponential backoff
        raise RuntimeError("unreachable")
    

`RequestOptions` accepts a `max_retries` field, but the current client does not act on it. Use an explicit loop like the one above.

## Timeouts

The request timeout is set on the client (seconds; default `240`):
    
    
    from fishaudio import FishAudio
    
    client = FishAudio(timeout=30.0)
    

Override headers or timeout for a single request with `request_options`:
    
    
    from fishaudio.core.request_options import RequestOptions
    
    audio = client.tts.convert(
        text="Hello!",
        model="s3-pro",
        request_options=RequestOptions(timeout=15.0, additional_headers={"X-Trace": "abc"}),
    )
    

If you inject your own `httpx_client`, the client-level `timeout` and `base_url` are **not** applied to it. Configure those on the client you pass in. The SDK still adds the `Authorization` header to every request.

## Related

  * [Exceptions API reference](https://docs.fish.audio/api-reference/sdk/python/exceptions)
  * [Real-time WebSocket](https://docs.fish.audio/features/text-to-speech/realtime): `WebSocketError` handling



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/sdk-guide/python/errors.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/sdk-guide/python/errors)

[Authentication](https://docs.fish.audio/developer-guide/sdk-guide/python/authentication)[Stream TTS to a file](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/streaming-to-file)
