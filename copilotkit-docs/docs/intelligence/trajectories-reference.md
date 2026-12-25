---
url: https://docs.copilotkit.ai/intelligence/trajectories-reference/
title: Trajectories API reference
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:56.056125+00:00
---

# Trajectories API reference

> Source: https://docs.copilotkit.ai/intelligence/trajectories-reference/

Features/Trajectories

# Trajectories API reference

Options and methods for capturing Trajectories in CopilotKit Intelligence from React, Core, and the Runtime.

Copy MarkdownOpen

## OverviewCopy Anchor Link

This page lists the `learning` prop, the Core methods, and the `CopilotKitIntelligence` options that control Trajectory capture. To set up capture, see [Capture interactions](https://docs.copilotkit.ai/intelligence/capture-interactions); for the fields in each event, see [Captured data](https://docs.copilotkit.ai/intelligence/captured-data).

## `learning` prop on `CopilotKitProvider`Copy Anchor Link

Copy Text
    
    
    <CopilotKitProvider
      runtimeUrl="/api/copilotkit"
      learning={{
        capture: { inputs: false },
        ignoreUrls: ["https://payments.example.com/"],
        onError: ({ code }) => console.warn("Trajectory capture:", code),
      }}
    >
      {children}
    </CopilotKitProvider>

Prop

Type

`learning?`boolean | object

## Core methodsCopy Anchor Link

Read these from `copilotkit`, returned by `useCopilotKit()`.

Copy Text
    
    
    import { useCopilotKit } from "@copilotkit/react-core/v2";
    
    const { copilotkit } = useCopilotKit();
    
    const result = await copilotkit.startTrajectory();
    if (result.status === "error") console.warn(result.code);

Prop

Type

`trajectoryId?`string | null

`startTrajectory(options?): Promise<StartResult>?`method

`stopTrajectory(): void?`method

`emitTrajectoryEvent(name: string, value?: JsonValue): void?`method

### Error codesCopy Anchor Link

`startTrajectory()` returns these codes in `StartResult`, and `onError` receives them, except where noted.

Early access support

During early access, our engineering team helps with Trajectories licenses, project access, and deployment support. For errors related to these requirements, [book time with our engineers](https://www.copilotkit.ai/talk-to-an-engineer).

Code| Meaning| Action  
---|---|---  
`LEARNING_DISABLED`| No `learning` config is set. Start result only.| Pass the `learning` prop.  
`CANCELLED`| `stopTrajectory()`, unmount, or a start with another ID ended this start. Start result only.| None.  
`RUNTIME_REQUIRED`| Core has no `runtimeUrl`.| Set `runtimeUrl` on the provider.  
`INVALID_REQUEST`| The Trajectory ID is not a UUID.| Pass a UUID, such as `crypto.randomUUID()`.  
`INTELLIGENCE_RUNTIME_REQUIRED`| The Runtime has no `intelligence` configured.| Configure `CopilotRuntime` with `intelligence`.  
`IDENTITY_REQUIRED`| The Runtime has no `identifyUser`, or it did not identify the user.| Configure `identifyUser` and send the app session with Runtime requests.  
`CONNECTION_FAILED`| The Runtime could not connect to Intelligence, or Intelligence rejected the request.| Check the Intelligence credentials on the Runtime and the Runtime logs.  
`CONNECTION_TIMEOUT`| The Runtime or Intelligence did not answer within 10 seconds.| Check the network and the Runtime.  
`INVALID_GRANT`| The Runtime response was not a capture grant.| Check that `runtimeUrl` points to a `CopilotRuntime`.  
`JOIN_FAILED`| Intelligence refused the connection without a known reason.| Check the Intelligence deployment.  
`TRAJECTORIES_NOT_ENABLED`| Trajectories are off for this Intelligence project.| Ask our engineering team to enable project access.  
`TRAJECTORIES_UNAVAILABLE`| This Intelligence deployment does not serve Trajectory capture.| Ask our engineering team to check deployment support.  
`TRAJECTORIES_ENTITLEMENT_UNAVAILABLE`| Intelligence could not confirm that Trajectories are enabled.| Try again later. If the error continues, contact our engineering team.  
`MARKETPLACE_LICENSE_REQUIRED`| The project has no CopilotKit license for capture.| Ask our engineering team to check the license.  
`RATE_LIMIT_EXCEEDED`| Intelligence rate-limited the connection request.| Try again later.  
`TRAJECTORY_APP_USER_CONFLICT`| Intelligence refused this Trajectory ID for this user.| Start with a new UUID.  
`TRAJECTORY_CLOSED`| Intelligence sealed this Trajectory, usually after a disconnect longer than the reconnect window. Only an ID that you chose ends this way; a generated ID continues on a new Trajectory.| Start with a new UUID.  
`CONNECTION_LOST`| The connection closed, or the browser went offline.| None after start: Core reconnects. Before start, start again.  
`CAPTURE_FAILED`| Browser listeners could not start. Capture ends.| Start again.  
`UNAUTHORIZED`, `TRAJECTORY_MISMATCH`| Intelligence refused a batch for this connection. Capture ends.| Start a new Trajectory.  
  
After capture starts, Core reconnects with fresh credentials after network errors, timeouts, and server errors, and reports each failure to `onError`. Other failures end capture.

These codes go to `onError` only. Capture continues.

Code| Meaning| Action  
---|---|---  
`INVALID_EVENT`| An event has an invalid name or a value that is not JSON, or `beforeSend` threw. Core drops it.| Fix the event or `beforeSend`.  
`EVENT_TOO_LARGE`| An event exceeds 16 KiB of serialized JSON. Core drops it.| Shorten the value, or trim it in `beforeSend`.  
`EVENTS_DROPPED`| Core discarded queued events. The next batch counts them in `dropped`.| None.  
`EVENTS_REJECTED`| Intelligence rejected some events in a batch.| Check event names and values.  
`PERSISTENCE_UNKNOWN`| No receipt arrived for a batch. Intelligence may have saved it. Core does not resend it.| Reopen the Trajectory to check.  
`INVALID_BATCH`, `BATCH_TOO_LARGE`, `BATCH_TOO_MANY_EVENTS`, `UNSUPPORTED_EVENT`, `TRAJECTORY_OVER_SHARE`, `TRAJECTORY_OUTBOX_FULL`| Intelligence refused a batch. Its events count as dropped.| None.  
`SEQUENCE_EXHAUSTED`| Core ran out of sequence numbers. Core drops the event.| Reload the page.  
  
See [Batches](https://docs.copilotkit.ai/intelligence/captured-data#batches) for delivery limits.

## Trajectory options on `CopilotKitIntelligence`Copy Anchor Link

Set these on the server, in `@copilotkit/runtime/v2`. Capture also needs `identifyUser` on `CopilotRuntime`.

Copy Text
    
    
    import { CopilotKitIntelligence } from "@copilotkit/runtime/v2";
    
    const intelligence = new CopilotKitIntelligence({
      apiKey: process.env.CPK_INTELLIGENCE_API_KEY!,
      getTrajectoryLearningContainerIds: ({ trajectoryId, user }) => ["expense-review"],
    });

Prop

Type

`getTrajectoryLearningContainerIds?`(input: { trajectoryId: string; user: { id: string; name: string } }, signal?: AbortSignal) => string[] | null | undefined | Promise<string[] | null | undefined>

For self-hosted Intelligence, capture connects to the client socket derived from `wsUrl`. Set `apiUrl` and `wsUrl` for the same deployment.

How is this guide?

GoodBad

[Previous PageCaptured data](https://docs.copilotkit.ai/intelligence/captured-data)[Next PageStandalone collector](https://docs.copilotkit.ai/intelligence/standalone-collector)
