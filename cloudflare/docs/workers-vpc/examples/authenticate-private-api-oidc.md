---
url: https://developers.cloudflare.com/workers-vpc/examples/authenticate-private-api-oidc/
title: Authenticate to a private API with OIDC tokens \u00b7 Cloudflare Workers VPC
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:43.416912+00:00
---

# Authenticate to a private API with OIDC tokens · Cloudflare Workers VPC

> Source: https://developers.cloudflare.com/workers-vpc/examples/authenticate-private-api-oidc/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers VPC](https://developers.cloudflare.com/workers-vpc/)
  3. /Examples
  4. /Authenticate to a private API with OIDC tokens



# Authenticate to a private API with OIDC tokens

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Configure your Worker2\. Send authenticated requests3\. Deploy and record your Worker identity4\. Verify tokens on your private APINext steps

[Workers VPC Services](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/) route HTTP requests from your Worker into your private network over Cloudflare Tunnel without exposing your API to the public Internet. Adding an [OpenID Connect (OIDC) token binding](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-tokens/) (`oidc_tokens`) alongside your VPC Service binding on the same Worker adds per-Worker cryptographic authentication without storing static API keys.

Each request mints a short-lived Cloudflare-signed JSON Web Token (JWT) bound to your Worker's permanent identity (`sub: "worker:<WORKER_ID>"`), so your private API can authorize individual Workers and distinguish production deployments from Previews.

## Prerequisites

  * A private HTTP API registered as a [VPC Service](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/) (note its Service ID).
  * Outbound HTTPS access from your private API to `https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>/.well-known/jwks.json` — or an internal JSON Web Key Set (JWKS) cache or proxy — so the API can verify rotating Cloudflare signing keys.



## 1\. Configure your Worker

Declare both the `vpc_services` binding and the `oidc_tokens` binding in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/). Set `audience` to an identifier unique to your private API (for example, its internal origin URL):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "private-api-client",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-16",
    	env: {
    		INTERNAL_API: bindings.vpcService({
    			id: "<YOUR_SERVICE_ID>",
    		}),
    		API_TOKEN: bindings.oidcToken({
    			audience: "https://internal-api.example.com",
    		}),
    	},
    },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "name": "private-api-client",
      "main": "src/index.ts",
      // Set this to today's date
      "compatibility_date": "2026-12-16",
      "vpc_services": [
        {
          "binding": "INTERNAL_API",
          "service_id": "<YOUR_SERVICE_ID>"
        }
      ],
      "oidc_tokens": [
        {
          "binding": "API_TOKEN",
          "audience": "https://internal-api.example.com"
        }
      ]
    }
    
    
    name = "private-api-client"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-16"
    
    [[vpc_services]]
    binding = "INTERNAL_API"
    service_id = "<YOUR_SERVICE_ID>"
    
    [[oidc_tokens]]
    binding = "API_TOKEN"
    audience = "https://internal-api.example.com"

