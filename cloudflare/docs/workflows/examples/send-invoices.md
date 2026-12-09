---
url: https://developers.cloudflare.com/workflows/examples/send-invoices/
title: Pay cart and send invoice \u00b7 Cloudflare Workflows docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:43.907936+00:00
---

# Pay cart and send invoice · Cloudflare Workflows docs

> Source: https://developers.cloudflare.com/workflows/examples/send-invoices/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workflows](https://developers.cloudflare.com/workflows/)
  3. /Examples
  4. /Pay cart and send invoice



# Pay cart and send invoice

Send invoice when shopping cart is checked out and paid for

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

In this example, we implement a Workflow for an e-commerce website that is triggered every time a shopping cart is created.

Once a Workflow instance is triggered, it starts polling a [D1](https://developers.cloudflare.com/d1) database for the cart ID until it has been checked out. Once the shopping cart is checked out, we proceed to process the payment with an external provider doing a fetch POST. Finally, assuming everything goes well, we try to send an email using [Email Workers](https://developers.cloudflare.com/email-service/api/route-emails/email-handler/) with the invoice to the customer.

As you can see, Workflows handles all the different service responses and failures; it will retry D1 until the cart is checked out, retry the payment processor if it fails for some reason, and retry sending the email with the invoice if it can't. The developer doesn't have to care about any of that logic, and the workflow can run for hours, handling all the possible conditions until it is completed.

This is a simplified example of processing a shopping cart. We would assume more steps and additional logic in a real-life scenario, but this example gives you a good idea of what you can do with Workflows.
    
    
    import {
    	WorkflowEntrypoint,
    	WorkflowStep,
    	WorkflowEvent,
    } from "cloudflare:workers";
    import { EmailMessage } from "cloudflare:email";
    import { createMimeMessage } from "mimetext";
    
    // We are using Email Routing to send emails out and D1 for our cart database
    type Env = {
    	CART_WORKFLOW: Workflow;
    	SEND_EMAIL: any;
    	DB: any;
    };
    
    // Workflow parameters: we expect a cartId
    type Params = {
    	cartId: string;
    };
    
    // Adjust this to your Cloudflare zone using Email Routing
    const merchantEmail = "merchant@example.com";
    
    // Uses mimetext npm to generate Email
    const genEmail = (email: string, amount: number) => {
    	const msg = createMimeMessage();
    	msg.setSender({ name: "Pet shop", addr: merchantEmail });
    	msg.setRecipient(email);
    	msg.setSubject("You invoice");
    	msg.addMessage({
    		contentType: "text/plain",
    		data: `Your invoice for ${amount} has been paid. Your products will be shipped shortly.`,
    	});
    
    	return new EmailMessage(merchantEmail, email, msg.asRaw());
    };
    
    // Workflow logic
    export class cartInvoicesWorkflow extends WorkflowEntrypoint<Env, Params> {
    	async run(event: WorkflowEvent<Params>, step: WorkflowStep) {
    		await step.sleep("sleep for a while", "10 seconds");
    
    		// Retrieve the cart from the D1 database
    		// if the cart hasn't been checked out yet retry every 2 minutes, 10 times, otherwise give up
    		const cart = await step.do(
    			"retrieve cart",
    			{
    				retries: {
    					limit: 10,
    					delay: 2000 * 60,
    					backoff: "constant",
    				},
    				timeout: "30 seconds",
    			},
    			async () => {
    				const { results } = await this.env.DB.prepare(
    					`SELECT * FROM cart WHERE id = ?`,
    				)
    					.bind(event.payload.cartId)
    					.run();
    				// should return { checkedOut: true, amount: 250 , account: { email: "celsomartinho@gmail.com" }};
    				if (results[0].checkedOut === false) {
    					throw new Error("cart hasn't been checked out yet");
    				}
    				return results[0];
    			},
    		);
    
    		// Proceed to payment, retry 10 times every minute or give up
    		const payment = await step.do(
    			"payment",
    			{
    				retries: {
    					limit: 10,
    					delay: 1000 * 60,
    					backoff: "constant",
    				},
    				timeout: "30 seconds",
    			},
    			async () => {
    				let resp = await fetch("https://payment-processor.example.com/", {
    					method: "POST",
    					headers: {
    						"Content-Type": "application/json; charset=utf-8",
    					},
    					body: JSON.stringify({ amount: cart.amount }),
    				});
    
    				if (!resp.ok) {
    					throw new Error("payment has failed");
    				}
    
    				return { success: true, amount: cart.amount };
    			},
    		);
    
    		// Send invoice to the customer, retry 10 times every 5 minutes or give up
    		// Requires that cart.account.email has previously been validated in Email Routing,
    		// See https://developers.cloudflare.com/email-service/api/route-emails/email-handler/
    		await step.do(
    			"send invoice",
    			{
    				retries: {
    					limit: 10,
    					delay: 5000 * 60,
    					backoff: "constant",
    				},
    				timeout: "30 seconds",
    			},
    			async () => {
    				const message = genEmail(cart.account.email, payment.amount);
    				try {
    					await this.env.SEND_EMAIL.send(message);
    				} catch (e) {
    					throw new Error("failed to send invoice");
    				}
    			},
    		);
    	}
    }

Add a `fetch` handler in `src/index.ts` to trigger and inspect Workflow instances:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

src/index.jsjs
    
    
    // Default page for admin
    // Remove in production
    
    export default {
    	async fetch(req, env, ctx) {
    		let url = new URL(req.url);
    
    		let id = new URL(req.url).searchParams.get("instanceId");
    
    		// Get the status of an existing instance, if provided
    		if (id) {
    			let instance = await ctx.exports.cartInvoicesWorkflow.get(id);
    			return Response.json({
    				status: await instance.status(),
    			});
    		}
    
    		if (url.pathname.startsWith("/new")) {
    			let instance = await ctx.exports.cartInvoicesWorkflow.create({
    				params: {
    					cartId: "123",
    				},
    			});
    			return Response.json({
    				id: instance.id,
    				details: await instance.status(),
    			});
    		}
    
    		return new Response(
    			`<html><body><a href="/new">new instance</a> or add ?instanceId=...</body></html>`,
    			{
    				headers: {
    					"content-type": "text/html;charset=UTF-8",
    				},
    			},
    		);
    	},
    };

src/index.tsts
    
    
    // Default page for admin
    // Remove in production
    
    export default {
    	async fetch(req: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    		let url = new URL(req.url);
    
    		let id = new URL(req.url).searchParams.get("instanceId");
    
    		// Get the status of an existing instance, if provided
    		if (id) {
    			let instance = await ctx.exports.cartInvoicesWorkflow.get(id);
    			return Response.json({
    				status: await instance.status(),
    			});
    		}
    
    		if (url.pathname.startsWith("/new")) {
    			let instance = await ctx.exports.cartInvoicesWorkflow.create({
    				params: {
    					cartId: "123",
    				},
    			});
    			return Response.json({
    				id: instance.id,
    				details: await instance.status(),
    			});
    		}
    
    		return new Response(
    			`<html><body><a href="/new">new instance</a> or add ?instanceId=...</body></html>`,
    			{
    				headers: {
    					"content-type": "text/html;charset=UTF-8",
    				},
    			},
    		);
    	},
    };

Here is a minimal `package.json`. `cf dev`, `cf build`, and `cf deploy` use a Cloudflare build tool that is installed in your project. This example uses Wrangler. For more information, refer to [How `cf` runs your project](https://developers.cloudflare.com/cf/projects/#how-cf-runs-your-project).
    
    
    {
    	"type": "module",
    	"devDependencies": {
    		"cf": "latest",
    		"wrangler": "latest"
    	},
    	"dependencies": {
    		"mimetext": "^3.0.24"
    	}
    }

Wrangler

src/index.jsjs
    
    
    // Default page for admin
    // Remove in production
    
    export default {
    	async fetch(req, env) {
    		let url = new URL(req.url);
    
    		let id = new URL(req.url).searchParams.get("instanceId");
    
    		// Get the status of an existing instance, if provided
    		if (id) {
    			let instance = await env.CART_WORKFLOW.get(id);
    			return Response.json({
    				status: await instance.status(),
    			});
    		}
    
    		if (url.pathname.startsWith("/new")) {
    			let instance = await env.CART_WORKFLOW.create({
    				params: {
    					cartId: "123",
    				},
    			});
    			return Response.json({
    				id: instance.id,
    				details: await instance.status(),
    			});
    		}
    
    		return new Response(
    			`<html><body><a href="/new">new instance</a> or add ?instanceId=...</body></html>`,
    			{
    				headers: {
    					"content-type": "text/html;charset=UTF-8",
    				},
    			},
    		);
    	},
    };

src/index.tsts
    
    
    // Default page for admin
    // Remove in production
    
    export default {
    	async fetch(req: Request, env: Env): Promise<Response> {
    		let url = new URL(req.url);
    
    		let id = new URL(req.url).searchParams.get("instanceId");
    
    		// Get the status of an existing instance, if provided
    		if (id) {
    			let instance = await env.CART_WORKFLOW.get(id);
    			return Response.json({
    				status: await instance.status(),
    			});
    		}
    
    		if (url.pathname.startsWith("/new")) {
    			let instance = await env.CART_WORKFLOW.create({
    				params: {
    					cartId: "123",
    				},
    			});
    			return Response.json({
    				id: instance.id,
    				details: await instance.status(),
    			});
    		}
    
    		return new Response(
    			`<html><body><a href="/new">new instance</a> or add ?instanceId=...</body></html>`,
    			{
    				headers: {
    					"content-type": "text/html;charset=UTF-8",
    				},
    			},
    		);
    	},
    };

Here is a minimal `package.json`:
    
    
    {
    	"devDependencies": {
    		"wrangler": "^3.83.0"
    	},
    	"dependencies": {
    		"mimetext": "^3.0.24"
    	}
    }

And finally, the configuration file:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "cart-invoices",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-09",
    	compatibilityFlags: ["nodejs_compat"],
    	exports: {
    		cartInvoicesWorkflow: exports.workflow({
    			name: "cart-invoices-workflow",
    		}),
    	},
    	env: {
    		SEND_EMAIL: bindings.sendEmail(),
    	},
    },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "cart-invoices",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-09",
    	"compatibility_flags": [
    		"nodejs_compat"
    	],
    	"workflows": [
    		{
    			"name": "cart-invoices-workflow",
    			"binding": "CART_WORKFLOW",
    			"class_name": "cartInvoicesWorkflow"
    		}
    	],
    	"send_email": [
    		{
    			"name": "SEND_EMAIL"
    		}
    	]
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "cart-invoices"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-09"
    compatibility_flags = [ "nodejs_compat" ]
    
    [[workflows]]
    name = "cart-invoices-workflow"
    binding = "CART_WORKFLOW"
    class_name = "cartInvoicesWorkflow"
    
    [[send_email]]
    name = "SEND_EMAIL"

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

If you use TypeScript, run `cf workers types` whenever you modify `cloudflare.config.ts`. This writes `.cloudflare/types/index.d.ts` with types for `ctx.exports`, `env`, and the Workers runtime.

Wrangler

If you're using TypeScript, run [`wrangler types`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#types) whenever you modify your Wrangler configuration file. This generates types for the `env` object based on your bindings, as well as [runtime types](https://developers.cloudflare.com/workers/languages/typescript/).

[PreviousHuman-in-the-Loop Image Tagging with waitForEvent](https://developers.cloudflare.com/workflows/examples/wait-for-event/)[NextIntegrate Workflows with Twilio](https://developers.cloudflare.com/workflows/examples/twilio/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workflows/examples/send-invoices.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
