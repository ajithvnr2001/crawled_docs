---
url: https://docs.fish.audio/overview/mcp/
title: MCP Server - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:54:24.815731+00:00
---

# MCP Server - Fish Audio

> Source: https://docs.fish.audio/overview/mcp/

## On this page

Back to top

  * Connect
  * Check the connection
  * Try it
  * Tools
  * Credits
  * Good to know



MCP Server

# MCP Server

Copy pageCopy page

Connect Claude, Cursor, or another MCP client to your Fish Audio account for voices, speech, images, video, and Audiobooks

Copy pageCopy page

The Fish Audio Account MCP server lets your AI assistant browse the voice library, clone voices, generate speech, transcribe audio, generate or edit images and videos, and produce multi-speaker [Audiobooks](https://fish.audio/app/audiobooks?utm_source=docs&utm_medium=content&utm_content=mcp) projects. The MCP shortcuts in the **Copy page** menu connect to [Docs MCP](https://docs.fish.audio/developer-guide/resources/coding-agents#docs-mcp) for documentation searches. To create media in your account, use the connection options below.

  * Connect to `https://api.fish.audio/mcp` over Streamable HTTP.
  * Sign in with your Fish Audio account through OAuth in the browser and choose the team the connection can access. After you press **Allow** , Fish Audio may ask you to verify it’s you, usually with a 6-digit code sent to your account email. Finish within a few minutes; if the sign-in times out, start it again from your client.
  * Check the selected team’s credits before you start. File transcription uses plan credits first. Live transcription always uses API credit.

For agent drafts, call analytics, publishing and phone calls, add the separate [Voice Agents connection](https://docs.fish.audio/overview/mcp/voice-agents). You can use either connection on its own.

## Connect

In Claude Code and Codex, the [Fish Audio plugin](https://docs.fish.audio/overview/ai-agents#plugin-for-claude-code-and-codex) adds this server together with the Fish Audio skills.

  * Claude Code

  * Claude.ai

  * ChatGPT

  * Grok Build

  * Codex CLI

  * Antigravity CLI

  * OpenClaw

  * Hermes

  * Windsurf



    
    
    claude mcp add --transport http fish-audio https://api.fish.audio/mcp
    

Run `/mcp` inside Claude Code to sign in. See [Set up Claude Code](https://docs.fish.audio/overview/ai-agents/claude#claude-code) for every step.

[Add Fish Audio to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fish+Audio&connectorUrl=https%3A%2F%2Fapi.fish.audio%2Fmcp) and check that the server URL is `https://api.fish.audio/mcp`.See [Set up Claude](https://docs.fish.audio/overview/ai-agents/claude#claude-on-the-web-or-desktop) for every step, including Team and Enterprise plans.

In [ChatGPT Plugins](https://chatgpt.com/plugins), add `https://api.fish.audio/mcp` as a custom MCP server with OAuth. Your ChatGPT workspace must let you add custom servers.See [Set up ChatGPT](https://docs.fish.audio/overview/ai-agents/chatgpt#chatgpt-on-the-web) for every step and the plans that include it.

Cursor is now [Grok Build](https://grok.com/news/cursor-is-now-grok-build).[Add Fish Audio to Grok Build](https://cursor.com/install-mcp?name=fish-audio&config=eyJ1cmwiOiJodHRwczovL2FwaS5maXNoLmF1ZGlvL21jcCJ9) and review the server URL before installing.To configure it manually, add this to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in one project:
    
    
    {
      "mcpServers": {
        "fish-audio": { "url": "https://api.fish.audio/mcp" }
      }
    }
    

Save the file, restart Grok Build, and follow the sign-in prompt. The server is listed under **Customize → MCPs**.
    
    
    codex mcp add fish-audio --url https://api.fish.audio/mcp
    

Codex opens the browser sign-in. If it doesn’t, run `codex mcp login fish-audio`. See [Set up Codex CLI](https://docs.fish.audio/overview/ai-agents/chatgpt#codex-cli) for every step.
    
    
    agy mcp add --type http fish-audio https://api.fish.audio/mcp
    

Start `agy`, enter `/mcp`, select `fish-audio`, and choose **Authenticate**. After you approve access in the browser, paste the authorization code it shows into the CLI. See [Set up Antigravity](https://docs.fish.audio/overview/ai-agents/antigravity-cli) for every step.

With the Gateway running, add the server in your terminal and sign in through your browser.
    
    
    openclaw mcp set fish-audio '{"url":"https://api.fish.audio/mcp","transport":"streamable-http","auth":"oauth"}'
    openclaw mcp login fish-audio
    

On a shared Gateway, review [OpenClaw’s credential sharing settings](https://docs.openclaw.ai/cli/mcp/transports) before signing in.To make OpenClaw itself speak with Fish Audio, install the [OpenClaw speech plugin](https://docs.fish.audio/developer-guide/integrations/openclaw).

Run this command, finish browser sign-in, and select the tools to enable.
    
    
    hermes mcp add fish-audio --url https://api.fish.audio/mcp --auth oauth
    

To make Hermes itself speak and listen with Fish Audio, install the [Hermes Agent plugin](https://docs.fish.audio/developer-guide/integrations/hermes-agent).

Go to `Settings → Cascade → MCP Servers → View raw config` (`~/.codeium/windsurf/mcp_config.json`) and add:
    
    
    {
      "mcpServers": {
        "fish-audio": { "url": "https://api.fish.audio/mcp" }
      }
    }
    

## Check the connection

Ask your assistant to “Run `list_my_workspaces` on Fish Audio. Report the team, workspaces, roles, and default workspace. Do nothing else.” This check uses no credits. Compare the result with the team you chose at sign-in. Copying a command or opening a client does not establish a connection. If the tool is missing, check the server URL, finish OAuth sign-in, and refresh the client’s tool list. To change teams, disconnect and sign in again with the new team. To revoke access for **all connected apps** , choose **Sign out of all devices** in your Fish profile. This also signs out your other devices. Your current device stays signed in and API keys keep working.

## Try it

Once connected, ask in plain language and the agent picks the right tools. Click a card to copy its prompt; the copied text also names the server, so the agent can help you connect it if you have not yet.

In coding agents like Claude Code and Codex, tools compose with the shell: the agent can download generated audio, images, and videos with `curl`, upload local recordings for transcription or reference images for editing, or batch-generate a directory of scripts.

## Tools

The [tools reference](https://docs.fish.audio/overview/mcp/tools) lists what each tool does, by area:

  * [Voices](https://docs.fish.audio/overview/mcp/tools#voices): search the voice library and clone voices
  * [Speech and transcription](https://docs.fish.audio/overview/mcp/tools#speech-and-transcription): text to speech and speech to text
  * [File uploads](https://docs.fish.audio/overview/mcp/tools#file-uploads): local files for transcription, cloning, and generation
  * [Images and video](https://docs.fish.audio/overview/mcp/tools#images-and-video): [model IDs and reference prices](https://docs.fish.audio/overview/mcp/models), estimates, and generation
  * [Audiobooks](https://docs.fish.audio/overview/mcp/tools#audiobooks): long-form, multi-speaker audio projects
  * [Asset library](https://docs.fish.audio/overview/mcp/tools#asset-library): saved files, folders, and avatars
  * [Account and feedback](https://docs.fish.audio/overview/mcp/tools#account-and-feedback) covers credits, daily API usage and costs, workspaces, and feedback to Fish Audio.



## MCP tools reference

The tools the server exposes, with the exact tool names and what each one does.

## Credits

Workspace checks and estimates are free. Ask your assistant to run `get_credit_balance` and get your approval before each paid step. Generation and **file transcription** use the selected team’s plan credits first. If you don’t have a Creative seat or the team doesn’t have enough plan credits, speech synthesis and file transcription can use [API credit](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits) for the entire request. Without a paid plan, `text_to_speech` with a custom `speed` or `volume` always uses API credit, even when you have plan credits. `text_to_speech` uses `s3-pro` by default. To continue using the previous model, set `model: s2.1-pro`. For a quote, set `dry_run: true` and use the returned model when you confirm. Flash saves Creative credits for [basic file transcription](https://docs.fish.audio/overview/mcp/tools#choose-a-file-transcription-model). When you pay from your API balance, Flash and Pro use the same [Transcribe 2 Pro rate](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#automatic-speech-recognition-asr-models) for your team. **[Live microphone transcription](https://docs.fish.audio/overview/mcp/tools#share-live-speech-with-your-assistant)** always uses the team’s API credit, even when you have plan credits. Opening the microphone link is free.

Tool or area| Cost  
---|---  
Speech (`text_to_speech`)| 1 credit per UTF-8 byte of text, audio tags included  
Audiobooks audio (`studio_generate`, `studio_export`)| 1 credit per UTF-8 byte of text; blocks with up-to-date audio are free  
File transcription (`speech_to_text`)| About 500 Creative credits/min for Flash or 3,000 for Pro  
Live transcription (`realtime_transcription`)| API credit per second connected, including silence, up to 5 minutes  
Images and video| The price in the estimate  
  
In UTF-8, English letters, digits, and basic punctuation are one byte each, and most Chinese, Japanese, and Korean characters are three. Voice search and cloning, uploads, Audiobooks import and editing, estimates and quotes, and the asset library are free. Speech and Audiobooks audio cost double with a [verified voice](https://docs.fish.audio/overview/platform/create-voice/professional-voice-clone) from the Voice Library that your team didn’t create, and failed generations are refunded.

## Good to know

  * Add [audio tags](https://docs.fish.audio/developer-guide/core-features/emotions) in square brackets inside the text to control delivery, such as `[whispering]`, `[excited]`, or `[laughing]`.
  * If no voice is specified, a curated default voice for the requested language is used.
  * Local files for transcription or cloning go to temporary storage that is deleted after 7 days, while files you upload as inputs for image or video generation are kept in your workspace.
  * The agent asks you to approve an image or video estimate before it generates; if the credit price changes before it submits, nothing is charged and the agent asks you again.
  * The tools you see depend on the connection. The server checks permissions and plan requirements when you use a tool.
  * Video (including lip sync and talking avatars) needs a Plus plan or higher, and Audiobooks export needs a paid plan.
  * Free plans limit how many images you can generate, and your [plan](https://fish.audio/app/billing?utm_source=docs&utm_medium=content&utm_content=mcp) sets how many private or unlisted voices you can keep.
  * The estimate or quote tells you when a request is over your plan, before anything is charged.
  * New voice clones are unlisted by default, so anyone with the voice ID can use them.
  * Generated audio, images, and videos are returned as permanent links that anyone with the link can open.
  * A connection is bound to the team you chose at sign-in. To change teams, disconnect and sign in again with the new team.
  * Voice, speech, transcription, and Audiobooks tools use your team’s default workspace, while image, video, and asset library tools use the workspace you choose (`list_my_workspaces` lists them).
  * Tools can change between releases; reconnect your client to refresh its tool list.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/overview/mcp.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/overview/mcp)

[Muse](https://docs.fish.audio/overview/ai-agents/muse)[Tools](https://docs.fish.audio/overview/mcp/tools)
