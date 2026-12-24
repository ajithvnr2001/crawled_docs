---
url: https://docs.copilotkit.ai/slack/rich-messages/
title: Rich messages and components
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:41.963250+00:00
---

# Rich messages and components

> Source: https://docs.copilotkit.ai/slack/rich-messages/

# Rich messages and components

Build portable channel UI that renders as Slack Block Kit or Microsoft Teams Adaptive Cards, with explicit provider fallbacks.

Copy MarkdownOpen

Channels JSX lets application code describe a message once and lets the selected provider renderer turn it into native UI. The same component can produce Slack Block Kit or a Microsoft Teams Adaptive Card.

## Enable Channels JSXCopy Anchor Link

Channels JSX does not use React at runtime. Point the TypeScript JSX transform at `@copilotkit/channels`:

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

Keep `"type": "module"` in `package.json` and use `.tsx` for files containing JSX.

## Build a portable status cardCopy Anchor Link

incident-card.tsx

Copy Text
    
    
    import {
      Context,
      Divider,
      Field,
      Fields,
      Header,
      Message,
      Section,
    } from "@copilotkit/channels/ui";
    
    export function IncidentCard(props: {
      id: string;
      summary: string;
      owner: string;
      status: string;
    }) {
      return (
        <Message>
          <Header>{`${props.id} · ${props.status}`}</Header>
          <Section>{props.summary}</Section>
          <Divider />
          <Fields>
            <Field>{`Owner: ${props.owner}`}</Field>
            <Field>{`Status: ${props.status}`}</Field>
          </Fields>
          <Context>Updated from the incident service</Context>
        </Message>
      );
    }

Post the component from a message handler or tool:

channel.tsx

Copy Text
    
    
    channel.onMessage(async ({ thread }) => {
      await thread.post(
        <IncidentCard
          id="INC-421"
          summary="Checkout latency is above the SLO."
          owner="Payments"
          status="Investigating"
        />,
      );
    });

Send any message in the conversation. The incident card appears with its header, summary, owner, and status.

Use named components with JSON-serializable props when they contain callbacks, then register them in `createChannel({ components: [...] })`. Pure display components do not need registration.

## Know what each provider rendersCopy Anchor Link

Channels component| Slack| Microsoft Teams  
---|---|---  
`Message`| Flattens to Block Kit; the current managed connector does not forward `accent`| Flattens into an Adaptive Card; `accent` has no native mapping  
`Header`| Header block| Large bold text block  
`Section`, `Markdown`| Slack `mrkdwn` section| Wrapped Adaptive Card text  
`Fields`, `Field`| Section fields; honors `Field.label`| Fact set; derives a label from `Label: value` text  
`Context`| Context block| Small, subtle text  
`Actions`, `Button`| Actions block and button| Top-level `Action.Submit` or `Action.OpenUrl`  
`Select`, `Input`| Native Block Kit controls| Adaptive Card inputs  
`Image`, `Divider`| Native image and divider blocks| Image and separator  
`Table`, `Row`, `Cell`| Native Slack table block| Adaptive Card 1.5 table  
`Chart`| Omitted by the Slack renderer| Teams chart extension where the client supports it  
  
Unknown or unsupported nodes are omitted instead of failing the whole message. That makes portable rendering resilient, but it also means the text around an optional visual must still carry the important result.

To post your own React component as an image, see [Posting JSX as images](https://docs.copilotkit.ai/slack/posting-jsx-as-images). To mix native text with React snapshots in one message, see [Render and carousel](https://docs.copilotkit.ai/slack/render-and-carousel).

`Select` and `Input` behave differently by provider:

  * Managed Slack: `Select` and `Input` dispatch their own callbacks.
  * Managed Teams: the fields submit with a `Button`'s `Action.Submit`, and that Button callback receives them in `ctx.values`. `Select.onSelect` and `Input.onSubmit` do not run.



Slack text is translated from GitHub-flavored Markdown to `mrkdwn`. Collections and strings are clamped to Slack's native limits. If a message exceeds the top-level block budget, the renderer adds a truncation notice.

Although the direct Slack renderer can return an attachment accent, the current cloud-hosted Intelligence post and update path forwards only blocks. Do not rely on `Message.accent` in a managed Slack workflow.

Do not put essential information only in `Chart`: the Slack renderer currently skips chart nodes. Pair a chart with a `Section`, `Fields`, or `Table`.

## Update a message safelyCopy Anchor Link

`thread.post()` returns a `MessageRef` that can be updated during the current managed delivery:

update.tsx

Copy Text
    
    
    const ref = await thread.post(<IncidentCard {...incident} status="Loading" />);
    
    await thread.update(ref, <IncidentCard {...incident} status="Investigating" />);

Do not persist that ref and assume it remains updateable in a later delivery. For a later button click, use the interaction's `message.ref`, check that `message.ref.id` is non-empty, and treat the update as best-effort.

Managed Slack supports post, update, and delete frames.

## Keep provider-specific payloads at the edgeCopy Anchor Link

The `{ raw: nativePayload, provider }` escape hatch is part of the low-level renderable type, but it is not portable. Tag Slack Block Kit with `provider: "slack"` and a Teams Adaptive Card object with `provider: "teams"`. A provider mismatch fails explicitly before the effect reaches the provider. Prefer Channels components in shared managed code.

Use [interactive messages and approvals](https://docs.copilotkit.ai/slack/interactive) for callbacks, or browse the [Channels UI reference](https://docs.copilotkit.ai/reference/channels/components/Message) for component props.

How is this guide?

GoodBad

[Previous PageIdentity and Memory](https://docs.copilotkit.ai/slack/identity-and-memory)[Next PagePosting JSX as images](https://docs.copilotkit.ai/slack/posting-jsx-as-images)
