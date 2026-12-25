---
url: https://docs.copilotkit.ai/intelligence/managed-intelligence-platform/
title: Cloud-hosted Intelligence
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:57.395803+00:00
---

# Cloud-hosted Intelligence

> Source: https://docs.copilotkit.ai/intelligence/managed-intelligence-platform/

Hosting

# Cloud-hosted Intelligence

Sign in, create a project, and connect your runtime with a project API key.

Copy MarkdownOpen

## OverviewCopy Anchor Link

Cloud-hosted Intelligence runs the platform for you, with a project and an API key and no cluster to operate. Your app still uses the CopilotKit SDK.

![The cloud-hosted Intelligence ready page.](https://docs.copilotkit.ai/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fcloud-hosted-ready.3srkksxc9599z.png&w=3840&q=75)

The cloud-hosted service stores the project's threads, events, and API keys. You create the project once, connect your app with the CLI, and everything else is in the web app.

The web app is for the people who build and operate the app. The people who chat with your agent do not sign in there. Your app still identifies those people and passes that identity through the runtime.

Compare this deployment with self-hosted on the [architecture page](https://docs.copilotkit.ai/intelligence/intelligence-platform).

## Get startedCopy Anchor Link

Start at [intelligence.copilotkit.ai](https://intelligence.copilotkit.ai) or in the CopilotKit CLI.

### Sign inCopy Anchor Link

Select **Start cloud-hosted setup** and sign in. If this is a new account, accept the CopilotKit Self-Service Agreement.

[Start cloud-hosted setupSign in, create an organization, then return to the CLI or the web app and select a project.Start cloud-hosted setup](https://intelligence.copilotkit.ai/?utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_intelligence_managed_platform_intro&utm_frontend=react)

A new organization chooses the Developer plan or a paid plan. Developer is the no-cost plan. Read [Plans](https://docs.copilotkit.ai/intelligence/plans) when you want to change that choice.

### Create or select an organizationCopy Anchor Link

Select an organization in the browser, or create one.

### Return to the tool that sent youCopy Anchor Link

After the organization step, the browser returns to the CLI or the web app that opened it. If the CLI opened the browser, return to the terminal and let the command continue.

### Select or create a projectCopy Anchor Link

A project holds one app or one environment. Create a separate project for production, staging, demos, and experiments. Their API keys and threads stay separate.

Sign in and select the project in the [quickstart](https://docs.copilotkit.ai/intelligence/quickstart#select-an-intelligence-project). That page writes `CPK_INTELLIGENCE_API_KEY` to `.env`.

Two other commands fit a different starting point:

  * `npx copilotkit@latest create` creates a new app and writes the same key.
  * `npx copilotkit@latest skills onboard` adds CopilotKit to an existing app.



The [CopilotKit CLI](https://docs.copilotkit.ai/cli) uses the same sign-in. The first `login` opens a browser sign-in page and stores a local session. Later commands reuse that session. `project select` creates the project API key and writes it to `.env`.

![The cloud-hosted project list.](https://docs.copilotkit.ai/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fcloud-hosted-projects.2qo8b31vh7pnp.png&w=3840&q=75)

Choose a project to open its **Overview**. The project navigation groups its pages into two areas:

  * **Overview** , **Product Analytics** , and **Automatic Learning** show project activity and analysis. On the Developer plan, features that are a limited trial are marked **TRIAL**. Automatic Learning is not offered on current CopilotKit Intelligence plans, cloud-hosted or self-hosted.
  * **Project resources** contains [Threads](https://docs.copilotkit.ai/AG-UI-Streams), [Channels](https://docs.copilotkit.ai/intelligence/channels), [User Memories](https://docs.copilotkit.ai/intelligence/memories), and API Keys.



Each page is scoped to the selected project. Its project API key connects your runtime to that same project.

Inside a project, open **Threads** to find the conversations saved for that project.

![A cloud-hosted project and its threads.](https://docs.copilotkit.ai/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fcloud-hosted-thread-list.39qyihpvktpca.png&w=3840&q=75)

Open one thread to read its event timeline.

![A cloud-hosted thread with its event timeline.](https://docs.copilotkit.ai/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fcloud-hosted-thread-detail.0umehyeqfv6bb.png&w=3840&q=75)

The thread page shows the agent, the app user, the status, the last update time, and the event timeline. Open an event when you need the raw payload. **Rename** , **Archive** , and **Delete** match the thread API in your app: archive hides the thread from the active list and keeps the history, delete removes it. Read [AG-UI Streams](https://docs.copilotkit.ai/AG-UI-Streams) for how a thread works in your app.

## Create an API keyCopy Anchor Link

A project API key connects your runtime to this project. The [quickstart](https://docs.copilotkit.ai/intelligence/quickstart#select-an-intelligence-project) writes it to `.env` as `CPK_INTELLIGENCE_API_KEY`. `init` or its `create` alias writes the same key when it creates an app.

Cloud-hosted setup does not issue `COPILOTKIT_LICENSE_TOKEN`. A license key is only for a self-hosted deployment. It does not replace the project API key.

Keep `CPK_INTELLIGENCE_API_KEY` on the server.

![The cloud-hosted API keys page.](https://docs.copilotkit.ai/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fcloud-hosted-api-keys.44-ydyyqf7m9k.png&w=3840&q=75)

The CLI writes the full key into `.env`. A later run of `project select` creates another key for the same project. Deleting a key stops every app that still uses it.

Connect the key in the [quickstart](https://docs.copilotkit.ai/intelligence/quickstart).

## NextCopy Anchor Link

  * [Plans](https://docs.copilotkit.ai/intelligence/plans) shows limits and how to change the plan.
  * [Self-host Intelligence](https://docs.copilotkit.ai/intelligence/self-hosting) when the platform must run in your cluster.



How is this guide?

GoodBad

[Previous PageChannels](https://docs.copilotkit.ai/intelligence/channels)[Next PageSelf-hosted](https://docs.copilotkit.ai/intelligence/self-hosting)