There is no offline OIDC signer. In unit tests, [inject a fake `getToken()`](https://developers.cloudflare.com/workers/testing/vitest-integration/#test-federated-credentials-and-oidc-tokens-offline). For an end-to-end test, use a [Preview](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#previews) with a separate verifier policy.

## 2\. Send authenticated requests

Call `env.API_TOKEN.getToken()` to mint a five-minute JWT, attach it as a `Bearer` token on `env.INTERNAL_API.fetch()`, and set `redirect: "manual"` so redirects cannot forward the token to another host. Never log the token or return it in a response:

src/index.jsjs
    
    
    export default {
    	async fetch(_request, env) {
    		let token;
    		try {
    			token = await env.API_TOKEN.getToken();
    		} catch (error) {
    			const message = error instanceof Error ? error.message : String(error);
    			console.error("Failed to issue OIDC token:", message);
    			return new Response("Upstream authentication unavailable", {
    				status: 503,
    			});
    		}
    
    		const response = await env.INTERNAL_API.fetch(
    			"https://internal-api.example.com/v1/orders",
    			{
    				headers: { Authorization: `Bearer ${token}` },
    				redirect: "manual",
    			},
    		);
    
    		return response;
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(_request: Request, env: Env): Promise<Response> {
    		let token: string;
    		try {
    			token = await env.API_TOKEN.getToken();
    		} catch (error) {
    			const message = error instanceof Error ? error.message : String(error);
    			console.error("Failed to issue OIDC token:", message);
    			return new Response("Upstream authentication unavailable", {
    				status: 503,
    			});
    		}
    
    		const response = await env.INTERNAL_API.fetch(
    			"https://internal-api.example.com/v1/orders",
    			{
    				headers: { Authorization: `Bearer ${token}` },
    				redirect: "manual",
    			},
    		);
    
    		return response;
    	},
    } satisfies ExportedHandler<Env>;

## 3\. Deploy and record your Worker identity

Run `wrangler types` (or `cf workers types`) to generate `Env` types, then deploy the Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

Deployment prints the `iss` and `sub` claims to allowlist in your private API:
    
    
    OIDC tokens for this Worker:
      Issuer:  https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>
      Subject: worker:<WORKER_ID>

To look up your account ID or permanent Worker ID later, refer to [Find your account ID and Worker ID](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#find-your-account-id-and-worker-id).

## 4\. Verify tokens on your private API

Validate incoming bearer tokens on your private API against your account JWKS. Verify the signature, pin `algorithms` to `["ES256"]` (or `["RS256"]` if configured on the binding), check `iss` and `aud`, match `sub` exactly, and verify `payload.execution === "deployed"` if your API should reject Previews.

The following Node.js middleware example uses [`jose` ↗︎](https://github.com/panva/jose), which caches the JWKS and refetches automatically when a token presents a rotated key ID (`kid`):

verify-worker-jwt.tsts
    
    
    import { createRemoteJWKSet, jwtVerify } from "jose";
    
    const ISSUER = "https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>";
    const JWKS = createRemoteJWKSet(new URL(`${ISSUER}/.well-known/jwks.json`));
    
    const ALLOWED_SUBJECTS = new Set(["worker:<WORKER_ID>"]);
    
    export async function verifyWorkerRequest(authHeader: string | undefined) {
    	const token = authHeader?.startsWith("Bearer ") ? authHeader.slice(7) : null;
    	if (!token) {
    		throw new Error("Missing bearer token");
    	}
    
    	const { payload } = await jwtVerify(token, JWKS, {
    		issuer: ISSUER,
    		audience: "https://internal-api.example.com",
    		algorithms: ["ES256"],
    	});
    
    	if (
    		typeof payload.sub !== "string" ||
    		!ALLOWED_SUBJECTS.has(payload.sub) ||
    		payload.execution !== "deployed"
    	) {
    		throw new Error("Unauthorized Worker identity");
    	}
    
    	return payload;
    }

Never hardcode public keys or match `sub` by prefix (for example, `worker:<WORKER_ID>*`), because a prefix match also accepts Preview deployments (`worker:<WORKER_ID>:preview:<PREVIEW_ID>`).

If your private network blocks direct outbound Internet egress, proxy or cache `https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>/.well-known/jwks.json` inside your network and refresh it whenever verification encounters an unknown `kid`.

## Next steps

  * Combine OIDC tokens with [Custom CA and client certificates](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/#custom-ca-and-client-certificates) for end-to-end encrypted HTTPS and mutual TLS (mTLS) inside your network.
  * Review the full JWT claims table, Preview identity format, and error handling in [OIDC tokens](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-tokens/) and [Reference and security model](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/).
  * Explore [other Workers VPC examples](https://developers.cloudflare.com/workers-vpc/examples/).



[PreviousAccess a private S3 bucket](https://developers.cloudflare.com/workers-vpc/examples/private-s3-bucket/)[NextConnect to a private database](https://developers.cloudflare.com/workers-vpc/examples/private-database/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-vpc/examples/authenticate-private-api-oidc.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
