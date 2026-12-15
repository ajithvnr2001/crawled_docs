---
url: https://developers.cloudflare.com/browser-run/features/lab/
title: Lab sessions \u00b7 Cloudflare Browser Run docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:43.977499+00:00
---

# Lab sessions · Cloudflare Browser Run docs

> Source: https://developers.cloudflare.com/browser-run/features/lab/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Browser Run](https://developers.cloudflare.com/browser-run/)
  3. /Additional features
  4. /Lab sessions



# Lab sessions

Last updated Dec 14, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWhat lab sessions add Experimental Chrome features WebGL and WebGL2Start a lab session Use the CLI Use the CDP endpoint Use a Workers bindingMake sure that WebGL worksLimitations

Lab sessions run on Browser Run's experimental pool. The browsers in this pool turn on experimental Chrome features, so you can test new browser features before they reach stable Chrome. Lab browsers also render WebGL and WebGL2.

Lab sessions are experimental. Do not use them for production workloads. Your sessions on the standard pool and your [Quick Actions](https://developers.cloudflare.com/browser-run/quick-actions/) stay on the stable configuration.

## What lab sessions add

### Experimental Chrome features

Lab browsers turn on Chrome features that are still in testing. For example, [WebMCP](https://developers.cloudflare.com/browser-run/features/webmcp/) needs a lab session.

### WebGL and WebGL2

Browser Run does not use a hardware GPU. WebGL needs Chrome's software renderer, SwiftShader. From Chrome 159, Chrome allows SwiftShader only for trusted content, because Chrome then runs its GPU process without its own sandbox. For this reason:

  * **Standard sessions and Quick Actions do not support WebGL.** `canvas.getContext("webgl")` and `canvas.getContext("webgl2")` return `null`. Pages that need WebGL, such as 3D viewers, maps, or `three.js` scenes, do not render their WebGL content.
  * **Lab sessions support WebGL and WebGL2.** Browser Run runs the GPU process of lab browsers in an additional sandbox of its own. The GPU process cannot reach the network, other processes, or the files of the browser host.



WebGL in lab sessions uses software rendering. Complex 3D scenes render more slowly than on a computer with a GPU.

## Start a lab session

### Use the CLI

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To start a lab session with a 5-minute keep-alive, run the following command. `--keep-alive` is in milliseconds.
    
    
    cf browser-run devtools browser create --lab --keep-alive 300000 --targets

To view the session, open `targets[0].devtoolsFrontendUrl` from the JSON response in your browser.

Wrangler

To start a lab session with a 5-minute keep-alive and open its live view, run:
    
    
    wrangler browser create --lab --keep-alive 300

### Use the CDP endpoint

Add `lab=true` when you acquire a session. For example, connect a Chrome DevTools Protocol (CDP) client to this URL:
    
    
    wss://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/browser-run/devtools/browser?keep_alive=600000&lab=true

Refer to [CDP](https://developers.cloudflare.com/browser-run/cdp/) for the other parameters and headers.

### Use a Workers binding

Pass `lab: true` to `launch()` in [`@cloudflare/puppeteer`](https://developers.cloudflare.com/browser-run/puppeteer/) or [`@cloudflare/playwright`](https://developers.cloudflare.com/browser-run/playwright/):
    
    
    import puppeteer from "@cloudflare/puppeteer";
    
    export default {
    	async fetch(request, env) {
    		const browser = await puppeteer.launch(env.MYBROWSER, { lab: true });
    		const page = await browser.newPage();
    		await page.goto("https://example.com");
    		const screenshot = await page.screenshot();
    		await browser.close();
    		return new Response(screenshot, {
    			headers: { "content-type": "image/png" },
    		});
    	},
    };

You can also pass `lab: true` to `acquire()` and `launch()` in the [Browser binding API](https://developers.cloudflare.com/browser-run/reference/browser-binding-api/#session-options), and to [`/script`](https://developers.cloudflare.com/browser-run/script/).

## Make sure that WebGL works

To find out if a page can use WebGL, run this code in the page. In a lab session, it returns `true` for both context types.
    
    
    ["webgl", "webgl2"].map(
    	(type) => document.createElement("canvas").getContext(type) !== null,
    );

## Limitations

  * Lab sessions are experimental. Browser Run can change the Chrome features and configuration of lab browsers at any time.
  * Quick Actions do not run in lab sessions. To render WebGL content, use a lab session through the CLI, CDP, or a Workers binding.
  * [Kitesurf](https://developers.cloudflare.com/browser-run/kitesurf/) does not render WebGL.
  * [Session recordings](https://developers.cloudflare.com/browser-run/features/session-recording/#rrweb-limitations) do not capture WebGL rendering.



[PreviousOutbound Workers](https://developers.cloudflare.com/browser-run/features/outbound-workers/)[NextExamples](https://developers.cloudflare.com/browser-run/examples/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/browser-run/features/lab.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
