---
url: https://developers.cloudflare.com/changelog/post/2026-12-10-self-serve-recovery-domain-verification/
title: Recover access to your User Profile with domain verification \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-12T16:41:41.006525+00:00
---

# Recover access to your User Profile with domain verification · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-10-self-serve-recovery-domain-verification/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 10, 2026

## Recover access to your User Profile with domain verification

[Cloudflare Fundamentals](https://developers.cloudflare.com/fundamentals/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

If you lose your two-factor authentication (2FA) device and backup codes, you can now recover your Cloudflare user profile by verifying ownership of a domain you control, without contacting Support.

You can use domain verification if you have at least one active zone in your personal account or in an account where you are a Super Administrator. Domain verification is not available if you are a member of an Enterprise account.

![Choosing between billing details and domain verification during recovery](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=3016,height=1396,format=webp/_astro/2026-12-10-recovery-choose-method.Dl8fg1ak.png)

#### What's new

  * **Choose a verification method** : After you confirm ownership of your email address with a one-time code, choose **Billing details** or **Domain verification**.

  * **Domain verification** : Cloudflare provides the active zones you can use, each with a unique, single-use token. To show that you control one of those domains, publish its token in one of two ways:

    * Create a file at `/cf-2fa-verify.txt` that contains only the token.
    * Add `<meta name="cf-2fa-verify" content="YOUR_TOKEN">` to the `<head>` of the domain's homepage.

Cloudflare checks the domain and its `www` subdomain, over HTTPS or HTTP. After you publish the token, select **Verify domain**. You have 36 hours to publish the token and verify the domain.

  * **24-hour cooling-off period** : After verification, there is a 24-hour wait before Cloudflare removes 2FA from your profile. Cloudflare emails you a cancellation link in case you did not request recovery.


![Verify your domain page with the file path and verification token](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=934,height=1122,format=webp/_astro/2026-12-10-recovery-verify-domain.CoOJw8NN.png)

To start recovery, select **Trouble Signing In** on the Cloudflare dashboard login page or go directly to the [Recovery center ↗︎](https://dash.cloudflare.com/account-recovery).

For more information, refer to [Account recovery](https://developers.cloudflare.com/fundamentals/user-profiles/account-recovery/) and [Two-factor authentication](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/).
