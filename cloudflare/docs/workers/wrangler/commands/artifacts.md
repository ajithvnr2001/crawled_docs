---
url: https://developers.cloudflare.com/workers/wrangler/commands/artifacts/
title: Artifacts \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:56.819508+00:00
---

# Artifacts · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/wrangler/commands/artifacts/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /…

[Wrangler](https://developers.cloudflare.com/workers/wrangler/)

  4. /[Commands](https://developers.cloudflare.com/workers/wrangler/commands/)
  5. /Artifacts



# Artifacts

Last updated Dec 10, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Manage [Artifacts](https://developers.cloudflare.com/artifacts/) namespaces, repositories, and repo-scoped tokens using Wrangler.

## `artifacts namespaces list`

List Artifacts namespaces

npmyarnpnpm
    
    
    npx wrangler artifacts namespaces list
    
    
    yarn wrangler artifacts namespaces list
    
    
    pnpm wrangler artifacts namespaces list

  * `--json``boolean` default: false

Return output as JSON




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




## `artifacts namespaces get`

Get an Artifacts namespace

npmyarnpnpm
    
    
    npx wrangler artifacts namespaces get <NAME>
    
    
    yarn wrangler artifacts namespaces get <NAME>
    
    
    pnpm wrangler artifacts namespaces get <NAME>

  * `<NAME>``string` required

The Artifacts namespace name

  * `--json``boolean` default: false

Return output as JSON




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




## `artifacts repos create`

Create an Artifacts repository

npmyarnpnpm
    
    
    npx wrangler artifacts repos create <NAME> --namespace <NAMESPACE>
    
    
    yarn wrangler artifacts repos create <NAME> --namespace <NAMESPACE>
    
    
    pnpm wrangler artifacts repos create <NAME> --namespace <NAMESPACE>

  * `<NAME>``string` required

The Artifacts repository name

  * `--namespace``string` required

The Artifacts namespace name

  * `--description``string`

An optional description for the repository

  * `--default-branch``string`

The default branch for the repository

  * `--read-only``boolean`

Create the repository as read-only

  * `--json``boolean` default: false

Return output as JSON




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




## `artifacts repos list`

List Artifacts repositories in a namespace

npmyarnpnpm
    
    
    npx wrangler artifacts repos list --namespace <NAMESPACE>
    
    
    yarn wrangler artifacts repos list --namespace <NAMESPACE>
    
    
    pnpm wrangler artifacts repos list --namespace <NAMESPACE>

  * `--namespace``string` required

The Artifacts namespace name

  * `--json``boolean` default: false

Return output as JSON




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




## `artifacts repos get`

Get an Artifacts repository

npmyarnpnpm
    
    
    npx wrangler artifacts repos get <NAME> --namespace <NAMESPACE>
    
    
    yarn wrangler artifacts repos get <NAME> --namespace <NAMESPACE>
    
    
    pnpm wrangler artifacts repos get <NAME> --namespace <NAMESPACE>

  * `<NAME>``string` required

The Artifacts repository name

  * `--namespace``string` required

The Artifacts namespace name

  * `--json``boolean` default: false

Return output as JSON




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




## `artifacts repos delete`

Delete an Artifacts repository

npmyarnpnpm
    
    
    npx wrangler artifacts repos delete <NAME> --namespace <NAMESPACE>
    
    
    yarn wrangler artifacts repos delete <NAME> --namespace <NAMESPACE>
    
    
    pnpm wrangler artifacts repos delete <NAME> --namespace <NAMESPACE>

  * `<NAME>``string` required

The Artifacts repository name

  * `--namespace``string` required

The Artifacts namespace name

  * `--force``boolean` alias: --ydefault: false

Skip confirmation

  * `--json``boolean` default: false

Return output as JSON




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




## `artifacts repos issue-token`

Issue a repo-scoped Artifacts token

npmyarnpnpm
    
    
    npx wrangler artifacts repos issue-token <REPO> --namespace <NAMESPACE>
    
    
    yarn wrangler artifacts repos issue-token <REPO> --namespace <NAMESPACE>
    
    
    pnpm wrangler artifacts repos issue-token <REPO> --namespace <NAMESPACE>

  * `<REPO>``string` required

The Artifacts repository name

  * `--namespace``string` required

The Artifacts namespace name

  * `--scope``string`

The token scope

  * `--ttl``number`

The token TTL in seconds

  * `--json``boolean` default: false

Return output as JSON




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




[PreviousGeneral commands](https://developers.cloudflare.com/workers/wrangler/commands/general/)[NextBasin Pipelines](https://developers.cloudflare.com/workers/wrangler/commands/pipelines/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/wrangler/commands/artifacts.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
