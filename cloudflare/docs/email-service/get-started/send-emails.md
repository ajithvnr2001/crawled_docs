---
url: https://developers.cloudflare.com/email-service/get-started/send-emails/
title: Send emails \u00b7 Cloudflare Email Service docs
method: scrapling+scrapegraph
fetched_at: 2026-12-29T09:16:21.128655+00:00
---

# Send emails · Cloudflare Email Service docs

> Source: https://developers.cloudflare.com/email-service/get-started/send-emails/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Email Service](https://developers.cloudflare.com/email-service/)
  3. /Get started
  4. /Send emails



# Send emails

Send your first email using the Workers binding, the REST API, or SMTP.

Last updated Dec 28, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up your domainSend your first emailNext steps

Send emails from your applications using Cloudflare Email Service. You can use the **Workers binding** for applications built on Cloudflare Workers, the **REST API** from any platform, or **SMTP** from any SMTP-capable application or mail client.

Note

You must be using Cloudflare DNS to use Email Service with your domain. To send email from a Worker without a domain, use an address at `<YOUR_SUBDOMAIN>.workers.dev`. You can only send to [verified destination addresses](https://developers.cloudflare.com/email-service/configuration/destination-addresses/).

## Set up your domain

Before using Email Sending, configure your domain.

  1. In the Cloudflare dashboard, go to **Compute** > **Email Service** > **Email Sending**.

[ Go to **Email Sending** ↗ ](https://dash.cloudflare.com/?to=/:account/email-service/sending)
  2. Select **Onboard Domain**.

  3. Choose a domain from your Cloudflare account. Optionally review the DNS records that Cloudflare adds for your sending domain (`<DOMAIN>`):

     * `MX` records on `cf-bounce.<DOMAIN>` to route bounce emails to Cloudflare.
     * `TXT` record for SPF on `cf-bounce.<DOMAIN>` to authorize sending emails.
     * `TXT` record for DKIM on `cf-bounce._domainkey.<DOMAIN>` to authenticate emails sent from your domain.
     * `TXT` record for DMARC on `_dmarc.<DOMAIN>` (`v=DMARC1; p=reject;`). Cloudflare adds this record only if no DMARC record already exists, and leaves existing DMARC records unchanged.
  4. Select **Done**.




Note

DNS changes can take up to 24 hours to propagate globally, but usually complete within 5-15 minutes for domains using Cloudflare DNS.

Once your domain is onboarded, you can start sending emails.

## Send your first email

You can send your first email using the Workers binding, the REST API, or SMTP.

Note

On the Workers Free plan, you can send only to [verified destination addresses](https://developers.cloudflare.com/email-service/configuration/destination-addresses/) in your account. Before you send a test email, [add and verify](https://developers.cloudflare.com/email-service/configuration/destination-addresses/#add-a-destination-address) the address that receives it.

If you are building on Cloudflare Workers, you can use the Workers binding for native email sending. Start by creating a new Worker project.

  1. Create a new Worker project:

npmyarnpnpm
         
         npm create cloudflare@latest -- email-service-tutorial
         
         yarn create cloudflare email-service-tutorial
         
         pnpm create cloudflare@latest email-service-tutorial

When prompted, select **"Hello World" Worker** as the template.

  2. Add the email binding to your Wrangler configuration file:
         
         {
         	"send_email": [
         		{
         			"name": "EMAIL",
         			"remote": true,
         		},
         	],
         }
         
         [[send_email]]
         name = "EMAIL"
         remote = true

  3. Generate TypeScript types for your bindings so that `Env` includes `EMAIL`:

npmyarnpnpm
         
         npm run cf-typegen
         
         yarn run cf-typegen
         
         pnpm run cf-typegen

  4. Create your Worker code in `src/index.ts`:
         
         // Configuration - Update these values
         const YOUR_DOMAIN = "yourdomain.com"; // Replace with your verified domain
         const RECIPIENT_EMAIL = "recipient@example.com"; // Replace with your email to receive test emails
         
         export default {
         	async fetch(request: Request, env: Env): Promise<Response> {
         		// Send a welcome email
         		const response = await env.EMAIL.send({
         			to: RECIPIENT_EMAIL,
         			from: `welcome@${YOUR_DOMAIN}`,
         			subject: "Welcome to our service!",
         			html: "<h1>Welcome!</h1><p>Thanks for signing up.</p>",
         			text: "Welcome! Thanks for signing up.",
         		});
         
         		return new Response(`Email sent: ${response.messageId}`);
         	},
         } satisfies ExportedHandler<Env>;

  5. Use `npx wrangler dev` to develop your Worker project and send emails. This runs your code locally while connecting to Cloudflare Email Service (using [remote bindings](https://developers.cloudflare.com/workers/local-development/#remote-bindings)).
         
         npx wrangler dev
         # ⎔ Starting remote preview...
         # Total Upload: 24.96 KiB / gzip: 6.17 KiB
         # [wrangler:info] Ready on http://localhost:8787

  6. Deploy your Worker:
         
         npm run deploy




After deploying, test that your Worker can send emails:

  1. Visit your Worker URL in a browser (shown in the deploy output, for example: `https://email-service-tutorial.<your-subdomain>.workers.dev`).
  2. You should see a response like `Email sent: <message-id>`.
  3. Check the inbox for the email address you specified in `RECIPIENT_EMAIL`. If you do not see the email, check your spam folder.



Send an email with a single `curl` command. Replace `{account_id}` with your [Cloudflare account ID](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/) and `<API_TOKEN>` with an [API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/).
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/send" \
      --header "Authorization: Bearer <API_TOKEN>" \
      --header "Content-Type: application/json" \
      --data '{
        "to": "recipient@example.com",
        "from": "welcome@yourdomain.com",
        "subject": "Welcome to our service!",
        "html": "<h1>Welcome!</h1><p>Thanks for signing up.</p>",
        "text": "Welcome! Thanks for signing up."
      }'

A successful response returns the message ID and recipient outcome lists for delivered, bounced, queued, and suppressed recipients:
    
    
    {
    	"success": true,
    	"errors": [],
    	"messages": [],
    	"result": {
    		"message_id": "<aB3xK9mP2qR5sT8uV0wX1yZ4cD6fG7hJ9kL0@example.com>",
    		"delivered": ["recipient@example.com"],
    		"permanent_bounces": [],
    		"queued": [],
    		"suppressed_recipients": []
    	}
    }

For more details, refer to the [REST API reference](https://developers.cloudflare.com/email-service/api/send-emails/rest-api/).

Send an email with a single `curl` command. Replace `<API_TOKEN>` with a [Cloudflare API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) that has the **Email Sending: Edit** [permission](https://developers.cloudflare.com/fundamentals/api/reference/permissions/#account-permissions), and replace the `--mail-from` and `--mail-rcpt` addresses with your own.
    
    
    cat > mail.txt <<EOF
    From: welcome@yourdomain.com
    To: recipient@example.com
    Subject: Welcome to our service!
    
    Thanks for signing up.
    EOF
    
    curl --ssl-reqd \
      --url "smtps://smtp.mx.cloudflare.net:465" \
      --user "api_token:<API_TOKEN>" \
      --mail-from "welcome@yourdomain.com" \
      --mail-rcpt "recipient@example.com" \
      --upload-file mail.txt

The sender domain (`welcome@yourdomain.com`) must be onboarded for [Email Sending](https://developers.cloudflare.com/email-service/configuration/domains/) on the account that owns the API token.

For connection details, authentication, response codes, and language-specific examples, see the [SMTP reference](https://developers.cloudflare.com/email-service/api/send-emails/smtp/).

## Next steps

Now that you can send emails, explore advanced features:

  * **[Route incoming emails](https://developers.cloudflare.com/email-service/get-started/route-emails/)** \- Process emails sent to your domain
  * **[API reference](https://developers.cloudflare.com/email-service/api/send-emails/)** \- Complete API documentation
  * **[Examples](https://developers.cloudflare.com/email-service/examples/)** \- Real-world implementation patterns



[PreviousOverview](https://developers.cloudflare.com/email-service/)[NextRoute emails](https://developers.cloudflare.com/email-service/get-started/route-emails/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/email-service/get-started/send-emails.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
