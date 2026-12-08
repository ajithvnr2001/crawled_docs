---
url: https://developers.cloudflare.com/artifacts/api/cli-commands/
title: CLI commands \u00b7 Cloudflare Artifacts docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:42.465875+00:00
---

# CLI commands · Cloudflare Artifacts docs

> Source: https://developers.cloudflare.com/artifacts/api/cli-commands/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Artifacts](https://developers.cloudflare.com/artifacts/)
  3. /API
  4. /CLI commands



# CLI commands

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Use [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) `cf artifacts` commands to manage Artifacts namespaces, repositories, repository content, and repo-scoped tokens from the command line.

Note

`cf artifacts` commands operate on remote Cloudflare resources only (`--local` is not supported). For local development, use the local Artifacts simulator described in [Local development](https://developers.cloudflare.com/artifacts/guides/local-development/).

When forking a repository with `cf artifacts namespaces repos fork`, pass the new repository name in `--body` (for example, `cf artifacts namespaces repos fork <SOURCE_REPO> --namespace <NAMESPACE> --body '{"name":"<NEW_REPO>"}'`), because the positional `<name>` argument identifies the source repository. Because `--body` bypasses individual body flags, include any optional fields such as `description`, `read_only`, or `default_branch_only` inside the same JSON object.

## `artifacts namespaces create`

Creates an empty Artifacts namespace for an account.
    
    
    cf artifacts namespaces create [options]

  * `--jurisdiction``"unrestricted" | "us" | "eu" | "fedramp"` default: unrestricted

The jurisdiction field

  * `--namespace``string` required

The namespace field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `artifacts namespaces delete`

Deletes an empty Artifacts namespace.
    
    
    cf artifacts namespaces delete <namespace>

  * `<NAMESPACE>``string` required

Artifacts namespace name.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `artifacts namespaces get`

Returns an Artifacts namespace summary.
    
    
    cf artifacts namespaces get <namespace>

  * `<NAMESPACE>``string` required

Artifacts namespace name.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `artifacts namespaces list`

Lists Artifacts namespaces for an account.
    
    
    cf artifacts namespaces list [options]

  * `--limit``number`

Limit

  * `--cursor``string`

Cursor

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `artifacts namespaces repos blobs get`

Returns raw bytes for an immutable Git blob object. Blob responses are cacheable forever by hash.
    
    
    cf artifacts namespaces repos blobs get <hash> [options]

  * `<HASH>``string` required

40-character lowercase hexadecimal Git object hash.

  * `--namespace``string` required

Artifacts namespace name.

  * `--name``string` required

Repository name.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--text``boolean` default: false

Decode the response body as UTF-8 text instead of writing raw bytes




## `artifacts namespaces repos commits get`

Returns decoded metadata for an immutable Git commit object. Commit responses are cacheable forever by hash.
    
    
    cf artifacts namespaces repos commits get <hash> [options]

  * `<HASH>``string` required

40-character lowercase hexadecimal Git object hash.

  * `--namespace``string` required

Artifacts namespace name.

  * `--name``string` required

Repository name.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `artifacts namespaces repos create`

Creates a Git-compatible Artifacts repository in a namespace.
    
    
    cf artifacts namespaces repos create <namespace> [options]

  * `<NAMESPACE>``string` required

Artifacts namespace name.

  * `--default-branch``string`

Git branch name. Must match /^[a-zA-Z0-9][a-zA-Z0-9._/-]*$/, must not contain '..', and must not end with '/' or '.'.

  * `--description``string`

The description field

  * `--name``string` required

The name field

  * `--read-only``boolean`

The read_only field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `artifacts namespaces repos delete`

Deletes a repository and schedules cleanup of its backing data.
    
    
    cf artifacts namespaces repos delete <name> [options]

  * `<NAME>``string` required

Repository name.

  * `--namespace``string` required

Artifacts namespace name.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `artifacts namespaces repos files get`

Returns raw bytes for a file resolved by ref and path.
    
    
    cf artifacts namespaces repos files get <name> [options]

  * `<NAME>``string` required

Repository name.

  * `--namespace``string` required

Artifacts namespace name.

  * `--ref``string` required

Git ref, branch, tag, or commit hash.

  * `--path``string` required

File path.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--text``boolean` default: false

Decode the response body as UTF-8 text instead of writing raw bytes




## `artifacts namespaces repos fork`

Forks a source repository into a new repository.
    
    
    cf artifacts namespaces repos fork <name> [options]

  * `<NAME>``string` required

Repository name.

  * `--namespace``string` required

Artifacts namespace name.

  * `--default-branch-only``boolean`

The default_branch_only field

  * `--description``string`

The description field

  * `--read-only``boolean`

The read_only field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `artifacts namespaces repos get`

Returns repository metadata.
    
    
    cf artifacts namespaces repos get <name> [options]

  * `<NAME>``string` required

Repository name.

  * `--namespace``string` required

Artifacts namespace name.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `artifacts namespaces repos import`

Imports an HTTPS Git repository into an Artifacts repository.
    
    
    cf artifacts namespaces repos import <name> [options]

  * `<NAME>``string` required

Repository name.

  * `--namespace``string` required

Artifacts namespace name.

  * `--branch``string`

Git branch name. Must match /^[a-zA-Z0-9][a-zA-Z0-9._/-]*$/, must not contain '..', and must not end with '/' or '.'.

  * `--depth``number`

The depth field

  * `--read-only``boolean`

The read_only field

  * `--url``string` required

The url field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `artifacts namespaces repos list`

Lists repositories in a namespace.
    
    
    cf artifacts namespaces repos list [options]

  * `--namespace``string` required

Artifacts namespace name.

  * `--limit``number`

Limit

  * `--cursor``string`

Cursor

  * `--search``string`

Search

  * `--sort``"created_at" | "updated_at" | "last_push_at" | "name"`

Sort

  * `--direction``"asc" | "desc"`

Direction

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `artifacts namespaces repos logs get`

Returns commit metadata walking backwards from a ref, branch, tag, or HEAD.
    
    
    cf artifacts namespaces repos logs get <name> [options]

  * `<NAME>``string` required

Repository name.

  * `--namespace``string` required

Artifacts namespace name.

  * `--ref``string`

Git ref, branch, tag, or commit hash. Defaults to HEAD.

  * `--limit``number`

Limit

  * `--offset``number`

Offset

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `artifacts namespaces repos raw get`

Returns file bytes resolved by ref and path, with a sniffed content type and browser-safe response headers.
    
    
    cf artifacts namespaces repos raw get <path> [options]

  * `<PATH>``string` required

File path. May contain slashes.

  * `--namespace``string` required

Artifacts namespace name.

  * `--name``string` required

Repository name.

  * `--ref``string` required

Git ref, branch, tag, or 40-character commit hash.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--text``boolean` default: false

Decode the response body as UTF-8 text instead of writing raw bytes




## `artifacts namespaces repos tokens list`

Lists tokens for a repository.
    
    
    cf artifacts namespaces repos tokens list [options]

  * `--namespace``string` required

Artifacts namespace name.

  * `--name``string` required

Repository name.

  * `--state``"active" | "expired" | "revoked" | "all"`

State

  * `--page``number`

Page

  * `--per-page``number`

Per page

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `artifacts namespaces repos trees get`

Returns decoded entries for an immutable Git tree object. A commit hash returns that commit's root tree; a blob or tag hash returns 422. Tree responses are cacheable forever by hash.
    
    
    cf artifacts namespaces repos trees get <hash> [options]

  * `<HASH>``string` required

40-character lowercase hexadecimal Git object hash.

  * `--namespace``string` required

Artifacts namespace name.

  * `--name``string` required

Repository name.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `artifacts namespaces tokens create`

Creates a scoped Git token for a repository.
    
    
    cf artifacts namespaces tokens create <namespace> [options]

  * `<NAMESPACE>``string` required

Artifacts namespace name.

  * `--repo``string` required

The repo field

  * `--scope``"read" | "write"`

The scope field

  * `--ttl``number`

The ttl field

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `artifacts namespaces tokens revoke`

Revokes an Artifacts repository token. Token IDs are resolved through an eventually consistent index, so revoking a token within about a second of creating it can return 404; retry after a short delay.
    
    
    cf artifacts namespaces tokens revoke <id> [options]

  * `<ID>``string` required

Token ID. Must match /^[0-9a-z]{16}$/.

  * `--namespace``string` required

Artifacts namespace name.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




Use `wrangler artifacts` commands to manage Artifacts namespaces, repositories, and repo-scoped tokens from the command line.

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




[PreviousREST API](https://developers.cloudflare.com/artifacts/api/rest-api/)[NextGit protocol](https://developers.cloudflare.com/artifacts/api/git-protocol/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/artifacts/api/cli-commands.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
