---
url: https://developers.cloudflare.com/cf/known-issues/
title: Known issues \u00b7 Cloudflare CLI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.753752+00:00
---

# Known issues · Cloudflare CLI docs

> Source: https://developers.cloudflare.com/cf/known-issues/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare CLI](https://developers.cloudflare.com/cf/)
  3. /Known issues



# Known issues

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCommands that used @file to read local files Text and JSON arguments Binary file uploads

## Commands that used `@file` to read local files

During the beta, some Cloudflare CLI arguments accepted `@filename` as shorthand for reading a local file. A leading `@` can also occur in literal values, including Workers AI model names. Cloudflare removed the shorthand to avoid interpreting those values as file paths.

### Text and JSON arguments

In Bash, use `"$(< ./filename)"` to pass the contents of a file as one argument. In this example, `--certificates` receives the PEM contents.
    
    
    cf ssl mtls-certificates create --ca true --certificates="$(< ./cert.pem)"

The same syntax works for JSON flags such as `--body` and `--filters`.
    
    
    cf observability tail --worker my-worker --filters "$(< ./filters.json)"

In a POSIX shell, use `"$(cat ./filename)"` to read the file. Both forms remove trailing newlines. Expanded values become command-line arguments and can be visible to other processes with permission to inspect them.

On `cf workflows instances create`, `--params` sends a string, even when the value is valid JSON. To send a JSON object, pass it under `params` in `--body`.
    
    
    cf workflows instances create my-workflow --body '{"params":{"key":"value"}}'

### Binary file uploads

Pass plain paths to binary multipart fields. To upload multiple files, pass their paths to `--files`.
    
    
    cf ai to-markdown --files ./first.html ./second.pdf

A leading `@` in a path is part of the filename. If a command exposes `--file`, use it to send the primary payload directly from disk.

[PreviousEnvironment variables](https://developers.cloudflare.com/cf/environment-variables/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cf/known-issues.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
