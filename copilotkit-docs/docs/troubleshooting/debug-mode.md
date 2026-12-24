---
url: https://docs.copilotkit.ai/troubleshooting/debug-mode/
title: Debug Mode
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:38.478209+00:00
---

# Debug Mode

> Source: https://docs.copilotkit.ai/troubleshooting/debug-mode/

Troubleshooting

# Debug Mode

Enable debug mode to get detailed logging of the AG-UI event pipeline on both the server and client.

Copy MarkdownOpen

When your agent isn't behaving as expected (events are missing, state isn't updating, or tool calls aren't executing), you need visibility into the event pipeline. Runtime debug mode provides structured server-side logging; the frontend can inspect the resulting stream with browser network tools or the AG-UI Event Inspector.

Enable it to see:

  * What events your agent is emitting and whether they reach the client
  * Where in the pipeline events are being dropped or failing validation
  * The full lifecycle of a request from start to finish



For visual error display during local development (error banners, dev console), see [Error Debugging](https://docs.copilotkit.ai/troubleshooting/error-debugging). Debug mode focuses on event pipeline logging rather than UI-level error display.

## Enabling Debug ModeCopy Anchor Link

### Server-Side (Runtime)Copy Anchor Link

Pass `debug: true` to the `CopilotRuntime` constructor:

app/api/copilotkit/route.ts

Copy Text
    
    
    const runtime = new CopilotRuntime({
      agents: {
        // your agents
      },
      debug: true,
    });

This produces structured Pino logs (formatted by `pino-pretty`) with a `copilotkit-debug` component label:

Copy Text
    
    
    [14:32:01.123] DEBUG (copilotkit-debug): Agent run started
        agentName: "default"
        threadId: "abc-123"
    [14:32:01.130] DEBUG (copilotkit-debug): SSE stream opened
    [14:32:01.145] DEBUG (copilotkit-debug): Event emitted
        type: "TEXT_MESSAGE_START"
        messageId: "msg-1"
        role: "assistant"
    [14:32:01.200] DEBUG (copilotkit-debug): Event emitted
        type: "TEXT_MESSAGE_CONTENT"
        deltaLength: 42
    [14:32:01.250] DEBUG (copilotkit-debug): Event emitted
        type: "TEXT_MESSAGE_END"
    [14:32:01.260] DEBUG (copilotkit-debug): Event emitted
        type: "RUN_FINISHED"
    [14:32:01.261] DEBUG (copilotkit-debug): SSE stream completed
        eventCount: 4
        loggedEventCount: 4

Do not turn on debug mode in production. Debug mode writes a large volume of logs, especially in verbose mode.

### Client-SideCopy Anchor Link

Pass `debug={true}` to the `<CopilotKit>` provider:

Copy Text
    
    
    <CopilotKit
      runtimeUrl="/api/copilotkit"
      debug={true}
    >
      <YourApp />
    </CopilotKit>

The client passes this setting to the AG-UI transport. The AG-UI library decides if it logs anything. For full event logs, turn on `debug` in `CopilotRuntime`.

The server and client debug toggles are independent. Enabling debug on the client does not affect the server, and vice versa.

## Granular ConfigurationCopy Anchor Link

On `CopilotRuntime`, pass an object instead of `true` for fine-grained control over what gets logged:

Copy Text
    
    
    debug: {
      events: true,     // Log every event emitted/received
      lifecycle: true,  // Log request/run lifecycle (start, finish, error)
      verbose: false,   // Log full payloads instead of summaries
    }

### DefaultsCopy Anchor Link

Input| `events`| `lifecycle`| `verbose`  
---|---|---|---  
`debug: true`| `true`| `true`| `false`  
`debug: {}`| `true`| `true`| `false`  
`debug: { events: false }`| `false`| `true`| `false`  
  
When `debug` is a boolean (`true`), events and lifecycle logging are enabled but verbose mode is **off** by default (to avoid leaking PII in logs). To get full event payloads, explicitly opt in with `debug: { verbose: true }`.

### ExamplesCopy Anchor Link

Log only lifecycle events (no per-event logs):

Copy Text
    
    
    debug: { events: false, lifecycle: true }

Log events with full payloads but skip lifecycle:

Copy Text
    
    
    debug: { events: true, lifecycle: false, verbose: true }

## Troubleshooting with Debug ModeCopy Anchor Link

### Events Not Reaching the ClientCopy Anchor Link

Turn on debug mode on the server, then:

  1. Find `Event emitted` in the server logs. Make sure that the expected events are there.
  2. Make sure that `SSE stream completed` shows the expected `eventCount`.
  3. Open the Network tab in the browser. Make sure that the SSE events arrive.



### Tool Calls Not ExecutingCopy Anchor Link

Turn on debug mode on the server, then:

  1. Find `TOOL_CALL_START` in the server logs.
  2. Make sure that `TOOL_CALL_ARGS` and `TOOL_CALL_END` follow it.
  3. Make sure that the same events appear in the SSE stream in the Network tab.



### State Not UpdatingCopy Anchor Link

Look for `STATE_SNAPSHOT` or `STATE_DELTA` events in server logs. If they appear in the server logs but not in the browser's SSE stream, something between the server and the browser drops them. Open the Network tab and make sure that a proxy does not buffer or cut off the response.

## What Gets LoggedCopy Anchor Link

### Server-Side LogsCopy Anchor Link

Category| Log Message| Description  
---|---|---  
Lifecycle| `Agent run started`| An agent run was initiated, includes agent name and thread ID  
Lifecycle| `SSE stream opened`| The SSE response stream was created  
Lifecycle| `SSE stream completed`| The stream finished, includes total event count  
Lifecycle| `SSE stream errored`| The stream encountered an error  
Events| `Event emitted`| Each AG-UI event as it's written to the stream  
  
In **summary mode** (verbose off), event logs include key identifiers like `messageId`, `toolCallId`, `toolCallName`, `role`, and content lengths instead of full payloads.

How is this guide?

GoodBad

[Previous PageInspector and dev console](https://docs.copilotkit.ai/troubleshooting/inspector-dev-console)[Next PageAG-UI Event Inspector](https://docs.copilotkit.ai/troubleshooting/event-inspector)
