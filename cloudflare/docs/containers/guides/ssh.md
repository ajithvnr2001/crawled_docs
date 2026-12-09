---
url: https://developers.cloudflare.com/containers/guides/ssh/
title: SSH \u00b7 Cloudflare Containers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:13.705507+00:00
---

# SSH · Cloudflare Containers docs

> Source: https://developers.cloudflare.com/containers/guides/ssh/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Containers](https://developers.cloudflare.com/containers/)
  3. /Guides
  4. /SSH



# SSH

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewOpen a shellTurn off SSHConnect with OpenSSHProcess visibility

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Anyone with write access to a Container can open a shell in it with [`cf containers ssh`](https://developers.cloudflare.com/workers/wrangler/commands/containers/#cf-containers-ssh) in the [Cloudflare CLI](https://developers.cloudflare.com/cf/).

Containers do not expose a public port for the shell or SSH. The only way to connect is through the Cloudflare CLI, which authenticates against your Cloudflare account.

Wrangler

Anyone with write access to a Container can open a shell in it with [`wrangler containers ssh`](https://developers.cloudflare.com/workers/wrangler/commands/containers/#containers-ssh).

Containers do not expose a public port for the shell or SSH. The only way to connect is through Wrangler, which authenticates against your Cloudflare account.

## Open a shell

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Containers that use the [`durable_object` scheduling policy](https://developers.cloudflare.com/containers/configuration/scheduling-policy/) (`schedulingPolicy: "durable-object"` in `cloudflare.config.ts`) do not need SSH keys or a local OpenSSH install. For Containers in a [jurisdiction](https://developers.cloudflare.com/containers/concepts/placement/) and for Containers that use the `default` scheduling policy, `cf containers ssh` connects with your local OpenSSH client. This connection needs SSH keys. Refer to Connect with OpenSSH.

Find the instance ID for your Container by running [`cf containers applications instances list --application-id <APPLICATION_ID>`](https://developers.cloudflare.com/workers/wrangler/commands/containers/#cf-containers-applications-instances-list) (find the application ID with `cf containers applications list`) or in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/workers/containers). The instance must be running. `cf` does not start a stopped Container. An open shell does not keep a Container alive.

To open the default shell, run:
    
    
    cf containers ssh <INSTANCE_ID>

To run a command instead of the default shell, pass it after `--`:
    
    
    cf containers ssh <INSTANCE_ID> -- ls -al

`cf` runs the command directly, not through a shell. To use shell syntax, such as pipes, run `sh -c`:
    
    
    cf containers ssh <INSTANCE_ID> -- sh -c 'ls / | head'

`cf` allocates a terminal when its standard input and standard output are terminals. Pass `--tty` to always allocate a terminal, or `--no-tty` to never allocate one. `cf` exits with the exit code of the remote command.

If standard input and standard output are both redirected and you do not pass a command, `cf` acts as an OpenSSH proxy. To run a shell with redirected streams, pass a command after `--`, or pass `--tty`.

You can pipe data to the command. For example, to copy a file into the Container:
    
    
    cat config.json | cf containers ssh <INSTANCE_ID> -- sh -c 'cat > /tmp/config.json'

Wrangler

Containers that use the [`durable_object` scheduling policy](https://developers.cloudflare.com/containers/configuration/scheduling-policy/) do not need SSH keys or a local OpenSSH install. For Containers in a [jurisdiction](https://developers.cloudflare.com/containers/concepts/placement/) and for Containers that use the `default` scheduling policy, `wrangler containers ssh` connects with your local OpenSSH client. This connection needs SSH keys. Refer to Connect with OpenSSH.

Find the instance ID for your Container by running [`wrangler containers instances`](https://developers.cloudflare.com/workers/wrangler/commands/containers/#containers-instances) or in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/workers/containers). The instance must be running. Wrangler does not start a stopped Container. An open shell does not keep a Container alive.

To open the default shell, run:
    
    
    wrangler containers ssh <INSTANCE_ID>

To run a command instead of the default shell, pass it after `--`:
    
    
    wrangler containers ssh <INSTANCE_ID> -- ls -al

Wrangler runs the command directly, not through a shell. To use shell syntax, such as pipes, run `sh -c`:
    
    
    wrangler containers ssh <INSTANCE_ID> -- sh -c 'ls / | head'

Wrangler allocates a terminal when its standard input and standard output are terminals. Pass `--tty` to always allocate a terminal, or `--no-tty` to never allocate one. Wrangler exits with the exit code of the remote command.

If standard input and standard output are both redirected and you do not pass a command, Wrangler acts as an OpenSSH proxy. To run a shell with redirected streams, pass a command after `--`, or pass `--tty`.

You can pipe data to the command. For example, to copy a file into the Container:
    
    
    cat config.json | wrangler containers ssh <INSTANCE_ID> -- sh -c 'cat > /tmp/config.json'

## Turn off SSH

The `ssh.enabled` property in your [Container configuration](https://developers.cloudflare.com/containers/configuration/wrangler/) controls all access through `cf containers ssh` and `wrangler containers ssh`. It defaults to `true`. Set it to `false` to turn off shell and SSH access:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const myContainer = defineContainer({
    name: "my-container",
    schedulingPolicy: "durable-object",
    ssh: {
    	enabled: false,
    },
    });
    
    export default defineConfig({
    worker: {
    	name: "my-container-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-09",
    	exports: {
    		MyContainer: exports.durableObject({
    			storage: "sqlite",
    			container: myContainer,
    		}),
    	},
    },
    containers: [myContainer],
    });

Wrangler
    
    
    {
    	"containers": [
    		{
    			// other options here...
    			"ssh": {
    				"enabled": false
    			}
    		}
    	]
    }
    
    
    [[containers]]
    [containers.ssh]
    enabled = false

## Connect with OpenSSH

`cf containers ssh` and `wrangler containers ssh` connect with your local OpenSSH client to Containers in a jurisdiction and to Containers that use the `default` scheduling policy.

To use OpenSSH with other Containers, use `cf containers ssh` or `wrangler containers ssh` as an OpenSSH `ProxyCommand`. You need this connection for:

  * Port forwarding
  * SFTP and other tools that use the SSH protocol, such as VS Code Remote-SSH



SFTP also needs an SFTP server in the Container image, such as the `openssh-sftp-server` package on Debian.

The OpenSSH connection needs an `ssh-ed25519` public key in `authorizedKeys` (`authorized_keys` in Wrangler) in your Container configuration. Only the `ssh-ed25519` key type is supported. The following example shows a basic configuration:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const myContainer = defineContainer({
    name: "my-container",
    image: { dockerfile: "./Dockerfile" },
    authorizedKeys: [
    	{
    		name: "<NAME>",
    		publicKey: "<YOUR_PUBLIC_KEY_HERE>",
    	},
    ],
    });
    
    export default defineConfig({
    worker: {
    	name: "my-container-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-09",
    	exports: {
    		MyContainer: exports.durableObject({
    			storage: "sqlite",
    			container: myContainer,
    		}),
    	},
    },
    containers: [myContainer],
    });

Wrangler
    
    
    {
    	"containers": [
    		{
    			// other options here...
    			"authorized_keys": [
    				{
    					"name": "<NAME>",
    					"public_key": "<YOUR_PUBLIC_KEY_HERE>"
    				}
    			]
    		}
    	]
    }
    
    
    [[containers]]
    [[containers.authorized_keys]]
    name = "<NAME>"
    public_key = "<YOUR_PUBLIC_KEY_HERE>"

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

For more information on Container options in `cloudflare.config.ts`, refer to [Attach a Container](https://developers.cloudflare.com/cf/projects/cloudflare-config/#attach-a-container).

Once the key is configured and the Container is running, connect with:
    
    
    ssh -o ProxyCommand="cf containers ssh %h" cloudchamber@<INSTANCE_ID>

`cf` pipes standard input and output to the SSH server in the running Container. You can also pass `--stdio` to force this mode. Add other OpenSSH options as usual. For example, to forward local port `8080` to port `8080` in the Container:
    
    
    ssh -o ProxyCommand="cf containers ssh %h" -L 8080:localhost:8080 cloudchamber@<INSTANCE_ID>

Wrangler

For more information on configuring SSH, refer to [SSH configuration](https://developers.cloudflare.com/workers/wrangler/configuration/#ssh).

Once the key is configured and the Container is running, connect with:
    
    
    ssh -o ProxyCommand="wrangler containers ssh %h" cloudchamber@<INSTANCE_ID>

Wrangler pipes standard input and output to the SSH server in the running Container. You can also pass `--stdio` to force this mode. Add other OpenSSH options as usual. For example, to forward local port `8080` to port `8080` in the Container:
    
    
    ssh -o ProxyCommand="wrangler containers ssh %h" -L 8080:localhost:8080 cloudchamber@<INSTANCE_ID>

## Process visibility

Without the [`containers_pid_namespace`](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#use-an-isolated-pid-namespace-for-containers) compatibility flag, all processes inside the VM are visible when you connect to your Container. This flag is turned on by default for Workers with a [compatibility date](https://developers.cloudflare.com/workers/configuration/compatibility-dates/) of `2026-04-01` or later.

[PreviousImage Management](https://developers.cloudflare.com/containers/guides/image-management/)[NextUse snapshots](https://developers.cloudflare.com/containers/guides/snapshots/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/containers/guides/ssh.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
