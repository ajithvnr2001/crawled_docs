---
url: https://developers.cloudflare.com/changelog/product/cache-reserve/
title: Cache Reserve Changelog | Cloudflare Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.951794+00:00
---

# Cache Reserve Changelog | Cloudflare Docs

> Source: https://developers.cloudflare.com/changelog/product/cache-reserve/

# Changelog

New updates and improvements at Cloudflare.

All products

Product groups

AI

Analytics

Application performance

Application security

Cloudflare One

Consumer services

Core platform

Developer platform

Docs collections

Media

Network security

Privacy

Storage

Products

1.1.1.1 (DNS Resolver)

Access

Agent Lee

Agents

AI Crawl Control

AI Gateway

AI Search

Analytics

API documentation

API Shield

Artifacts

Audit Logs

Automatic Platform Optimization

Basin

Basin Catalog

Basin Pipelines

Basin SQL

Billing

Bots

Browser Isolation

Browser Run

BYOIP

Cache / CDN

Cache Reserve

CASB

Challenges

China Network

Cloud Workload Security

Cloudflare CLI

Cloudflare for SaaS

Cloudflare Fundamentals

Cloudflare Images

Cloudflare Mesh

Cloudflare Network Firewall

Cloudflare OHTTP Gateway

Cloudflare One

Cloudflare One Appliance

Cloudflare One Client

Cloudflare Tunnel

Cloudflare Tunnel for SASE

Cloudflare WAN

Cloudflare Web Analytics

Containers

D1

Data Localization Suite

Data Loss Prevention

Digital Experience Monitoring

DNS

Durable Objects

Email security

Email Service

Flagship

Gateway

Go SDK

Google tag gateway for advertisers

GraphQL Analytics API

Hyperdrive

K2

KV

Load Balancing

Log Explorer

Logpush

Logpush Connectors

Logs

Magic Transit

Monetization Gateway

Multi-Cloud Networking

Network Flow

Network Interconnect

Notifications

Organizations

Pages

Privacy Proxy

Queues

R2

Radar

Realtime

Registrar

Resource Tagging

Risk Score

Rules

Sandboxes

SDK

Secrets Store

Security Center

Security Overview

Spectrum

Speed

SSL/TLS

Stream

Support

Terraform

Turnstile

Vectorize

WAF

Web Search API

Workers

Workers AI

Workers Analytics Engine

Workers for Platforms

Workers VPC

Workflows

Zaraz

No products found.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/cache-reserve.xml)

Dec 16, 2026

## [Cache Reserve storage price increase in 2027](https://developers.cloudflare.com/changelog/post/2026-12-16-cache-reserve-storage-pricing/)

[Cache / CDN](https://developers.cloudflare.com/cache/)[Cache Reserve](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/)

Cloudflare is raising the price of standalone [Cache Reserve](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/) storage from **$0.015 to $0.0185 per GB-month**. Cache Reserve uses R2 to store cached files. The increase reflects higher hardware costs and matches the [price change for R2 Standard storage](https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/).

The timing depends on your subscription:

Subscription | When the price changes  
---|---  
Existing pay-as-you-go | If you subscribed before January 1, 2027, the new rate starts **March 15, 2027**.  
New pay-as-you-go | If you subscribe or resubscribe on or after **January 1, 2027** , you pay the new rate from the start.  
Contract | Your current contract rates apply until renewal.  
  
At the new rate, storing 100 GB for 30 days costs **$1.85 instead of $1.50** , an increase of $0.35. If you store no data, your storage charge stays at $0.

Prices stay at $0.36 per million reads and $4.50 per million writes. This change does not affect [Smart Shield Advanced](https://developers.cloudflare.com/smart-shield/configuration/cache-reserve/).

No action is required. You can [check your usage in the dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/:zone/caching/cache-reserve) or refer to [Cache Reserve pricing](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/#pricing).
