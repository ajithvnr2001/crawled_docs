---
url: https://developers.cloudflare.com/realtime/realtimekit/humans/core/api-reference/rtkpip/
title: RTKPip \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:05:01.455840+00:00
---

# RTKPip · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/realtimekit/humans/core/api-reference/rtkpip/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[RealtimeKit](https://developers.cloudflare.com/realtime/realtimekit/)Build for humans[Build using Core SDK](https://developers.cloudflare.com/realtime/realtimekit/humans/core/)

  4. /API Reference
  5. /RTKPip



# RTKPip

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewModulesFunctions meeting.participants.pip.initComplete meeting.participants.pip.isActive meeting.participants.pip.disable meeting.participants.pip.isSupported() ⇒ boolean meeting.participants.pip.init([options]) meeting.participants.pip.disableSource(source) meeting.participants.pip.addSource(id, element, enabled, [displayText]) meeting.participants.pip.updateSource(id, source) meeting.participants.pip.removeSource(id) meeting.participants.pip.removePinnedSource(id) meeting.participants.pip.addScreenshareSource(id, element, enabled) meeting.participants.pip.enableScreenshareSource(source) meeting.participants.pip.disableScreenshareSource(source) meeting.participants.pip.removeScreenshareSource(id) meeting.participants.pip.addLivestreamPlaybackSource(element) meeting.participants.pip.removeLivestreamPlaybackSource() meeting.participants.pip.removeAllSources() meeting.participants.pip.enable()

## Modules

RTKPip
    

## Functions

getInitials()
    

Code from ui-kit. Same method used in the avatar component

  * RTKPip
    * .initComplete
    * .isActive
    * .disable
    * .isSupported() ⇒ `boolean`
    * .init([options])
    * .disableSource(source)
    * .addSource(id, element, enabled, [displayText])
    * .updateSource(id, source)
    * .removeSource(id)
    * .removePinnedSource(id)
    * .addScreenshareSource(id, element, enabled)
    * .enableScreenshareSource(source)
    * .disableScreenshareSource(source)
    * .removeScreenshareSource(id)
    * .addLivestreamPlaybackSource(element)
    * .removeLivestreamPlaybackSource()
    * .removeAllSources()
    * .enable()



### meeting.participants.pip.initComplete

Whether Picture-in-Picture is initialised, by `init()`, by `defaults.pip.autoInit` or by `defaults.pip.autoEnable`. While it is true, calling `init()` again changes nothing.

**Kind** : instance property of `RTKPip`  


### meeting.participants.pip.isActive

Whether the Picture-in-Picture window is open and showing this meeting. It is false while another video on the page is in Picture-in-Picture.

**Kind** : instance property of `RTKPip`  


### meeting.participants.pip.disable

Disable PiP

**Kind** : instance property of `RTKPip`  


### meeting.participants.pip.isSupported() ⇒ `boolean`

Checks whether Picture-in-Picture is available in this browser.

**Kind** : instance method of `RTKPip`  
**Returns** : `boolean` \- `true` when Picture-in-Picture is available.  


### meeting.participants.pip.init([options])

Initialize PiP and prepare sources. The canvas is 1920x1080 unless both dimensions are passed. The only other sizes accepted are 1280x720 and 3840x2160.

**Kind** : instance method of `RTKPip`

Param | Type | Default | Description  
---|---|---|---  
[options] | `Object` |  |   
[options.height] | `number` |  |   
[options.width] | `number` |  |   
[options.maxParticipantsOnGrid] | `number` | `16` | Most participant videos shown at once, from 1 to 24. Pinned participants come first. When more are registered, one extra tile shows how many are left out, such as +19.  
  
### meeting.participants.pip.disableSource(source)

**Kind** : instance method of `RTKPip`

Param | Type  
---|---  
source | `string`  
  
### meeting.participants.pip.addSource(id, element, enabled, [displayText])

Add a video source from the participant grid

**Kind** : instance method of `RTKPip`

Param | Type | Description  
---|---|---  
id | `string` | id for the source (ex. participant id)  
element | `HTMLVideoElement` | HTMLVideoElement for the video source  
enabled | `boolean` | if source is enabled  
[displayText] | `string` | two character display text  
  
### meeting.participants.pip.updateSource(id, source)

Update a video source

**Kind** : instance method of `RTKPip`

Param | Type  
---|---  
id | `string`  
source | `any`  
  
### meeting.participants.pip.removeSource(id)

Remove the video source for the participant

**Kind** : instance method of `RTKPip`

Param | Description  
---|---  
id | id for the source (ex. participant id)  
  
### meeting.participants.pip.removePinnedSource(id)

Remove the pinned source

**Kind** : instance method of `RTKPip`

Param | Description  
---|---  
id | id for the source (ex. participant id)  
  
### meeting.participants.pip.addScreenshareSource(id, element, enabled)

Add a screenshare source. Enabled screenshare sources are shown in a row above the participant videos

**Kind** : instance method of `RTKPip`

Param | Type | Description  
---|---|---  
id | `string` | id for the source (ex. participant id)  
element | `HTMLVideoElement` | HTMLVideoElement playing the screenshare  
enabled | `boolean` | if source is enabled  
  
### meeting.participants.pip.enableScreenshareSource(source)

**Kind** : instance method of `RTKPip`

Param | Type  
---|---  
source | `string`  
  
### meeting.participants.pip.disableScreenshareSource(source)

**Kind** : instance method of `RTKPip`

Param | Type  
---|---  
source | `string`  
  
### meeting.participants.pip.removeScreenshareSource(id)

Remove the screenshare source for the participant

**Kind** : instance method of `RTKPip`

Param | Type | Description  
---|---|---  
id | `string` | id for the source (ex. participant id)  
  
### meeting.participants.pip.addLivestreamPlaybackSource(element)

Shows the livestream that a viewer is watching in Picture-in-Picture. Pass the video element that plays the livestream in your application. Calling this again replaces the earlier video element. For cross-origin livestreams, set `crossOrigin` on the video element.

**Kind** : instance method of `RTKPip`

Param | Type | Description  
---|---|---  
element | `HTMLVideoElement` | HTMLVideoElement playing the livestream  
  
### meeting.participants.pip.removeLivestreamPlaybackSource()

Removes the livestream from Picture-in-Picture. Call this when the viewer stops watching the livestream, or before the video element is removed from the page.

**Kind** : instance method of `RTKPip`  


### meeting.participants.pip.removeAllSources()

Remove all sources

**Kind** : instance method of `RTKPip`  


### meeting.participants.pip.enable()

Enable PiP

**Kind** : instance method of `RTKPip`  


Code from ui-kit. Same method used in the avatar component

**Kind** : global function

[PreviousRTKPermissionsPreset](https://developers.cloudflare.com/realtime/realtimekit/humans/core/api-reference/rtkpermissionspreset/)[NextRTKPlugin](https://developers.cloudflare.com/realtime/realtimekit/humans/core/api-reference/rtkplugin/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/realtimekit/humans/core/api-reference/RTKPip.md)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
