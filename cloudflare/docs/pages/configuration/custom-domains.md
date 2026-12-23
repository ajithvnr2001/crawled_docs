---
url: https://developers.cloudflare.com/pages/configuration/custom-domains/
title: Custom domains \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:49.270294+00:00
---

# Custom domains · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/configuration/custom-domains/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /Configuration
  4. /Custom domains



# Custom domains

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAdd a custom domain Add a custom apex domain Add a custom subdomain Add a custom domain using the APIDelete a custom domainDisable access to *.pages.dev subdomainZone settingsCachingKnown issues CAA records Change DNS entry away from Pages and then back againRelevant resources

When deploying your Pages project, you can point custom domains (or subdomains) to your site. For custom domains on Cloudflare Workers, refer to [Workers Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/).

## Add a custom domain

To add a custom domain:

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select your Pages project > **Custom domains**.

  3. Select **Set up a custom domain**.

  4. Provide the domain that you would like to serve your Cloudflare Pages site on and select **Continue**.


![Adding a custom domain for your Pages project through the Cloudflare dashboard](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1401,height=410,format=webp/_astro/domains.zq4iMU_J.png)

You can attach a custom domain to a Pages project before its first deployment because Cloudflare provisions `<YOUR_SITE>.pages.dev` at project creation. However, the custom domain cannot serve site content until a production deployment exists.

### Add a custom apex domain

If you are deploying to an apex domain (for example, `example.com`), then you will need to add your site as a Cloudflare zone and configure your nameservers.

#### Configure nameservers

