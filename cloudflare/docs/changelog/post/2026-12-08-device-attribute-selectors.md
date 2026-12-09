---
url: https://developers.cloudflare.com/changelog/post/2026-12-08-device-attribute-selectors/
title: Target devices directly in Gateway policies \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.779409+00:00
---

# Target devices directly in Gateway policies · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-08-device-attribute-selectors/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 8, 2026

## Target devices directly in Gateway policies

[Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare Gateway now lets you target devices by their attributes and tags without creating a device posture check first. For example, apply a policy to Windows devices, bypass inspection for an Android application, or match a list of company serial numbers directly in the rule builder.

DNS policies now support every device selector in this release, including OS version conditions, reusable serial number lists, and device tags. You can target devices before DNS resolution without creating a posture check.

The **Device attributes** group includes these selectors:

Selector | Match devices by  
---|---  
Device OS | Operating system, with nested version conditions  
Device Name | Hostname  
Device Serial Number | Serial number, including reusable serial number lists  
Device ID | Cloudflare physical-device UUID  
Device Manufacturer | Hardware manufacturer  
Device Model | Hardware model  
Device Client Version | Cloudflare One Client version  
Device Tag | Assigned tag keys and values  
  
You can [assign key-value tags to devices](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/#tag-devices), such as `device-type=kiosk`, and use **Device Tag** to target those groups in Gateway policies.

These selectors also work in network, HTTP, resolver, and egress policies for enrolled Cloudflare One Clients. Egress policies require an Enterprise plan. Select one **Device OS** and choose **Add version** to add version comparisons or ranges. Device ID and Device Name provide searchable device suggestions and support manual entry.

In API and Terraform policies, put device attribute conditions in `identity`. For example, this expression targets macOS 14 devices:
    
    
    device.os.type == "mac" and device.os.mac.version >= "14" and device.os.mac.version < "15"

Continue to use posture checks for device health requirements such as disk encryption and running processes. Existing posture-based policies continue to work.

For more information, refer to [Device attributes](https://developers.cloudflare.com/cloudflare-one/traffic-controls/device-attributes/).
