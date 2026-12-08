---
url: https://developers.cloudflare.com/sandbox/sdk/configuration/environment-variables/
title: Environment variables (Sandbox SDK 0.x) \u00b7 Cloudflare Sandboxes docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:52.462368+00:00
---

# Environment variables (Sandbox SDK 0.x) · Cloudflare Sandboxes docs

> Source: https://developers.cloudflare.com/sandbox/sdk/configuration/environment-variables/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Sandboxes](https://developers.cloudflare.com/sandbox/)
  3. /…

[Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/)

  4. /[Configuration](https://developers.cloudflare.com/sandbox/sdk/configuration/)
  5. /Environment variables



# Environment variables

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSDK configuration variables SANDBOX_TRANSPORT COMMAND_TIMEOUT_MSThree ways to set environment variables 1\. Sandbox-level with setEnvVars() 2\. Per-command with exec() options 3\. Session-level with createSession()Unsetting environment variables Use cases for unsettingCommon patterns Pass Worker secrets to sandbox Combine default and specific variables Multiple isolated sessions Configure transport mode Bucket mounting credentialsEnvironment variable precedenceRelated resources

Note

This page documents Sandbox SDK 0.x for existing applications. For new applications, refer to [Sandboxes](https://developers.cloudflare.com/sandbox/). To move an existing application to `@cloudflare/sandbox` 1.0, refer to [Migrate from Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/migrate/).

Pass configuration, secrets, and runtime settings to your sandboxes using environment variables.

## SDK configuration variables

These environment variables configure how the Sandbox SDK behaves. Set these as Worker variables in your Worker configuration. The SDK reads them from the Worker's environment bindings.

### SANDBOX_TRANSPORT

**Type** | `"http"` | `"websocket"` | `"rpc"`  
---|---  
**Default** | `"http"`  
  
Controls the transport protocol for SDK-to-container communication. RPC transport multiplexes all operations over a single persistent connection, avoiding [subrequest limits](https://developers.cloudflare.com/workers/platform/limits/#subrequests) when performing many SDK operations per request.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "my-sandbox-worker",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-08",
      	env: {
      		SANDBOX_TRANSPORT: bindings.text("rpc"),
      	},
      },
    });

Wrangler
    
    
    {
    	"vars": {
    		"SANDBOX_TRANSPORT": "rpc"
    	}
    }
    
    
    [vars]
    SANDBOX_TRANSPORT = "rpc"

For a complete guide including valid transport modes, performance considerations, and migration instructions, refer to [Transport modes](https://developers.cloudflare.com/sandbox/sdk/configuration/transport/).

### COMMAND_TIMEOUT_MS

**Type** | `number` (milliseconds)  
---|---  
**Default** | None (no timeout)  
  
Sets a global default timeout for every `exec()` call. When set, any command that exceeds this duration raises an error on the caller side and closes the connection.

Per-command `timeout` on `exec()` and session-level `commandTimeoutMs` on [`createSession()`](https://developers.cloudflare.com/sandbox/sdk/api/sessions/#createsession) both override this value. For more details on timeout precedence, refer to [Execute commands - Timeouts](https://developers.cloudflare.com/sandbox/sdk/guides/execute-commands/#timeouts).

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "my-sandbox-worker",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-08",
      	env: {
      		COMMAND_TIMEOUT_MS: bindings.text("30000"),
      	},
      },
    });

Wrangler
    
    
    {
    	"vars": {
    		"COMMAND_TIMEOUT_MS": "30000"
    	}
    }
    
    
    [vars]
    COMMAND_TIMEOUT_MS = "30000"

Note

A timeout does not kill the underlying process. It only terminates the connection to the caller. The process continues running until the session is deleted or the sandbox is destroyed.

## Three ways to set environment variables

The Sandbox SDK provides three methods for setting environment variables, each suited for different use cases:

### 1\. Sandbox-level with setEnvVars()

