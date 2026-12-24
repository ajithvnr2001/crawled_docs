---
url: https://docs.copilotkit.ai/slack/interactive/
title: Interactive messages and approvals
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:41.402764+00:00
---

# Interactive messages and approvals

> Source: https://docs.copilotkit.ai/slack/interactive/

# Interactive messages and approvals

Render portable Slack and Teams UI, handle actions, and resume interrupted agent runs without blocking a managed delivery.

Copy MarkdownOpen

Channels JSX renders portable components as native channel UI. Use it for buttons, summaries, and human approval without maintaining provider payloads by hand.

On Slack, Channels JSX renders as Block Kit. Button clicks return as `block_actions` events through the signed managed webhook.

Use the current Slack manifest

Newly generated Slack manifests enable **Interactivity** and configure the managed callback URL. If the app came from an older manifest, do these steps before you test buttons:

  1. Open the Channel in Intelligence.
  2. Copy the generated manifest from its Slack setup instructions.
  3. Apply the manifest to the app and reinstall the app.
  4. Paste the current Bot User OAuth token into Intelligence.



See [Configure the Channel in Intelligence](https://docs.copilotkit.ai/slack/intelligence).

## Enable Channels JSXCopy Anchor Link

The package is ESM-only. Keep `"type": "module"` in `package.json` and add:

tsconfig.json

Copy Text
    
    
    {
      "compilerOptions": {
        "target": "ES2022",
        "module": "NodeNext",
        "moduleResolution": "NodeNext",
        "jsx": "react-jsx",
        "jsxImportSource": "@copilotkit/channels",
        "strict": true,
        "noEmit": true
      },
      "include": ["*.ts", "*.tsx"]
    }

## Post a native actionCopy Anchor Link

Define a named component and register it on the Channel:

approval-card.tsx

Copy Text
    
    
    import {
      Actions,
      Button,
      Header,
      Message,
      Section,
    } from "@copilotkit/channels/ui";
    
    export function ApprovalCard({ summary }: { summary: string }) {
      return (
        <Message>
          <Header>Approval required</Header>
          <Section>{summary}</Section>
          <Actions>
            <Button
              style="primary"
              value={{ approved: true }}
              onClick={async ({ thread, message, action }) => {
                const value = action.value;
                if (value === undefined) {
                  await thread.post(
                    "The approval value was missing. Please try again.",
                  );
                  return;
                }
    
                // Refuses a click that may not resume, before the card changes.
                await thread.assertCanResume();
    
                if (message.ref.id) {
                  try {
                    await thread.update(
                      message.ref,
                      <Message>
                        <Header>Approved</Header>
                        <Section>{summary}</Section>
                      </Message>,
                    );
                  } catch {
                    // Updating the card is best-effort; always resume the agent.
                  }
                }
                await thread.resume(value);
              }}
            >
              Approve
            </Button>
            <Button
              style="danger"
              value={{ approved: false }}
              onClick={async ({ thread, message, action }) => {
                const value = action.value;
                if (value === undefined) {
                  await thread.post(
                    "The approval value was missing. Please try again.",
                  );
                  return;
                }
    
                // Refuses a click that may not resume, before the card changes.
                await thread.assertCanResume();
    
                if (message.ref.id) {
                  try {
                    await thread.update(
                      message.ref,
                      <Message>
                        <Header>Rejected</Header>
                        <Section>{summary}</Section>
                      </Message>,
                    );
                  } catch {
                    // Updating the card is best-effort; always resume the agent.
                  }
                }
                await thread.resume(value);
              }}
            >
              Reject
            </Button>
          </Actions>
        </Message>
      );
    }

channel.tsx

Copy Text
    
    
    import { createChannel } from "@copilotkit/channels";
    import { ApprovalCard } from "./approval-card.js";
    import { makeAgent } from "./agent.js";
    
    function required(name: string): string {
      const value = process.env[name];
      if (!value) throw new Error(`Missing ${name}`);
      return value;
    }
    
    const channel = createChannel({
      name: required("CHANNEL_CODE"),
      identifyUser: "platform",
      agent: makeAgent,
      components: [ApprovalCard],
    });
    
    channel.onInterrupt<{ summary: string }>(
      "on_interrupt",
      async ({ payload, thread }) => {
        await thread.post(<ApprovalCard summary={payload.summary} />);
      },
    );

Registration lets the action registry rebuild a named component when a later click arrives. Keep component props JSON-serializable.

Treat an interaction message as updateable only when `message.ref.id` is non-empty. The card update in this example is best-effort: a missing ref or a failed update must not prevent `thread.resume(value)` from continuing the approval.

`thread.assertCanResume()` applies the same rules as `resume` and consumes nothing, so a refused click throws before the card changes. Let the error propagate: the SDK refuses the click and logs why. On Slack, including managed Slack, the person who clicked also sees a private message saying why, as they do in WhatsApp and in a Teams personal chat, where a reply is already private. In a Teams group chat or channel and on Discord the refusal is only logged, because there is no reply limited to the clicker, so the click appears to do nothing. A `catch` around either call hides the refusal.

Only one control posted during a run can resume it, whether `onInterrupt` or a tool posted it. Once Approve has resumed the run, Reject and a second click on Approve are refused as already answered, even while the resumed run is still going. Two clicks at the same moment can both pass `assertCanResume`, so both can update the card and it can show the choice that lost, but only one resumes.

## Choose who can approveCopy Anchor Link

By default only the provider account that started the run can resume it. To let anyone in the conversation approve, pass the same option to both calls:

Copy Text
    
    
    await thread.assertCanResume({ answerableBy: "conversation" });
    // update the card
    await thread.resume(value, { answerableBy: "conversation" });

The check matches the account id that started the chain, whatever its kind, so a chain started by a bot can be resumed only by that bot. If people should approve bot-started runs, pass `answerableBy: "conversation"`. The same applies to a run whose starting account has no id: without the option, clicks on its cards are refused.

### Migrating to initiator-only approvalsCopy Anchor Link

Earlier versions let anyone in the conversation resume. After upgrading:

  * Pass `answerableBy: "conversation"` to `resume` wherever a teammate is meant to approve, or the click is refused. Cards already posted follow the new default too.
  * Add `await thread.assertCanResume()` before anything a refused click must not do, passing the same `answerableBy` value as `resume`. For teammate approvals, use `await thread.assertCanResume({ answerableBy: "conversation" })`. A handler that updates the card and then calls `resume` would otherwise show "Approved" on a click that was refused.
  * Don't swallow errors from `resume`. Refusals reach the SDK as errors with stable codes: `channel_action_not_initiator`, `channel_action_already_claimed`, and `channel_choice_initiator_unknown`.
  * A second control of a run no longer starts a second resumed run. Cards posted before the upgrade keep the old limit: each control is one-use, so two different controls on such a card can still each resume.
  * `awaitChoice` inside a resumed run now belongs to the person who started the chain, not whoever resumed it.



## Use post-and-resume for managed approvalsCopy Anchor Link

Managed deliveries cannot wait inside `thread.awaitChoice()`. The click arrives as a separate claimed delivery, so blocking the first delivery would prevent the approval from being processed.

For an agent that emits the SDK-supported `on_interrupt` event, the safe flow is:

  1. The agent emits an `on_interrupt` event.
  2. `channel.onInterrupt` posts the registered component and returns.
  3. Intelligence acknowledges the original turn.
  4. A later click calls `thread.assertCanResume()`, updates the card when possible, and calls `thread.resume(value)`.
  5. The SDK re-enters the agent with the approval result.



To check the flow, ask the agent for an action that needs approval. The **Approval required** card appears. Click **Approve**. The card changes to **Approved** , and the agent continues with `{ approved: true }`.

The selected agent framework decides how it emits and consumes the interrupt. Follow its [human-in-the-loop guide](https://docs.copilotkit.ai/human-in-the-loop) for the agent-side interrupt; keep the Channel handler limited to portable presentation and `resume`.

Framework interrupt support is not universal

Only a DeepAgent tool-driven approval is tested on the managed path. It emits `on_interrupt`, returns from delivery, then resumes from a later interaction. For every other backend, follow its human-in-the-loop guide. Then run a real provider test and make sure that:

  * the interrupt reaches `onInterrupt`
  * the handler returns
  * the later click calls `resume`
  * the agent consumes the value



The default `sanitizeAgentEvents` behavior repairs a known event-validation issue. It does not add framework interrupt support.

Restart durability for callbacks

On the managed connection, the SDK stores action snapshots in Intelligence by default. A click on a card from a registered component still runs after a restart. Pass `createChannel({ store: { adapter } })` only to use your own backend. See [Persistence and scaling](https://docs.copilotkit.ai/slack/persistence-and-scaling).

## Capability differencesCopy Anchor Link

Text and sections are the portable baseline. Interactive behavior also depends on the selected provider's app configuration:

  * Slack can deliver buttons, selects, and inputs through Block Kit. Current generated manifests enable Interactivity; for an older app, open the Channel in Intelligence, apply the generated manifest from its Slack setup instructions, and reinstall it. See [Configure the Channel in Intelligence](https://docs.copilotkit.ai/slack/intelligence).



Other provider-specific features remain capability-gated:

  * Incoming reactions can be handled when Intelligence delivers them, and the managed adapter supports adding or removing documented portable reactions.
  * Modal open/submit callbacks are direct-adapter capabilities, not part of the managed Slack or Teams realtime path.
  * Ephemeral messages, conversation titles, and suggested prompts may return `{ ok: false }`; check the result when your workflow depends on them.



Use the [JSX callback reference](https://docs.copilotkit.ai/reference/channels/types/JSXCallbacks) for handler arguments and the [Thread API](https://docs.copilotkit.ai/reference/channels/classes/Thread) for post, update, and resume signatures.

How is this guide?

GoodBad

[Previous PageRender and carousel](https://docs.copilotkit.ai/slack/render-and-carousel)[Next PageCommands and reactions](https://docs.copilotkit.ai/slack/commands-and-reactions)
