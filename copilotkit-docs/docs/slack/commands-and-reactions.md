---
url: https://docs.copilotkit.ai/slack/commands-and-reactions/
title: Commands and reactions
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:43.059066+00:00
---

# Commands and reactions

> Source: https://docs.copilotkit.ai/slack/commands-and-reactions/

# Commands and reactions

Understand managed command routing and handle provider reactions through typed Channels APIs.

Copy MarkdownOpen

Managed Slack and Teams treat leading-slash text as ordinary message content. Reaction handlers let an agent respond to lightweight feedback without treating every emoji as a new chat message.

## Managed commands are not dispatchedCopy Anchor Link

The generated Slack manifest does not register slash commands, and managed Teams does not interpret `/name` prefixes. A message such as `/triage customer` therefore reaches `onMessage` or `onMention` as normal text.

`defineChannelCommand`, `commands`, and `onCommand` remain available for direct adapters that emit native command events. They do not opt a managed Slack or Teams Channel into command routing.

## Route mentions and ordinary messagesCopy Anchor Link

Register `onMessage` for ordinary provider messages. Each inbound message runs exactly one handler:

  * A bot mention runs `onMention`. If you did not register `onMention`, it runs `onMessage`.
  * Any other message runs `onMessage`.



The current generated manifest subscribes to ordinary channel, private-channel, group-DM, and direct-message events in addition to `app_mention`. A Slack app created from an older manifest may need the current event subscriptions and bot scopes applied, followed by an app reinstall.

## Handle incoming reactionsCopy Anchor Link

Known Slack shortcodes and Teams reaction tokens are normalized to portable names. The portable outbound set is `thumbs_up`, `thumbs_down`, `heart`, `fire`, `eyes`, `refresh`, `thinking`, and `tada`.

channel.ts

Copy Text
    
    
    channel.onReaction("eyes", async ({ added, thread, user }) => {
      await thread.post(
        added
          ? `${user?.name ?? "Someone"} marked this response for follow-up.`
          : `${user?.name ?? "Someone"} removed the follow-up marker.`,
      );
    });

Omit the emoji argument to receive every added and removed reaction:

channel.ts

Copy Text
    
    
    channel.onReaction(async ({ emoji, rawEmoji, added, thread }) => {
      audit.record({ emoji, rawEmoji, added });
      await thread.post("Reaction recorded.");
    });

`emoji` is the normalized value when the SDK recognizes it. `rawEmoji` retains the provider token for custom or unmapped emoji.

Output-free handlers are supported

The SDK finalizes and acknowledges a managed turn even when its handler posts no message. Managed delivery is still at-least-once, so make silent audit or database writes idempotent.

The generated Slack manifest subscribes to `reaction_added` and `reaction_removed`. Managed ingress routes reactions on bot output and on user-authored roots and replies back to their existing managed conversation; reactions on unrelated workspace messages are ignored.

## Attach a reaction handler to one messageCopy Anchor Link

Use `Message.onReaction` when only one posted component should react:

feedback-card.tsx

Copy Text
    
    
    import { Message, Section } from "@copilotkit/channels/ui";
    
    export function FeedbackCard({ answerId }: { answerId: string }) {
      return (
        <Message
          onReaction={async (emoji, reaction) => {
            if (reaction.added && emoji === "thumbs_up") {
              await feedback.record(answerId, reaction.user?.id);
              await reaction.thread.post("Thanks for the feedback.");
              return;
            }
            await reaction.thread.post("Reaction update received.");
          }}
        >
          <Section>React with 👍 if this solved the problem.</Section>
        </Message>
      );
    }

Register `FeedbackCard` in `createChannel({ components: [FeedbackCard] })`. The SDK reloads the component snapshot that owns the callback. On a managed Channel, Intelligence stores that snapshot, so the callback survives a process restart.

Add or remove the bot's reaction with the delivery-scoped reference from the current message or transcript:

channel.ts

Copy Text
    
    
    channel.onMessage(async ({ message, thread }) => {
      await thread.react(message.ref, "eyes");
      await thread.unreact(message.ref, "eyes");
    });

The portable set works on managed Slack and Teams. A provider-native string is allowed when your code branches on the native provider: use `message.platform` in a message handler or `reaction.thread.platform` in `onReaction`. Unsupported values fail explicitly.

To check the handler, post `FeedbackCard` and react to it with 👍. The bot replies "Thanks for the feedback." in the same thread.

See the [command reference](https://docs.copilotkit.ai/reference/channels/functions/defineChannelCommand) and [Message reference](https://docs.copilotkit.ai/reference/channels/components/Message) for the complete handler shapes.

How is this guide?

GoodBad

[Previous PageInteractive messages and approvals](https://docs.copilotkit.ai/slack/interactive)[Next PageFiles and multimodal input](https://docs.copilotkit.ai/slack/files-and-multimodality)
