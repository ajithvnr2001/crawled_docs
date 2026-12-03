---
url: https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-camera-toggle/
title: rtk-camera-toggle \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:05:00.149909+00:00
---

# rtk-camera-toggle · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-camera-toggle/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[RealtimeKit](https://developers.cloudflare.com/realtime/realtimekit/)Build for humans[Build using UI Kit](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/)Component Reference

  4. /Web Components (HTML)
  5. /rtk-camera-toggle



# rtk-camera-toggle

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPropertiesUsage Examples Basic Usage With Properties

A button which toggles your camera.

## Properties

Property | Type | Required | Default | Description  
---|---|---|---|---  
`hideDeviceSelectionMenu` | `boolean` | ✅ | - | Hides the video device menu, for setup and preview controls.  
`iconPack` | `IconPack` | ❌ | `defaultIconPack` | Icon pack  
`meeting` | `Meeting` | ✅ | - | Meeting object  
`size` | `Size` | ✅ | - | Size  
`states` | `States` | ✅ | - | States  
`t` | `RtkI18n` | ❌ | `useLanguage()` | Language  
`variant` | `ControlBarVariant` | ✅ | - | Variant  
  
## Usage Examples

### Basic Usage
    
    
    <rtk-camera-toggle></rtk-camera-toggle>

### With Properties
    
    
    <rtk-camera-toggle
     size="md"
     variant="button">
    </rtk-camera-toggle>
    
    
    <script>
      const el = document.querySelector("rtk-camera-toggle");
    
      el.meeting = meeting;
      el.hideDeviceSelectionMenu = true;
    </script>

[Previousrtk-camera-selector](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-camera-selector/)[Nextrtk-caption-toggle](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-caption-toggle/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-camera-toggle.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
