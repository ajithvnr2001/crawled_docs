---
url: https://developers.cloudflare.com/cloudflare-one/traffic-controls/get-started/
title: Get started \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:59.759548+00:00
---

# Get started · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/traffic-controls/get-started/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /[Traffic controls](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)
  4. /Get started



# Get started

Last updated Dec 9, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRecommended deployment phases Phase 1: DNS filtering Phase 2: Network policies Phase 3: HTTP inspection Phase 4: Egress control and full integration

This section covers best practices for setting up the following Gateway policy types:

  * [DNS filtering](https://developers.cloudflare.com/cloudflare-one/traffic-controls/get-started/dns/)
  * [Network filtering](https://developers.cloudflare.com/cloudflare-one/traffic-controls/get-started/network/)
  * [HTTP filtering](https://developers.cloudflare.com/cloudflare-one/traffic-controls/get-started/http/)



For each type of policy, we recommend the following workflow:

  1. Connect the devices and/or networks that you want to apply policies to.
  2. Verify that Gateway is successfully proxying traffic from your devices.
  3. Set up basic security and compatibility policies (recommended for most use cases).
  4. Customize your configuration to the unique needs of your organization.



Use [traffic profiles](https://developers.cloudflare.com/cloudflare-one/traffic-controls/traffic-profiles/) when multiple policies need the same conditions. Profiles keep those conditions linked, so you can update them in one place.

## Recommended deployment phases

Most organizations roll out Gateway in phases, starting with the lowest-effort, highest-impact policy type and adding deeper inspection over time.

### Phase 1: DNS filtering

DNS filtering requires the least deployment effort and provides immediate protection.

  * Point your network DNS to Gateway's resolver addresses, or deploy the Cloudflare One Client in DNS-only mode.
  * Block all [security threat categories](https://developers.cloudflare.com/cloudflare-one/traffic-controls/domain-categories/#security-categories) (malware, phishing, command and control).
  * Block [content categories](https://developers.cloudflare.com/cloudflare-one/traffic-controls/domain-categories/#content-categories) that violate your acceptable use policy.
  * Review [DNS logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/gateway-logs/) to gain visibility into Internet usage across your organization.



For setup instructions, refer to [Set up DNS filtering](https://developers.cloudflare.com/cloudflare-one/traffic-controls/get-started/dns/).

### Phase 2: Network policies

After DNS filtering is in place, add network-level controls for non-HTTP traffic.

  * Deploy the [Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/) and enable the [Gateway proxy](https://developers.cloudflare.com/cloudflare-one/traffic-controls/proxy/) for TCP.
  * Block traffic to high-risk IP ranges or restrict which ports and protocols users can access.
  * Use [protocol detection](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/protocol-detection/) to identify applications by traffic pattern rather than port number.
  * Enable network session logging for audit trails.



For setup instructions, refer to [Set up network filtering](https://developers.cloudflare.com/cloudflare-one/traffic-controls/get-started/network/).

### Phase 3: HTTP inspection

HTTP inspection provides the deepest visibility and the most granular controls, but it requires additional setup.

  * Install the [Cloudflare root certificate](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/user-side-certificates/) on user devices.
  * Enable [TLS decryption](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/tls-decryption/) to inspect HTTPS traffic.
  * Create [Do Not Inspect](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/#do-not-inspect) policies for applications that use certificate pinning.
  * Block risky file types, enable [anti-virus scanning](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/antivirus-scanning/), and configure [DLP profiles](https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/) to detect sensitive data.
  * Use [Browser Isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/) to render high-risk sites in a remote browser.



For setup instructions, refer to [Set up HTTP filtering](https://developers.cloudflare.com/cloudflare-one/traffic-controls/get-started/http/).

### Phase 4: Egress control and full integration

With all policy layers active, extend Gateway to cover your full network and integrate with other Cloudflare One services.

  * Connect branch offices and data centers with [network tunnels](https://developers.cloudflare.com/cloudflare-one/networks/) (IPsec/GRE via Magic WAN).
  * Configure [dedicated egress IPs](https://developers.cloudflare.com/cloudflare-one/traffic-controls/egress-policies/) so third-party services can identify your organization's traffic.
  * Set up [resolver policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/resolver-policies/) to route internal DNS queries to your private DNS servers.
  * Monitor SaaS application usage with [CASB](https://developers.cloudflare.com/cloudflare-one/cloud-and-saas-findings/).



Note

You do not need to complete every phase. Choose the phases that match your organization's security requirements and deployment timeline.

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/traffic-controls/get-started/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
