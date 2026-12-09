---
url: https://developers.cloudflare.com/containers/configuration/scheduling-policy/
title: Scheduling Policies \u00b7 Cloudflare Containers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:14.157588+00:00
---

# Scheduling Policies · Cloudflare Containers docs

> Source: https://developers.cloudflare.com/containers/configuration/scheduling-policy/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Containers](https://developers.cloudflare.com/containers/)
  3. /Configuration
  4. /Scheduling Policies



# Scheduling Policies

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewUse the default scheduling policyUse the Durable Object scheduling policy Use the Cloudflare-managed image Configure named images Choose an instance size at runtime Start from an image or snapshot Manage updates from application code Configure SSHRelated resources

A scheduling policy determines where you configure a Container image and [instance size](https://developers.cloudflare.com/containers/platform/limits/#instance-types). It also determines how image updates and [rollouts](https://developers.cloudflare.com/containers/configuration/rollouts/) apply. Choose the policy when you create the Container application.

Default scheduling is deprecated

The `default` scheduling policy is deprecated. This includes applications that omit `scheduling_policy` (or `schedulingPolicy` in `cloudflare.config.ts`), which selects `default` automatically.

Migrate to the `durable_object` scheduling policy. Existing applications require code changes and a replacement application. Changing the setting alone does not migrate them. Refer to [Migrate to the Durable Object scheduling policy](https://developers.cloudflare.com/containers/guides/migrate-to-durable-object-scheduling-policy/).

Policy | Configure image and instance size | Image updates | Best for  
---|---|---|---  
`default` | In Worker configuration (`cloudflare.config.ts` or Wrangler) | Cloudflare applies application-wide configuration changes with [rollouts](https://developers.cloudflare.com/containers/configuration/rollouts/) | Services whose instances use the same image and instance size  
`durable_object` (beta) | In Durable Object code when calling `ctx.container.start()` | Application code selects an image each time it starts an instance | Sandboxes, agent environments, and other workloads that need per-instance configuration  
  
Note

The `durable_object` scheduling policy is in public beta. In `cloudflare.config.ts`, set `schedulingPolicy: "durable-object"`.

One configuration file can contain applications with both policies. This lets a Worker use centrally managed service Containers alongside Durable Object-managed sandboxes.

The scheduling policy is immutable. To use a different policy, create a new Container application. Deleting an application also deletes its Container instances, so switching policies means replacing every running instance. To move an existing application, refer to [Migrate to the Durable Object scheduling policy](https://developers.cloudflare.com/containers/guides/migrate-to-durable-object-scheduling-policy/).

## Use the default scheduling policy

With the `default` policy, Worker configuration defines one application-wide image, one [instance type](https://developers.cloudflare.com/containers/platform/limits/#instance-types), and settings such as maximum instances. Omitting `scheduling_policy` (or `schedulingPolicy` in `cloudflare.config.ts`) selects `default`.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const apiContainer = defineContainer({
      name: "api-container",
      schedulingPolicy: "default",
      image: { dockerfile: "./api/Dockerfile" },
      instanceType: "standard-1",
      maxInstances: 5,
    });
    
    export default defineConfig({
      worker: {
      	name: "api-worker",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-09",
      	exports: {
      		ApiContainer: exports.durableObject({
      			storage: "sqlite",
      			container: apiContainer,
      		}),
      	},
      },
      containers: [apiContainer],
    });

Wrangler
    
    
    {
    	"containers": [
    		{
    			"class_name": "ApiContainer",
    			"scheduling_policy": "default",
    			"image": "./api/Dockerfile",
    			"instance_type": "standard-1",
    			"max_instances": 5,
    		},
    	],
    }
    
    
    [[containers]]
    class_name = "ApiContainer"
    scheduling_policy = "default"
    image = "./api/Dockerfile"
    instance_type = "standard-1"
    max_instances = 5

When you change the image or instance type and deploy, Cloudflare rolls out that change across the application. Refer to [Rollouts](https://developers.cloudflare.com/containers/configuration/rollouts/).

## Use the Durable Object scheduling policy

The `durable_object` policy (`schedulingPolicy: "durable-object"` in `cloudflare.config.ts`) moves per-instance decisions into your Durable Object. Your configuration associates the Container application with the Durable Object class, and your code supplies a startup image or snapshot and an optional instance size to `ctx.container.start()`.

Configure the policy. To use custom images, add the images that the Durable Object can start:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const agentComputer = defineContainer({
      name: "agent-computer",
      schedulingPolicy: "durable-object",
      images: {
      	base: {
      		dockerfile: "./container/Dockerfile",
      	},
      },
    });
    
    export default defineConfig({
      worker: {
      	name: "agent-computer",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-09",
      	exports: {
      		AgentComputer: exports.durableObject({
      			storage: "sqlite",
      			container: agentComputer,
      		}),
      	},
      },
      containers: [agentComputer],
    });

Wrangler
    
    
    {
    	"name": "agent-computer",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-09",
    	"containers": [
    		{
    			"class_name": "AgentComputer",
    			"scheduling_policy": "durable_object",
    			"images": {
    				"base": {
    					"dockerfile": "./container/Dockerfile",
    				},
    			},
    		},
    	],
    	"durable_objects": {
    		"bindings": [
    			{
    				"name": "AGENT_COMPUTER",
    				"class_name": "AgentComputer",
    			},
    		],
    	},
    	"exports": {
    		"AgentComputer": {
    			"type": "durable-object",
    			"storage": "sqlite",
    		},
    	},
    }
    
    
    name = "agent-computer"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-09"
    
    [[containers]]
    class_name = "AgentComputer"
    scheduling_policy = "durable_object"
    
    [containers.images.base]
    dockerfile = "./container/Dockerfile"
    
    [[durable_objects.bindings]]
    name = "AGENT_COMPUTER"
    class_name = "AgentComputer"
    
    [exports.AgentComputer]
    type = "durable-object"
    storage = "sqlite"

On deploy, `cf` or Wrangler builds or resolves each named image, prepares it for the Containers runtime, and exposes its digest-pinned reference on `ctx.container.images`. Select an image and instance size when the Durable Object starts its Container:

src/index.jsjs
    
    
    import { DurableObject } from "cloudflare:workers";
    
    export class AgentComputer extends DurableObject {
    	startContainer() {
    		if (this.ctx.container.running) {
    			return;
    		}
    
    		this.ctx.container.start({
    			image: this.ctx.container.images.base,
    			instance: "standard-2",
    			enableInternet: false,
    		});
    	}
    }

src/index.tsts
    
    
    import { DurableObject } from "cloudflare:workers";
    
    export class AgentComputer extends DurableObject {
    	startContainer() {
    		if (this.ctx.container.running) {
    			return;
    		}
    
    		this.ctx.container.start({
    			image: this.ctx.container.images.base,
    			instance: "standard-2",
    			enableInternet: false,
    		});
    	}
    }

`ctx.container.start()` initiates startup and returns before the Container is ready to accept requests. [`exec()`](https://developers.cloudflare.com/containers/api/durable-object-container/#exec) waits for container startup, but does not check whether your application is ready. Add an application-specific readiness check before sending traffic to the application.

The `durable_object` policy does not support `max_instances`. Running instances count toward your [account limits](https://developers.cloudflare.com/containers/platform/limits/#account-limits).

### Use the Cloudflare-managed image

If you do not need a custom image, start the [`cloudflare/debian-trixie` Cloudflare-managed image](https://developers.cloudflare.com/containers/guides/image-management/#use-the-cloudflare-managed-image) directly without adding a named image to your configuration. It includes Node.js 24.20.0 on Debian Trixie slim:

src/index.jsjs
    
    
    this.ctx.container.start({
    	image: "cloudflare/debian-trixie",
    	instance: "standard-2",
    	enableInternet: false,
    });

src/index.tsts
    
    
    this.ctx.container.start({
    	image: "cloudflare/debian-trixie",
    	instance: "standard-2",
    	enableInternet: false,
    });

### Configure named images

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Each key under `images` in `defineContainer()` becomes a property on `ctx.container.images`. For example, `images.base` is available to the Durable Object as `ctx.container.images.base`. Each value must specify exactly one image source. Use `dockerfile` for a path to a Dockerfile. When you run `cf deploy`, `cf` builds and uploads that image. You can also set `buildContext` and `buildVars` for that image.

Use `reference` for a digest-pinned image in the Cloudflare managed registry. Use the form `registry.cloudflare.com/<ACCOUNT_ID>/<REPOSITORY>@sha256:<DIGEST>`. Direct references to Docker Hub, Amazon ECR, or Google Artifact Registry are not supported. To use an image from another registry, [push it to the Cloudflare managed registry](https://developers.cloudflare.com/containers/guides/image-management/#use-an-external-image) first.

Wrangler

Each key under `containers[].images` in your Wrangler configuration becomes a property on `ctx.container.images`. For example, `containers[].images.base` is available to the Durable Object as `ctx.container.images.base`. Each value must specify exactly one image source. Use `dockerfile` for a path to a Dockerfile. When you run `wrangler deploy`, Wrangler builds and uploads that image. You can also set `build_context` and `build_vars` for that image.

Use `image` for a digest-pinned image in the Cloudflare managed registry. Use the form `registry.cloudflare.com/<ACCOUNT_ID>/<REPOSITORY>@sha256:<DIGEST>`. Direct references to Docker Hub, Amazon ECR, or Google Artifact Registry are not supported. To use an image from another registry, [push it to the Cloudflare managed registry](https://developers.cloudflare.com/containers/guides/image-management/#use-an-external-image) first.

A configuration can contain up to 100 named images. An image name must contain between 1 and 128 characters.

The image map is uploaded with the Worker version. Updating the map does not restart or replace running Container instances. Your application selects an image from the map when it starts an instance. During a [gradual deployment](https://developers.cloudflare.com/workers/versions-and-deployments/gradual-deployments/), `ctx.container.images` reflects the image map of the Worker version that runs the Durable Object, so different Durable Objects can start different images until the deployment completes.

### Choose an instance size at runtime

Set `instance` in `ctx.container.start()` to one of the following [named instance types](https://developers.cloudflare.com/containers/platform/limits/#instance-types):

  * `lite`
  * `basic`
  * `standard-1`
  * `standard-2`
  * `standard-3`
  * `standard-4`



The runtime does not accept the legacy `dev` and `standard` aliases.

If you omit `instance`, the Container uses `lite`. You can also supply a custom instance object that meets the [custom instance type constraints](https://developers.cloudflare.com/containers/platform/limits/#custom-instance-types):

src/index.jsjs
    
    
    this.ctx.container.start({
    	image: this.ctx.container.images.base,
    	enableInternet: false,
    	instance: {
    		vcpu: 1,
    		memoryMib: 4096,
    		diskMb: 8000,
    	},
    });

src/index.tsts
    
    
    this.ctx.container.start({
    	image: this.ctx.container.images.base,
    	enableInternet: false,
    	instance: {
    		vcpu: 1,
    		memoryMib: 4096,
    		diskMb: 8000,
    	},
    });

The runtime and `cloudflare.config.ts` (`instanceType`) both use camel case (`memoryMib` and `diskMb`). Wrangler's application-level `instance_type` object uses snake case (`memory_mib` and `disk_mb`) and only applies to the `default` policy.

### Start from an image or snapshot

For a new filesystem, pass `image` to `ctx.container.start()`. To restore a full filesystem snapshot, pass `containerSnapshot` instead. `image` and `containerSnapshot` are mutually exclusive because a snapshot already identifies the filesystem to restore.

Snapshots are only supported with the `durable_object` policy. A snapshot is tied to the image it was created from. After you update an image, create new snapshots from Containers running that image.

Refer to [Snapshots](https://developers.cloudflare.com/containers/guides/snapshots/) for the complete save and restore flow.

### Manage updates from application code

Container instances that use the `durable_object` policy do not participate in application-wide image rollouts. A running instance continues to use its startup image. Your application decides when to stop that instance and start it with another configured image. For an example that compares the running image with the configured image, refer to [Roll out a named image update](https://developers.cloudflare.com/containers/guides/image-management/#roll-out-a-named-image-update).

### Configure SSH

You can open a shell in instances that use the `durable_object` policy with `cf containers ssh` or `wrangler containers ssh`, without SSH keys. Instances in a jurisdiction need SSH keys. The policy also supports the `ssh` and `authorizedKeys` (`authorized_keys` in Wrangler) fields. Refer to [SSH](https://developers.cloudflare.com/containers/guides/ssh/).

## Related resources

  * [Durable Object Container API](https://developers.cloudflare.com/containers/api/durable-object-container/)
  * [Lifecycle of a Container](https://developers.cloudflare.com/containers/concepts/architecture/)
  * [Image Management](https://developers.cloudflare.com/containers/guides/image-management/)
  * [Programmatic configuration (`cloudflare.config.ts`)](https://developers.cloudflare.com/cf/projects/cloudflare-config/#attach-a-container)
  * [Wrangler Containers configuration](https://developers.cloudflare.com/workers/wrangler/configuration/#containers)



[PreviousConfigure Containers](https://developers.cloudflare.com/containers/configuration/wrangler/)[NextConnect to Workers and Bindings](https://developers.cloudflare.com/containers/configuration/workers-connections/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/containers/configuration/scheduling-policy.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
