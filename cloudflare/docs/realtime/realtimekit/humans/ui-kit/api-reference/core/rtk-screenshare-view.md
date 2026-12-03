---
url: https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-screenshare-view/
title: rtk-screenshare-view \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:05:00.267966+00:00
---

# rtk-screenshare-view · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-screenshare-view/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[RealtimeKit](https://developers.cloudflare.com/realtime/realtimekit/)Build for humans[Build using UI Kit](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/)Component Reference

  4. /Web Components (HTML)
  5. /rtk-screenshare-view



# rtk-screenshare-view

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPropertiesUsage Examples Basic Usage With Properties

Displays a participant's shared screen. For a local share, shows which joined participants are not currently viewing it. Set the `disableScreenshareVisibilityTracking` override to turn this status off.

## Properties

Property | Type | Required | Default | Description  
---|---|---|---|---  
`hideFullScreenButton` | `boolean` | ✅ | - | Hide full screen button  
`iconPack` | `IconPack` | ❌ | `defaultIconPack` | Icon pack  
`maxVisibleViewerAvatars` | `number` | ✅ | - | Maximum number of pending viewer avatars shown before the overflow count  
`meeting` | `Meeting` | ✅ | - | Meeting object  
`nameTagPosition` | `| 'bottom-left' | 'bottom-right' | 'bottom-center' | 'top-left' | 'top-right' | 'top-center'` | ✅ | - | Position of name tag  
`overrides` | `Overrides` | ❌ | `defaultOverrides` | UI Kit Overrides  
`participant` | `Peer` | ✅ | - | Participant object  
`size` | `Size` | ✅ | - | Size  
`t` | `RtkI18n` | ❌ | `useLanguage()` | Language  
`variant` | `'solid' | 'gradient'` | ✅ | - | Variant  
  
## Usage Examples

### Basic Usage
    
    
    <rtk-screenshare-view></rtk-screenshare-view>

### With Properties
    
    
    <rtk-screenshare-view
     size="md">
    </rtk-screenshare-view>
    
    
    <script>
      const el = document.querySelector("rtk-screenshare-view");
    
      el.meeting = meeting;
      el.participant = participant;
      el.hideFullScreenButton = true;
    </script>

[Previousrtk-screen-share-toggle](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-screen-share-toggle/)[Nextrtk-settings](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-settings/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/realtimekit/humans/ui-kit/api-reference/core/rtk-screenshare-view.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
