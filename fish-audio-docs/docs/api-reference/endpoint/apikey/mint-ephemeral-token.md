---
url: https://docs.fish.audio/api-reference/endpoint/apikey/mint-ephemeral-token/
title: Mint One-Time Ephemeral Token - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:57:26.385790+00:00
---

# Mint One-Time Ephemeral Token - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/apikey/mint-ephemeral-token/

cURL

Python

JavaScript

Go

Python (HTTP)

JavaScript (HTTP)
    
    
    # FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    curl -X POST https://api.fish.audio/v1/auth/tokens \
      -H "Authorization: Bearer $FISH_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "scopes": ["stt:write"],
        "ttl_seconds": 120,
        "max_session_duration_seconds": 1800,
        "allowed_origins": ["https://app.example.com"],
        "end_user_id": "user_42"
      }'
    
    
    
    from fishaudio import FishAudio
    
    # FISH_API_KEY must be a Scoped key
    # with tokens:mint and stt:write
    client = FishAudio()
    
    minted = client.auth.tokens.create(
        scopes=["stt:write"],
        ttl_seconds=120,
        max_session_duration_seconds=1800,
        allowed_origins=["https://app.example.com"],
        end_user_id="user_42",
    )
    # The token is shown masked; minted.token holds it
    print(minted)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // FISH_API_KEY must be a Scoped key
    // with tokens:mint and stt:write
    const fishAudio = new FishAudioClient();
    
    const minted = await fishAudio.auth.tokens.create({
      scopes: ["stt:write"],
      ttl_seconds: 120,
      max_session_duration_seconds: 1800,
      allowed_origins: ["https://app.example.com"],
      end_user_id: "user_42",
    });
    // Node.js hides the token; minted.token holds it
    console.log(minted);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	// FISH_API_KEY must be a Scoped key
    	// with tokens:mint and stt:write
    	client := fishaudio.NewClient()
    	defer client.Close()
    
    	origins := []string{"https://app.example.com"}
    	req := &fishaudio.CreateEphemeralTokenParams{
    		Scopes: []string{"stt:write"},
    	}
    	req.TTLSeconds = fishaudio.Value(120)
    	req.MaxSessionDurationSeconds = fishaudio.Value(1800)
    	req.AllowedOrigins = fishaudio.Value(origins)
    	req.EndUserID = fishaudio.Value("user_42")
    
    	ctx := context.Background()
    	minted, err := client.Auth.Tokens.Create(ctx, req)
    	if err != nil {
    		log.Fatal(err)
    	}
    	// minted.Token holds the token
    	fmt.Println(minted.TokenID, minted.ExpiresAt)
    }
    
    
    
    import os
    import requests
    
    # FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    response = requests.post(
        "https://api.fish.audio/v1/auth/tokens",
        headers={
            "Authorization": f"Bearer {os.environ['FISH_API_KEY']}",
            "Content-Type": "application/json",
        },
        json={
            "scopes": ["stt:write"],
            "ttl_seconds": 120,
            "max_session_duration_seconds": 1800,
            "allowed_origins": ["https://app.example.com"],
            "end_user_id": "user_42",
        },
        timeout=10,
    )
    response.raise_for_status()
    print(response.json())
    
    
    
    // FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    const response = await fetch("https://api.fish.audio/v1/auth/tokens", {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.FISH_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        scopes: ["stt:write"],
        ttl_seconds: 120,
        max_session_duration_seconds: 1800,
        allowed_origins: ["https://app.example.com"],
        end_user_id: "user_42",
      }),
    });
    if (!response.ok) {
      throw new Error(`Token mint failed: ${response.status} ${await response.text()}`);
    }
    const data = await response.json();
    console.log(data);
    

201

402 Spend limit exceeded

403 Classic key

