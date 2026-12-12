---
url: https://docs.copilotkit.ai/voice/
title: Voice
method: scrapling+scrapegraph
fetched_at: 2026-12-12T17:58:07.976722+00:00
---

# Voice

> Source: https://docs.copilotkit.ai/voice/

Chat

# Voice

Real-time speech-to-text in the chat composer. The user speaks, the runtime transcribes, the agent runs the resulting prompt.

Copy MarkdownOpen

Voice

DemoCode

[](https://showcase-built-in-agent-production.up.railway.app/demos/voice "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/built-in-agent/src/app/demos/voice "View the code on GitHub")

Waking up the demo

You have a working chat surface and you want users to be able to speak instead of type. By the end of this guide, the chat composer will sprout a mic button, recorded audio will be transcribed by the runtime, and the transcript will appear in the composer, ready to send.

## When to use thisCopy Anchor Link

  * **Hands-free or accessibility flows** where typing isn't the right input modality.
  * **Mobile or kiosk surfaces** where a long voice query is faster than thumb-typing.
  * **Demo and test loops** where you want canned audio to drive the chat without a microphone.



If you only need file uploads (audio, images, video, documents), use [Multimodal Attachments](https://docs.copilotkit.ai/multimodal-attachments) instead. Voice is specifically about live transcription of recorded speech into chat input.

## FrontendCopy Anchor Link

Render `<CopilotChat />` from `@copilotkit/react-core/v2`. It shows the mic button when the runtime advertises `audioFileTranscriptionEnabled: true` on its `/info` endpoint. You turn that on in the Backend section.

page.tsx

Copy Text
    
    
    import { CopilotKit } from "@copilotkit/react-core/v2";
    import { VoiceChat } from "./voice-chat";
    
    export default function VoiceDemoPage() {
      return (
        <CopilotKit
          runtimeUrl="/api/copilotkit-voice"
          agent="voice-demo"
          useSingleEndpoint={false}
          // The dev-only `<cpk-web-inspector>` overlay (auto-enabled on
          // localhost via shouldShowDevConsole) intercepts pointer events
          // on top of the voice sample-audio button, so dev/D5 probe runs
          // can't click it through Playwright. Production isn't localhost
          // so the inspector never mounts there — voice is D5 in prod and
          // D4 locally for this reason alone. Disable explicitly here so
          // the demo behaves the same in both environments.
          enableInspector={false}
        >
          <VoiceChat />
        </CopilotKit>
      );
    }

If the snippet renders `<VoiceChat />`, that is a demo wrapper around `<CopilotChat />` and a sample-audio button. In your app, render `<CopilotChat />` in its place.

The `runtimeUrl="/api/copilotkit-voice"` points the browser to your Next.js API route. When the user clicks the mic, the chat captures audio, POSTs it to that runtime route's `/transcribe` endpoint, and puts the resulting transcript into the composer. The user reviews the text and sends it.

## BackendCopy Anchor Link

### Next.js API routeCopy Anchor Link

  1. Create the route file `app/api/copilotkit-voice/[[...slug]]/route.ts`. The `[[...slug]]` catch-all lets the runtime serve `/info`, `/agent/:id/run`, and `/transcribe` under the `/api/copilotkit-voice` base path.
  2. In that file, create a `CopilotRuntime` with a `transcriptionService`. Serve it with `createCopilotRuntimeHandler` from `@copilotkit/runtime/v2`. The V1 wrapper drops the `transcriptionService` option.
  3. Set `basePath` to `/api/copilotkit-voice`, the directory path of the route.



route.ts

Copy Text
    
    
    import type { NextRequest } from "next/server";
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
      InMemoryAgentRunner,
    } from "@copilotkit/runtime/v2";
    import { createBuiltInAgent } from "@/lib/factory/tanstack-factory";
    import { createTranscriptionService } from "@/lib/transcription-service";
    // Wrap handlers so inbound x-* headers (e.g. x-aimock-context) are bound
    // into ALS for the factory's `forwardingFetch` to re-attach on outbound
    // LLM calls. See @/lib/header-forwarding for the full rationale.
    import { withForwardedHeaders } from "@/lib/header-forwarding";
    
    let cachedHandler: ((req: Request) => Promise<Response>) | null = null;
    function getHandler(): (req: Request) => Promise<Response> {
      if (cachedHandler) return cachedHandler;
    
      const runtime = new CopilotRuntime({
        agents: { "voice-demo": createBuiltInAgent() },
        runner: new InMemoryAgentRunner(),
        transcriptionService: createTranscriptionService(),
      });
    
      cachedHandler = createCopilotRuntimeHandler({
        runtime,
        basePath: "/api/copilotkit-voice",
      });
      return cachedHandler;
    }
    
    export const POST = (req: NextRequest) =>
      withForwardedHeaders(req, () => getHandler()(req));
    export const GET = (req: NextRequest) =>
      withForwardedHeaders(req, () => getHandler()(req));
    export const PUT = (req: NextRequest) =>
      withForwardedHeaders(req, () => getHandler()(req));
    export const DELETE = (req: NextRequest) =>
      withForwardedHeaders(req, () => getHandler()(req));

Imports from local paths that start with `@/` are demo helpers. In your app, replace them with your own agent and transcription service. The guarded service in Custom transcription backends is one example.

With `transcriptionService` set, the runtime advertises `audioFileTranscriptionEnabled: true` on `/info` (which is what tells the chat to render the mic button) and routes `POST /transcribe` to the service.

Without a service, `/transcribe` answers 503

A runtime with no `transcriptionService` still serves the route, and answers every request `503` with `{ "error": "service_not_configured" }`. The mic button never appears, and no server error shows. If the mic button does not appear, open `/info` and make sure that `audioFileTranscriptionEnabled` is `true`.

### Custom transcription backendsCopy Anchor Link

`TranscriptionService` from `@copilotkit/runtime/v2` is an abstract class. Subclass it to plug in any transcription provider: Whisper, AssemblyAI, Deepgram, or your own model. `@copilotkit/voice` ships `TranscriptionServiceOpenAI`, which uses OpenAI Whisper.

TranscriptionServiceOpenAI takes an openai 5.x client

`@copilotkit/voice` depends on `openai` `^5.9.0`, and the `openai` option of `TranscriptionServiceOpenAI` is typed against the copy of `openai` that `@copilotkit/voice` resolves. Pass an `OpenAI` instance created from that same installed copy. The `OpenAI` class has private (`#private`) members, so an instance from another copy or another major version fails type-checking, even when it looks the same.

If your app uses an `openai` major version other than 5, either:

  * align your app on `openai` 5.x, so your app and `@copilotkit/voice` share one copy, or
  * subclass `TranscriptionService` and call your own client inside `transcribeFile`.



Return a string, and let provider errors through

`transcribeFile` returns the transcript as a string, so returning a richer object is a type error. The handler sends it to the client as `{ text, size, type }`.

Let the provider's own errors propagate unchanged. The runtime classifies failures by reading the error text for markers like `rate`, `429`, `auth` and `too long`, so a provider message such as `OpenAI returned 429 rate limited` maps to the right error code on its own. Replacing it with your own wording bypasses that and everything lands as a generic provider error.

Create the service only when its API key is set. If the key is missing, omit `transcriptionService`. The runtime then reports the capability as disabled and hides the mic. A direct call to `/transcribe` returns the 503 described above:

transcription-service.ts

Copy Text
    
    
    import { TranscriptionServiceOpenAI } from "@copilotkit/voice";
    import { OpenAI } from "openai";
    
    const OPENAI_TRANSCRIPTION_URL = "https://api.openai.com/v1";
    
    export function createTranscriptionService(
      env: NodeJS.ProcessEnv = process.env,
    ): TranscriptionServiceOpenAI | undefined {
      const apiKey = env.OPENAI_TRANSCRIPTION_API_KEY;
      if (!apiKey) return undefined;
    
      return new TranscriptionServiceOpenAI({
        openai: new OpenAI({
          apiKey,
          baseURL: env.OPENAI_TRANSCRIPTION_BASE_URL ?? OPENAI_TRANSCRIPTION_URL,
        }),
      });
    }

Open the chat. Click the mic, say "What is the weather in Tokyo?", and click the mic again. The text appears in the composer, ready to send.

## Testing and calling `/transcribe` directlyCopy Anchor Link

### Driving the demo without a micCopy Anchor Link

For Playwright runs, screenshots, or any flow where prompting for mic permissions is awkward, ship a button that emits a canned sample phrase through an `onTranscribed` callback, bypassing the transcription endpoint entirely:

sample-audio-button.tsx

Copy Text
    
    
    export function SampleAudioButton({
      onTranscribed,
      sampleText,
    }: SampleAudioButtonProps) {
      return (
        <button
          type="button"
          data-testid="voice-sample-audio-button"
          onClick={() => onTranscribed(sampleText)}
          title={`Inserts: "${sampleText}"`}
          className="inline-flex w-fit items-center gap-2 rounded-md border border-black/10 bg-white px-3 py-1.5 text-xs font-medium hover:bg-black/5 dark:border-white/10 dark:bg-black/30 dark:hover:bg-white/10"
        >
          <span aria-hidden>🎙</span>
          <span>Try a sample audio</span>
        </button>
      );
    }

The parent chat component can then drop that text into the composer's textarea (matched via `data-testid="copilot-chat-textarea"`) using the native value setter and a synthetic `input` event so React's managed state updates correctly.

Calling `/transcribe` yourself

The chat handles this for you; these are the rules if you post to the route directly. As multipart, the audio field must be named `audio`. Any other name reads as absent and the route answers `invalid_request`. As JSON, `mimeType` is required alongside the base64 `audio`, and a payload without it is rejected the same way.

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/voice)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/voice)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/langgraph-fastapi/voice)### [Langchain DeepAgents](https://docs.copilotkit.ai/deepagents/voice)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/google-adk/voice)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/google-adk-js/voice)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/mastra/voice)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/crewai-crews/voice)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/pydantic-ai/voice)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/google-antigravity/voice)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/openai-agents-python/voice)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/cloudflare-agents/voice)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/claude-sdk-python/voice)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/claude-sdk-typescript/voice)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/agno/voice)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/ag2/voice)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/llamaindex/voice)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/strands/voice)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/strands-typescript/voice)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/ms-agent-python/voice)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/ms-agent-dotnet/voice)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/ms-agent-harness-dotnet/voice)

How is this guide?

GoodBad

[Previous PageMultimodal Attachments](https://docs.copilotkit.ai/multimodal-attachments)[Next PageReasoning](https://docs.copilotkit.ai/generative-ui/reasoning)
