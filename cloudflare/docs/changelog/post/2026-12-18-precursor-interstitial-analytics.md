---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-precursor-interstitial-analytics/
title: Precursor adds interstitial outcome charts \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.749089+00:00
---

# Precursor adds interstitial outcome charts · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-precursor-interstitial-analytics/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Precursor adds interstitial outcome charts

[Bots](https://developers.cloudflare.com/bots/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now view Precursor Interstitial outcomes in the Cloudflare dashboard under **Security** > **Analytics** > **Sessions**. These charts help you measure how often visitors see an interstitial Challenge, whether they pass or fail it, and which paths would be affected if you change your **Show Interstitial** setting or **Interstitial Rules**.

Three new charts are available on the **Sessions** tab for time ranges within the last 7 days across all plans:

  * **Interstitials shown over time** : Tracks requests where Cloudflare showed a Precursor Interstitial, split by **Passed** (the visitor completed the interstitial) and **Failed** (the visitor failed the interstitial or left it unsolved). Compare the share of interstitials visitors passed before and after an interstitial rule change.

![Interstitials shown over time chart showing total interstitials shown, passed, and failed](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1090,height=574,format=webp/_astro/precursor-interstitials-shown.iVXpNipt.png)

  * **Interstitials not shown over time** : Tracks requests where Cloudflare did not show an interstitial, split by **Bypassed** (the request already had valid Precursor clearance) and **Suppressed** (the request had no valid clearance and the **Show Interstitial** setting was off). Use the suppressed count to estimate how many requests might receive an interstitial if you turn on **Show Interstitial**.

![Interstitials not shown over time chart showing total bypassed and suppressed requests](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1090,height=572,format=webp/_astro/precursor-interstitials-not-shown.BU3b1wwm.png)

  * **Interstitial outcomes by path** : Ranks top request paths by total requests and shows the breakdown across all four outcomes. Use this view to identify which endpoints trigger or suppress interstitials before adjusting your **Interstitial Rules**.

![Interstitial outcomes by path chart showing top request paths split by interstitial outcome](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1090,height=336,format=webp/_astro/precursor-interstitial-outcomes-by-path.D5ZVwMtZ.png)

For more information, refer to the [Precursor documentation](https://developers.cloudflare.com/cloudflare-challenges/precursor/#visibility-in-security-analytics).
