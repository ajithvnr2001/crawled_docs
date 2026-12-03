---
url: https://developers.cloudflare.com/email-service/observability/local-development/routing/
title: Test email routing locally \u00b7 Cloudflare Email Service docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:57.560561+00:00
---

# Test email routing locally · Cloudflare Email Service docs

> Source: https://developers.cloudflare.com/email-service/observability/local-development/routing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Email Service](https://developers.cloudflare.com/email-service/)
  3. /…

Observability

  4. /Local development
  5. /Test email routing locally



# Test email routing locally

Test email routing Workers locally using wrangler dev with simulated incoming emails

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesConfigurationBasic routing workerSend a test emailNext steps

Test email routing behavior locally using `wrangler dev` to simulate incoming emails and verify your routing logic before deploying.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

## Configuration

Configure your Wrangler file:
    
    
    {
    	"name": "email-routing-worker",
    	"main": "src/index.js",
    	// Set this to today's date
    	"compatibility_date": "2026-12-02",
    }
    
    
    name = "email-routing-worker"
    main = "src/index.js"
    # Set this to today's date
    compatibility_date = "2026-12-02"

## Basic routing worker

Install [`postal-mime` ↗︎](https://www.npmjs.com/package/postal-mime) to parse incoming email messages:

npmyarnpnpmbun
    
    
    npm i postal-mime
    
    
    yarn add postal-mime
    
    
    pnpm add postal-mime
    
    
    bun add postal-mime

Save the following Worker code to `src/index.js`:

src/index.jsjavascript
    
    
    import PostalMime from "postal-mime";
    
    export default {
    	async email(message, env, ctx) {
    		// Parse the raw email message
    		const email = await PostalMime.parse(message.raw);
    
    		console.log("Received email:", {
    			from: message.from,
    			to: message.to,
    			subject: email.subject,
    			text: email.text,
    			html: email.html,
    		});
    
    		// Route based on recipient
    		if (message.to.includes("support@")) {
    			await message.forward("support-team@example.com");
    		} else {
    			await message.forward("general@example.com");
    		}
    	},
    };

## Send a test email

Start your development server:
    
    
    npx wrangler dev

Send a test email using the local endpoint. The request body must be a raw email message in [RFC 5322 ↗︎](https://datatracker.ietf.org/doc/html/rfc5322) format, and the message must include a `Message-ID` header:
    
    
    curl --request POST 'http://localhost:8787/cdn-cgi/local/email' \
      --url-query 'from=sender@example.com' \
      --url-query 'to=recipient@example.com' \
      --data-raw 'Received: from smtp.example.com (127.0.0.1)
            by cloudflare-email.com (unknown) id 4fwwffRXOpyR
            for <recipient@example.com>; Tue, 27 Aug 2024 15:50:20 +0000
    From: "John" <sender@example.com>
    Reply-To: sender@example.com
    To: recipient@example.com
    Subject: Testing Email Workers Local Dev
    Content-Type: text/html; charset="windows-1252"
    X-Mailer: Curl
    Date: Tue, 27 Aug 2024 08:49:44 -0700
    Message-ID: <6114391943504294873000@ZSH-GHOSTTY>
    
    Hi there'

The request returns `Worker successfully processed email`, and the Wrangler console logs the Worker output and simulated forwarding action:
    
    
    Received email: {
      from: 'sender@example.com',
      to: 'recipient@example.com',
      subject: 'Testing Email Workers Local Dev',
      text: undefined,
      html: 'Hi there\n'
    }
    [wrangler:info] Email handler forwarded message with
      rcptTo: general@example.com

## Next steps

  * Deploy your routing worker: [Route emails get started](https://developers.cloudflare.com/email-service/get-started/route-emails/)
  * Explore advanced patterns: [Email routing examples](https://developers.cloudflare.com/email-service/examples/email-routing/)



[PreviousTest email sending locally](https://developers.cloudflare.com/email-service/observability/local-development/sending/)[NextLimits](https://developers.cloudflare.com/email-service/platform/limits/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/email-service/observability/local-development/routing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
