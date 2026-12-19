---
url: https://developers.cloudflare.com/terraform/versioning-with-git/store-state-remotely/
title: Store state remotely \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:47.082350+00:00
---

# Store state remotely · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/versioning-with-git/store-state-remotely/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /[Versioning with Git](https://developers.cloudflare.com/terraform/versioning-with-git/)
  4. /Store state remotely



# Store state remotely

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites Create R2 bucket Create scoped bucket API keysDefine R2 backendMigrate state file to R2 backend

[Cloudflare R2](https://developers.cloudflare.com/r2/) and [Terraform remote backends ↗︎](https://developer.hashicorp.com/terraform/language/settings/backends/remote) can interact with each other to provide a seamless experience for Terraform state management.

Cloudflare R2 is an object storage service that provides a highly available, scalable, and secure way to store and serve static assets, such as images, videos, and static websites. R2 has [S3 API compatibility](https://developers.cloudflare.com/r2/api/s3/api/) making it easy to integrate with existing cloud infrastructure and applications.

## Prerequisites

### Create R2 bucket

Using [Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/), [API](https://developers.cloudflare.com/api/resources/r2/subresources/buckets/methods/create/), or [Account View Dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/r2/new) create an [R2 Bucket](https://developers.cloudflare.com/r2/buckets/create-buckets/).
    
    
    wrangler r2 bucket create <YOUR_BUCKET_NAME>
    
    
     curl https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets \
    --header "Authorization: Bearer <API_TOKEN>" \
    --header "Content-Type: application/json" \
    --data '{"name": "<YOUR_BUCKET_NAME>"}'

Note

Bucket names can only contain lowercase letters (`a-z`), numbers (`0-9`), and hyphens (`-`).

### Create scoped bucket API keys

Next you will need to create a [bucket scoped R2 API token](https://developers.cloudflare.com/r2/api/tokens/) with `Object Read & Write` permissions. To create an API token, do the following:

  1. In **Account Home** , select **R2**.
  2. Under **Account details** , select **Manage R2 API tokens**.
  3. Select [**Create API token** ↗︎](https://dash.cloudflare.com/?to=/:account/r2/api-tokens).
  4. Select the **R2 Token** text to edit your API token name.
  5. Under **Permissions** , select the **Object Read and Write** permissions, then scope your token to your `<YOUR_BUCKET_NAME>` bucket.
  6. Select **Create API Token**.



After your token has been successfully created, review your **Secret Access Key** and **Access Key ID** values.

Create a second R2 API token for the same bucket with **Object Read only**. Use it for merge request plans and the drift check. Keep the Read and Write token for the apply job only. Refer to [Recommended workflow](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/).

The Object Read only token cannot lock the state. When you use it, add `-lock=false` to `terraform plan`.

R2 [encrypts your state at rest](https://developers.cloudflare.com/r2/reference/data-security/) automatically. State can still contain sensitive values, so limit who can read the bucket: scope the R2 tokens to this bucket only.

## Define R2 backend

Keep the shared settings in `backend.hcl` at the top of your repository, without credentials. Terraform reads the R2 keys from the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment variables, which your pipeline sets from CI/CD variables.

backend.hclhcl
    
    
    bucket                      = "<YOUR_BUCKET_NAME>"
    region                      = "auto"
    endpoints                   = { s3 = "https://<ACCOUNT_ID>.r2.cloudflarestorage.com" }
    use_lockfile                = true
    use_path_style              = true
    skip_credentials_validation = true
    skip_metadata_api_check     = true
    skip_region_validation      = true
    skip_requesting_account_id  = true
    skip_s3_checksum            = true

In each product folder, add `backend.tf` with that folder's own state key:

backend.tfhcl
    
    
    terraform {
      backend "s3" {
        key = "demo_account_a/demo_zone_a/dns/terraform.tfstate"
      }
    }

`use_lockfile = true` makes Terraform lock the state while a plan or apply runs. It needs Terraform 1.10 or later. If you rename or move a folder, keep its state key unchanged.

## Migrate state file to R2 backend

In each product folder, set the R2 keys of your Read and Write token, and initialize the folder with the shared settings:
    
    
    export AWS_ACCESS_KEY_ID="<YOUR_R2_ACCESS_KEY_ID>"
    export AWS_SECRET_ACCESS_KEY="<YOUR_R2_SECRET_ACCESS_KEY>"
    terraform init -backend-config="$(git rev-parse --show-toplevel)/backend.hcl"

If the folder has a local state, Terraform asks whether to copy it to the new backend. Type `yes` to migrate from a local state to [remote state ↗︎](https://developer.hashicorp.com/terraform/language/state/remote).

Terraform leaves an empty `terraform.tfstate` and a `terraform.tfstate.backup` with the old state in the folder. Git ignores both. When `terraform plan` shows no changes, delete them.

[PreviousTrack your history](https://developers.cloudflare.com/terraform/versioning-with-git/track-history/)[NextRecommended workflow](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/versioning-with-git/store-state-remotely.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
