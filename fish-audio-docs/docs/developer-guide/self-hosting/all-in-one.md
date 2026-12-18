---
url: https://docs.fish.audio/developer-guide/self-hosting/all-in-one/
title: All-in-One container - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-18T14:10:27.176016+00:00
---

# All-in-One container - Fish Audio

> Source: https://docs.fish.audio/developer-guide/self-hosting/all-in-one/

## On this page

Back to top

  * What it cannot do
  * What running it involves
  * Tokens and tenancy
  * Capacity
  * Next steps



Self-Hosting

# All-in-One container

Copy pageCopy page

Run a model’s whole stack in one Docker container on a single machine

Copy pageCopy page

The All-in-One image packages a model’s whole stack into one container: a single-node appliance, with no Kubernetes. The model weights are baked into the image, except in external-weights builds, which mount them from your own storage at run time. One image serves every [billing mode](https://docs.fish.audio/developer-guide/self-hosting/introduction#billing); the deployment’s license decides.

## What it cannot do

A container runs one copy of each of its model’s services. It does not scale itself: for more capacity, run more containers behind your own load balancer. To scale services separately, use the [Kubernetes chart](https://docs.fish.audio/developer-guide/self-hosting/kubernetes).

## What running it involves

One `docker run` on a host that meets the [requirements](https://docs.fish.audio/developer-guide/self-hosting/requirements). It needs:

  * **The GPUs its model takes** : see [Models](https://docs.fish.audio/developer-guide/self-hosting/models).
  * **One exposed port** for the API.
  * **One persistent volume.** Caches, reference voice archives for text to speech, and, in Networked Ledger and Air-gapped, the [usage ledger](https://docs.fish.audio/developer-guide/self-hosting/introduction#billing) live there; the model weights do not.
  * **The deployment’s install bundle** from **Developer → Self Host** and, for Online, a deploy token. See [The license](https://docs.fish.audio/developer-guide/self-hosting/registry-access#the-license).

Everything inside the container runs as a non-root user, so a reused volume or a host bind mount has to be writable by it. **Plan for a slow first start.** The GPU services load and warm up before the container reports healthy. Every start takes minutes; the first can take much longer. To upgrade, pull or load the new version’s image and recreate the container against the same volume.

## Tokens and tenancy

In Networked Ledger and Air-gapped, any non-empty bearer token is accepted and recorded as the billing identity: give each tenant a stable token of its own, and control access in front of the appliance. Online, each request must carry a [Fish Audio API key](https://docs.fish.audio/developer-guide/getting-started/api-key) with credit, not the deploy token. It is authorized against Fish Audio with no local fallback, so treat outbound reachability as a production dependency.

## Capacity

Each container admits a bounded load. Beyond it, requests queue and latency climbs; a `transcribe-stream-1` or `transcribe-stream-2` container refuses new sessions (429) instead. Your deployment guide gives the limits for your model; validate latency and error rate before you change them.

## Next steps

  * [Requirements](https://docs.fish.audio/developer-guide/self-hosting/requirements): host baseline
  * [Registry & license](https://docs.fish.audio/developer-guide/self-hosting/registry-access): how your team gets the image
  * [Air-gapped deployments](https://docs.fish.audio/developer-guide/self-hosting/air-gapped): moving the image to a disconnected host



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/self-hosting/all-in-one.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/self-hosting/all-in-one)

[Kubernetes deployment](https://docs.fish.audio/developer-guide/self-hosting/kubernetes)[Air-gapped deployments](https://docs.fish.audio/developer-guide/self-hosting/air-gapped)
