---
url: https://developers.cloudflare.com/email-service/configuration/mta-sts/
title: Configure MTA-STS \u00b7 Cloudflare Email Service docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:58.395214+00:00
---

# Configure MTA-STS · Cloudflare Email Service docs

> Source: https://developers.cloudflare.com/email-service/configuration/mta-sts/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Email Service](https://developers.cloudflare.com/email-service/)
  3. /Configuration
  4. /Configure MTA-STS



# Configure MTA-STS

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAdd the _mta-sts DNS recordServe the policy fileStart in testing modeNext steps

MTA Strict Transport Security ([MTA-STS ↗︎](https://datatracker.ietf.org/doc/html/rfc8461)) was introduced by email service providers including Microsoft, Google, and Yahoo as a solution to protect against downgrade and on-path attacks in SMTP sessions, as well as solving the lack of security-first communication standards in email.

Suppose that `example.com` is your domain and uses Email Service. The Cloudflare-managed setup uses a `CNAME` to `_mta-sts.mx.cloudflare.net` and the `mta-sts-proxy` Worker, which serves `mode: enforce` immediately.

Test before enforcing

A misconfigured policy in `enforce` mode causes legitimate inbound mail to be rejected. When rolling out MTA-STS on an existing domain, follow Start in testing mode and monitor [TLS-RPT ↗︎](https://datatracker.ietf.org/doc/html/rfc8460) reports before switching to `mode: enforce`.

## Add the `_mta-sts` DNS record

  1. In the Cloudflare dashboard, go to the **Records** page.

[ Go to **Records** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/dns/records)
  2. Create a new `CNAME` record with the name `_mta-sts` that points to Cloudflare's record `_mta-sts.mx.cloudflare.net`. Turn off proxy mode.

![MTA-STS CNAME record](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1862,height=304,format=webp/_astro/mta-sts-record.DbwO-t_X.png)
  3. Confirm that the record was created:
         
         dig txt _mta-sts.example.com
         
         _mta-sts.example.com. 300 IN  CNAME _mta-sts.mx.cloudflare.net.
         _mta-sts.mx.cloudflare.net. 300 IN  TXT "v=STSv1; id=20230615T153000;"

This tells sending mail servers that `example.com` supports MTA-STS.




## Serve the policy file

Next, you need an HTTPS endpoint at `mta-sts.example.com` to serve your policy file. This file defines the mail servers in the domain that use MTA-STS. HTTPS is used here instead of DNS because not everyone uses DNSSEC yet, which avoids another on-path attack vector.

To serve Cloudflare's shared `mode: enforce` policy file using the well-known URI convention, deploy the MTA-STS proxy Worker:

  1. Deploy the MTA-STS proxy Worker to your account:

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/cloudflare/docs-examples/tree/main/workers/mta-sts-proxy)

This Worker proxies `https://mta-sts.mx.cloudflare.net/.well-known/mta-sts.txt`, which always returns `mode: enforce`.

  2. After deploying it, go to the Worker configuration, then **Settings** > **Domains & Routes** > **+Add**. Type the subdomain `mta-sts.example.com`.

![MTA-STS Worker Custom Domain](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1999,height=1148,format=webp/_astro/mta-sts-domain.UfZmAoBe.png)

Confirm that your policy file is working:
         
         curl https://mta-sts.example.com/.well-known/mta-sts.txt
         
         version: STSv1
         mode: enforce
         mx: *.mx.cloudflare.net
         max_age: 86400

This says that your domain `example.com` enforces MTA-STS. Capable email clients deliver email to this domain only over a secure connection to the specified MX servers. If no secure connection can be established, the email is not delivered.




## Start in testing mode

For an existing domain, serve your own policy file with `mode: testing` and publish your own `_mta-sts` `TXT` record before enforcing MTA-STS.

  1. Deploy a Worker that serves a `text/plain` policy with `mode: testing` at `/.well-known/mta-sts.txt`, then attach `mta-sts.example.com` under **Settings** > **Domains & Routes** > **+Add** :
         
         const POLICY = [
         	"version: STSv1",
         	"mode: testing",
         	"mx: *.mx.cloudflare.net",
         	"max_age: 86400",
         ].join("\n");
         
         export default {
         	async fetch(request) {
         		const url = new URL(request.url);
         		if (url.pathname !== "/.well-known/mta-sts.txt") {
         			return new Response("Not found", { status: 404 });
         		}
         
         		return new Response(`${POLICY}\n`, {
         			headers: { "content-type": "text/plain; charset=utf-8" },
         		});
         	},
         };
         
         const POLICY = [
         	"version: STSv1",
         	"mode: testing",
         	"mx: *.mx.cloudflare.net",
         	"max_age: 86400",
         ].join("\n");
         
         export default {
         	async fetch(request): Promise<Response> {
         		const url = new URL(request.url);
         		if (url.pathname !== "/.well-known/mta-sts.txt") {
         			return new Response("Not found", { status: 404 });
         		}
         
         		return new Response(`${POLICY}\n`, {
         			headers: { "content-type": "text/plain; charset=utf-8" },
         		});
         	},
         } satisfies ExportedHandler;

  2. In **DNS** > **Records** , create a `TXT` record named `_mta-sts` instead of a `CNAME` to `_mta-sts.mx.cloudflare.net`:
         
         v=STSv1; id=20260115T000000

Replace `20260115T000000` with your own alphanumeric timestamp.

  3. Verify the policy file and DNS record:
         
         dig TXT _mta-sts.example.com +short
         curl https://mta-sts.example.com/.well-known/mta-sts.txt

  4. Monitor [TLS-RPT ↗︎](https://datatracker.ietf.org/doc/html/rfc8460) reports for a few weeks to confirm that inbound mail delivers over TLS without errors.

  5. Transition to `mode: enforce` using one of these options:

     * **Switch to the Cloudflare-managed policy** : Replace your testing Worker with the `mta-sts-proxy` Worker from Serve the policy file, then replace your `_mta-sts` `TXT` record with an unproxied `CNAME` pointing to `_mta-sts.mx.cloudflare.net`. Ensure the new `id` differs from your testing `id` so senders fetch the updated policy per [RFC 8461 ↗︎](https://datatracker.ietf.org/doc/html/rfc8461#section-3.1).
     * **Keep your custom Worker** : Change `mode: testing` to `mode: enforce` in your Worker, then update the `id=` value in your `_mta-sts` `TXT` record to a new value so sending servers refresh the cached policy per [RFC 8461 ↗︎](https://datatracker.ietf.org/doc/html/rfc8461#section-3.1).



Email Service also supports MTA-STS upstream, which greatly improves security when forwarding your emails to service providers like Gmail, Microsoft, and others.

## Next steps

  * [Email authentication](https://developers.cloudflare.com/email-service/concepts/email-authentication/) — SPF, DKIM, and DMARC reference.
  * [Postmaster](https://developers.cloudflare.com/email-service/reference/postmaster/) — TLS, ARC, and SMTP details for postmasters.
  * [Domain configuration](https://developers.cloudflare.com/email-service/configuration/domains/) — review your domain's DNS records.



[PreviousConfigure subdomains](https://developers.cloudflare.com/email-service/configuration/subdomains/)[NextSend bindings](https://developers.cloudflare.com/email-service/configuration/send-bindings/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/email-service/configuration/mta-sts.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
