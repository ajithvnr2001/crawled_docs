---
url: https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-tokens/
title: OIDC tokens \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:44.587881+00:00
---

# OIDC tokens · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-tokens/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /…

[Configuration](https://developers.cloudflare.com/workers/configuration/)

  4. /[Federated credentials (OIDC)](https://developers.cloudflare.com/workers/configuration/federated-credentials/)
  5. /OIDC tokens



# OIDC tokens

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Configure the binding2\. Get a token with getToken()3\. Verify tokens in your own APIHandle errorsNext steps

OIDC token bindings (`oidc_tokens`) let your Worker request short-lived OpenID Connect (OIDC) JSON Web Tokens (JWTs) through `env.<BINDING>.getToken()`. Use `oidc_tokens` when calling your own backend APIs, Microsoft Azure, HashiCorp Vault, Kubernetes, or any service without a built-in [`federated_credentials`](https://developers.cloudflare.com/workers/configuration/federated-credentials/) binding.

For AWS, Google Cloud, Anthropic, and OpenAI, prefer [`federated_credentials`](https://developers.cloudflare.com/workers/configuration/federated-credentials/) so tokens never enter Worker memory. If multiple Workers share a third-party provider through `oidc_tokens`, isolate the binding inside a [custom provider gateway](https://developers.cloudflare.com/workers/configuration/federated-credentials/custom-provider-gateways/).

## 1\. Configure the binding

Declare one `oidc_tokens` entry per target audience in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/). Fixing the audience in configuration prevents Worker code from requesting tokens for an unapproved audience:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-16",
    	env: {
    		API_TOKEN: bindings.oidcToken({
    			audience: "https://api.example.com",
    		}),
    	},
    },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "name": "my-worker",
      "main": "src/index.ts",
      // Set this to today's date
      "compatibility_date": "2026-12-16",
      "oidc_tokens": [
        {
          "binding": "API_TOKEN",
          "audience": "https://api.example.com"
        }
      ]
    }
    
    
    name = "my-worker"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-16"
    
    [[oidc_tokens]]
    binding = "API_TOKEN"
    audience = "https://api.example.com"

The following options configure an `oidc_tokens` binding:

Wrangler key | `cloudflare.config.ts` | Required | Description  
---|---|---|---  
`binding` | Property key under `worker.env` | Yes | Name of the binding exposed on `env`.  
`audience` | `audience` | Yes | Exact `aud` claim of every issued JWT (`1` to `2,048` printable ASCII characters, no whitespace).  
`alg` | `alg` | No | Signing algorithm: `"ES256"` (default, ECDSA P-256) or `"RS256"` (RSA-3072, for verifiers such as Microsoft Entra ID that require RSA). `federated_credentials` always uses `"ES256"`.  
  
Run [`wrangler types`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#types) or [`cf workers types`](https://developers.cloudflare.com/cf/projects/#generate-types) to generate TypeScript `Env` types for the binding (`OidcTokenBinding`), then deploy your Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

When a Worker includes an `oidc_tokens` binding, deployment prints the issuer and subject to use in your verifier's trust policy:
    
    
    OIDC tokens for this Worker:
      Issuer:  https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>
      Subject: worker:<WORKER_ID>

To look up your account ID or Worker ID later without redeploying, refer to [Find your account ID and Worker ID](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#find-your-account-id-and-worker-id).

## 2\. Get a token with `getToken()`

Call `env.<BINDING>.getToken()` with no arguments. Every call signs a fresh five-minute JWT (`exp = iat + 300`, `nbf = iat`) with a unique UUID `jti` (JWT ID) using Cloudflare-managed keys, so verifiers that enforce replay protection do not reject retries.

Because anyone holding the JWT can present it until `exp` unless the verifier tracks `jti`, call `getToken()` when you need a fresh assertion, never log tokens or return them in responses, and pass `redirect: "manual"` on outbound `fetch()` calls so redirects cannot forward tokens to another host:

src/index.jsjs
    
    
    export default {
    	async fetch(_request, env) {
    		const token = await env.API_TOKEN.getToken();
    
    		return fetch("https://api.example.com/v1/orders", {
    			headers: { Authorization: `Bearer ${token}` },
    			redirect: "manual",
    		});
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(_request: Request, env: Env): Promise<Response> {
    		const token = await env.API_TOKEN.getToken();
    
    		return fetch("https://api.example.com/v1/orders", {
    			headers: { Authorization: `Bearer ${token}` },
    			redirect: "manual",
    		});
    	},
    } satisfies ExportedHandler<Env>;

Exchange the JWT for a provider access token (OAuth 2.0)

Many cloud providers and identity platforms exchange an OIDC JWT for a provider-scoped access token. The following example performs an OAuth 2.0 token exchange ([RFC 8693 ↗︎](https://www.rfc-editor.org/rfc/rfc8693)):

src/index.jsjs
    
    
    export default {
    	async fetch(_request, env) {
    		const assertion = await env.EXCHANGE_TOKEN.getToken();
    
    		const exchangeResponse = await fetch(
    			"https://auth.example.com/oauth/token",
    			{
    				method: "POST",
    				headers: { "Content-Type": "application/x-www-form-urlencoded" },
    				body: new URLSearchParams({
    					grant_type: "urn:ietf:params:oauth:grant-type:token-exchange",
    					subject_token: assertion,
    					subject_token_type: "urn:ietf:params:oauth:token-type:jwt",
    				}),
    				redirect: "manual",
    			},
    		);
    
    		if (!exchangeResponse.ok) {
    			return new Response("Token exchange failed", { status: 502 });
    		}
    
    		const { access_token } = await exchangeResponse.json();
    
    		return fetch("https://api.example.com/v1/orders", {
    			headers: { Authorization: `Bearer ${access_token}` },
    			redirect: "manual",
    		});
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(_request: Request, env: Env): Promise<Response> {
    		const assertion = await env.EXCHANGE_TOKEN.getToken();
    
    		const exchangeResponse = await fetch(
    			"https://auth.example.com/oauth/token",
    			{
    				method: "POST",
    				headers: { "Content-Type": "application/x-www-form-urlencoded" },
    				body: new URLSearchParams({
    					grant_type: "urn:ietf:params:oauth:grant-type:token-exchange",
    					subject_token: assertion,
    					subject_token_type: "urn:ietf:params:oauth:token-type:jwt",
    				}),
    				redirect: "manual",
    			},
    		);
    
    		if (!exchangeResponse.ok) {
    			return new Response("Token exchange failed", { status: 502 });
    		}
    
    		const { access_token } = (await exchangeResponse.json()) as {
    			access_token: string;
    		};
    
    		return fetch("https://api.example.com/v1/orders", {
    			headers: { Authorization: `Bearer ${access_token}` },
    			redirect: "manual",
    		});
    	},
    } satisfies ExportedHandler<Env>;

Check the OIDC federation documentation for your provider for the exact token endpoint, grant type, and form parameters. If you cache the exchanged access token in memory or share the provider across multiple Workers, wrap the exchange in a [custom provider gateway](https://developers.cloudflare.com/workers/configuration/federated-credentials/custom-provider-gateways/).

Call a private API over Workers VPC

To authenticate requests to a private API behind [Workers VPC](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/) without storing static API keys, bind both the VPC Service and `oidc_tokens` to your Worker, call `getToken()`, and send the JWT in the `Authorization` header:

src/index.jsjs
    
    
    export default {
    	async fetch(_request, env) {
    		const token = await env.API_TOKEN.getToken();
    
    		return env.INTERNAL_API.fetch(
    			"https://internal-api.example.com/v1/orders",
    			{
    				headers: { Authorization: `Bearer ${token}` },
    				redirect: "manual",
    			},
    		);
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(_request: Request, env: Env): Promise<Response> {
    		const token = await env.API_TOKEN.getToken();
    
    		return env.INTERNAL_API.fetch("https://internal-api.example.com/v1/orders", {
    			headers: { Authorization: `Bearer ${token}` },
    			redirect: "manual",
    		});
    	},
    } satisfies ExportedHandler<Env>;

For full Wrangler and `cloudflare.config.ts` configuration, origin JWT verification, and private-network JWKS access, refer to [Authenticate to a private API with OIDC tokens](https://developers.cloudflare.com/workers-vpc/examples/authenticate-private-api-oidc/).

## 3\. Verify tokens in your own API

Tokens signed by `oidc_tokens` use the account-scoped issuer `https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>` and publish public keys at `https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>/.well-known/jwks.json`.

When verifying tokens in your own backend or Worker:

  * **Validate signature and claims:** Verify the signature against your account JSON Web Key Set (JWKS), pin the expected algorithm (`ES256`, or `RS256` if configured), and verify `iss`, `aud`, `sub`, `exp`, and `nbf`.
  * **Match`sub` exactly:** Never match `sub` by prefix or wildcard (such as `worker:<WORKER_ID>*`), because a prefix match also accepts Preview deployments (`worker:<WORKER_ID>:preview:<PREVIEW_ID>`). Check `payload.execution === "deployed"` if your API should reject Previews.
  * **Refetch JWKS on unknown`kid`:** Never hardcode public keys. Use a JWT library that refetches the JWKS automatically when a token presents an unknown `kid`. If your API runs in a private network (for example, behind [Workers VPC](https://developers.cloudflare.com/workers-vpc/)), ensure it has outbound HTTPS egress to your account JWKS URL or reads from an internal JWKS cache or proxy that refreshes on an unknown `kid`.



The following example verifies Cloudflare OIDC tokens using [`jose` ↗︎](https://github.com/panva/jose) (`createRemoteJWKSet` caches the JWKS and refetches automatically when encountering an unknown `kid`):

src/index.jsjs
    
    
    import { createRemoteJWKSet, jwtVerify } from "jose";
    
    const ISSUER = "https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>";
    const JWKS = createRemoteJWKSet(new URL(`${ISSUER}/.well-known/jwks.json`));
    
    export default {
    	async fetch(request) {
    		const authHeader = request.headers.get("Authorization");
    		const token = authHeader?.startsWith("Bearer ")
    			? authHeader.slice(7)
    			: null;
    		if (!token) {
    			return new Response("Unauthorized", { status: 401 });
    		}
    
    		try {
    			const { payload } = await jwtVerify(token, JWKS, {
    				issuer: ISSUER,
    				audience: "https://api.example.com",
    				subject: "worker:<WORKER_ID>",
    				algorithms: ["ES256"],
    			});
    
    			if (payload.execution !== "deployed") {
    				return new Response("Forbidden", { status: 403 });
    			}
    		} catch {
    			return new Response("Unauthorized", { status: 401 });
    		}
    
    		return Response.json({ ok: true });
    	},
    };

src/index.tsts
    
    
    import { createRemoteJWKSet, jwtVerify } from "jose";
    
    const ISSUER = "https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>";
    const JWKS = createRemoteJWKSet(new URL(`${ISSUER}/.well-known/jwks.json`));
    
    export default {
    	async fetch(request: Request): Promise<Response> {
    		const authHeader = request.headers.get("Authorization");
    		const token = authHeader?.startsWith("Bearer ")
    			? authHeader.slice(7)
    			: null;
    		if (!token) {
    			return new Response("Unauthorized", { status: 401 });
    		}
    
    		try {
    			const { payload } = await jwtVerify(token, JWKS, {
    				issuer: ISSUER,
    				audience: "https://api.example.com",
    				subject: "worker:<WORKER_ID>",
    				algorithms: ["ES256"],
    			});
    
    			if (payload.execution !== "deployed") {
    				return new Response("Forbidden", { status: 403 });
    			}
    		} catch {
    			return new Response("Unauthorized", { status: 401 });
    		}
    
    		return Response.json({ ok: true });
    	},
    } satisfies ExportedHandler;

If your binding sets `alg = "RS256"`, update `algorithms` to `["RS256"]`. For the full JWT header, claims table, and discovery endpoints, refer to [Reference and security model](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/).

## Handle errors

If `getToken()` cannot sign a token, it rejects with an `Error`. Uncaught errors fail the request with a [1101 error](https://developers.cloudflare.com/workers/observability/errors/#error-pages-generated-by-workers).

Error message | Cause and resolution  
---|---  
`Internal error (reference: <id>)` | Token signing failed or exceeded its two-second deadline. The binding fails closed without falling back to another algorithm or key. Log the error message for support correlation and retry or return an unavailable response.  
`authorization_error` | The binding metadata failed platform validation.  
  
Log only error messages or request metadata — never log the JWT string itself:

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
    
    		return fetch("https://api.example.com/v1/orders", {
    			headers: { Authorization: `Bearer ${token}` },
    			redirect: "manual",
    		});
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
    
    		return fetch("https://api.example.com/v1/orders", {
    			headers: { Authorization: `Bearer ${token}` },
    			redirect: "manual",
    		});
    	},
    } satisfies ExportedHandler<Env>;

## Next steps

### [Custom provider gateways](https://developers.cloudflare.com/workers/configuration/federated-credentials/custom-provider-gateways/)

Share Azure, Vault, or custom OIDC providers across multiple Workers without exposing tokens to application Workers.

Refer to [Previews](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#previews) to configure `previews.oidc_tokens` (or `isPreview` in `cloudflare.config.ts`). For unit tests, [inject a fake `getToken()`](https://developers.cloudflare.com/workers/testing/vitest-integration/#test-federated-credentials-and-oidc-tokens-offline). Refer to [Platform limitations](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#platform-limitations) for Version URL restrictions.

[PreviousOpenAI](https://developers.cloudflare.com/workers/configuration/federated-credentials/openai/)[NextCustom provider gateways](https://developers.cloudflare.com/workers/configuration/federated-credentials/custom-provider-gateways/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/configuration/federated-credentials/oidc-tokens.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
