---
url: https://developers.cloudflare.com/secrets-store/manage-secrets/
title: Manage account secrets \u00b7 Cloudflare Secrets Store docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:46.070958+00:00
---

# Manage account secrets · Cloudflare Secrets Store docs

> Source: https://developers.cloudflare.com/secrets-store/manage-secrets/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Secrets Store](https://developers.cloudflare.com/secrets-store/)
  3. /Management



# Manage account secrets

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewLimitsResources

Secrets can be API tokens, public/private keys, authorization keys, passwords, or even code variables. The only limitation is that a secret must be a string that does not exceed 65,536 bytes.

Once a secret is added to the Secrets Store, it can no longer be decrypted or accessed via API or on the dashboard. Only the service associated with a given secret will be able to access it.

## Limits

Customers who create a secrets store in the open beta can have up to 100 secrets per account. Also, there can only be one store per account.

Production secrets

The limit of 100 secrets per account only considers production secrets, not secrets created locally with Wrangler (without the `--remote` flag). [`cf secrets-store`](https://developers.cloudflare.com/secrets-store/cli-commands/) commands operate on your remote Cloudflare account by default, so secrets created with `cf` count toward this limit; run `cf secrets-store quota get` to check your current usage.

Local secrets are not encrypted

Secrets that you create locally with Wrangler (without the `--remote` flag) are stored unencrypted in your project's [local data directory](https://developers.cloudflare.com/workers/local-development/local-data/#where-local-data-gets-stored), which is `.wrangler/state` by default. Use test values for local development, and do not commit the local data directory to version control.

## Resources

  * [CLI commands](https://developers.cloudflare.com/secrets-store/cli-commands/)
  * [Create a secret](https://developers.cloudflare.com/secrets-store/manage-secrets/how-to/#create-a-secret)
  * [Duplicate a secret](https://developers.cloudflare.com/secrets-store/manage-secrets/how-to/#duplicate-a-secret)
  * [Edit a secret](https://developers.cloudflare.com/secrets-store/manage-secrets/how-to/#edit-a-secret)
  * [Delete a secret](https://developers.cloudflare.com/secrets-store/manage-secrets/how-to/#delete-a-secret)



[PreviousAccess control](https://developers.cloudflare.com/secrets-store/access-control/)[NextHow to](https://developers.cloudflare.com/secrets-store/manage-secrets/how-to/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/secrets-store/manage-secrets/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
