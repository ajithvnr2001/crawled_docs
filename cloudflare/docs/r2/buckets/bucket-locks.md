---
url: https://developers.cloudflare.com/r2/buckets/bucket-locks/
title: Bucket locks \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:19.884527+00:00
---

# Bucket locks · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/buckets/bucket-locks/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /[Buckets](https://developers.cloudflare.com/r2/buckets/)
  4. /Bucket locks



# Bucket locks

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewGet started with bucket locks Enable bucket lock via dashboard Enable bucket lock via CLI Enable bucket lock via APIGet bucket lock rules for your R2 bucket Dashboard CLI APIRemove bucket lock rules from your R2 bucket Dashboard CLI APIBucket lock rulesNotes

Bucket locks prevent the deletion and overwriting of objects in an R2 bucket for a specified period — or indefinitely. When enabled, bucket locks enforce retention policies on your objects, helping protect them from accidental or premature deletions.

## Get started with bucket locks

Before getting started, you will need:

  * An existing R2 bucket. If you do not already have an existing R2 bucket, refer to [Create buckets](https://developers.cloudflare.com/r2/buckets/create-buckets/).
  * (API only) An API token with [permissions](https://developers.cloudflare.com/r2/api/tokens/#permissions) to edit R2 bucket configuration.



### Enable bucket lock via dashboard

  1. In the Cloudflare dashboard, go to the **R2 object storage** page.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/overview)
  2. Select the bucket you would like to add bucket lock rule to.

  3. Switch to the **Settings** tab, then scroll down to the **Bucket lock rules** card.

  4. Select **Add rule** and enter the rule name, prefix, and retention period.

  5. Select **Save changes**.




### Enable bucket lock via CLI

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. [Install the Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/).

  2. Log in to your Cloudflare account:
         
         cf auth login

  3. Apply a bucket lock configuration from a JSON file using [`cf r2 buckets locks replace`](https://developers.cloudflare.com/r2/reference/cli-commands/#cf-r2-buckets-locks-replace):
         
         cf r2 buckets locks replace <BUCKET_NAME> --body "$(cat '<FILE_PATH>')"




Wrangler

  1. Install [`npm` ↗︎](https://docs.npmjs.com/getting-started).

  2. Install [Wrangler, the Developer Platform CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/).

  3. Log in to Wrangler with the [`wrangler login` command](https://developers.cloudflare.com/workers/wrangler/commands/general/#login).

  4. Add a bucket lock rule to your bucket by running the [`r2 bucket lock add` command](https://developers.cloudflare.com/workers/wrangler/commands/r2/#r2-bucket-lock-add):
         
         npx wrangler r2 bucket lock add <BUCKET_NAME> [OPTIONS]




Alternatively, you can set the entire bucket lock configuration for a bucket from a JSON file using the [`r2 bucket lock set` command](https://developers.cloudflare.com/workers/wrangler/commands/r2/#r2-bucket-lock-set):
    
    
    npx wrangler r2 bucket lock set <BUCKET_NAME> --file <FILE_PATH>

If your bucket uses [jurisdictional restrictions](https://developers.cloudflare.com/r2/reference/data-location/#jurisdictional-restrictions), pass `--cf-r2-jurisdiction <JURISDICTION>` (with `cf`) or `--jurisdiction <JURISDICTION>` (with Wrangler), for example `eu`.

The JSON file should be in the format of the request body of the [put bucket lock configuration API](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/locks/methods/update/).

### Enable bucket lock via API

For information about getting started with the Cloudflare API, refer to [Make API calls](https://developers.cloudflare.com/fundamentals/api/how-to/make-api-calls/). For information on required parameters and more examples of how to set bucket lock configuration, refer to the [API documentation](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/locks/methods/update/).

Below is an example of setting a bucket lock configuration (a collection of rules):
    
    
    curl -X PUT "https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/r2/buckets/<BUCKET_NAME>/lock" \
        -H "Authorization: Bearer <API_TOKEN>" \
        -H "Content-Type: application/json" \
        -d '{
            "rules": [
                {
                    "id": "lock-logs-7d",
                    "enabled": true,
                    "prefix": "logs/",
                    "condition": {
                        "type": "Age",
                        "maxAgeSeconds": 604800
                    }
                },
                {
                    "id": "lock-images-indefinite",
                    "enabled": true,
                    "prefix": "images/",
                    "condition": {
                        "type": "Indefinite"
                    }
                }
            ]
        }'

This request creates two rules:

  * `lock-logs-7d`: Objects under the `logs/` prefix are retained for 7 days (604800 seconds).
  * `lock-images-indefinite`: Objects under the `images/` prefix are locked indefinitely.



Note

If your bucket is setup with [jurisdictional restrictions](https://developers.cloudflare.com/r2/reference/data-location/#jurisdictional-restrictions), you will need to pass a `cf-r2-jurisdiction` request header with that jurisdiction. For example, `cf-r2-jurisdiction: eu`.

## Get bucket lock rules for your R2 bucket

### Dashboard

  1. In the Cloudflare dashboard, go to the **R2 object storage** page.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/overview)
  2. Select the bucket you would like to add bucket lock rule to.

  3. Switch to the **Settings** tab, then scroll down to the **Bucket lock rules** card.




### CLI

To list bucket lock rules:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf r2 buckets locks get <BUCKET_NAME>

Wrangler

npmyarnpnpm
    
    
    npx wrangler r2 bucket lock list <BUCKET_NAME>
    
    
    yarn wrangler r2 bucket lock list <BUCKET_NAME>
    
    
    pnpm wrangler r2 bucket lock list <BUCKET_NAME>

### API

For more information on required parameters and examples of how to get bucket lock rules, refer to the [API documentation](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/locks/methods/get/).

## Remove bucket lock rules from your R2 bucket

### Dashboard

  1. In the Cloudflare dashboard, go to the **R2 object storage** page.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/overview)
  2. Select the bucket you would like to add bucket lock rule to.

  3. Switch to the **Settings** tab, then scroll down to the **Bucket lock rules** card.

  4. Locate the rule you want to remove, select the `...` icon next to it, and then select **Delete**.




### CLI

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To remove all bucket lock rules from a bucket, run [`cf r2 buckets locks delete`](https://developers.cloudflare.com/r2/reference/cli-commands/#cf-r2-buckets-locks-delete):
    
    
    cf r2 buckets locks delete <BUCKET_NAME>

To remove a specific rule while keeping others, omit it from your configuration file and apply the updated configuration with `cf r2 buckets locks replace <BUCKET_NAME> --body "$(cat '<FILE_PATH>')"`.

Wrangler

To remove a bucket lock rule, run the [`r2 bucket lock remove` command](https://developers.cloudflare.com/workers/wrangler/commands/r2/#r2-bucket-lock-remove):
    
    
    npx wrangler r2 bucket lock remove <BUCKET_NAME> --id <RULE_ID>

### API

To remove bucket lock rules via API, exclude them from your updated configuration and use the [put bucket lock configuration API](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/subresources/locks/methods/update/).

## Bucket lock rules

A bucket lock configuration can include up to 1,000 rules. Each rule specifies which objects it covers (via prefix) and how long those objects must remain locked. You can:

  * Lock objects for a specific duration. For example, 90 days.
  * Retain objects until a certain date. For example, until January 1, 2026.
  * Keep objects locked indefinitely.



If multiple rules apply to the same prefix or object key, the strictest (longest) retention requirement takes precedence.

## Notes

  * Rules without prefix apply to all objects in the bucket.
  * Bucket locks protect both existing objects and objects created after the rule is enabled. They do not prevent new object creation.
  * Once a rule update succeeds, changes to protected objects are blocked from that point on. This includes overwrites, deletes, completing uploads that started earlier, and removal by lifecycle rules.
  * A single-object S3 API request blocked by a bucket lock rule fails with HTTP `409` and the `ObjectLockedByBucketPolicy` error code. For multi-object deletes (`DeleteObjects`), R2 returns HTTP `200` and reports `ObjectLockedByBucketPolicy` for each locked key in the response body. The lock check runs before conditions on the object being written, such as `If-None-Match` or `If-Match`, so a write that fails both checks returns `ObjectLockedByBucketPolicy`, not `PreconditionFailed` (`412`). In either case the existing object is not modified.
  * Bucket lock rules take precedence over [lifecycle rules](https://developers.cloudflare.com/r2/buckets/object-lifecycles/). For example, if a lifecycle rule attempts to delete an object at 30 days but a bucket lock rule requires it be retained for 90 days, the object will not be deleted until the 90-day requirement is met.
  * A bucket cannot be emptied while any bucket lock rules are configured. Remove all lock rules before [emptying a bucket](https://developers.cloudflare.com/r2/buckets/delete-buckets/#empty-a-bucket). Bucket lock rules also apply when [deleting folders](https://developers.cloudflare.com/r2/objects/delete-objects/) from the dashboard.



[PreviousDelete buckets](https://developers.cloudflare.com/r2/buckets/delete-buckets/)[NextEvent notifications](https://developers.cloudflare.com/r2/buckets/event-notifications/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/buckets/bucket-locks.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
