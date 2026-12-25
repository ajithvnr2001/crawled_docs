---
url: https://docs.copilotkit.ai/intelligence/overview/
title: CopilotKit Intelligence
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:57.228564+00:00
---

# CopilotKit Intelligence

> Source: https://docs.copilotkit.ai/intelligence/overview/

# CopilotKit Intelligence

CopilotKit Intelligence adds AG-UI Streams, User Memories, Channels, and Product Analytics to the CopilotKit app you already run.

[Quickstart](https://docs.copilotkit.ai/intelligence/quickstart)

## What is CopilotKit Intelligence?Copy Anchor Link

You want AG-UI Streams, User Memory, Channels, and Product Analytics without running the services and storage behind them yourself. CopilotKit Intelligence adds that layer to the CopilotKit app you already have. Your frontend, your agent, and your model stay where they are.

Keep your existing thread system. You do not need to replace your thread storage when you connect Intelligence. [Bring your own thread system](https://docs.copilotkit.ai/intelligence/bring-your-own-thread-system) explains how Intelligence records its own copy while your framework keeps managing the original conversation and agent state.

Connect an existing app in the [quickstart](https://docs.copilotkit.ai/intelligence/quickstart), with setup tabs for TypeScript, Python, Go, Ruby, and C#/.NET. TypeScript also works without Intelligence; the other runtime implementations require it.

## What Intelligence gives youCopy Anchor Link

Each capability is a page of its own, and every one works with the agent and frontend you already run. Open the one you want to add first.

### [AG-UI StreamsComplement your existing threads with generative UI, multimodal inputs and file uploads, plus reconnection and catch-up across tabs and devices.](https://docs.copilotkit.ai/AG-UI-Streams)### [User MemoriesKeep facts about a person after the conversation ends.](https://docs.copilotkit.ai/intelligence/memories)### [Automatic LearningNot offered on current plans. Skills you already published keep reaching your agent.](https://docs.copilotkit.ai/learning)### [TrajectoriesCapture browser activity and connect it to agent conversations.](https://docs.copilotkit.ai/intelligence/trajectories)### [Product AnalyticsSee what people do with your agent.](https://docs.copilotkit.ai/intelligence/analytics)### [ChannelsRun the same agent in Slack or Microsoft Teams.](https://docs.copilotkit.ai/intelligence/channels)### [InspectorWatch threads and tool calls from your app on localhost.](https://docs.copilotkit.ai/inspector)

Managed Slack and Teams Channels can [post JSX snapshots as images](https://docs.copilotkit.ai/slack/posting-jsx-as-images) or combine them with native actions using [Render and Carousel](https://docs.copilotkit.ai/slack/render-and-carousel).

[Server-side runs](https://docs.copilotkit.ai/intelligence/server-side-runs) run an agent in a thread from your server, with no browser attached: a scheduled run, a hand-off between agents, or a resume once a person answers.

[Skill delivery](https://docs.copilotkit.ai/intelligence/learned-skills) combines published Skills from several Learning containers in one agent, with one request for each refresh.

Trajectories record browser activity alongside agent conversations. The [Trajectories quickstart](https://docs.copilotkit.ai/intelligence/trajectories-quickstart) connects your app to a local Intelligence project and saves your first Trajectory. These guides are in early access.

## Already have agent conversations?Copy Anchor Link

Connect your existing app to Intelligence and add AG-UI streams around your current agent. If you need earlier history, import it once:

  * [Import LangGraph threads](https://docs.copilotkit.ai/langgraph-python/threads-import) from LangGraph Server / LangSmith deployments or Python FastAPI apps with durable persistence.
  * [Import Google ADK sessions](https://docs.copilotkit.ai/google-adk/threads-import) from supported ADK database session stores or Vertex/Agent Engine session history.
  * Import AWS Strands conversations for [Python](https://docs.copilotkit.ai/strands/threads-import) or [TypeScript](https://docs.copilotkit.ai/strands-typescript/threads-import) from local session files or S3, plus native AgentCore Memory sessions for Python.
  * [Import Mastra conversations](https://docs.copilotkit.ai/mastra/threads-import) from a local LibSQL database or a Mastra server.



Import copies history. It does not set up ongoing database replication. New runs through CopilotKit save to Intelligence. If your agent stays connected to its framework storage, those runs also save there. Keep that framework storage connected.

## Choose where Intelligence runsCopy Anchor Link

Cloud-hosted and self-hosted use the same app APIs, so you can start on one and move later.

### [Cloud-hostedCopilotKit runs Intelligence for you. Create a project, get a key, and manage your plan in the web app.](https://docs.copilotkit.ai/intelligence/managed-intelligence-platform)### [Self-hostedRun Intelligence in your own Kubernetes cluster or AWS account with the Helm chart or the ECS bundle.](https://docs.copilotkit.ai/intelligence/self-hosting)

Want to try Intelligence before you choose? [Evaluate Intelligence locally](https://docs.copilotkit.ai/intelligence/self-hosting-local) in Docker on your Mac with the CLI (preview).

How is this guide?

GoodBad

[Previous PageBuild with agents](https://docs.copilotkit.ai/build-with-agents)[Next PageCopilotChat](https://docs.copilotkit.ai/prebuilt-components/chat)