403 Missing scope
    
    
    {
      "token": "ek-fish-exampleTokenValueReturnedOnce",
      "token_id": "etk_4c9f8b2e7a1d4f0a9b3c6d5e8f1a2b3c",
      "expires_at": "2026-12-04T04:02:00Z",
      "expires_in": 120,
      "scopes": ["stt:write"],
      "single_use": true,
      "max_session_duration_seconds": 1800
    }
    
    
    
    {
      "code": "api_key_spend_limit_exceeded",
      "message": "API key spend limit exceeded for the current reset window.",
      "limit_usd": "25.00",
      "spent_usd": "25.04",
      "resets_at": "2026-12-05T00:00:00+00:00"
    }
    
    
    
    {
      "code": "classic_key_cannot_mint",
      "message": "Classic API keys cannot mint ephemeral tokens. Create a scoped API key with the 'tokens:mint' scope instead."
    }
    
    
    
    {
      "code": "api_key_scope_forbidden",
      "required_scope": "stt:write",
      "required_scopes": ["stt:write"],
      "missing_scopes": ["stt:write"],
      "message": "This API key is missing required scope: stt:write."
    }
    

API Keys

# Mint One-Time Ephemeral Token

Copy pageCopy page

Mint a short-lived single-use ek-fish- token from your backend for direct client connections

Copy pageCopy page

POST

/

v1

/

auth

/

tokens

Try it

cURL

Python

JavaScript

Go

Python (HTTP)

JavaScript (HTTP)
    
    
    # FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    curl -X POST https://api.fish.audio/v1/auth/tokens \
      -H "Authorization: Bearer $FISH_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "scopes": ["stt:write"],
        "ttl_seconds": 120,
        "max_session_duration_seconds": 1800,
        "allowed_origins": ["https://app.example.com"],
        "end_user_id": "user_42"
      }'
    
    
    
    from fishaudio import FishAudio
    
    # FISH_API_KEY must be a Scoped key
    # with tokens:mint and stt:write
    client = FishAudio()
    
    minted = client.auth.tokens.create(
        scopes=["stt:write"],
        ttl_seconds=120,
        max_session_duration_seconds=1800,
        allowed_origins=["https://app.example.com"],
        end_user_id="user_42",
    )
    # The token is shown masked; minted.token holds it
    print(minted)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // FISH_API_KEY must be a Scoped key
    // with tokens:mint and stt:write
    const fishAudio = new FishAudioClient();
    
    const minted = await fishAudio.auth.tokens.create({
      scopes: ["stt:write"],
      ttl_seconds: 120,
      max_session_duration_seconds: 1800,
      allowed_origins: ["https://app.example.com"],
      end_user_id: "user_42",
    });
    // Node.js hides the token; minted.token holds it
    console.log(minted);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	// FISH_API_KEY must be a Scoped key
    	// with tokens:mint and stt:write
    	client := fishaudio.NewClient()
    	defer client.Close()
    
    	origins := []string{"https://app.example.com"}
    	req := &fishaudio.CreateEphemeralTokenParams{
    		Scopes: []string{"stt:write"},
    	}
    	req.TTLSeconds = fishaudio.Value(120)
    	req.MaxSessionDurationSeconds = fishaudio.Value(1800)
    	req.AllowedOrigins = fishaudio.Value(origins)
    	req.EndUserID = fishaudio.Value("user_42")
    
    	ctx := context.Background()
    	minted, err := client.Auth.Tokens.Create(ctx, req)
    	if err != nil {
    		log.Fatal(err)
    	}
    	// minted.Token holds the token
    	fmt.Println(minted.TokenID, minted.ExpiresAt)
    }
    
    
    
    import os
    import requests
    
    # FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    response = requests.post(
        "https://api.fish.audio/v1/auth/tokens",
        headers={
            "Authorization": f"Bearer {os.environ['FISH_API_KEY']}",
            "Content-Type": "application/json",
        },
        json={
            "scopes": ["stt:write"],
            "ttl_seconds": 120,
            "max_session_duration_seconds": 1800,
            "allowed_origins": ["https://app.example.com"],
            "end_user_id": "user_42",
        },
        timeout=10,
    )
    response.raise_for_status()
    print(response.json())
    
    
    
    // FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    const response = await fetch("https://api.fish.audio/v1/auth/tokens", {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.FISH_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        scopes: ["stt:write"],
        ttl_seconds: 120,
        max_session_duration_seconds: 1800,
        allowed_origins: ["https://app.example.com"],
        end_user_id: "user_42",
      }),
    });
    if (!response.ok) {
      throw new Error(`Token mint failed: ${response.status} ${await response.text()}`);
    }
    const data = await response.json();
    console.log(data);
    

