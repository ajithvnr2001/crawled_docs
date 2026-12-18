---
url: https://developers.cloudflare.com/artifacts/guides/authentication/
title: Authentication \u00b7 Cloudflare Artifacts docs
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:54:01.196216+00:00
---

# Authentication · Cloudflare Artifacts docs

> Source: https://developers.cloudflare.com/artifacts/guides/authentication/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Artifacts](https://developers.cloudflare.com/artifacts/)
  3. /Guides
  4. /Authentication



# Authentication

Last updated Dec 17, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCompare auth methodsAuthenticate the Workers bindingAuthenticate the REST APIAuthenticate the Git protocol

Artifacts uses a different authentication path for each interface. Choose auth based on how your code reaches the repo.

Review [Namespaces](https://developers.cloudflare.com/artifacts/concepts/namespaces/) first, then use one namespace name consistently across each interface.

## Compare auth methods

The following table compares the authentication path for each Artifacts interface:

Interface | Authenticate with | Permissions or scopes | Use for  
---|---|---|---  
Workers binding | Configured `artifacts` binding | Local simulation needs no Cloudflare credentials. Remote development and deployment require Cloudflare CLI (`cf`) or Wrangler authentication. | Worker code that calls `env.ARTIFACTS`  
CLI (`cf` or Wrangler) | `cf auth login`, `wrangler login`, or `CLOUDFLARE_API_TOKEN` | **Artifacts** > **Read** for read commands and **Artifacts** > **Edit** for write commands. | Control-plane CLI operations  
REST API | Cloudflare API token in `Authorization: Bearer ...` | **Artifacts** > **Read** for read routes and **Artifacts** > **Edit** for write routes. | Control-plane HTTP requests  
REST API (browser `/content` routes) | Repo-scoped Artifacts token in `Authorization: Bearer ...` | `read` or `write` (attenuated to read-only) | Browser and client-side read-only HTTP requests with CORS  
Git protocol | Repo-scoped Artifacts token | `read` for clone, fetch, and pull. `write` for push. | Standard Git over HTTPS  
  
Cloudflare API tokens authenticate control-plane access. Repo-scoped Artifacts tokens authenticate Git and [browser `/content`](https://developers.cloudflare.com/artifacts/api/rest-api/#browser-and-cors-access) access.

## Authenticate the Workers binding

The Workers binding uses the `artifacts` binding in your Worker configuration. Your Worker code does not pass a token when it calls `env.ARTIFACTS`.

Add the binding in your Worker configuration:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "artifacts-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-18",
    	env: {
    		ARTIFACTS: bindings.artifacts({ namespace: "default" }),
    	},
    },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "name": "artifacts-worker",
      "main": "src/index.ts",
      "upload_source_maps": true,
      // Set this to today's date
      "compatibility_date": "2026-12-18",
      "artifacts": [
        {
          "binding": "ARTIFACTS",
          "namespace": "default"
        }
      ]
    }
    
    
    name = "artifacts-worker"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-18"
    
    [[artifacts]]
    binding = "ARTIFACTS"
    namespace = "default"

At runtime, deployed Workers use the configured binding directly. Local development with a local Artifacts binding does not require Cloudflare credentials.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To deploy or use `dev: { remote: true }` during development, sign in with `cf auth login` or set `CLOUDFLARE_API_TOKEN`. For details, refer to [Sign in](https://developers.cloudflare.com/cf/get-started/#sign-in) and [Use cf in CI](https://developers.cloudflare.com/cf/ci/).

Wrangler

To deploy or use `remote = true` during development, authenticate Wrangler. For OAuth authentication, refer to [`wrangler login`](https://developers.cloudflare.com/workers/wrangler/commands/general/#login). For CI or headless environments, refer to [Running Wrangler in CI/CD](https://developers.cloudflare.com/workers/ci-cd/).

For the local Git prerequisite, refer to [Local development](https://developers.cloudflare.com/artifacts/guides/local-development/).

## Authenticate the REST API

The REST API uses a Cloudflare API token in the `Authorization` header.
    
    
    export ACCOUNT_ID="<YOUR_ACCOUNT_ID>"
    export ARTIFACTS_NAMESPACE="default"
    export CLOUDFLARE_API_TOKEN="<YOUR_API_TOKEN>"
    export ARTIFACTS_BASE_URL="https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/artifacts/namespaces/$ARTIFACTS_NAMESPACE"

Read repo metadata:
    
    
    curl "$ARTIFACTS_BASE_URL/repos/starter-repo" \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

Create a repo:
    
    
    curl --request POST "$ARTIFACTS_BASE_URL/repos" \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
        "name": "starter-repo"
      }'

## Authenticate the Git protocol

Git uses repo-scoped Artifacts tokens, not Cloudflare API tokens. Mint these tokens from the Workers binding, the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/artifacts/api/cli-commands/), or the REST API, then use them with the repo `remote` URL.

Token scope | Allowed commands  
---|---  
`read` | `git clone`, `git fetch`, `git pull`  
`write` | `git clone`, `git fetch`, `git pull`, `git push`  
  
Use the exact repo `remote` value returned by the Workers binding, the Cloudflare CLI (`cf`), or the REST API:
    
    
    export ARTIFACTS_REMOTE="<PASTE_REMOTE_FROM_CREATE_OR_GET_RESPONSE>"

Use a read token to clone:
    
    
    git -c http.extraHeader="Authorization: Bearer <YOUR_READ_TOKEN>" clone "$ARTIFACTS_REMOTE" artifacts-clone

Use a write token to push:
    
    
    git -c http.extraHeader="Authorization: Bearer <YOUR_WRITE_TOKEN>" push "$ARTIFACTS_REMOTE" HEAD:main

For more information on token handling and authenticated remotes, refer to [Git protocol](https://developers.cloudflare.com/artifacts/api/git-protocol/).

[PreviousREST API](https://developers.cloudflare.com/artifacts/get-started/rest-api/)[NextLocal development](https://developers.cloudflare.com/artifacts/guides/local-development/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/artifacts/guides/authentication.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
