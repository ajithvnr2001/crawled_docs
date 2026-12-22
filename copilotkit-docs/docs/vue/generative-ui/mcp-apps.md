---
url: https://docs.copilotkit.ai/vue/generative-ui/mcp-apps/
title: MCP Apps
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:57.218691+00:00
---

# MCP Apps

> Source: https://docs.copilotkit.ai/vue/generative-ui/mcp-apps/

Open-ended

# MCP Apps

Render interactive UI components from MCP servers directly in your chat interface.

Copy MarkdownOpen

## What is this?Copy Anchor Link

MCP Apps are MCP servers that expose tools with associated UI resources. When the agent calls one of these tools, CopilotKit automatically fetches the resource and renders the UI component in the chat. You do not need to write more frontend code.

Key benefits:

  * **Zero frontend code** : UI components are served by the MCP server
  * **Full interactivity** : components can use HTML, CSS, and JavaScript
  * **Secure sandboxing** : content runs in isolated iframes
  * **Thread persistence** : MCP Apps are stored in conversation history and restored on reconnect



## Wire the runtime to your MCP server(s)Copy Anchor Link

Add your servers to `mcpApps.servers` on the runtime. The runtime adds the MCP Apps middleware to every registered agent. When an agent calls a tool that has a UI resource, the middleware gets the resource and sends an `activity` event. The Vue `MCPAppsActivityRenderer` shows it in the chat as a sandboxed iframe.

server.ts

Copy Text
    
    
    import { CopilotRuntime } from "@copilotkit/runtime/v2";
    
    const runtime = new CopilotRuntime({
      agents: { default: agent },
      mcpApps: {
        servers: [
          {
            type: "http",
            url: "https://mcp.example.com/mcp",
            serverId: "support-tools",
          },
        ],
      },
    });

Always pin a serverId

In production, always provide a stable `serverId`. Without it, CopilotKit hashes the server URL, and a URL change (for example between environments) silently breaks restoration of MCP Apps persisted in earlier conversation threads.

## No frontend renderer neededCopy Anchor Link

Unlike custom activity types, the MCP Apps renderer is already registered by `CopilotKitProvider`. A plain `<CopilotChat />` is enough; no manual renderer wiring is required.

src/App.vue

Copy Text
    
    
    <script setup lang="ts">
    import { CopilotChat, CopilotKitProvider } from "@copilotkit/vue/v2";
    </script>
    
    <template>
      <CopilotKitProvider runtime-url="/api/copilotkit">
        <main style="height: 100dvh"><CopilotChat /></main>
      </CopilotKitProvider>
    </template>

Ask the agent to use a tool from your MCP server. The tool's UI appears in the chat as an iframe.

## Sandbox and widget storageCopy Anchor Link

Each MCP App runs in a sandboxed iframe with an opaque origin. A widget can't read your page's cookies, storage or DOM. It can't read responses from your APIs either, unless an API allows cross-origin requests, for example with `Access-Control-Allow-Origin: *`. It can still send requests, so protect state-changing endpoints against cross-site request forgery as you would for any other site. The trade-off is that the widget can't use `localStorage`, `sessionStorage`, `IndexedDB` or cookies of its own either.

Requests a widget makes that need CORS, such as `<script type="module">` and `fetch`, are sent with `Origin: null`. Serve public widget assets with `Access-Control-Allow-Origin: *`. Classic `<script src>` tags don't need CORS. To avoid CORS entirely, bundle the widget into a single HTML file, as the [ext-apps examples](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples) do with `vite-plugin-singlefile`.

The MCP Apps spec pairs `allow-same-origin` with a sandbox served from a separate origin. CopilotKit loads the sandbox inline, so it leaves `allow-same-origin` off rather than give widgets your page's origin.

If you wrote a widget yourself and it needs storage, you can restore `allow-same-origin`:

Trusted widget configuration

Copy Text
    
    
    <script setup lang="ts">
    import { CopilotChat, CopilotKitProvider } from "@copilotkit/vue/v2";
    </script>
    
    <template>
      <CopilotKitProvider
        runtime-url="/api/copilotkit"
        :mcp-apps="{ allowSameOriginFallback: true }"
      >
        <CopilotChat />
      </CopilotKitProvider>
    </template>

Only for widgets you trust

With `allowSameOriginFallback`, every MCP App runs with your page's origin. Any connected MCP server's widget can then read your cookies and storage and act as the signed-in user. Don't enable it if you connect third-party MCP servers.

## Transport typesCopy Anchor Link

The middleware supports two transport types:

### HTTPCopy Anchor Link

Use this format to connect to an MCP server that accepts standard HTTP requests:

Copy Text
    
    
    {
      type: "http",
      url: "http://localhost:3101/mcp",
      serverId: "my-http-server"
    }

### SSECopy Anchor Link

Use this format to connect to an MCP server that streams events over a persistent connection:

Copy Text
    
    
    {
      type: "sse",
      url: "https://mcp.example.com/sse",
      headers: {
        "Authorization": "Bearer token"
      },
      serverId: "my-sse-server"
    }

Keep credentials on the runtime; do not expose private MCP tokens in Vue code.

## Example MCP serversCopy Anchor Link

Try these open-source MCP Apps servers to get started:

  * [Excalidraw](https://mcp.excalidraw.com): collaborative whiteboard rendered in-chat
  * [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps): canonical reference implementations



## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/vue/langgraph-python/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/vue/langgraph-typescript/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/vue/langgraph-fastapi/generative-ui/mcp-apps)### [Langchain DeepAgents](https://docs.copilotkit.ai/vue/deepagents/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/vue/google-adk/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/vue/google-adk-js/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/vue/mastra/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/vue/crewai-crews/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/vue/pydantic-ai/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/vue/google-antigravity/generative-ui/mcp-apps)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/vue/openai-agents-python/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/vue/cloudflare-agents/generative-ui/mcp-apps)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/vue/claude-sdk-python/generative-ui/mcp-apps)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/vue/claude-sdk-typescript/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/vue/agno/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/vue/ag2/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/vue/llamaindex/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/vue/strands/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/vue/strands-typescript/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/vue/ms-agent-python/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/vue/ms-agent-dotnet/generative-ui/mcp-apps)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/vue/ms-agent-harness-dotnet/generative-ui/mcp-apps)

How is this guide?

GoodBad

[Previous PageTool Call Rendering](https://docs.copilotkit.ai/vue/generative-ui/tool-rendering)[Next PageShared State](https://docs.copilotkit.ai/vue/shared-state)
