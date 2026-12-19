---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-access-oauth-device-flow/
title: OAuth 2.0 Device Authorization Grant for Cloudflare Access \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.485798+00:00
---

# OAuth 2.0 Device Authorization Grant for Cloudflare Access · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-access-oauth-device-flow/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## OAuth 2.0 Device Authorization Grant for Cloudflare Access

[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)[Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now sign in to an Access-protected app from a CLI running over SSH or in a container without forwarding a callback port. The CLI displays a URL and a short code. Open the URL in a browser, confirm the code, and sign in to approve the request. The CLI gets its token without your browser ever needing to connect to it.

The flow uses the standard OAuth 2.0 Device Authorization Grant (RFC 8628), so clients that support it can use the same flow with Access. Access still applies your sign-in policies. If a policy checks device posture or source IP, it checks the device and network you use to approve the sign-in, not the remote machine running the CLI.

For setup instructions and client requirements, refer to [Device authorization grant](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/#device-authorization-grant).
