---
url: https://developers.cloudflare.com/r2/api/tokens/
title: Authentication \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:47.867347+00:00
---

# Authentication · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/api/tokens/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /[API](https://developers.cloudflare.com/r2/api/)
  4. /Authentication



# Authentication

Last updated Dec 23, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPermissionsCreate API tokens via API Access Policy Get S3 API credentials from an API tokenTemporary credentials

You can generate an API token to serve as the Access Key for usage with existing S3-compatible SDKs or XML APIs.

Note

This page contains instructions on generating API tokens _specifically_ for R2. Note that this is different from generating API tokens for other services, as documented in [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/).

You must purchase R2 before you can generate an API token.

To create an API token:

  1. In the Cloudflare dashboard, go to the **R2 object storage** page.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/overview)
  2. Under the **Account Details** section, select **Manage** next to **API Tokens**.

  3. Choose to create either:

     * **Create Account API token** \- These tokens are tied to the Cloudflare account itself and can be used by any authorized system or user. Refer to [Account API tokens](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/) for role and permission requirements. These tokens remain valid until manually revoked or until they reach a preset expiration date.
     * **Create User API token** \- These tokens are tied to your individual Cloudflare user. They inherit your personal permissions and become inactive if your user is removed from the account.
  4. Under **Permissions** , choose a permission types for your token. Refer to Permissions for information about each option.

  5. (Optional) If you select the **Object Read and Write** or **Object Read** permissions, you can scope your token to a set of buckets.

  6. Select **Create Account API token** or **Create User API token**.




After your token has been successfully created, review your **Secret Access Key** and **Access Key ID** values. These may often be referred to as Client Secret and Client ID, respectively.

Caution

You will not be able to access your **Secret Access Key** again after this step. Copy and record both values to avoid losing them.

You will also need to configure the `endpoint` in your S3 client to `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`.

Find your [account ID in the Cloudflare dashboard](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/).

Buckets created with jurisdictions must be accessed via jurisdiction-specific endpoints:

  * European Union (EU): `https://<ACCOUNT_ID>.eu.r2.cloudflarestorage.com`
  * FedRAMP: `https://<ACCOUNT_ID>.fedramp.r2.cloudflarestorage.com`
  * United States (US): `https://<ACCOUNT_ID>.us.r2.cloudflarestorage.com`



Caution

Jurisdictional buckets can only be accessed via the corresponding jurisdictional endpoint. Most S3 clients will not let you configure multiple `endpoints`, so you'll generally have to initialize one client per jurisdiction.

## Permissions

Permission | Description  
---|---  
Admin Read & Write | Allows the ability to create, list, and delete buckets, edit bucket configuration, read, write, and list objects, and read and write to data catalog tables and associated metadata.  
Admin Read only | Allows the ability to list buckets and view bucket configuration, read and list objects, and read from the data catalog tables and associated metadata.  
Object Read & Write | Allows the ability to read, write, and list objects in specific buckets.  
Object Read only | Allows the ability to read and list objects in specific buckets.  
  
