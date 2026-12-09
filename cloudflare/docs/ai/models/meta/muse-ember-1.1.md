---
url: https://developers.cloudflare.com/ai/models/meta/muse-ember-1.1/
title: Muse Ember 1.1 (Meta) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.267475+00:00
---

# Muse Ember 1.1 (Meta) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/meta/muse-ember-1.1/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Meta logo](https://examples.aig.cloudflare.com/provider-icons/meta/brand-4d03d101eaca7459.svg)![Meta logo](https://examples.aig.cloudflare.com/provider-icons/meta/brand-dark-c204964989531c07.svg)

# Muse Ember 1.1

Text Generation • Meta

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`meta/muse-ember-1.1`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party
  * Zero data retention



Muse Ember 1.1 is Meta's successor to Muse Ember 1.0, a fast, efficient model built for subagent workloads.

Model Info|   
---|---  
More information| [link ↗](https://dev.meta.ai/docs/models)  
Zero data retention| Yes  
Request formats| Responses, Chat Completions  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Input| Cached input| Output  
---|---|---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/meta/brand-4d03d101eaca7459.svg)![](https://examples.aig.cloudflare.com/provider-icons/meta/brand-dark-c204964989531c07.svg)[Meta ↗](https://ai.meta.com/)| `meta`| $0.07| $0.002| $0.35  
  
Token prices are in USD per 1M tokens.

## Usage
    
    
    const response = await env.AI.run(
      'meta/muse-ember-1.1',
      {
        input: [
          { role: 'system', content: 'You are a code review assistant. Be brief and concrete.' },
          {
            role: 'user',
            content:
              "Summarize this change for a reviewer in three bullet points, then list one risk.\n\n- function getUser(id) {\n-   return db.query('SELECT * FROM users WHERE id = ' + id)\n- }\n+ function getUser(id: string) {\n+   return db.query('SELECT * FROM users WHERE id = $1', [id])\n+ }",
          },
        ],
        max_output_tokens: 4096,
        safety_identifier: 'user-1234',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/v1/responses \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-ember-1.1",
      "input": [
        {
          "role": "system",
          "content": "You are a code review assistant. Be brief and concrete."
        },
        {
          "role": "user",
          "content": "Summarize this change for a reviewer in three bullet points, then list one risk.\n\n- function getUser(id) {\n-   return db.query('\''SELECT * FROM users WHERE id = '\'' + id)\n- }\n+ function getUser(id: string) {\n+   return db.query('\''SELECT * FROM users WHERE id = $1'\'', [id])\n+ }"
        }
      ],
      "max_output_tokens": 4096,
      "safety_identifier": "user-1234"
    }'
    
    
    - Adds TypeScript `string` type to `getUser(id)` parameter.
    - Replaces SQL string concatenation with parameterized placeholder `$1`.
    - Passes `id` separately as `[id]` instead of interpolating into query.
    
    Risk: Breaking change for callers passing numeric `id`; they will now fail TypeScript checks.
    
    
    {
      "id": "resp_6b183ffa340b719a5eb34814",
      "object": "response",
      "created_at": 1796751354,
      "model": "meta/muse-ember-1.1",
      "output": [
        {
          "type": "reasoning",
          "id": "rs_6b183ffa340b719a5eb34814:rs_80f51473-939e-45eb-a88e-9905578ae92f",
          "summary": [],
          "status": "completed"
        },
        {
          "type": "message",
          "id": "msg_c12549bc-e973-48d6-8dc8-4a07ca6b7e07",
          "role": "assistant",
          "content": [
            {
              "type": "output_text",
              "text": "- Adds TypeScript `string` type to `getUser(id)` parameter.\n- Replaces SQL string concatenation with parameterized placeholder `$1`.\n- Passes `id` separately as `[id]` instead of interpolating into query.\n\nRisk: Breaking change for callers passing numeric `id`; they will now fail TypeScript checks.",
              "annotations": [],
              "logprobs": []
            }
          ],
          "status": "completed"
        }
      ],
      "status": "completed",
      "usage": {
        "input_tokens": 97,
        "output_tokens": 914,
        "total_tokens": 1011,
        "input_tokens_details": {
          "cached_tokens": 0
        },
        "output_tokens_details": {
          "reasoning_tokens": 839
        }
      },
      "top_logprobs": 0,
      "temperature": 1,
      "top_p": 1,
      "safety_identifier": "user-1234",
      "service_tier": "default",
      "background": false,
      "tools": [],
      "tool_choice": "auto",
      "truncation": "disabled",
      "completed_at": 1796751354,
      "error": null,
      "incomplete_details": null,
      "instructions": null,
      "parallel_tool_calls": true,
      "store": true,
      "max_output_tokens": 4096
    }

## Examples

**Structured Extraction** — Pull structured fields out of free text as JSON.
    
    
    const response = await env.AI.run(
      'meta/muse-ember-1.1',
      {
        input:
          "Extract the vendor, invoice number, total and due date from this text as a JSON object with keys vendor, invoice_number, total and due_date: 'Invoice INV-20431 from Northwind Supplies. Amount due: $1,284.50, payable by 15 December 2026.'",
        max_output_tokens: 4096,
        safety_identifier: 'user-1234',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/v1/responses \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-ember-1.1",
      "input": "Extract the vendor, invoice number, total and due date from this text as a JSON object with keys vendor, invoice_number, total and due_date: '\''Invoice INV-20431 from Northwind Supplies. Amount due: $1,284.50, payable by 15 December 2026.'\''",
      "max_output_tokens": 4096,
      "safety_identifier": "user-1234"
    }'
    
    
    {"vendor": "Northwind Supplies", "invoice_number": "INV-20431", "total": "$1,284.50", "due_date": "15 December 2026"}
    
    
    {
      "id": "resp_6b183ffd008d2708d2894018",
      "object": "response",
      "created_at": 1796751357,
      "model": "meta/muse-ember-1.1",
      "output": [
        {
          "type": "reasoning",
          "id": "rs_6b183ffd008d2708d2894018:rs_1b7f1be3-b6a1-4739-b143-bc50ca16d11f",
          "summary": [],
          "status": "completed"
        },
        {
          "type": "message",
          "id": "msg_c23a08b8-6d08-47da-9c10-226a335388df",
          "role": "assistant",
          "content": [
            {
              "type": "output_text",
              "text": "{\"vendor\": \"Northwind Supplies\", \"invoice_number\": \"INV-20431\", \"total\": \"$1,284.50\", \"due_date\": \"15 December 2026\"}",
              "annotations": [],
              "logprobs": []
            }
          ],
          "status": "completed"
        }
      ],
      "status": "completed",
      "usage": {
        "input_tokens": 68,
        "output_tokens": 993,
        "total_tokens": 1061,
        "input_tokens_details": {
          "cached_tokens": 0
        },
        "output_tokens_details": {
          "reasoning_tokens": 945
        }
      },
      "top_logprobs": 0,
      "temperature": 1,
      "top_p": 1,
      "safety_identifier": "user-1234",
      "service_tier": "default",
      "background": false,
      "tools": [],
      "tool_choice": "auto",
      "truncation": "disabled",
      "completed_at": 1796751357,
      "error": null,
      "incomplete_details": null,
      "instructions": null,
      "parallel_tool_calls": true,
      "store": true,
      "max_output_tokens": 4096
    }

**Web Search Grounding** — Use Meta's Responses API web search grounding to answer a current-events question with citations.
    
    
    const response = await env.AI.run(
      'meta/muse-ember-1.1',
      {
        input: 'Who won the most recent Formula 1 race? Include the race date and cite the sources.',
        tools: [{ type: 'web_search' }],
        safety_identifier: 'user-1234',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/v1/responses \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-ember-1.1",
      "input": "Who won the most recent Formula 1 race? Include the race date and cite the sources.",
      "tools": [
        {
          "type": "web_search"
        }
      ],
      "safety_identifier": "user-1234"
    }'
    
    
    Searching for the latest Grand Prix result to identify the winner and race date.
    
    
    {
      "id": "resp_6b183ffd4b701f6ac89c4749",
      "object": "response",
      "created_at": 1796751357,
      "model": "meta/muse-ember-1.1",
      "output": [
        {
          "type": "reasoning",
          "id": "rs_6b183ffd4b701f6ac89c4749:rs_55ad018f-75ec-4bfc-b2ef-6e7540db8e47",
          "summary": [],
          "status": "completed"
        },
        {
          "type": "message",
          "id": "rs_3b55ba4c-d90a-4e2d-91dc-baf355766a71",
          "role": "assistant",
          "content": [
            {
              "type": "output_text",
              "text": "Searching for the latest Grand Prix result to identify the winner and race date.",
              "annotations": [],
              "logprobs": []
            }
          ],
          "phase": "commentary",
          "status": "completed"
        },
        {
          "type": "web_search_call",
          "id": "ws_call_3e70e1d3-a384-4ab1-b572-216868adfabf",
          "status": "completed",
          "action": {
            "type": "search",
            "query": "most recent Formula 1 race winner latest Grand Prix result"
          }
        },
        {
          "type": "web_search_call",
          "id": "ws_call_534e35a9-0166-4a4b-a4fa-99b99aa0fbc8",
          "status": "completed",
          "action": {
            "type": "search",
            "query": "latest F1 race result December 2026 winner"
          }
        },
        {
          "type": "web_search_call",
          "id": "ws_call_ed4eaae2-13aa-4914-996e-d944d8fccebe",
          "status": "completed",
          "action": {
            "type": "search",
            "query": "site:formula1.com latest race results winner"
          }
        },
        {
          "type": "web_search_call",
          "id": "ws_call_0b28f705-8d24-45ec-a5a7-57e02ded4f2c",
          "status": "completed",
          "action": {
            "type": "search",
            "query": "2026 Formula 1 calendar results most recent race"
          }
        },
        {
          "type": "reasoning",
          "id": "rs_6b183ffd4b701f6ac89c4749:rs_54d800c1-b945-41b6-bb47-d75dafa31f08",
          "summary": [],
          "status": "completed"
        },
        {
          "type": "message",
          "id": "rs_08da46fa-da0f-42ff-a023-014d0e545a1a",
          "role": "assistant",
          "content": [
            {
              "type": "output_text",
              "text": "Initial results point to the Abu Dhabi season finale on Dec. 6. I'll open the official F1 report and results list to verify the winner and date directly.",
              "annotations": [],
              "logprobs": []
            }
          ],
          "phase": "commentary",
          "status": "completed"
        },
        {
          "type": "web_search_call",
          "id": "ws_call_b1bccfe9-e572-470f-adb3-94fd3efa2b44",
          "status": "completed",
          "action": {
            "type": "open_page",
            "url": "https://www.formula1.com/en/results/2026/races?ch=COWB&lead_source=web_f1core"
          }
        },
        {
          "type": "web_search_call",
          "id": "ws_call_2543c1ba-8130-44cf-b346-28b8cb8d5d28",
          "status": "completed",
          "action": {
            "type": "open_page",
            "url": "https://www.formula1.com/en/latest/article/verstappen-storms-to-sensational-victory-over-piastri-in-abu-dhabi-thriller.4tjWMYdxUNZVi4Rh1DttkW"
          }
        },
        {
          "type": "web_search_call",
          "id": "ws_call_2f9edfee-085f-4024-a4e9-f5e029f6af79",
          "status": "completed",
          "action": {
            "type": "open_page",
            "url": "https://fastestlap.com/news/2026-abu-dhabi-grand-prix-r-results/"
          }
        },
        {
          "type": "reasoning",
          "id": "rs_6b183ffd4b701f6ac89c4749:rs_3f8a1040-ea6f-46dc-b53f-ceeab3e833bf",
          "summary": [],
          "status": "completed"
        },
        {
          "type": "message",
          "id": "msg_fd6496f7-0924-4acb-a605-128ef965175a",
          "role": "assistant",
          "content": [
            {
              "type": "output_text",
              "text": "**Max Verstappen** won the most recent Formula 1 race, the Abu Dhabi Grand Prix, on **6 December 2026**.",
              "annotations": [
                {
                  "type": "url_citation",
                  "url": "https://fastestlap.com/news/2026-abu-dhabi-grand-prix-r-results/",
                  "start_index": 0,
                  "end_index": 104,
                  "title": "2026 Abu Dhabi Grand Prix Race results: Max Verstappen wins"
                }
              ],
              "logprobs": []
            }
          ],
          "status": "completed"
        }
      ],
      "status": "completed",
      "usage": {
        "input_tokens": 22856,
        "output_tokens": 1811,
        "total_tokens": 24667,
        "input_tokens_details": {
          "cached_tokens": 0
        },
        "output_tokens_details": {
          "reasoning_tokens": 1227
        }
      },
      "top_logprobs": 0,
      "temperature": 1,
      "top_p": 1,
      "safety_identifier": "user-1234",
      "service_tier": "default",
      "background": false,
      "tools": [
        {
          "type": "web_search"
        }
      ],
      "tool_choice": "auto",
      "truncation": "disabled",
      "completed_at": 1796751364,
      "error": null,
      "incomplete_details": null,
      "instructions": null,
      "parallel_tool_calls": true,
      "store": true
    }

## Parameters

Schema variant

ResponsesChat Completions

▶input

`one of`required

instructions

`string`

temperature

`number`minimum: 0maximum: 2

max_output_tokens

`number`exclusiveMinimum: 0

top_p

`number`minimum: 0maximum: 1

stream

`boolean`

▶tools[]

`array`

tool_choice

``

▶text{}

`object`

▶reasoning{}

`object`

▶messages[]

`array`required

temperature

`number`minimum: 0maximum: 2

max_tokens

`number`exclusiveMinimum: 0

max_completion_tokens

`number`exclusiveMinimum: 0

top_p

`number`minimum: 0maximum: 1

frequency_penalty

`number`minimum: -2maximum: 2

presence_penalty

`number`minimum: -2maximum: 2

stream

`boolean`

▶stream_options{}

`object`

▶tools[]

`array`

tool_choice

``

response_format

``

▶modalities[]

`array`

▶audio{}

`object`

reasoning_effort

`string`Optional reasoning control; availability and accepted values are model-dependent.

id

`string`

object

`string`const: response

created_at

`number`

model

`string`

▶output[]

`array`

output_text

`string`

status

`string`enum: in_progress, completed, failed, incomplete

▶usage{}

`object`

id

`string`

object

`string`

created

`number`

model

`string`

▶choices[]

`array`

▶usage{}

`object`

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/meta/muse-ember-1.1/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/meta/muse-ember-1.1/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/meta/muse-ember-1.1/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/meta/muse-ember-1.1/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
