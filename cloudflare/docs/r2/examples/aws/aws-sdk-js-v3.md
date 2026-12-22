---
url: https://developers.cloudflare.com/r2/examples/aws/aws-sdk-js-v3/
title: aws-sdk-js-v3 \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:16.136563+00:00
---

# aws-sdk-js-v3 · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/examples/aws/aws-sdk-js-v3/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /…

[Examples](https://developers.cloudflare.com/r2/examples/)

  4. /S3 SDKs
  5. /aws-sdk-js-v3



# aws-sdk-js-v3

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewGenerate presigned URLsRestrict uploads with CORS and Content-Type

You must [generate an Access Key](https://developers.cloudflare.com/r2/api/tokens/) before getting started. All examples will utilize `access_key_id` and `access_key_secret` variables which represent the **Access Key ID** and **Secret Access Key** values you generated.

  


JavaScript or TypeScript users may continue to use the [`@aws-sdk/client-s3` ↗︎](https://www.npmjs.com/package/@aws-sdk/client-s3) npm package as per normal. You must pass in the R2 configuration credentials when instantiating your `S3` service client.

Using the SDK in a Worker

When your [Worker](https://developers.cloudflare.com/workers/) uses the Wrangler bundler, enable the [`nodejs_compat`](https://developers.cloudflare.com/workers/runtime-apis/nodejs/) compatibility flag. Operations that parse an XML response, such as `ListObjectsV2`, `CopyObject`, `DeleteObjects`, and multipart uploads, can fail with `ReferenceError: DOMParser is not defined`. By default, the bundler selects the browser build of `@aws-sdk/xml-builder`, which depends on `DOMParser`. The Workers runtime does not provide `DOMParser`.

To work around this, install `@aws-sdk/xml-builder` as a direct dependency so the alias can resolve from your project root:

npmyarnpnpmbun
    
    
    npm i @aws-sdk/xml-builder
    
    
    yarn add @aws-sdk/xml-builder
    
    
    pnpm add @aws-sdk/xml-builder
    
    
    bun add @aws-sdk/xml-builder

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

This workaround applies to `cf` projects that use the [Wrangler bundler](https://developers.cloudflare.com/cf/wrangler/migrate/#choose-a-bundler), not the Vite bundler.

Set `compatibilityFlags` in `cloudflare.config.ts`. Replace `<COMPATIBILITY_DATE>` with your project's compatibility date and keep any other flags you already use:

cloudflare.config.tsts
    
    
    import { defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    	worker: {
    		name: "r2-worker",
    		entrypoint,
    		compatibilityDate: "<COMPATIBILITY_DATE>",
    		compatibilityFlags: ["nodejs_compat"],
    	},
    });

Alias the package to its CommonJS build in `wrangler.config.ts`:

wrangler.config.tsts
    
    
    import { defineWranglerConfig } from "wrangler/experimental-config";
    
    export default defineWranglerConfig({
    	alias: {
    		"@aws-sdk/xml-builder": "@aws-sdk/xml-builder/dist-cjs/index.js",
    	},
    });

Wrangler

Set the compatibility flag and alias the package to its CommonJS build in your Wrangler configuration:
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      // Set this to today's date
      "compatibility_date": "2026-12-22",
      "compatibility_flags": [
        "nodejs_compat"
      ],
      "alias": {
        "@aws-sdk/xml-builder": "@aws-sdk/xml-builder/dist-cjs/index.js"
      }
    }
    
    
    # Set this to today's date
    compatibility_date = "2026-12-22"
    compatibility_flags = ["nodejs_compat"]
    
    [alias]
    "@aws-sdk/xml-builder" = "@aws-sdk/xml-builder/dist-cjs/index.js"

If you only need object reads and writes from a Worker, the [R2 Workers API binding](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) does not require the SDK. [aws4fetch](https://developers.cloudflare.com/r2/examples/aws/aws4fetch/) is a lighter alternative for S3-compatible requests and presigned URLs.

Note

To test an S3 client running outside the Worker, [configure a bucket for the experimental local S3-compatible endpoint](https://developers.cloudflare.com/r2/local-development/#configure-a-bucket). Use the example in the linked guide to add local S3 credentials for `cf dev` or `wrangler dev`.
    
    
    import {
    	S3Client,
    	ListBucketsCommand,
    	ListObjectsV2Command,
    	GetObjectCommand,
    	PutObjectCommand,
    } from "@aws-sdk/client-s3";
    
    const S3 = new S3Client({
    	region: "auto", // Required by SDK but not used by R2
    	// Provide your Cloudflare account ID
    	endpoint: `https://${ACCOUNT_ID}.r2.cloudflarestorage.com`,
    	// Retrieve your S3 API credentials for your R2 bucket via API tokens (see: https://developers.cloudflare.com/r2/api/tokens)
    	credentials: {
    		accessKeyId: ACCESS_KEY_ID,
    		secretAccessKey: SECRET_ACCESS_KEY,
    	},
    });
    
    console.log(await S3.send(new ListBucketsCommand({})));
    // {
    //     '$metadata': {
    //     httpStatusCode: 200,
    //         requestId: undefined,
    //         extendedRequestId: undefined,
    //         cfId: undefined,
    //         attempts: 1,
    //         totalRetryDelay: 0
    // },
    //     Buckets: [
    //     { Name: 'user-uploads', CreationDate: 2022-04-13T21:23:47.102Z },
    //     { Name: 'my-bucket', CreationDate: 2022-05-07T02:46:49.218Z }
    //     ],
    //     Owner: {
    //         DisplayName: '...',
    //         ID: '...'
    //     }
    // }
    
    console.log(await S3.send(new ListObjectsV2Command({ Bucket: "my-bucket" })));
    // {
    //     '$metadata': {
    //       httpStatusCode: 200,
    //       requestId: undefined,
    //       extendedRequestId: undefined,
    //       cfId: undefined,
    //       attempts: 1,
    //       totalRetryDelay: 0
    //     },
    //     CommonPrefixes: undefined,
    //     Contents: [
    //       {
    //         Key: 'cat.png',
    //         LastModified: 2022-05-07T02:50:45.616Z,
    //         ETag: '"c4da329b38467509049e615c11b0c48a"',
    //         ChecksumAlgorithm: undefined,
    //         Size: 751832,
    //         StorageClass: 'STANDARD',
    //         Owner: undefined
    //       },
    //       {
    //         Key: 'todos.txt',
    //         LastModified: 2022-05-07T21:37:17.150Z,
    //         ETag: '"29d911f495d1ba7cb3a4d7d15e63236a"',
    //         ChecksumAlgorithm: undefined,
    //         Size: 279,
    //         StorageClass: 'STANDARD',
    //         Owner: undefined
    //       }
    //     ],
    //     ContinuationToken: undefined,
    //     Delimiter: undefined,
    //     EncodingType: undefined,
    //     IsTruncated: false,
    //     KeyCount: 8,
    //     MaxKeys: 1000,
    //     Name: 'my-bucket',
    //     NextContinuationToken: undefined,
    //     Prefix: undefined,
    //     StartAfter: undefined
    //   }

## Generate presigned URLs

You can also generate presigned links that can be used to share public read or write access to a bucket temporarily.
    
    
    import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
    
    // Use the expiresIn property to determine how long the presigned link is valid.
    console.log(
    	await getSignedUrl(
    		S3,
    		new GetObjectCommand({ Bucket: "my-bucket", Key: "dog.png" }),
    		{ expiresIn: 3600 },
    	),
    );
    // You can also create links for operations such as PutObject to allow temporary write access to a specific key.
    // Specify ContentType to restrict uploads to a specific file type.
    console.log(
    	await getSignedUrl(
    		S3,
    		new PutObjectCommand({
    			Bucket: "my-bucket",
    			Key: "dog.png",
    			ContentType: "image/png",
    		}),
    		{ expiresIn: 3600 },
    	),
    );
    
    
    https://my-bucket.<ACCOUNT_ID>.r2.cloudflarestorage.com/dog.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=<credential>&X-Amz-Date=<timestamp>&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=<signature>&x-id=GetObject
    https://my-bucket.<ACCOUNT_ID>.r2.cloudflarestorage.com/dog.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=<credential>&X-Amz-Date=<timestamp>&X-Amz-Expires=3600&X-Amz-SignedHeaders=content-type%3Bhost&X-Amz-Signature=<signature>&x-id=PutObject

You can use the link generated by the `PutObject` example to upload to the specified bucket and key, until the presigned link expires. When using a presigned URL with `ContentType`, the client must include a matching `Content-Type` header in the request.
    
    
    curl -X PUT "https://my-bucket.<ACCOUNT_ID>.r2.cloudflarestorage.com/dog.png?X-Amz-Algorithm=..." \
      -H "Content-Type: image/png" \
      --data-binary @dog.png

## Restrict uploads with CORS and Content-Type

When generating presigned URLs for uploads, you can limit abuse and misuse by:

  1. **Restricting Content-Type** : Specify the allowed content type in the `PutObjectCommand`. The upload will fail if the client sends a different `Content-Type` header.
  2. **Configuring CORS** : Set up [CORS rules](https://developers.cloudflare.com/r2/buckets/cors/#add-cors-policies-from-the-dashboard) on your bucket to control which origins can upload files. Configure CORS via the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/r2/overview) by adding a JSON policy to your bucket settings:


    
    
    [
    	{
    		"AllowedOrigins": ["https://example.com"],
    		"AllowedMethods": ["PUT"],
    		"AllowedHeaders": ["Content-Type"],
    		"ExposeHeaders": ["ETag"],
    		"MaxAgeSeconds": 3600
    	}
    ]

Then generate a presigned URL with a Content-Type restriction:
    
    
    const putUrl = await getSignedUrl(
    	S3,
    	new PutObjectCommand({
    		Bucket: "my-bucket",
    		Key: "dog.png",
    		ContentType: "image/png",
    	}),
    	{ expiresIn: 3600 },
    );

When a client uses this presigned URL, they must:

  * Make the request from an allowed origin (enforced by CORS)
  * Include the `Content-Type: image/png` header (enforced by the signature)



[Previousaws-sdk-java](https://developers.cloudflare.com/r2/examples/aws/aws-sdk-java/)[Nextaws-sdk-kotlin](https://developers.cloudflare.com/r2/examples/aws/aws-sdk-kotlin/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/examples/aws/aws-sdk-js-v3.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
