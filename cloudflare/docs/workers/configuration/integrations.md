---
url: https://developers.cloudflare.com/workers/configuration/integrations/
title: Integrations \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:51.499877+00:00
---

# Integrations · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/configuration/integrations/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /[Configuration](https://developers.cloudflare.com/workers/configuration/)
  4. /Integrations



# Integrations

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewTypes of integrationsHow to use integrationsTips and best practices

One of the key features of Cloudflare Workers is the ability to integrate with other services and products. In this document, we will explain the types of integrations available with Cloudflare Workers and provide step-by-step instructions for using them.

## Types of integrations

Cloudflare Workers offers several types of integrations, including:

  * [Databases](https://developers.cloudflare.com/workers/databases/): Cloudflare Workers can be integrated with a variety of databases, including SQL and NoSQL databases. This allows you to store and retrieve data from your databases directly from your Cloudflare Workers code.
  * [APIs](https://developers.cloudflare.com/workers/configuration/integrations/apis/): Cloudflare Workers can be used to integrate with external APIs, allowing you to access and use the data and functionality exposed by those APIs in your own code.
  * [Third-party services](https://developers.cloudflare.com/workers/configuration/integrations/external-services/): Cloudflare Workers can be used to integrate with a wide range of third-party services, such as payment gateways, authentication providers, and more. This makes it possible to use these services in your Cloudflare Workers code.



## How to use integrations

To use any of the available integrations:

  * Determine which integration you want to use and make sure you have the necessary accounts and credentials for it.
  * In your Cloudflare Workers code, import the necessary libraries or modules for the integration.
  * Use the provided APIs and functions to connect to the integration and access its data or functionality.
  * Authenticate securely: for services that support OpenID Connect (OIDC) workload identity federation — such as AWS, Google Cloud, Anthropic, OpenAI, or other OIDC providers — use [Federated credentials (OIDC)](https://developers.cloudflare.com/workers/configuration/federated-credentials/) instead of static keys. For services that require static API keys, store them using [`wrangler secret put <KEY>`](https://developers.cloudflare.com/workers/wrangler/commands/general/#secret).



## Tips and best practices

To help you get the most out of using integrations with Cloudflare Workers:

  * Secure your integrations and protect sensitive data. Prefer short-lived [Federated credentials (OIDC)](https://developers.cloudflare.com/workers/configuration/federated-credentials/) over static API keys where supported, ensure you use secure authentication and authorization, and verify the libraries you import.
  * Use [caching](https://developers.cloudflare.com/workers/reference/how-the-cache-works) to improve performance and reduce the load on an external service.
  * Split your Workers into service-oriented architecture using [Service bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/) to make your application more modular, easier to maintain, and more performant.
  * Use [Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/) when communicating with external APIs and services, which create a DNS record on your behalf and treat your Worker as an application instead of a proxy.



[PreviousEnvironment variables](https://developers.cloudflare.com/workers/configuration/environment-variables/)[NextAPIs](https://developers.cloudflare.com/workers/configuration/integrations/apis/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/configuration/integrations/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
