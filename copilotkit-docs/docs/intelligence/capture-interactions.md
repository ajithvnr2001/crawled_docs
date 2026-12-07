---
url: https://docs.copilotkit.ai/intelligence/capture-interactions/
title: Capture interactions
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:32.014647+00:00
---

# Capture interactions

> Source: https://docs.copilotkit.ai/intelligence/capture-interactions/

Features/Trajectories

# Capture interactions

Send browser interactions to CopilotKit Intelligence as Trajectories with the learning provider prop.

Copy MarkdownOpen

## OverviewCopy Anchor Link

Automatic Learning sees what people say to your agent, but not what they do in your app. Trajectories record clicks, page changes, and form edits in the browser and send them to CopilotKit Intelligence as AG-UI `CUSTOM` events. This feature is in early access.

This guide connects an existing React app to Intelligence. To start the local environment, use the [Trajectories quickstart](https://docs.copilotkit.ai/intelligence/trajectories-quickstart).

Capture includes URLs, page titles, referrers, element text, attributes, form values, browser-visible headers, and bounded body snapshots. Recognized credential fields are redacted in the browser. Redaction has limits. Read [Captured data](https://docs.copilotkit.ai/intelligence/captured-data) before you enable capture.

## Turn on captureCopy Anchor Link

### Connect your Runtime to IntelligenceCopy Anchor Link

Complete the [Trajectories quickstart](https://docs.copilotkit.ai/intelligence/trajectories-quickstart) or the [Intelligence quickstart](https://docs.copilotkit.ai/intelligence/quickstart).

The TypeScript Runtime needs `intelligence` and `identifyUser`, with Trajectories enabled for its project. `identifyUser` must return the user from your verified application session. Keep the project API key on the server.

During early access, our engineering team enables Trajectories for your project. If you are unsure whether access is ready, [book time with our engineers](https://www.copilotkit.ai/talk-to-an-engineer) before you continue.

### Pass `learning` to the providerCopy Anchor Link

Add `learning` to your existing provider:

app/providers.tsx

Copy Text
    
    
    "use client";
    
    import { CopilotKitProvider } from "@copilotkit/react-core/v2";
    
    export function Providers({ children }: { children: React.ReactNode }) {
      return (
        <CopilotKitProvider runtimeUrl="/api/copilotkit" learning>
          {children}
        </CopilotKitProvider>
      );
    }

Keep your existing Runtime URL and application authentication configuration. Capture starts after the provider mounts. A chat is not required.

### Open the saved TrajectoryCopy Anchor Link

  1. Click a control in your app.
  2. Wait at least two seconds for the next batch.
  3. In the same Intelligence project, open **Trajectories** and open the newest Trajectory.
  4. On its **Timeline** , expand **Product trajectory** and find the click.
  5. Refresh the page and make sure that the click is still there.



To link a Thread, start an agent conversation while capture is active.

Capture is on. The rest of this guide is optional.

## Collect reply ratingsCopy Anchor Link

Once a Trajectory has started while a chat is open, rating buttons appear:

  * `CopilotChat`, `CopilotPopup`, and `CopilotSidebar` show a **Good response** and a **Bad response** button on each finished reply with text. You do not need to pass `onThumbsUp` or `onThumbsDown`.
  * The buttons stay while capture reconnects or is stopped.
  * A custom chat shows them when it renders its messages with `CopilotChatMessageView` inside a `CopilotChatConfigurationProvider`.
  * To keep the thumbs to your own handlers, pass `messageFeedback: false` to the message view, for example `<CopilotChat messageView={{ messageFeedback: false }} />`.



When a user rates a reply:

  * Clicking a thumb rates the reply. A field for an optional comment opens next to it. Enter or leaving the field saves the comment. Escape, or a click on either thumb, discards an unsaved change. Switching to the other thumb starts the new rating without a comment.
  * Pointing at or keyboard-focusing the chosen thumb again opens its comment, so the user can add or change it later. On a touch screen, tapping the chosen thumb removes the rating instead.
  * Clicking the chosen thumb again removes the rating.
  * The chosen thumb and its comment stay while the page is open. After a reload the thumbs start unrated; a new rating replaces the earlier one in Intelligence.



Each change sends a `message.feedback` event to the active Trajectory. The newest event for a `feedbackId` is the current rating, and `rating: null` means the user removed it:

Copy Text
    
    
    {
      "type": "CUSTOM",
      "name": "message.feedback",
      "timestamp": 1790841239012,
      "value": {
        "seq": 12,
        "feedbackId": "5f0c6b1e-0b8f-4f6e-9a57-2f3d1c9a4e21:msg-42",
        "threadId": "5f0c6b1e-0b8f-4f6e-9a57-2f3d1c9a4e21",
        "messageId": "msg-42",
        "agentId": "default",
        "runId": "run-9",
        "rating": "down",
        "comment": "Picked the wrong deal",
        "response": "I approved deal 41 for you."
      }
    }

Like any Trajectory event, a rating given while capture reconnects or is stopped is not sent. A failed send is not retried. In both cases, the chat still shows the rating. A rating belongs to its Thread, so a later Trajectory can carry a change to it. Intelligence shows the rating next to the reply in the Trajectory, and Automatic Learning reads it with the session.

Your own `onThumbsUp` and `onThumbsDown` handlers still run when the user gives a rating, but not when the user removes one.

To change the rating UI:

  * Tooltips, comment placeholder, and send button label: set the [chat labels](https://docs.copilotkit.ai/reference/hooks/useCopilotChatConfiguration#copilotchatlabels).
  * Comment field: restyle or replace it with the assistant message's `feedbackComment` slot.



The comment popover is marked `data-copilotkit-ignore`, so capture records the saved comment, not each keystroke. Clicks on the thumbs are still captured as `click` events.

## Control capture programmaticallyCopy Anchor Link

The sections below change when capture runs and what it records. For every option and method, see the [API reference](https://docs.copilotkit.ai/intelligence/trajectories-reference).

### Capture only after consentCopy Anchor Link

Pass a boolean to tie capture to your application's consent control:

Copy Text
    
    
    <CopilotKitProvider runtimeUrl="/api/copilotkit" learning={hasConsent}>
      {children}
    </CopilotKitProvider>

The provider generates a Trajectory UUID. It stays the same across rerenders and reconnects while capture is on. When `hasConsent` becomes `false`, capture stops. Turning capture on again generates a new ID. Unmounting the provider also stops capture. Read the active ID from `copilotkit.trajectoryId`.

### Start and stop a Trajectory yourselfCopy Anchor Link

Set `autoStart: false`. The provider then waits for your app to start capture:

Copy Text
    
    
    <CopilotKitProvider
      runtimeUrl="/api/copilotkit"
      learning={{ autoStart: false }}
    >
      {children}
    </CopilotKitProvider>

Call Core when your app decides a session starts:

Copy Text
    
    
    import { useCopilotKit } from "@copilotkit/react-core/v2";
    
    function StartCaptureButton() {
      const { copilotkit } = useCopilotKit();
    
      async function startCapture() {
        const result = await copilotkit.startTrajectory();
        if (result.status === "error") {
          console.warn("Trajectory capture:", result.code);
        }
      }
    
      return (
        <button onClick={startCapture}>Start capture</button>
      );
    }

One Trajectory runs at a time. `copilotkit.stopTrajectory()` ends it and attempts a final batch. It does not wait for delivery or guarantee that the last events are saved.

### Record outcomesCopy Anchor Link

A click shows what a person did. It does not show whether the work succeeded. After your application operation succeeds, emit the outcome:

Copy Text
    
    
    import { useCopilotKit } from "@copilotkit/react-core/v2";
    
    function ApproveButton({
      dealId,
      approveDeal,
    }: {
      dealId: string;
      approveDeal: (id: string) => Promise<void>;
    }) {
      const { copilotkit } = useCopilotKit();
    
      async function approve() {
        await approveDeal(dealId);
        copilotkit.emitTrajectoryEvent("deal.approved", { dealId });
      }
    
      return (
        <button onClick={approve}>
          Approve
        </button>
      );
    }

The event belongs to the active Trajectory. Built-in names such as `click` are reserved. Your application controls the event payload. Automatic credential redaction does not inspect developer events.

### Name the actions that matterCopy Anchor Link

Click events include a short control name in `target.label`, such as `Approve`. See [Click labels](https://docs.copilotkit.ai/intelligence/captured-data#click-labels) for the sources and redaction rules. Input events include the edited field's name in `target.label`, such as `Greeting`, but not the typed text. See [Field labels](https://docs.copilotkit.ai/intelligence/captured-data#field-labels).

Add `data-copilotkit-action` for a stable, explicit action name:

Copy Text
    
    
    <button data-copilotkit-action="deal.approve" onClick={approve}>
      Approve
    </button>

### Handle capture errorsCopy Anchor Link

By default, Core logs setup errors with a code and a configuration hint. Pass `onError` to handle them in your app:

Copy Text
    
    
    <CopilotKitProvider
      runtimeUrl="/api/copilotkit"
      learning={{
        onError: ({ code }) => console.warn("Trajectory capture:", code),
      }}
    >
      {children}
    </CopilotKitProvider>

Capture pauses during a connection loss and reconnects with fresh credentials. It does not buffer developer events during recovery or resend failed batches. See [Batches](https://docs.copilotkit.ai/intelligence/captured-data#batches) for delivery limits and [Error codes](https://docs.copilotkit.ai/intelligence/trajectories-reference#error-codes) for each code.

How is this guide?

GoodBad

[Previous PageQuickstart](https://docs.copilotkit.ai/intelligence/trajectories-quickstart)[Next PageCaptured data](https://docs.copilotkit.ai/intelligence/captured-data)
