---
url: https://docs.comfy.org/development/comfy-router/pricing/
title: Comfy Router pricing - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:51:58.076975+00:00
---

# Comfy Router pricing - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/pricing/

Models

# Comfy Router pricing

Copy pageCopy page

How Comfy Router bills model calls from workspace credits at the model maker’s list price, and where to find current per-model prices.

Copy pageCopy page

Comfy Router charges the model maker’s list price. Each call is billed from your workspace credits, and 211 credits = $1 USD.

**Comfy Router pricing has moved to[router.comfy.org](https://router.comfy.org).** Check current prices and compare models there.

## See Router prices on router.comfy.org

Current per-model prices for Comfy Router.

Unpublished prices do not mean free usage. For per-model billing facts, such as whether a policy refusal is charged, read the `billing` field from `GET /v2/models` or the model detail response. It does not carry prices. To price a specific call before you run it, use `POST /v2/models/{provider}/{model}/estimate`. See [Billing](https://docs.comfy.org/development/comfy-router/billing#model-billing-facts) and the [API reference](https://docs.comfy.org/development/comfy-router/reference).

Last modified on November 20, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/pricing.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/pricing)

[All models](https://docs.comfy.org/development/comfy-router/models)[Serving providers](https://docs.comfy.org/development/comfy-router/providers)
