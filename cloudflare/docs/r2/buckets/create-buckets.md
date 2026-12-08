---
url: https://developers.cloudflare.com/r2/buckets/create-buckets/
title: Create new buckets \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:04.075342+00:00
---

# Create new buckets · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/buckets/create-buckets/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /[Buckets](https://developers.cloudflare.com/r2/buckets/)
  4. /Create new buckets



# Create new buckets

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBucket-level operationsNotes

You can create a bucket from the Cloudflare dashboard, the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/), or Wrangler.

Note

The [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and [Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/) manage R2 buckets and perform basic object operations. For bulk uploads, directory syncing, or mirroring files from other object storage providers, use [rclone](https://developers.cloudflare.com/r2/examples/rclone/) or another [S3-compatible](https://developers.cloudflare.com/r2/api/s3/) tool.

## Bucket-level operations

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Create a bucket with the [`cf r2 buckets create`](https://developers.cloudflare.com/r2/reference/cli-commands/#cf-r2-buckets-create) command:
    
    
    cf r2 buckets create --name your-bucket-name

Wrangler

Create a bucket with the [`r2 bucket create`](https://developers.cloudflare.com/workers/wrangler/commands/r2/#r2-bucket-create) command:
    
    
    wrangler r2 bucket create your-bucket-name

Note

  * Bucket names can only contain lowercase letters (a-z), numbers (0-9), and hyphens (-).
  * Bucket names cannot begin or end with a hyphen.
  * Bucket names can only be between 3-63 characters in length.



The placeholder text is only for the example.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

List buckets in the current account with the [`cf r2 buckets list`](https://developers.cloudflare.com/r2/reference/cli-commands/#cf-r2-buckets-list) command:
    
    
    cf r2 buckets list

Wrangler

List buckets in the current account with the [`r2 bucket list`](https://developers.cloudflare.com/workers/wrangler/commands/r2/#r2-bucket-list) command:
    
    
    wrangler r2 bucket list

To delete a bucket, you must first empty it and then delete it. For detailed instructions, refer to [Delete buckets](https://developers.cloudflare.com/r2/buckets/delete-buckets/).

## Notes

  * Bucket names and buckets are not public by default. To allow public access to a bucket, refer to [Public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/).
  * For information on controlling access to your R2 bucket with Cloudflare Access, refer to [Protect an R2 Bucket with Cloudflare Access](https://developers.cloudflare.com/r2/tutorials/cloudflare-access/).
  * Invalid (unauthorized) access attempts to private buckets do not incur R2 operations charges against that bucket. Refer to the [R2 pricing FAQ](https://developers.cloudflare.com/r2/pricing/#frequently-asked-questions) to understand what operations are billed vs. not billed.



[PreviousOverview](https://developers.cloudflare.com/r2/buckets/)[NextPublic buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/buckets/create-buckets.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
