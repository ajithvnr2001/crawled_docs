---
url: https://docs.fish.audio/overview/ai-agents/
title: Connect your agent - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:21:28.519508+00:00
---

# Connect your agent - Fish Audio

> Source: https://docs.fish.audio/overview/ai-agents/

## On this page

Back to top

  * Finish the setup
    * ChatGPT
    * Antigravity CLI
    * OpenClaw
    * Hermes Agent
  * Plugin for Claude Code and Codex
  * What your agent can do
  * Sign-in and billing



Use with AI agents

# Connect your agent

Copy pageCopy page

Connect Claude, ChatGPT, Codex, Cursor, OpenClaw, Hermes Agent, Muse, or another AI agent to Fish Audio

Copy pageCopy page

Find your agent below, follow its link, then sign in.

Your agent| Best way in| Start here  
---|---|---  
Claude| [Custom connector](https://docs.fish.audio/overview/mcp#claude-ai)| [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fish+Audio&connectorUrl=https%3A%2F%2Fapi.fish.audio%2Fmcp)  
Claude Code| Plugin, or [MCP server only](https://docs.fish.audio/overview/mcp#claude-code)| Install the plugin  
ChatGPT| [Custom MCP server](https://docs.fish.audio/overview/mcp#chatgpt)| Set up ChatGPT  
Codex CLI| Plugin, or [MCP server only](https://docs.fish.audio/overview/mcp#codex-cli)| Install the plugin  
Cursor| [MCP server](https://docs.fish.audio/overview/mcp#cursor)| [Add to Cursor](https://cursor.com/install-mcp?name=fish-audio&config=eyJ1cmwiOiJodHRwczovL2FwaS5maXNoLmF1ZGlvL21jcCJ9)  
Antigravity CLI| [MCP server](https://docs.fish.audio/overview/mcp#antigravity-cli)| Set up Antigravity  
OpenClaw| [Speech plugin](https://docs.fish.audio/developer-guide/integrations/openclaw)| Set up OpenClaw  
Hermes Agent| [Voice plugin](https://docs.fish.audio/developer-guide/integrations/hermes-agent)| Set up Hermes  
Muse| Custom connector with an API key| [Follow the Muse guide](https://fish.audio/guides/muse/)  
Another agent| [MCP server](https://docs.fish.audio/overview/mcp#connect)| `https://api.fish.audio/mcp` (Streamable HTTP, OAuth)  
  
The MCP server gives any agent Fish Audio’s tools. The OpenClaw and Hermes Agent plugins make the agent itself speak. To write code that calls the Fish Audio API, add the [skills for coding assistants](https://docs.fish.audio/developer-guide/resources/coding-agents). For shell scripts and CI, use the [CLI](https://docs.fish.audio/cli/quickstart).

## Finish the setup

### ChatGPT

  1. In [ChatGPT Plugins](https://chatgpt.com/plugins), open **+** and select **Add custom MCP server**. Your ChatGPT workspace must allow you to add one.
  2. Enter **Fish Audio** and `https://api.fish.audio/mcp`, then choose OAuth.
  3. Create and install the plugin, sign in, and select your team.



### Antigravity CLI

  1. If you haven’t signed in to Google yet, run `agy login`. Then add the server in your terminal:
         
         agy mcp add --type http fish-audio https://api.fish.audio/mcp
         

  2. Start `agy`, enter `/mcp`, select `fish-audio`, press Enter, and choose **Authenticate**. If prompted, paste the authorization code into the CLI’s authorization prompt.



### OpenClaw

  1. With OpenClaw 2026.12.21 or later, install the plugin:
         
         openclaw plugins install @openclaw/fish-audio-speech
         

  2. Add `FISH_API_KEY=your_api_key_here` to `~/.openclaw/.env` on the Gateway’s machine, then restart the Gateway.
  3. Merge the [`tts` block](https://docs.fish.audio/developer-guide/integrations/openclaw#configuration) into `~/.openclaw/openclaw.json`.



### Hermes Agent

  1. Install the plugin. Hermes 0.21.5 does not accept `--yes-deps`, so omit it there.
         
         hermes plugins install fishaudio/fish-audio-hermes --enable --yes-deps
         

  2. Save your API key with `hermes fish login`, then restart a running Hermes gateway or Desktop app.



## Plugin for Claude Code and Codex

The Fish Audio plugin adds the MCP server and three skills: `fish-audio` for working with your account, and `fish-audio-sdk` and `fish-audio-api` for writing code.

Skip the separate MCP command if you install it.

  * Claude Code

  * Codex CLI



    
    
    claude plugin marketplace add fishaudio/fish-audio-plugin
    claude plugin install fish-audio@fish-audio
    

Start Claude Code and run `/mcp` to sign in.
    
    
    codex plugin marketplace add fishaudio/fish-audio-plugin
    codex plugin add fish-audio@fish-audio
    codex mcp login fish-audio
    

The last command opens the browser sign-in.

The source is on [GitHub](https://github.com/fishaudio/fish-audio-plugin).

## What your agent can do

With the MCP server connected, on its own or through the Claude Code and Codex plugin, ask for the result you want. The agent picks the tool.

Ask| Tool it uses  
---|---  
”Read intro.md aloud in a calm English voice.”| `text_to_speech`  
”Transcribe meeting.mp3 and list the action items.”| `speech_to_text`  
”Show me three popular Japanese voices.”| `search_voices`  
”Clone my voice from sample.wav.”| `create_voice_clone`  
  
The [tools reference](https://docs.fish.audio/overview/mcp/tools) lists the rest, including images, video, and Audiobooks. [OpenClaw](https://docs.fish.audio/overview/mcp#openclaw) and [Hermes Agent](https://docs.fish.audio/overview/mcp#hermes) can add the MCP server next to their own plugins.

## Sign-in and billing

  * **MCP server, on its own or through the Claude Code and Codex plugin:** sign in with your Fish Audio account through OAuth in the browser and choose the team the connection can access. [Credits](https://docs.fish.audio/overview/mcp#credits) says what each tool costs and which balance pays.
  * **OpenClaw and Hermes Agent plugins, and Muse:** use a [Fish Audio API key](https://docs.fish.audio/developer-guide/getting-started/api-key). Never paste it into a chat.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/overview/ai-agents.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/overview/ai-agents)

[Voice Design (Web App)](https://docs.fish.audio/overview/platform/create-voice/voice-design)[Overview](https://docs.fish.audio/overview/mcp)
