---
url: https://developers.cloudflare.com/cloudflare-one/traffic-controls/expression-syntax/
title: Gateway policy expressions \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:59.614734+00:00
---

# Gateway policy expressions · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/traffic-controls/expression-syntax/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /[Traffic controls](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)
  4. /Gateway policy expressions



# Gateway policy expressions

Last updated Dec 9, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewExpression syntax Operators Logical operatorsArray handlingList handlingProfile referencesSelector namesExample expressions Block a domain in a DNS policy Block multiple content categories in an HTTP policy Allow traffic from a specific user group Block traffic to a destination IP range in a Network policy Combine identity and traffic conditions Target devices by operating systemGateway versus Ruleset EngineRelated resources

Gateway policies use a wirefilter-based expression language to match traffic against selectors (criteria). This syntax is similar to, but distinct from, the [Rules language](https://developers.cloudflare.com/ruleset-engine/rules-language/) used by WAF, Rules, and other Cloudflare products. Refer to Gateway versus Ruleset Engine for details on the differences.

Important

The [Ruleset Engine documentation](https://developers.cloudflare.com/ruleset-engine/rules-language/) does not apply to Gateway policies. Gateway has its own set of selectors and fields specific to Zero Trust traffic filtering. For available selectors, refer to the documentation for each policy type:

  * [DNS policy selectors](https://developers.cloudflare.com/cloudflare-one/traffic-controls/dns-policies/#selectors)
  * [HTTP policy selectors](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/#selectors)
  * [Network policy selectors](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/#selectors)
  * [Egress policy selectors](https://developers.cloudflare.com/cloudflare-one/traffic-controls/egress-policies/#selectors)
  * [Resolver policy selectors](https://developers.cloudflare.com/cloudflare-one/traffic-controls/resolver-policies/#selectors)



## Expression syntax

Gateway expressions follow this pattern:
    
    
    <field> <operator> <value>

For example:
    
    
    host == "example.com"
    ip.src == 192.0.2.1
    identity.email == "user@company.com"

### Operators

Gateway supports the following operators:

Operator | Name | Example  
---|---|---  
`==` | Equals | `host == "example.com"`  
`!=` | Does not equal | `host != "blocked.com"`  
`in` | Value is in set | `net.dst.port in {80 443}`  
`matches` | Matches regular expression | `host matches ".*\\.example\\.com"`  
`>` | Greater than | `http.upload.file.size > 10`  
`>=` | Greater than or equal to | `http.download.file.size >= 100`  
`<` | Less than | `http.upload.file.size < 50`  
`<=` | Less than or equal to | `http.download.file.size <= 200`  
  
### Logical operators

Combine multiple conditions using logical operators:

Operator | Name | Example  
---|---|---  
`and` | Logical AND | `host == "example.com" and identity.email == "admin@company.com"`  
`or` | Logical OR | `net.dst.port == 80 or net.dst.port == 443`  
`not` | Logical NOT | `not(identity.email == "guest@company.com")`  
  
## Array handling

Some Gateway fields return arrays (multiple values). Use the `any()` function to match if any element in the array meets the condition:
    
    
    any(content_categories[*] in {17 85 102})
    
    
    any(identity.groups[*].name in {"Engineering" "Security"})
    
    
    any(domains[*] == "example.com")

The `[*]` notation indicates that the function should evaluate all elements in the array.

The current Destination IP selector, `ip.dst`, is a single IP address. The legacy HTTP selector, `http.conn.dst_ip`, is an array that always contains exactly one element: the destination IP address. Both forms remain supported:

Selector | Expression  
---|---  
Current | `ip.dst in {198.51.100.0/24}`  
Legacy HTTP | `any(http.conn.dst_ip[*] in {198.51.100.0/24})`  
  
When switching to `ip.dst`, replace the complete condition to remove the array syntax.

## List handling

You can reference [lists](https://developers.cloudflare.com/cloudflare-one/reusable-components/lists/) in your expressions using the list UUID:
    
    
    host in $<LIST_UUID>
    
    
    any(domains[*] in $<LIST_UUID>)

To find a list's UUID, go to **Reusable components** > **Lists** in Zero Trust and select the list. The UUID appears in the browser URL. To find it with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/), run [`cf zero-trust gateway lists list`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-lists-list) and use the `id` of the list.

## Profile references

Reference a [traffic profile](https://developers.cloudflare.com/cloudflare-one/traffic-controls/traffic-profiles/) with `expand("<PROFILE_ID>")`:
    
    
    expand("<PROFILE_ID>") and net.dst.port == 443

Use the reference in the profile's section: `traffic`, `identity`, or `device_posture`. The referenced profile remains linked to the policy. Updating the profile updates its conditions in every referencing policy.

Profiles contain selector conditions from one section. They do not contain actions, action settings, or schedules, and cannot reference other profiles.

## Selector names

Use the same selector name across policy types that support the condition. For example, use `ip.src` for Source IP in DNS, HTTP, and network policies, replacing `dns.src_ip`, `http.conn.src_ip`, and `net.src.ip`.

Use these shared names when creating or updating expressions. Existing expressions using legacy names remain supported, so you do not need to migrate existing policies.

Selector names and legacy equivalents

Selector | Use this name | Legacy names  
---|---|---  
Source IP | `ip.src` | `dns.src_ip`, `net.src.ip`, `http.conn.src_ip`  
Source Internal IP | `ip.src_internal` | `dns.src_internal_ip`, `net.src.internal_src_ip`, `http.conn.internal_src_ip`  
Destination IP | `ip.dst` | `net.dst.ip`, `http.conn.dst_ip`  
Source Country | `ip.src.country` | `dns.src.geo.country`, `net.src.geo.country`, `http.src_ip.geo.country`  
Source Continent | `ip.src.continent` | `dns.src.geo.continent`, `net.src.geo.continent`, `http.src_ip.geo.continent`  
Destination Country | `ip.dst.country` | `net.dst.geo.country`, `http.dst_ip.geo.country`  
Destination Continent | `ip.dst.continent` | `net.dst.geo.continent`, `http.dst_ip.geo.continent`  
Virtual Network | `vnet.id` | `net.vnet_id`, `http.conn.vnet_id`  
Traffic Source | `onramp.type` | `net.onramp.type`  
Traffic Destination | `offramp.type` | `net.offramp.type`  
Browser Isolation | `is_isolated` | `net.is_isolated`  
Host | `host` | `dns.fqdn`, `http.conn.hostname`, `http.request.host`, `net.fqdn.host`  
Domain | `domains` | `dns.domains`, `http.conn.domains`, `http.request.domains`, `net.fqdn.domains`  
Content Categories | `content_categories` | `dns.content_category`, `http.conn.content_category`, `http.request.uri.content_category`, `net.fqdn.content_category`  
Security Categories | `security_categories` | `dns.security_category`, `http.conn.security_category`, `http.request.uri.security_category`, `net.fqdn.security_category`  
  
Selectors specific to a policy type keep their names, such as `http.request.method` and `dns.query_rtype`. DNS resolved IP and geolocation fields (`dns.resolved_ips`, `dns.dst.geo.country`, and `dns.dst.geo.continent`) and network SNI fields (`net.sni.host` and `net.sni.domains`) also keep their names and meanings. Check each policy type's selector reference for availability and restrictions.

## Example expressions

### Block a domain in a DNS policy
    
    
    host == "example.com"

### Block multiple content categories in an HTTP policy
    
    
    any(content_categories[*] in {17 85 102})

### Allow traffic from a specific user group
    
    
    any(identity.groups[*].name in {"Engineering"})

### Block traffic to a destination IP range in a Network policy
    
    
    ip.dst in {10.0.0.0/8}

### Combine identity and traffic conditions
    
    
    host == "internal.example.com" and identity.email matches ".*@company.com"

### Target devices by operating system

Use [device attribute selectors](https://developers.cloudflare.com/cloudflare-one/traffic-controls/device-attributes/) without creating a posture check:
    
    
    device.os.type == "windows" and device.os.windows.version >= "10.0.26100"

When using the API or Terraform, put this expression in `identity`. Keep traffic conditions in `traffic` and posture checks in `device_posture`.

## Gateway versus Ruleset Engine

Gateway and the [Ruleset Engine](https://developers.cloudflare.com/ruleset-engine/rules-language/) both use `ip.src` for the source IP address. The following table compares their fields and features:

| Ruleset Engine | Gateway  
---|---|---  
**Products** | WAF, Transform Rules, Cache Rules, Configuration Rules | DNS, HTTP, Network, Egress, Resolver policies  
**Field examples** | `http.request.uri.path`, `cf.bot_management.score`, `ip.src` | `host`, `ip.src`, `identity.email`  
**Identity fields** | Not available | Available (for example, `identity.email`, `identity.groups`)  
**DNS fields** | Not available | Available (for example, `dns.query_rtype`, `dns.resolved_ips`)  
**Documentation** | [Rules language](https://developers.cloudflare.com/ruleset-engine/rules-language/) | [Traffic policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)  
  
Note

Do not reference the [Ruleset Engine fields reference](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/) when building Gateway policies. Gateway has its own field set documented on each policy type page.

## Related resources

  * [DNS policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/dns-policies/)
  * [HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/)
  * [Network policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/)
  * [Identity-based policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/identity-selectors/)
  * [Lists](https://developers.cloudflare.com/cloudflare-one/reusable-components/lists/)



[PreviousTraffic profiles](https://developers.cloudflare.com/cloudflare-one/traffic-controls/traffic-profiles/)[NextGranular permissions for Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/granular-permissions/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/traffic-controls/expression-syntax.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
