---
url: https://docs.comfy.org/agent-tools/skills/
title: Comfy Skills for Coding Agents - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:07.974372+00:00
---

# Comfy Skills for Coding Agents - ComfyUI

> Source: https://docs.comfy.org/agent-tools/skills/

# Comfy Skills for Coding Agents

Copy pageCopy page

Agent skills and plugins for Comfy, published through the Comfy Skills repository.

Copy pageCopy page

[**Comfy Skills**](https://github.com/Comfy-Org/comfy-skills) is the home of skills and plugins for coding agents. Skills are packaged knowledge an agent loads on demand: model guidance, workflow patterns, and ready-made commands. The marketplace ships three plugins:

Plugin| What it adds  
---|---  
**comfy-cloud**|  The hosted Comfy Cloud MCP connection, plus Agent Skills for chat, Cowork, and Claude Code, and the `/comfy-cloud:*` slash commands.  
**comfy-local**|  The stdio MCP connection to your own ComfyUI install, launched through `comfy-cli`, plus slash commands to generate images and video, search templates, models, and nodes, and report the `comfy-cli` project status.  
**comfy-sdk**|  Guidance for building apps with the Comfy SDK and Comfy Router. No MCP server.  
  
Install the ones you need in Claude Code:
    
    
    /plugin marketplace add Comfy-Org/comfy-skills
    /plugin install comfy-cloud@comfy-skills
    /plugin install comfy-local@comfy-skills
    /plugin install comfy-sdk@comfy-skills
    

**comfy-local** starts its server with `uvx`, so `uv` must be on your PATH, and it needs a ComfyUI that is already running: nothing starts one implicitly. For a ComfyUI on this machine, launch it with `comfy launch`, or ask the agent to call `launch_comfyui`, and confirm with `server_info` before you run anything. `comfy launch` and `launch_comfyui` start the local ComfyUI only. If you point the connection at a remote ComfyUI with `COMFYUI_URL` or `COMFYUI_HOST`, start that instance on its own host. `server_info` then reports the target without probing it. Jobs it runs on that ComfyUI run on that remote ComfyUI, not on your own machine. Calls to partner models still spend credits. The repository also hosts **agent skills** (focused instructions for specific tasks, such as current model recommendations and workflow-building know-how) and **community contributions**. For the cloud plugin’s slash commands and setup details, see [Comfy MCP](https://docs.comfy.org/agent-tools/mcp). For the local server’s tool list, see [Local Comfy MCP](https://docs.comfy.org/agent-tools/mcp#local-comfy-mcp-connection).

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/agent-tools/skills.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agent-tools/skills)

[Data and privacy](https://docs.comfy.org/agent-tools/in-app-agent-data-privacy)
