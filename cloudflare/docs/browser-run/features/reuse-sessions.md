---
url: https://developers.cloudflare.com/browser-run/features/reuse-sessions/
title: Reuse sessions \u00b7 Cloudflare Browser Run docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:15.385761+00:00
---

# Reuse sessions · Cloudflare Browser Run docs

> Source: https://developers.cloudflare.com/browser-run/features/reuse-sessions/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Browser Run](https://developers.cloudflare.com/browser-run/)
  3. /Additional features
  4. /Reuse sessions



# Reuse sessions

Last updated Dec 10, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Create a Worker project2\. Install Puppeteer3\. Configure your Worker4\. Code5\. Test6\. DeployDisconnect or close a sessionTroubleshooting connect() failures Puppeteer and Playwright bindings Direct CDP WebSocket connections

By default, each Browser Sessions request launches a new browser instance. Reusing sessions eliminates cold-start time and improves performance by reconnecting to an existing browser instead of launching a new one.

This feature applies to Browser Sessions ([Puppeteer](https://developers.cloudflare.com/browser-run/puppeteer/), [Playwright](https://developers.cloudflare.com/browser-run/playwright/), and [CDP](https://developers.cloudflare.com/browser-run/cdp/)). [Quick Actions](https://developers.cloudflare.com/browser-run/quick-actions/) handle session lifecycle automatically.

There are two approaches to reusing sessions:

  * **Shared browser session** (covered in this page): Connect multiple clients to a running browser. Create a separate browser context for each request to isolate cookies and storage.
  * **[Durable Objects](https://developers.cloudflare.com/browser-run/how-to/browser-run-with-do/)** : Persist a browser for stateful session management. Use this approach to route users to specific sessions or coordinate conflicting operations.



## 1\. Create a Worker project

[Cloudflare Workers](https://developers.cloudflare.com/workers/) provides a serverless execution environment that allows you to create new applications or augment existing ones without configuring or maintaining infrastructure. Your Worker application is a container to interact with a headless browser to do actions, such as taking screenshots.

Create a new Worker project named `browser-worker`:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf init browser-worker

Change into the project directory:
    
    
    cd browser-worker

Wrangler

npmyarnpnpm
    
    
    npm create cloudflare@latest -- browser-worker
    
    
    yarn create cloudflare browser-worker
    
    
    pnpm create cloudflare@latest browser-worker

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



## 2\. Install Puppeteer

In your `browser-worker` directory, install Cloudflare's [fork of Puppeteer](https://developers.cloudflare.com/browser-run/puppeteer/):

npmyarnpnpmbun
    
    
    npm i -D @cloudflare/puppeteer
    
    
    yarn add -D @cloudflare/puppeteer
    
    
    pnpm add -D @cloudflare/puppeteer
    
    
    bun add -d @cloudflare/puppeteer

Note

Concurrent connections require `@cloudflare/puppeteer` version 1.1.0 or later. For Playwright, they require `@cloudflare/playwright` version 1.3.0 or later. Older versions use the legacy single-connection workflow.

## 3\. Configure your Worker

Note

Your Worker configuration must include the `nodejs_compat` compatibility flag and a compatibility date of `2025-09-15` or later.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "browser-worker",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-11",
      	compatibilityFlags: ["nodejs_compat"],
      	env: {
      		MYBROWSER: bindings.browser(),
      	},
      },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "browser-worker",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-11",
    	"compatibility_flags": ["nodejs_compat"],
    	"browser": {
    		"binding": "MYBROWSER",
    	},
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "browser-worker"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-11"
    compatibility_flags = [ "nodejs_compat" ]
    
    [browser]
    binding = "MYBROWSER"

## 4\. Code

The script lists active browser sessions and starts with one selected at random. Multiple clients can connect to the same session concurrently. Each `puppeteer.connect()` call creates an independent Chrome DevTools Protocol (CDP) connection.

Each request creates a browser context to isolate its pages, cookies, and storage. When the request finishes, the script closes the context. It then calls `browser.disconnect()` to close its CDP connection without terminating the shared browser.

A listed session might expire before the connection completes or have no remaining capacity. The script tries the other sessions before launching a new one.

If the browser receives no commands for longer than the idle [limit](https://developers.cloudflare.com/browser-run/limits/), it closes automatically. Send enough requests to keep it alive.
    
    
    import puppeteer from "@cloudflare/puppeteer";
    
    const MAX_CONCURRENT_CONTEXTS = 4; // adjust according to average workload
    
    export default {
    	async fetch(request, env) {
    		const url = new URL(request.url);
    		let reqUrl = url.searchParams.get("url") || "https://example.com";
    		reqUrl = new URL(reqUrl).toString(); // normalize
    
    		// Start with a random active session, then try the remaining sessions
    		const sessionIds = await this.getSessionIds(env.MYBROWSER);
    		let browser;
    		let launched = false;
    		for (const sessionId of sessionIds) {
    			try {
    				const candidate = await puppeteer.connect(env.MYBROWSER, sessionId);
    				try {
    					if (await this.hasCapacity(candidate)) {
    						browser = candidate;
    						break;
    					}
    				} finally {
    					if (candidate !== browser) {
    						await candidate.disconnect();
    					}
    				}
    			} catch (e) {
    				// The session may have closed after it was listed
    				console.log(`Failed to connect to ${sessionId}. Error ${e}`);
    			}
    		}
    		if (!browser) {
    			// No active session was available, so launch a new session
    			browser = await puppeteer.launch(env.MYBROWSER);
    			launched = true;
    		}
    
    		try {
    			const sessionId = browser.sessionId();
    			const context = await browser.createBrowserContext();
    			try {
    				const page = await context.newPage();
    				const response = await page.goto(reqUrl);
    				const html = await response.text();
    
    				return new Response(
    					`${launched ? "Launched" : "Connected to"} ${sessionId} \n-----\n` +
    						html,
    					{
    						headers: {
    							"content-type": "text/plain",
    						},
    					},
    				);
    			} finally {
    				await context.close();
    			}
    		} finally {
    			await browser.disconnect();
    		}
    	},
    
    	async hasCapacity(browser) {
    		const client = await browser.target().createCDPSession();
    		try {
    			const { browserContextIds } = await client.send(
    				"Target.getBrowserContexts",
    			);
    			return browserContextIds.length < MAX_CONCURRENT_CONTEXTS;
    		} finally {
    			await client.detach();
    		}
    	},
    
    	async getSessionIds(endpoint) {
    		const sessions = await puppeteer.sessions(endpoint);
    		console.log(`Sessions: ${JSON.stringify(sessions)}`);
    		if (sessions.length === 0) {
    			return [];
    		}
    
    		const startIndex = Math.floor(Math.random() * sessions.length);
    		return [
    			...sessions.slice(startIndex),
    			...sessions.slice(0, startIndex),
    		].map((session) => session.sessionId);
    	},
    };
    
    
    import puppeteer, {
    	type ActiveSession,
    	type Browser,
    	type BrowserWorker,
    } from "@cloudflare/puppeteer";
    
    const MAX_CONCURRENT_CONTEXTS = 4; // adjust according to average workload
    
    interface Env {
    	MYBROWSER: Fetcher;
    }
    
    export default {
    	async fetch(request: Request, env: Env): Promise<Response> {
    		const url = new URL(request.url);
    		let reqUrl = url.searchParams.get("url") || "https://example.com";
    		reqUrl = new URL(reqUrl).toString(); // normalize
    
    		// Start with a random active session, then try the remaining sessions
    		const sessionIds = await this.getSessionIds(env.MYBROWSER);
    		let browser;
    		let launched = false;
    		for (const sessionId of sessionIds) {
    			try {
    				const candidate = await puppeteer.connect(env.MYBROWSER, sessionId);
    				try {
    					if (await this.hasCapacity(candidate)) {
    						browser = candidate;
    						break;
    					}
    				} finally {
    					if (candidate !== browser) {
    						await candidate.disconnect();
    					}
    				}
    			} catch (e) {
    				// The session may have closed after it was listed
    				console.log(`Failed to connect to ${sessionId}. Error ${e}`);
    			}
    		}
    		if (!browser) {
    			// No active session was available, so launch a new session
    			browser = await puppeteer.launch(env.MYBROWSER);
    			launched = true;
    		}
    
    		try {
    			const sessionId = browser.sessionId();
    			const context = await browser.createBrowserContext();
    			try {
    				const page = await context.newPage();
    				const response = await page.goto(reqUrl);
    				const html = await response!.text();
    
    				return new Response(
    					`${launched ? "Launched" : "Connected to"} ${sessionId} \n-----\n` +
    						html,
    					{
    						headers: {
    							"content-type": "text/plain",
    						},
    					},
    				);
    			} finally {
    				await context.close();
    			}
    		} finally {
    			await browser.disconnect();
    		}
    	},
    
    	async hasCapacity(browser: Browser): Promise<boolean> {
    		const client = await browser.target().createCDPSession();
    		try {
    			const { browserContextIds } = await client.send(
    				"Target.getBrowserContexts",
    			);
    			return browserContextIds.length < MAX_CONCURRENT_CONTEXTS;
    		} finally {
    			await client.detach();
    		}
    	},
    
    	async getSessionIds(endpoint: BrowserWorker): Promise<string[]> {
    		const sessions: ActiveSession[] = await puppeteer.sessions(endpoint);
    		console.log(`Sessions: ${JSON.stringify(sessions)}`);
    		if (sessions.length === 0) {
    			return [];
    		}
    
    		const startIndex = Math.floor(Math.random() * sessions.length);
    		return [
    			...sessions.slice(startIndex),
    			...sessions.slice(0, startIndex),
    		].map((session) => session.sessionId);
    	},
    };

Do not call `browser.close()` when other clients share the session. This method terminates the browser and disconnects every client. Browser contexts isolate request state, but they do not coordinate browser-wide operations. Refer to Disconnect or close a session for the differences between `disconnect()` and `close()`.

Besides `puppeteer.sessions()`, Puppeteer provides other [session management methods](https://developers.cloudflare.com/browser-run/puppeteer/#session-management).

## 5\. Test

Test your Worker locally:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf dev

To test, open `http://localhost:5173/?url=https://example.com`.

Wrangler
    
    
    npx wrangler dev

To test, open `http://localhost:8787/?url=https://example.com`.

Connect to remote Browser Run during local development

By default, local development runs Puppeteer, Playwright, CDP, and `.quickAction()` against local Chrome. To connect to Cloudflare's managed Browser Run service instead, set `dev: { remote: true }` on `bindings.browser()` in `cloudflare.config.ts` (or `"remote": true` on the browser binding in Wrangler configuration). For more information, refer to [remote bindings](https://developers.cloudflare.com/workers/local-development/#remote-bindings).

## 6\. Deploy

Deploy your Worker to the Cloudflare global network:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

Then open:
    
    
    https://<YOUR_WORKER>.<YOUR_SUBDOMAIN>.workers.dev/?url=https://example.com

## Disconnect or close a session

When reusing sessions in `@cloudflare/puppeteer`, call `await browser.disconnect()` in a `finally` block to release your client's WebSocket without ending the shared session.

The following table compares `browser.disconnect()` and `browser.close()` in Puppeteer:

Method | Client CDP WebSocket | Remote browser session | When to use  
---|---|---|---  
`await browser.disconnect()` | Closes only your client's connection | Stays open for reuse | You or another client still need the session.  
`await browser.close()` | Disconnects all clients when the browser closes | Ends the session | No client needs the session anymore.  
  
A session still counts toward your [concurrent browser limit](https://developers.cloudflare.com/browser-run/limits/) and browser time until Browser Run records that it has ended. If no one closes the session, the browser can stay open until the `keep_alive` inactivity timeout expires.

Playwright behavior

In `@cloudflare/playwright`, `await browser.close()` disconnects only your client if you used `connect()`. If you used `launch()`, it ends the session. To explicitly end a session by ID, use the Browser Run binding's [`closeSession(sessionId)`](https://developers.cloudflare.com/browser-run/reference/browser-binding-api/). For an example, refer to [Playwright session reuse](https://developers.cloudflare.com/browser-run/playwright/#session-reuse).

## Troubleshooting `connect()` failures

### Puppeteer and Playwright bindings

When Browser Run rejects the WebSocket upgrade, `puppeteer.connect()` and `playwright.connect()` report the HTTP status and response text in the error message. The error does not expose separate `status` or `headers` properties. Log the session ID and the message:
    
    
    import puppeteer from "@cloudflare/puppeteer";
    
    async function connectWithDiagnostics(binding, sessionId) {
    	try {
    		return await puppeteer.connect(binding, sessionId);
    	} catch (error) {
    		console.error("Failed to connect to browser session", {
    			sessionId,
    			message: error instanceof Error ? error.message : String(error),
    		});
    		throw error;
    	}
    }
    
    
    import puppeteer, { type BrowserWorker } from "@cloudflare/puppeteer";
    
    async function connectWithDiagnostics(
    	binding: BrowserWorker,
    	sessionId: string,
    ) {
    	try {
    		return await puppeteer.connect(binding, sessionId);
    	} catch (error) {
    		console.error("Failed to connect to browser session", {
    			sessionId,
    			message: error instanceof Error ? error.message : String(error),
    		});
    		throw error;
    	}
    }

### Direct CDP WebSocket connections

If your WebSocket client exposes the failed upgrade response, log the session ID, HTTP status, and `cf-ray` and `Retry-After` headers when present. For example, the Node.js `ws` library exposes the response through its [`unexpected-response` event ↗︎](https://github.com/websockets/ws/blob/master/doc/ws.md#event-unexpected-response). The `cf-ray` value helps Cloudflare Support trace the request.

HTTP status | What it means | What to do  
---|---|---  
`401` or `403` | Authentication or authorization failed. | Before retrying, check your bearer token, the account ID in the URL, and the token's `Browser Rendering - Edit` permission for that account.  
`404` | No matching session exists in the account. | Check the session ID and account ID, then look up your active sessions.  
`410` | The session cannot accept a connection. | Try a different active session.  
`429` | The service limited the request rate. | Wait for `Retry-After` if present. Otherwise, retry the same session with bounded exponential backoff.  
`5xx` | A server error prevented the connection. | Retry the same session with bounded exponential backoff.  
  
Connecting to an existing session does not acquire a browser. Launch a new browser only if you have no suitable active session. Check the [acquisition limits](https://developers.cloudflare.com/browser-run/limits/#error-429-too-many-requests) before launching.

To inspect why a session closed before you could reconnect, call [`puppeteer.history()`](https://developers.cloudflare.com/browser-run/puppeteer/#list-recent-sessions) or review [Browser close reasons](https://developers.cloudflare.com/browser-run/reference/browser-close-reasons/).

[PreviousCustom fonts](https://developers.cloudflare.com/browser-run/features/custom-fonts/)[NextGuardrails](https://developers.cloudflare.com/browser-run/features/guardrails/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/browser-run/features/reuse-sessions.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
