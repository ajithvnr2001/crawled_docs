---
url: https://docs.copilotkit.ai/angular/inspector/
title: Inspector
method: scrapling+scrapegraph
fetched_at: 2026-12-23T09:47:30.660935+00:00
---

# Inspector

> Source: https://docs.copilotkit.ai/angular/inspector/

Debugging

# Inspector

The Inspector mounts itself in Angular development builds. Hide it, move its launcher, or remove a hand-written mount.

Copy MarkdownOpen

`@copilotkit/angular` mounts the Inspector for you. It depends on `@copilotkit/web-inspector` directly, so there is nothing to install and no version to pin. The `CopilotKit` service creates `cpk-web-inspector`, supplies your application's core, and appends it to `document.body` after the first browser render.

**[Inspector](https://docs.copilotkit.ai/built-in-agent/inspector)** is the page to read for what the panes show and how `enableInspector` controls visibility. Angular sets it through `provideCopilotKit`:

src/app/app.config.ts

Copy Text
    
    
    provideCopilotKit({
      runtimeUrl: "http://localhost:8200/api/copilotkit",
      enableInspector: false, // hide it during development
    });

Remove a hand-written mount before upgrading

`@copilotkit/angular` did not mount the Inspector before **0.4.0**. If your application has a hand-written component that creates `cpk-web-inspector`, such as a `WebInspector` component, delete it. Also delete its `<app-web-inspector />` usage and any direct `@copilotkit/web-inspector` dependency in `package.json`.

Leaving it in place is worse than redundant. The framework reuses an existing `cpk-web-inspector`. The hand-written component removes that element in `DestroyRef.onDestroy`. A route change then removes the Inspector, and it comes back only after a full reload.

## Production and server renderingCopy Anchor Link

Nothing to do for either.

The `@copilotkit/web-inspector` import is a dynamic `import()` inside the service, so the bundler splits it into its own chunk and a production build never requests it. Mounting runs in `afterNextRender` behind an `isPlatformBrowser` check, so the element is never created during a server render. Both matter, because the web component registers itself against `customElements`, which does not exist on the server.

## Position the launcherCopy Anchor Link

The launcher defaults to the top-right corner, and the element positions itself with an inline transform. Override both from your global stylesheet. A bottom-left corner keeps the launcher clear of the close button on a chat panel or sidebar:

src/styles.css

Copy Text
    
    
    cpk-web-inspector {
      /* The panel is draggable and sets an inline transform. Neutralize it before
         choosing a corner. */
      transform: none !important;
      top: auto !important;
      bottom: 1rem !important;
      left: 1rem !important;
      right: auto !important;
    }

Reload the app in development. The Inspector launcher shows in the bottom-left corner.

## Next stepsCopy Anchor Link

  * [Inspector](https://docs.copilotkit.ai/built-in-agent/inspector)
  * [Troubleshooting Angular apps](https://docs.copilotkit.ai/angular/troubleshooting)
  * [AG-UI Event Inspector](https://docs.copilotkit.ai/angular/troubleshooting/event-inspector)
  * [Angular API: CopilotKit](https://docs.copilotkit.ai/reference/angular/services/CopilotKit)



How is this guide?

GoodBad

[Previous PageLangSmith Deployment](https://docs.copilotkit.ai/angular/deploy/langsmith)[Next PageVS Code Extension](https://docs.copilotkit.ai/angular/vs-code-extension)
