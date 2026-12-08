---
url: https://developers.cloudflare.com/email-service/examples/email-sending/smtp/
title: Send email over SMTP \u00b7 Cloudflare Email Service docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:27.299900+00:00
---

# Send email over SMTP · Cloudflare Email Service docs

> Source: https://developers.cloudflare.com/email-service/examples/email-sending/smtp/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Email Service](https://developers.cloudflare.com/email-service/)
  3. /…

Examples

  4. /Email sending
  5. /Send email over SMTP



# Send email over SMTP

Send transactional emails over Cloudflare Email Service SMTP using curl, Nodemailer, Python smtplib, or PHPMailer.

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites Send an email Send an email Send with an attachment Error handling Send an email Send to multiple recipients Send with an attachment Error handling Send an emailNext steps

Send transactional emails over Cloudflare Email Service [authenticated SMTP](https://developers.cloudflare.com/email-service/api/send-emails/smtp/) (`smtp.mx.cloudflare.net:465`) from any SMTP-capable language or client.

## Prerequisites

  * A domain onboarded for [Email Sending](https://developers.cloudflare.com/email-service/configuration/domains/).
  * A [Cloudflare API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) with the **Email Sending: Edit** permission. Set it as `CF_API_TOKEN` in your environment. The token is used as the SMTP password; the username is the literal string `api_token`.



### Send an email
    
    
    cat > mail.txt <<EOF
    From: welcome@yourdomain.com
    To: recipient@example.com
    Subject: Welcome to our service!
    
    Thanks for signing up.
    EOF
    
    curl --ssl-reqd \
      --url "smtps://smtp.mx.cloudflare.net:465" \
      --user "api_token:$CF_API_TOKEN" \
      --mail-from "welcome@yourdomain.com" \
      --mail-rcpt "recipient@example.com" \
      --upload-file mail.txt

The sender domain must be onboarded for Email Sending on the account that owns the API token.

Install [Nodemailer ↗︎](https://nodemailer.com/) with `npm install nodemailer`.

### Send an email
    
    
    import nodemailer from "nodemailer";
    
    const transporter = nodemailer.createTransport({
    	host: "smtp.mx.cloudflare.net",
    	port: 465,
    	secure: true, // implicit TLS
    	auth: {
    		user: "api_token",
    		pass: process.env.CF_API_TOKEN,
    	},
    });
    
    const info = await transporter.sendMail({
    	from: '"Acme" <welcome@yourdomain.com>',
    	to: "user@example.com",
    	subject: "Welcome to Acme",
    	text: "Thanks for signing up.",
    	html: "<h1>Welcome to Acme</h1><p>Thanks for signing up.</p>",
    });
    
    console.log("Message sent:", info.messageId);

### Send with an attachment
    
    
    const info = await transporter.sendMail({
    	from: '"Acme Billing" <billing@yourdomain.com>',
    	to: "customer@example.com",
    	subject: "Your invoice",
    	text: "Please find your invoice attached.",
    	attachments: [
    		{
    			filename: "invoice-2026-04.pdf",
    			path: "./invoices/invoice-2026-04.pdf",
    			contentType: "application/pdf",
    		},
    	],
    });

Total message size (including base64-encoded attachments) must not exceed 25 MiB. See [Limits](https://developers.cloudflare.com/email-service/platform/limits/).

### Error handling

Nodemailer rejects the promise with an `Error` whose `.responseCode` reflects the SMTP reply code. See [SMTP response codes](https://developers.cloudflare.com/email-service/api/send-emails/smtp/#response-codes) and [Troubleshooting](https://developers.cloudflare.com/email-service/api/send-emails/smtp/#troubleshooting).
    
    
    try {
    	await transporter.sendMail({
    		/* ... */
    	});
    } catch (err) {
    	console.error(err.responseCode, err.message);
    }

Uses the standard-library [`smtplib` ↗︎](https://docs.python.org/3/library/smtplib.html) (Python 3.8 or later).

### Send an email
    
    
    import os
    import smtplib
    from email.message import EmailMessage
    
    msg = EmailMessage()
    msg["From"] = "Acme <welcome@yourdomain.com>"
    msg["To"] = "user@example.com"
    msg["Subject"] = "Welcome to Acme"
    msg.set_content("Thanks for signing up.")
    msg.add_alternative(
        "<h1>Welcome to Acme</h1><p>Thanks for signing up.</p>",
        subtype="html",
    )
    
    with smtplib.SMTP_SSL("smtp.mx.cloudflare.net", 465) as s:
        s.login("api_token", os.environ["CF_API_TOKEN"])
        s.send_message(msg)

`smtplib.SMTP_SSL` opens an implicit-TLS connection on port `465`, which is what Cloudflare's SMTP endpoint requires. Do not use `smtplib.SMTP` with `starttls()`; `STARTTLS` is not supported.

### Send to multiple recipients

Update the `To` header on `msg` before calling `s.send_message(msg)`. Use `replace_header()` when `To` is already set, because assigning `msg["To"]` a second time raises a `ValueError`:
    
    
    msg.replace_header(
        "To",
        ", ".join([
            "user1@example.com",
            "user2@example.com",
            "user3@example.com",
        ]),
    )

A single SMTP session can deliver to up to 50 `RCPT TO` addresses. Refer to [Limits](https://developers.cloudflare.com/email-service/platform/limits/).

### Send with an attachment

Attach a file to `msg` before calling `s.send_message(msg)`:
    
    
    from pathlib import Path
    
    pdf = Path("invoice-2026-04.pdf").read_bytes()
    msg.add_attachment(
        pdf,
        maintype="application",
        subtype="pdf",
        filename="invoice-2026-04.pdf",
    )

### Error handling

`smtplib` raises subclasses of `smtplib.SMTPException` when an SMTP command fails. Subclasses of `smtplib.SMTPResponseException` (such as `SMTPAuthenticationError` and `SMTPDataError`) attach `.smtp_code` and `.smtp_error`. When the server refuses all recipients during `RCPT TO`, `smtplib` raises `smtplib.SMTPRecipientsRefused` instead. Inspect `.recipients` on that exception to read the `(code, response)` reply for each refused address. Refer to [SMTP response codes](https://developers.cloudflare.com/email-service/api/send-emails/smtp/#response-codes) and [Troubleshooting](https://developers.cloudflare.com/email-service/api/send-emails/smtp/#troubleshooting).
    
    
    try:
        with smtplib.SMTP_SSL("smtp.mx.cloudflare.net", 465) as s:
            s.login("api_token", os.environ["CF_API_TOKEN"])
            s.send_message(msg)
    except smtplib.SMTPAuthenticationError as e:
        print(f"Auth failed: {e.smtp_code} {e.smtp_error!r}")
    except smtplib.SMTPRecipientsRefused as e:
        for recipient, (code, response) in e.recipients.items():
            message = response.decode("utf-8", errors="replace")
            print(f"Recipient refused ({recipient}): {code} {message}")
    except smtplib.SMTPResponseException as e:
        print(f"SMTP error: {e.smtp_code} {e.smtp_error!r}")

### Send an email
    
    
    <?php
    use PHPMailer\PHPMailer\PHPMailer;
    
    require 'vendor/autoload.php';
    
    $mail = new PHPMailer(true);
    $mail->isSMTP();
    $mail->Host       = 'smtp.mx.cloudflare.net';
    $mail->Port       = 465;
    $mail->SMTPSecure = PHPMailer::ENCRYPTION_SMTPS;
    $mail->SMTPAuth   = true;
    $mail->Username   = 'api_token';
    $mail->Password   = getenv('CF_API_TOKEN');
    
    $mail->setFrom('welcome@yourdomain.com', 'Acme');
    $mail->addAddress('recipient@example.com');
    $mail->Subject = 'Welcome to our service!';
    $mail->Body    = 'Thanks for signing up.';
    $mail->send();

## Next steps

  * [SMTP reference](https://developers.cloudflare.com/email-service/api/send-emails/smtp/) — connection details, authentication, response codes, and troubleshooting.
  * [Specify recipients](https://developers.cloudflare.com/email-service/examples/email-sending/recipients/) — multiple recipients, CC and BCC, and named addresses.
  * [Limits](https://developers.cloudflare.com/email-service/platform/limits/) — account, message, and session limits.



[PreviousEmail attachments](https://developers.cloudflare.com/email-service/examples/email-sending/email-attachments/)[NextSync recipient records](https://developers.cloudflare.com/email-service/examples/email-sending/sync-recipient-records/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/email-service/examples/email-sending/smtp.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
