---
url: https://docs.copilotkit.ai/claude-sdk-typescript/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:41.494338+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/claude-sdk-typescript/quickstart/

# Quickstart

Run a Claude Agent SDK TypeScript agent behind CopilotKit.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your Claude Agent SDK for TypeScript agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

This quickstart gives you two working paths:

  * **Start from scratch** to scaffold the full Claude Agent SDK TypeScript showcase.
  * **Use an existing agent** to expose your own Claude Agent SDK process over AG-UI and connect it to a React app.



## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * An Anthropic API key
  * Node.js 20.9+
  * Your favorite package manager



## Getting startedCopy Anchor Link

### Choose your starting pointCopy Anchor Link

Start from scratch

Scaffold the canonical Claude Agent SDK TypeScript starter.

Use an existing agent

I already have a Claude Agent SDK TypeScript agent and want to add CopilotKit.

### Run the CLICopy Anchor Link

Copy Text
    
    
    npx copilotkit@latest init --framework claude-sdk-typescript

The starter contains these pieces:

  * `agent/src/server.ts` \- the AG-UI server for the agent. It listens on port 8000.
  * `agent/src/agent.ts` \- the agent. It passes the system prompt and the backend tools to `ClaudeAgentAdapter`.
  * `src/app/api/copilotkit/[[...slug]]/route.ts` \- the CopilotKit runtime route. It registers the agent as `default` and reaches it with `HttpAgent`.
  * `src/app/page.tsx` \- the starter UI to inspect first



### Configure your environmentCopy Anchor Link

Copy the example file in the generated project root:

Copy Text
    
    
    cp .env.example .env

Then add your Anthropic API key to `.env`:

.env

Copy Text
    
    
    ANTHROPIC_API_KEY=your_anthropic_api_key

The other values in `.env.example` are optional:

  * `COPILOTKIT_AGENT_MODEL` sets the Claude model as `anthropic:<model>`. The agent runs Anthropic models only.
  * `AGENT_URL` is the address the runtime route uses to reach the agent. The default is `http://localhost:8000`, where the starter's agent server listens.



### Install dependenciesCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm install

The `postinstall` script also installs the agent's own dependencies in `agent/`.

### Start the development serverCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

This starts the Next.js app on `http://localhost:3000` and the agent server on `http://localhost:8000`.

### Verify the integrationCopy Anchor Link

Open `http://localhost:3000` and ask:

Copy Text
    
    
    Tell me in one sentence what this app can do.

If the chat streams a Claude response, CopilotKit is connected to your Claude Agent SDK TypeScript agent.

### Troubleshooting

  * If the runtime cannot reach the agent, check that the agent server is running on `http://localhost:8000` or set `AGENT_URL` in the frontend.
  * If Claude returns an authentication error, make sure `ANTHROPIC_API_KEY` is available to the agent server process.
  * If a custom tool call stalls, add the backend tool bridge shown below instead of leaving `tools: []`.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/claude-sdk-typescript/inspector).

## Backend tools and stateCopy Anchor Link

The minimal server above is enough for text chat. To support backend tools, shared state snapshots, and richer demos, expose your tool schemas through the Claude SDK MCP bridge and emit AG-UI state events:

### Install the Claude Agent SDK packagesCopy Anchor Link

Copy Text
    
    
    npm install @ag-ui/core @ag-ui/encoder @ag-ui/claude-agent-sdk @anthropic-ai/claude-agent-sdk@^0.2.58 @anthropic-ai/sdk zod

### Bridge Claude Agent SDK to AG-UICopy Anchor Link

Use `ClaudeAgentAdapter` from `@ag-ui/claude-agent-sdk`. The adapter receives the AG-UI run input, emits AG-UI events back to CopilotKit, and can expose backend tools through an in-process Claude SDK MCP server.

claude-agent-sdk-adapter.ts

Copy Text
    
    
    function createClaudeAgentAdapter({
      toolSchemas,
      emit,
      getState,
      setState,
      executeTool,
      model,
      systemPrompt,
    }: {
      toolSchemas: Anthropic.Tool[];
      emit: Emit;
      getState: () => Record<string, unknown>;
      setState: (state: Record<string, unknown>) => void;
      executeTool: ExecuteTool;
      model: string;
      systemPrompt: string;
    }) {
      const backendToolServer = buildBackendToolServer({
        toolSchemas,
        emit,
        getState,
        setState,
        executeTool,
      });
    
      return new ClaudeAgentAdapter({
        agentId: "claude-sdk-typescript",
        model: normalizeClaudeAgentSdkModel(model),
        systemPrompt,
        tools: [],
        mcpServers: backendToolServer.mcpServers,
        allowedTools: backendToolServer.allowedTools,
        permissionMode: "dontAsk",
        maxTurns: 10,
      });
    }

claude-agent-sdk-adapter.ts

Copy Text
    
    
    export async function runWithClaudeAgentSdk({
      input,
      emit,
      runId,
      threadId,
      systemPrompt,
      toolSchemas,
      initialState,
      model,
      executeTool,
      forwardedHeaders,
    }: {
      input: RunAgentInput;
      emit: Emit;
      runId: string;
      threadId: string;
      systemPrompt: string;
      toolSchemas: Anthropic.Tool[];
      initialState: Record<string, unknown>;
      model: string;
      executeTool: ExecuteTool;
      forwardedHeaders?: Record<string, string>;
    }): Promise<void> {
      let state = { ...initialState };
      const pendingStateSnapshots: Record<string, unknown>[] = [];
      const adapter = createClaudeAgentAdapter({
        toolSchemas,
        emit,
        getState: () => state,
        setState: (nextState) => {
          state = nextState;
          pendingStateSnapshots.push(state);
        },
        executeTool,
        systemPrompt,
        model,
      });
    
      if (forwardedHeaders && Object.keys(forwardedHeaders).length > 0) {
        adapter.headers = forwardedHeaders;
      }
    
      const runInput: RunAgentInput = {
        ...input,
        runId,
        threadId,
        state: input.state ?? initialState,
      };
    
      await new Promise<void>((resolve) => {
        adapter.run(runInput).subscribe({
          next: (event) => {
            if (event.type === EventType.TOOL_CALL_RESULT) {
              const snapshot = pendingStateSnapshots.shift();
              if (snapshot) {
                emit({ type: EventType.STATE_SNAPSHOT, snapshot });
              }
            }
            emit(event);
          },
          error: (error) => {
            const message =
              error instanceof Error ? error.stack || error.message : String(error);
            emit({ type: EventType.RUN_ERROR, runId, threadId, message });
            resolve();
          },
          complete: () => resolve(),
        });
      });
    }

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/claude-sdk-typescript/build-with-agents)
