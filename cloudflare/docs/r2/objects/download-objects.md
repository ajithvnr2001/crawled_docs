---
url: https://developers.cloudflare.com/r2/objects/download-objects/
title: Download objects \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:03.409783+00:00
---

# Download objects · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/objects/download-objects/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /[Objects](https://developers.cloudflare.com/r2/objects/)
  4. /Download objects



# Download objects

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewDownload via dashboardDownload via Workers APIDownload via S3 API Presigned URLsDownload via CLI

You can download objects from R2 using the dashboard, Workers API, S3 API, or command-line tools.

## Download via dashboard

  1. In the Cloudflare dashboard, go to the **R2 object storage** page.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/overview)
  2. Select your bucket.

  3. Locate the object you want to download.

  4. Select **...** for the object and click **Download**.




## Download via Workers API

Use R2 [bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) in Workers to download objects:
    
    
    export default {
    	async fetch(request: Request, env: Env, ctx: ExecutionContext) {
    		const object = await env.MY_BUCKET.get("image.png");
    		if (object === null) {
    			return new Response("Object not found", { status: 404 });
    		}
    		return new Response(object.body);
    	},
    } satisfies ExportedHandler<Env>;

For complete documentation, refer to [Workers API](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/).

## Download via S3 API

Use S3-compatible SDKs to download objects. You'll need your [account ID](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/) and [R2 API token](https://developers.cloudflare.com/r2/api/tokens/).
    
    
    import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";
    
    const S3 = new S3Client({
    	region: "auto", // Required by SDK but not used by R2
    	// Provide your Cloudflare account ID
    	endpoint: `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`,
    	// Retrieve your S3 API credentials for your R2 bucket via API tokens (see: https://developers.cloudflare.com/r2/api/tokens)
    	credentials: {
    		accessKeyId: '<ACCESS_KEY_ID>',
    		secretAccessKey: '<SECRET_ACCESS_KEY>',
    	},
    });
    
    const response = await S3.send(
    	new GetObjectCommand({
    		Bucket: "my-bucket",
    		Key: "image.png",
    	}),
    );
    
    
    import boto3
    
    s3 = boto3.client(
    	service_name="s3",
    	# Provide your Cloudflare account ID
    	endpoint_url=f"https://{ACCOUNT_ID}.r2.cloudflarestorage.com",
    	# Retrieve your S3 API credentials for your R2 bucket via API tokens (see: https://developers.cloudflare.com/r2/api/tokens)
    	aws_access_key_id=ACCESS_KEY_ID,
    	aws_secret_access_key=SECRET_ACCESS_KEY,
    	region_name="auto", # Required by SDK but not used by R2
    )
    
    response = s3.get_object(Bucket="my-bucket", Key="image.png")
    image_data = response["Body"].read()

Refer to R2's [S3 API documentation](https://developers.cloudflare.com/r2/api/s3/api/) for all S3 API methods.

### Presigned URLs

For client-side downloads where users download directly from R2, use presigned URLs. Your server generates a temporary download URL that clients can use without exposing your API credentials.

  1. Your application generates a presigned GET URL using an S3 SDK
  2. Send the URL to your client
  3. Client downloads directly from R2 using the presigned URL



For details on generating and using presigned URLs, refer to [Presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/).

## Download via CLI

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Use the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) to download objects with [`cf r2 objects get`](https://developers.cloudflare.com/r2/reference/cli-commands/#cf-r2-objects-get):
    
    
    cf r2 objects get image.png --bucket-name test-bucket > image.png

`cf r2 objects get` writes raw object bytes to standard output (stdout), so redirect the output to save the object to a file, or pass `--text` to decode a UTF-8 text object in your terminal. Commands operate on your remote bucket by default. Pass `--local` to read from local development storage instead.

Wrangler

Use [Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/) to download objects. Run the [`r2 object get` command](https://developers.cloudflare.com/workers/wrangler/commands/r2/#r2-object-get):
    
    
    wrangler r2 object get test-bucket/image.png

The file will be downloaded into the current working directory. You can also use the `--file` flag to set a new name for the object as it is downloaded, and the `--pipe` flag to pipe the download to standard output (stdout). Wrangler v4 operates on local development storage by default. Pass `--remote` to download from your remote bucket.

[PreviousUpload objects](https://developers.cloudflare.com/r2/objects/upload-objects/)[NextDelete objects](https://developers.cloudflare.com/r2/objects/delete-objects/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/objects/download-objects.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
