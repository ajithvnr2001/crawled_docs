---
url: https://docs.copilotkit.ai/troubleshooting/common-issues/
title: Common Copilot Issues
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:38.752769+00:00
---

# Common Copilot Issues

> Source: https://docs.copilotkit.ai/troubleshooting/common-issues/

Troubleshooting

# Common Copilot Issues

Network errors, endpoint not found, tunnel timeouts, and other common issues when wiring up CopilotKit with the Built-in Agent.

Copy MarkdownOpen

Have an issue not listed here? Open a ticket on [GitHub](https://github.com/CopilotKit/CopilotKit/issues) or reach out on [Discord](https://discord.com/invite/6dffbvGU3D) and we'll help. PRs adding your own troubleshooting notes are very welcome.

## Network errors / API not foundCopy Anchor Link

### Check your endpoint configuration

Verify the configured `runtimeUrl`.

Copy Text
    
    
    <CopilotKit runtimeUrl="/api/copilotkit">
      {/* Your app */}
    </CopilotKit>

Or, if you're using CopilotCloud:

Copy Text
    
    
    <CopilotKit publicApiKey="<your-copilot-cloud-public-api-key>">
      {/* Your app */}
    </CopilotKit>

Common issues:

  * Missing leading slash in the endpoint path
  * Wrong path relative to your app's base URL (or, if absolute, wrong full URL)
  * Typos in the endpoint path


  * Using CopilotCloud but also setting `runtimeUrl`. Omit `runtimeUrl` and keep only `publicApiKey`



### localhost vs 127.0.0.1

If you're running locally and getting connection errors, try `127.0.0.1` instead of `localhost`:

Copy Text
    
    
    # If this doesn't work:
    http://localhost:3000/api/copilotkit
    
    # Try this instead:
    http://127.0.0.1:3000/api/copilotkit

The cause is usually a local DNS or `/etc/hosts` problem.

### Verify your backend is running

Make sure your backend:

  * Is actually running on the port you expect
  * Is reachable from your frontend
  * Isn't blocked by CORS or a firewall



Revisit the [quickstart](https://docs.copilotkit.ai/quickstart) if you want to double-check your setup.

## "Remote Endpoint not found" errorCopy Anchor Link

If you see `Failed to find or contact remote endpoint at url ...` (error code `REMOTE_ENDPOINT_NOT_FOUND`), the runtime cannot reach the `/info` endpoint.

### Check your FastAPI / backend setup

Confirm the CopilotKit SDK is mounted. If you're using Python + FastAPI, follow the [Remote Python Endpoint](https://docs.copilotkit.ai/reference/v1/sdk/python/RemoteEndpoints) guide.

### Test the /info endpoint directly

Copy Text
    
    
    curl -v -d '{}' http://localhost:8000/copilotkit/info

You should see a `200 OK` and a JSON body like:

Copy Text
    
    
    {
      "actions": [],
      "agents": [
        { "name": "my_agent", "description": "A helpful agent.", "type": "langgraph_agui" }
      ],
      "sdkVersion": "0.1.32"
    }

If you see a different response, check your server logs.

## Tunnel creation hangsCopy Anchor Link

If the tunnel creation process spins indefinitely, your router or ISP might be blocking the tunnel service.

### Router / ISP blocking tunnel connections

Verify connectivity:

Copy Text
    
    
    ping tunnels.devcopilotkit.com
    curl -I https://tunnels.devcopilotkit.com
    telnet tunnels.devcopilotkit.com 443

If any of these fail:

  * Check your router security settings
  * Contact your ISP to see if they're blocking the connection
  * Try a different network to confirm



## The Built-in Agent responds with an empty messageCopy Anchor Link

The cause is usually one of these:

  * The LLM model string isn't supported by the runtime's provider. Check it against [Model Selection](https://docs.copilotkit.ai/model-selection).
  * The Built-in Agent's `prompt` is empty and the user message gives it nothing useful to do. Give the agent a system prompt.
  * A frontend tool is throwing during its handler and the agent is treating the empty result as the turn output. See [Error Debugging](https://docs.copilotkit.ai/error-debugging) for the `tool_handler_failed` code.



## Tools I registered don't show upCopy Anchor Link

  * Open the [Inspector](https://docs.copilotkit.ai/inspector) and look for the **Frontend Tools** tab. If the tab is missing or does not list your tool, the hook call did not run. Make sure that the component is mounted.
  * If the tool is listed but the agent never calls it, the model may not know when to use it. Tweak the `description` to include the trigger phrase. For LangChain agents, also add an explicit instruction in `system_prompt`, especially for mandatory data-fetch tools where the agent must call the tool before answering.
  * For v1 to v2 migrations, `useCopilotAction` split into `useFrontendTool`, `useComponent`, and `useHumanInTheLoop`. Make sure you're using the right one.



## Connect route returns 404 on a fresh threadCopy Anchor Link

If you self-host the runtime and see a `404` from `POST /agent/:agentId/connect` right after the page loads, before any message is sent, it's almost always one of two things:

### The agentId isn't registered (most common)

The runtime returns a `404` with this body when no agent matches the id in the URL:

Copy Text
    
    
    { "error": "Agent not found", "message": "Agent 'default' does not exist" }

The prebuilt components connect to the agent named `"default"` unless you pass an explicit `agentId`. Register one under that key:

Copy Text
    
    
    new CopilotRuntime({ agents: { default: myAgent } });

Confirm the agent shows up by hitting [`GET {runtimeUrl}/info`](https://docs.copilotkit.ai/backend/runtime-endpoints) directly. See also the [error reference](https://docs.copilotkit.ai/error-reference#agent-route-returned-404).

### connect() runs before run() on a new thread

The frontend mints a thread id and may call `connect()` to re-attach **before** the first `run()` has produced any events. If a persistence backend learns about a thread only when a run starts, the first connect can return 404 or another error.

The built-in [`InMemoryAgentRunner`](https://docs.copilotkit.ai/backend/agent-runner) handles the common cases, but a custom runner backed by an external memory layer must handle the "unknown thread" path explicitly. Return an empty `RUN_STARTED`, `MESSAGES_SNAPSHOT`, `RUN_FINISHED` sequence instead of failing. The [AWS AgentCore integration](https://docs.copilotkit.ai/deploy/agentcore) shows the exact pattern.

## Runtime memory keeps growing or the process runs out of heapCopy Anchor Link

A long-lived server on the default `InMemoryAgentRunner` accumulates thread history in process memory.

### Tune or lower the in-memory bounds

The store is bounded by default (1000 threads, 100 runs per thread, ~512 MiB of retained history), but those defaults assume a reasonably sized heap. If your process runs with a small `--max-old-space-size`, or your threads carry unusually large payloads, lower the limits:

Copy Text
    
    
    new InMemoryAgentRunner({ maxThreads: 200, maxBytes: 64 * 1024 ** 2 });

See [bounding in-memory history](https://docs.copilotkit.ai/backend/agent-runner#bounding-in-memory-history) for what each bound covers and what it deliberately does not.

### You saw an eviction warning in the logs

`InMemoryAgentRunner evicted in-memory thread history...` means the bounds are doing their job. The process is safe, but that thread's scrollback is gone and will not come back. If losing history matters, move to a durable runner: [Self-host CopilotKit Intelligence](https://docs.copilotkit.ai/intelligence/self-hosting), or your own [custom runner](https://docs.copilotkit.ai/backend/agent-runner#extending-a-runner-for-a-custom-backend) backed by your datastore.

How is this guide?

GoodBad

[Previous PageDocumentation Contributions](https://docs.copilotkit.ai/contributing/docs-contributions)[Next PageError message reference](https://docs.copilotkit.ai/troubleshooting/error-reference)
