---
url: https://docs.copilotkit.ai/backend/self-managed-agents/
title: Self-managed agents
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:59.143732+00:00
---

# Self-managed agents

> Source: https://docs.copilotkit.ai/backend/self-managed-agents/

Runtime

# Self-managed agents

Connect AG-UI agents that you host and secure yourself.

Copy MarkdownOpen

If you host and secure your own AG-UI agent, the frontend can call it directly, without the CopilotKit [runtime](https://docs.copilotkit.ai/backend/copilot-runtime). Use `selfManagedAgents` in production. For local development, use `agents__unsafe_dev_only` in React or `agents` in Angular.

## Production: self-managed agentsCopy Anchor Link

`selfManagedAgents` is the supported configuration option for connecting agents you manage yourself, for example an [`HttpAgent`](https://docs.copilotkit.ai/backend/ag-ui) pointing at an AG-UI-compatible backend you own and have already secured:

Copy Text
    
    
    import { HttpAgent } from "@ag-ui/client";
    import { CopilotKit } from "@copilotkit/react-core/v2";
    
    const supportAgent = new HttpAgent({
      url: "https://agents.example.com/support",
    });
    
    <CopilotKit
      selfManagedAgents={{ "support-agent": supportAgent }}
    >
      <YourApp />
    </CopilotKit>;

Each key is the `agentId` that chat components and frontend agent APIs use to address that agent. Self-managed agents use your transport and your security model. Because the requests don't pass through the CopilotKit runtime, the runtime's server-side auth, middleware, and routing do not apply. Your agent endpoint must [authenticate and authorize every request](https://docs.copilotkit.ai/auth).

Open a chat that uses the `support-agent` agent ID and send a message. The endpoint at `https://agents.example.com/support` receives the run, and its reply streams into the chat.

Part of CopilotKit Intelligence

`selfManagedAgents` is part of the CopilotKit Intelligence [Enterprise plan](https://docs.copilotkit.ai/intelligence/intelligence-platform). [Talk to an engineer](https://copilotkit.ai/talk-to-an-engineer) about licensing for production use.

You can combine `selfManagedAgents` with `runtimeUrl`. Runtime-discovered agents and self-managed agents coexist; address each by its `agentId`.

## Development: local agentsCopy Anchor Link

`agents__unsafe_dev_only` accepts the same shape: a map of `agentId` to `AbstractAgent`. The name is intentionally loud. Use it only for local development and prototyping.

Copy Text
    
    
    import { HttpAgent } from "@ag-ui/client";
    import { CopilotKit } from "@copilotkit/react-core/v2";
    
    const myAgent = new HttpAgent({ url: "http://localhost:8000" });
    
    <CopilotKit agents__unsafe_dev_only={{ "my-agent": myAgent }}>
      <YourApp />
    </CopilotKit>;

Use it when you connect an agent on your own machine and do not have a runtime yet. Don't ship it to production. Switch to `selfManagedAgents` if you intend to manage and secure the connection yourself, or move the agent behind the [runtime](https://docs.copilotkit.ai/backend/copilot-runtime).

## How they relateCopy Anchor Link

Both sources feed the same client-side agent registry. When both are supplied they are merged, and **`selfManagedAgents` wins on a key collision**:

Copy Text
    
    
    // effective agents ≈ { ...agents__unsafe_dev_only, ...selfManagedAgents }

If at least one agent is registered through either provider option, the frontend configuration check passes.

You won't get the `Missing required prop: 'runtimeUrl' or 'publicApiKey' or 'publicLicenseKey'` error; see the [error reference](https://docs.copilotkit.ai/troubleshooting/error-reference).

| `selfManagedAgents`| Local agents  
---|---|---  
**Intended for**|  Production, agents you manage| Local dev / prototyping  
**Auth**|  Your responsibility| Your responsibility  
**Runtime middleware / routing**|  Not applied| Not applied  
**Precedence on collision**|  Wins| Overridden by `selfManagedAgents`  
  
How is this guide?

GoodBad

[Previous PageMessage history](https://docs.copilotkit.ai/backend/message-history)[Next PageConnect AG-UI agents](https://docs.copilotkit.ai/backend/ag-ui)
