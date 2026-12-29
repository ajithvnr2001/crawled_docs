---
url: https://docs.fish.audio/developer-guide/getting-started/api-key/
title: Get Your API Key - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:54:24.664749+00:00
---

# Get Your API Key - Fish Audio

> Source: https://docs.fish.audio/developer-guide/getting-started/api-key/

## On this page

Back to top

  * Choose your credential
  * 1\. Create an account and API key
  * 2\. Store it as an environment variable
  * 3\. Verify your key (optional)
  * 4\. Make your first request



Get Started

# Get Your API Key

Copy pageCopy page

Set up a Scoped or Classic Fish Audio API key, verify your token, and make your first request

Copy pageCopy page

Everything you build with Fish Audio (REST APIs, WebSockets, Python SDK, and JavaScript SDK) authenticates with a **Fish Audio API key** (`sk-fish-...`) or, for untrusted browser and mobile clients, a short-lived **one-time ephemeral token** (`ek-fish-...`).

## Choose your credential

Credential| Prefix| Where to use| Key capabilities  
---|---|---|---  
**Scoped API key** _(recommended)_| `sk-fish-`| Backends, CI, production services| Explicit least-privilege scopes, optional per-key USD spend limit, can mint `ek-fish-` one-time tokens (`tokens:mint`)  
**Classic API key**| `sk-fish-`| Quick prototyping & existing scripts| Broad default access (all scopes except `tokens:mint` and `audit_log:read`), optional per-key USD spend limit  
**One-time ephemeral token**| `ek-fish-`| Browsers, mobile & desktop apps| Single-use, short-lived (30–900 s), minted on your backend via [`POST /v1/auth/tokens`](https://docs.fish.audio/api-reference/endpoint/apikey/mint-ephemeral-token) so you never ship `sk-fish-` to clients  
  
Building a browser, mobile, or desktop app? Set up a **Scoped API key** with `tokens:mint` on your backend, then follow [One-Time Ephemeral Tokens](https://docs.fish.audio/developer-guide/getting-started/ephemeral-tokens) to issue single-use `ek-fish-` tokens to your clients.

## 1\. Create an account and API key

  * Scoped API key (Recommended)

  * Quick start (1-click Classic key)




1

Sign up

[Sign up on fish.audio](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=api-key-page&utm_content=sign-up), create an account, and verify your email.

2

Open API Keys

Sign in and open [API Keys](https://fish.audio/app/api-keys/?utm_source=docs&utm_medium=api-key-page&utm_content=create-scoped-key), then click **Create API Key**.

3

Choose scopes and optional spend limit

Keep **Scoped** selected, pick only the scopes your app needs (for example `tts:write`, `stt:write`, or `tokens:mint` for minting one-time tokens), and optionally set a per-key USD spend cap and expiration.

4

Copy your key

Click **Create**. Your `sk-fish-...` key is shown only once, so **copy it and store it securely**.

Never commit your API key to version control or embed it in browser or mobile client code.

1

Sign up

[Sign up on fish.audio](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=api-key-page&utm_content=sign-up), create an account, and verify your email.

2

Open Get Started

Sign in and open [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=api-key-page&utm_content=get-api-key).

3

Create a key

Click **Get your API key**. A Classic key is created in one click and shown only once, so **copy it and store it securely**.

Classic keys cannot mint one-time `ek-fish-` tokens or read audit logs. Switch to a Scoped key on [API Keys](https://fish.audio/app/api-keys/?utm_source=docs&utm_medium=content&utm_content=api-key) when moving to production.

## 2\. Store it as an environment variable

The SDKs and the examples throughout these docs read your key from `FISH_API_KEY`:

macOS or Linux

Windows PowerShell
    
    
    export FISH_API_KEY="sk-fish-your_api_key_here"
    
    
    
    $env:FISH_API_KEY = "sk-fish-your_api_key_here"
    

This keeps the key out of your code and lets you use different keys (and spend limits) for development and production.

## 3\. Verify your key (optional)

Call [`GET /apikey/self`](https://docs.fish.audio/api-reference/endpoint/apikey/get-self-api-key) to confirm your key is valid and inspect its `key_type`, `effective_scopes`, and live spend-limit balance (works with any Classic or Scoped key, no extra scope required):
    
    
    curl https://api.fish.audio/apikey/self \
      -H "Authorization: Bearer $FISH_API_KEY"
    

Use this call, not a voice read, to test a key. Reading public voices (`GET /model` and `GET /model/{id}`) needs no API key, and an invalid key there is treated as no key, so the call still returns `200`. Your private voices and `GET /model?self=true` still need a valid key.

## 4\. Make your first request

This saves `welcome.mp3` with `s3-pro`, our recommended model. Requests are billed to your API credit: new developer accounts may receive a one-time free API credit on [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=api-key-page&utm_content=signup-credit); otherwise add API credit on [API Billing](https://fish.audio/app/developers/billing/?utm_source=docs&utm_medium=content&utm_content=api-key). A Scoped key needs the `tts:write` scope. For Python, JavaScript, Go, and the CLI, see the [Quick Start](https://docs.fish.audio/developer-guide/getting-started/quickstart).
    
    
    curl https://api.fish.audio/v1/tts \
      --fail \
      -H "Authorization: Bearer $FISH_API_KEY" \
      -H "Content-Type: application/json" \
      -H "model: s3-pro" \
      -d '{"text": "Hello! Welcome to Fish Audio.", "format": "mp3"}' \
      --output welcome.mp3
    

If curl stops with `returned error:` and one of these numbers:

Number| Likely cause| Fix  
---|---|---  
`401`| Invalid or missing API key| Check `FISH_API_KEY` and your key on [API Keys](https://fish.audio/app/api-keys/?utm_source=docs&utm_medium=content&utm_content=api-key).  
`402`| No API credit for the model you called, or the API key reached its USD spend limit| On a $0 balance, use the model `s3-pro-free`. For paid models, add API credit on [API Billing](https://fish.audio/app/developers/billing/?utm_source=docs&utm_medium=content&utm_content=api-key). For a spend limit, raise or reset it on [API Keys](https://fish.audio/app/api-keys/?utm_source=docs&utm_medium=content&utm_content=api-key).  
  
See [Errors](https://docs.fish.audio/api-reference/errors) for the full table and retry handling. You just generated your first audio. Where to next:

## One-Time Ephemeral Tokens

Mint single-use `ek-fish-` tokens for browsers, mobile, and desktop apps.

## Scopes & Spend Limits

Configure Classic vs Scoped keys, RBAC scopes, and per-key USD spend caps.

## Text to Speech

Voices, formats, speed, and streaming.

## Quick Start

A fuller first-request walkthrough.

## Voice Cloning

Build a custom voice from your own audio.

## Speech to Text

Transcribe audio with timestamps.

**Building with an AI coding agent?** Install the Fish Audio skill so it writes correct SDK/API code: `npx skills add fishaudio/docs`. See [AI Coding Agents](https://docs.fish.audio/developer-guide/resources/coding-agents).

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/getting-started/api-key.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/getting-started/api-key)

[Overview](https://docs.fish.audio/overview/capabilities)[Quick Start](https://docs.fish.audio/developer-guide/getting-started/quickstart)
