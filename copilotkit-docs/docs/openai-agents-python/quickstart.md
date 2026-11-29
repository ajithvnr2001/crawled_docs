---
url: https://docs.copilotkit.ai/openai-agents-python/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-11-29T11:45:56.566806+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/openai-agents-python/quickstart/

# Quickstart

Run an OpenAI Agents SDK agent behind CopilotKit.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your OpenAI Agents SDK agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

This quickstart gives you two working paths:

  * **Start from scratch** to scaffold the OpenAI Agents SDK starter.
  * **Use an existing agent** to expose your own OpenAI Agents SDK agent over AG-UI and connect it to a React app.



## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * Node.js 20+
  * Python 3.10+ (the starter needs 3.12+)
  * `uv` for Python dependency management
  * An OpenAI API key, as `OPENAI_API_KEY`



## Getting startedCopy Anchor Link

### Choose your starting pointCopy Anchor Link

Start from scratch

Scaffold the OpenAI Agents SDK starter.

Use an existing agent

I already have an OpenAI Agents SDK agent and want to add CopilotKit.

### Run the CLICopy Anchor Link

Copy Text
    
    
    npx copilotkit@latest init --framework openai-agents-python

The starter contains four pieces:

  * `agent/src/agent.py` \- the OpenAI Agents SDK agent and its tools
  * `agent/src/main.py` \- the FastAPI server that mounts the agent with the adapter's `add_openai_agents_fastapi_endpoint` and serves it over AG-UI on port 8000
  * `src/app/api/copilotkit/[[...slug]]/route.ts` \- the CopilotKit runtime route that connects the page to the agent server
  * `src/app/page.tsx` \- a page with shared state, a rendered backend tool, a frontend tool and a human-in-the-loop approval



### Configure your environmentCopy Anchor Link

The CLI copies the starter's `.env.example` to `.env` in the generated project root. Set your key there:

.env

Copy Text
    
    
    OPENAI_API_KEY=your_openai_api_key

The same file sets `AGENT_URL=http://localhost:8000`, which is where the starter's agent server listens, and `COPILOTKIT_AGENT_MODEL`, which picks the OpenAI model. To send the model calls to another OpenAI-compatible server, such as a gateway, also set `OPENAI_BASE_URL`.

### Install dependenciesCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm install

`npm install` also runs the agent's `uv sync` (postinstall), so the Python side is installed too. Make sure `uv` is on your `PATH` before running it.

### Start the development serverCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

This starts both the Next.js app and the Python agent server.

### Verify the integrationCopy Anchor Link

Open `http://localhost:3000` and ask:

Copy Text
    
    
    Tell me in one sentence what this app can do.

If the chat streams a response, CopilotKit is connected to your OpenAI Agents SDK agent.

### Troubleshooting

  * If the runtime cannot reach the agent, check that the FastAPI server is running and that `AGENT_URL` points at the AG-UI endpoint: `http://localhost:8000` in the starter, `http://localhost:8000/agent` in the existing-agent example.
  * If every chat turn fails with an authentication error, set `OPENAI_API_KEY` in the environment of the agent process, not only in the frontend.
  * If a run stops right after a tool call, check whether the tool is a frontend tool. Those end the run until the browser answers, and the next request carries the result back to the model.
  * If a run keeps ending with the same interrupt, an approval for a `needs_approval=True` tool is still open. A new message does not decide it; resume the interrupt with `{"approved": true}` or `{"approved": false}`.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/openai-agents-python/inspector).

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/openai-agents-python/build-with-agents)
