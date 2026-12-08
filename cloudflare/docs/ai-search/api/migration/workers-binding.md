---
url: https://developers.cloudflare.com/ai-search/api/migration/workers-binding/
title: Workers binding migration \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:00.807826+00:00
---

# Workers binding migration · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/api/migration/workers-binding/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /…

API

  4. /API Migration
  5. /Workers binding migration



# Workers binding migration

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWhat changedAI Search bindingsRequirementsStep 1: Update Worker configurationStep 2: Update the type definitionStep 3: Update search callsStep 4: Update response handling Field mappingStreaming behavior changesFilter format changes ExamplesBackwards compatibility

The [`env.AI.autorag()` binding](https://developers.cloudflare.com/ai-search/api/migration/workers-binding-legacy/) is the legacy API for AI Search. It will continue to work, but all new features and improvements are only available through the new AI Search bindings.

## What changed

Here is a summary of the key differences between the legacy and new bindings:

| Legacy | New  
---|---|---  
**Worker config** | `ai` binding | `ai_search` / `ai_search_namespaces` (`bindings.aiSearch()` / `bindings.aiSearchNamespace()`)  
**Access pattern** | `env.AI.autorag("name")` | `env.MY_INSTANCE` or `env.AI_SEARCH.get("name")`  
**Search format** | `query` string | `messages` array or `query` string  
**Response format** | `data` array | `chunks` array  
  
## AI Search bindings

AI Search provides two new bindings:

**Instance binding** (`bindings.aiSearch()` in `cloudflare.config.ts`, `ai_search` in Wrangler) binds directly to a single instance. This is the simplest migration path from `env.AI.autorag()`.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		MY_SEARCH: bindings.aiSearch({
    			name: "my-instance",
    		}),
    	},
    },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "ai_search": [
        {
          "binding": "MY_SEARCH",
          "instance_name": "my-instance"
        }
      ]
    }
    
    
    [[ai_search]]
    binding = "MY_SEARCH"
    instance_name = "my-instance"

**Namespace binding** (`bindings.aiSearchNamespace()` in `cloudflare.config.ts`, `ai_search_namespaces` in Wrangler) gives you access to all instances within a namespace. Use this if you need dynamic instance management, cross-instance search, or the Items API.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		AI_SEARCH: bindings.aiSearchNamespace({
    			namespace: "default",
    		}),
    	},
    },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "ai_search_namespaces": [
        {
          "binding": "AI_SEARCH",
          "namespace": "default"
        }
      ]
    }
    
    
    [[ai_search_namespaces]]
    binding = "AI_SEARCH"
    namespace = "default"

For more details on the difference, refer to [Namespaces](https://developers.cloudflare.com/ai-search/concepts/namespaces/).

## Requirements

AI Search bindings require a compatibility date of `2026-03-27` or later.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Run `cf workers types` to generate TypeScript types for your bindings. If you install `@cloudflare/workers-types` directly, use version `4.20260304.0` or later.

Wrangler

The new bindings also require the following minimum package versions for TypeScript types and local development support:

Package | Minimum version  
---|---  
`@cloudflare/workers-types` | `4.20260304.0`  
`wrangler` | `4.68.1`  
  
## Step 1: Update Worker configuration

Existing instances are in the default namespace. For a simple upgrade path, use the instance binding. For the namespace binding, refer to AI Search bindings.

**Before:**

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		AI: bindings.ai(),
    	},
    },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "ai": {
        "binding": "AI"
      }
    }
    
    
    [ai]
    binding = "AI"

**After:**

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		MY_INSTANCE: bindings.aiSearch({
    			name: "my-instance",
    		}),
    	},
    },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      // Set this to today's date
      "compatibility_date": "2026-12-08",
      "ai_search": [
        {
          "binding": "MY_INSTANCE",
          "instance_name": "my-instance"
        }
      ]
    }
    
    
    # Set this to today's date
    compatibility_date = "2026-12-08"
    
    [[ai_search]]
    binding = "MY_INSTANCE"
    instance_name = "my-instance"

## Step 2: Update the type definition

Update the `Env` interface to use the new binding type.

**Before:**
    
    
    export interface Env {
    	AI: Ai;
    }

**After:**
    
    
    export interface Env {
    	MY_INSTANCE: AiSearchInstance;
    }

## Step 3: Update search calls

Replace `env.AI.autorag()` calls with the new binding.

**Before:**
    
    
    const result = await env.AI.autorag("my-instance").search({
    	query: "What is Cloudflare?",
    });

**After:**
    
    
    const result = await env.MY_INSTANCE.search({
    	messages: [{ role: "user", content: "What is Cloudflare?" }],
    });

## Step 4: Update response handling

The response shape changed from a `data` array to a `chunks` array.

### Field mapping

Old field | New field  
---|---  
`data[]` | `chunks[]`  
`data[].file_id` | `chunks[].id`  
`data[].filename` | `chunks[].item.key`  
`data[].score` | `chunks[].score`  
`data[].content[].text` | `chunks[].text`  
`data[].attributes.modified_date` | `chunks[].item.timestamp`  
  
## Streaming behavior changes

In the legacy binding, streaming with `env.AI.autorag().aiSearch({ stream: true })` only returned the streamed response without the retrieved chunks.

The new binding sends the retrieved chunks first as a `chunks` event, followed by the streamed response. This allows you to display source chunks immediately while streaming the generated response.

## Filter format changes

The new binding uses Vectorize-style metadata filtering. Filters are now passed inside `ai_search_options.retrieval.filters`.

Old format | New format  
---|---  
`eq` | `$eq` (or implicit)  
`ne` | `$ne`  
`gt` | `$gt`  
`gte` | `$gte`  
`lt` | `$lt`  
`lte` | `$lte`  
| `$in` (new)  
| `$nin` (new)  
  
### Examples

#### Simple filter

Filter by a single metadata field using implicit equality:

**Before:**
    
    
    const result = await env.AI.autorag("my-instance").search({
    	query: "What is Cloudflare?",
    	filters: {
    		type: "eq",
    		key: "folder",
    		value: "customer-a/",
    	},
    });

**After:**
    
    
    const result = await env.MY_INSTANCE.search({
    	messages: [{ role: "user", content: "What is Cloudflare?" }],
    	ai_search_options: {
    		retrieval: {
    			filters: { folder: "customer-a/" },
    		},
    	},
    });

#### Compound filter (AND)

Combine multiple conditions where all must match:

**Before:**
    
    
    const result = await env.AI.autorag("my-instance").search({
    	query: "What is Cloudflare?",
    	filters: {
    		type: "and",
    		filters: [
    			{ type: "eq", key: "folder", value: "customer-a/" },
    			{ type: "gte", key: "timestamp", value: "1735689600000" },
    		],
    	},
    });

**After:**
    
    
    const result = await env.MY_INSTANCE.search({
    	messages: [{ role: "user", content: "What is Cloudflare?" }],
    	ai_search_options: {
    		retrieval: {
    			filters: {
    				folder: "customer-a/",
    				timestamp: { $gte: 1735689600000 },
    			},
    		},
    	},
    });

## Backwards compatibility

The `env.AI.autorag()` binding will continue to work indefinitely. You do not need to migrate immediately.

For the legacy API reference, refer to [Workers binding (legacy)](https://developers.cloudflare.com/ai-search/api/migration/workers-binding-legacy/).

[PreviousREST API](https://developers.cloudflare.com/ai-search/api/items/rest-api/)[NextREST API migration](https://developers.cloudflare.com/ai-search/api/migration/rest-api/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/api/migration/workers-binding.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
