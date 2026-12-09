---
url: https://developers.cloudflare.com/secrets-store/cli-commands/
title: CLI commands \u00b7 Cloudflare Secrets Store docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:18.697063+00:00
---

# CLI commands · Cloudflare Secrets Store docs

> Source: https://developers.cloudflare.com/secrets-store/cli-commands/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Secrets Store](https://developers.cloudflare.com/secrets-store/)
  3. /CLI commands



# CLI commands

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overviewsecrets-store secretssecrets-store storessecrets-store quotasecrets-store secretsecrets-store store

Use the Cloudflare CLI (`cf`) or Wrangler to manage account-level secrets in [Secrets Store](https://developers.cloudflare.com/secrets-store/).

Remote by default

`cf secrets-store` commands operate on your remote Cloudflare account by default (there is no `--remote` flag). `cf` does not yet support `--local` for Secrets Store commands; use Wrangler to create local development secrets.

## `secrets-store secrets`

Manage encrypted secrets within a Secrets Store. Find your store ID with `cf secrets-store stores list`, and find individual secret IDs with `cf secrets-store secrets list --store-id <STORE_ID>`.

### `secrets-store secrets create`

Creates a secret in the account.
    
    
    cf secrets-store secrets create <store-id>

  * `<STORE-ID>``string` required

Store identifier.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




`cf secrets-store secrets create` takes a JSON array of secret objects via `--body`. Write the payload to a temporary JSON file so secret values do not appear in shell history, run the command, and delete the file:

secrets.jsonjson
    
    
    [
    	{
    		"name": "<MY_SECRET_NAME>",
    		"value": "<SECRET_VALUE>",
    		"scopes": ["workers"],
    		"comment": ""
    	}
    ]
    
    
    cf secrets-store secrets create <STORE_ID> --body "$(cat secrets.json)"
    rm secrets.json

### `secrets-store secrets list`

Lists all store secrets.
    
    
    cf secrets-store secrets list [options]

  * `--store-id``string` required

Store identifier.

  * `--direction``"asc" | "desc"`

Direction to sort objects.

  * `--page``number`

Page number.

  * `--per-page``number`

Number of objects to return per page.

  * `--search``string`

Search secrets using a filter string, filtering across name and comment.

  * `--order``"name" | "comment" | "created" | "modified" | "status"`

Order secrets by values in the given field.

  * `--scopes``"workers" | "ai_gateway" | "dex" | "access" | "containers" | "websearch"`

Only secrets with the given scopes will be returned.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `secrets-store secrets get`

Returns details of a single secret.
    
    
    cf secrets-store secrets get <secret-id> [options]

  * `<SECRET-ID>``string` required

Secret identifier.

  * `--store-id``string` required

Store identifier.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `secrets-store secrets edit`

Updates a single secret.
    
    
    cf secrets-store secrets edit <secret-id> [options]

  * `<SECRET-ID>``string` required

Secret identifier.

  * `--store-id``string` required

Store identifier.

  * `--comment``string`

Freeform text describing the secret.

  * `--scopes``string`

The list of services that can use this secret, or null when the secret inherits its store's scopes. Set it to null in a patch to inherit again. An empty list lets no service use the secret.

  * `--value``string`

The value of the secret. Maximum 64 KiB (65,536 bytes). Note that this is 'write only' - the API never returns this value; it exists only to create or modify secrets.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




`cf secrets-store secrets edit` sends a `PATCH` request, preserving fields you omit. To rotate a secret value without placing it in shell history, pass the contents of a temporary JSON file with `--body "$(cat secret-update.json)"` and remove the file. Repeat `--scopes` when setting multiple scopes (for example, `--scopes workers --scopes ai_gateway`).

### `secrets-store secrets duplicate`

Creates a duplicate of the secret, keeping the value.
    
    
    cf secrets-store secrets duplicate <secret-id> [options]

  * `<SECRET-ID>``string` required

Secret identifier.

  * `--store-id``string` required

Store identifier.

  * `--comment``string`

Freeform text describing the secret.

  * `--name``string` required

The name of the secret.

  * `--scopes``string`

The list of services that can use this secret. Omit it on create or duplicate to inherit the store's scopes. An empty list lets no service use the secret.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




Pass `--scopes` with at least one valid scope (for example, `--scopes workers`), and repeat `--scopes` to grant multiple scopes (for example, `--scopes workers --scopes ai_gateway`).

### `secrets-store secrets delete`

Deletes a single secret.
    
    
    cf secrets-store secrets delete <secret-id> [options]

  * `<SECRET-ID>``string` required

Secret identifier.

  * `--store-id``string` required

Store identifier.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




### `secrets-store secrets bulk-delete`

Deletes one or more secrets.
    
    
    cf secrets-store secrets bulk-delete [options]

  * `--store-id``string` required

Store identifier.

  * `--ids``string` required

List of secret identifier tags to delete.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)

  * `--body``string`

Raw JSON request body (bypasses individual flags)




