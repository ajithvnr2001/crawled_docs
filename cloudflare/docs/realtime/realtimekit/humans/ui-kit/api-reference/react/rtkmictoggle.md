---
url: https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/react/rtkmictoggle/
title: RtkMicToggle \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:05:00.049905+00:00
---

# RtkMicToggle · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/react/rtkmictoggle/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[RealtimeKit](https://developers.cloudflare.com/realtime/realtimekit/)Build for humans[Build using UI Kit](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/)Component Reference

  4. /React
  5. /RtkMicToggle



# RtkMicToggle

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPropertiesUsage Examples Basic Usage With Properties

A button which toggles your microphone.

## Properties

Property | Type | Required | Default | Description  
---|---|---|---|---  
`hideDeviceSelectionMenu` | `boolean` | ✅ | - | Hides the audio device menu, for setup and preview controls.  
`iconPack` | `IconPack` | ❌ | `defaultIconPack` | Icon pack  
`meeting` | `Meeting` | ✅ | - | Meeting object  
`size` | `Size` | ✅ | - | Size  
`t` | `RtkI18n` | ❌ | `useLanguage()` | Language  
`variant` | `ControlBarVariant` | ✅ | - | Variant  
  
## Usage Examples

### Basic Usage
    
    
    import { RtkMicToggle } from '@cloudflare/realtimekit-react-ui';
    
    function MyComponent() {
      return <RtkMicToggle />;
    }

### With Properties
    
    
    import { RtkMicToggle } from '@cloudflare/realtimekit-react-ui';
    
    function MyComponent() {
      return (
        <RtkMicToggle
          hideDeviceSelectionMenu={true}
          meeting={meeting}
          size="md"
        />
      );
    }

[PreviousRtkMicrophoneSelector](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/react/rtkmicrophoneselector/)[NextRtkMixedGrid](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/api-reference/react/rtkmixedgrid/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/realtimekit/humans/ui-kit/api-reference/react/RtkMicToggle.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
