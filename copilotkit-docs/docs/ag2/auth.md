---
url: https://docs.copilotkit.ai/ag2/auth/
title: Authentication
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:55.967877+00:00
---

# Authentication

> Source: https://docs.copilotkit.ai/ag2/auth/

Runtime

# Authentication

Pass user auth context from your frontend to the agent so it can scope tools, data, and decisions to the signed-in user.

Copy MarkdownOpen

Authentication

DemoCode

[](https://showcase-ag2-production.up.railway.app/demos/auth "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/ag2/src/app/demos/auth "View the code on GitHub")

Waking up the demo

You have a chat surface or a hook driving an agent and you want every agent run to know _who_ the request came from. By the end of this guide, your frontend will forward a token, and your backend will verify it before any agent code runs. If several users share one deployment, Thread authorization shows how to keep each user in their own threads.

## When to use thisCopy Anchor Link

  * **Multi-tenant apps** where the agent reads or writes per-user data.
  * **Tool gating** where some tools should only run for authorised users.
  * **Audit and billing** where every run needs an identity to attribute it to.
  * **Session-aware UX** where the agent's behaviour depends on the user's role or permissions.



If you run the TypeScript runtime without Intelligence and do not need any of those, your agent can run anonymously. Intelligence runtimes require a trusted application-user identity for protected web requests.

Runtime authentication APIs

The runtime hooks on this page use the TypeScript API. Python, Go, Ruby, and C#/.NET use their host's request and authentication APIs; follow their [Intelligence setup examples](https://docs.copilotkit.ai/ag2/intelligence/quickstart#connect-your-runtime). In every language, resolve the user from a verified session or token and keep the Intelligence API key on the server.

## FrontendCopy Anchor Link

Pass your token via the `headers` prop. CopilotKit forwards it to AG2's `/chat` endpoint as a request header.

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

The backend has two responsibilities: validate the token before the agent dispatches, and thread the resolved user identity into the run as a **dependency** so tools can read it later. Dependencies stay server-side. Unlike conversation variables, they are never streamed to the client as state.

The samples below need AG2 1.1.2 or later, the version the [quickstart](https://docs.copilotkit.ai/ag2/quickstart) installs. `ag2.ag_ui` ships in 1.1.2. Versions before 1.0 use the module name `autogen`.

Start by validating the token on AG2's `/chat` endpoint. The `Authorization` header arrives as a normal FastAPI `Header(...)` parameter:

backend/server.py

Copy Text
    
    
    from fastapi import FastAPI, Header, HTTPException
    from fastapi.responses import StreamingResponse
    
    from ag2 import Agent
    from ag2.ag_ui import AGUIStream, RunAgentInput
    from ag2.config import OpenAIResponsesConfig
    
    agent = Agent(
        name="assistant",
        prompt="You are a helpful assistant.",
        config=OpenAIResponsesConfig(model="gpt-6-luna"),
    )
    
    stream = AGUIStream(agent)
    app = FastAPI()
    
    def validate_your_token(token: str) -> dict:
        if token != "valid-token":
            raise HTTPException(status_code=401, detail="Unauthorized")
        return {
            "user_id": "user_123",
            "role": "member",
            # The scope `get_account_data` below checks against.
            "allowed_accounts": ["acct_456"],
        }
    
    @app.post("/chat")
    async def run_agent(
        message: RunAgentInput,
        accept: str | None = Header(None),
        authorization: str | None = Header(None),
    ) -> StreamingResponse:
        if not authorization:
            raise HTTPException(status_code=401, detail="Missing authorization header")
    
        token = authorization.replace("Bearer ", "")
        user_info = validate_your_token(token)
    
        return StreamingResponse(
            stream.dispatch(message, dependencies={"auth_user": user_info}, accept=accept),
            media_type=accept or "text/event-stream",
        )

Once the token is validated, AG2's tools can request the user identity with the `Inject` annotation. This is how you make individual tool calls aware of who's asking, without having to thread the user object manually through every helper, and without exposing it to the LLM or the client:

backend/tools.py

Copy Text
    
    
    from typing import Annotated
    
    from ag2 import Inject, tool
    
    @tool
    def get_account_data(
        account_id: str,
        auth_user: Annotated[dict, Inject("auth_user")],
    ) -> dict:
        """Return account data for the authenticated user."""
        if not auth_user:
            return {"error": "unauthorized"}
        if account_id not in auth_user.get("allowed_accounts", []):
            return {"error": "forbidden"}
        return {"account_id": account_id, "owner": auth_user["user_id"]}

Finally, register the tool on the agent so the LLM can call it:

backend/server.py

Copy Text
    
    
    from backend.tools import get_account_data 
    
    agent = Agent(
        name="assistant",
        prompt="You are a helpful assistant.",
        config=OpenAIResponsesConfig(model="gpt-6-luna"),
        tools=[get_account_data],
    )

If you expose the capabilities `GET` route (`stream.capabilities()`, see [AG-UI](https://docs.copilotkit.ai/ag2/backend/ag-ui)), apply the same token check to it, so it does not describe your agent to anonymous callers.

### TroubleshootingCopy Anchor Link

  * **Token not reaching the backend** : pass `Authorization` in the `headers` prop, and confirm the runtime forwards it to AG2's `/chat` endpoint. See [Forwarding request headers](https://docs.copilotkit.ai/ag2/backend/copilot-runtime#forwarding-request-headers-to-your-agent).
  * **Invalid token format** : handle raw tokens and `Bearer <token>` the same way.
  * **Unexpected anonymous access** : check `authorization` before you call `stream.dispatch(...)`.



## Tool gatingCopy Anchor Link

The most common reason to wire auth is so individual tools can decline to run. Read the resolved user inside the tool's handler and bail if the role doesn't match:

Copy Text
    
    
    def delete_record(record_id: str, *, user: User):
        if "admin" not in user.permissions:
            raise PermissionError("admin role required")
        # do the delete

This composes with [Human in the loop](https://docs.copilotkit.ai/ag2/human-in-the-loop): gate on auth first, surface a confirmation card next, execute last.

## Thread authorizationCopy Anchor Link

If several users share one deployment, each user must reach only their own threads. A verified token does not do this by itself. How much you build depends on your runtime:

Runtime| Who scopes threads to a user  
---|---  
`CopilotRuntime` with `intelligence`| The runtime, via `identifyUser`.  
`CopilotRuntime` from `@copilotkit/runtime/v2` without `intelligence`, with `identifyUser`| The runtime, with `InMemoryAgentRunner` or new `SqliteAgentRunner` threads. Legacy SQLite histories remain reachable by id; see below.  
Anything else: no `identifyUser`, a custom runner, or a custom store| You do. See Scope threads yourself.  
  
### CopilotKit Intelligence scopes thread routesCopy Anchor Link

The Intelligence runtime requires an `identifyUser` callback. Construction throws without one (or without at least one Channel). It runs on the server, once per request, and the id it returns is the scope the runtime hands to the platform. (`intelligence` below is a `CopilotKitIntelligence` instance; [Connect your runtime to Intelligence](https://docs.copilotkit.ai/ag2/intelligence/quickstart) covers building it.)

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

See [Scope AG-UI Streams to the signed-in user](https://docs.copilotkit.ai/ag2/threads-lifecycle#scope-rich-threads-to-the-signed-in-user) for the full runtime contract.

### Scope threads yourselfCopy Anchor Link

Without `identifyUser`, the runtime has no user to bind a thread to. A thread created without identity then works as a capability: whoever holds its id can read and continue that thread.

The default `InMemoryAgentRunner` and `SqliteAgentRunner` enforce ownership when you set `identifyUser` on the `CopilotRuntime` from `@copilotkit/runtime/v2`: new threads belong to the identity of their first run, and another user's thread reads like an unknown one. An auth hook alone does not do this, because it tells the runtime nothing about who the caller is. The compatibility `CopilotRuntime` from `@copilotkit/runtime` forwards `identifyUser` only with Intelligence, so its local threads stay reachable by id.

SQLite histories stored before owners were recorded (schema 1) stay unowned and reachable by id, even after an identified run. Apply your own authorization gate or migration policy to those histories.

Without `identifyUser`, `InMemoryAgentRunner` returns `403` for `GET /threads` and `POST /threads/clear` unless you set `threads: { access: "open" }`. Any caller holding an anonymous thread's id can use the other [thread routes](https://docs.copilotkit.ai/ag2/backend/runtime-endpoints#thread-routes) to read and continue that thread. The `"open"` option also allows listing and clearing anonymous threads; it never makes an identified user's threads reachable by other users or anonymous callers. Anything extending `InMemoryAgentRunner`, such as `AgentCoreRunner`, inherits the same store. `SqliteAgentRunner` does not serve local read routes: those return `422`.

The rest of this section is the pattern for a custom store or a runner that does not enforce owners.

#### Own the mappingCopy Anchor Link

Whatever stores your threads, keep a record of who each one belongs to. The minimum is a table your runtime can query:

Copy Text
    
    
    create table thread_owners (
      thread_id text primary key,
      user_id   text not null
    );
    create index on thread_owners (user_id);

Write a row when a conversation is first created. See [minting a thread with your own API](https://docs.copilotkit.ai/ag2/threads-lifecycle#creating-a-thread-with-your-own-api-on-the-first-message) for where that hooks into the chat lifecycle.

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



How is this guide?

GoodBad

[Previous PageDeploy to any runtime](https://docs.copilotkit.ai/ag2/runtime-server-adapter)[Next PageAWS AgentCore](https://docs.copilotkit.ai/ag2/deploy/agentcore)
