---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-oauth-permission-grants/
title: Review and revoke OAuth permission grants \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.779668+00:00
---

# Review and revoke OAuth permission grants · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-oauth-permission-grants/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Review and revoke OAuth permission grants

[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare One's **Permission grants** page helps you find third-party OAuth applications connected to your Google Workspace and Microsoft 365 integrations. You can see which users authorized an application, review its permissions, and revoke selected grants when access is no longer needed.

To revoke access:

  1. In the Cloudflare One dashboard, go to **Team & Resources** > **Permission grants** and select an application.
  2. Under **Users with access** , select the users whose grants you want to revoke. For Microsoft 365, you can also select individual resource grants.
  3. Review the selected grants and their permissions, then select **Revoke access**.



Revocation applies to the entire selected grant, not individual permissions within it. Other grants, including Microsoft tenant-wide consent, may continue to provide access. A submitted request does not mean revocation has completed, and a revoked grant may remain visible until the integration inventory refreshes.

To connect an integration, refer to [Cloud and SaaS integrations](https://developers.cloudflare.com/cloudflare-one/integrations/cloud-and-saas/).
