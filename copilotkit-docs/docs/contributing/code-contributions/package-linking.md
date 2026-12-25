---
url: https://docs.copilotkit.ai/contributing/code-contributions/package-linking/
title: Advanced: Package Linking
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:10:04.037716+00:00
---

# Advanced: Package Linking

> Source: https://docs.copilotkit.ai/contributing/code-contributions/package-linking/

# Advanced: Package Linking

Copy MarkdownOpen

Link your local CopilotKit packages into your own project. Then `pnpm run dev` in the monorepo updates your project as you edit.

## Global Package Linking With `pnpm`Copy Anchor Link

We will use pnpm's [global linking feature](https://pnpm.io/cli/link#pnpm-link---global) to link the CopilotKit packages to your own project.

### In The CopilotKit MonorepoCopy Anchor Link

First, set up the monorepo with the [code contribution guide](https://docs.copilotkit.ai/contributing/code-contributions).

Navigate to the CopilotKit monorepo and run the following command to link the packages globally:

Copy Text
    
    
    pnpm exec nx run-many -t link:global

### In Your ProjectCopy Anchor Link

In your project, make sure that you have pnpm configured. This will not prevent you from using npm or yarn as well. But for the purpose of global linking, you must use pnpm.

Copy Text
    
    
    cd your-project
    pnpm i

Next, link the desired package in your project:

Copy Text
    
    
    # For example, to link the @copilotkit/react-core package:
    pnpm link --global @copilotkit/react-core

You can run this for all packages, or just the ones you need. Your changes will now be synced.

### UnlinkingCopy Anchor Link

Once you are done, you can undo the global linking by running the following command in the CopilotKit monorepo:

Copy Text
    
    
    pnpm exec nx run-many -t unlink:global

And then in your project:

Copy Text
    
    
    pnpm install

That's it, everything is now back to normal.

## Need help?Copy Anchor Link

If you need help with anything, please don't hesitate to reach out to us on [Discord](https://discord.gg/6dffbvGU3D). We have a dedicated [#contributing](https://discord.com/channels/1122926057641742418/1183863183149117561) channel.

How is this guide?

GoodBad
