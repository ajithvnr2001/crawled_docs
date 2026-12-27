---
url: https://docs.fish.audio/overview/ai-agents/claude/
title: Claude - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-27T14:43:42.965469+00:00
---

# Claude - Fish Audio

> Source: https://docs.fish.audio/overview/ai-agents/claude/

## On this page

Back to top

  * Claude on the web or desktop
    * On a Team or Enterprise plan
    * On a personal plan
  * Claude Code
    * Plugin
    * MCP server only
  * Sign in
  * Ask Claude
  * If it doesn’t work



Connect your agent

# Claude

Copy pageCopy page

Connect Claude on the web, Claude Desktop, or Claude Code to Fish Audio for speech, transcription, and voices

Copy pageCopy page

Connect your Fish Audio account, and Claude can read text aloud, transcribe recordings, and find or clone voices when you ask.

You use| Add| You get  
---|---|---  
Claude on the web or desktop| Custom connector| Fish Audio’s tools in your chats  
Claude Code| Plugin| The same tools, plus skills for writing code  
Claude Code, without the skills| MCP server| The tools only  
  
## Claude on the web or desktop

### On a Team or Enterprise plan

An Owner adds Fish Audio for the organization, then each member connects their own Fish Audio account. On Enterprise, a member whose custom role includes managing the organization’s libraries [can add it too](https://claude.com/docs/connectors/custom/add-unlisted#on-a-team-or-enterprise-plan).

  1. The Owner opens [Add Fish Audio to your organization](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Fish+Audio&connectorUrl=https%3A%2F%2Fapi.fish.audio%2Fmcp), checks that the server URL is `https://api.fish.audio/mcp`, and adds the connector.
  2. Each member opens [their connectors](https://claude.ai/customize/connectors/yours), finds Fish Audio, selects **Connect** if Claude shows it, and signs in.

To add it without the link, the Owner goes to **Organization settings → Connectors** , selects **Add** or **Add connector** , and chooses the custom connector. If Claude asks for a type, it is **Web**.

### On a personal plan

  1. Open [Add Fish Audio to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fish+Audio&connectorUrl=https%3A%2F%2Fapi.fish.audio%2Fmcp). The name and server URL are filled in for you.
  2. Check that the server URL is `https://api.fish.audio/mcp`, select **Continue** if Claude shows it, then select **Add**.
  3. Select **Connect** if Claude shows it, and sign in.

To add it without the link, go to **Customize → Connectors** and select **Add → Add custom connector**. Enter `https://api.fish.audio/mcp`, and the name **Fish Audio** when Claude asks for one. Select **Continue** , then **Add**.

## Claude Code

### Plugin

The [Fish Audio plugin](https://docs.fish.audio/overview/ai-agents#plugin-for-claude-code-and-codex) brings the MCP server and the skills in one install, for every project on your computer.

  1. In your terminal, run:
         
         claude plugin marketplace add fishaudio/fish-audio-plugin
         claude plugin install fish-audio@fish-audio
         

  2. Start Claude Code with `claude`, run `/mcp`, select the Fish Audio server, and sign in.



### MCP server only

Skip this if you installed the plugin.

  1. In your terminal, run one of these. For one project, run it in that project’s folder.

One project

Every project
         
         claude mcp add --transport http fish-audio https://api.fish.audio/mcp
         
         
         claude mcp add --scope user --transport http fish-audio https://api.fish.audio/mcp
         

  2. Start Claude Code with `claude`, run `/mcp`, select `fish-audio`, and sign in.



## Sign in

Your browser opens a Fish Audio page.

  1. Sign in to your Fish Audio account and choose the team the connection can access.
  2. Press **Allow**.
  3. If Fish Audio asks you to verify it’s you, enter the 6-digit code, usually sent to your account email.

Finish within a few minutes. If the sign-in times out, start it again from the same place.

## Ask Claude

  * “Which Fish Audio team are you connected to?”
  * “Find a calm English narration voice, read this paragraph aloud, and give me the audio link.”
  * “Show me the three most popular Japanese voices.”
  * In Claude Code: “Transcribe meeting.mp3 with Fish Audio and list the action items.”

The [tools reference](https://docs.fish.audio/overview/mcp/tools) lists everything Claude can do. [Credits](https://docs.fish.audio/overview/mcp#credits) covers which balance pays and what common tools cost. To have Claude write code that calls Fish Audio, see [Skills for coding agents](https://docs.fish.audio/developer-guide/resources/coding-agents).

## If it doesn’t work

What happens| What to do  
---|---  
`claude mcp list` shows “Needs authentication”| Run `/mcp` in Claude Code and sign in.  
You had the MCP server and then installed the plugin| Claude Code uses the separate server. Run `claude mcp remove fish-audio`, then sign in again from `/mcp`.  
You can’t add a custom connector on a Team or Enterprise plan| Ask an Owner to add it for the organization.  
Claude is connected to the wrong team| Disconnect Fish Audio (in Claude Code, `/mcp` → **Clear authentication**), sign in again, and choose the other team.  
  
Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/overview/ai-agents/claude.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/overview/ai-agents/claude)

[Overview](https://docs.fish.audio/overview/ai-agents)[ChatGPT (and Codex)](https://docs.fish.audio/overview/ai-agents/chatgpt)
