---
url: https://developers.cloudflare.com/stream/examples/summarize-videos-with-workers-ai/
title: Summarize videos with Workers AI \u00b7 Cloudflare Stream docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:42.888856+00:00
---

# Summarize videos with Workers AI · Cloudflare Stream docs

> Source: https://developers.cloudflare.com/stream/examples/summarize-videos-with-workers-ai/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Stream](https://developers.cloudflare.com/stream/)
  3. /[Examples](https://developers.cloudflare.com/stream/examples/)
  4. /Summarize videos with Workers AI



# Summarize videos with Workers AI

Generate captions for every new Stream video and summarize them with Workers AI, using event subscriptions and Queues.

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create a queue and a KV namespace2\. Create a Worker3\. Configure the Worker4\. Write the queue handler5\. Deploy the Worker6\. Subscribe the queue to Stream events7\. Test

This example writes a text summary of every video you upload to Stream. You can show the summary on a video page, use it as a description, or index it for search.

We'll create a Worker that listens to two [Stream events](https://developers.cloudflare.com/stream/event-subscriptions/):

  1. `video_state.ready`: When a video finishes processing, the Worker will [generate captions](https://developers.cloudflare.com/stream/edit-videos/adding-captions/#generate-a-caption) via the Workers bindings.
  2. `caption.ready`: When the captions are ready, the Worker downloads the transcript, summarizes it with [Workers AI](https://developers.cloudflare.com/workers-ai/), and stores the summary in [Workers KV](https://developers.cloudflare.com/kv/).



By using event subscriptions, the worker will receive events as each step occurs rather than polling.

## Prerequisites

  * A [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up) with Stream enabled
  * The [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/)



## 1\. Create a queue and a KV namespace

Create the queue that receives Stream events:

npmyarnpnpm
    
    
    npx wrangler queues create stream-summaries
    
    
    yarn wrangler queues create stream-summaries
    
    
    pnpm wrangler queues create stream-summaries

Create a KV namespace to store the summaries:

npmyarnpnpm
    
    
    npx wrangler kv namespace create SUMMARIES
    
    
    yarn wrangler kv namespace create SUMMARIES
    
    
    pnpm wrangler kv namespace create SUMMARIES

Copy the `id` from the output. You will use it in step 3.

## 2\. Create a Worker

Create a new Worker project with C3 (`create-cloudflare` CLI):

npmyarnpnpm
    
    
    npm create cloudflare@latest -- stream-summaries
    
    
    yarn create cloudflare stream-summaries
    
    
    pnpm create cloudflare@latest stream-summaries

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



Then, move into your new project directory:
    
    
    cd stream-summaries

## 3\. Configure the Worker

In your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/), add the queue consumer and the KV, Stream, and Workers AI bindings. Replace `<KV_NAMESPACE_ID>` with the ID from step 1.
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "stream-summaries",
    	"main": "src/index.ts",
    	// Set this to today's date
    	"compatibility_date": "2026-12-04",
    	"queues": {
    		"consumers": [{ "queue": "stream-summaries", "max_retries": 5 }],
    	},
    	"kv_namespaces": [{ "binding": "SUMMARIES", "id": "<KV_NAMESPACE_ID>" }],
    	"stream": { "binding": "STREAM" },
    	"ai": { "binding": "AI" },
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "stream-summaries"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-04"
    
    [[queues.consumers]]
    queue = "stream-summaries"
    max_retries = 5
    
    [[kv_namespaces]]
    binding = "SUMMARIES"
    id = "<KV_NAMESPACE_ID>"
    
    [stream]
    binding = "STREAM"
    
    [ai]
    binding = "AI"

## 4\. Write the queue handler

Replace the contents of `src/index.ts` with the following code:

src/index.tsts
    
    
    interface StreamEvent {
    	type: "cf.stream.video_state.ready" | "cf.stream.caption.ready";
    	payload: {
    		id?: string;
    		videoId?: string;
    		language?: string;
    	};
    }
    
    const LANGUAGE = "en";
    
    // Keep only the spoken text from a WebVTT file.
    function vttToText(vtt: string): string {
    	return vtt
    		.split("\n")
    		.filter(
    			(line) =>
    				line &&
    				line !== "WEBVTT" &&
    				!line.includes("-->") &&
    				!/^\d+$/.test(line),
    		)
    		.join(" ");
    }
    
    async function requestCaptions(videoId: string, env: Env) {
    	const video = env.STREAM.video(videoId);
    	// Skip videos that already have captions, for example when the event is delivered twice.
    	const existing = await video.captions.list(LANGUAGE);
    	if (existing.length === 0) {
    		await video.captions.generate(LANGUAGE);
    	}
    }
    
    async function summarize(videoId: string, env: Env) {
    	const vtt = await env.STREAM.video(videoId).captions.get(LANGUAGE);
    	const transcript = vttToText(await new Response(vtt).text());
    
    	const result = await env.AI.run("@cf/google/gemma-4-26b-a4b-it", {
    		messages: [
    			{
    				role: "system",
    				content:
    					"Summarize the transcript of a video in three sentences. Return only the summary.",
    			},
    			{ role: "user", content: transcript },
    		],
    		chat_template_kwargs: { enable_thinking: false },
    	});
    
    	const summary = result.choices[0].message.content;
    	if (!summary) {
    		throw new Error("The model returned an empty summary");
    	}
    	await env.SUMMARIES.put(videoId, summary);
    }
    
    export default {
    	async queue(batch, env): Promise<void> {
    		for (const message of batch.messages) {
    			const { type, payload } = message.body;
    
    			try {
    				if (type === "cf.stream.video_state.ready") {
    					await requestCaptions(payload.id!, env);
    				} else if (
    					type === "cf.stream.caption.ready" &&
    					payload.language === LANGUAGE
    				) {
    					await summarize(payload.videoId!, env);
    				}
    				message.ack();
    			} catch (error) {
    				console.error(`Failed to handle ${type}`, error);
    				message.retry({ delaySeconds: 30 });
    			}
    		}
    	},
    } satisfies ExportedHandler<Env, StreamEvent>;

Run the following command to generate the `Env` type for your bindings:

npmyarnpnpm
    
    
    npx wrangler types
    
    
    yarn wrangler types
    
    
    pnpm wrangler types

## 5\. Deploy the Worker

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

## 6\. Subscribe the queue to Stream events

npmyarnpnpm
    
    
    npx wrangler queues subscription create stream-summaries --source stream --events video_state.ready,caption.ready
    
    
    yarn wrangler queues subscription create stream-summaries --source stream --events video_state.ready,caption.ready
    
    
    pnpm wrangler queues subscription create stream-summaries --source stream --events video_state.ready,caption.ready

## 7\. Test

[Upload a video](https://developers.cloudflare.com/stream/uploading-videos/) with spoken English. After the video finishes processing and Stream generates captions, read the summary from KV:

npmyarnpnpm
    
    
    npx wrangler kv key get <VIDEO_ID> --binding SUMMARIES --remote
    
    
    yarn wrangler kv key get <VIDEO_ID> --binding SUMMARIES --remote
    
    
    pnpm wrangler kv key get <VIDEO_ID> --binding SUMMARIES --remote

To watch events as the Worker processes them, run the following command:

npmyarnpnpm
    
    
    npx wrangler tail stream-summaries
    
    
    yarn wrangler tail stream-summaries
    
    
    pnpm wrangler tail stream-summaries

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/stream/examples/summarize-videos-with-workers-ai.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
