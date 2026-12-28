---
url: https://docs.fish.audio/developer-guide/sdk-guide/python/authentication/
title: Authentication - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T18:00:01.208636+00:00
---

# Authentication - Fish Audio

> Source: https://docs.fish.audio/developer-guide/sdk-guide/python/authentication/

## On this page

Back to top

  * Get Your API Key
  * Client Initialization
  * Verifying Authentication
  * Next Steps



Get Started

# Authentication

Copy pageCopy page

Configure API authentication for the Fish Audio Python SDK

Copy pageCopy page

## Get Your API Key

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

## Client Initialization

Initialize the [`FishAudio`](https://docs.fish.audio/api-reference/sdk/python/client#fishaudio-objects) client with your API key: Install the Python SDK first: `pip install fish-audio-sdk` in a [virtual environment](https://docs.fish.audio/developer-guide/sdk-guide/quickstart#1-install).

  * Environment Variable (Recommended)

  * Direct API Key

  * Custom Base URL




The most secure approach is using environment variables:
    
    
    from fishaudio import FishAudio
    
    # Automatically reads from FISH_API_KEY environment variable
    client = FishAudio()
    

Set the environment variable in your shell:
    
    
    export FISH_API_KEY=your_api_key_here
    

Or create a `.env` file in your project root:
    
    
    FISH_API_KEY=your_api_key_here
    

Then load it using `python-dotenv` (`pip install python-dotenv`):
    
    
    from dotenv import load_dotenv
    from fishaudio import FishAudio
    
    # Load environment variables from .env file
    load_dotenv()
    
    client = FishAudio()
    

Using environment variables keeps your API key out of your codebase and makes it easy to use different keys for development and production.

Provide the API key directly when initializing the client:
    
    
    from fishaudio import FishAudio
    
    client = FishAudio(api_key="your_api_key_here")
    

This approach is less secure. Never commit code containing your actual API key. Use this only for quick testing or when loading the key from a secure secrets manager.

If you’re using a proxy or custom endpoint:
    
    
    from fishaudio import FishAudio
    
    client = FishAudio(
        api_key="your_api_key",
        base_url="https://your-proxy-domain.com"
    )
    

This is useful for:

  * Corporate proxies
  * Development/staging environments
  * Self-hosted deployments



## Verifying Authentication

Test your authentication by reading your own API key, which works with any key and needs no scope:
    
    
    from fishaudio import FishAudio
    from fishaudio.exceptions import AuthenticationError
    
    try:
        client = FishAudio()
    
        # Read the API key in use (requires valid authentication)
        key = client.request("GET", "/apikey/self").json()
        print(f"Authentication successful! Key type: {key['key_type']}")
    
    except (AuthenticationError, ValueError):
        print("Authentication failed: set FISH_API_KEY or check the key.")
    

Handle [`AuthenticationError`](https://docs.fish.audio/api-reference/sdk/python/exceptions#authenticationerror-objects) (a wrong key) and `ValueError` (no key set: `FishAudio()` raises it) when verifying authentication. The example calls [`GET /apikey/self`](https://docs.fish.audio/api-reference/endpoint/apikey/get-self-api-key), which also returns the key’s scopes and spend limit.

## Next Steps

## Text-to-Speech

Generate speech with the authenticated client

## Voice Cloning

Clone voices and create custom models

## Account Management

Check credits and manage your account

## Error Handling

Handle authentication errors properly

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/sdk-guide/python/authentication.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/sdk-guide/python/authentication)

[SDK Quickstart](https://docs.fish.audio/developer-guide/sdk-guide/quickstart)[Errors & Retries](https://docs.fish.audio/developer-guide/sdk-guide/python/errors)
