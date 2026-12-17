---
url: https://developers.cloudflare.com/secrets-store/
title: Overview \u00b7 Cloudflare Secrets Store docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:52.891053+00:00
---

# Overview · Cloudflare Secrets Store docs

> Source: https://developers.cloudflare.com/secrets-store/

  1. [Home](https://developers.cloudflare.com/)
  2. /Secrets Store



# Cloudflare Secrets Store

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Encrypt and store sensitive information as secrets that are securely reusable across your account.

Available in open beta

Cloudflare Secrets Store is a secure, centralized location in which account-level secrets are stored and managed. The secrets are securely encrypted and stored across all [Cloudflare data centers ↗︎](https://www.cloudflare.com/network/).

Secrets Store is currently compatible with [Cloudflare Workers](https://developers.cloudflare.com/secrets-store/integrations/workers/) and [AI Gateway](https://developers.cloudflare.com/ai-gateway/configuration/bring-your-own-keys/). Integrations with other products will be added in the future.

Avoid static secrets for OIDC-capable providers

Use Secrets Store for static secrets (such as third-party API keys or webhook signing secrets) that need to be shared across your account. If your Worker calls AWS, Google Cloud, Anthropic, OpenAI, or any other OpenID Connect (OIDC) workload identity provider, use [Workers Federated credentials (OIDC)](https://developers.cloudflare.com/workers/configuration/federated-credentials/) to authenticate with short-lived, non-extractable credentials instead of storing static keys.

China availability

Secrets Store is unavailable in the [Cloudflare China Network](https://developers.cloudflare.com/china-network/), operated by Cloudflare's partner JD Cloud.

[NextAccess control](https://developers.cloudflare.com/secrets-store/access-control/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/secrets-store/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
