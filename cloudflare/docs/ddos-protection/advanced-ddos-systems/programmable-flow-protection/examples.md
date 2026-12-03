---
url: https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/
title: Examples \u00b7 Cloudflare DDoS Protection docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:53.037581+00:00
---

# Examples · Cloudflare DDoS Protection docs

> Source: https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/

  1. [Home](https://developers.cloudflare.com/)
  2. /[DDoS Protection](https://developers.cloudflare.com/ddos-protection/)
  3. /…

Advanced DDoS systems

  4. /[Programmable Flow Protection](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/)
  5. /Examples



# Examples

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Each example is a complete program that compiles with the flags Cloudflare uses and passes verification. The source code of every example is in the [`examples` ↗︎](https://github.com/cloudflare/pfp-tools/tree/main/examples) directory of the `pfp-tools` repository.

Example | What it shows | Features required  
---|---|---  
[Header validation](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/header-validation/) | Validate a custom application header, and tag drops for Network Analytics. | None  
[Rate limiting](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/rate-limiting/) | Limit the packet rate of each source IP. | Source IP state  
[Flow handshake](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/flow-handshake/) | Require each flow to start with a handshake message. | Flow state  
[Challenge-response](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/challenge-response/) | Verify source IPs before passing their traffic. | Challenges, source IP state  
[Parameter map policy](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/parameter-map-policy/) | Apply per-IP policies that you manage through the API. | Parameter maps  
  
To enable a feature for your account, contact your account team.

[PreviousMonitor programs](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/monitor/)[NextHeader validation](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/header-validation/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
