---
url: https://developers.cloudflare.com/changelog/product/graphql-api/
title: GraphQL Analytics API Changelog | Cloudflare Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:45.140408+00:00
---

# GraphQL Analytics API Changelog | Cloudflare Docs

> Source: https://developers.cloudflare.com/changelog/product/graphql-api/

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

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/graphql-api.xml)

Dec 18, 2026

## [JWT discovery analytics for post-quantum readiness](https://developers.cloudflare.com/changelog/post/2026-12-18-jwt-discovery/)

[SSL/TLS](https://developers.cloudflare.com/ssl/)[GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/)[Analytics](https://developers.cloudflare.com/analytics/)

JSON Web Tokens (JWTs) carry claims about users or services that applications use for sign-in and API access, and are authenticated and integrity-protected via a signature from their issuer. JWTs support a range of signature algorithms, including `HS256` (which uses HMAC), `RS256` (which uses RSA), `ES256` (which uses P-256 ECDSA), and `ML-DSA-44` (which uses the post-quantum ML-DSA signature algorithm).

To support migration from RSA and ECDSA to post-quantum cryptography, the GraphQL Analytics API now exposes JWT discovery through `accounts.jwtDiscoveryAdaptiveGroups`. This allows you to inventory the issuers and the signing algorithms they use in JWTs across your account.

Identify JWTs by hostname, token location, signing algorithm, and audience, then track usage over time. For tokens issued by third-party identity providers or partners, use this inventory to identify dependencies and coordinate post-quantum migration plans.

This query groups estimated occurrences by declared issuer and algorithm:
    
    
    query JwtIssuerInventory($accountTag: string, $start: string, $end: string) {
    	viewer {
    		accounts(filter: { accountTag: $accountTag }) {
    			jwtDiscoveryAdaptiveGroups(
    				limit: 100
    				filter: { datetime_geq: $start, datetime_lt: $end }
    				orderBy: [count_DESC]
    			) {
    				count
    				dimensions {
    					issuer
    					algorithm
    				}
    			}
    		}
    	}
    }

Discovery samples **1% of all requests** and reports JWT occurrences only from sampled requests receiving **2xx responses**. Returned counts already account for sampling. Queries support a 15-day lookback, seven-day windows, and up to 1,000 result groups.

A successful response does not establish that the application processed or authenticated the JWT. Issuer and algorithm declarations remain unverified; discovery does not verify signatures or certify post-quantum readiness.

For setup instructions and migration workflows, refer to [Assess JWT post-quantum readiness](https://developers.cloudflare.com/ssl/post-quantum-cryptography/jwt-discovery/).
