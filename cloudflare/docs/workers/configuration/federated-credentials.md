---
url: https://developers.cloudflare.com/workers/configuration/federated-credentials/
title: Federated credentials (OIDC) \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:43.521812+00:00
---

# Federated credentials (OIDC) · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/configuration/federated-credentials/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /[Configuration](https://developers.cloudflare.com/workers/configuration/)
  4. /Federated credentials (OIDC)



# Federated credentials (OIDC)

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewChoose a provider Built-in providers (federated_credentials) Any other OIDC provider (oidc_tokens)How it worksDevelop and testReference and security model

Connect your Worker to AWS, Google Cloud, Anthropic, OpenAI, or any service that supports OpenID Connect (OIDC) workload identity — including Microsoft Azure, HashiCorp Vault, Kubernetes, and your own APIs — without storing API keys. For built-in providers, Cloudflare proves your Worker's identity and attaches short-lived credentials outside your Worker so your code never sees a secret.

With a federated credential binding, calling an authenticated cloud API looks like a regular `fetch()` call:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    	worker: {
    		name: "orders-worker",
    		entrypoint,
    		// Set this to today's date
    		compatibilityDate: "2026-12-16",
    		env: {
    			ORDERS_AWS: bindings.federatedCredential({
    				provider: "aws",
    				roleArn: "arn:aws:iam::123456789012:role/orders-worker",
    				region: "eu-west-1",
    			}),
    		},
    	},
    });

Wrangler
    
    
    {
      "federated_credentials": [
        {
          "binding": "ORDERS_AWS",
          "provider": "aws",
          "role_arn": "arn:aws:iam::123456789012:role/orders-worker",
          "region": "eu-west-1"
        }
      ]
    }
    
    
    [[federated_credentials]]
    binding = "ORDERS_AWS"
    provider = "aws"
    role_arn = "arn:aws:iam::123456789012:role/orders-worker"
    region = "eu-west-1"

