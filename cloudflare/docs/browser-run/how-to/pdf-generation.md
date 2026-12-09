---
url: https://developers.cloudflare.com/browser-run/how-to/pdf-generation/
title: Generate PDFs Using HTML and CSS \u00b7 Cloudflare Browser Run docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:46.147951+00:00
---

# Generate PDFs Using HTML and CSS · Cloudflare Browser Run docs

> Source: https://developers.cloudflare.com/browser-run/how-to/pdf-generation/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Browser Run](https://developers.cloudflare.com/browser-run/)
  3. /Tutorials
  4. /Generate PDFs Using HTML and CSS



# Generate PDFs Using HTML and CSS

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Define HTML and CSS2\. Load HTML and CSS Into Browser3\. Generate and Return PDFConclusionCustom fonts

As seen in the [Deploy a Browser Run Worker](https://developers.cloudflare.com/browser-run/how-to/deploy-worker/) guide, Browser Run can be used to generate screenshots for any given URL. Alongside screenshots, you can also generate full PDF documents for a given webpage, and can also provide the webpage markup and style ourselves.

You can generate PDFs with Browser Run in two ways:

  * **[Quick Actions](https://developers.cloudflare.com/browser-run/quick-actions/)** : Use the [/pdf endpoint](https://developers.cloudflare.com/browser-run/quick-actions/pdf-endpoint/). This is ideal if you do not need to customize rendering behavior.
  * **[Puppeteer](https://developers.cloudflare.com/browser-run/puppeteer/) or [Playwright](https://developers.cloudflare.com/browser-run/playwright/)**: Use browser automation within Workers for additional control and customization.



Choose the method that best fits your use case.

The following example shows you how to generate a PDF using [Puppeteer](https://developers.cloudflare.com/browser-run/puppeteer/).

## Prerequisites

  1. Create a new Worker project named `browser-worker`:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         cf init browser-worker

Wrangler

npmyarnpnpm
         
         npm create cloudflare@latest -- browser-worker
         
         yarn create cloudflare browser-worker
         
         pnpm create cloudflare@latest browser-worker

Change into the project directory:
         
         cd browser-worker

  2. Install `@cloudflare/puppeteer`, which allows you to control the Browser Run instance:

npmyarnpnpmbun
         
         npm i -D @cloudflare/puppeteer
         
         yarn add -D @cloudflare/puppeteer
         
         pnpm add -D @cloudflare/puppeteer
         
         bun add -d @cloudflare/puppeteer

  3. Add your Browser Run binding and `nodejs_compat` to your Worker configuration:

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
         		compatibilityDate: "2026-12-09",
         		compatibilityFlags: ["nodejs_compat"],
         		env: {
         			BROWSER: bindings.browser(),
         		},
         	},
         });

Wrangler
         
         {
         	"name": "browser-worker",
         	"main": "src/index.ts",
         	// Set this to today's date
         	"compatibility_date": "2026-12-09",
         	"compatibility_flags": ["nodejs_compat"],
         	"browser": {
         		"binding": "BROWSER",
         	},
         }
         
         name = "browser-worker"
         main = "src/index.ts"
         # Set this to today's date
         compatibility_date = "2026-12-09"
         compatibility_flags = [ "nodejs_compat" ]
         
         [browser]
         binding = "BROWSER"

Connect to remote Browser Run during local development

By default, local development runs Puppeteer, Playwright, CDP, and `.quickAction()` against local Chrome. To connect to Cloudflare's managed Browser Run service instead, set `dev: { remote: true }` on `bindings.browser()` in `cloudflare.config.ts` (or `"remote": true` on the browser binding in Wrangler configuration). For more information, refer to [remote bindings](https://developers.cloudflare.com/workers/local-development/#remote-bindings).

  4. Replace the contents of `src/index.ts` with the following skeleton script:

src/index.jsjs
         
         import puppeteer from "@cloudflare/puppeteer";
         
         const generateDocument = (name) => "";
         
         export default {
         	async fetch(request, env) {
         		const { searchParams } = new URL(request.url);
         		const name = searchParams.get("name");
         
         		if (!name) {
         			return new Response("Please provide a name using the ?name= parameter");
         		}
         
         		const browser = await puppeteer.launch(env.BROWSER);
         		const page = await browser.newPage();
         
         		// Step 1: Define HTML and CSS
         		const document = generateDocument(name);
         
         		// Step 2: Send HTML and CSS to our browser
         		await page.setContent(document);
         
         		// Step 3: Generate and return PDF
         
         		return new Response();
         	},
         };

src/index.tsts
         
         import puppeteer from "@cloudflare/puppeteer";
         
         interface Env {
         	BROWSER: Fetcher;
         }
         
         const generateDocument = (name: string) => "";
         
         export default {
         	async fetch(request, env): Promise<Response> {
         		const { searchParams } = new URL(request.url);
         		const name = searchParams.get("name");
         
         		if (!name) {
         			return new Response("Please provide a name using the ?name= parameter");
         		}
         
         		const browser = await puppeteer.launch(env.BROWSER);
         		const page = await browser.newPage();
         
         		// Step 1: Define HTML and CSS
         		const document = generateDocument(name);
         
         		// Step 2: Send HTML and CSS to our browser
         		await page.setContent(document);
         
         		// Step 3: Generate and return PDF
         
         		return new Response();
         	},
         } satisfies ExportedHandler<Env>;




## 1\. Define HTML and CSS

Rather than using Browser Run to navigate to a user-provided URL, manually generate a webpage, then provide that webpage to the Browser Run instance. This allows you to render any design you want.

Note

You can generate your HTML or CSS using any method you like. This example uses string interpolation, but the method is also fully compatible with web frameworks capable of rendering HTML on Workers such as React, Remix, and Vue.

For this example, we are going to take in user-provided content (via a '?name=' parameter), and have that name output in the final PDF document.

To start, fill out your `generateDocument` function with the following:
    
    
    const generateDocument = (name: string) => {
    	return `
    <!DOCTYPE html>
    <html lang="en">
      <head>
        <meta charset="utf-8" />
        <style>
          html,
          body,
          #container {
            width: 100%;
            height: 100%;
            margin: 0;
          }
          body {
            font-family: Baskerville, Georgia, Times, serif;
            background-color: #f7f1dc;
          }
          strong {
            color: #5c594f;
            font-size: 128px;
            margin: 32px 0 48px 0;
          }
          em {
            font-size: 24px;
          }
          #container {
            flex-direction: column;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
          }
        </style>
      </head>
    
      <body>
        <div id="container">
          <em>This is to certify that</em>
          <strong>${name}</strong>
          <em>has rendered a PDF using Cloudflare Workers</em>
        </div>
      </body>
    </html>
    `;
    };

This example HTML document should render a beige background imitating a certificate showing that the user-provided name has successfully rendered a PDF using Cloudflare Workers.

Note

It is usually best to avoid directly interpolating user-provided content into an image or PDF renderer in production applications. To render contents like an invoice, it would be best to validate the data input and fetch the data yourself using tools like [D1](https://developers.cloudflare.com/d1/) or [Workers KV](https://developers.cloudflare.com/kv/).

## 2\. Load HTML and CSS Into Browser

Now that you have your fully styled HTML document, you can take the contents and send it to your browser instance. Create an empty page to store this document as follows:
    
    
    const browser = await puppeteer.launch(env.BROWSER);
    const page = await browser.newPage();

The [`page.setContent()` ↗︎](https://pptr.dev/api/puppeteer.page.setcontent) function can then be used to set the page's HTML contents from a string, so you can pass in your created document directly like so:
    
    
    await page.setContent(document);

## 3\. Generate and Return PDF

With your Browser Run instance now rendering your provided HTML and CSS, you can use the [`page.pdf()` ↗︎](https://pptr.dev/api/puppeteer.page.pdf) command to generate a PDF file and return it to the client.
    
    
    let pdf = page.pdf({ printBackground: true });

The `page.pdf()` call supports a [number of options ↗︎](https://pptr.dev/api/puppeteer.pdfoptions), including setting the dimensions of the generated PDF to a specific paper size, setting specific margins, and allowing fully-transparent backgrounds. For now, you are only overriding the `printBackground` option to allow your `body` background styles to show up.

Now that you have your PDF data, return it to the client in the `Response` with an `application/pdf` content type:
    
    
    return new Response(pdf, {
    	headers: {
    		"content-type": "application/pdf",
    	},
    });

## Conclusion

The full Worker script now looks as follows:

src/index.jsjs
    
    
    import puppeteer from "@cloudflare/puppeteer";
    
    const generateDocument = (name) => {
    	return `
    <!DOCTYPE html>
    <html lang="en">
      <head>
        <meta charset="utf-8" />
        <style>
    	  html, body, #container {
    		width: 100%;
    	    height: 100%;
    		margin: 0;
    	  }
          body {
            font-family: Baskerville, Georgia, Times, serif;
            background-color: #f7f1dc;
          }
          strong {
            color: #5c594f;
    		font-size: 128px;
    		margin: 32px 0 48px 0;
          }
    	  em {
    		font-size: 24px;
    	  }
          #container {
    		flex-direction: column;
            display: flex;
            align-items: center;
            justify-content: center;
    		text-align: center;
          }
        </style>
      </head>
    
      <body>
        <div id="container">
    		<em>This is to certify that</em>
    		<strong>${name}</strong>
    		<em>has rendered a PDF using Cloudflare Workers</em>
    	</div>
      </body>
    </html>
    `;
    };
    
    export default {
    	async fetch(request, env) {
    		const { searchParams } = new URL(request.url);
    		const name = searchParams.get("name");
    
    		if (!name) {
    			return new Response("Please provide a name using the ?name= parameter");
    		}
    
    		const browser = await puppeteer.launch(env.BROWSER);
    		const page = await browser.newPage();
    
    		// Step 1: Define HTML and CSS
    		const document = generateDocument(name);
    
    		// Step 2: Send HTML and CSS to our browser
    		await page.setContent(document);
    
    		// Step 3: Generate and return PDF
    		const pdf = await page.pdf({ printBackground: true });
    
    		// Close browser since we no longer need it
    		await browser.close();
    
    		return new Response(pdf, {
    			headers: {
    				"content-type": "application/pdf",
    			},
    		});
    	},
    };

src/index.tsts
    
    
    import puppeteer from "@cloudflare/puppeteer";
    
    interface Env {
    	BROWSER: Fetcher;
    }
    
    const generateDocument = (name: string) => {
    	return `
    <!DOCTYPE html>
    <html lang="en">
      <head>
        <meta charset="utf-8" />
        <style>
    	  html, body, #container {
    		width: 100%;
    	    height: 100%;
    		margin: 0;
    	  }
          body {
            font-family: Baskerville, Georgia, Times, serif;
            background-color: #f7f1dc;
          }
          strong {
            color: #5c594f;
    		font-size: 128px;
    		margin: 32px 0 48px 0;
          }
    	  em {
    		font-size: 24px;
    	  }
          #container {
    		flex-direction: column;
            display: flex;
            align-items: center;
            justify-content: center;
    		text-align: center;
          }
        </style>
      </head>
    
      <body>
        <div id="container">
    		<em>This is to certify that</em>
    		<strong>${name}</strong>
    		<em>has rendered a PDF using Cloudflare Workers</em>
    	</div>
      </body>
    </html>
    `;
    };
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const { searchParams } = new URL(request.url);
    		const name = searchParams.get("name");
    
    		if (!name) {
    			return new Response("Please provide a name using the ?name= parameter");
    		}
    
    		const browser = await puppeteer.launch(env.BROWSER);
    		const page = await browser.newPage();
    
    		// Step 1: Define HTML and CSS
    		const document = generateDocument(name);
    
    		// Step 2: Send HTML and CSS to our browser
    		await page.setContent(document);
    
    		// Step 3: Generate and return PDF
    		const pdf = await page.pdf({ printBackground: true });
    
    		// Close browser since we no longer need it
    		await browser.close();
    
    		return new Response(pdf, {
    			headers: {
    				"content-type": "application/pdf",
    			},
    		});
    	},
    } satisfies ExportedHandler<Env>;

Run the Worker locally to test it:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf dev

Wrangler

npmyarnpnpm
    
    
    npx wrangler dev
    
    
    yarn wrangler dev
    
    
    pnpm wrangler dev

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

With your script running, pass a `?name` parameter to the local URL (such as `http://localhost:5173/?name=Harley`) to see the generated PDF:

Wrangler

With your script running, pass a `?name` parameter to the local URL (such as `http://localhost:8787/?name=Harley`) to see the generated PDF:

![A screenshot of a generated PDF, with the author's name shown in a mock certificate.](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2078,height=1258,format=webp/_astro/pdf-generation.Diel53Hp.png).

* * *

## Custom fonts

If your PDF requires a specific font that is not pre-installed in the Browser Run environment, you can load custom fonts using `addStyleTag`. This allows you to inject fonts from a CDN or embed them as Base64 strings before generating your PDF.

For detailed instructions and examples, refer to [Use your own custom font](https://developers.cloudflare.com/browser-run/features/custom-fonts/).

* * *

Dynamically generating PDF documents solves a number of common use-cases, from invoicing customers to archiving documents to creating dynamic certificates (as seen in the simple example here).

[PreviousDeploy a Browser Run Worker](https://developers.cloudflare.com/browser-run/how-to/deploy-worker/)[NextBuild a web crawler with Queues and Browser Run ↗︎](https://developers.cloudflare.com/queues/tutorials/web-crawler-with-browser-run/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/browser-run/how-to/pdf-generation.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