201

402 Spend limit exceeded

403 Classic key

403 Missing scope
    
    
    {
      "token": "ek-fish-exampleTokenValueReturnedOnce",
      "token_id": "etk_4c9f8b2e7a1d4f0a9b3c6d5e8f1a2b3c",
      "expires_at": "2026-12-04T04:02:00Z",
      "expires_in": 120,
      "scopes": ["stt:write"],
      "single_use": true,
      "max_session_duration_seconds": 1800
    }
    
    
    
    {
      "code": "api_key_spend_limit_exceeded",
      "message": "API key spend limit exceeded for the current reset window.",
      "limit_usd": "25.00",
      "spent_usd": "25.04",
      "resets_at": "2026-12-05T00:00:00+00:00"
    }
    
    
    
    {
      "code": "classic_key_cannot_mint",
      "message": "Classic API keys cannot mint ephemeral tokens. Create a scoped API key with the 'tokens:mint' scope instead."
    }
    
    
    
    {
      "code": "api_key_scope_forbidden",
      "required_scope": "stt:write",
      "required_scopes": ["stt:write"],
      "missing_scopes": ["stt:write"],
      "message": "This API key is missing required scope: stt:write."
    }
    

Mint a short-lived, **one-time (single-use)`ek-fish-` ephemeral token** from your backend so an untrusted client (browser, mobile app, or desktop app) can connect directly to Fish Audio inference endpoints without exposing your `sk-fish-` API key. For end-to-end browser WebSocket and `fetch` examples, see [One-Time Ephemeral Tokens](https://docs.fish.audio/developer-guide/getting-started/ephemeral-tokens).

## Authentication

Send a **Scoped** API key in `Authorization: Bearer <sk-fish-...>` that carries:

  1. `tokens:mint`, and
  2. Every scope listed in the request’s `scopes` array.


  * **Classic** API keys are rejected with `403` (`code: "classic_key_cannot_mint"`).
  * **One-time** `ek-fish-` tokens cannot mint new tokens (`403`, `code: "ephemeral_token_cannot_mint"`).
  * Responses include `Cache-Control: no-store` and `Pragma: no-cache`.



## Constraints and rate limit

  * **Rate limit:** Each team can mint up to **600 ephemeral tokens per minute**. Exceeding this limit returns `429` (`code: "rate_limit_exceeded"`) with `Retry-After: 60`.
  * **Single-use only:** `single_use` defaults to `true`; passing `false` returns `400` (`multi_use_not_supported`).
  * **Allowed scopes:** `tts:write`, `stt:write`, `voice_design:write`, `realtime:write`, and `agents:session` (reserved for gateway-routed agent sessions; REST `POST /v1/agent/sessions` uses a `sk-fish-` key).
  * **`allowed_origins`:** Up to 20 exact `http://host[:port]` or `https://host[:port]` origins (no wildcards, credentials, paths, queries, fragments, or custom app schemes such as `capacitor://` or `tauri://`; max 256 characters each). Omit for native mobile or desktop clients that do not send an `Origin` header.
  * **`ttl_seconds`:** `30`–`900` (default `900`): how long the token can wait to be redeemed. A WebSocket session that has started is not cut short by it.
  * **`max_session_duration_seconds`:** `60`–`14400` (default `3600`): how long a WebSocket session on the token can last. When it runs out, the connection closes with `4008` (`session_duration_exceeded`). Cannot extend an endpoint’s own maximum session cap (for example, 10,800 seconds on `/v1/asr/realtime`); whichever limit is lower fires first. To use the full 3 hours of a `/v1/asr/realtime` session, mint with a value above `10800`, for example `14400` ([why](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#errors-and-close-codes)).



## Errors

Status| `code`| Cause  
---|---|---  
`400`| `multi_use_not_supported`| `single_use` was set to `false`.  
`400`| `invalid_ephemeral_scope`| `scopes` contains a whitespace-only value or a scope outside the 5 allowed ephemeral scopes.  
`400`| `invalid_allowed_origin`| An `allowed_origins` entry is not an exact `http://` or `https://` origin or contains wildcards, credentials, paths, queries, or fragments.  
`401`| —| Missing, invalid, expired, or revoked `sk-fish-` API key.  
`402`| `api_key_spend_limit_exceeded`| Parent API key reached its USD spend limit (`limit_usd`, `spent_usd`, `resets_at` included).  
`402`| `insufficient_credit`| Team has no available API credit, has a payment hold, or billing scope is closed. If credit ran out, add API credit on [API Billing](https://fish.audio/app/developers/billing/?utm_source=docs&utm_medium=content&utm_content=mint-ephemeral-token).  
`403`| `classic_key_cannot_mint`| Caller authenticated with a Classic API key instead of a Scoped key.  
`403`| `ephemeral_token_cannot_mint`| Caller authenticated with an `ek-fish-` ephemeral token.  
`403`| `api_key_scope_forbidden`| Calling scoped key lacks `tokens:mint` or one or more requested `scopes` (`required_scope`, `required_scopes`, and `missing_scopes` when applicable).  
`422`| —| Request body schema validation failed (for example, empty string in `scopes`, `ttl_seconds` out of range, >20 `allowed_origins` entries, origin >256 chars, or unknown field).  
`429`| `rate_limit_exceeded`| Team exceeded 600 mint requests per minute; retry after `Retry-After` seconds.  
  
cURL

Python

JavaScript

Go

Python (HTTP)

JavaScript (HTTP)
    
    
    # FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    curl -X POST https://api.fish.audio/v1/auth/tokens \
      -H "Authorization: Bearer $FISH_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "scopes": ["stt:write"],
        "ttl_seconds": 120,
        "max_session_duration_seconds": 1800,
        "allowed_origins": ["https://app.example.com"],
        "end_user_id": "user_42"
      }'
    
    
    
    from fishaudio import FishAudio
    
    # FISH_API_KEY must be a Scoped key
    # with tokens:mint and stt:write
    client = FishAudio()
    
    minted = client.auth.tokens.create(
        scopes=["stt:write"],
        ttl_seconds=120,
        max_session_duration_seconds=1800,
        allowed_origins=["https://app.example.com"],
        end_user_id="user_42",
    )
    # The token is shown masked; minted.token holds it
    print(minted)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // FISH_API_KEY must be a Scoped key
    // with tokens:mint and stt:write
    const fishAudio = new FishAudioClient();
    
    const minted = await fishAudio.auth.tokens.create({
      scopes: ["stt:write"],
      ttl_seconds: 120,
      max_session_duration_seconds: 1800,
      allowed_origins: ["https://app.example.com"],
      end_user_id: "user_42",
    });
    // Node.js hides the token; minted.token holds it
    console.log(minted);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	// FISH_API_KEY must be a Scoped key
    	// with tokens:mint and stt:write
    	client := fishaudio.NewClient()
    	defer client.Close()
    
    	origins := []string{"https://app.example.com"}
    	req := &fishaudio.CreateEphemeralTokenParams{
    		Scopes: []string{"stt:write"},
    	}
    	req.TTLSeconds = fishaudio.Value(120)
    	req.MaxSessionDurationSeconds = fishaudio.Value(1800)
    	req.AllowedOrigins = fishaudio.Value(origins)
    	req.EndUserID = fishaudio.Value("user_42")
    
    	ctx := context.Background()
    	minted, err := client.Auth.Tokens.Create(ctx, req)
    	if err != nil {
    		log.Fatal(err)
    	}
    	// minted.Token holds the token
    	fmt.Println(minted.TokenID, minted.ExpiresAt)
    }
    
    
    
    import os
    import requests
    
    # FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    response = requests.post(
        "https://api.fish.audio/v1/auth/tokens",
        headers={
            "Authorization": f"Bearer {os.environ['FISH_API_KEY']}",
            "Content-Type": "application/json",
        },
        json={
            "scopes": ["stt:write"],
            "ttl_seconds": 120,
            "max_session_duration_seconds": 1800,
            "allowed_origins": ["https://app.example.com"],
            "end_user_id": "user_42",
        },
        timeout=10,
    )
    response.raise_for_status()
    print(response.json())
    
    
    
    // FISH_API_KEY must be a Scoped key with tokens:mint and stt:write; a Classic key gets 403
    const response = await fetch("https://api.fish.audio/v1/auth/tokens", {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.FISH_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        scopes: ["stt:write"],
        ttl_seconds: 120,
        max_session_duration_seconds: 1800,
        allowed_origins: ["https://app.example.com"],
        end_user_id: "user_42",
      }),
    });
    if (!response.ok) {
      throw new Error(`Token mint failed: ${response.status} ${await response.text()}`);
    }
    const data = await response.json();
    console.log(data);
    