src/index.jsjs
    
    
    export default {
    	async fetch(_request, env) {
    		const s3Response = await env.ORDERS_AWS.fetch(
    			"https://orders-bucket.s3.eu-west-1.amazonaws.com/latest.json",
    		);
    
    		return Response.json({ s3Status: s3Response.status });
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(_request: Request, env: Env): Promise<Response> {
    		const s3Response = await env.ORDERS_AWS.fetch(
    			"https://orders-bucket.s3.eu-west-1.amazonaws.com/latest.json",
    		);
    
    		return Response.json({ s3Status: s3Response.status });
    	},
    } satisfies ExportedHandler<Env>;

You configure trust once on the provider side, declare the binding, and call `env.<BINDING>.fetch()` (or pass the binding to an official SDK). Cloudflare handles token exchange, caching, and request signing outside your Worker.

## Choose a provider

### Built-in providers (`federated_credentials`)

Use `federated_credentials` for AWS, Google Cloud, Anthropic, and OpenAI. Cloudflare exchanges the OIDC token and signs outbound requests outside your Worker — no static keys stored, and no credentials in Worker memory.

### [AWS](https://developers.cloudflare.com/workers/configuration/federated-credentials/aws/)

Call Amazon Web Services (AWS) APIs with automatic STS federation and SigV4 signing.

### [Google Cloud](https://developers.cloudflare.com/workers/configuration/federated-credentials/google-cloud/)

Call Google Cloud and Google Workspace APIs without service account JSON keys.

### [Anthropic](https://developers.cloudflare.com/workers/configuration/federated-credentials/anthropic/)

Call the Claude API with the official SDK or fetch() without static API keys.

### [OpenAI](https://developers.cloudflare.com/workers/configuration/federated-credentials/openai/)

Call the OpenAI API with the official SDK or fetch() without static API keys.

### Any other OIDC provider (`oidc_tokens`)

Use `oidc_tokens` for any other service that supports OIDC workload identity — such as Microsoft Azure, HashiCorp Vault, Kubernetes, or your own APIs. No static keys are stored, and your Worker mints a short-lived JWT with `getToken()`.

### [OIDC tokens](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-tokens/)

Mint short-lived OIDC JWTs with getToken() for Microsoft Azure, HashiCorp Vault, Kubernetes, or your own backend APIs.

### [Custom provider gateways](https://developers.cloudflare.com/workers/configuration/federated-credentials/custom-provider-gateways/)

Isolate oidc_tokens inside a dedicated gateway Worker so application Workers never touch tokens.

Calling an API that does not support OIDC workload identity? Store static keys in [Workers secrets](https://developers.cloudflare.com/workers/configuration/secrets/) (or [Secrets Store](https://developers.cloudflare.com/secrets-store/) when shared across Workers).

## How it works

With `federated_credentials`, neither the OIDC JSON Web Token (JWT) nor the temporary provider credential enters your Worker's memory:
    
    
    flowchart LR
        accTitle: Federated credential binding request flow
        accDescr: Your Worker calls env.ORDERS_AWS.fetch without holding any credentials. Outside Worker memory, Cloudflare validates the destination host, exchanges an OIDC JWT for temporary provider credentials on a cache miss, attaches the credentials, and sends the request to the provider API.
    
        subgraph WORKER["Your Worker (no secrets)"]
            W["env.ORDERS_AWS.fetch(req)"]
        end
    
        subgraph CF["Cloudflare runtime (outside Worker memory)"]
            B["Federated credential binding<br/>Validate host, get temp credentials,<br/>and sign request"]
        end
    
        subgraph PROVIDER["External provider"]
            T["Token endpoint"]
            P["Provider API"]
        end
    
        W -->|"1. HTTPS request"| B
        B -->|"2. OIDC JWT (on cache miss)"| T
        T -->|"3. Temporary credential"| B
        B -->|"4. Authenticated request"| P
        P -->|"5. Response"| W
    

When your Worker calls `env.<BINDING>.fetch(request)`, Cloudflare executes three steps outside your Worker:

  1. **Prove your Worker's identity.** On a cache miss, Cloudflare signs a five-minute OIDC JWT bound to your account ID and Worker ID.
  2. **Exchange and cache outside your Worker.** Cloudflare exchanges the JWT at the provider token endpoint and caches the temporary credential in isolated runtime memory — never at rest and never inside your Worker.
  3. **Validate and authenticate the request.** Cloudflare checks the URL against the provider host allowlist, strips caller authentication headers, blocks redirects, attaches the provider credential (such as an AWS SigV4 signature or an OAuth bearer token), and streams the request and response.



Keeping credentials outside Worker memory reduces the risk of credential leakage through accidental logging, compromised dependencies, Server-Side Request Forgery (SSRF), or prompt-injected AI agents.

## Develop and test

Neither `federated_credentials` nor `oidc_tokens` has a local signer. To test a real provider trust policy, set up [separate trust for a Preview](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#previews), then deploy the Preview:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf previews deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler preview
    
    
    yarn wrangler preview
    
    
    pnpm wrangler preview

For [offline tests](https://developers.cloudflare.com/workers/testing/vitest-integration/#test-federated-credentials-and-oidc-tokens-offline), inject a fake binding with `fetch()`, `handle()`, or `getToken()` before calling your handler. For the difference between remote bindings and remote development, refer to [Local development and testing](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#local-development-and-testing).

## Reference and security model

Refer to [Reference and security model](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/) for:

  * [Finding your account ID, Worker ID, and Preview ID](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#find-your-account-id-and-worker-id)
  * [Configuring Previews and local testing](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#previews)
  * [Security model and separate OIDC issuers](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#security-model)
  * [Handling binding errors](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#handle-errors)
  * [OIDC discovery, JWT claims, and platform limitations](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#issuers-and-oidc-discovery)



[PreviousWorkers Sites configuration](https://developers.cloudflare.com/workers/configuration/sites/configuration/)[NextAWS](https://developers.cloudflare.com/workers/configuration/federated-credentials/aws/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/configuration/federated-credentials/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
