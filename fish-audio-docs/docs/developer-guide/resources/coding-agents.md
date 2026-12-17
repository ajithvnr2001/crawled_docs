---
url: https://docs.fish.audio/developer-guide/resources/coding-agents/
title: AI Coding Assistants - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:30:59.772546+00:00
---

# AI Coding Assistants - Fish Audio

> Source: https://docs.fish.audio/developer-guide/resources/coding-agents/

## On this page

Back to top

  * Install the skill
    * Install options
  * Try it
  * Or connect via MCP
    * Docs MCP
    * Account MCP
  * Next steps
  * Support



More

# AI Coding Assistants

Copy pageCopy page

Install the Fish Audio skills so your coding agent writes correct SDK, API, and CLI workflows

Copy pageCopy page

Install the Fish Audio **agent skill** , and your coding agent (Claude Code, Cursor, Codex, and others) writes correct, current Fish Audio code: right method names, units, and error types, instead of guessing.

## Install the skill
    
    
    npx skills add https://docs.fish.audio
    

This installs the Fish Audio skills into your agent (a canonical copy in `.agents/skills/`, with symlinks for Claude Code and Cursor). Run `npx skills update` later to refresh them.

## fish-audio-sdk

Python (`fish-audio-sdk`) and JavaScript (`fish-audio`): exact method signatures and defaults, sync + async, model selection, and the real exception types.

## fish-audio-api

Raw REST + WebSocket for any language or edge runtime: auth, endpoints, MessagePack/JSON/multipart rules, and the streaming protocol.

## fish-audio-agents

Voice agents over the Agents API: create and publish an agent, reach it in the console, on your own page, or by phone, and read the conversation back.

## fish-audio-cli

Terminal, shell scripts, and CI with `fa` / `fishaudio`: TTS, ASR, voices, dictionaries, audio infill, duplex, Voice Agent drafts/tests, and offline API schemas.

### Install options

All skills

One skill

Target an agent

List / inspect first
    
    
    npx skills add https://docs.fish.audio
    
    
    
    npx skills add https://docs.fish.audio --skill fish-audio-sdk
    
    
    
    # claude-code, cursor, codex, ...
    npx skills add https://docs.fish.audio -a claude-code
    
    
    
    npx skills add https://docs.fish.audio --list
    

Want to read them before installing? The skills are served at [/.well-known/agent-skills/index.json](https://docs.fish.audio/.well-known/agent-skills/index.json), with each skill’s markdown at `/.well-known/agent-skills/<name>/SKILL.md`.

## Try it

Once installed, ask your agent in plain language; it will use the correct client, methods, and error types:

## TTS in a cloned voice

“Generate speech with Fish Audio in a cloned voice and save it to a file.”

## Transcribe with timestamps

“Transcribe `speech.wav` with Fish Audio and print the segments.”

## Stream from an LLM

“Stream an LLM’s tokens to Fish Audio TTS over the WebSocket.”

## Raw API, any language

“Call the Fish Audio TTS REST API from Go, no SDK.”

## Build a voice agent

“Build a Fish Audio voice agent that takes orders for my bakery, and give me a browser demo I can talk to.”

## Automate with the CLI

“Use `fa` in a shell script to generate narration with SRT captions and run our Voice Agent test suite in GitHub Actions.”

## Or connect via MCP

Fish Audio runs two MCP servers. Add either or both:

  * **Docs MCP** (`https://docs.fish.audio/mcp`): lets your agent search and read every page of these docs and the OpenAPI spec while it writes code, beyond the core rules the skills carry. No sign-in, no API key.
  * **Account MCP** (`https://api.fish.audio/mcp`): lets your agent act in your Fish Audio account: generate speech, clone voices, transcribe audio. OAuth sign-in.



### Docs MCP

Claude Code

Codex

VS Code

Cursor
    
    
    claude mcp add --transport http --scope user \
      fish-audio-docs https://docs.fish.audio/mcp
    
    
    
    codex mcp add fish-audio-docs --url https://docs.fish.audio/mcp
    
    
    
    code --add-mcp '{"name":"fish-audio-docs","type":"http","url":"https://docs.fish.audio/mcp"}'
    
    
    
    {
      "mcpServers": {
        "fish-audio-docs": {
          "url": "https://docs.fish.audio/mcp"
        }
      }
    }
    

Claude Code, Codex, and VS Code add the server for every project. In Cursor, add the `fish-audio-docs` entry to the `mcpServers` object in `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project), next to any servers already there. The page menu at the top of every page (next to **Copy page**) can also copy the MCP URL, or open the install in Cursor or VS Code for you to confirm. The server answers with `search_fish_audio` (search the docs), `query_docs_filesystem_fish_audio` (read pages and the OpenAPI spec), and `submit_feedback` (report a wrong or unclear page to us).

### Account MCP

With the [account MCP server](https://docs.fish.audio/overview/mcp) at `https://api.fish.audio/mcp`, your agent works in your account: it can search the voice library, clone voices, generate speech, transcribe audio, create images and videos, and produce Story Studio projects (OAuth sign-in, no API key). See the [MCP server guide](https://docs.fish.audio/overview/mcp) for client setup and the [tool list](https://docs.fish.audio/overview/mcp/tools) for what the agent can call.

This site also exposes [llms.txt](https://docs.fish.audio/llms.txt) and [llms-full.txt](https://docs.fish.audio/llms-full.txt) for agents that fetch docs directly.

## Next steps

## Get your API key

Create a key and make your first request.

## Text to Speech

Voices, formats, streaming, and the direct API.

## API reference

Endpoints, parameters, and the OpenAPI schema.

## Errors

Status codes, retries, and SDK exception handling.

## Support

  * **Technical support** : [support@fish.audio](mailto:support@fish.audio)
  * **Issues** : [GitHub](https://github.com/fishaudio)
  * **Community** : [Discord](https://discord.gg/dF9Db2Tt3Y)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/resources/coding-agents.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/resources/coding-agents)

[Operations](https://docs.fish.audio/developer-guide/self-hosting/operations)[Contributing](https://docs.fish.audio/contributing)
