---
url: https://developers.cloudflare.com/containers/platform/limits/
title: Limits and Instance Types \u00b7 Cloudflare Containers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:22.373764+00:00
---

# Limits and Instance Types · Cloudflare Containers docs

> Source: https://developers.cloudflare.com/containers/platform/limits/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Containers](https://developers.cloudflare.com/containers/)
  3. /Platform
  4. /Limits and Instance Types



# Limits and Instance Types

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewInstance Types Custom Instance TypesAccount limitsEnvironment variable limitsOutbound HTTP request body sizeSnapshot limits

Note

All instance size maximums and account limits on this page are defaults and can be increased. To request higher limits, contact your account team or [Cloudflare Support](https://developers.cloudflare.com/support/contacting-cloudflare-support/).

## Instance Types

The memory, vCPU, and disk space for Containers are set through instance types. You can use one of six predefined instance types or configure a custom instance type.

Instance Type | vCPU | Memory | Disk  
---|---|---|---  
lite | 1/16 | 256 MiB | 2 GB  
basic | 1/4 | 1 GiB | 4 GB  
standard-1 | 1/2 | 4 GiB | 8 GB  
standard-2 | 1 | 6 GiB | 12 GB  
standard-3 | 2 | 8 GiB | 16 GB  
standard-4 | 4 | 12 GiB | 20 GB  
  
For an application that uses the [`default` scheduling policy](https://developers.cloudflare.com/containers/configuration/scheduling-policy/), specify the size with `instanceType` in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/#attach-a-container) or [`instance_type`](https://developers.cloudflare.com/workers/wrangler/configuration/#containers) in your Wrangler configuration file. For the `durable_object` policy, pass the named size to `ctx.container.start()` with the runtime `instance` property.

Note

The `dev` and `standard` instance types are preserved for backward compatibility and are aliases for `lite` and `standard-1`, respectively.

### Custom Instance Types

In addition to the predefined instance types, you can configure custom instance types. Field names depend on where you configure the size. `cloudflare.config.ts` (`instanceType`) and `ctx.container.start()` (`instance`) both use `vcpu`, `memoryMib`, and `diskMb`. Wrangler configuration for the `default` policy uses `vcpu`, `memory_mib`, and `disk_mb`.

Refer to [Programmatic configuration (`cloudflare.config.ts`)](https://developers.cloudflare.com/cf/projects/cloudflare-config/#attach-a-container), the [Wrangler configuration documentation](https://developers.cloudflare.com/workers/wrangler/configuration/#custom-instance-types), or the [scheduling policy documentation](https://developers.cloudflare.com/containers/configuration/scheduling-policy/#choose-an-instance-size-at-runtime) for examples.

Custom instance types using the `durable_object` scheduling policy have the following minimums:

Resource | Minimum  
---|---  
vCPU | 1/16 (`0.0625`)  
Memory | 256 MiB  
Disk | 2 GB (`2000` MB)  
  
Maximum resources per instance are subject to your account limits.

If you encounter different constraints, your application may be using the legacy `default` scheduling policy. [Migrate to the `durable_object` scheduling policy](https://developers.cloudflare.com/containers/guides/migrate-to-durable-object-scheduling-policy/) to use these minimums.

## Account limits

The following limits apply per account:

Resource | Limit  
---|---  
vCPU per instance | 8  
Memory per instance | 24 GiB  
Disk per instance | 40 GB  
Concurrent memory | 60 TiB  
Concurrent vCPU | 15,000  
Concurrent disk | 300 TB  
Image size | Same as instance disk space  
Total image storage per account | 50 GB 1  
  
## Environment variable limits

The following limits apply to variables you pass in the `env` option of [`ctx.container.start()`](https://developers.cloudflare.com/containers/api/durable-object-container/#start):

Scope | Limit  
---|---  
Each environment variable | 16,000 bytes  
All environment variables | 640,000 bytes  
  
To calculate a variable's size, add the UTF-8 byte lengths of its name and value. Do not count the `=` separator. The total is the sum of those sizes.

For larger payloads, pass an identifier in `env`. Send the payload to the running container through [standard input with `exec()`](https://developers.cloudflare.com/containers/guides/execute-commands/#send-standard-input).

## Outbound HTTP request body size

Cloudflare limits each HTTP request body forwarded from a Container to an external service through an [outbound handler](https://developers.cloudflare.com/containers/configuration/outbound-traffic/) to **100 MiB by default**.

Limit | Default  
---|---  
Outbound HTTP request body size | 100 MiB (104,857,600 bytes)  
  
This limit applies to each request body, including encoding and multipart form fields. It does not limit the total size of a file uploaded through separate requests. The destination service can impose additional limits.

The **Maximum Upload Size** setting for your application's custom domain does not control this limit. A larger upload accepted by your domain can still be rejected when your Container or Durable Object sends it to another service.

For larger uploads, use the destination's multipart or resumable upload API. Keep each request body below the limit. If you already use multipart uploads, reduce the part size. Streaming, HTTP chunked transfer encoding, and `multipart/form-data` do not bypass the limit on a single request body.

To request a higher outbound limit, contact your account team or [Cloudflare Support](https://developers.cloudflare.com/support/contacting-cloudflare-support/). Specify that the request concerns outbound HTTP uploads from Containers or Durable Objects. Increases are subject to review.

Include the following information:

  * The account ID and Worker name for the affected workload.
  * The Container instance ID or Durable Object namespace and ID.
  * The destination hostname.
  * The failing request body size in bytes and the requested limit.
  * The failure timestamp, relevant error logs, and a minimal reproduction.



For upload failures, refer to [Troubleshoot outbound uploads](https://developers.cloudflare.com/containers/configuration/outbound-traffic/#troubleshoot-outbound-uploads).

## Snapshot limits

The following limits apply to [Container snapshots](https://developers.cloudflare.com/containers/guides/snapshots/):

Resource | Limit  
---|---  
Maximum snapshot size | 20 GB  
Snapshot retention | 30 days from creation or the most recent restore  
  
Restoring a snapshot refreshes its 30-day time-to-live.

## Footnotes

  1. Delete a tagged container image with [`cf containers images delete <IMAGE>:<TAG>`](https://developers.cloudflare.com/workers/wrangler/commands/containers/#cf-containers-images-delete) (or `wrangler containers images delete <IMAGE>:<TAG>`) to free up space. If you delete a container image and then [roll back](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/) your Worker to a previous version, this version may no longer work. ↩




[PreviousFrequently Asked Questions](https://developers.cloudflare.com/containers/faq/)[NextPricing](https://developers.cloudflare.com/containers/platform/pricing/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/containers/platform/limits.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