To use a custom apex domain (for example, `example.com`) with your Pages project, [configure your nameservers to point to Cloudflare's nameservers](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/). If your nameservers are successfully pointed to Cloudflare, Cloudflare will proceed by creating a CNAME record for you.

### Add a custom subdomain

If you are deploying to a subdomain, it is not necessary for your site to be a Cloudflare zone. You will need to add a custom CNAME record to point the domain to your Cloudflare Pages site. To deploy your Pages project to a custom apex domain, that custom domain must be a zone on the Cloudflare account you have created your Pages project on.

Note

If the zone is on the Enterprise plan, make sure that you [release the zone hold](https://developers.cloudflare.com/fundamentals/account/account-security/zone-holds/#release-zone-holds) before adding the custom domain. A zone hold would prevent the custom subdomain from activating.

#### Add a custom CNAME record

If you do not want to point your nameservers to Cloudflare, you must create a custom CNAME record to use a subdomain with Cloudflare Pages. After logging in to your DNS provider, add a CNAME record for your desired subdomain, for example, `shop.example.com`. This record should point to your custom Pages subdomain, for example, `<YOUR_SITE>.pages.dev`.

Type | Name | Content  
---|---|---  
`CNAME` | `shop.example.com` | `<YOUR_SITE>.pages.dev`  
  
If your site is already managed as a Cloudflare zone and you add the domain through the Cloudflare dashboard, Cloudflare adds the `CNAME` record automatically after you confirm your DNS record.

Note

To ensure a custom domain is added successfully, you must go through the Add a custom domain process described above. Manually adding a custom CNAME record pointing to your Cloudflare Pages site - without first associating the domain (or subdomains) in the Cloudflare Pages dashboard - will result in your domain failing to resolve at the CNAME record address, and display a [`522` error](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-522/).

### Add a custom domain using the API

When you add a custom domain through the Pages REST API (`POST /accounts/{account_id}/pages/projects/{project_name}/domains`), Cloudflare attaches the domain to your Pages project only. Unlike the dashboard workflow, the API does not automatically create a `CNAME` DNS record in your Cloudflare zone.

To route traffic to your Pages project, create the `CNAME` record separately using the [Create DNS Record](https://developers.cloudflare.com/api/resources/dns/subresources/records/methods/create/) API endpoint, pointing your custom domain to `<YOUR_SITE>.pages.dev`.

## Delete a custom domain

To detach a custom domain from your Pages project, you must modify your zone's DNS records.

  1. Go to the **DNS Records** page for your website in the Cloudflare dashboard.

[ Go to **Records** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/dns/records)
  2. Locate your Pages project's CNAME record.

  3. Select **Edit**.

  4. Select **Delete**.

  5. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  6. Select your Pages project.

  7. Go to **Custom domains**.

  8. Select the **three dot icon** next to your custom domain > **Remove domain**.




After completing these steps, your Pages project will only be accessible through the `*.pages.dev` subdomain you chose when creating your project.

## Disable access to `*.pages.dev` subdomain

To disable access to your project's provided `*.pages.dev` subdomain:

  1. Use Cloudflare Access over your previews (`*.{project}.pages.dev`). Refer to [Customize preview deployments access](https://developers.cloudflare.com/pages/configuration/preview-deployments/#customize-preview-deployments-access).

  2. Redirect the `*.pages.dev` URL associated with your production Pages project to a custom domain. You can use the account-level [Bulk Redirect](https://developers.cloudflare.com/rules/url-forwarding/bulk-redirects/) feature to redirect your `*.pages.dev` URL to a custom domain.




## Zone settings

When a [proxied CNAME record](https://developers.cloudflare.com/dns/proxy-status/) points your custom domain to Pages, requests pass through your zone before reaching your Pages project. Your configured Web Application Firewall (WAF), Redirect Rules, Transform Rules, Cache Rules, and Bot Management settings apply according to your plan and configuration.

A block, redirect, or cached response in your zone can end a request before it reaches Pages. Requests that continue to Pages also use Cloudflare-managed Pages settings.

Some settings are managed separately from your zone:

Setting | Pages behavior  
---|---  
Minimum Transport Layer Security (TLS) version and cipher suites | Pages manages the [minimum TLS version](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/minimum-tls/#availability) and [cipher suites](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/cipher-suites/#limitations) for custom domains. You cannot override these settings through your zone. To use your zone's settings, [migrate your site from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/) and configure a [Workers Custom Domain](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/#add-a-custom-domain).  
Browser Integrity Check | Pages can block a request even when you turn off or skip Browser Integrity Check in your zone. Refer to [Browser Integrity Check on Pages](https://developers.cloudflare.com/pages/platform/known-issues/#browser-integrity-check-on-pages).  
Early Hints | Pages enables Early Hints independently of your zone's setting. Refer to [Early Hints](https://developers.cloudflare.com/pages/configuration/early-hints/#disable-early-hints-on-pages).  
  
With a DNS-only record or an external DNS provider, requests do not pass through your zone's HTTP settings. Pages-managed settings still apply.

## Caching

For guidelines on caching, refer to [Caching and performance](https://developers.cloudflare.com/pages/configuration/serving-pages/#caching-and-performance).

## Known issues

### CAA records

Certification Authority Authorization (CAA) records allow you to restrict certificate issuance to specific Certificate Authorities (CAs).

This can cause issues when adding a [custom domain](https://developers.cloudflare.com/pages/configuration/custom-domains/) to your Pages project if you have CAA records that do not allow Cloudflare to issue a certificate for your custom domain.

To resolve this, add the necessary CAA records to allow Cloudflare to issue a certificate for your custom domain.
    
    
    example.com.            300     IN      CAA     0 issue "letsencrypt.org"
    example.com.            300     IN      CAA     0 issue "pki.goog; cansignhttpexchanges=yes"
    example.com.            300     IN      CAA     0 issue "ssl.com"
    example.com.            300     IN      CAA     0 issuewild "letsencrypt.org"
    example.com.            300     IN      CAA     0 issuewild "pki.goog; cansignhttpexchanges=yes"
    example.com.            300     IN      CAA     0 issuewild "ssl.com"

Refer to the [Certification Authority Authorization (CAA) FAQ](https://developers.cloudflare.com/ssl/faq/#caa-records) for more information.

### Change DNS entry away from Pages and then back again

Once a custom domain is set up, if you change the DNS entry to point to something else (for example, your origin), the custom domain will become inactive. If you then change that DNS entry to point back at your Pages project (`<YOUR_SITE>.pages.dev`), anybody using that DNS entry to visit your website will get errors until it becomes active again. If you want to redirect traffic away from your Pages project temporarily instead of changing the DNS entry, it is better to use an [Origin Rule](https://developers.cloudflare.com/rules/origin-rules/) or a [Redirect Rule](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/create-dashboard/) instead.

## Relevant resources

  * [Debugging Pages](https://developers.cloudflare.com/pages/configuration/debugging-pages/) \- Review common errors when deploying your Pages project.



[PreviousBuild watch paths](https://developers.cloudflare.com/pages/configuration/build-watch-paths/)[NextDebugging Pages](https://developers.cloudflare.com/pages/configuration/debugging-pages/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/configuration/custom-domains.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
