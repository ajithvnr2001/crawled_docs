---
url: https://docs.copilotkit.ai/angular/auth/
title: Authentication
method: scrapling+scrapegraph
fetched_at: 2026-12-23T09:47:31.583896+00:00
---

# Authentication

> Source: https://docs.copilotkit.ai/angular/auth/

Runtime

# Authentication

Authenticate Angular requests at Copilot Runtime and forward only the identity context your agent needs.

Copy MarkdownOpen

## What authentication protectsCopy Anchor Link

CopilotKit authentication covers two boundaries:

  1. Your Angular app sends its current session token to Copilot Runtime.
  2. Copilot Runtime validates that token before a run starts and forwards only the approved identity or tenant context to the selected agent.



Keep model credentials and service-to-service agent tokens on the server. Browser headers prove the end user's session; they are not a safe place for backend secrets.

## Send the current sessionCopy Anchor Link

Set initial headers in `provideCopilotKit`:

src/app/app.config.ts

Copy Text
    
    
    import { ApplicationConfig } from "@angular/core";
    import { provideCopilotKit } from "@copilotkit/angular";
    
    export const appConfig: ApplicationConfig = {
      providers: [
        provideCopilotKit({
          runtimeUrl: "/api/copilotkit",
          headers: {
            Authorization: `Bearer ${readSessionToken()}`,
          },
        }),
      ],
    };

When sign-in state changes after bootstrap, update the runtime connection through the `CopilotKit` service:

Copy Text
    
    
    import { inject } from "@angular/core";
    import { CopilotKit } from "@copilotkit/angular";
    
    const copilotKit = inject(CopilotKit);
    
    copilotKit.updateRuntime({
      headers: sessionToken
        ? { Authorization: `Bearer ${sessionToken}` }
        : {},
    });

The runnable Angular Showcase uses the same header shape:

app-settings-feature.component.ts

Copy Text
    
    
    const DEMO_AUTH_HEADERS: Readonly<Record<string, string>> = {
      Authorization: "Bearer demo-token-123",
    };

## Send cookies to a cross-origin runtimeCopy Anchor Link

To enable HTTP-only cookie authentication, set `credentials: "include"` and configure CORS on your runtime endpoint:

src/app/app.config.ts

Copy Text
    
    
    import { ApplicationConfig } from "@angular/core";
    import { provideCopilotKit } from "@copilotkit/angular";
    
    export const appConfig: ApplicationConfig = {
      providers: [
        provideCopilotKit({
          runtimeUrl: "https://runtime.example.com/api/copilotkit",
          credentials: "include",
        }),
      ],
    };

Configure the runtime with `credentials: true` and the Angular app's exact origin. Credentialed CORS requests cannot use `*` as the allowed origin.

## Validate every runtime requestCopy Anchor Link

Use the runtime adapter's request hook to reject missing, expired, or unauthorized sessions before CopilotKit discovers or runs an agent:

server.ts

Copy Text
    
    
    import { createCopilotNodeListener } from "@copilotkit/runtime/v2/node";
    
    const listener = createCopilotNodeListener({
      runtime,
      basePath: "/api/copilotkit",
      cors: true,
      hooks: {
        onRequest: async ({ request }) => {
          const token = request.headers
            .get("authorization")
            ?.replace(/^Bearer\s+/i, "");
          const session = token ? await verifySession(token) : null;
    
          if (!session) {
            throw new Response("Unauthorized", { status: 401 });
          }
        },
      },
    });

Apply authorization as well as authentication. A valid user token does not automatically grant access to every agent, tenant, or thread.

To test the hook, start the runtime and send a request with no token:

Copy Text
    
    
    curl -i http://localhost:8200/api/copilotkit/info

The runtime returns `401 Unauthorized`. Send the same request with `-H "Authorization: Bearer <token>"` and a valid token, and it returns the agent list.

## Forward identity deliberatelyCopy Anchor Link

Copilot Runtime forwards `authorization` and eligible `x-*` headers to a self-hosted agent, subject to its denylist. Prefer a small allowlist when your agent needs only specific context:

Copy Text
    
    
    const runtime = new CopilotRuntime({
      agents: { default: myAgent },
      forwardHeaders: {
        allow: ["authorization", "x-tenant-id"],
      },
    });

Server-configured agent headers win over forwarded browser headers. Use that separation for service credentials, and never allow a browser-supplied header to override a backend token.

## Production checklistCopy Anchor Link

Before launch:

  * Validate `/info`, run, connect, stop, thread, and memory requests, not just chat sends.
  * Derive user and tenant identifiers from the verified session instead of trusting arbitrary browser values.
  * Scope thread operations to the authenticated user and project.



Also:

  * Clear frontend headers on sign-out with `updateRuntime({ headers: {} })`.
  * Configure CORS for the deployed Angular origin.
  * Log authorization failures without logging bearer tokens.



## Next stepsCopy Anchor Link

  * [Copilot Runtime](https://docs.copilotkit.ai/angular/backend/copilot-runtime)
  * [Runtime HTTP endpoints](https://docs.copilotkit.ai/angular/backend/runtime-endpoints)
  * [Deploy to any runtime](https://docs.copilotkit.ai/angular/runtime-server-adapter)
  * [Angular API: CopilotKit](https://docs.copilotkit.ai/reference/angular/services/CopilotKit)



How is this guide?

GoodBad

[Previous PageDeploy to any runtime](https://docs.copilotkit.ai/angular/runtime-server-adapter)[Next PageAWS AgentCore](https://docs.copilotkit.ai/angular/deploy/agentcore)
