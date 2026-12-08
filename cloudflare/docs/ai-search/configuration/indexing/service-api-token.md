---
url: https://developers.cloudflare.com/ai-search/configuration/indexing/service-api-token/
title: Service API token \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:00.026263+00:00
---

# Service API token · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/configuration/indexing/service-api-token/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /…

[Configuration](https://developers.cloudflare.com/ai-search/configuration/)

  4. /Indexing
  5. /Service API token



# Service API token

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWhen you need a service API tokenAutomatic creationCreate via the API 1\. Create an API token with token creation permissions 2\. Create the service token 3\. Register the token with AI Search 4\. Use the token when creating an instanceManage your token Rotate your token View registered tokens

A service API token grants AI Search permission to access [R2](https://developers.cloudflare.com/r2/) buckets and [D1](https://developers.cloudflare.com/d1/) databases in your account. This token is only required if you connect an R2 bucket or a D1 database as a data source. If you use a website or upload files directly through the [Items API](https://developers.cloudflare.com/ai-search/api/items/workers-binding/), you do not need a service API token.

## When you need a service API token

You need a service API token when you create an AI Search instance with `type: "r2"` or `type: "d1"`. The token authorizes AI Search to read your R2 bucket or D1 database for indexing. Its AI Search Index Engine permission includes R2 read access and the D1 Read permission, so one token works for both. D1-backed instances always require `token_id`.

## Automatic creation

The [dashboard](https://developers.cloudflare.com/ai-search/get-started/dashboard/) and Wrangler create and register a service API token automatically the first time you create an R2-backed AI Search instance. When using the Cloudflare CLI (`cf`), register a token with `cf ai-search tokens create` and pass `--token-id` when creating your first R2-backed instance. For CLI examples, refer to [Get started with the CLI](https://developers.cloudflare.com/ai-search/get-started/cli/).

Once created, the token is saved to your account and reused across all AI Search instances. You do not need to create a new token for each instance.

## Create via the API

If you need to create a service API token programmatically, follow these steps.

### 1\. Create an API token with token creation permissions

You need an [API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) with permission to create other tokens.

  1. In the Cloudflare dashboard, go to **My Profile** > **API Tokens**.

[ Go to **API Tokens** ↗ ](https://dash.cloudflare.com/profile/api-tokens)
  2. Select **Create Token**.

  3. Select **Create Custom Token**.

  4. Enter a **Token name** , for example `Token Creator`.

  5. Under **Permissions** , select **User** > **API Tokens** > **Edit**.

  6. Select **Continue to summary** , then select **Create Token**.

  7. Copy and save the token value. This is your `CREATOR_TOKEN`.




### 2\. Create the service token

Use the [Create token API](https://developers.cloudflare.com/api/resources/user/subresources/tokens/methods/create/) to create a service token with the AI Search Index Engine permission. Replace `<CREATOR_TOKEN>` with the token from step 1 and `<ACCOUNT_ID>` with your [account ID](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/).
    
    
    curl -X POST "https://api.cloudflare.com/client/v4/user/tokens" \
      -H "Authorization: Bearer <CREATOR_TOKEN>" \
      -H "Content-Type: application/json" \
      --data '{
        "name": "AI Search Service API Token",
        "policies": [
          {
            "effect": "allow",
            "resources": {
              "com.cloudflare.api.account.<ACCOUNT_ID>": "*"
            },
            "permission_groups": [
              { "id": "9e9b428a0bcd46fd80e580b46a69963c" }
            ]
          }
        ]
      }'

Save the `id` and `value` from the response:
    
    
    {
    	"result": {
    		"id": "<CF_API_ID>",
    		"name": "AI Search Service API Token",
    		"status": "active",
    		"value": "<CF_API_KEY>"
    	},
    	"success": true
    }

### 3\. Register the token with AI Search

Use the [AI Search tokens API](https://developers.cloudflare.com/api/resources/ai_search/subresources/tokens/methods/create/) to register the service token. Replace `<API_TOKEN>` with an API token that has AI Search Edit permissions.
    
    
    curl -X POST "https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai-search/tokens" \
      -H "Authorization: Bearer <API_TOKEN>" \
      -H "Content-Type: application/json" \
      --data '{
        "cf_api_id": "<CF_API_ID>",
        "cf_api_key": "<CF_API_KEY>",
        "name": "AI Search Service Token"
      }'

You can also register the token using the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/ai-search/cli-commands/):
    
    
    cf ai-search tokens create "AI Search Service Token" \
      --api-token-id "<CF_API_ID>" \
      --api-token "<CF_API_KEY>"

Save the `id` from the response. This is your `token_id` to pass when creating R2-backed or D1-backed instances:
    
    
    {
    	"success": true,
    	"result": {
    		"id": "<TOKEN_ID>",
    		"name": "AI Search Service Token",
    		"cf_api_id": "<CF_API_ID>",
    		"created_at": "2025-12-25 01:52:28",
    		"enabled": true
    	}
    }

### 4\. Use the token when creating an instance

Pass the `token_id` when creating an R2-backed instance:
    
    
    curl -X POST "https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai-search/namespaces/default/instances" \
      -H "Authorization: Bearer <API_TOKEN>" \
      -H "Content-Type: application/json" \
      --data '{
        "id": "my-r2-docs",
        "type": "r2",
        "source": "<R2_BUCKET_NAME>",
        "token_id": "<TOKEN_ID>"
      }'

## Manage your token

Once registered, the service API token is stored securely and reused across all AI Search instances in your account.

Caution

Do not delete your service API token. If you revoke or delete the token, any R2-backed or D1-backed AI Search instances will lose access to their data source and stop indexing.

### Rotate your token

To create a new service API token from the dashboard:

  1. Go to an existing AI Search instance in the Cloudflare dashboard.

[ Go to **AI Search** ↗ ](https://dash.cloudflare.com/?to=/:account/ai/ai-search)
  2. Select **Settings**.

  3. Under **General** , find **Service API Token** and select the edit icon.

  4. Select **Create a new token**.

  5. Select **Save**.




To create a new token via the API, follow steps 1 through 3 above.

### View registered tokens

List the service API tokens registered with AI Search in your account:
    
    
    curl https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai-search/tokens \
      -H "Authorization: Bearer <API_TOKEN>"

With the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/ai-search/cli-commands/):
    
    
    cf ai-search tokens list

[PreviousMetadata attributes](https://developers.cloudflare.com/ai-search/configuration/indexing/metadata/)[NextReranking](https://developers.cloudflare.com/ai-search/configuration/retrieval/reranking/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/configuration/indexing/service-api-token.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
