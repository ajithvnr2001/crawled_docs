---
url: https://docs.fish.audio/api-reference/sdk/python/client/
title: Client - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:59:25.674980+00:00
---

# Client - Fish Audio

> Source: https://docs.fish.audio/api-reference/sdk/python/client/

## On this page

Back to top

  * fishaudio.client
  * FishAudio Objects
    * __init__
    * tts
    * asr
    * duplex
    * voices
    * account
    * auth
    * agents
    * request
    * close
  * AsyncFishAudio Objects
    * __init__
    * tts
    * asr
    * duplex
    * voices
    * account
    * auth
    * agents
    * request
    * close



Reference

# Client

Copy pageCopy page

Copy pageCopy page

# fishaudio.client

Main Fish Audio client classes.

## FishAudio Objects
    
    
    class FishAudio()
    

Synchronous Fish Audio API client. **Example** :
    
    
    from fishaudio import FishAudio
    
    client = FishAudio(api_key="your_api_key")
    
    # Generate speech
    audio = client.tts.convert(text="Hello world")
    with open("output.mp3", "wb") as f:
        f.write(audio)
    
    # List voices
    voices = client.voices.list(page_size=20)
    print(f"{len(voices.items)} voices on this page")
    

#### __init__
    
    
    def __init__(*,
                 api_key: Optional[str] = None,
                 base_url: str = "https://api.fish.audio",
                 timeout: float = 240.0,
                 httpx_client: Optional[httpx.Client] = None)
    

Initialize Fish Audio client. **Arguments** :

  * `api_key` \- API key (can also use FISH_API_KEY env var)
  * `base_url` \- API base URL
  * `timeout` \- Seconds to wait for a connection, or for the next bytes of a response
  * `httpx_client` \- Optional custom HTTP client. It keeps its own timeout, and its own base URL if it has one



#### tts
    
    
    @property
    def tts() -> TTSClient
    

Access TTS (text-to-speech) operations.

#### asr
    
    
    @property
    def asr() -> ASRClient
    

Access ASR (speech-to-text) operations.

#### duplex
    
    
    @property
    def duplex() -> DuplexClient
    

Access Duplex API Converse sessions.

#### voices
    
    
    @property
    def voices() -> VoicesClient
    

Access voice management operations.

#### account
    
    
    @property
    def account() -> AccountClient
    

Access account/billing operations.

#### auth
    
    
    @property
    def auth() -> AuthClient
    

Access token operations: one-time tokens for browser and app clients.

#### agents
    
    
    @property
    def agents() -> "AgentsClient"
    

Access voice agent operations.

#### request
    
    
    def request(
            method: str,
            path: str,
            *,
            query: Optional[Mapping[str, Any]] = None,
            body: Any = None,
            form: Optional[Mapping[str, Any]] = None,
            files: Optional[Mapping[str, FileInput]] = None,
            request_options: Optional[RequestOptionsLike] = None
    ) -> httpx.Response
    

Call an endpoint of the API that this version of the SDK has no method for. It is authenticated and raises the same errors as any other call. **Arguments** :

  * `method` \- HTTP method
  * `path` \- Path of the endpoint, such as `/v1/agent/agents`
  * `query` \- Query parameters
  * `body` \- JSON body. Not together with a form or files
  * `form` \- Form fields, sent as multipart/form-data
  * `files` \- Files to upload, by form field: a `Path`, an open binary file with a file name, or a tuple of file name, content and optionally content type, such as `("faq.md", stream)`. The API needs the file’s name: content without one raises TypeError
  * `request_options` \- Request-level overrides. A GET is sent again up to `max_retries` times, anything else is sent once

**Returns** : The successful response **Example** :
    
    
    response = client.request("GET", "/v1/agent/llm-models")
    print(response.json())
    

#### close
    
    
    def close() -> None
    

Close the HTTP client. One you passed in stays open: close it yourself.

## AsyncFishAudio Objects
    
    
    class AsyncFishAudio()
    

Asynchronous Fish Audio API client. **Example** :
    
    
    import asyncio
    
    from fishaudio import AsyncFishAudio
    
    async def main():
        client = AsyncFishAudio(api_key="your_api_key")
    
        # Generate speech
        audio = await client.tts.convert(text="Hello world")
        with open("output.mp3", "wb") as f:
            f.write(audio)
    
        # List voices
        voices = await client.voices.list(page_size=20)
        print(f"{len(voices.items)} voices on this page")
    
    asyncio.run(main())
    

#### __init__
    
    
    def __init__(*,
                 api_key: Optional[str] = None,
                 base_url: str = "https://api.fish.audio",
                 timeout: float = 240.0,
                 httpx_client: Optional[httpx.AsyncClient] = None)
    

Initialize async Fish Audio client. **Arguments** :

  * `api_key` \- API key (can also use FISH_API_KEY env var)
  * `base_url` \- API base URL
  * `timeout` \- Seconds to wait for a connection, or for the next bytes of a response
  * `httpx_client` \- Optional custom async HTTP client. It keeps its own timeout, and its own base URL if it has one



#### tts
    
    
    @property
    def tts() -> AsyncTTSClient
    

Access TTS (text-to-speech) operations.

#### asr
    
    
    @property
    def asr() -> AsyncASRClient
    

Access ASR (speech-to-text) operations.

#### duplex
    
    
    @property
    def duplex() -> AsyncDuplexClient
    

Access Duplex API Converse sessions.

#### voices
    
    
    @property
    def voices() -> AsyncVoicesClient
    

Access voice management operations.

#### account
    
    
    @property
    def account() -> AsyncAccountClient
    

Access account/billing operations.

#### auth
    
    
    @property
    def auth() -> AsyncAuthClient
    

Access token operations: one-time tokens for browser and app clients.

#### agents
    
    
    @property
    def agents() -> "AsyncAgentsClient"
    

Access voice agent operations.

#### request
    
    
    async def request(
            method: str,
            path: str,
            *,
            query: Optional[Mapping[str, Any]] = None,
            body: Any = None,
            form: Optional[Mapping[str, Any]] = None,
            files: Optional[Mapping[str, FileInput]] = None,
            request_options: Optional[RequestOptionsLike] = None
    ) -> httpx.Response
    

Call an endpoint of the API that this version of the SDK has no method for. It is authenticated and raises the same errors as any other call. **Arguments** :

  * `method` \- HTTP method
  * `path` \- Path of the endpoint, such as `/v1/agent/agents`
  * `query` \- Query parameters
  * `body` \- JSON body. Not together with a form or files
  * `form` \- Form fields, sent as multipart/form-data
  * `files` \- Files to upload, by form field: a `Path`, an open binary file with a file name, or a tuple of file name, content and optionally content type, such as `("faq.md", stream)`. The API needs the file’s name: content without one raises TypeError
  * `request_options` \- Request-level overrides. A GET is sent again up to `max_retries` times, anything else is sent once

**Returns** : The successful response **Example** :
    
    
    response = await client.request("GET", "/v1/agent/llm-models")
    print(response.json())
    

#### close
    
    
    async def close() -> None
    

Close the HTTP client. One you passed in stays open: close it yourself.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/sdk/python/client.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/sdk/python/client)

[Overview](https://docs.fish.audio/api-reference/sdk/python/overview)[Resources](https://docs.fish.audio/api-reference/sdk/python/resources)
