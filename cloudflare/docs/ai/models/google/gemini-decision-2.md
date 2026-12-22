---
url: https://developers.cloudflare.com/ai/models/google/gemini-decision-2/
title: Gemini Decision 2 (Google) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:15.914628+00:00
---

# Gemini Decision 2 (Google) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/google/gemini-decision-2/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Google logo](https://examples.aig.cloudflare.com/provider-icons/google/brand-475df4ceb2e4354e.svg)![Google logo](https://examples.aig.cloudflare.com/provider-icons/google/brand-dark-553c4f8d640e5a3c.svg)

# Gemini Decision 2

Text Generation • Google

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`google/gemini-decision-2`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Gemini Decision 2 evaluates typed questions over shared text, images, audio, video, and PDFs, with higher accuracy and lower latency than Gemini Decision 1 at the same price. It returns calibrated yes/no probabilities across the full 0 to 1 range, choices, and rubric scores with spread-aware confidence, with zero output tokens.

Model Info|   
---|---  
Context Window[ ↗](https://developers.cloudflare.com/workers-ai/platform/glossary/)| 262,144 tokens  
Terms and License| [link ↗](https://aistudio.google.com/docs/terms)  
More information| [link ↗](https://aistudio.google.com/docs/models/gemini-decision-2)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Input| Output  
---|---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/google/brand-475df4ceb2e4354e.svg)![](https://examples.aig.cloudflare.com/provider-icons/google/brand-dark-553c4f8d640e5a3c.svg)[Google ↗](https://ai.google/)| `google-ai-studio`| $0.10| $0.00  
  
Token prices are in USD per 1M tokens.

## Usage
    
    
    const response = await env.AI.run(
      'google/gemini-decision-2',
      {
        input: 'The blue mug I ordered on Monday arrived cracked on Wednesday.',
        questions: { is_damaged: { type: 'noul', instructions: 'Did the item arrive damaged?' } },
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/gemini-decision-2",
      "input": {
        "input": "The blue mug I ordered on Monday arrived cracked on Wednesday.",
        "questions": {
          "is_damaged": {
            "type": "noul",
            "instructions": "Did the item arrive damaged?"
          }
        }
      }
    }'
    
    
    {
      "answers": {
        "is_damaged": {
          "confidence": 0.9962872403319498,
          "noul": 0.9962872403319498,
          "type": "noul"
        }
      },
      "usage": {
        "total_tokens": 80,
        "total_input_tokens": 80,
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 80
          }
        ],
        "total_output_tokens": 0
      }
    }

## Examples

**Route and score a support ticket** — Ask independent yes/no, choice, and score questions over the same input.
    
    
    const response = await env.AI.run(
      'google/gemini-decision-2',
      {
        input: [
          { type: 'text', text: 'Customer tier: Gold. Order: headphones, $240.\n' },
          {
            type: 'text',
            text: 'Audio cuts out on the left earcup. Fix it today or I cancel my membership.',
          },
        ],
        questions: {
          is_defect: {
            type: 'noul',
            instructions: 'Is the customer reporting a hardware defect?',
            criteria: {
              true_description: 'The product itself is broken or faulty.',
              false_description: 'A preference, sizing, shipping, or pricing complaint.',
            },
          },
          department: {
            type: 'choice',
            instructions: 'Which department should handle this request?',
            criteria: {
              billing: 'Payments, invoices, and refunds.',
              technical: 'Problems using the product or hardware faults.',
              shipping: 'Delivery and tracking.',
              other: 'Anything outside these categories.',
            },
          },
          churn_risk: {
            type: 'score',
            instructions: 'How likely is the customer to churn if this issue is not resolved?',
            criteria: [
              'No churn signal',
              'Mild frustration',
              'Mentions alternatives',
              'Threatens to cancel',
            ],
          },
        },
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/gemini-decision-2",
      "input": {
        "input": [
          {
            "type": "text",
            "text": "Customer tier: Gold. Order: headphones, $240.\n"
          },
          {
            "type": "text",
            "text": "Audio cuts out on the left earcup. Fix it today or I cancel my membership."
          }
        ],
        "questions": {
          "is_defect": {
            "type": "noul",
            "instructions": "Is the customer reporting a hardware defect?",
            "criteria": {
              "true_description": "The product itself is broken or faulty.",
              "false_description": "A preference, sizing, shipping, or pricing complaint."
            }
          },
          "department": {
            "type": "choice",
            "instructions": "Which department should handle this request?",
            "criteria": {
              "billing": "Payments, invoices, and refunds.",
              "technical": "Problems using the product or hardware faults.",
              "shipping": "Delivery and tracking.",
              "other": "Anything outside these categories."
            }
          },
          "churn_risk": {
            "type": "score",
            "instructions": "How likely is the customer to churn if this issue is not resolved?",
            "criteria": [
              "No churn signal",
              "Mild frustration",
              "Mentions alternatives",
              "Threatens to cancel"
            ]
          }
        }
      }
    }'
    
    
    {
      "answers": {
        "churn_risk": {
          "confidence": 0.8139492832178017,
          "score": 2.8393654622739724,
          "probabilities": {
            "0": 0.0047121529785068145,
            "1": 0.019877951438613692,
            "2": 0.10674217591327985,
            "3": 0.8686677196695997
          },
          "legend": {
            "0": "No churn signal",
            "1": "Mild frustration",
            "2": "Mentions alternatives",
            "3": "Threatens to cancel"
          },
          "type": "score"
        },
        "department": {
          "confidence": 0.8974641711334689,
          "choice": "technical",
          "probabilities": {
            "technical": 0.8974641711334689,
            "other": 0.04490467029233647,
            "shipping": 0.012860499680391211,
            "billing": 0.04477065889380339
          },
          "type": "choice"
        },
        "is_defect": {
          "confidence": 0.9871298833601613,
          "noul": 0.9871298833601613,
          "type": "noul"
        }
      },
      "usage": {
        "total_tokens": 295,
        "total_input_tokens": 295,
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 295
          }
        ],
        "total_output_tokens": 0
      }
    }

**Evaluate an audio recording** — Evaluate spoken content and delivery directly from an audio URL.
    
    
    const response = await env.AI.run(
      'google/gemini-decision-2',
      {
        input: {
          type: 'audio',
          uri: 'https://storage.googleapis.com/generativeai-downloads/audio/rehearsing.wav',
          mime_type: 'audio/wav',
        },
        questions: {
          mentions_launch: {
            type: 'noul',
            instructions: 'Is the speaker talking about a product campaign launch?',
          },
          delivery: {
            type: 'score',
            instructions: 'How fluent and prepared does the speaker sound?',
            criteria: [
              'Hesitant, searching for notes, or self-correcting.',
              'Mostly steady with minor pauses.',
              'Polished, fluent, and confident throughout.',
            ],
          },
        },
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/gemini-decision-2",
      "input": {
        "input": {
          "type": "audio",
          "uri": "https://storage.googleapis.com/generativeai-downloads/audio/rehearsing.wav",
          "mime_type": "audio/wav"
        },
        "questions": {
          "mentions_launch": {
            "type": "noul",
            "instructions": "Is the speaker talking about a product campaign launch?"
          },
          "delivery": {
            "type": "score",
            "instructions": "How fluent and prepared does the speaker sound?",
            "criteria": [
              "Hesitant, searching for notes, or self-correcting.",
              "Mostly steady with minor pauses.",
              "Polished, fluent, and confident throughout."
            ]
          }
        }
      }
    }'
    
    
    {
      "answers": {
        "mentions_launch": {
          "confidence": 0.8678470306819983,
          "noul": 0.8678470306819983,
          "type": "noul"
        },
        "delivery": {
          "confidence": 0.7986360174629386,
          "score": 0.11237790553934082,
          "probabilities": {
            "0": 0.8959233648760642,
            "1": 0.09577536470853093,
            "2": 0.008301270415404946
          },
          "legend": {
            "0": "Hesitant, searching for notes, or self-correcting.",
            "1": "Mostly steady with minor pauses.",
            "2": "Polished, fluent, and confident throughout."
          },
          "type": "score"
        }
      },
      "usage": {
        "total_tokens": 2140,
        "total_input_tokens": 2140,
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 290
          },
          {
            "modality": "audio",
            "tokens": 1850
          }
        ],
        "total_output_tokens": 0
      }
    }

## Parameters

▶input

`one of`required

▶questions{}

`object`required

▶answers{}

`object`

▶usage{}

`object`

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/google/gemini-decision-2/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/google/gemini-decision-2/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/google/gemini-decision-2/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/google/gemini-decision-2/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
