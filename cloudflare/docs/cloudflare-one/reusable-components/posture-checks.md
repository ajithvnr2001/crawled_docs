---
url: https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/
title: Posture checks \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:36.287182+00:00
---

# Posture checks · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /Reusable components
  4. /Posture checks



# Posture checks

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewDevice attributes in Gateway1\. Enable device posture checks2\. Verify device posture checks3\. Build a device posture policy4\. Ensure traffic is going through the Cloudflare One ClientPolicy enforcement rate Expiration Polling frequency

With Cloudflare Zero Trust, you can configure Zero Trust policies that rely on additional signals from the Cloudflare One Client or from third-party endpoint security providers. When device posture checks are configured, users can only connect to a protected application or network resource if they have a managed or healthy device.

## Device attributes in Gateway

To target devices by OS, hostname, serial number, physical-device ID, hardware, client version, or tags, use [Gateway device attribute selectors](https://developers.cloudflare.com/cloudflare-one/traffic-controls/device-attributes/) directly. You do not need to create a posture check for those attributes. Use posture checks for health requirements such as disk encryption, running processes, and endpoint security provider results.

Device attributes and tags support DNS policies. The Passed Device Posture Checks selector supports network, HTTP, and egress policies. For a comparison, refer to the [policy support matrix](https://developers.cloudflare.com/cloudflare-one/traffic-controls/device-attributes/#policy-support).

The following setup applies to posture checks used in Access and Gateway.

## 1\. Enable device posture checks

Setup instructions and requirements vary depending on the device posture attribute. Refer to the links below to view the setup guide for your provider.

  * [Cloudflare One Client checks](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/) are performed by the Cloudflare One Client.
  * [Service-to-service checks](https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/) are performed by third-party device posture providers.
  * [Access integration checks](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/access-integrations/) are only configurable for Access applications. These attributes cannot be used in Gateway policies.



## 2\. Verify device posture checks

Before integrating a device posture check in a Gateway or Access policy, verify that the Pass/Fail results match your expectations. To view the latest test results for a specific device:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Team & Resources** > **Devices**.
  2. Select the device.
  3. Select **View details**.
  4. Select the **Posture checks** tab.



## 3\. Build a device posture policy

You can now use your device posture check in an [Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/) or a Gateway [network](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/common-policies/#enforce-device-posture) or [HTTP](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/common-policies/#check-device-posture) policy. In Access, the enabled device posture attributes will appear in the list of available [selectors](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/#selectors). In Gateway, the attributes will appear when you choose the [Passed Device Posture Check](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/#device-posture) selector.

Gateway policy limitation

Gateway does not support device posture checks for the [Tanium Access integration](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/tanium/).

## 4\. Ensure traffic is going through the Cloudflare One Client

[Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/) and [service-to-service](https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/) posture checks rely on traffic going through the Cloudflare One Client to detect posture information for a device. In your [Split Tunnel configuration](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/route-traffic/split-tunnels/), ensure that the following domains are included in the Cloudflare One Client:

  * The IdP used to authenticate to Cloudflare Zero Trust if posture check is part of an Access policy.
  * `<your-team-name>.cloudflareaccess.com` if posture check is part of an Access policy.
  * The application protected by the Access or Gateway policy.



## Policy enforcement rate

Access detects changes in device posture at the same rate as the polling frequency configured for the posture check.

Because Gateway evaluates network and HTTP policies on every request, it maintains a local cache of posture results that is only updated every five minutes. Therefore, Gateway policies are subject to an additional five-minute delay. For example, if you set your polling frequency to 10 minutes, it may take up to 15 minutes for Gateway to detect posture changes on a device.
    
    
    flowchart LR
    accTitle: Device posture policy enforcement
    A[Device] --schedule--> B[Cloudflare One Client]--> C((Cloudflare)) --> D[Access policy]
    C --5 min--> E[Cache] --> F[Gateway policy]
    A --> G[Service provider] --interval--> C
    

Caution

Gateway does not terminate an [active session](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/client-sessions/#configure-client-sessions-in-gateway) even if a subsequent posture check fails during that session. Gateway only evaluates posture checks at the beginning of a session, and ongoing sessions will remain uninterrupted.

For example, if you establish an SSH session based on a successful posture check, but a posture requirement fails after the session has started, the session will remain active.

### Expiration

By default, the posture result on Cloudflare remains valid until it is overwritten by new data. You can specify an `expiration` time using our [API](https://developers.cloudflare.com/api/resources/zero_trust/subresources/devices/subresources/posture/methods/update/). Cloudflare recommends setting the expiration to be at least double the polling frequency. For example, if the posture check polling frequency is set to one hour, its expiration time should be set to two hours or greater. With the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/), pass `--expiration` (for example, `--expiration 2h`) to [`cf zero-trust devices posture rules create`](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cli-commands/#cf-zero-trust-devices-posture-rules-create) or `update`. `update` replaces the whole posture check, so also pass its current `--name`, `--type`, `--match`, and `--input-*` values.

### Polling frequency

#### Cloudflare One Client checks

By default, the Cloudflare One Client polls the device for status changes every five minutes. To modify the polling frequency, use the API to update the [`schedule`](https://developers.cloudflare.com/api/resources/zero_trust/subresources/devices/subresources/posture/methods/update/) parameter. With `cf`, pass `--schedule` (for example, `--schedule 1h`) to `cf zero-trust devices posture rules create` or `update`. As with `--expiration`, `update` replaces the whole posture check.

#### Service provider checks

When setting up a [service-to-service integration](https://developers.cloudflare.com/cloudflare-one/integrations/service-providers/), you will choose a polling frequency to determine how often Cloudflare will query the third-party API. To set the polling frequency via the API, use the [`interval`](https://developers.cloudflare.com/api/resources/zero_trust/subresources/devices/subresources/posture/subresources/integrations/methods/edit/) parameter. With `cf`, pass `--interval` to [`cf zero-trust devices posture integrations create`](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cli-commands/#cf-zero-trust-devices-posture-integrations-create) or `update`.

[PreviousAccess custom pages](https://developers.cloudflare.com/cloudflare-one/reusable-components/custom-pages/access-custom-pages/)[NextOverview](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/reusable-components/posture-checks/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
