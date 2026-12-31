---
url: https://developers.cloudflare.com/agents/examples/voice-agent/
title: Voice agent \u00b7 Cloudflare Agents docs
method: scrapling+scrapegraph
fetched_at: 2026-12-31T09:04:43.015003+00:00
---

# Voice agent · Cloudflare Agents docs

> Source: https://developers.cloudflare.com/agents/examples/voice-agent/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Agents](https://developers.cloudflare.com/agents/)
  3. /Examples
  4. /Voice agent



# Voice agent

Last updated Dec 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create the project2\. Configure the project3\. Build the server4\. Build the client5\. Run itAdding pipeline hooksUsing third-party providersNext steps

Build a voice agent that listens to users, thinks with an LLM, and speaks back — all in real-time over WebSocket. Beta

By the end of this guide you will have:

  * A server-side voice agent with speech-to-text and text-to-speech
  * An LLM-powered `onTurn` handler that streams responses
  * Tools that the agent can call during conversation
  * A React client with a push-to-talk style UI



## Prerequisites

  * A Cloudflare account with [Workers AI](https://developers.cloudflare.com/workers-ai/) access
  * Node.js 22.19 or later
  * The [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/), signed in with `cf auth login`



## 1\. Create the project
    
    
    cf init voice-agent
    cd voice-agent

Install the Agents SDK, the AI SDK, and React:

npmyarnpnpmbun
    
    
    npm i agents ai @ai-sdk/provider zod react react-dom
    
    
    yarn add agents ai @ai-sdk/provider zod react react-dom
    
    
    pnpm add agents ai @ai-sdk/provider zod react react-dom
    
    
    bun add agents ai @ai-sdk/provider zod react react-dom

npmyarnpnpmbun
    
    
    npm i -D @vitejs/plugin-react @types/react @types/react-dom
    
    
    yarn add -D @vitejs/plugin-react @types/react @types/react-dom
    
    
    pnpm add -D @vitejs/plugin-react @types/react @types/react-dom
    
    
    bun add -d @vitejs/plugin-react @types/react @types/react-dom

## 2\. Configure the project

Replace `cloudflare.config.ts` to add a Workers AI binding and a Durable Object for your voice agent:

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    	worker: {
    		name: "voice-agent",
    		entrypoint,
    		compatibilityDate: "2026-12-17",
    		compatibilityFlags: ["nodejs_compat"],
    		exports: {
    			MyVoiceAgent: exports.durableObject({ storage: "sqlite" }),
    		},
    		env: {
    			AI: bindings.ai({ dev: { remote: true } }),
    			MyVoiceAgent: bindings.durableObject({
    				worker: "voice-agent",
    				exportName: "MyVoiceAgent",
    			}),
    		},
    	},
    });

Workers AI has no local version, so `remote: true` sends model calls to your account during local development.

In `vite.config.ts`, add the React plugin before the Cloudflare plugin. Keep the rest of the file:

vite.config.tsts
    
    
    import { cloudflare } from "@cloudflare/vite-plugin";
    import react from "@vitejs/plugin-react";
    import { defineConfig } from "vite-plus";
    
    export default defineConfig({
    	plugins: [react(), cloudflare()],
    	// ...
    });

In `tsconfig.json`, add the browser types and JSX to `compilerOptions`:

tsconfig.jsonjson
    
    
    {
    	"compilerOptions": {
    		"lib": ["es2024", "dom", "dom.iterable"],
    		"jsx": "react-jsx"
    		// ...
    	}
    }

## 3\. Build the server

Replace `src/index.ts` with the following. The `withVoice` mixin adds the full voice pipeline — STT, sentence chunking, TTS, and conversation persistence — to a standard `Agent` class.

src/index.jsjs
    
    
    import { Agent, routeAgentRequest } from "agents";
    import { withVoice, WorkersAIFluxSTT, WorkersAITTS } from "agents/voice";
    import { streamText, tool, stepCountIs } from "ai";
    import { createAI } from "agents/models/ai-sdk";
    import { z } from "zod";
    
    const VoiceAgent = withVoice(Agent);
    
    export class MyVoiceAgent extends VoiceAgent {
    	transcriber = new WorkersAIFluxSTT(this.env.AI);
    	tts = new WorkersAITTS(this.env.AI);
    
    	async onTurn(transcript, context) {
    		const ai = createAI({ binding: this.env.AI });
    
    		const result = streamText({
    			model: ai("@cf/deepseek-ai/deepseek-v4.1-flash-1214"),
    			system:
    				"You are a helpful voice assistant. Keep responses concise — you are being spoken aloud.",
    			messages: [
    				...context.messages.map((m) => ({
    					role: m.role,
    					content: m.content,
    				})),
    				{ role: "user", content: transcript },
    			],
    			tools: {
    				get_current_time: tool({
    					description: "Get the current date and time.",
    					inputSchema: z.object({}),
    					execute: async () => ({
    						time: new Date().toLocaleTimeString("en-US", {
    							hour: "2-digit",
    							minute: "2-digit",
    						}),
    					}),
    				}),
    			},
    			stopWhen: stepCountIs(3),
    			abortSignal: context.signal,
    		});
    
    		return result.textStream;
    	}
    
    	async onCallStart(connection) {
    		await this.speak(connection, "Hi there! How can I help you today?");
    	}
    }
    
    export default {
    	async fetch(request, env) {
    		return (
    			(await routeAgentRequest(request, env)) ??
    			new Response("Not found", { status: 404 })
    		);
    	},
    };

