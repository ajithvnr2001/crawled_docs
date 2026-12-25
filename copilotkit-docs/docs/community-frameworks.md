---
url: https://docs.copilotkit.ai/community-frameworks/
title: Community frameworks
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:58.680704+00:00
---

# Community frameworks

> Source: https://docs.copilotkit.ai/community-frameworks/

# Community frameworks

Frontend packages for CopilotKit that the community builds and maintains.

CopilotKit maintains official packages for React, React Native, Vue and Angular. Community frameworks add other frontends. People outside the core team build and maintain them.

## What community meansCopy Anchor Link

  * **Tested with one version.** Each package lists the `@copilotkit/core` version it is tested with. Use that version.
  * **Updates are best effort.** A community package can fall behind CopilotKit releases. Report problems on GitHub. We read every report, but we do not promise a response time.
  * **Separate releases.** A community package releases on its own schedule. It does not block CopilotKit releases.
  * **Each package's README is its setup guide.** The CopilotKit documentation does not cover community packages.



## FrameworksCopy Anchor Link

Framework| Package| Tested with `@copilotkit/core`| Maintainer  
---|---|---|---  
Svelte 5| [@copilotkit/svelte](https://www.npmjs.com/package/@copilotkit/svelte)| 1.87.1| [@agrittiwari](https://github.com/agrittiwari)  
  
To ask for another package or build one, see Request or contribute a framework.

## Request or contribute a frameworkCopy Anchor Link

To ask for a framework, [open an issue](https://github.com/CopilotKit/CopilotKit/issues/new/choose). Each request tells us which frontends people need.

To build one, start from `@copilotkit/core`. It is the framework-neutral layer that the official packages use for agents, tools, context and threads. A community package adds the bindings and the chat UI for its framework.

How is this guide?

GoodBad

[Previous PageOpen-source telemetry](https://docs.copilotkit.ai/telemetry)
