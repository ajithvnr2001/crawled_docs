---
url: https://developers.cloudflare.com/realtime/realtimekit/humans/core/remote-participants/pip/
title: Picture in Picture \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:05:03.653453+00:00
---

# Picture in Picture · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/realtimekit/humans/core/remote-participants/pip/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[RealtimeKit](https://developers.cloudflare.com/realtime/realtimekit/)Build for humans[Build using Core SDK](https://developers.cloudflare.com/realtime/realtimekit/humans/core/)

  4. /[Remote Participants](https://developers.cloudflare.com/realtime/realtimekit/humans/core/remote-participants/)
  5. /Picture in Picture



# Picture in Picture

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCheck supportEnable Picture-in-PictureDisable Picture-in-PictureCheck supportEnable Picture-in-PictureDisable Picture-in-Picture

Picture-in-Picture API allows you to render `meeting.participants.active` participant's video as a floating tile outside of the current webpage's context.

Note

Supported in Chrome, Edge, and Chromium-based browsers only. RealtimeKit plans to add support for Firefox and Safari in a future release.

WebMobile

ReactWeb ComponentsAngular

Picture-in-Picture is not available on this platform.

This page shows only the basic methods. For the complete guide, refer to [Picture-in-Picture](https://developers.cloudflare.com/realtime/realtimekit/humans/core/picture-in-picture/). The guide explains how to choose a resolution, how to show screen shares and livestreams, and how to choose the participants in the window.

## Check support

Picture-in-Picture API might not be supported in your browser. Always check for support before using the API.
    
    
    const isSupported = meeting.participants.pip.isSupported();

## Enable Picture-in-Picture

First call `init()`. Then call `enable()`. Call `enable()` only after a user action, such as a click.
    
    
    meeting.participants.pip.init();
    meeting.participants.pip.enable();

## Disable Picture-in-Picture
    
    
    meeting.participants.pip.disable();

## Check support

Picture-in-Picture API might not be supported in your browser. Always check for support before using the API.
    
    
    const isSupported = meeting.participants.pip.isSupported();

## Enable Picture-in-Picture

First call `init()`. Then call `enable()`. Call `enable()` only after a user action, such as a click.
    
    
    meeting.participants.pip.init();
    meeting.participants.pip.enable();

## Disable Picture-in-Picture
    
    
    meeting.participants.pip.disable();

[PreviousEvents](https://developers.cloudflare.com/realtime/realtimekit/humans/core/remote-participants/events/)[NextDisplay active speakers](https://developers.cloudflare.com/realtime/realtimekit/humans/core/display-active-speakers/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/realtimekit/humans/core/remote-participants/pip.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