Repeat `--ids` to delete multiple secrets in one request (for example, `cf secrets-store secrets bulk-delete --store-id <STORE_ID> --ids <SECRET_ID_1> --ids <SECRET_ID_2>`). Pass `-f` (`--force`) to skip the confirmation prompt in scripts or CI.

## `secrets-store stores`

Inspect stores in your Cloudflare account.

Store limitation

[Secrets Store](https://developers.cloudflare.com/secrets-store/) is in open beta and supports one store per Cloudflare account. Your account's default store is created automatically when an administrator interacts with Secrets Store in the dashboard. `cf` currently supports listing and inspecting stores. To create or delete a store programmatically, use the [Secrets Store REST API](https://developers.cloudflare.com/api/resources/secrets_store/) or Wrangler.

### `secrets-store stores list`

Lists account stores from an eventually consistent projection. Returns retryable HTTP 503 until initial backfill completes; empty accounts are ready immediately.
    
    
    cf secrets-store stores list [options]

  * `--direction``"asc" | "desc"`

Direction to sort objects.

  * `--page``number`

Page number.

  * `--per-page``number`

Number of objects to return per page.

  * `--order``"name" | "created" | "modified"`

Order stores by values in the given field.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `secrets-store stores get`

Returns details of a single store.
    
    
    cf secrets-store stores get <store-id>

  * `<STORE-ID>``string` required

Store identifier.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `secrets-store quota`

Check how many secrets your account is using against your account limit.

### `secrets-store quota get`

Lists the number of secrets used in the account.
    
    
    cf secrets-store quota get

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `secrets-store secret`

Manage account secrets with Wrangler.

`--remote` option

To interact with Secrets Store in production, append `--remote` to your command. Without `--remote`, Wrangler defaults to [local development mode](https://developers.cloudflare.com/workers/local-development/). Local secrets are stored unencrypted in your project's [local data directory](https://developers.cloudflare.com/workers/local-development/local-data/#where-local-data-gets-stored).

### `secrets-store secret create`

Create a secret within a store

npmyarnpnpm
    
    
    npx wrangler secrets-store secret create <STORE-ID> --name <NAME> --scopes <SCOPES>
    
    
    yarn wrangler secrets-store secret create <STORE-ID> --name <NAME> --scopes <SCOPES>
    
    
    pnpm wrangler secrets-store secret create <STORE-ID> --name <NAME> --scopes <SCOPES>

  * `<STORE-ID>``string` required

ID of the store in which the secret resides

  * `--name``string` required

Name of the secret

  * `--value``string`

Value of the secret (Note: Only for testing. Not secure as this will leave secret value in plain-text in terminal history, exclude this flag and use automatic prompt instead)

  * `--scopes``string` required

Scopes for the secret (comma-separated list of scopes eg:"workers")

  * `--comment``string`

Comment for the secret

  * `--remote``boolean` default: false

Execute command against remote Secrets Store

  * `--persist-to``string`

Directory for local persistence




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




The following example creates an account-level secret in production:

npmyarnpnpm
    
    
    npx wrangler secrets-store secret create <STORE_ID> --name ServiceA_key-1 --scopes workers --remote
    
    
    yarn wrangler secrets-store secret create <STORE_ID> --name ServiceA_key-1 --scopes workers --remote
    
    
    pnpm wrangler secrets-store secret create <STORE_ID> --name ServiceA_key-1 --scopes workers --remote
    
    
    ✓ Enter a secret value: › ***
    
    🔐 Creating secret... (Name: ServiceA_key-1, Value: REDACTED, Scopes: workers, Comment: undefined)
    ✓ Select an account: › My account
    ✅ Created secret! (ID: 13bc7498c6374a4e9d13be091c3c65f1)

### `secrets-store secret update`

Update a secret within a store

npmyarnpnpm
    
    
    npx wrangler secrets-store secret update <STORE-ID> --secret-id <SECRET-ID>
    
    
    yarn wrangler secrets-store secret update <STORE-ID> --secret-id <SECRET-ID>
    
    
    pnpm wrangler secrets-store secret update <STORE-ID> --secret-id <SECRET-ID>

  * `<STORE-ID>``string` required

ID of the store in which the secret resides

  * `--secret-id``string` required

ID of the secret to update

  * `--value``string`

Updated value of the secret (Note: Only for testing. Not secure as this will leave secret value in plain-text in terminal history, exclude this flag and use automatic prompt instead)

  * `--scopes``string`

Updated scopes for the secret (comma-separated list of scopes eg:"workers")

  * `--comment``string`

Updated comment for the secret

  * `--remote``boolean` default: false

Execute command against remote Secrets Store

  * `--persist-to``string`

Directory for local persistence




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




### `secrets-store secret duplicate`

Duplicate a secret within a store

npmyarnpnpm
    
    
    npx wrangler secrets-store secret duplicate <STORE-ID> --secret-id <SECRET-ID> --name <NAME> --scopes <SCOPES>
    
    
    yarn wrangler secrets-store secret duplicate <STORE-ID> --secret-id <SECRET-ID> --name <NAME> --scopes <SCOPES>
    
    
    pnpm wrangler secrets-store secret duplicate <STORE-ID> --secret-id <SECRET-ID> --name <NAME> --scopes <SCOPES>

  * `<STORE-ID>``string` required

ID of the store in which the secret resides

  * `--secret-id``string` required

ID of the secret to duplicate the secret value of

  * `--name``string` required

Name of the new secret

  * `--scopes``string` required

Scopes for the new secret

  * `--comment``string`

Comment for the new secret

  * `--remote``boolean` default: false

Execute command against remote Secrets Store

  * `--persist-to``string`

Directory for local persistence




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




### `secrets-store secret get`

Get a secret within a store

npmyarnpnpm
    
    
    npx wrangler secrets-store secret get <STORE-ID> --secret-id <SECRET-ID>
    
    
    yarn wrangler secrets-store secret get <STORE-ID> --secret-id <SECRET-ID>
    
    
    pnpm wrangler secrets-store secret get <STORE-ID> --secret-id <SECRET-ID>

  * `<STORE-ID>``string` required

ID of the store in which the secret resides

  * `--secret-id``string` required

ID of the secret to retrieve

  * `--remote``boolean` default: false

Execute command against remote Secrets Store

  * `--persist-to``string`

Directory for local persistence




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




### `secrets-store secret delete`

Delete a secret within a store

npmyarnpnpm
    
    
    npx wrangler secrets-store secret delete <STORE-ID> --secret-id <SECRET-ID>
    
    
    yarn wrangler secrets-store secret delete <STORE-ID> --secret-id <SECRET-ID>
    
    
    pnpm wrangler secrets-store secret delete <STORE-ID> --secret-id <SECRET-ID>

  * `<STORE-ID>``string` required

ID of the store in which the secret resides

  * `--secret-id``string` required

ID of the secret to delete

  * `--remote``boolean` default: false

Execute command against remote Secrets Store

  * `--persist-to``string`

Directory for local persistence




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




### `secrets-store secret list`

List secrets within a store

npmyarnpnpm
    
    
    npx wrangler secrets-store secret list <STORE-ID>
    
    
    yarn wrangler secrets-store secret list <STORE-ID>
    
    
    pnpm wrangler secrets-store secret list <STORE-ID>

  * `<STORE-ID>``string` required

ID of the store in which to list secrets

  * `--page``number` default: 1

Page number of secrets listing results, can configure page size using "per-page"

  * `--per-page``number` default: 10

Number of secrets to show per page

  * `--remote``boolean` default: false

Execute command against remote Secrets Store

  * `--persist-to``string`

Directory for local persistence




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




## `secrets-store store`

Manage your account store with Wrangler.

Store limitation

[Secrets Store](https://developers.cloudflare.com/secrets-store/) is in open beta and supports one store per Cloudflare account. Your account's default store is created automatically when an administrator interacts with Secrets Store in the dashboard.

### `secrets-store store create`

Create a store within an account

npmyarnpnpm
    
    
    npx wrangler secrets-store store create <NAME>
    
    
    yarn wrangler secrets-store store create <NAME>
    
    
    pnpm wrangler secrets-store store create <NAME>

  * `<NAME>``string` required

Name of the store

  * `--remote``boolean` default: false

Execute command against remote Secrets Store




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




### `secrets-store store delete`

Delete a store within an account

npmyarnpnpm
    
    
    npx wrangler secrets-store store delete <STORE-ID>
    
    
    yarn wrangler secrets-store store delete <STORE-ID>
    
    
    pnpm wrangler secrets-store store delete <STORE-ID>

  * `<STORE-ID>``string` required

ID of the store

  * `--remote``boolean` default: false

Execute command against remote Secrets Store




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




### `secrets-store store list`

List stores within an account

npmyarnpnpm
    
    
    npx wrangler secrets-store store list
    
    
    yarn wrangler secrets-store store list
    
    
    pnpm wrangler secrets-store store list

  * `--page``number` default: 1

Page number of stores listing results, can configure page size using "per-page"

  * `--per-page``number` default: 10

Number of stores to show per page

  * `--remote``boolean` default: false

Execute command against remote Secrets Store




Global flags

  * `--v``boolean` alias: --version

Show version number

  * `--cwd``string`

Run as if Wrangler was started in the specified directory instead of the current working directory

  * `--config``string` alias: --c

Path to Wrangler configuration file

  * `--env``string` alias: --e

Environment to use for operations, and for selecting .env and .dev.vars files

  * `--env-file``string`

Path to an .env file to load - can be specified multiple times - values from earlier files are overridden by values in later files

  * `--install-skills``boolean` default: false

Install Cloudflare skills for detected AI coding agents before running the command

  * `--profile``string`

Use a specific auth profile




[PreviousAI Gateway ↗︎](https://developers.cloudflare.com/ai-gateway/configuration/bring-your-own-keys/)[NextAudit logs](https://developers.cloudflare.com/secrets-store/audit-logs/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/secrets-store/cli-commands.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
