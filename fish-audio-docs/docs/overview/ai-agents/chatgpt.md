---
url: https://docs.fish.audio/overview/ai-agents/chatgpt/
title: ChatGPT - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-27T14:43:42.814266+00:00
---

# ChatGPT - Fish Audio

> Source: https://docs.fish.audio/overview/ai-agents/chatgpt/

## On this page

Back to top

  * ChatGPT on the web
  * Codex CLI
    * Plugin
    * MCP server only
  * Sign in
  * Ask ChatGPT or Codex
  * If it doesn’t work



Connect your agent

# ChatGPT

Copy pageCopy page

Connect ChatGPT or Codex CLI to Fish Audio for speech, transcription, and voices

Copy pageCopy page

Connect your Fish Audio account, and ChatGPT or Codex can read text aloud, transcribe recordings, and find or clone voices when you ask.

You use| Add| You get  
---|---|---  
ChatGPT on the web| Custom MCP server| Fish Audio’s tools in your chats  
Codex CLI| Plugin| The same tools, plus skills for writing code  
Codex CLI, without the skills| MCP server| The tools only  
  
## ChatGPT on the web

OpenAI offers [custom MCP servers](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) in ChatGPT Business, Enterprise, and Edu workspaces. On another plan, connect Codex CLI instead. In Business, only admins and owners can add a server. In Enterprise and Edu, an admin can also give selected members permission.

  1. In [ChatGPT Plugins](https://chatgpt.com/plugins), open **+** and select **Add custom MCP server**.
  2. Enter the name **Fish Audio** and the URL `https://api.fish.audio/mcp`, then choose OAuth.
  3. Review the risk warning, select **I understand and want to continue** , then **Create as a plugin**.
  4. Install the plugin and sign in.
  5. Start a new chat, type `@`, and select **Fish Audio**.



## Codex CLI

### Plugin

The [Fish Audio plugin](https://docs.fish.audio/overview/ai-agents#plugin-for-claude-code-and-codex) brings the MCP server and the skills in one install.

  1. In your terminal, run:
         
         codex plugin marketplace add fishaudio/fish-audio-plugin
         codex plugin add fish-audio@fish-audio
         codex mcp login fish-audio
         

  2. The last command opens your browser. Sign in, then start a new Codex session.



### MCP server only

Skip this if you installed the plugin.

  1. In your terminal, run:
         
         codex mcp add fish-audio --url https://api.fish.audio/mcp
         

  2. Codex opens your browser. If it doesn’t, run `codex mcp login fish-audio`.
  3. Sign in, then start a new Codex session.



## Sign in

Your browser opens a Fish Audio page.

  1. Sign in to your Fish Audio account and choose the team the connection can access.
  2. Press **Allow**.
  3. If Fish Audio asks you to verify it’s you, enter the 6-digit code, usually sent to your account email.

Finish within a few minutes. If the sign-in times out, start it again from the same place.

## Ask ChatGPT or Codex

  * “Which Fish Audio team are you connected to?”
  * “Find a calm English narration voice, read this paragraph aloud, and give me the audio link.”
  * “Show me the three most popular Japanese voices.”
  * In Codex: “Transcribe meeting.mp3 with Fish Audio and list the action items.”

The [tools reference](https://docs.fish.audio/overview/mcp/tools) lists everything ChatGPT and Codex can do. [Credits](https://docs.fish.audio/overview/mcp#credits) covers which balance pays and what common tools cost. To have Codex write code that calls Fish Audio, see [Skills for coding agents](https://docs.fish.audio/developer-guide/resources/coding-agents).

## If it doesn’t work

What happens| What to do  
---|---  
ChatGPT has no **Add custom MCP server**|  In a Business, Enterprise, or Edu workspace, ask an admin. On another plan, use Codex CLI.  
ChatGPT answers without using Fish Audio| Start a new chat, type `@`, and select **Fish Audio**.  
`codex mcp list` shows “Not logged in”| Run `codex mcp login fish-audio`.  
ChatGPT or Codex is connected to the wrong team| Disconnect Fish Audio (in Codex, `codex mcp logout fish-audio`), sign in again, and choose the other team.  
  
Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/overview/ai-agents/chatgpt.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/overview/ai-agents/chatgpt)

[Claude (and Claude Code)](https://docs.fish.audio/overview/ai-agents/claude)[Antigravity CLI](https://docs.fish.audio/overview/ai-agents/antigravity-cli)
