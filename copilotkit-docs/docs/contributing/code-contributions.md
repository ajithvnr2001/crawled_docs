---
url: https://docs.copilotkit.ai/contributing/code-contributions/
title: Code Contributions
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:10:03.985062+00:00
---

# Code Contributions

> Source: https://docs.copilotkit.ai/contributing/code-contributions/

Contributing

# Code Contributions

Copy MarkdownOpen

Set up the CopilotKit monorepo, test a change, and open a pull request.

## Step 1: Install PrerequisitesCopy Anchor Link

  * [Node.js](https://nodejs.org/en/) 20.x or later
  * [pnpm](https://pnpm.io/) v10.x installed globally (`npm i -g pnpm@^10`)



## Step 2: Repository SetupCopy Anchor Link

### Fork The RepositoryCopy Anchor Link

First, head over to the [CopilotKit repository](https://github.com/CopilotKit/CopilotKit) and create a fork.

Then, clone your fork to your local machine:

Copy Text
    
    
    git clone https://github.com/<your-username>/CopilotKit
    cd CopilotKit

### Install DependenciesCopy Anchor Link

The CopilotKit repository is a monorepo using a [pnpm](https://pnpm.io/) workspace. Tasks across packages are orchestrated with [Nx](https://nx.dev/).

Install the dependencies using pnpm:

Copy Text
    
    
    pnpm install

### Build PackagesCopy Anchor Link

To make sure that everything works, build all packages once:

Copy Text
    
    
    pnpm run build

## Step 3: Development ModeCopy Anchor Link

Now that everything is set up and works as expected, you can get started developing:

Copy Text
    
    
    # Start all packages in development mode
    pnpm run dev
    
    # Start a specific package in development mode
    pnpm exec nx watch --projects=packages/package-name -- pnpm run build

Now you can start making changes to the code.

You can find all `@copilotkit/*` packages under the `packages` folder of the monorepo.

## Step 4: Test Changes in Real-TimeCopy Anchor Link

Run an example from the `examples` folder. The examples use the monorepo packages, so they show your changes.

For this tutorial, we'll use the `next-openai` example, specifically the Presentation Demo (`/presentation`).

In a separate terminal, run the following command to start the example:

Copy Text
    
    
    cd examples/v1/next-openai
    export OPENAI_API_KEY=<your-openai-api-key>
    pnpm run example-dev

We use the `pnpm run example-dev` command to run examples, which is different from the `pnpm run dev` command we use to work on the individual packages.

Now navigate to <http://localhost:3000/presentation> and you should see the example running. Any changes you make to the CopilotKit packages will immediately be reflected here.

## Step 5: Formatting and LintingCopy Anchor Link

Before committing your changes, make sure your files are formatted properly by running the following at the root of the monorepo:

Copy Text
    
    
    pnpm run format

Also, make sure that you have no linting errors:

Copy Text
    
    
    pnpm run lint

## Step 6: Submit a Pull RequestCopy Anchor Link

Now that you've made your changes, commit and push them. Then, go to the [Pull Requests page](https://github.com/CopilotKit/CopilotKit/pulls) and create a pull request.

## DebuggingCopy Anchor Link

When you run CopilotKit on localhost, the CopilotKit Inspector is on by default. Use it to see agent state, context, and the tools the agent can call. See [Inspector and dev console](https://docs.copilotkit.ai/troubleshooting/inspector-dev-console).

To hide the Inspector locally, set `enableInspector={false}` on your `<CopilotKit />` provider.

## (Advanced) Package LinkingCopy Anchor Link

In some cases, you want to test your CopilotKit changes in your own project. For example, you tried to integrate CopilotKit into your own codebase and encountered a bug you want to fix.

Conveniently, you can link your local CopilotKit packages to your own project to test your changes.

Check out the [Advanced: Package Linking](https://docs.copilotkit.ai/contributing/code-contributions/package-linking) guide to learn how to do that.

## Need help?Copy Anchor Link

If you need help with anything, please don't hesitate to reach out to us on [Discord](https://discord.gg/6dffbvGU3D). We have a dedicated [#contributing](https://discord.com/channels/1122926057641742418/1183863183149117561) channel.

How is this guide?

GoodBad

[Previous PageReference](https://docs.copilotkit.ai/reference/v2)[Next PageDocumentation Contributions](https://docs.copilotkit.ai/contributing/docs-contributions)
