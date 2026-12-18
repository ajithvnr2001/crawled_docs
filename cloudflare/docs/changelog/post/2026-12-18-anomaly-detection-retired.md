---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-anomaly-detection-retired/
title: Legacy Anomaly Detection engine retired for Bot Management \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:56.546090+00:00
---

# Legacy Anomaly Detection engine retired for Bot Management · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-anomaly-detection-retired/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Legacy Anomaly Detection engine retired for Bot Management

[Bots](https://developers.cloudflare.com/bots/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare has retired the legacy **Anomaly Detection** engine for Enterprise Bot Management. New Enterprise zones had already stopped onboarding to this engine, and remaining zones no longer receive baseline-based Anomaly Detection scores.

Existing security rules, dashboards, and Logpush jobs continue to work with no breaking changes. The **Anomaly detection** (`Behavioral Analysis`) score source remains active for newer behavioral detections, such as scraping and account takeover detections.

#### Who may need to take action

Only Enterprise Bot Management customers who previously had the legacy Anomaly Detection engine enabled on a zone and do not have **Auto-update machine learning** enabled (meaning the zone is still on a fixed machine learning model instead of [Adaptive Intelligence](https://developers.cloudflare.com/bots/concepts/bot-detection-engines/#adaptive-intelligence-business-and-enterprise)) may need to update their configuration.

#### How to check

  1. **Check for legacy Anomaly Detection traffic** : Open [Security Analytics](https://developers.cloudflare.com/waf/analytics/security-analytics/) and filter by **Bot score source** = **Anomaly detection** and **Bot score** = `1` (or check `BotScoreSrc` and `BotScore` in your HTTP request logs).
  2. **Check your machine learning setting** : Go to **Security** > **Settings** , filter by **Bot traffic** , open **Bot Management** , and check whether **Auto-update machine learning** is turned on under **Configurations**.



#### What to do

Turn on **Auto-update machine learning** under **Security** > **Settings** > **Bot Management** > **Configurations** so your zone automatically receives the latest Adaptive Intelligence updates. Traffic that previously received a score of `1` from legacy Anomaly Detection may now receive machine learning scores between `2` and `99` instead (other engines, such as Heuristics, continue to assign a score of `1`). Monitor your traffic in [Security Analytics](https://developers.cloudflare.com/waf/analytics/security-analytics/) and adjust your bot score thresholds if needed.

For more information, refer to [Bot detection engines](https://developers.cloudflare.com/bots/concepts/bot-detection-engines/) and [Bot score](https://developers.cloudflare.com/bots/concepts/bot-score/).