src/index.tsts
    
    
    import { Agent, routeAgentRequest, type Connection } from "agents";
    import {
    	withVoice,
    	WorkersAIFluxSTT,
    	WorkersAITTS,
    	type VoiceTurnContext,
    } from "agents/voice";
    import { streamText, tool, stepCountIs } from "ai";
    import { createAI } from "agents/models/ai-sdk";
    import { z } from "zod";
    
    const VoiceAgent = withVoice(Agent);
    
    export class MyVoiceAgent extends VoiceAgent<Env> {
    	transcriber = new WorkersAIFluxSTT(this.env.AI);
    	tts = new WorkersAITTS(this.env.AI);
    
    	async onTurn(transcript: string, context: VoiceTurnContext) {
    		const ai = createAI({ binding: this.env.AI });
    
    		const result = streamText({
    			model: ai("@cf/deepseek-ai/deepseek-v4.1-flash-1214"),
    			system:
    				"You are a helpful voice assistant. Keep responses concise — you are being spoken aloud.",
    			messages: [
    				...context.messages.map((m) => ({
    					role: m.role as "user" | "assistant",
    					content: m.content,
    				})),
    				{ role: "user" as const, content: transcript },
    			],
    			tools: {
    				get_current_time: tool({
    					description: "Get the current date and time.",
    					inputSchema: z.object({}),
    					execute: async () => ({
    						time: new Date().toLocaleTimeString("en-US", {
    							hour: "2-digit",
    							minute: "2-digit",
    						}),
    					}),
    				}),
    			},
    			stopWhen: stepCountIs(3),
    			abortSignal: context.signal,
    		});
    
    		return result.textStream;
    	}
    
    	async onCallStart(connection: Connection) {
    		await this.speak(connection, "Hi there! How can I help you today?");
    	}
    }
    
    export default {
    	async fetch(request: Request, env: Env) {
    		return (
    			(await routeAgentRequest(request, env)) ??
    			new Response("Not found", { status: 404 })
    		);
    	},
    } satisfies ExportedHandler<Env>;

Key points:

  * `WorkersAIFluxSTT` handles continuous speech-to-text — the model detects when the user finishes speaking.
  * `WorkersAITTS` converts the LLM response to audio, sentence by sentence.
  * `onTurn` receives the transcript and returns a stream. The mixin handles chunking the stream into sentences and synthesizing each one.
  * `onCallStart` sends a greeting when the user connects.
  * `context.messages` contains completed conversation history before the current transcript.
  * `context.signal` is aborted if the user interrupts or disconnects.



## 4\. Build the client

Create `index.html` in the project root:

index.htmlhtml
    
    
    <!doctype html>
    <html lang="en">
    	<head>
    		<meta charset="UTF-8" />
    		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
    		<title>Voice agent</title>
    	</head>
    	<body>
    		<div id="root"></div>
    		<script type="module" src="/src/client.tsx"></script>
    	</body>
    </html>

Create `src/client.tsx` with a React component using the `useVoiceAgent` hook. The hook manages the WebSocket connection, mic capture, audio playback, and interrupt detection.

src/client.tsxtsx
    
    
    import { createRoot } from "react-dom/client";
    import { useVoiceAgent } from "agents/voice/react";
    
    function App() {
    	const {
    		status,
    		transcript,
    		interimTranscript,
    		metrics,
    		audioLevel,
    		isMuted,
    		startCall,
    		endCall,
    		toggleMute,
    	} = useVoiceAgent({ agent: "MyVoiceAgent" });
    
    	return (
    		<div>
    			<h1>Voice Agent</h1>
    			<p>Status: {status}</p>
    
    			<div>
    				<button onClick={status === "idle" ? startCall : endCall}>
    					{status === "idle" ? "Start Call" : "End Call"}
    				</button>
    				{status !== "idle" && (
    					<button onClick={toggleMute}>{isMuted ? "Unmute" : "Mute"}</button>
    				)}
    			</div>
    
    			{interimTranscript && (
    				<p>
    					<em>{interimTranscript}</em>
    				</p>
    			)}
    
    			{transcript.map((msg, i) => (
    				<p key={i}>
    					<strong>{msg.role}:</strong> {msg.text}
    				</p>
    			))}
    
    			{metrics && (
    				<p>
    					LLM: {metrics.llm_ms}ms | TTS: {metrics.tts_ms}ms | First audio:{" "}
    					{metrics.first_audio_ms}ms
    				</p>
    			)}
    		</div>
    	);
    }
    
    createRoot(document.getElementById("root")!).render(<App />);

