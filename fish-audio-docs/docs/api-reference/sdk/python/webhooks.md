---
url: https://docs.fish.audio/api-reference/sdk/python/webhooks/
title: Webhooks - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:58:16.471908+00:00
---

# Webhooks - Fish Audio

> Source: https://docs.fish.audio/api-reference/sdk/python/webhooks/

## On this page

Back to top

  * fishaudio.webhooks
  * WebhookError Objects
  * WebhookSignatureError Objects
  * WebhookPayloadError Objects
  * WebhookEvent Objects
  * InboundCallResponse Objects
    * dynamic_variables
    * overrides
    * end_user_id
    * metadata
    * llm_extra_body
    * unwrap
    * verify



Reference

# Webhooks

Copy pageCopy page

Copy pageCopy page

# fishaudio.webhooks

Verify the requests Fish Audio sends to your server. Three kinds of request arrive from a voice agent, all signed the same way:

  * webhooks (`call.ended`, `call.analyzed`, …) and inbound-call requests (`call.inbound`): pass them to `unwrap()`;
  * webhook-tool requests, whose body is your own template: pass them to `verify()`.

No client and no API key are needed, only the signing secret of the endpoint or the tool.

## WebhookError Objects
    
    
    class WebhookError(FishAudioError)
    

Base of the errors a received request can cause.

## WebhookSignatureError Objects
    
    
    class WebhookSignatureError(WebhookError)
    

The request is not proven to come from Fish Audio: the signature is missing, malformed or wrong, or its time is more than 5 minutes off this server’s clock. Do not use the request; answer 401.

## WebhookPayloadError Objects
    
    
    class WebhookPayloadError(WebhookError)
    

The signature is right, but the body is not what the function reads: not JSON, or for `unwrap()` not an event.

## WebhookEvent Objects
    
    
    @dataclass(frozen=True)
    class WebhookEvent()
    

A verified webhook or inbound-call request. **Attributes** :

  * `kind` \- The event’s name, `payload.event`. The platform can add new events, so ignore the ones you do not handle.
  * `payload` \- The body as the model of its event: `CallEndedEvent`, `CallAnalyzedEvent`, `PhoneCallDialFinishedEvent`, `CallLlmFallbackEvent` or `CallInboundEvent`. An event this version of the SDK has no model for is a plain `APIModel`. Check the type with `isinstance()`. A field or a value the model does not know is kept: `payload.to_dict()` is the body exactly as it was sent.



## InboundCallResponse Objects
    
    
    class InboundCallResponse(TypedDict)
    

What to answer to a `call.inbound` request, as JSON with status 200. Every field is optional and sets something for this call only. The platform leaves out what it cannot use and still connects the call; `init_webhook_ignored` of the session (`client.agents.sessions.get()`) lists what it left out and why.

#### dynamic_variables

Values for the `{{placeholders}}` in the agent’s prompt and first message.

#### overrides

Changes to the agent’s config for this call, in the shape of `overrides` in `client.agents.sessions.create()`, such as `{"prompt": {"first_message": "Welcome back."}}`. A section with a value that is not valid is left out whole.

#### end_user_id

Your identifier for the caller, up to 256 characters. Find the caller’s sessions with `client.agents.sessions.list(end_user_id=...)`.

#### metadata

Your own key-value object, kept with the session, up to 16 KB.

#### llm_extra_body

A JSON object, up to 16 KB, forwarded to your custom LLM endpoint.

#### unwrap
    
    
    def unwrap(body: Union[bytes, str], headers: _Headers, *,
               secret: Union[str, Sequence[str]]) -> WebhookEvent
    

Verify a webhook or an inbound-call request and return its event. **Arguments** :

  * `body` \- The raw request body, before any JSON parsing.
  * `headers` \- The request’s headers, as your framework gives them.
  * `secret` \- The signing secret of this endpoint, or a list of secrets of which one must match: the new and the old one while you rotate it.

**Raises** :

  * `WebhookSignatureError` \- The request is not proven to come from Fish Audio.
  * `WebhookPayloadError` \- The signature is right, but the body is not an event.
  * `TypeError` \- `body` is not the raw body, or `headers` not the headers.
  * `ValueError` \- `secret` is empty, or one in the list is.



#### verify
    
    
    def verify(body: Union[bytes, str], headers: _Headers, *,
               secret: Union[str, Sequence[str]]) -> Any
    

Verify a webhook-tool request and return its body. The signature covers the body only, not the URL or the method. A value that the tool puts in the URL is not protected by it, and a GET request has no body at all. **Arguments** :

  * `body` \- The raw request body, before any JSON parsing. Empty for GET.
  * `headers` \- The request’s headers, as your framework gives them.
  * `secret` \- The signing secret of the tool, or a list of secrets of which one must match: the new and the old one while you rotate it.

**Returns** : The parsed JSON; None for an empty body; the text if the request’s Content-Type is not JSON. **Raises** :

  * `WebhookSignatureError` \- The request is not proven to come from Fish Audio.
  * `WebhookPayloadError` \- The signature is right, but the body is not the JSON its Content-Type says.
  * `TypeError` \- `body` is not the raw body, or `headers` not the headers.
  * `ValueError` \- `secret` is empty, or one in the list is.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/sdk/python/webhooks.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/sdk/python/webhooks)

[Types](https://docs.fish.audio/api-reference/sdk/python/types)[Core](https://docs.fish.audio/api-reference/sdk/python/core)
