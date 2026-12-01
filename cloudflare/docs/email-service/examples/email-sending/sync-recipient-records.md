---
url: https://developers.cloudflare.com/email-service/examples/email-sending/sync-recipient-records/
title: Sync recipient records \u00b7 Cloudflare Email Service docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:53.203615+00:00
---

# Sync recipient records · Cloudflare Email Service docs

> Source: https://developers.cloudflare.com/email-service/examples/email-sending/sync-recipient-records/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Email Service](https://developers.cloudflare.com/email-service/)
  3. /…

Examples

  4. /Email sending
  5. /Sync recipient records



# Sync recipient records

Synchronize application recipient records with Email Sending lifecycle events.

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrepare the resourcesReview the event flowChoose removal eventsCreate the queue and subscriptionConfigure the WorkerAdd the queue consumerDeploy the WorkerNext steps

Use [Email Sending event subscriptions](https://developers.cloudflare.com/email-service/reference/event-subscriptions/) to update application records after delivery problems. This example uses [Cloudflare Queues](https://developers.cloudflare.com/queues/) and [Workers KV](https://developers.cloudflare.com/kv/) to remove recipients from transactional notifications.

Suppression lists

Email Sending automatically [suppresses](https://developers.cloudflare.com/email-service/concepts/suppressions/) hard bounces and spam complaints. This example also prevents your application from selecting those recipients.

Workers KV is eventually consistent. Deletions can take 60 seconds or longer to appear in other locations.

## Prepare the resources

Before you begin:

  * Enable an [Email Sending domain](https://developers.cloudflare.com/email-service/configuration/domains/).
  * Create a [Worker project](https://developers.cloudflare.com/workers/get-started/guide/).
  * Create a [Workers KV namespace](https://developers.cloudflare.com/kv/get-started/#2-create-a-kv-namespace).



Store each eligible recipient address as a key in KV. The value can contain notification preferences or related metadata.

## Review the event flow

  1. Email Sending publishes bounce and complaint events.
  2. A queue delivers those events to a Worker.
  3. The Worker removes ineligible recipient records from KV.



## Choose removal events

Remove records for every `message.complained` event. These events indicate that a recipient reported the message as spam.

Remove bounced records only when `payload.bounce.type` is `"hard"`. Temporary failures produce `message.deferred` events while retries remain. Exhausted temporary retries can produce `message.bounced` events with a `"soft"` bounce type.

For payload details, refer to [Available Email Sending events](https://developers.cloudflare.com/email-service/reference/event-subscriptions/#available-email-sending-events).

## Create the queue and subscription

Create a queue and subscribe it to your sending domain:

  1. In the Cloudflare dashboard, go to the **Queues** page. Create a queue named `email-events`.

[ Go to **Queues** ↗ ](https://dash.cloudflare.com/?to=/:account/workers/queues)
  2. Select `email-events`, then select **Subscriptions** > **Subscribe to events**.

  3. Enter a subscription name and select **Email Sending** as the source.

  4. Select your sending domain and the `message.bounced` and `message.complained` events.

  5. Select **Subscribe**.




## Configure the Worker

Bind the KV namespace and register the Worker as the queue consumer:
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "name": "recipient-record-sync",
      "main": "src/index.ts",
      "upload_source_maps": true,
      // Set this to today's date
      "compatibility_date": "2026-12-01",
      "kv_namespaces": [
        {
          "binding": "RECIPIENTS",
          "id": "<RECIPIENTS_KV_NAMESPACE_ID>"
        }
      ],
      "queues": {
        "consumers": [
          {
            "queue": "email-events",
            "max_batch_size": 10,
            "max_retries": 3,
            "dead_letter_queue": "email-events-dlq"
          }
        ]
      }
    }
    
    
    name = "recipient-record-sync"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-01"
    
    [[kv_namespaces]]
    binding = "RECIPIENTS"
    id = "<RECIPIENTS_KV_NAMESPACE_ID>"
    
    [[queues.consumers]]
    queue = "email-events"
    max_batch_size = 10
    max_retries = 3
    dead_letter_queue = "email-events-dlq"

The configuration creates `email-events-dlq` during deployment. Queues moves events there after three retries.

## Add the queue consumer

The [`queue()` handler](https://developers.cloudflare.com/queues/configuration/javascript-apis/#consumer) processes each event independently. It deletes applicable recipient records and retries failed KV operations.

src/index.jsjs
    
    
    export default {
    	async queue(batch, env) {
    		for (const message of batch.messages) {
    			try {
    				const event = message.body;
    
    				if (shouldRemove(event)) {
    					await removeRecipient(env, event);
    				}
    
    				message.ack();
    			} catch (error) {
    				console.error("Failed to process Email Sending event", {
    					eventId: message.body.payload.eventId,
    					error,
    				});
    				message.retry();
    			}
    		}
    	},
    };
    
    function shouldRemove(event) {
    	if (event.type === "cf.email.sending.message.complained") {
    		return true;
    	}
    
    	return (
    		event.type === "cf.email.sending.message.bounced" &&
    		event.payload.bounce?.type === "hard"
    	);
    }
    
    async function removeRecipient(env, event) {
    	await env.RECIPIENTS.delete(event.payload.recipient);
    	console.log("Removed recipient record", {
    		eventId: event.payload.eventId,
    		reason: event.type,
    	});
    }

src/index.tsts
    
    
    interface Env {
    	RECIPIENTS: KVNamespace;
    }
    
    interface EmailSendingEvent {
    	type:
    		| "cf.email.sending.message.bounced"
    		| "cf.email.sending.message.complained";
    	payload: {
    		eventId: string;
    		recipient: string;
    		bounce?: {
    			type: "hard" | "soft";
    		};
    	};
    }
    
    export default {
    	async queue(batch, env): Promise<void> {
    		for (const message of batch.messages) {
    			try {
    				const event = message.body;
    
    				if (shouldRemove(event)) {
    					await removeRecipient(env, event);
    				}
    
    				message.ack();
    			} catch (error) {
    				console.error("Failed to process Email Sending event", {
    					eventId: message.body.payload.eventId,
    					error,
    				});
    				message.retry();
    			}
    		}
    	},
    } satisfies ExportedHandler<Env, EmailSendingEvent>;
    
    function shouldRemove(event: EmailSendingEvent): boolean {
    	if (event.type === "cf.email.sending.message.complained") {
    		return true;
    	}
    
    	return (
    		event.type === "cf.email.sending.message.bounced" &&
    		event.payload.bounce?.type === "hard"
    	);
    }
    
    async function removeRecipient(
    	env: Env,
    	event: EmailSendingEvent,
    ): Promise<void> {
    	await env.RECIPIENTS.delete(event.payload.recipient);
    	console.log("Removed recipient record", {
    		eventId: event.payload.eventId,
    		reason: event.type,
    	});
    }

This example deletes keys from KV directly, which works for one-way opt-out lists where removed addresses are not re-added.

Re-opt-in and duplicate delivery

Cloudflare Queues uses [at-least-once delivery](https://developers.cloudflare.com/queues/reference/delivery-guarantees/), so a consumer can receive the same event more than once. If your application lets a recipient opt in again after a bounce or complaint (refer to [Suppression lists](https://developers.cloudflare.com/email-service/concepts/suppressions/)), an unconditional `RECIPIENTS.delete()` can remove the newly opted-in record when a queue message replays or a delayed complaint arrives for an earlier email.

For re-opt-in workflows, use a strongly consistent store such as [D1](https://developers.cloudflare.com/d1/) or [Durable Objects](https://developers.cloudflare.com/durable-objects/) instead of unconditional KV deletes. Track processed `payload.eventId` values to deduplicate replays, and correlate `payload.messageId` (and `metadata.eventTimestamp`) against the time the recipient opted in before removing eligibility.

The handler acknowledges each successful message. Failed operations move to the [dead letter queue](https://developers.cloudflare.com/queues/configuration/dead-letter-queues/) after three retries.

## Deploy the Worker

Deploy the Worker and its queue consumer configuration:

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

Monitor the dead letter queue for failed events. Reprocess them after fixing the underlying error.

## Next steps

  * [Event subscriptions](https://developers.cloudflare.com/email-service/reference/event-subscriptions/) — review event schemas.
  * [Suppression lists](https://developers.cloudflare.com/email-service/concepts/suppressions/) — understand automatic suppressions.
  * [Queues retries](https://developers.cloudflare.com/queues/configuration/batching-retries/) — control message retries.
  * [Workers KV consistency](https://developers.cloudflare.com/kv/concepts/how-kv-works/#consistency) — account for propagation delays.



[PreviousSend email over SMTP](https://developers.cloudflare.com/email-service/examples/email-sending/smtp/)[NextEmail storage and processing](https://developers.cloudflare.com/email-service/examples/email-routing/email-storage/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/email-service/examples/email-sending/sync-recipient-records.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