The `status` field cycles through `"idle"` → `"listening"` → `"thinking"` → `"speaking"` → `"listening"`, giving you everything you need to build a responsive UI.

## 5\. Run it
    
    
    cf dev

Open the URL that `cf dev` prints in your browser, select **Start Call** , and speak. You will see the transcript appear in real time, and the agent's response will play through your speakers.

## Adding pipeline hooks

You can intercept and transform data at each stage of the pipeline. For example, filter out short transcripts (noise) and adjust pronunciation before TTS:
    
    
    export class MyVoiceAgent extends VoiceAgent {
    	transcriber = new WorkersAIFluxSTT(this.env.AI);
    	tts = new WorkersAITTS(this.env.AI);
    
    	afterTranscribe(transcript, connection) {
    		if (transcript.length < 3) return null;
    		return transcript;
    	}
    
    	beforeSynthesize(text, connection) {
    		return text.replace(/\bAI\b/g, "A.I.");
    	}
    
    	async onTurn(transcript, context) {
    		return "You said: " + transcript;
    	}
    }
    
    
    export class MyVoiceAgent extends VoiceAgent<Env> {
    	transcriber = new WorkersAIFluxSTT(this.env.AI);
    	tts = new WorkersAITTS(this.env.AI);
    
    	afterTranscribe(transcript: string, connection: Connection) {
    		if (transcript.length < 3) return null;
    		return transcript;
    	}
    
    	beforeSynthesize(text: string, connection: Connection) {
    		return text.replace(/\bAI\b/g, "A.I.");
    	}
    
    	async onTurn(transcript: string, context: VoiceTurnContext) {
    		return "You said: " + transcript;
    	}
    }

Returning `null` from `afterTranscribe` drops the utterance entirely — useful for filtering noise or very short transcripts.

## Using third-party providers

You can use third-party STT or TTS providers without changing your agent logic. Install the provider packages:

npmyarnpnpmbun
    
    
    npm i @cloudflare/voice-deepgram @cloudflare/voice-elevenlabs
    
    
    yarn add @cloudflare/voice-deepgram @cloudflare/voice-elevenlabs
    
    
    pnpm add @cloudflare/voice-deepgram @cloudflare/voice-elevenlabs
    
    
    bun add @cloudflare/voice-deepgram @cloudflare/voice-elevenlabs

Add `DEEPGRAM_API_KEY: bindings.secret()` and `ELEVENLABS_API_KEY: bindings.secret()` to `env` in `cloudflare.config.ts`, and put their values in a `.env` file. Do not commit that file. To upload the keys when you deploy, run `cf deploy --secrets-file .env`. Then set the providers on your agent:
    
    
    import { ElevenLabsTTS } from "@cloudflare/voice-elevenlabs";
    import { DeepgramSTT } from "@cloudflare/voice-deepgram";
    
    export class MyVoiceAgent extends VoiceAgent {
    	transcriber = new DeepgramSTT({
    		apiKey: this.env.DEEPGRAM_API_KEY,
    	});
    
    	tts = new ElevenLabsTTS({
    		apiKey: this.env.ELEVENLABS_API_KEY,
    		voiceId: "21m00Tcm4TlvDq8ikWAM",
    	});
    
    	async onTurn(transcript, context) {
    		return "You said: " + transcript;
    	}
    }
    
    
    import { ElevenLabsTTS } from "@cloudflare/voice-elevenlabs";
    import { DeepgramSTT } from "@cloudflare/voice-deepgram";
    
    export class MyVoiceAgent extends VoiceAgent<Env> {
    	transcriber = new DeepgramSTT({
    		apiKey: this.env.DEEPGRAM_API_KEY,
    	});
    
    	tts = new ElevenLabsTTS({
    		apiKey: this.env.ELEVENLABS_API_KEY,
    		voiceId: "21m00Tcm4TlvDq8ikWAM",
    	});
    
    	async onTurn(transcript: string, context: VoiceTurnContext) {
    		return "You said: " + transcript;
    	}
    }

## Next steps

### [Voice agents API reference](https://developers.cloudflare.com/agents/agent-class/communication-channels/voice/)

Full reference for withVoice, withVoiceInput, React hooks, VoiceClient, and all providers.

### [Chat agents](https://developers.cloudflare.com/agents/agent-class/communication-channels/chat/chat-agents/)

Build text-based AI chat with AIChatAgent and useAgentChat.

### [Models](https://developers.cloudflare.com/agents/models/)

Use Workers AI, OpenAI, Anthropic, Gemini, or any provider with your agents.

[PreviousSlack agent](https://developers.cloudflare.com/agents/examples/slack-agent/)[NextEmail agent](https://developers.cloudflare.com/agents/examples/email-agent/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/agents/examples/voice-agent.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
