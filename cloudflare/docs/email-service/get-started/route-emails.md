---
url: https://developers.cloudflare.com/email-service/get-started/route-emails/
title: Route emails \u00b7 Cloudflare Email Service docs
method: scrapling+scrapegraph
fetched_at: 2026-12-29T09:16:21.183669+00:00
---

# Route emails · Cloudflare Email Service docs

> Source: https://developers.cloudflare.com/email-service/get-started/route-emails/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Email Service](https://developers.cloudflare.com/email-service/)
  3. /Get started
  4. /Route emails



# Route emails

Set up email routing to forward incoming emails to existing mailboxes or process them with Workers.

Last updated Dec 28, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up your domainRoute your first email Add a destination address Create a routing rule Test your routing rule Prerequisites Create an email processing Worker Configure routing to Worker Test your email routingNext steps

Route incoming emails sent to your domain to existing mailboxes, Workers for processing, or other destinations.

Note

You must be using Cloudflare DNS to use Email Service with your domain. To receive email in a Worker without a domain, turn on its [`workers.dev` email address](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/#workersdev-email-address).

## Set up your domain

Before using Email Routing, configure your domain.

Note

If your domain already has `MX` records from another email provider, onboarding fails with error `2008` ("Non-Cloudflare MX records exist"). Follow [Move to Email Routing from another provider](https://developers.cloudflare.com/email-service/configuration/domains/#move-to-email-routing-from-another-provider) instead of onboarding directly.

  1. In the Cloudflare dashboard, go to **Compute** > **Email Service** > **Email Routing**.

[ Go to **Email Routing** ↗ ](https://dash.cloudflare.com/?to=/:account/email-service/routing)
  2. Select **Onboard Domain**.

  3. Choose a domain from your Cloudflare account. Optionally review the DNS records that Cloudflare will add to your root domain:

     * MX records to route incoming emails to Cloudflare.
     * TXT record for SPF to authorize email routing.
     * TXT record for DKIM to provide authentication for routed emails.
  4. Select **Done**.




Note

DNS changes can take up to 24 hours to propagate globally, but usually complete within 5-15 minutes for domains using Cloudflare DNS.

Once your domain is onboarded, you can start routing emails.

## Route your first email

You can route your first email by setting up routing rules in the dashboard, or by processing emails with Workers.

The simplest way to route emails is forwarding them to existing email addresses.

### Add a destination address

Before you can create a routing rule, add and verify the destination address that will receive the forwarded emails. Destination addresses are managed at the account level and can be reused across domains.

  1. In the Cloudflare dashboard, go to **Compute** > **Email Service** > **Email Routing** > **Destination Addresses**.

[ Go to **Email Routing** ↗ ](https://dash.cloudflare.com/?to=/:account/email-service/routing)
  2. Under **Destination addresses** , enter the email address you want to use as a destination in the inline form and submit it.

  3. Open the verification email Cloudflare sends to that address and select **Verify email address**.




For full details, refer to [Add a destination address](https://developers.cloudflare.com/email-service/configuration/destination-addresses/#add-a-destination-address).

### Create a routing rule

  1. In the Cloudflare dashboard, go to **Compute** > **Email Service** > **Email Routing**.

[ Go to **Email Routing** ↗ ](https://dash.cloudflare.com/?to=/:account/email-service/routing)
  2. Select the domain you want to create an email address for.

  3. Select the **Routing Rules** tab.

  4. Select **Create routing rule**.

  5. Configure your first rule (for instance, forwarding emails to `support@yourdomain.com` to your personal email address):

     * **Email pattern** : Enter the local part of the email (for example, `support` for `support@yourdomain.com`), and select your domain
     * **Action** : Send to an email
     * **Destination** : Your personal email address (for example, `your-email@gmail.com`)
  6. Select **Save**.




### Test your routing rule

Verify that your routing rule is working:

  1. Send an email from another email account to your newly created address (for example, `support@yourdomain.com`). Send from an account that is different from the destination address. Some providers discard messages that appear to come from the same account they are being delivered to.

  2. Check the destination inbox for the forwarded email.

  3. If you do not see the email right away, check your spam folder.




Use Workers to process emails with custom logic before forwarding or responding.

### Prerequisites

Because this Worker calls `message.forward()`, the forwarding address must be a verified destination address on your Cloudflare account. Before you deploy or test the Worker, add and verify the destination address in the Cloudflare dashboard. To add and verify an address, refer to [Add a destination address](https://developers.cloudflare.com/email-service/configuration/destination-addresses/#add-a-destination-address).

### Create an email processing Worker

  1. Create a new Worker project:
         
         npm create cloudflare@latest email-processor

When prompted, select **"Hello World" Worker** as the template. Then navigate to the project directory:
         
         cd email-processor

  2. Install the required package for creating email replies:
         
         npm install mimetext

  3. Add the `nodejs_compat` compatibility flag to your Wrangler configuration file. This is required for the `mimetext` package:
         
         {
         	"compatibility_flags": ["nodejs_compat"],
         }
         
         compatibility_flags = [ "nodejs_compat" ]

  4. Create your email handler in `src/index.ts`:
         
         import { EmailMessage } from "cloudflare:email";
         import { createMimeMessage } from "mimetext";
         
         // ============================================
         // Configuration - Update these values
         // ============================================
         const YOUR_DOMAIN = "yourdomain.com"; // Replace with your verified domain
         const FORWARD_TO_EMAIL = "your-team@example.com"; // Replace with a verified destination address on your account
         
         export default {
         	async email(message, env, ctx): Promise<void> {
         		const sender = message.from;
         		const recipient = message.to;
         		const subject = message.headers.get("subject") || "";
         
         		console.log(
         			`Processing email from ${sender} to ${recipient} with subject ${subject}`,
         		);
         
         		// Route based on recipient
         		if (recipient.includes("support@")) {
         			// Send auto-reply when the incoming email has a Message-ID
         			const messageId = message.headers.get("Message-ID");
         			if (messageId) {
         				const msg = createMimeMessage();
         				// Email Service populates References automatically to preserve the full thread chain
         				msg.setHeader("In-Reply-To", messageId);
         				msg.setSender({
         					name: "Support Team",
         					addr: `support@${YOUR_DOMAIN}`,
         				});
         				msg.setRecipient(message.from);
         				msg.setSubject(`Re: ${subject}`);
         
         				// Add plain text version
         				msg.addMessage({
         					contentType: "text/plain",
         					data: "Thank you for contacting support. Your ticket number is 123.\n\nA member of our support team will get back to you shortly.",
         				});
         
         				// Add HTML version
         				msg.addMessage({
         					contentType: "text/html",
         					data: "<p>Thank you for contacting support. Your ticket number is <strong>123</strong>.</p><p>A member of our support team will get back to you shortly.</p>",
         				});
         
         				const replyMessage = new EmailMessage(
         					`support@${YOUR_DOMAIN}`,
         					message.from,
         					msg.asRaw(),
         				);
         
         				await message.reply(replyMessage);
         			}
         
         			// Forward to support team
         			await message.forward(FORWARD_TO_EMAIL);
         		} else {
         			// Default: forward to admin
         			await message.forward(FORWARD_TO_EMAIL);
         		}
         	},
         } satisfies ExportedHandler<Env>;

Update configuration

Before deploying, update the constants at the top of the file:

     * `YOUR_DOMAIN`: Your verified domain from the Cloudflare dashboard
     * `FORWARD_TO_EMAIL`: A verified destination address on your Cloudflare account

Calls to `message.forward()` fail if `FORWARD_TO_EMAIL` is not verified on your account. To add and verify an address, refer to [Add a destination address](https://developers.cloudflare.com/email-service/configuration/destination-addresses/#add-a-destination-address).

To simulate incoming email before deploying, [test your Email Routing Worker locally](https://developers.cloudflare.com/email-service/observability/local-development/routing/).

  5. Deploy your Worker:
         
         npm run deploy




### Configure routing to Worker

  1. In the Cloudflare dashboard, go to **Compute** > **Email Service** > **Email Routing**.

[ Go to **Email Routing** ↗ ](https://dash.cloudflare.com/?to=/:account/email-service/routing)
  2. Select the domain you want to configure routing for.

  3. Select the **Routing Rules** tab.

  4. Select **Create routing rule**.

  5. Configure Worker routing:

     * **Email pattern** : Enter the local part of the email (for example, `support` for `support@yourdomain.com`), and select your domain
     * **Action** : Send to a Worker
     * **Worker** : Select your `email-processor` Worker
  6. Select **Save**.




### Test your email routing

After configuring the routing rule, test that it works:

  1. Send an email from your personal email account to the address you configured (for example, `support@yourdomain.com`).

  2. Check your `FORWARD_TO_EMAIL` inbox for the forwarded email.

  3. If the recipient email was `support@`, you should also receive an auto-reply at your personal email address.




## Next steps

Now that you can route emails, explore advanced features:

  * **[Send outbound emails](https://developers.cloudflare.com/email-service/get-started/send-emails/)** \- Send emails from your applications
  * **[API reference](https://developers.cloudflare.com/email-service/api/route-emails/)** \- Complete routing API documentation
  * **[Examples](https://developers.cloudflare.com/email-service/examples/)** \- Real-world routing patterns



[PreviousSend emails](https://developers.cloudflare.com/email-service/get-started/send-emails/)[NextEmail lifecycle](https://developers.cloudflare.com/email-service/concepts/email-lifecycle/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/email-service/get-started/route-emails.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
