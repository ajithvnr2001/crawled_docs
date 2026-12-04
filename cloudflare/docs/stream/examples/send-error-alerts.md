---
url: https://developers.cloudflare.com/stream/examples/send-error-alerts/
title: Send Stream error alerts \u00b7 Cloudflare Stream docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:42.668690+00:00
---

# Send Stream error alerts · Cloudflare Stream docs

> Source: https://developers.cloudflare.com/stream/examples/send-error-alerts/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Stream](https://developers.cloudflare.com/stream/)
  3. /[Examples](https://developers.cloudflare.com/stream/examples/)
  4. /Send Stream error alerts



# Send Stream error alerts

Use event subscriptions and Queues to send an alert to your own endpoint when a video or live input fails.

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create a queue2\. Create a Worker3\. Configure the Worker4\. Write the queue handler5\. Deploy the Worker6\. Subscribe the queue to error events7\. Test

This example uses [event subscriptions](https://developers.cloudflare.com/stream/event-subscriptions/) to send two Stream events, `video_state.errored` and `live_input.errored`, to a queue. A Worker reads the queue and forwards each error to an alert endpoint, such as a chat webhook or an incident management service.

## Prerequisites

  * A [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up) with Stream enabled
  * The [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/)
  * An HTTPS endpoint that accepts JSON `POST` requests



## 1\. Create a queue

npmyarnpnpm
    
    
    npx wrangler queues create stream-alerts
    
    
    yarn wrangler queues create stream-alerts
    
    
    pnpm wrangler queues create stream-alerts

## 2\. Create a Worker

Create a new Worker project with C3 (`create-cloudflare` CLI):

npmyarnpnpm
    
    
    npm create cloudflare@latest -- stream-alerts
    
    
    yarn create cloudflare stream-alerts
    
    
    pnpm create cloudflare@latest stream-alerts

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



Then, move into your new project directory:
    
    
    cd stream-alerts

## 3\. Configure the Worker

In your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/), register the Worker as a consumer of the queue:
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "stream-alerts",
    	"main": "src/index.ts",
    	// Set this to today's date
    	"compatibility_date": "2026-12-04",
    	"queues": {
    		"consumers": [{ "queue": "stream-alerts" }],
    	},
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "stream-alerts"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-04"
    
    [[queues.consumers]]
    queue = "stream-alerts"

Store the endpoint URL as a [secret](https://developers.cloudflare.com/workers/configuration/secrets/):

npmyarnpnpm
    
    
    npx wrangler secret put ALERT_WEBHOOK_URL
    
    
    yarn wrangler secret put ALERT_WEBHOOK_URL
    
    
    pnpm wrangler secret put ALERT_WEBHOOK_URL

## 4\. Write the queue handler

Replace the contents of `src/index.ts` with the following code:

src/index.tsts
    
    
    interface StreamErrorEvent {
    	type: "cf.stream.video_state.errored" | "cf.stream.live_input.errored";
    	payload: {
    		id: string;
    		status: string | { errorReasonCode: string; errorReasonText: string };
    	};
    	metadata: {
    		eventTimestamp: string;
    	};
    }
    
    export default {
    	async queue(batch, env): Promise<void> {
    		for (const message of batch.messages) {
    			const { type, payload, metadata } = message.body;
    
    			const response = await fetch(env.ALERT_WEBHOOK_URL, {
    				method: "POST",
    				headers: { "content-type": "application/json" },
    				body: JSON.stringify({
    					event: type,
    					id: payload.id,
    					reason: payload.status,
    					timestamp: metadata.eventTimestamp,
    				}),
    			});
    
    			if (response.ok) {
    				message.ack();
    			} else {
    				console.error(`Alert endpoint returned ${response.status}`);
    				message.retry({ delaySeconds: 30 });
    			}
    		}
    	},
    } satisfies ExportedHandler<Env, StreamErrorEvent>;

If your service expects a specific request format, change the `body`. For example, [Slack incoming webhooks ↗︎](https://api.slack.com/messaging/webhooks) expect a `text` field, and [Discord webhooks ↗︎](https://discord.com/developers/docs/resources/webhook#execute-webhook) expect a `content` field.

Run the following command to generate the `Env` type for your secret:

npmyarnpnpm
    
    
    npx wrangler types
    
    
    yarn wrangler types
    
    
    pnpm wrangler types

## 5\. Deploy the Worker

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

## 6\. Subscribe the queue to error events

npmyarnpnpm
    
    
    npx wrangler queues subscription create stream-alerts --source stream --events video_state.errored,live_input.errored
    
    
    yarn wrangler queues subscription create stream-alerts --source stream --events video_state.errored,live_input.errored
    
    
    pnpm wrangler queues subscription create stream-alerts --source stream --events video_state.errored,live_input.errored

## 7\. Test

[Upload](https://developers.cloudflare.com/stream/uploading-videos/) a file that is not a video, such as a text file renamed to `.mp4`. Stream sends `video_state.errored`, and your endpoint receives a request body similar to the following:
    
    
    {
    	"event": "video_state.errored",
    	"id": "6b9e68b07dfee8cc2d116e4c51d6a957",
    	"reason": "ERR_NON_VIDEO: The file was not recognized as a valid video file.",
    	"timestamp": "2026-12-01T02:41:03.208Z"
    }

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/stream/examples/send-error-alerts.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
