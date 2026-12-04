---
url: https://developers.cloudflare.com/changelog/post/2026-12-03-basin-catalog-object-rbac/
title: Basin Catalog now supports object-level role-based access control \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:41.878086+00:00
---

# Basin Catalog now supports object-level role-based access control · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-03-basin-catalog-object-rbac/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 3, 2026

## Basin Catalog now supports object-level role-based access control

[Basin Catalog](https://developers.cloudflare.com/basin-catalog/)[Basin](https://developers.cloudflare.com/basin/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Basin Catalog](https://developers.cloudflare.com/basin-catalog/) now supports object-level role-based access control (RBAC). You can scope account member policies and Account API tokens to specific catalogs, namespaces, tables, and views, instead of every catalog in your account.

Previously, Basin Catalog permissions applied to all catalogs in an account. Object-level access lets you follow the principle of least privilege. For example, you can give an analytics team read access to one namespace, and give an ingestion pipeline write access to only the tables it updates.

![Basin Catalog object picker in a permission policy, filtered to show the tables in a catalog](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2810,height=1586,format=webp/_astro/basin-rbac-picker.BzpB1YXK.png)

The update includes:

  * **New roles** — Assign **Basin Catalog Object Reader** or **Basin Catalog Object Editor** to account members. Account API tokens use the **Basin Catalog Object** permission with **Read** or **Edit** access.
  * **New scopes** — Select **Individual Basin Catalog objects** as the scope of a member policy, or **Specified Basin Catalog Objects** as the scope of an Account API token.



Object-level grants authorize catalog metadata operations only. To read or write table data, the member or token also needs R2 storage permissions on the bucket that stores the catalog.

For more information, refer to [Role-based access control](https://developers.cloudflare.com/basin-catalog/platform/role-based-access-control/).
