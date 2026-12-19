---
url: https://developers.cloudflare.com/changelog/product/ohttp-gateway/
title: Cloudflare OHTTP Gateway Changelog | Cloudflare Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:45.086470+00:00
---

# Cloudflare OHTTP Gateway Changelog | Cloudflare Docs

> Source: https://developers.cloudflare.com/changelog/product/ohttp-gateway/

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

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/ohttp-gateway.xml)

Dec 18, 2026

## [Cloudflare's managed OHTTP Gateway is now available](https://developers.cloudflare.com/changelog/post/2026-12-10-ohttp-gateway-launch/)

[Cloudflare OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/)

[Cloudflare OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/) is now available as an add-on to Pro, Business, and Enterprise CDN plans. It implements an [RFC 9458 ↗︎](https://www.rfc-editor.org/rfc/rfc9458.html) Oblivious HTTP (OHTTP) gateway, making the privacy-preserving technology behind [Flo Health's Anonymous Mode ↗︎](https://www.theverge.com/2022/9/14/23351957/flo-period-tracker-privacy-anonymous-mode) and [Apple's Private Cloud Compute ↗︎](https://security.apple.com/documentation/private-cloud-compute/requestflow#Network-transport) more broadly accessible.

Enable OHTTP Gateway on your zone to start receiving encrypted OHTTP requests. The client sends encrypted requests to a third-party relay; the relay forwards them to your zone's OHTTP Gateway. Cloudflare decrypts them without seeing or exposing client IP addresses, and your servers only see plain HTTP. You will pay $5/million requests, with a free tier of 1 million requests/month.

Turn on the OHTTP Gateway in Cloudflare Dashboard or via API:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zone Settings Write`

Enable OHTTP Gatewaybash
    
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/ohttp-gateway" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

Read our [docs](https://developers.cloudflare.com/ohttp/gateway/) for tips on configuring your client and third-party relay. To learn more about OHTTP and why we built a managed Gateway, check out our [announcement blog post ↗︎](https://blog.cloudflare.com/announcing-cloudflare-ohttp-gateway/).
