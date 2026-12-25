---
url: https://docs.copilotkit.ai/auth/
title: Authentication
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:55.461756+00:00
---

# Authentication

> Source: https://docs.copilotkit.ai/auth/

Runtime

# Authentication

Pass user auth context from your frontend to the agent so it can scope tools, data, and decisions to the signed-in user.

Copy MarkdownOpen

Authentication

DemoCode

[](https://showcase-built-in-agent-production.up.railway.app/demos/auth "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/built-in-agent/src/app/demos/auth "View the code on GitHub")

Waking up the demo

You have a chat surface or a hook driving an agent and you want every agent run to know _who_ the request came from. By the end of this guide, your frontend will forward a token, and your backend will verify it before any agent code runs. If several users share one deployment, Thread authorization shows how to keep each user in their own threads.

## When to use thisCopy Anchor Link

  * **Multi-tenant apps** where the agent reads or writes per-user data.
  * **Tool gating** where some tools should only run for authorised users.
  * **Audit and billing** where every run needs an identity to attribute it to.
  * **Session-aware UX** where the agent's behaviour depends on the user's role or permissions.



If you run the TypeScript runtime without Intelligence and do not need any of those, your agent can run anonymously. Intelligence runtimes require a trusted application-user identity for protected web requests.

Runtime authentication APIs

The runtime hooks on this page use the TypeScript API. Python, Go, Ruby, and C#/.NET use their host's request and authentication APIs; follow their [Intelligence setup examples](https://docs.copilotkit.ai/intelligence/quickstart#connect-your-runtime). In every language, resolve the user from a verified session or token and keep the Intelligence API key on the server.

## FrontendCopy Anchor Link

Pass your token via the `headers` prop on `<CopilotKit>`. CopilotKit forwards every request with that header attached.

frontend/src/app/page.tsx

Copy Text
    
    
    import { CopilotKit } from "@copilotkit/react-core/v2";
    
    <CopilotKit
      runtimeUrl="/api/copilotkit"
      headers={{
        Authorization: `Bearer ${userToken}`,
      }}
    >
      <YourApp />
    </CopilotKit>

## BackendCopy Anchor Link

Wire authentication into the V2 runtime via the `onRequest` hook. The hook runs before any agent code and receives the raw `Request`. Read the `Authorization` header there and verify the token. If the token is not valid, throw a `401` response:

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import type { NextRequest } from "next/server";
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
    } from "@copilotkit/runtime/v2";
    
    const runtime = new CopilotRuntime({ agents: { default: myAgent } });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
      hooks: {
        onRequest: ({ request }) => {
          const authHeader = request.headers.get("authorization");
          if (!authHeader?.startsWith("Bearer ")) {
            throw new Response(
              JSON.stringify({ error: "unauthorized" }),
              { status: 401, headers: { "content-type": "application/json" } },
            );
          }
          const token = authHeader.slice("Bearer ".length);
          const user = verifyJwt(token); // your validation
          // attach user to request-scoped context here
        },
      },
    });
    
    export const POST = (req: NextRequest) => handler(req);
    export const GET = (req: NextRequest) => handler(req);
    export const PATCH = (req: NextRequest) => handler(req);
    export const DELETE = (req: NextRequest) => handler(req);

To check the gate, remove `headers` from `<CopilotKit>` and reload the page. The requests to `/api/copilotkit` return `401`. Put the header back and send a message. The agent replies.