Set environment variables globally for all commands in the sandbox:
    
    
    const sandbox = getSandbox(env.Sandbox, "my-sandbox");
    
    // Set once, available for all subsequent commands
    await sandbox.setEnvVars({
    	DATABASE_URL: env.DATABASE_URL,
    	API_KEY: env.API_KEY,
    });
    
    await sandbox.exec("python migrate.py"); // Has DATABASE_URL and API_KEY
    await sandbox.exec("python seed.py"); // Has DATABASE_URL and API_KEY
    
    // Unset variables by passing undefined
    await sandbox.setEnvVars({
    	API_KEY: "new-key", // Updates API_KEY
    	OLD_SECRET: undefined, // Unsets OLD_SECRET
    });

**Use when:** You need the same environment variables for multiple commands.

**Unsetting variables** : Pass `undefined` or `null` to unset environment variables:
    
    
    await sandbox.setEnvVars({
    	API_KEY: 'new-key',     // Sets API_KEY
    	OLD_SECRET: undefined,  // Unsets OLD_SECRET
    	DEBUG_MODE: null        // Unsets DEBUG_MODE
    });

### 2\. Per-command with exec() options

Pass environment variables for a specific command:
    
    
    await sandbox.exec("node app.js", {
    	env: {
    		NODE_ENV: "production",
    		PORT: "3000",
    	},
    });
    
    // Also works with startProcess()
    await sandbox.startProcess("python server.py", {
    	env: {
    		DATABASE_URL: env.DATABASE_URL,
    	},
    });

**Use when:** You need different environment variables for different commands, or want to override sandbox-level variables.

Note

Per-command environment variables with `undefined` values are skipped (treated as "not configured"), unlike `setEnvVars()` where `undefined` explicitly unsets a variable.

### 3\. Session-level with createSession()

Create an isolated session with its own environment variables:
    
    
    const session = await sandbox.createSession({
    	env: {
    		DATABASE_URL: env.DATABASE_URL,
    		SECRET_KEY: env.SECRET_KEY,
    	},
    });
    
    // All commands in this session have these vars
    await session.exec("python migrate.py");
    await session.exec("python seed.py");

**Use when:** You need isolated execution contexts with different environment variables running concurrently.

## Unsetting environment variables

The Sandbox SDK supports unsetting environment variables by passing `undefined` or `null` values. This enables idiomatic JavaScript patterns for managing configuration:
    
    
    await sandbox.setEnvVars({
    	// Set new values
    	API_KEY: 'new-key',
    	DATABASE_URL: env.DATABASE_URL,
    
    	// Unset variables (removes them from the environment)
    	OLD_API_KEY: undefined,
    	TEMP_TOKEN: null
    });

**Before this change** : Passing `undefined` values would throw a runtime error.

**After this change** : `undefined` and `null` values run `unset VARIABLE_NAME` in the shell.

### Use cases for unsetting

**Remove sensitive data after use:**
    
    
    // Use a temporary token
    await sandbox.setEnvVars({ TEMP_TOKEN: 'abc123' });
    await sandbox.exec('curl -H "Authorization: $TEMP_TOKEN" api.example.com');
    
    // Clean up the token
    await sandbox.setEnvVars({ TEMP_TOKEN: undefined });

**Conditional environment setup:**
    
    
    await sandbox.setEnvVars({
    	API_KEY: env.API_KEY,
    	DEBUG_MODE: env.NODE_ENV === 'development' ? 'true' : undefined,
    	PROFILING: env.ENABLE_PROFILING ? 'true' : undefined
    });

**Reset to system defaults:**
    
    
    // Unset to fall back to container's default NODE_ENV
    await sandbox.setEnvVars({ NODE_ENV: undefined });

## Common patterns

### Pass Worker secrets to sandbox

