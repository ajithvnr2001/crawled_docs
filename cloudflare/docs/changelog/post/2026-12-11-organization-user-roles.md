---
url: https://developers.cloudflare.com/changelog/post/2026-12-11-organization-user-roles/
title: Organization user roles \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:44.035955+00:00
---

# Organization user roles · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-11-organization-user-roles/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 11, 2026

## Organization user roles

[Cloudflare Fundamentals](https://developers.cloudflare.com/fundamentals/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare Organizations now integrates with Cloudflare's role based access control (RBAC) model. Previously, Organization administrators implicitly received Super Administrator permission to the Organization and all accounts within it.

Going forward, Organization permissions are assigned using explicit role assignments with explicit scopes. Roles are segmented into Organization-scoped roles which govern Organization-owned resources, and account-scoped roles which can be targeted at all accounts or a subset of accounts within the Organization. This revised approach allows maximum flexibility, and enables the principle of least privilege. Cloudflare's RBAC model is additive, so users' effective permissions are the union of all the permissions they have been assigned.

Note

If you were assigned as an Organization Super Administrator before the addition of this feature, your membership was backfilled with explicit roles for Organization Super Administrator and account Super Administrator. POSTs to the `/organizations/{organization_id}/members` endpoint which lack a "policies" object will be automatically set with roles for Organization Super Administrator and account Super Administrator to match legacy behavior.

For more information, refer to [Roles](https://developers.cloudflare.com/fundamentals/manage-members/roles/).
