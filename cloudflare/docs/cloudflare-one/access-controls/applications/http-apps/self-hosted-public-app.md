---
url: https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/
title: Publish a self-hosted application to the Internet \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:35:01.612813+00:00
---

# Publish a self-hosted application to the Internet · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Access controls](https://developers.cloudflare.com/cloudflare-one/access-controls/)[Applications](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/)

  4. /[Add web applications](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/)
  5. /Self-hosted public application



# Publish a self-hosted application to the Internet

Last updated Dec 9, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Add your application to Access2\. Connect your origin to Cloudflare3\. Validate the Access tokenMake specific paths publicPartial (CNAME) setup Add a published application route Create a CNAME record at your DNS providerProduct compatibility

You can securely publish internal tools and applications by adding Cloudflare Access as an authentication layer between the end user and your origin server.

This page describes how to make a web application accessible to anyone on the Internet via a public hostname. To make the application available over a private IP or hostname, refer to [Add a self-hosted private application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/self-hosted-private-app/).

## Prerequisites

  * An [active domain on Cloudflare](https://developers.cloudflare.com/fundamentals/manage-domains/add-site/)
  * Domain uses either a [full setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/) or a [partial (`CNAME`) setup](https://developers.cloudflare.com/dns/zone-setups/partial-setup/)



Note

If your domain uses a [partial (`CNAME`) setup](https://developers.cloudflare.com/dns/zone-setups/partial-setup/), refer to Partial (CNAME) setup for additional DNS configuration steps.

## 1\. Add your application to Access

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Applications**.

  2. Select **Create new application**.

  3. Select **Self-hosted and private**.

  4. Select **Add public hostname**.

  5. In the **Domain** dropdown, select the domain that will represent the application. Domains must belong to an active zone in your Cloudflare account. You can use [wildcards](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/app-paths/) to protect multiple parts of an application that share a root path.

Alternatively, to use a [Cloudflare for SaaS custom hostname](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/security/secure-with-access/), select **Switch to custom input** and enter your custom hostname.

  6. Under **Access policies** , add an existing policy or [create a new policy](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/policy-management/) to control who can connect to your application. All Access applications are deny by default -- a user must match an Allow policy before they are granted access.

  7. Configure how users will authenticate:

     1. Select the [identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/) you want to enable for your application.

     2. (Recommended) If you plan to only allow access via a single IdP, turn on **Apply instant authentication**. End users will not be shown the [Cloudflare Access login page](https://developers.cloudflare.com/cloudflare-one/reusable-components/custom-pages/access-login-page/). Instead, Cloudflare will redirect users directly to your SSO login event.

     3. (Optional) Turn on **Authenticate with Cloudflare One Client** to allow users to authenticate to the application using their [ Cloudflare One Client session identity](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/client-sessions/). 
  8. (Optional) Configure [independent MFA](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/mfa-requirements/#configure-independent-mfa-for-an-application) for the application.

  9. In **Session Duration** , choose how often the user's [application token](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/application-token/) should expire.

Cloudflare checks every HTTP request to your application for a valid application token. If the user's application token (and global token) has expired, they will be prompted to reauthenticate with the IdP. For more information, refer to [Session management](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/).

  10. (Optional) Go to the **Additional settings** tab to customize the application experience:

     * **App Launcher customization** : Configure how this application appears to users in the [App Launcher](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/app-launcher/).
     * **Custom block pages** : Choose what users will see when they are denied access to the application.

       * **Cloudflare default** : Reload the [login page](https://developers.cloudflare.com/cloudflare-one/reusable-components/custom-pages/access-login-page/) and display a block message below the Cloudflare Access logo. The default message is `That account does not have access`, or you can enter a custom message.
       * **Redirect URL** : Redirect to the specified website.
       * **Custom page template** : Display a [custom block page](https://developers.cloudflare.com/cloudflare-one/reusable-components/custom-pages/access-block-page/) hosted in Cloudflare One.
     * [**Cross-Origin Resource Sharing (CORS) settings**](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/cors/)
     * [**Cookie settings**](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/#cookie-settings)
     * **401 Response for Service Auth policies** : Return a `401` response code when a user (or machine) makes a request to the application without the correct [service token](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/).
  11. Select **Create**.




Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Apps and Policies Write** permission.

  1. Find the ID of the [reusable Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/policy-management/#create-a-policy) that you want to apply to the application:
         
         cf zero-trust access policies list

  2. (Optional) To limit the [identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/) that users can log in with, find their IDs:
         
         cf zero-trust identity-providers list

  3. Create a JSON file that describes the application:

app.jsonjson
         
         {
         	"name": "Internal wiki",
         	"type": "self_hosted",
         	"destinations": [{ "type": "public", "uri": "wiki.example.com" }],
         	"policies": [{ "id": "<POLICY_ID>", "precedence": 1 }],
         	"allowed_idps": ["<IDP_ID>"],
         	"auto_redirect_to_identity": true,
         	"session_duration": "24h",
         	"app_launcher_visible": true
         }

     * `destinations`: The public hostnames and paths that the application protects, for example `wiki.example.com/admin`. The hostname must belong to a domain in your Cloudflare account. To add more hostnames, add more `public` entries.
     * `policies`: The reusable policies to apply, in order of precedence.
     * `allowed_idps`: The identity providers that users can log in with. If you omit this field, all of your identity providers are allowed.
     * `auto_redirect_to_identity`: Corresponds to **Apply instant authentication**. Requires exactly one identity provider in `allowed_idps`.
     * `session_duration`: How long the [application token](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/#application-session-duration) is valid.
     * `app_launcher_visible`: Whether the application appears in the [App Launcher](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/app-launcher/).
  4. Create the application with [`cf zero-trust access applications create`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-applications-create):
         
         cf zero-trust access applications create --body "$(cat app.json)"

  5. Note the `id` and `aud` in the output. You need the `aud` tag to validate the Access token.




To change the application later, run `cf zero-trust access applications update <APP_ID> --body "$(cat app.json)"`. The update replaces the whole application, so the file must include every setting that you want to keep.

## 2\. Connect your origin to Cloudflare

[Set up a Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/) to publish your internal application. Only users who match your Access policies will be granted access.

Note

We recommend creating an Access application before setting up the tunnel route. If you do not have an Access application in place, the published application will be available to anyone on the Internet.

If your application is already publicly routable, a tunnel is not strictly required. However, you will then need to protect your origin IP using [other methods](https://developers.cloudflare.com/fundamentals/security/protect-your-origin-server/).

## 3\. Validate the Access token

To secure your origin, you must validate the [application token](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/) issued by Cloudflare Access. Token validation ensures that any requests which bypass Cloudflare Access (for example, due to a network misconfiguration) are rejected.

One option is to configure the Cloudflare Tunnel daemon, `cloudflared`, to validate the token on your behalf. This is done by enabling [**Protect with Access**](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/origin-parameters/#access) in your Cloudflare Tunnel settings. Alternatively, if you do not wish to perform automatic validation with Cloudflare Tunnel, you can instead [manually configure your origin](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/) to check all requests for a valid token.

Users can now connect to your self-hosted application after authenticating with Cloudflare Access.

## Make specific paths public

Use a public path override to make a path such as `/health` public without creating a second Access application with a Bypass policy. Configure the override on a public hostname in your existing self-hosted application. Requests that do not match the override are still subject to Access policies.

Caution

Matching requests skip Access authentication and all Access policy checks. They do not fall through to a broader or catch-all Access application. Add overrides only for paths that are safe for anyone to reach.

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Applications**.
  2. Open the menu for your self-hosted application and select **Edit**.
  3. Go to **Destinations**. Under **Public path overrides** , select **Manage public paths**.
  4. For the hostname you want to update, enter a pattern, then select **Add path pattern**. Use `/health` for an exact path or `/assets/*` to match paths under `/assets/`. A pattern does not include an implicit wildcard. To match both `/health` and `/health/`, add them separately.
  5. Select **Apply** , then select **Save** on the application. The override does not take effect until you save the application.
  6. In a private browser window, verify that the public path reaches your origin without an Access prompt and that a path outside the override still requires Access.



To restore Access protection for a path, remove its pattern in **Manage public paths** , select **Apply** , and save the application.

## Partial (CNAME) setup

If your domain uses a [partial (`CNAME`) setup](https://developers.cloudflare.com/dns/zone-setups/partial-setup/), Cloudflare does not manage your DNS zone. You must manually create DNS records at your external provider after adding a published application route to your tunnel.

### Add a published application route

In the tunnel configuration, [add a published application route](https://developers.cloudflare.com/cloudflare-one/networks/routes/add-routes/#add-a-published-application-route) that maps a hostname to your internal service. For example, set the hostname to `app.example.com` and point it to `http://localhost:8080`.

### Create a CNAME record at your DNS provider

In a [full DNS setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/), Cloudflare automatically creates DNS records when you add a published application route to a tunnel. In a partial (`CNAME`) setup, you must add a CNAME record at the DNS provider that hosts your domain (your authoritative DNS provider).

At your external DNS provider, create a CNAME record with the following values:

  * **Name** : The hostname you configured in the tunnel (for example, `app.example.com`)
  * **Target** : `<HOSTNAME>.cdn.cloudflare.net` (for example, `app.example.com.cdn.cloudflare.net`)



Note

The zone apex (for example, `example.com`) cannot use a CNAME record due to [DNS specification restrictions ↗︎](https://datatracker.ietf.org/doc/html/rfc1912#section-2.4). Some DNS providers work around this with [CNAME flattening](https://developers.cloudflare.com/dns/zone-setups/partial-setup/#cname-flattening), which resolves the CNAME at the provider level. If your provider does not support CNAME flattening, use a subdomain instead.

## Product compatibility

When using Access self-hosted applications, the majority of Cloudflare products will be compatible with your application.

However, the following products are not supported:

  * [Automatic Platform Optimization](https://developers.cloudflare.com/automatic-platform-optimization)
  * [Zaraz](https://developers.cloudflare.com/zaraz)
  * [Google tag gateway for advertisers](https://developers.cloudflare.com/google-tag-gateway)



You can disable Zaraz for a specific application - instead of across your entire zone - using a [Configuration Rule](https://developers.cloudflare.com/rules/configuration-rules/) scoped to the application domain.

Google tag gateway is configured at the zone level and cannot be scoped to specific hostnames. To use Access binding cookie on a hostname, disable Google tag gateway for the entire zone.

[PreviousZoom](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/saas-apps/zoom-saas/)[NextManaged OAuth](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
