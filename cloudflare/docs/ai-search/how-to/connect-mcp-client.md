---
url: https://developers.cloudflare.com/ai-search/how-to/connect-mcp-client/
title: Connect your AI Search to an MCP client \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:59.545475+00:00
---

# Connect your AI Search to an MCP client · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/how-to/connect-mcp-client/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /How to
  4. /Connect your AI Search to an MCP client



# Connect your AI Search to an MCP client

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create an AI Search instance2\. Enable the MCP endpoint3\. Describe your search tool4\. Connect your MCP clientSecurity considerationsNext steps

Every AI Search instance can expose a built-in [Model Context Protocol (MCP) ↗︎](https://modelcontextprotocol.io/) endpoint. The endpoint provides a `search` tool over your indexed content, so any MCP client or agent, such as an AI assistant or IDE, can search your knowledge base without any code.

This guide creates an AI Search instance that indexes a documentation site, then exposes it as a search tool that any MCP client can call.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

To index a website, you also need a domain [onboarded to your Cloudflare account](https://developers.cloudflare.com/fundamentals/manage-domains/add-site/). Otherwise, you can upload your own files to [built-in storage](https://developers.cloudflare.com/ai-search/configuration/data-source/built-in-storage/).

## 1\. Create an AI Search instance

If you already have an instance with indexed content, skip to step 2.

Create an instance from the [command line](https://developers.cloudflare.com/ai-search/cli-commands/). This example indexes a documentation site, using the Cloudflare Developer Docs at `developers.cloudflare.com`, so an assistant can answer questions from it. Connect the site as a [website data source](https://developers.cloudflare.com/ai-search/configuration/data-source/website/) so AI Search crawls and indexes it automatically:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search create docs-search --type web-crawler --source developers.cloudflare.com

Wrangler

npmyarnpnpm
    
    
    npx wrangler ai-search create docs-search --type web-crawler --source developers.cloudflare.com
    
    
    yarn wrangler ai-search create docs-search --type web-crawler --source developers.cloudflare.com
    
    
    pnpm wrangler ai-search create docs-search --type web-crawler --source developers.cloudflare.com

Replace `developers.cloudflare.com` with a domain you have [onboarded to your Cloudflare account](https://developers.cloudflare.com/fundamentals/manage-domains/add-site/), since you can only crawl sites you own.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To index content without crawling a site, run `cf ai-search create docs-search` and upload files to [built-in storage](https://developers.cloudflare.com/ai-search/configuration/data-source/built-in-storage/) with `cf ai-search items upload docs-search --file <PATH>` or from the dashboard.

Wrangler

To index content without crawling a site, run `npx wrangler ai-search create docs-search --type builtin` and upload files to [built-in storage](https://developers.cloudflare.com/ai-search/configuration/data-source/built-in-storage/) instead.

Check indexing progress:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search stats docs-search

Wrangler

npmyarnpnpm
    
    
    npx wrangler ai-search stats docs-search
    
    
    yarn wrangler ai-search stats docs-search
    
    
    pnpm wrangler ai-search stats docs-search

Once indexing completes, your instance has content to expose over MCP.

## 2\. Enable the MCP endpoint

Your instance's public endpoint serves the MCP endpoint.

  1. Go to **AI Search** in the Cloudflare dashboard.

[ Go to **AI Search** ↗ ](https://dash.cloudflare.com/?to=/:account/ai/ai-search)
  2. Select your `docs-search` instance.

  3. Go to **Settings** > **Public Endpoint**.

  4. Turn on **Enable Public Endpoint** , then turn on the **MCP** endpoint.

  5. Copy the endpoint host. Your MCP URL is that host followed by `/mcp`:
         
         https://<PUBLIC_ENDPOINT_ID>.search.ai.cloudflare.com/mcp




## 3\. Describe your search tool

An MCP client reads a tool's description to decide when to call it. Under **Settings** > **Public Endpoint** , set the **Tool Description** to explain what your content covers and the questions it answers. For example:
    
    
    Search the Cloudflare Developer Documentation for product concepts,
    configuration, and API references. Use this when users ask how to build
    or configure Cloudflare products.

A specific description helps agents call your search tool at the right time. Refer to [Public endpoint settings](https://developers.cloudflare.com/ai-search/configuration/retrieval/public-endpoint/) for the full configuration.

## 4\. Connect your MCP client

Add the MCP URL to your client as a remote MCP server. Many clients use an `mcpServers` configuration like the following:
    
    
    {
    	"mcpServers": {
    		"ai-search": {
    			"url": "https://<PUBLIC_ENDPOINT_ID>.search.ai.cloudflare.com/mcp"
    		}
    	}
    }

The exact configuration depends on your client. Some clients require a transport field on the server entry, such as `"type": "http"` for a remote HTTP server, so refer to your MCP client's documentation for how to add a remote server. Once connected, the client can call the `search` tool to retrieve relevant content from your instance.

To test the endpoint directly or build your own client, refer to [MCP](https://developers.cloudflare.com/ai-search/api/search/mcp/) for the request format.

## Security considerations

The public endpoint does not require authentication, so anyone with the URL can query your indexed content.

To require authentication, add a [custom domain](https://developers.cloudflare.com/ai-search/configuration/retrieval/public-endpoint/custom-domains/) and protect it with [Cloudflare Access](https://developers.cloudflare.com/ai-search/configuration/retrieval/public-endpoint/cloudflare-access/). MCP clients then authenticate with an Access [service token](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/) sent as request headers.

If you keep the endpoint open:

  * Only index content that is safe to expose publicly.
  * Enable rate limiting under **Settings** > **Public Endpoint**.
  * Restrict allowed origins under **Authorized hosts**. This only affects browser clients.



Refer to [Public endpoint settings](https://developers.cloudflare.com/ai-search/configuration/retrieval/public-endpoint/) for details.

## Next steps

### [MCP endpoint reference](https://developers.cloudflare.com/ai-search/api/search/mcp/)

The MCP endpoint tools and request format.

### [Public endpoint settings](https://developers.cloudflare.com/ai-search/configuration/retrieval/public-endpoint/)

Rate limiting, CORS, and tool description.

### [Cloudflare Access](https://developers.cloudflare.com/ai-search/configuration/retrieval/public-endpoint/cloudflare-access/)

Require MCP clients to authenticate before they can search.

### [AI Search as an agent tool](https://developers.cloudflare.com/agents/tools/ai-search/)

Query AI Search in code from a Cloudflare Agent.

[PreviousSearch for Agents](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/)[NextHuman-in-the-loop updates](https://developers.cloudflare.com/ai-search/how-to/human-in-the-loop-knowledge-base/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/how-to/connect-mcp-client.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