Coming from v1? See [Migrate to v2](https://docs.copilotkit.ai/migrate/v2).

## Tool gatingCopy Anchor Link

The most common reason to wire auth is so individual tools can decline to run. Read the resolved user inside the tool's handler and bail if the role doesn't match:

Copy Text
    
    
    def delete_record(record_id: str, *, user: User):
        if "admin" not in user.permissions:
            raise PermissionError("admin role required")
        # do the delete

This composes with [Human in the loop](https://docs.copilotkit.ai/human-in-the-loop): gate on auth first, surface a confirmation card next, execute last.

## Thread authorizationCopy Anchor Link

If several users share one deployment, each user must reach only their own threads. A verified token does not do this by itself. How much you build depends on your runtime:

Runtime| Who scopes threads to a user  
---|---  
`CopilotRuntime` with `intelligence`| The runtime, via `identifyUser`.  
`CopilotRuntime` from `@copilotkit/runtime/v2` without `intelligence`, with `identifyUser`| The runtime, with `InMemoryAgentRunner` or new `SqliteAgentRunner` threads. Legacy SQLite histories remain reachable by id; see below.  
Anything else: no `identifyUser`, a custom runner, or a custom store| You do. See Scope threads yourself.  
  
### CopilotKit Intelligence scopes thread routesCopy Anchor Link

The Intelligence runtime requires an `identifyUser` callback. Construction throws without one (or without at least one Channel). It runs on the server, once per request, and the id it returns is the scope the runtime hands to the platform. (`intelligence` below is a `CopilotKitIntelligence` instance; [Connect your runtime to Intelligence](https://docs.copilotkit.ai/intelligence/quickstart) covers building it.)

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    const runtime = new CopilotRuntime({
      agents: { default: agent },
      intelligence,
      identifyUser: async (request) => {
        const session = await verifyAppSession(request); // Your server-side auth.
        if (!session?.user) throw new Error("Unauthorized"); // Backstop; see below.
    
        return { id: session.user.id, name: session.user.name };
      },
    });

`identifyUser` is not an authentication gate

Most routes resolve the caller through `identifyUser`, but **not all of them do**. The ones that don't never invoke your callback at all. Rejecting unauthenticated requests is `onRequest`'s job: it runs before routing, on every route, without exception. Treat `identifyUser` as the thing that _names_ an already-authenticated caller, never as the thing that decides whether a caller gets in.

Where a route does resolve the caller, what matters next is whether that id is actually _carried to the platform_ as a scope:

Route| Scoped to the resolved user?  
---|---  
`agent/run`, `agent/connect`| Yes  
`threads/list`| Yes, and filtered by `agentId`, so `useThreads` returns the caller's threads rather than the project's  
`threads/messages`| Yes  
`threads/update` (rename via `PATCH`, delete via `DELETE`), `threads/archive`| Yes  
Thread subscription token| Yes  
`threads/events`, `threads/state`| Yes. The thread is fetched as the caller before the events or state are read  
`agent/stop`| Yes: the thread is fetched as the caller before the run is aborted  
  
For everything in the Yes rows there is no ownership table to build. What you own is `identifyUser` itself:

  * **Derive the id from a server-verified credential.** The callback receives the raw `Request`; whatever it returns is trusted from there on. Reading a user id straight out of a header or request body hands every caller the ability to name themselves.
  * **Return a stable id.** It is the key threads hang off. If you change it (for example, by swapping an email for a subject claim), that user's existing threads stop resolving.
  * **Send the`401` from `onRequest`.** Some routes, such as `transcribe` and `agent/suggest`, never call `identifyUser`. A throw in `identifyUser` returns a `500`, and a malformed id returns a `400`. Authenticate in `onRequest`, which runs on every route and can throw a `Response`. Keep the throw in `identifyUser` as a backstop.



A static `identifyUser` value is suitable only for a single-user demo. In a multi-user application every request must resolve the authenticated user, or those users share one thread scope.

See [Scope AG-UI Streams to the signed-in user](https://docs.copilotkit.ai/threads-lifecycle#scope-rich-threads-to-the-signed-in-user) for the full runtime contract.

### Scope threads yourselfCopy Anchor Link

Without `identifyUser`, the runtime has no user to bind a thread to. A thread created without identity then works as a capability: whoever holds its id can read and continue that thread.

The default `InMemoryAgentRunner` and `SqliteAgentRunner` enforce ownership when you set `identifyUser` on the `CopilotRuntime` from `@copilotkit/runtime/v2`: new threads belong to the identity of their first run, and another user's thread reads like an unknown one. An auth hook alone does not do this, because it tells the runtime nothing about who the caller is. The compatibility `CopilotRuntime` from `@copilotkit/runtime` forwards `identifyUser` only with Intelligence, so its local threads stay reachable by id.

SQLite histories stored before owners were recorded (schema 1) stay unowned and reachable by id, even after an identified run. Apply your own authorization gate or migration policy to those histories.

Without `identifyUser`, `InMemoryAgentRunner` returns `403` for `GET /threads` and `POST /threads/clear` unless you set `threads: { access: "open" }`. Any caller holding an anonymous thread's id can use the other [thread routes](https://docs.copilotkit.ai/backend/runtime-endpoints#thread-routes) to read and continue that thread. The `"open"` option also allows listing and clearing anonymous threads; it never makes an identified user's threads reachable by other users or anonymous callers. Anything extending `InMemoryAgentRunner`, such as `AgentCoreRunner`, inherits the same store. `SqliteAgentRunner` does not serve local read routes: those return `422`.

The rest of this section is the pattern for a custom store or a runner that does not enforce owners.

#### Own the mappingCopy Anchor Link

Whatever stores your threads, keep a record of who each one belongs to. The minimum is a table your runtime can query:

Copy Text
    
    
    create table thread_owners (
      thread_id text primary key,
      user_id   text not null
    );
    create index on thread_owners (user_id);

Write a row when a conversation is first created. See [minting a thread with your own API](https://docs.copilotkit.ai/threads-lifecycle#creating-a-thread-with-your-own-api-on-the-first-message) for where that hooks into the chat lifecycle.

#### Enforce it in `onBeforeHandler`Copy Anchor Link

`onRequest` runs before routing, so it can't see which thread is being addressed. `onBeforeHandler` runs after, and receives a `route` that names the operation and (for thread-scoped routes) the `threadId`:

Copy Text
    
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
      hooks: {
        onRequest: async ({ request }) => {
          // Authenticate first: reject anonymous callers outright.
          const user = await verifyRequest(request);
          if (!user) throw new Response("Unauthorized", { status: 401 });
        },
    
        onBeforeHandler: async ({ request, route }) => {
          const user = await verifyRequest(request);
    
          // Routes that name a thread directly.
          if ("threadId" in route) {
            if (!(await userOwnsThread(user.id, route.threadId))) {
              throw new Response("Forbidden", { status: 403 });
            }
            return;
          }
    
          // agent/run and agent/connect carry the thread in the body instead.
          if (route.method === "agent/run" || route.method === "agent/connect") {
            // Clone: the handler still needs to read the original body.
            const { threadId } = await request.clone().json();
            if (threadId && !(await userOwnsThread(user.id, threadId))) {
              throw new Response("Forbidden", { status: 403 });
            }
          }
        },
      },
    });

The routes that carry a `threadId` on `route` are `agent/stop`, `threads/update`, `threads/archive`, `threads/messages`, `threads/events`, and `threads/state`.

A thread id is not a secret

Treat `threadId` as a public identifier, like a database primary key in a URL. It travels through the browser, appears in logs, and is trivially enumerable if you mint sequential ids. Authorization has to be an explicit ownership check, never "they knew the id, so they must own it". Minting UUIDs makes guessing impractical but is not itself a control.

#### Filter the thread listCopy Anchor Link

`threads/list` has no `threadId` to check, so `onBeforeHandler` has nothing to authorize against. Off the platform, a custom store returns exactly what you wrote. Build the list from your own ownership table instead, and drive the chat with the selected id.

Filter server-side. Hiding rows in the UI leaves the underlying route open.

`threads/clear` is the other route with no `threadId` on `route`, so the only decision `onBeforeHandler` can make is whether to allow the call. With the in-memory runner, the route returns `403` without `identifyUser` unless `threads: { access: "open" }` is set. That option clears anonymous threads. With `identifyUser` on the `/v2` runtime, it clears only the caller's threads.

With no platform thread store, the ownership table above _is_ your thread list.

## Security checklistCopy Anchor Link

  * **Always validate** the token on the backend. Never trust the frontend's claim.
  * **Scope every read and write** to the resolved user. Auth context only matters if you actually use it to filter data.
  * **Authenticate in`onRequest`.** It is the only hook that runs on every route. `identifyUser` names a caller; it does not gate one, and some routes never invoke it.
  * **Bind threads to a user.** On CopilotKit Intelligence that means a correct `identifyUser`. Off it, set `identifyUser` on a `/v2` runtime with a runner that enforces owners, or add an ownership check on every thread route rather than only at login. See Thread authorization.
  * **Use HTTPS in production.** The Bearer token is sensitive.



### LaterCopy Anchor Link

  * **Don't log raw tokens.** Log the resolved user id (or `anonymous`) instead.
  * **Refresh strategy.** Your frontend is responsible for rotating expired tokens before they reach the agent. CopilotKit doesn't refresh on your behalf.



## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/auth)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/auth)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/langgraph-fastapi/auth)### [Langchain DeepAgents](https://docs.copilotkit.ai/deepagents/auth)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/google-adk/auth)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/google-adk-js/auth)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/mastra/auth)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/crewai-crews/auth)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/pydantic-ai/auth)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/google-antigravity/auth)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/openai-agents-python/auth)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/cloudflare-agents/auth)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/claude-sdk-python/auth)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/claude-sdk-typescript/auth)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/agno/auth)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/ag2/auth)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/llamaindex/auth)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/strands/auth)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/strands-typescript/auth)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/ms-agent-python/auth)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/ms-agent-dotnet/auth)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/ms-agent-harness-dotnet/auth)

How is this guide?

GoodBad

[Previous PageDeploy to any runtime](https://docs.copilotkit.ai/runtime-server-adapter)[Next PageAWS AgentCore](https://docs.copilotkit.ai/deploy/agentcore)
