---
url: https://developers.cloudflare.com/changelog/product/observability/
title: Cloudflare Observability Changelog | Cloudflare Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:15.976568+00:00
---

# Cloudflare Observability Changelog | Cloudflare Docs

> Source: https://developers.cloudflare.com/changelog/product/observability/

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

Cloudflare Observability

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

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/observability.xml)

Dec 21, 2026

## [New Observability and Dashboards roles](https://developers.cloudflare.com/changelog/post/2026-12-21-observability-and-dashboards-roles/)

[Cloudflare Observability](https://developers.cloudflare.com/observability/)[Analytics](https://developers.cloudflare.com/analytics/)[Cloudflare Fundamentals](https://developers.cloudflare.com/fundamentals/)

You can now give account members and API tokens access to observability data and [custom dashboards](https://developers.cloudflare.com/analytics/custom-dashboards/) without assigning broader roles such as Administrator, Analytics, Workers. Use the three new account-scoped roles to grant only the access that teams need to monitor, investigate, or build dashboards.

Role | Available as | Grants  
---|---|---  
Observability Read | Member role and API token permission | Read access to account and zone analytics, custom dashboards, Workers analytics, Workers Observability, Zone Observability, and Logpush jobs, and notifications.  
Observability Write | Member role and API token permission | Everything in Observability Read, plus create, edit, and delete access for custom dashboards, Workers Observability, Zone Observability, logs, Logpush jobs, and notifications.  
Dashboards | Member role | Create, edit, and delete custom dashboards, and view account and zone analytics.  
  
To get started, assign a role from the **Analytics & Logs** category when you [add or edit an account member](https://developers.cloudflare.com/fundamentals/manage-members/manage/), or select the Observability Read or Observability Write account permission when you [create an API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/).

Note

Observability Read and Observability Write are account-scoped, so their zone permissions apply to every zone in the account. To limit an API token to specific zones, use the zone-level **Zone Observability** and **Logs** permissions instead.

For more information, refer to [Roles](https://developers.cloudflare.com/fundamentals/manage-members/roles/) and [API token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/).