Securely pass secrets from your Worker to the sandbox. First, configure the secrets:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Declare `OPENAI_API_KEY: bindings.secret()` and `DATABASE_URL: bindings.secret()` under `worker.env` in `cloudflare.config.ts`, put both values in an uncommitted JSON or `.env` file, and upload them when deploying with [`cf deploy --secrets-file`](https://developers.cloudflare.com/cf/projects/#deploy):
    
    
    cf deploy --secrets-file <SECRETS_FILE>

Wrangler

npmyarnpnpm
    
    
    npx wrangler secret put OPENAI_API_KEY
    
    
    yarn wrangler secret put OPENAI_API_KEY
    
    
    pnpm wrangler secret put OPENAI_API_KEY

npmyarnpnpm
    
    
    npx wrangler secret put DATABASE_URL
    
    
    yarn wrangler secret put DATABASE_URL
    
    
    pnpm wrangler secret put DATABASE_URL

Then pass them to your sandbox:
    
    
    import { getSandbox } from "@cloudflare/sandbox";
    export { Sandbox } from "@cloudflare/sandbox";
    
    interface Env {
    	Sandbox: DurableObjectNamespace<Sandbox>;
    	OPENAI_API_KEY: string;
    	DATABASE_URL: string;
    }
    
    export default {
    	async fetch(request: Request, env: Env): Promise<Response> {
    		const sandbox = getSandbox(env.Sandbox, "user-sandbox");
    
    		// Option 1: Set globally for all commands
    		await sandbox.setEnvVars({
    			OPENAI_API_KEY: env.OPENAI_API_KEY,
    			DATABASE_URL: env.DATABASE_URL,
    		});
    		await sandbox.exec("python analyze.py");
    
    		// Option 2: Pass per-command
    		await sandbox.exec("python analyze.py", {
    			env: {
    				OPENAI_API_KEY: env.OPENAI_API_KEY,
    			},
    		});
    
    		return Response.json({ success: true });
    	},
    };

### Combine default and specific variables
    
    
    const defaults = { NODE_ENV: "production", LOG_LEVEL: "info" };
    
    await sandbox.exec("npm start", {
    	env: { ...defaults, PORT: "3000", API_KEY: env.API_KEY },
    });

### Multiple isolated sessions

Run different tasks with different environment variables concurrently:
    
    
    // Production database session
    const prodSession = await sandbox.createSession({
    	env: { DATABASE_URL: env.PROD_DATABASE_URL },
    });
    
    // Staging database session
    const stagingSession = await sandbox.createSession({
    	env: { DATABASE_URL: env.STAGING_DATABASE_URL },
    });
    
    // Run migrations on both concurrently
    await Promise.all([
    	prodSession.exec("python migrate.py"),
    	stagingSession.exec("python migrate.py"),
    ]);

### Configure transport mode

Set `SANDBOX_TRANSPORT` in your Worker's `vars` to switch between HTTP, WebSocket, and RPC transport. For details on when and how to configure each transport, refer to [Transport modes](https://developers.cloudflare.com/sandbox/sdk/configuration/transport/).

### Bucket mounting credentials

When mounting S3-compatible object storage, the SDK uses **s3fs-fuse** under the hood, which requires AWS-style credentials. For R2, generate API tokens from the Cloudflare dashboard and provide them using AWS environment variable names:

**Get R2 API tokens:**

  1. Go to [**R2** > **Overview** ↗︎](https://dash.cloudflare.com/?to=/:account/r2) in the Cloudflare dashboard
  2. Select **Manage R2 API Tokens**
  3. Create a token with **Object Read & Write** permissions
  4. Copy the **Access Key ID** and **Secret Access Key**



**Set credentials as Worker secrets:**

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Declare `AWS_ACCESS_KEY_ID: bindings.secret()` and `AWS_SECRET_ACCESS_KEY: bindings.secret()` under `worker.env` in `cloudflare.config.ts`, put your R2 API token credentials in an uncommitted JSON or `.env` file, and upload them when deploying with [`cf deploy --secrets-file`](https://developers.cloudflare.com/cf/projects/#deploy):
    
    
    cf deploy --secrets-file <SECRETS_FILE>

Wrangler

npmyarnpnpm
    
    
    npx wrangler secret put AWS_ACCESS_KEY_ID
    
    
    yarn wrangler secret put AWS_ACCESS_KEY_ID
    
    
    pnpm wrangler secret put AWS_ACCESS_KEY_ID

npmyarnpnpm
    
    
    npx wrangler secret put AWS_SECRET_ACCESS_KEY
    
    
    yarn wrangler secret put AWS_SECRET_ACCESS_KEY
    
    
    pnpm wrangler secret put AWS_SECRET_ACCESS_KEY

**Mount buckets with automatic credential detection:**
    
    
    import { getSandbox } from "@cloudflare/sandbox";
    export { Sandbox } from "@cloudflare/sandbox";
    
    interface Env {
    	Sandbox: DurableObjectNamespace<Sandbox>;
    	AWS_ACCESS_KEY_ID: string;
    	AWS_SECRET_ACCESS_KEY: string;
    }
    
    export default {
    	async fetch(request: Request, env: Env): Promise<Response> {
    		const sandbox = getSandbox(env.Sandbox, "data-processor");
    
    		// Credentials automatically detected from environment
    		await sandbox.mountBucket("my-r2-bucket", "/data", {
    			endpoint: "https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com",
    		});
    
    		// Access mounted bucket using standard file operations
    		await sandbox.exec("python", { args: ["process.py", "/data/input.csv"] });
    
    		return Response.json({ success: true });
    	},
    };

The SDK automatically detects `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` from your Worker's environment when you call `mountBucket()` without explicit credentials.

**Pass credentials explicitly** (if using custom secret names):
    
    
    await sandbox.mountBucket("my-r2-bucket", "/data", {
    	endpoint: "https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com",
    	credentials: {
    		accessKeyId: env.R2_ACCESS_KEY_ID,
    		secretAccessKey: env.R2_SECRET_ACCESS_KEY,
    	},
    });

AWS nomenclature for R2

The SDK uses AWS-style credential names (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) because bucket mounting is powered by **s3fs-fuse** , which expects S3-compatible credentials. R2's API tokens work with this format since R2 implements the S3 API.

See [Mount buckets guide](https://developers.cloudflare.com/sandbox/sdk/guides/mount-buckets/) for complete bucket mounting documentation.

## Environment variable precedence

When the same variable is set at multiple levels, the most specific level takes precedence:

  1. **Command-level** (highest) - Passed to `exec()` or `startProcess()` options
  2. **Sandbox or session-level** \- Set with `setEnvVars()`
  3. **Container default** \- Built into the Docker image with `ENV`
  4. **System default** (lowest) - Operating system defaults



Example:
    
    
    // In Dockerfile: ENV NODE_ENV=development
    
    // Sandbox-level
    await sandbox.setEnvVars({ NODE_ENV: "staging" });
    
    // Command-level overrides all
    await sandbox.exec("node app.js", {
    	env: { NODE_ENV: "production" }, // This wins
    });

## Related resources

  * [Transport modes](https://developers.cloudflare.com/sandbox/sdk/configuration/transport/) \- Configure HTTP, WebSocket, and RPC transport
  * [Wrangler configuration](https://developers.cloudflare.com/sandbox/sdk/configuration/wrangler/) \- Setting Worker-level environment
  * [Secrets](https://developers.cloudflare.com/workers/configuration/secrets/) \- Managing sensitive data
  * [Sessions API](https://developers.cloudflare.com/sandbox/sdk/api/sessions/) \- Session-level environment variables
  * [Security model](https://developers.cloudflare.com/sandbox/sdk/concepts/security/) \- Understanding data isolation
  * [Handle outbound traffic](https://developers.cloudflare.com/sandbox/sdk/guides/outbound-traffic/) \- Keep credentials out of the sandbox entirely using outbound handlers



[PreviousDockerfile reference](https://developers.cloudflare.com/sandbox/sdk/configuration/dockerfile/)[NextSandbox options](https://developers.cloudflare.com/sandbox/sdk/configuration/sandbox-options/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/sandbox/sdk/configuration/environment-variables.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
