---
url: https://developers.cloudflare.com/sandbox/sdk/guides/mount-buckets/
title: Mount buckets (Sandbox SDK 0.x) \u00b7 Cloudflare Sandboxes docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:51.699705+00:00
---

# Mount buckets (Sandbox SDK 0.x) · Cloudflare Sandboxes docs

> Source: https://developers.cloudflare.com/sandbox/sdk/guides/mount-buckets/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Sandboxes](https://developers.cloudflare.com/sandbox/)
  3. /…

[Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/)

  4. /[How-to guides](https://developers.cloudflare.com/sandbox/sdk/guides/)
  5. /Mount buckets



# Mount buckets

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewProduction prerequisites for R2 binding mountsCredentials Automatic detection Explicit credentials Credential proxyMount bucket subdirectoriesLocal developmentOther providers Amazon S3 Google Cloud Storage Other S3-compatible providersTroubleshooting R2 binding not found error Credential-less R2 mount fails immediately Missing credentials error Mount failed error Path already mounted errorBest practicesRelated resources

Note

This page documents Sandbox SDK 0.x for existing applications. For new applications, refer to [Mount an R2 bucket](https://developers.cloudflare.com/sandbox/files/mount-an-r2-bucket/). To move an existing application to `@cloudflare/sandbox` 1.0, refer to [Migrate from Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/migrate/).

Mount S3-compatible object storage buckets as local filesystem paths. Access object storage using standard file operations. For Cloudflare R2 in production, you can also mount by Worker R2 binding name so credentials stay in the Worker runtime.

Mounting `/workspace`

Mounting a bucket at `/workspace` or a subpath under it can be confusing in app or project setups. In production, the mount overlays that path instead of merging with files already in the image or template. If you want `/workspace` itself to persist over time, [Backup and restore](https://developers.cloudflare.com/sandbox/sdk/guides/backup-restore/) is often a better fit.

S3-compatible providers

The SDK works with any S3-compatible object storage provider. Examples include Cloudflare R2, Amazon S3, Google Cloud Storage, Backblaze B2, MinIO, and [many others ↗︎](https://github.com/s3fs-fuse/s3fs-fuse/wiki/Non-Amazon-S3). The SDK automatically detects and optimizes for R2, S3, and GCS.

## Production prerequisites for R2 binding mounts

To mount an R2 bucket in production without passing credentials into the container, add an R2 binding and export `ContainerProxy` from your Worker entrypoint.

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
      		MY_BUCKET: bindings.r2({ name: "my-r2-bucket" }),
      	},
      },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "r2_buckets": [
        {
          "binding": "MY_BUCKET",
          "bucket_name": "my-r2-bucket"
        }
      ]
    }
    
    
    [[r2_buckets]]
    binding = "MY_BUCKET"
    bucket_name = "my-r2-bucket"
    
    
    import { ContainerProxy } from "@cloudflare/sandbox";
    
    export { ContainerProxy };
    
    
    import { ContainerProxy } from "@cloudflare/sandbox";
    
    export { ContainerProxy };

When you omit `endpoint`, the first argument to `mountBucket()` must be the Worker R2 binding name, such as `MY_BUCKET`.

## When to mount buckets

Mount S3-compatible buckets when you need:

  * **Persistent data** \- Data survives sandbox destruction
  * **Large datasets** \- Process data without downloading
  * **Shared storage** \- Multiple sandboxes access the same data
  * **Cost-effective persistence** \- Cheaper than keeping sandboxes alive



## Mount an R2 bucket
    
    
    import { getSandbox } from "@cloudflare/sandbox";
    
    const sandbox = getSandbox(env.Sandbox, "data-processor");
    
    // Mount R2 bucket by Worker binding name
    await sandbox.mountBucket("MY_BUCKET", "/data");
    
    // Access bucket with standard filesystem operations
    await sandbox.exec("ls", { args: ["/data"] });
    await sandbox.writeFile("/data/results.json", JSON.stringify(results));
    
    // Use from Python
    await sandbox.exec("python", {
    	args: [
    		"-c",
    		`
    import pandas as pd
    df = pd.read_csv('/data/input.csv')
    df.describe().to_csv('/data/summary.csv')
    `,
    	],
    });
    
    
    import { getSandbox } from '@cloudflare/sandbox';
    
    const sandbox = getSandbox(env.Sandbox, 'data-processor');
    
    // Mount R2 bucket by Worker binding name
    await sandbox.mountBucket('MY_BUCKET', '/data');
    
    // Access bucket with standard filesystem operations
    await sandbox.exec('ls', { args: ['/data'] });
    await sandbox.writeFile('/data/results.json', JSON.stringify(results));
    
    // Use from Python
    await sandbox.exec('python', { args: ['-c', `
    import pandas as pd
    df = pd.read_csv('/data/input.csv')
    df.describe().to_csv('/data/summary.csv')
    `] });

In this example, `MY_BUCKET` is the R2 binding name from your Worker configuration. It does not have to match the bucket's dashboard name, although many projects use matching names.

Mounting affects entire sandbox

Mounted buckets are visible across all sessions since they share the filesystem. Mount once per sandbox.

## Credentials

R2 binding mounts do not require credentials. Remote endpoint mounts remain supported for Cloudflare R2 and other S3-compatible providers, and those flows can still use automatic credential detection or explicit credentials.

### Automatic detection

When you include an `endpoint`, set credentials as Worker secrets and the SDK automatically detects them:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Declare `R2_ACCESS_KEY_ID: bindings.secret()` and `R2_SECRET_ACCESS_KEY: bindings.secret()` under `worker.env` in `cloudflare.config.ts`, put both values in an uncommitted JSON or `.env` file, and upload them when deploying with [`cf deploy --secrets-file`](https://developers.cloudflare.com/cf/projects/#deploy):
    
    
    cf deploy --secrets-file <SECRETS_FILE>

Wrangler

npmyarnpnpm
    
    
    npx wrangler secret put R2_ACCESS_KEY_ID
    
    
    yarn wrangler secret put R2_ACCESS_KEY_ID
    
    
    pnpm wrangler secret put R2_ACCESS_KEY_ID

npmyarnpnpm
    
    
    npx wrangler secret put R2_SECRET_ACCESS_KEY
    
    
    yarn wrangler secret put R2_SECRET_ACCESS_KEY
    
    
    pnpm wrangler secret put R2_SECRET_ACCESS_KEY

R2 credentials

We also automatically detect `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` for compatibility with other S3-compatible providers.
    
    
    // Credentials automatically detected from environment for remote endpoint mounts
    await sandbox.mountBucket("my-r2-bucket", "/data", {
    	endpoint: "https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com",
    });
    
    
    // Credentials automatically detected from environment for remote endpoint mounts
    await sandbox.mountBucket('my-r2-bucket', '/data', {
    	endpoint: 'https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com'
    });

### Explicit credentials

Pass credentials directly when needed:
    
    
    await sandbox.mountBucket("my-r2-bucket", "/data", {
    	endpoint: "https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com",
    	credentials: {
    		accessKeyId: env.R2_ACCESS_KEY_ID,
    		secretAccessKey: env.R2_SECRET_ACCESS_KEY,
    	},
    });
    
    
    await sandbox.mountBucket('my-r2-bucket', '/data', {
    	endpoint: 'https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com',
    	credentials: {
    		accessKeyId: env.R2_ACCESS_KEY_ID,
    		secretAccessKey: env.R2_SECRET_ACCESS_KEY
    	}
    });

### Credential proxy

When you mount with explicit credentials, s3fs writes those credentials to a password file on the container's disk. A compromised container process can read and exfiltrate the credentials, or use them to access storage outside the intended bucket scope.

Set `credentialProxy: true` to keep credentials out of the container entirely. Instead of passing real credentials into the container, the Durable Object intercepts all outbound S3 requests at the network layer, re-signs them with the real credentials, and forwards them upstream. The container only ever holds dummy credentials that are useless outside the proxy.

This works with [AWS SigV4 ↗︎](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html) signing for S3-compatible endpoints (including R2) and HMAC signing for Google Cloud Storage. It is recommended to set `credentialProxy: true` for all endpoint mounts. The option defaults to `false` for backwards compatibility and will become the default in a future version of the Sandbox SDK.
    
    
    await sandbox.mountBucket("my-bucket", "/data", {
    	endpoint: "https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com",
    	provider: "r2",
    	credentials: {
    		accessKeyId: env.R2_ACCESS_KEY_ID,
    		secretAccessKey: env.R2_SECRET_ACCESS_KEY,
    	},
    	credentialProxy: true,
    });
    
    
    await sandbox.mountBucket('my-bucket', '/data', {
    	endpoint: 'https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com',
    	provider: 'r2',
    	credentials: {
    		accessKeyId: env.R2_ACCESS_KEY_ID,
    		secretAccessKey: env.R2_SECRET_ACCESS_KEY
    	},
    	credentialProxy: true
    });

ContainerProxy export required

Credential proxy mounts use egress interception and require `ContainerProxy` to be exported from your Worker entrypoint. Without this export, the proxy cannot intercept requests and the mount will fail.
    
    
    import { ContainerProxy } from "@cloudflare/sandbox";
    
    export { ContainerProxy };

## Mount bucket subdirectories

Mount a specific subdirectory within a bucket using the `prefix` option. Only contents under the prefix are visible at the mount point:
    
    
    // Mount only the /uploads/images/ subdirectory
    await sandbox.mountBucket("MY_BUCKET", "/images", {
    	prefix: "/uploads/images/",
    });
    
    // Files appear at mount point without the prefix
    // Bound bucket: my-r2-bucket/uploads/images/photo.jpg
    // Mounted path: /images/photo.jpg
    await sandbox.exec("ls", { args: ["/images"] });
    
    // Write to subdirectory
    await sandbox.writeFile("/images/photo.jpg", imageData);
    // Creates my-r2-bucket/uploads/images/photo.jpg
    
    // Mount different prefixes to different paths
    await sandbox.mountBucket("MY_BUCKET", "/training-data", {
    	prefix: "/ml/training/",
    });
    
    await sandbox.mountBucket("MY_BUCKET", "/test-data", {
    	prefix: "/ml/testing/",
    });
    
    
    // Mount only the /uploads/images/ subdirectory
    await sandbox.mountBucket('MY_BUCKET', '/images', {
    	prefix: '/uploads/images/'
    });
    
    // Files appear at mount point without the prefix
    // Bound bucket: my-r2-bucket/uploads/images/photo.jpg
    // Mounted path: /images/photo.jpg
    await sandbox.exec('ls', { args: ['/images'] });
    
    // Write to subdirectory
    await sandbox.writeFile('/images/photo.jpg', imageData);
    // Creates my-r2-bucket/uploads/images/photo.jpg
    
    // Mount different prefixes to different paths
    await sandbox.mountBucket('MY_BUCKET', '/training-data', {
    	prefix: '/ml/training/'
    });
    
    await sandbox.mountBucket('MY_BUCKET', '/test-data', {
    	prefix: '/ml/testing/'
    });

Prefix format

The `prefix` must start with `/` (for example, `/data` or `/logs/2024/`).

## Read-only mounts

Protect data by mounting buckets in read-only mode:
    
    
    await sandbox.mountBucket("MY_BUCKET", "/data", {
    	readOnly: true,
    });
    
    // Reads work
    await sandbox.exec("cat", { args: ["/data/dataset.csv"] });
    
    // Writes fail
    await sandbox.writeFile("/data/new-file.txt", "data"); // Error: Read-only filesystem
    
    
    await sandbox.mountBucket('MY_BUCKET', '/data', {
    	readOnly: true
    });
    
    // Reads work
    await sandbox.exec('cat', { args: ['/data/dataset.csv'] });
    
    // Writes fail
    await sandbox.writeFile('/data/new-file.txt', 'data');  // Error: Read-only filesystem

## Local development

You can also mount R2 buckets during local development (`cf dev` or `wrangler dev`) by passing the `localBucket` option. Production R2 binding mounts and local `localBucket` mounts both avoid explicit credentials, but they are different execution paths. Production uses credential-less egress interception and overlays the target path. Local development uses periodic synchronization with the R2 binding.
    
    
    await sandbox.mountBucket("MY_BUCKET", "/data", {
    	localBucket: true,
    });
    
    // Access files using standard operations
    await sandbox.exec("ls", { args: ["/data"] });
    await sandbox.writeFile("/data/results.json", JSON.stringify(results));
    
    
    await sandbox.mountBucket('MY_BUCKET', '/data', {
    	localBucket: true
    });
    
    // Access files using standard operations
    await sandbox.exec('ls', { args: ['/data'] });
    await sandbox.writeFile('/data/results.json', JSON.stringify(results));

Note

You can use an environment variable to toggle `localBucket` between local development and production. Set an environment variable such as `LOCAL_DEV` in your Worker configuration for local development, then reference it in your code:
    
    
    const mountOptions = env.LOCAL_DEV ? { localBucket: true } : {};
    
    await sandbox.mountBucket('MY_BUCKET', '/data', mountOptions);

When `localBucket` is `true`, the SDK uses local R2 binding synchronization. When `localBucket` is `false` or omitted and `endpoint` is also omitted, the SDK uses the production R2 binding mount path. For more information on setting environment variables, refer to [Environment variables](https://developers.cloudflare.com/workers/configuration/environment-variables/).

The `readOnly` and `prefix` options work the same way in local mode:
    
    
    // Read-only local mount
    await sandbox.mountBucket("MY_BUCKET", "/data", {
    	localBucket: true,
    	readOnly: true,
    });
    
    // Mount a subdirectory
    await sandbox.mountBucket("MY_BUCKET", "/images", {
    	localBucket: true,
    	prefix: "/uploads/images/",
    });
    
    
    // Read-only local mount
    await sandbox.mountBucket('MY_BUCKET', '/data', {
    	localBucket: true,
    	readOnly: true
    });
    
    // Mount a subdirectory
    await sandbox.mountBucket('MY_BUCKET', '/images', {
    	localBucket: true,
    	prefix: '/uploads/images/'
    });

### Local development considerations

During local development, files are synchronized between R2 and the container using a periodic sync process rather than a direct filesystem mount. Keep the following in mind:

  * **Synchronization window** \- A brief delay exists between when a file is written and when it appears on the other side. For example, if you upload a file to R2 and then immediately read it from the mounted path in the container, the file may not yet be available. Allow a short window for synchronization to complete before reading recently written data.
  * **High-frequency writes** \- Rapid successive writes to the same file path may take slightly longer to fully propagate. For best results, avoid writing to the same file from both R2 and the container at the same time.
  * **Bidirectional sync** \- Changes made in the container are synced to R2, and changes made in R2 are synced to the container. Both directions follow the same periodic sync model.



Note

These considerations apply to local development (`cf dev` or `wrangler dev`) only. In production, bucket mounts use a direct filesystem mount with no synchronization delay. Local sync-style behavior may not fully reflect how a production mount overlays the target path.

## Unmount buckets
    
    
    // Mount for processing
    await sandbox.mountBucket("MY_BUCKET", "/data");
    
    // Do work
    await sandbox.exec("python process_data.py");
    
    // Clean up
    await sandbox.unmountBucket("/data");
    
    
    // Mount for processing
    await sandbox.mountBucket('MY_BUCKET', '/data');
    
    // Do work
    await sandbox.exec('python process_data.py');
    
    // Clean up
    await sandbox.unmountBucket('/data');

Automatic cleanup

Mounted buckets are automatically unmounted when the sandbox is destroyed. Manual unmounting is optional.

## Other providers

The SDK supports any S3-compatible object storage. Here are examples for common providers:

### Amazon S3
    
    
    await sandbox.mountBucket("my-s3-bucket", "/data", {
    	endpoint: "https://s3.us-west-2.amazonaws.com",
    	credentials: {
    		accessKeyId: env.AWS_ACCESS_KEY_ID,
    		secretAccessKey: env.AWS_SECRET_ACCESS_KEY,
    	},
    });
    
    
    await sandbox.mountBucket('my-s3-bucket', '/data', {
    	endpoint: 'https://s3.us-west-2.amazonaws.com',
    	credentials: {
    		accessKeyId: env.AWS_ACCESS_KEY_ID,
    		secretAccessKey: env.AWS_SECRET_ACCESS_KEY
    	}
    });

### Google Cloud Storage
    
    
    await sandbox.mountBucket("my-gcs-bucket", "/data", {
    	endpoint: "https://storage.googleapis.com",
    	credentials: {
    		accessKeyId: env.GCS_ACCESS_KEY_ID,
    		secretAccessKey: env.GCS_SECRET_ACCESS_KEY,
    	},
    });
    
    
    await sandbox.mountBucket('my-gcs-bucket', '/data', {
    	endpoint: 'https://storage.googleapis.com',
    	credentials: {
    		accessKeyId: env.GCS_ACCESS_KEY_ID,
    		secretAccessKey: env.GCS_SECRET_ACCESS_KEY
    	}
    });

GCS requires HMAC keys

Generate HMAC keys in GCS console under **Settings** > **Interoperability**.

### Other S3-compatible providers

For providers like Backblaze B2, MinIO, Wasabi, or others, use the standard mount pattern:
    
    
    await sandbox.mountBucket("my-bucket", "/data", {
    	endpoint: "https://s3.us-west-000.backblazeb2.com",
    	credentials: {
    		accessKeyId: env.ACCESS_KEY_ID,
    		secretAccessKey: env.SECRET_ACCESS_KEY,
    	},
    });
    
    
    await sandbox.mountBucket('my-bucket', '/data', {
    	endpoint: 'https://s3.us-west-000.backblazeb2.com',
    	credentials: {
    		accessKeyId: env.ACCESS_KEY_ID,
    		secretAccessKey: env.SECRET_ACCESS_KEY
    	}
    });

For provider-specific configuration, see the [s3fs-fuse wiki ↗︎](https://github.com/s3fs-fuse/s3fs-fuse/wiki/Non-Amazon-S3) for supported providers and recommended flags.

## Troubleshooting

### R2 binding not found error

**Error** : `R2 binding "MY_BUCKET" not found in Worker env`

**Solution** : Ensure your Worker has an R2 binding and that `mountBucket()` uses the binding name, not the bucket's dashboard name:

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
      		MY_BUCKET: bindings.r2({ name: "my-r2-bucket" }),
      	},
      },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "r2_buckets": [
        {
          "binding": "MY_BUCKET",
          "bucket_name": "my-r2-bucket"
        }
      ]
    }
    
    
    [[r2_buckets]]
    binding = "MY_BUCKET"
    bucket_name = "my-r2-bucket"

### Credential-less R2 mount fails immediately

**Solution** : Ensure your Worker entrypoint exports `ContainerProxy`. If you are using an older Wrangler version, you may also need the `enable_ctx_exports` compatibility flag.

### Missing credentials error

**Error** : `MissingCredentialsError: No credentials found`

**Solution** : This error only applies when you mount a remote S3-compatible endpoint by setting `endpoint`. Set credentials as Worker secrets:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Declare `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` (or `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`) with `bindings.secret()` in `cloudflare.config.ts`, then deploy with [`cf deploy --secrets-file <SECRETS_FILE>`](https://developers.cloudflare.com/cf/projects/#deploy).

Wrangler

npmyarnpnpm
    
    
    npx wrangler secret put R2_ACCESS_KEY_ID
    
    
    yarn wrangler secret put R2_ACCESS_KEY_ID
    
    
    pnpm wrangler secret put R2_ACCESS_KEY_ID

npmyarnpnpm
    
    
    npx wrangler secret put R2_SECRET_ACCESS_KEY
    
    
    yarn wrangler secret put R2_SECRET_ACCESS_KEY
    
    
    pnpm wrangler secret put R2_SECRET_ACCESS_KEY

or

npmyarnpnpm
    
    
    npx wrangler secret put AWS_ACCESS_KEY_ID
    
    
    yarn wrangler secret put AWS_ACCESS_KEY_ID
    
    
    pnpm wrangler secret put AWS_ACCESS_KEY_ID

npmyarnpnpm
    
    
    npx wrangler secret put AWS_SECRET_ACCESS_KEY
    
    
    yarn wrangler secret put AWS_SECRET_ACCESS_KEY
    
    
    pnpm wrangler secret put AWS_SECRET_ACCESS_KEY

### Mount failed error

**Error** : `S3FSMountError: mount failed`

**Common causes** :

  * Incorrect endpoint URL
  * Invalid credentials
  * Missing `ContainerProxy` export, or on older Wrangler versions missing `enable_ctx_exports`
  * Bucket does not exist
  * Network connectivity issues



Verify your binding or endpoint configuration:
    
    
    try {
    	await sandbox.mountBucket("MY_BUCKET", "/data");
    } catch (error) {
    	console.error("Mount failed:", error.message);
    	// Check binding name, ContainerProxy export, or remote endpoint configuration
    }
    
    
    try {
    	await sandbox.mountBucket('MY_BUCKET', '/data');
    } catch (error) {
    	console.error('Mount failed:', error.message);
    	// Check binding name, ContainerProxy export, or remote endpoint configuration
    }

### Path already mounted error

**Error** : `InvalidMountConfigError: Mount path already in use`

**Solution** : Unmount first or use a different path:
    
    
    // Unmount existing
    await sandbox.unmountBucket("/data");
    
    // Or use different path
    await sandbox.mountBucket("bucket2", "/storage", { endpoint: "..." });
    
    
    // Unmount existing
    await sandbox.unmountBucket('/data');
    
    // Or use different path
    await sandbox.mountBucket('bucket2', '/storage', { endpoint: '...' });

### Slow file access

File operations on mounted buckets are slower than local filesystem due to network latency.

**Solution** : Copy frequently accessed files locally:
    
    
    // Copy to local filesystem
    await sandbox.exec("cp", {
    	args: ["/data/large-dataset.csv", "/workspace/dataset.csv"],
    });
    
    // Work with local copy (faster)
    await sandbox.exec("python", {
    	args: ["process.py", "/workspace/dataset.csv"],
    });
    
    // Save results back to bucket
    await sandbox.exec("cp", {
    	args: ["/workspace/results.json", "/data/results/output.json"],
    });
    
    
    // Copy to local filesystem
    await sandbox.exec('cp', { args: ['/data/large-dataset.csv', '/workspace/dataset.csv'] });
    
    // Work with local copy (faster)
    await sandbox.exec('python', { args: ['process.py', '/workspace/dataset.csv'] });
    
    // Save results back to bucket
    await sandbox.exec('cp', { args: ['/workspace/results.json', '/data/results/output.json'] });

## Best practices

  * **Mount early** \- Mount buckets at sandbox initialization
  * **Choose the right mount mode** \- Use R2 binding mounts when you want Worker-managed R2 access, or use `endpoint` for explicit R2, S3, GCS, and other S3-compatible providers
  * **Secure credentials** \- Always use Worker secrets, never hardcode
  * **Read-only when possible** \- Protect data with read-only mounts
  * **Mount the narrowest path** \- Use prefixes to expose only the data a sandbox needs
  * **Mount paths** \- Prefer `/data`, `/storage`, or `/mnt/*`; if you mount under `/workspace`, account for the mount overlaying that path in production
  * **Handle errors** \- Wrap mount operations in `try...catch` blocks
  * **Optimize access** \- Copy frequently accessed files locally



## Related resources

  * [Persistent storage tutorial](https://developers.cloudflare.com/sandbox/sdk/tutorials/persistent-storage/) \- Complete R2 example
  * [Backup and restore](https://developers.cloudflare.com/sandbox/sdk/guides/backup-restore/) \- Persist a project directory such as `/workspace`
  * [Storage API reference](https://developers.cloudflare.com/sandbox/sdk/api/storage/) \- Full method documentation
  * [Environment variables](https://developers.cloudflare.com/sandbox/sdk/configuration/environment-variables/) \- Credential configuration for remote endpoint mounts
  * [Wrangler configuration](https://developers.cloudflare.com/sandbox/sdk/configuration/wrangler/) \- Configure R2 bindings and compatibility flags
  * [R2 documentation](https://developers.cloudflare.com/r2/) \- Learn about Cloudflare R2
  * [Outbound traffic](https://developers.cloudflare.com/sandbox/sdk/guides/outbound-traffic/) \- Learn how `ContainerProxy` and outbound interception work



[PreviousConfigure preview URLs on a custom domain](https://developers.cloudflare.com/sandbox/sdk/guides/preview-urls-custom-domain/)[NextRun Docker-in-Docker](https://developers.cloudflare.com/sandbox/sdk/guides/docker-in-docker/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/sandbox/sdk/guides/mount-buckets.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