201

402 Spend limit exceeded

403 Classic key

403 Missing scope
    
    
    {
      "token": "ek-fish-exampleTokenValueReturnedOnce",
      "token_id": "etk_4c9f8b2e7a1d4f0a9b3c6d5e8f1a2b3c",
      "expires_at": "2026-12-04T04:02:00Z",
      "expires_in": 120,
      "scopes": ["stt:write"],
      "single_use": true,
      "max_session_duration_seconds": 1800
    }
    
    
    
    {
      "code": "api_key_spend_limit_exceeded",
      "message": "API key spend limit exceeded for the current reset window.",
      "limit_usd": "25.00",
      "spent_usd": "25.04",
      "resets_at": "2026-12-05T00:00:00+00:00"
    }
    
    
    
    {
      "code": "classic_key_cannot_mint",
      "message": "Classic API keys cannot mint ephemeral tokens. Create a scoped API key with the 'tokens:mint' scope instead."
    }
    
    
    
    {
      "code": "api_key_scope_forbidden",
      "required_scope": "stt:write",
      "required_scopes": ["stt:write"],
      "missing_scopes": ["stt:write"],
      "message": "This API key is missing required scope: stt:write."
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Body

application/json

scopes

string[]

required

Requested ephemeral inference/session scopes. Must be a non-empty subset of both the parent API key's scopes and allowed ephemeral scopes (`tts:write`, `stt:write`, `voice_design:write`, `realtime:write`, `agents:session`).

Required array length: `1 - 16` elements

Required string length: `1 - 64`

single_use

boolean

default:true

Whether the token is consumed atomically on its first connection. Phase 1 requires `true`.

ttl_seconds

integer

default:900

Time-to-live before the token must be redeemed, in seconds (30-900, default 900).

Required range: `30 <= x <= 900`

max_session_duration_seconds

integer

default:3600

Maximum duration of a WebSocket session established with this token, in seconds (60-14400, default 3600).

Required range: `60 <= x <= 14400`

allowed_origins

string[] | null

Optional list of allowed browser `Origin` values (e.g. `https://app.example.com`). When set, redemption requires a matching `Origin`.

Maximum array length: `20`

Required string length: `1 - 256`

end_user_id

string | null

Optional customer-supplied end-user identifier for audit and attribution.

Maximum string length: `128`

#### Response

201

application/json

Document created, URL follows

token

string

required

Single-use ephemeral token plaintext (`ek-fish-...`). Returned once.

token_id

string

required

Stable non-secret identifier (`etk_...`).

expires_at

string<date-time>

required

UTC timestamp after which this token can no longer be redeemed.

expires_in

integer

required

Remaining lifetime in seconds at issuance.

scopes

string[]

required

Granted scopes for this ephemeral token.

single_use

boolean

required

Whether this token is single-use.

max_session_duration_seconds

integer

required

Maximum session duration in seconds once connected.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/apikey/mint-ephemeral-token.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/apikey/mint-ephemeral-token)

[Get Current API Key](https://docs.fish.audio/api-reference/endpoint/apikey/get-self-api-key)[Revoke Exposed API Keys](https://docs.fish.audio/api-reference/endpoint/apikey/revoke-api-keys)
