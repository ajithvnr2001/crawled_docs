---
url: https://developers.cloudflare.com/changelog/post/2026-12-09-createai-clef-decisions/
title: createAI answers Clef decisions with ai.decision() \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:55.844289+00:00
---

# createAI answers Clef decisions with ai.decision() · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-09-createai-clef-decisions/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 9, 2026

## createAI answers Clef decisions with ai.decision()

[Agents](https://developers.cloudflare.com/agents/)[Workers AI](https://developers.cloudflare.com/workers-ai/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Agents SDK v0.35.1 adds `ai.decision(modelId, options?)` (alias `ai.decisionModel()`) to [`createAI`](https://developers.cloudflare.com/agents/models/ai-sdk/). Pass the model it returns to `experimental_decide` to ask [Workers AI decision models](https://developers.cloudflare.com/workers-ai/concepts/decision-models/) ([`@cf/cloudflare/clef`](https://developers.cloudflare.com/workers-ai/models/clef/) and [`@cf/cloudflare/clef-flash`](https://developers.cloudflare.com/workers-ai/models/clef-flash/)) typed questions about one shared state. `ai.decision()` is experimental and may change in a minor release.

npmyarnpnpmbun
    
    
    npm i agents@latest ai@latest @ai-sdk/provider@latest
    
    
    yarn add agents@latest ai@latest @ai-sdk/provider@latest
    
    
    pnpm add agents@latest ai@latest @ai-sdk/provider@latest
    
    
    bun add agents@latest ai@latest @ai-sdk/provider@latest

`ai.decision()` requires `ai@7.0.133` or later and `@ai-sdk/provider@4.0.22` or later.
    
    
    import { createAI } from "agents/models/ai-sdk";
    import { experimental_decide as decide } from "ai";
    
    export default {
    	async fetch(request, env) {
    		const ai = createAI({ binding: env.AI });
    
    		const { answers } = await decide({
    			model: ai.decision("@cf/cloudflare/clef"),
    			state: await request.text(),
    			questions: {
    				urgent: { type: "boolean", instructions: "Is this urgent?" },
    				team: {
    					type: "choice",
    					instructions: "Which team should handle it?",
    					criteria: { billing: "Payments", technical: "Outages and errors" },
    				},
    				severity: {
    					type: "score",
    					instructions: "How severe is the customer impact?",
    					criteria: ["None", "Minor", "Major", "Critical"],
    				},
    			},
    		});
    
    		return Response.json({
    			urgent: answers.urgent.probability,
    			team: answers.team.choice,
    			severity: answers.severity.score,
    		});
    	},
    };
    
    
    import { createAI } from "agents/models/ai-sdk";
    import { experimental_decide as decide } from "ai";
    
    export default {
    	async fetch(request: Request, env: Env) {
    		const ai = createAI({ binding: env.AI });
    
    		const { answers } = await decide({
    			model: ai.decision("@cf/cloudflare/clef"),
    			state: await request.text(),
    			questions: {
    				urgent: { type: "boolean", instructions: "Is this urgent?" },
    				team: {
    					type: "choice",
    					instructions: "Which team should handle it?",
    					criteria: { billing: "Payments", technical: "Outages and errors" },
    				},
    				severity: {
    					type: "score",
    					instructions: "How severe is the customer impact?",
    					criteria: ["None", "Minor", "Major", "Critical"],
    				},
    			},
    		});
    
    		return Response.json({
    			urgent: answers.urgent.probability,
    			team: answers.team.choice,
    			severity: answers.severity.score,
    		});
    	},
    };

#### What you get

  * **Three question types.** Ask `boolean`, `choice`, and `score` questions about one shared state. A `boolean` answer's `probability` is P(yes).
  * **Text, JSON, and image state.** Pass text, JSON, or a list of parts, including up to four PNG, JPEG, or WebP images. From `ai@7.0.172`, an image given by URL is fetched only when you pass `experimental_download`.
  * **Confidence and score legends.** Read each answer's `confidence` (and, for a score, its `legend`) from `providerMetadata.cloudflare.answers`. Probabilities and scores are rounded to four decimals.
  * **Fallback and gateway options.** Configure `fallback: ["@cf/cloudflare/clef-flash"]`, gateway options, and per-call `providerOptions` as on the other modality methods.



#### Limits

  * **Required instructions.** Every question requires non-empty `instructions`, or `ai.decision()` throws a `TypeError` before any request.
  * **Strict state validation.** A state part Clef cannot read (a non-image file, an unsupported image type such as GIF, more than four images, or a URL image that was not downloaded) throws before any request rather than being dropped.
  * **Unsupported call options.** `maxOutputTokens` and `reasoning` are not sent and come back in `warnings`.



For more information, refer to [Decide with Clef](https://developers.cloudflare.com/agents/models/ai-sdk/#decide-with-clef).
