---
url: https://developers.cloudflare.com/realtime/realtimekit/concepts/session-lifecycle/
title: Session Lifecycle \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:13.354838+00:00
---

# Session Lifecycle · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/realtimekit/concepts/session-lifecycle/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[RealtimeKit](https://developers.cloudflare.com/realtime/realtimekit/)

  4. /[Concepts](https://developers.cloudflare.com/realtime/realtimekit/concepts/)
  5. /Session Lifecycle



# Session Lifecycle

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview Lifecycle of a Peer in a Session Peer states React to state changes

The [Session Guide](https://developers.cloudflare.com/realtime/realtimekit/concepts/meeting/#session) explains what a session is and how to initialize one. In this guide we will talk about what happens to a peer as they move through a session, when do they go to the setup screen, waitlist screen, ended screen or any other screen, and how you can hook into these events to perform custom actions.

### Lifecycle of a Peer in a Session

Bold text is what the peer sees in UI Kit. The small label above it is the value of `meeting.self.roomState` at that point. A peer who reaches a card in the "session ends" box has left the meeting.

### Peer states

`meeting.self.roomState` holds the local peer's current state. Each time it changes, the SDK emits an event on `meeting.self`. The `roomLeft` event passes the new state as `state`, for example `{ state: "kicked" }`.

#### Before joining

State | How the peer gets here | What UI Kit shows | Event  
---|---|---|---  
`init` | The SDK is initialized. The peer previews their audio and video. | Setup screen | None  
`waitlisted` | The peer calls `meeting.join()` and their [preset](https://developers.cloudflare.com/realtime/realtimekit/concepts/preset/) sends them to the [waiting room](https://developers.cloudflare.com/realtime/realtimekit/humans/core/waiting-room/). | Waiting screen: "You are in the waiting room, the host will let you in soon." | `waitlisted`  
  
#### In the meeting

State | How the peer gets here | What UI Kit shows | Event  
---|---|---|---  
`joined` | The peer calls `meeting.join()` and no waiting room applies, a host accepts them from the waiting room, or the SDK reconnects after `disconnected`. | Meeting (Stage) | `roomJoined`  
`disconnected` | The peer's connection drops. The SDK tries to reconnect. | The meeting stays open. If media also drops, the video grid shows "You're offline". | `roomLeft`  
  
After a reconnect, `roomJoined` passes `{ reconnected: true }`.

#### Out of the session

State | How the peer gets here | What UI Kit shows | Event  
---|---|---|---  
`rejected` | A host rejects the peer from the waiting room. | Ended screen: "Your request to join the meeting was denied." | `roomLeft`  
`kicked` | A host calls `participant.kick()`, or your backend calls the [Kick participants API](https://developers.cloudflare.com/api/resources/realtime_kit/subresources/active-session/methods/kick_participants/). | Ended screen: "You were removed from the meeting." | `roomLeft`  
`left` | The peer calls `meeting.leave()`. | Ended screen: "You left the meeting." | `roomLeft`  
`ended` | The meeting ends for everyone. A host calls `meeting.participants.kickAll()`, or your backend calls the [Kick all participants API](https://developers.cloudflare.com/api/resources/realtime_kit/subresources/active-session/methods/kick_all_participants/) or sets the meeting status to `INACTIVE`. Refer to [End a session](https://developers.cloudflare.com/realtime/realtimekit/humans/core/end-a-session/). | Ended screen: "The meeting ended." | `roomLeft`  
`failed` | The SDK runs out of reconnect attempts. To rejoin, call `RealtimeKitClient.init()` again. | The video grid shows "You've been disconnected" and asks the peer to rejoin. | `roomLeft`  
`connected-meeting` | The peer moves to a connected meeting, such as a [breakout room](https://developers.cloudflare.com/realtime/realtimekit/humans/core/breakout-rooms/). | Ended screen: "Joining Breakout Room..." or "Joining Main Room..." | `roomLeft`  
  
The `roomState` type also includes `stageLeft`. The SDK does not set it during the lifecycle above.

### React to state changes

UI Kit switches screens for you. If you build your own UI, listen for these events on `meeting.self`:
    
    
    meeting.self.on("waitlisted", () => {
    	// Show your waiting screen.
    });
    
    meeting.self.on("roomJoined", ({ reconnected }) => {
    	// Show the meeting. `reconnected` is true after a dropped connection.
    });
    
    meeting.self.on("roomLeft", ({ state }) => {
    	// `state` is the new roomState, for example "disconnected", "kicked",
    	// "left", "ended", "rejected", or "failed".
    });

For full examples, refer to [State management](https://developers.cloudflare.com/realtime/realtimekit/humans/ui-kit/state-management/) and [Waiting room](https://developers.cloudflare.com/realtime/realtimekit/humans/core/waiting-room/).

[PreviousParticipant](https://developers.cloudflare.com/realtime/realtimekit/concepts/participant/)[NextOverview](https://developers.cloudflare.com/realtime/realtimekit/agents/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/realtimekit/concepts/session-lifecycle.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
