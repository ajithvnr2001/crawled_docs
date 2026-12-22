---
url: https://developers.cloudflare.com/r2/buckets/event-notifications/
title: Event notifications \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:16.458016+00:00
---

# Event notifications · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/buckets/event-notifications/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /[Buckets](https://developers.cloudflare.com/r2/buckets/)
  4. /Event notifications



# Event notifications

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewGet started with event notifications Prerequisites Enable event notifications via Dashboard Enable event notifications via CLIEvent notification rulesEvent typesMessage format PropertiesNotes

Event notifications send messages to your [queue](https://developers.cloudflare.com/queues/) when data in your R2 bucket changes. You can consume these messages with a [consumer Worker](https://developers.cloudflare.com/queues/reference/how-queues-works/#create-a-consumer-worker) or [pull over HTTP](https://developers.cloudflare.com/queues/configuration/pull-consumers/) from outside of Cloudflare Workers.

## Get started with event notifications

### Prerequisites

Before getting started, you will need:

  * An existing R2 bucket. If you do not already have an existing R2 bucket, refer to [Create buckets](https://developers.cloudflare.com/r2/buckets/create-buckets/).
  * An existing queue. If you do not already have a queue, refer to [Create a queue](https://developers.cloudflare.com/queues/get-started/#2-create-a-queue).
  * A [consumer Worker](https://developers.cloudflare.com/queues/reference/how-queues-works/#create-a-consumer-worker) or [HTTP pull](https://developers.cloudflare.com/queues/configuration/pull-consumers/) enabled on your Queue.



### Enable event notifications via Dashboard

  1. In the Cloudflare dashboard, go to the **R2 object storage** page.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/overview)
  2. Select the bucket you'd like to add an event notification rule to.

  3. Switch to the **Settings** tab, then scroll down to the **Event notifications** card.

  4. Select **Add notification** and choose the queue you'd like to receive notifications and the [type of events](https://developers.cloudflare.com/r2/buckets/event-notifications/#event-types) that will trigger them.

  5. Select **Add notification**.




### Enable event notifications via CLI

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. [Install the Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and log in to your Cloudflare account:
         
         cf auth login

  2. Find your queue ID with `cf queues list`, then add [event notification rules](https://developers.cloudflare.com/r2/buckets/event-notifications/#event-notification-rules) with [`cf r2 buckets event-notifications create`](https://developers.cloudflare.com/r2/reference/cli-commands/#cf-r2-buckets-event-notifications-create). Specify trigger actions (such as `PutObject`, `CopyObject`, `CompleteMultipartUpload`, `DeleteObject`, or `LifecycleDeletion`) in `--rules`. For an unfiltered rule, use this command. To filter by prefix or suffix, use one of the examples after this step instead.
         
         cf r2 buckets event-notifications create <QUEUE_ID> \
           --bucket-name <BUCKET_NAME> \
           --rules '[{"actions":["PutObject","CopyObject","CompleteMultipartUpload"]}]'




The `create` command adds rules rather than replacing them. If you already added an unfiltered rule for the same queue and actions, R2 rejects a filtered rule that overlaps it. Find the unfiltered rule's ID, then [delete only that rule](https://developers.cloudflare.com/r2/reference/cli-commands/#cf-r2-buckets-event-notifications-delete). Omitting `--rule-ids` deletes all rules for that bucket and queue.
    
    
    cf r2 buckets event-notifications get <QUEUE_ID> --bucket-name <BUCKET_NAME>
    cf r2 buckets event-notifications delete <QUEUE_ID> --bucket-name <BUCKET_NAME> --rule-ids <RULE_ID>

To filter by `prefix` or `suffix`, choose one of these examples or pass the contents of a JSON file with `--rules "$(cat rules.json)"`:
    
    
    # Filter using prefix
    cf r2 buckets event-notifications create <QUEUE_ID> \
      --bucket-name <BUCKET_NAME> \
      --rules '[{"actions":["PutObject","CopyObject","CompleteMultipartUpload"],"prefix":"<PREFIX_VALUE>"}]'
    
    # Filter using suffix
    cf r2 buckets event-notifications create <QUEUE_ID> \
      --bucket-name <BUCKET_NAME> \
      --rules '[{"actions":["PutObject","CopyObject","CompleteMultipartUpload"],"suffix":"<SUFFIX_VALUE>"}]'
    
    # Filter using both prefix and suffix
    cf r2 buckets event-notifications create <QUEUE_ID> \
      --bucket-name <BUCKET_NAME> \
      --rules '[{"actions":["PutObject","CopyObject","CompleteMultipartUpload"],"prefix":"<PREFIX_VALUE>","suffix":"<SUFFIX_VALUE>"}]'

Wrangler

  1. Install [`npm` ↗︎](https://docs.npmjs.com/getting-started) and [Wrangler, the Developer Platform CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/).

  2. Log in to Wrangler with the [`wrangler login` command](https://developers.cloudflare.com/workers/wrangler/commands/general/#login).

  3. Add an [event notification rule](https://developers.cloudflare.com/r2/buckets/event-notifications/#event-notification-rules) to your bucket by running the [`r2 bucket notification create` command](https://developers.cloudflare.com/workers/wrangler/commands/r2/#r2-bucket-notification-create):
         
         npx wrangler r2 bucket notification create <BUCKET_NAME> --event-type <EVENT_TYPE> --queue <QUEUE_NAME>




To add filtering based on `prefix` or `suffix`, use the `--prefix` or `--suffix` flag, respectively:
    
    
    # Filter using prefix
    npx wrangler r2 bucket notification create <BUCKET_NAME> --event-type <EVENT_TYPE> --queue <QUEUE_NAME> --prefix "<PREFIX_VALUE>"
    
    # Filter using suffix
    npx wrangler r2 bucket notification create <BUCKET_NAME> --event-type <EVENT_TYPE> --queue <QUEUE_NAME> --suffix "<SUFFIX_VALUE>"
    
    # Filter using prefix and suffix. Both conditions will be used for filtering
    npx wrangler r2 bucket notification create <BUCKET_NAME> --event-type <EVENT_TYPE> --queue <QUEUE_NAME> --prefix "<PREFIX_VALUE>" --suffix "<SUFFIX_VALUE>"

For a more complete step-by-step example, refer to the [Log and store upload events in R2 with event notifications](https://developers.cloudflare.com/r2/tutorials/upload-logs-event-notifications/) example.

## Event notification rules

Event notification rules determine the [event types](https://developers.cloudflare.com/r2/buckets/event-notifications/#event-types) that trigger notifications and optionally enable filtering based on object `prefix` and `suffix`. You can have up to 100 event notification rules per R2 bucket.

## Event types

Event type | Description | Trigger actions  
---|---|---  
`object-create` | Triggered when new objects are created or existing objects are overwritten. | 

  * `PutObject`
  * `CopyObject`
  * `CompleteMultipartUpload`

  
`object-delete` | Triggered when an object is explicitly removed from the bucket. | 

  * `DeleteObject`
  * `LifecycleDeletion`

  
  
## Message format

Queue consumers receive notifications as [Messages](https://developers.cloudflare.com/queues/configuration/javascript-apis/#message). The following is an example of the body of a message that a consumer Worker will receive:
    
    
    {
    	"account": "3f4b7e3dcab231cbfdaa90a6a28bd548",
    	"action": "CopyObject",
    	"bucket": "my-bucket",
    	"object": {
    		"key": "my-new-object",
    		"size": 65536,
    		"eTag": "c846ff7a18f28c2e262116d6e8719ef0"
    	},
    	"eventTime": "2024-05-24T19:36:44.379Z",
    	"copySource": {
    		"bucket": "my-bucket",
    		"object": "my-original-object"
    	}
    }

### Properties

Property | Type | Description  
---|---|---  
`account` | String | The Cloudflare account ID that the event is associated with.  
`action` | String | The type of action that triggered the event notification. Example actions include: `PutObject`, `CopyObject`, `CompleteMultipartUpload`, `DeleteObject`.  
`bucket` | String | The name of the bucket where the event occurred.  
`object` | Object | A nested object containing details about the object involved in the event.  
`object.key` | String | The key (or name) of the object within the bucket.  
`object.size` | Number | The size of the object in bytes. Note: not present for object-delete events.  
`object.eTag` | String | The entity tag (eTag) of the object. Note: not present for object-delete events.  
`eventTime` | String | The time when the action that triggered the event occurred.  
`copySource` | Object | A nested object containing details about the source of a copied object. Note: only present for events triggered by `CopyObject`.  
`copySource.bucket` | String | The bucket that contained the source object.  
`copySource.object` | String | The name of the source object.  
  
## Notes

  * Queues [per-queue message throughput](https://developers.cloudflare.com/queues/platform/limits/) is currently 5,000 messages per second. If your workload produces more than 5,000 notifications per second, we recommend splitting notification rules across multiple queues.
  * Rules without prefix/suffix apply to all objects in the bucket.
  * Overlapping or conflicting rules that could trigger multiple notifications for the same event are not allowed. For example, if you have an `object-create` (or `PutObject` action) rule without a prefix and suffix, then adding another `object-create` (or `PutObject` action) rule with a prefix like `images/` could trigger more than one notification for a single upload, which is invalid.



[PreviousBucket locks](https://developers.cloudflare.com/r2/buckets/bucket-locks/)[NextObject lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/buckets/event-notifications.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
