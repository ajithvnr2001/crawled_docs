---
url: https://developers.cloudflare.com/changelog/product/google-tag-gateway/
title: Google tag gateway for advertisers Changelog | Cloudflare Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.885165+00:00
---

# Google tag gateway for advertisers Changelog | Cloudflare Docs

> Source: https://developers.cloudflare.com/changelog/product/google-tag-gateway/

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

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/google-tag-gateway.xml)

Dec 18, 2026

## [Turn off Google tag gateway for specific hostnames with Configuration Rules](https://developers.cloudflare.com/changelog/post/2026-12-18-disable-google-tag-gateway/)

[Google tag gateway for advertisers](https://developers.cloudflare.com/google-tag-gateway/)[Rules](https://developers.cloudflare.com/rules/)

[Configuration Rules](https://developers.cloudflare.com/rules/configuration-rules/) now include a [Disable Google tag gateway](https://developers.cloudflare.com/rules/configuration-rules/settings/#disable-google-tag-gateway) setting, so you can choose which hostnames in a zone use [Google tag gateway for advertisers](https://developers.cloudflare.com/google-tag-gateway/).

Google tag gateway is configured for the whole zone, and until now it applied to every hostname. If some of your hostnames run their own Google Tag Manager setup, you can keep Google tag gateway enabled for the zone and create a configuration rule that turns it off where it should not run. On matching requests, Google tag gateway does not inject the tag and does not proxy requests to the measurement path.

For example, a rule with this expression and the Disable Google tag gateway setting keeps Google tag gateway running only on `shop.example.com`:
    
    
    (http.host ne "shop.example.com")

The setting is available on all plans, in the dashboard and through the API (`"disable_google_tag_gateway": true`). If your own page code loads the Google tag from a hostname's measurement path, keep Google tag gateway on for that hostname; otherwise those requests go to your origin and the tags stop reporting.

For details, refer to [Zone-level configuration](https://developers.cloudflare.com/google-tag-gateway/#zone-level-configuration).
