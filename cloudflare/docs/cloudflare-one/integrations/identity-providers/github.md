---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/github/
title: GitHub \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:26.579453+00:00
---

# GitHub · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/github/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/)
  5. /GitHub



# GitHub

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up GitHub AccessExample API Configuration

Cloudflare One allows your team to connect to your applications using their GitHub login. You do not need to have a GitHub organization to use the integration.

## Set up GitHub Access

To configure GitHub access in both GitHub and Cloudflare One:

  1. Log in to [GitHub ↗︎](https://github.com/).

  2. Go to your account > **Settings** > **Developer Settings**.

  3. In **Developer Settings** , select **OAuth Apps** and select **New OAuth app**.

  4. On the **Register a new OAuth app** page, enter an **Application name**. Your users will see this application name on the login page.

  5. In the **Homepage URL** field, enter your team domain:
         
         https://<your-team-name>.cloudflareaccess.com

You can find your team name in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com) under **Zero Trust** > **Settings** > **Team name and domain** > **Team name**.

  6. Under **Redirect URIs** , enter the following URL in the **Redirect URI** field:
         
         https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/callback

  7. Select **Register application**.

  8. Make note of the **Client ID**.

  9. Select **Generate a new client secret** and copy the client secret to a safe place.




  10. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.

  11. Select **Add new identity provider** and select **GitHub**.

  12. In **App ID** , enter the **Client ID** obtained from GitHub (refer to step 8).

  13. In **Client secret** , enter the **Client secret** obtained from GitHub (refer to step 9).

  14. Select **Save**.




Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission.

  1. Create a JSON file with the values that you obtained from GitHub:

github-idp.jsonjson
         
         {
         	"name": "GitHub",
         	"type": "github",
         	"config": {
         		"client_id": "<CLIENT_ID>",
         		"client_secret": "<CLIENT_SECRET>"
         	}
         }

     * `client_id`: The **Client ID** obtained from GitHub (refer to step 8).
     * `client_secret`: The **Client secret** obtained from GitHub (refer to step 9).
  2. Add the identity provider with [`cf zero-trust identity-providers create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-create):
         
         cf zero-trust identity-providers create --body "$(cat github-idp.json)"
         rm github-idp.json

  3. Note the `id` in the output. To authorize the GitHub permissions, open the identity provider in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/) and continue with the next step.




  15. Select **Finish setup** to launch a GitHub authorization page. You will be asked to grant the following permissions to Cloudflare Access:

     * Organizations and teams (read-only)
     * Email addresses (read-only)
  16. Select **Authorize**.




To test that your connection is working, go to the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/) > **Zero Trust** > **Integrations** > **Identity providers** and select **Test** next to your GitHub login method. If you have GitHub two-factor authentication enabled, you will need to first login to GitHub directly and return to Access.

Troubleshooting organization policies

When using a GitHub organization policy, if a user joins the required organization after a failed login attempt, they will remain blocked. To fix this, they must revoke the application's access in their GitHub settings and log in again to update their permissions.

## Example API Configuration
    
    
    {
    	"config": {
    		"client_id": "<your client id>",
    		"client_secret": "<your client secret>"
    	},
    	"type": "github",
    	"name": "my example idp"
    }

[PreviousFacebook](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/facebook-login/)[NextGoogle](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/google/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/github.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