Considerations

  * [Basin Catalog](https://developers.cloudflare.com/basin-catalog/) requires an **Admin Read & Write** or **Admin Read only** permission. Read-only catalog operations (such as listing namespaces, loading tables, and querying data) work with **Admin Read only** , while write operations (such as creating or dropping tables and committing transactions) require **Admin Read & Write**. For details, refer to [Authenticate your Iceberg engine](https://developers.cloudflare.com/basin-catalog/manage-catalogs/#authenticate-your-iceberg-engine).
  * The **Object Read & Write** and **Object Read only** permissions are only supported by the [S3-compatible API](https://developers.cloudflare.com/r2/api/s3/api/), not the [Cloudflare REST API](https://developers.cloudflare.com/api/resources/r2/).



## Create API tokens via API

You can create API tokens via the API and use them to generate corresponding Access Key ID and Secret Access Key values. To get started, refer to [Create API tokens via the API](https://developers.cloudflare.com/fundamentals/api/how-to/create-via-api/). Below are the specifics for R2.

The S3 Secret Access Key is a SHA-256 hash of the token value

When you use an API-created token as S3 credentials, the **Secret Access Key is the SHA-256 hex digest of the API token`value`** — not the raw `value` itself. If you use the raw value, the Access Key ID is recognized, but the signature check fails with `The request signature we calculated does not match the signature you provided`. The error looks like a permissions problem, so it is easy to look for the cause in the wrong place. Refer to Get S3 API credentials from an API token for the exact derivation.

### Access Policy

An Access Policy specifies what resources the token can access and the permissions it has.

#### Resources

There are two relevant resource types for R2: `Account` and `Bucket`. For more information on the Account resource type, refer to [Account](https://developers.cloudflare.com/fundamentals/api/how-to/create-via-api/#account).

##### Bucket

Include a set of R2 buckets or all buckets in an account.

A specific bucket is represented as:
    
    
    "com.cloudflare.edge.r2.bucket.<ACCOUNT_ID>_<JURISDICTION>_<BUCKET_NAME>": "*"

  * `ACCOUNT_ID`: Refer to [Find zone and account IDs](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/#find-account-id-workers-and-pages).
  * `JURISDICTION`: The [jurisdiction](https://developers.cloudflare.com/r2/reference/data-location/#available-jurisdictions) where the R2 bucket lives. For buckets not created in a specific jurisdiction this value will be `default`.
  * `BUCKET_NAME`: The name of the bucket your Access Policy applies to.



All buckets in an account are represented as:
    
    
    "com.cloudflare.api.account.<ACCOUNT_ID>": {
      "com.cloudflare.edge.r2.bucket.*": "*"
    }

  * `ACCOUNT_ID`: Refer to [Find zone and account IDs](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/#find-account-id-workers-and-pages).



#### Permission groups

Determine what [permission groups](https://developers.cloudflare.com/fundamentals/api/how-to/create-via-api/#permission-groups) should be applied.

Permission group| Resource| Description| `Workers R2 Storage Write`| Account| Can create, delete, and list buckets, edit bucket configuration, and read, write, and list objects.  
---|---|---  
`Workers R2 Storage Read`| Account| Can list buckets and view bucket configuration, and read and list objects.  
`Workers R2 Storage Bucket Item Write`| Bucket| Can read, write, and list objects in buckets.  
`Workers R2 Storage Bucket Item Read`| Bucket| Can read and list objects in buckets.  
`Workers R2 Data Catalog Write`| Account| Can read from and write to data catalogs. This permission allows access to the Iceberg REST catalog interface.  
`Workers R2 Data Catalog Read`| Account| Can read from data catalogs. This permission allows read-only access to the Iceberg REST catalog interface.  
  
#### Example Access Policy
    
    
    [
    	{
    		"id": "f267e341f3dd4697bd3b9f71dd96247f",
    		"effect": "allow",
    		"resources": {
    			"com.cloudflare.edge.r2.bucket.4793d734c0b8e484dfc37ec392b5fa8a_default_my-bucket": "*",
    			"com.cloudflare.edge.r2.bucket.4793d734c0b8e484dfc37ec392b5fa8a_eu_my-eu-bucket": "*"
    		},
    		"permission_groups": [
    			{
    				"id": "6a018a9f2fc74eb6b293b0c548f38b39",
    				"name": "Workers R2 Storage Bucket Item Read"
    			}
    		]
    	}
    ]

### Get S3 API credentials from an API token

You can get the Access Key ID and Secret Access Key values from the response of the [Create Token](https://developers.cloudflare.com/api/resources/user/subresources/tokens/methods/create/) API:

  * **Access Key ID** : The `id` of the API token.
  * **Secret Access Key** : The **SHA-256 hash of the API token`value`**. Using the raw `value` as the Secret Access Key results in `The request signature we calculated does not match the signature you provided` on every S3 request.



The same derivation applies when you roll a token: `PUT /user/tokens/{token_id}/value` for a [user token](https://developers.cloudflare.com/api/resources/user/subresources/tokens/subresources/value/methods/update/), or `PUT /accounts/{account_id}/tokens/{token_id}/value` for an [account token](https://developers.cloudflare.com/api/resources/accounts/subresources/tokens/subresources/value/methods/update/). The response's `result` is the new token value, and the new Secret Access Key is its SHA-256 hash. The Access Key ID (the token `id`) does not change.

Rolling a token immediately invalidates the previous Secret Access Key. Every S3 client still signing with the old secret fails with `SignatureDoesNotMatch` until you update it, and temporary credentials derived from the old secret also stop working. To rotate credentials without downtime, create a second token, move your clients to it, then revoke the original token.

Refer to [Authenticate against R2 API using auth tokens](https://developers.cloudflare.com/r2/examples/authenticate-r2-auth-tokens/) for a tutorial with JavaScript, Python, and Go examples.

## Temporary credentials

To issue short-lived, scoped credentials derived from an API token, use [temporary credentials](https://developers.cloudflare.com/r2/api/s3/temporary-credentials/). R2 supports generating them via the Temporary Credentials API or locally by signing a JWT with the parent token's secret access key.

[PreviousOverview](https://developers.cloudflare.com/r2/api/)[NextUse R2 from Workers](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/api/tokens.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
