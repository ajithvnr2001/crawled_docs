---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/passkeys/
title: Passkeys \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:15.907992+00:00
---

# Passkeys · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/passkeys/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/)
  5. /Passkeys



# Passkeys

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up passkeys Allow passkeys for an applicationEnroll a passkeySign in with a passkeyManage passkeys Remove a user's passkeyTroubleshoot passkey sign-in

Cloudflare Access supports passkeys as a login method. Users can sign in with a passkey instead of entering a password or one-time PIN (OTP).

Passkeys use WebAuthn to authenticate users with a device, security key, or password manager. The authenticator must support discoverable credentials and user verification, such as a fingerprint, face scan, or PIN.

## Set up passkeys

If **Passkeys** is already listed under **Identity providers** , select it to review its settings. Otherwise, add it:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.

[ Go to **Identity providers** ↗ ](https://one.dash.cloudflare.com/?to=/:account/one/integrations/identity-providers)
  2. Select **Add an identity provider**.

  3. Select **Passkeys**.

  4. (Optional) Turn on **Automatically prompt on the login page** to open the browser's passkey prompt for returning users when they open the login page.

  5. Select **Save**.




Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission.

Add passkeys as a login method with [`cf zero-trust identity-providers create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-create):
    
    
    cf zero-trust identity-providers create \
      --body '{"name": "Passkeys", "type": "passkeys", "config": {"login_page_auto_prompt": false}}'

Set `config.login_page_auto_prompt` to `true` to turn on **Automatically prompt on the login page**. To check whether passkeys are already configured, run `cf zero-trust identity-providers list` and look for an entry with `"type": "passkeys"`.

Send a `POST` request to the [Identity Providers endpoint](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/create/) with `type` set to `passkeys`. Use an [API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) with **Access: Organizations, Identity Providers, and Groups Write** permission.
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/identity_providers" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Passkeys",
    		"type": "passkeys",
    		"config": {
    				"login_page_auto_prompt": false
    		}
    	}'

Set `config.login_page_auto_prompt` to `true` to turn on automatic browser prompts for returning passkey users.

### Allow passkeys for an application

After adding the provider, allow it in your application's login methods.

  1. Go to **Access controls** > **Applications**.

[ Go to **Applications** ↗ ](https://one.dash.cloudflare.com/?to=/:account/access/apps)
  2. Find your application, open its menu, and select **Edit**.

  3. Select **Login methods** to find the application's authentication settings.

  4. If **Accept all available identity providers** is turned off, add **Passkeys** under **Choose available identity providers for this application**. Keep any other login methods that users need.

  5. Select **Save**.




For the [App Launcher](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/app-launcher/), allow **Passkeys** on its **Authentication** tab.

Passkey enrollment and sign-in do not grant access by themselves. Users must still match an [Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/). Passkey authentication does not retrieve group memberships or custom attributes from another identity provider. Review policies that depend on those attributes before adding passkeys as an alternative login method.

## Enroll a passkey

Before enrolling, users need a compatible browser and passkey authenticator.

  1. Open an application that allows passkey authentication.
  2. On the Access login page, select **Sign in with a passkey** , then **Don't have a passkey? Set one up**.
  3. Verify your identity using an available login method. If passkeys are the application's only login method, Access sends a verification code to your email address during enrollment.
  4. Enter a name for the passkey and select **Add passkey**.
  5. Follow your browser or operating system's prompts to save the passkey.
  6. When setup finishes, select **Back to sign in**.



## Sign in with a passkey

  1. Open an application that allows passkey authentication.
  2. On the Access login page, select **Sign in with a passkey**.
  3. Choose a saved passkey and complete your authenticator's verification prompt.



After verifying the passkey, Access evaluates your application's policies. You do not need to enter your email address to sign in with a passkey.

If automatic browser prompts are turned on, Access can start the passkey prompt for returning users. Users can cancel the prompt and choose another allowed login method. Supported browsers can also offer saved passkeys in the email field.

## Manage passkeys

Users can add, rename, or delete their own passkeys.

  1. On the Access login page, select **Manage passkeys**.
  2. Authenticate using an available login method.
  3. On the management page, select **Add passkey** , **Rename passkey** , or **Delete passkey**. Confirm the change when prompted.



### Remove a user's passkey

Administrators can remove a passkey if a device is lost or a user needs to enroll again.

  1. In the Cloudflare dashboard, go to **Zero Trust** > **Team & Resources** > **Users**.

[ Go to **Users** ↗ ](https://one.dash.cloudflare.com/?to=/:account/team-resources/users)
  2. Select the user and open **User identity**.

  3. In **Passkeys** , open the passkey's menu and select **Delete**.

  4. Confirm that you want to remove the passkey.




This requires an API token with **Access: Users Write** permission.

  1. Find the user's ID:
         
         cf zero-trust access users list --email user@example.com

  2. Get the IDs of the user's registered passkeys from the `passkeys` array:
         
         cf zero-trust access users last-seen-identity get <USER_ID>

  3. Delete the passkey with [`cf zero-trust users passkeys delete`](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/cli-commands/#cf-zero-trust-users-passkeys-delete):
         
         cf zero-trust users passkeys delete <PASSKEY_ID> --user-id <USER_ID>

Add `-f` to skip the confirmation prompt.




You can also [delete a user's passkey through the API](https://developers.cloudflare.com/api/resources/zero_trust/subresources/access/subresources/users/subresources/passkeys/methods/delete/).

Deleting a registered passkey prevents Access from accepting it for future sign-ins. To end a user's active Access sessions, [revoke their sessions](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/#revoke-user-sessions).

## Troubleshoot passkey sign-in

If a saved passkey does not appear, check that it is available on the device or in the password manager you are using. Follow your browser's prompts to use a passkey from another device, if supported.

If you cannot use a registered passkey, choose another allowed login method or contact your administrator. To replace it, follow Enroll a passkey.

[PreviousOneLogin (SAML)](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/onelogin-saml/)[NextPingFederate](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/pingfederate-saml/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/passkeys.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
