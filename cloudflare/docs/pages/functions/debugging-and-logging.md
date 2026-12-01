---
url: https://developers.cloudflare.com/pages/functions/debugging-and-logging/
title: Debugging and logging \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:53.752248+00:00
---

# Debugging and logging · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/debugging-and-logging/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /[Functions](https://developers.cloudflare.com/pages/functions/)
  4. /Debugging and logging



# Debugging and logging

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAdd custom logsView logs with WranglerView logs in the Cloudflare DashboardDebug canceled requests to a bound WorkerLimitsSourcemaps

Access your Functions logs by using the Cloudflare dashboard or the [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/commands/pages/#pages-deployment-tail).

Pages Functions provide real-time log tailing. For persistent log storage, queryable logs, and tracing, use [Workers Observability](https://developers.cloudflare.com/workers/observability/) on Cloudflare Workers.

Logs are a powerful debugging tool that can help you test and monitor the behavior of your Pages Functions once they have been deployed. Logs are available for every deployment of your Pages project.

Logs provide detailed information about events and can give insight into:

  * Successful or failed requests to your Functions.
  * Uncaught exceptions thrown by your Functions.
  * Custom `console.log`s declared within your Functions.
  * Production issues that cannot be easily reproduced.
  * Real-time view of incoming requests to your application.



There are two ways to start a logging session:

  1. Run `wrangler pages deployment tail` [in your terminal](https://developers.cloudflare.com/pages/functions/debugging-and-logging/#view-logs-with-wrangler).
  2. Use the [Cloudflare dashboard](https://developers.cloudflare.com/pages/functions/debugging-and-logging/#view-logs-in-the-cloudflare-dashboard).



## Add custom logs

Custom logs are `console.log()` statements that you can add yourself inside your Functions. When streaming logs for deployments that contain these Functions, the statements will appear in both `wrangler pages deployment tail` and dashboard outputs.

Below is an example of a custom `console.log` statement inside a Pages Function:
    
    
    export async function onRequest(context) {
    	console.log(
    		`[LOGGING FROM /hello]: Request came from ${context.request.url}`,
    	);
    
    	return new Response("Hello, world!");
    }

After you deploy the code above, run `wrangler pages deployment tail` in your terminal. Then access the route at which your Function lives. Your terminal will display:

![Run wrangler pages deployment tail](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1708,height=210,format=webp/_astro/wrangler-custom-logs.F03OQgj6.png)

Your dashboard will display:

![Follow the above steps to access custom logs in the dashboard](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2508,height=1434,format=webp/_astro/dash-custom-logs.Csgu9Rye.png)

## View logs with Wrangler

`wrangler pages deployment tail` enables developers to livestream logs for a specific project and deployment.

To get started, run `wrangler pages deployment tail` in your Pages project directory. This will log any incoming requests to your application in your local terminal.

The output of each `wrangler pages deployment tail` log is a structured JSON object:
    
    
    {
      "outcome": "ok",
      "scriptName": null,
      "exceptions": [
        {
          "stack": "    at src/routes/index.tsx17:4\n    at new Promise (<anonymous>)\n",
          "name": "Error",
          "message": "An error has occurred",
          "timestamp": 1668542036110
        }
      ],
      "logs": [],
      "eventTimestamp": 1668542036104,
      "event": {
        "request": {
          "url": "https://pages-fns.pages.dev",
          "method": "GET",
          "headers": {},
          "cf": {}
        },
        "response": {
          "status": 200
        }
      },
      "id": 0
    }

`wrangler pages deployment tail` allows you to customize a logging session to better suit your needs. Refer to the [`wrangler pages deployment tail` documentation](https://developers.cloudflare.com/workers/wrangler/commands/pages/#pages-deployment-tail) for available configuration options.

## View logs in the Cloudflare Dashboard

To view logs for your `production` or `preview` environments associated with any deployment:

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select your Pages project, go to the deployment you want to view logs for and select **View details** > **Functions**.




Logging is available for all customers (Free, Paid, Enterprise).

## Debug canceled requests to a bound Worker

If your Pages Function stops waiting for a Worker it calls, that Worker may report Client Disconnected. This can happen when the browser disconnects from your Pages Function.

To find out what happened, check both sets of logs:

  1. Log the same request ID in your Pages Function and Worker. If you create your own ID, pass it to the Worker in a request header.
  2. Open [live logs for your Pages deployment](https://developers.cloudflare.com/pages/functions/debugging-and-logging/#view-logs-with-wrangler) and [live logs for the Worker it calls](https://developers.cloudflare.com/workers/observability/logs/real-time-logs/). Start both streams before reproducing the problem.
  3. Reproduce the problem and save the JSON output from both log streams. Pages logs are not stored, so save them during the test.
  4. Find the request in both logs using its ID and UTC time. Compare `outcome`, HTTP status, and `exceptions`. Keep the Pages deployment and Worker version with your saved logs.



Follow [Find out why a request was canceled](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/http/#find-out-why-a-request-was-canceled) to check timeouts and test a client disconnect. Seeing Client Disconnected in both logs does not tell you which service canceled first. If an entry is missing, check [logging limits](https://developers.cloudflare.com/pages/functions/debugging-and-logging/#limits) before assuming the request never arrived.

## Limits

The following limits apply to Functions logs:

  * Logs are not stored. You can start and stop the stream at any time to view them, but they do not persist.
  * Logs will not display if the Function’s requests per second are over 100 for the last five minutes.
  * Logs from any [Durable Objects](https://developers.cloudflare.com/pages/functions/bindings/#durable-objects) your Functions bind to will show up in the Cloudflare dashboard.
  * A maximum of 10 clients can view a deployment’s logs at one time. This can be a combination of either dashboard sessions or `wrangler pages deployment tail` calls.



## Sourcemaps

If you're debugging an uncaught exception, you might find that the [stack traces ↗︎](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/stack) in your logs contain line numbers to generated JavaScript files. Using Pages' support for [source maps ↗︎](https://web.dev/articles/source-maps) you can get stack traces that match with the line numbers and symbols of your original source code.

Note

When developing fullstack applications, many build tools (including wrangler for Pages Functions and most fullstack frameworks) will generate source maps for both the client and server, ensure your build step is configured to only emit server sourcemaps or use an additional build step to remove the client source maps. Public source maps might expose the source code of your application to the user.

Refer to [Source maps and stack traces](https://developers.cloudflare.com/pages/functions/source-maps/) for an in-depth explanation.

[PreviousMetrics](https://developers.cloudflare.com/pages/functions/metrics/)[NextPricing](https://developers.cloudflare.com/pages/functions/pricing/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/debugging-and-logging.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
