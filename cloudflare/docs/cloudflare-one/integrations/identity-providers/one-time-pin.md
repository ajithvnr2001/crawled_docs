---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/
title: One-time PIN login \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:16.413300+00:00
---

# One-time PIN login · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/)
  5. /One-time PIN login



# One-time PIN login

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up OTPAllow OTP emails through your email gatewayLog in with OTPOTP behavior and limits

Cloudflare Access can send a one-time PIN (OTP) to approved email addresses as an alternative to integrating an identity provider. You can simultaneously configure OTP login and the identity provider of your choice to allow users to select their own authentication method.

New Zero Trust organizations use the [Cloudflare identity provider](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/) as their default login method. OTP is no longer added automatically, but you can set it up at any time using the following steps.

For example, if your team uses Okta but you are collaborating with someone outside your organization, you can use OTP to grant access to guests.

Note

Access and the Cloudflare One Client will evaluate identity based on a user's last-known state. If a user authenticates via your Identity Provider, but later authenticates with a different method (such as One-Time PIN), Access will no longer evaluate the user's Identity Provider group memberships. Identity Provider group memberships are created and managed by the IdP and group membership data can only persist in an IdP-based authentication.

## Set up OTP

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.
  2. Under **Your identity providers** , select **Add new identity provider**.
  3. Select **One-time PIN**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission.

Add the one-time PIN login method with [`cf zero-trust identity-providers create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-create):
    
    
    cf zero-trust identity-providers create \
      --body '{"name": "One-time PIN login", "type": "onetimepin", "config": {}}'

To check whether OTP is already configured, run `cf zero-trust identity-providers list` and look for an entry with `"type": "onetimepin"`.

Make a `POST` request to the [Identity Providers](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/create/) endpoint:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Individual Access Identity Provider Admin`
  * `Access: Identity Providers Write`
  * `Zero Trust Write`
  * `Access: Organizations, Identity Providers, and Groups Write`

Add an Access identity providerbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/identity_providers" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "One-time PIN login",
    		"type": "onetimepin",
    		"config": {}
    	}'

  1. Add the following permission to your [`cloudflare_api_token` ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/api_token):

     * `Access: Organizations, Identity Providers, and Groups Write`
  2. Configure the [`cloudflare_zero_trust_access_identity_provider` ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/zero_trust_access_identity_provider) resource:
         
         resource "cloudflare_zero_trust_access_identity_provider" "onetimepin_login" {
         	account_id = var.cloudflare_account_id
         	name       = "One-time PIN login"
         	type       = "onetimepin"
         	config 		 = {}
         }




To grant a user access to an application, simply add their email address to an [Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/policy-management/#create-a-policy).

## Allow OTP emails through your email gateway

If your email gateway blocks, rate limits, or scans OTP emails, allowlist the sender domain `notify.cloudflare.com`, the sender address `noreply@notify.cloudflare.com`, and these IP addresses:

  * `104.30.16.2`
  * `104.30.16.3`
  * `104.30.16.4`
  * `104.30.16.5`
  * `104.30.16.6`
  * `104.30.16.7`



## Log in with OTP

To log in to Access using the one-time PIN:

  1. Go to the application protected by Access.
  2. On the Access login page, enter your email address and select **Send login code**. ![Enter email to sign in with OTP.](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=507,height=466,format=webp/_astro/otp1.CDOVB8yE.png)
  3. If the email is allowed by an Access policy, you will receive a PIN in your inbox. This secure PIN expires 10 minutes after the initial request.



Note

By design, blocked users will not receive an email. The login page will always say **A code has been emailed to you** , regardless of whether or not an email was sent.

  4. Paste the PIN into the Access login page and select **Sign in**. ![Enter PIN to sign in.](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=590,height=552,format=webp/_astro/otp2.CPS5ZkdL.png)
     * If the code was valid, you will be redirected to the application.
     * If the code was invalid, you will see **That account does not have access.**
     * If you see **This One-Time PIN has already been used** , the code was already consumed. This typically occurs when an email security tool on your network automatically scans the email and follows the link before you enter the code. Select **Request new code** and try again.



Note

Access only logs an authentication attempt after the user enters a code. If the user enters their email but never submits a code, the event will not appear in your [audit logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/access-authentication-logs/#authentication-logs).

## OTP behavior and limits

Keep the following behavior in mind when troubleshooting OTP logins:

  * Each PIN is single-use.
  * Requesting a new PIN invalidates the previous PIN.
  * Cloudflare only sends the email if the user is allowed by an Access policy.
  * Third-party mail security tools may consume the link before the user does, which makes the code appear already used.



If users repeatedly fail to sign in, request a fresh code and verify that your mail filtering or link-scanning product is allowlisting `noreply@notify.cloudflare.com`.

[PreviousCloudflare as identity provider](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/)[NextGeneric OIDC](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-oidc/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/one-time-pin.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
