---
url: https://docs.fish.audio/overview/ai-agents/
title: Connect your agent - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:43:21.795467+00:00
---

# Connect your agent - Fish Audio

> Source: https://docs.fish.audio/overview/ai-agents/

## On this page

Back to top

  * Plugin for Claude Code and Codex
  * What your agent can do
  * Sign-in and billing



Connect your agent

# Connect your agent

Copy pageCopy page

Connect Claude, ChatGPT, Codex, Grok Build, OpenClaw, Hermes Agent, Muse, or another AI agent to Fish Audio

Copy pageCopy page

Find your agent and follow its setup link.

Your agent| What you add| Start here  
---|---|---  
Claude| Custom connector| [Set up Claude](https://docs.fish.audio/overview/ai-agents/claude#claude-on-the-web-or-desktop)  
Claude Code| Plugin or MCP server| [Set up Claude Code](https://docs.fish.audio/overview/ai-agents/claude#claude-code)  
ChatGPT| Custom MCP server| [Set up ChatGPT](https://docs.fish.audio/overview/ai-agents/chatgpt#chatgpt-on-the-web)  
Codex CLI| Plugin or MCP server| [Set up Codex CLI](https://docs.fish.audio/overview/ai-agents/chatgpt#codex-cli)  
Grok Build (formerly Cursor)| MCP server| [Set up Grok Build](https://docs.fish.audio/overview/mcp#cursor)  
Antigravity CLI| MCP server| [Set up Antigravity](https://docs.fish.audio/overview/ai-agents/antigravity-cli)  
OpenClaw| Speech plugin| [Set up OpenClaw](https://docs.fish.audio/developer-guide/integrations/openclaw)  
Hermes Agent| Voice plugin| [Set up Hermes](https://docs.fish.audio/developer-guide/integrations/hermes-agent)  
Muse| Custom connector| [Set up Muse](https://docs.fish.audio/overview/ai-agents/muse)  
Another agent| MCP server| `https://api.fish.audio/mcp` (Streamable HTTP, OAuth)  
  
The MCP server gives your agent Fish Audio’s tools. The OpenClaw and Hermes Agent plugins make the agent itself speak. To write code that calls the Fish Audio API, add the [skills for coding agents](https://docs.fish.audio/developer-guide/resources/coding-agents). For shell scripts and CI, use the [CLI](https://docs.fish.audio/cli/quickstart).

## Plugin for Claude Code and Codex

The Fish Audio plugin adds the MCP server and three skills: `fish-audio` for working with your account, and `fish-audio-sdk` and `fish-audio-api` for writing code.

Install it in [Claude Code](https://docs.fish.audio/overview/ai-agents/claude#plugin) or [Codex CLI](https://docs.fish.audio/overview/ai-agents/chatgpt#plugin). You then don’t need to add the MCP server separately. The source is on [GitHub](https://github.com/fishaudio/fish-audio-plugin).

## What your agent can do

With the MCP server connected, on its own or through the Claude Code and Codex plugin, ask for the result you want. The agent picks the tool.

Ask| Tool it uses  
---|---  
“Read intro.md aloud in a calm English voice.”| `text_to_speech`  
“Transcribe meeting.mp3 and list the action items.”| `speech_to_text`  
“Show me three popular Japanese voices.”| `search_voices`  
“Clone my voice from sample.wav.”| `create_voice_clone`  
  
The [tools reference](https://docs.fish.audio/overview/mcp/tools) lists the rest, including images, video, and Audiobooks. [OpenClaw](https://docs.fish.audio/overview/mcp#openclaw) and [Hermes Agent](https://docs.fish.audio/overview/mcp#hermes) can add the MCP server next to their own plugins.

## Sign-in and billing

  * **MCP server, on its own, in Muse, or through the Claude Code and Codex plugin:** sign in with your Fish Audio account through OAuth in the browser, choose the team the connection can access and, if asked, [verify it’s you](https://docs.fish.audio/overview/mcp). [Credits](https://docs.fish.audio/overview/mcp#credits) covers which balance pays and what common tools cost.
  * **OpenClaw and Hermes Agent plugins:** use a [Fish Audio API key](https://docs.fish.audio/developer-guide/getting-started/api-key). Never paste it into a chat. Muse [can use one too](https://docs.fish.audio/overview/ai-agents/muse#use-an-api-key-instead).



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/overview/ai-agents.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/overview/ai-agents)

[Voice Design (Web App)](https://docs.fish.audio/overview/platform/create-voice/voice-design)[Claude (and Claude Code)](https://docs.fish.audio/overview/ai-agents/claude)
