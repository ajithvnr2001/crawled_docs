---
url: https://docs.fish.audio/api-reference/endpoint/apikey/revoke-api-keys/
title: Revoke Exposed API Keys - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-27T14:43:46.875413+00:00
---

# Revoke Exposed API Keys - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/apikey/revoke-api-keys/

cURL
    
    
    # No API key of your own is needed.
    curl --fail --request POST https://api.fish.audio/apikey/revoke \
      --header "Content-Type: application/json" \
      --data '{
        "credentials": ["sk-fish-..."],
        "source": "your-company",
        "url": "https://github.com/example/repo/blob/main/.env"
      }'
    

202
    
    
    No content. The answer is the same whether or not a key matched.
    

API Keys

# Revoke Exposed API Keys

Copy pageCopy page

Revoke Fish Audio API keys that have been exposed, without signing in

Copy pageCopy page

POST

/

apikey

/

revoke

Try it

cURL
    
    
    # No API key of your own is needed.
    curl --fail --request POST https://api.fish.audio/apikey/revoke \
      --header "Content-Type: application/json" \
      --data '{
        "credentials": ["sk-fish-..."],
        "source": "your-company",
        "url": "https://github.com/example/repo/blob/main/.env"
      }'
    

202
    
    
    No content. The answer is the same whether or not a key matched.
    

If you find a Fish Audio API key somewhere it shouldn’t be, such as a public repository, a log, or a support ticket, submit it here to revoke it. You don’t need an account or an API key of your own: anyone holding the key can already use it, so holding it is enough to revoke it. This endpoint is for secret scanners, partners that hold their customers’ Fish Audio keys, security researchers, and key owners. If the exposed key is yours, you can also delete it from [API Keys](https://fish.audio/app/api-keys/?utm_source=docs&utm_medium=content&utm_content=revoke-api-keys).

Revocation is permanent. The key stops working immediately, and any service still using it gets `401`. A revoked key can’t be restored: its owner has to create a new one.

## What happens

  * Each submitted key that matches a Fish Audio API key is deleted.
  * The key’s creator gets a security email listing the revoked keys. For a team key, the team owner gets one too.
  * The response is always the same empty `202`, whether or not any key matched, so this endpoint never reveals whether a key exists.



## Request

  * Send up to 1,000 keys per request in `credentials`.
  * `source` (who you are) and `url` (where you found the keys) are optional. Fish Audio records them to investigate the exposure; they are not included in the email to the key owner.
  * Each IP address can send 60 requests per hour. Requests over the limit get `429`.


    
    
    curl -X POST https://api.fish.audio/apikey/revoke \
      -H "Content-Type: application/json" \
      -d '{
        "credentials": ["sk-fish-..."],
        "source": "your-company",
        "url": "https://github.com/example/repo/blob/main/.env"
      }'
    

A `202` with an empty body means the request was accepted.

cURL
    
    
    # No API key of your own is needed.
    curl --fail --request POST https://api.fish.audio/apikey/revoke \
      --header "Content-Type: application/json" \
      --data '{
        "credentials": ["sk-fish-..."],
        "source": "your-company",
        "url": "https://github.com/example/repo/blob/main/.env"
      }'
    

202
    
    
    No content. The answer is the same whether or not a key matched.
    

#### Body

application/json

credentials

string[]

required

Required array length: `1 - 1000` elements

Maximum string length: `256`

source

string | null

Maximum string length: `64`

url

string | null

Maximum string length: `2048`

#### Response

202

Request accepted, processing continues off-line

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/apikey/revoke-api-keys.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/apikey/revoke-api-keys)

[Mint One-Time Ephemeral Token](https://docs.fish.audio/api-reference/endpoint/apikey/mint-ephemeral-token)[Get API Credit](https://docs.fish.audio/api-reference/endpoint/wallet/get-api-credit)
