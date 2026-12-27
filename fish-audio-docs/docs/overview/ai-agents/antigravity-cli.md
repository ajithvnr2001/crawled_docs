---
url: https://docs.fish.audio/overview/ai-agents/antigravity-cli/
title: Antigravity CLI - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-27T14:43:43.013530+00:00
---

# Antigravity CLI - Fish Audio

> Source: https://docs.fish.audio/overview/ai-agents/antigravity-cli/

## On this page

Back to top

  * Add the server
  * Sign in
  * Paste the code
  * Ask Antigravity
  * If it doesn’t work



Connect your agent

# Antigravity CLI

Copy pageCopy page

Connect Antigravity CLI to Fish Audio for speech, transcription, and voices

Copy pageCopy page

Connect your Fish Audio account, and Antigravity CLI can read text aloud, transcribe recordings, and find or clone voices when you ask.

Step| Where| What you do  
---|---|---  
Add the server| Your terminal| Run one command  
Sign in| Your browser| Approve access and copy a code  
Paste the code| Antigravity CLI| Finish the connection  
  
## Add the server

[Install Antigravity CLI](https://antigravity.google/docs/getting-started/?tab=cli) first. If you haven’t signed in to Google yet, run `agy login`.

  1. In your terminal, run:
         
         agy mcp add --type http fish-audio https://api.fish.audio/mcp
         

  2. Start `agy` and enter `/mcp`.
  3. Select `fish-audio`, press Enter, and choose **Authenticate**.



## Sign in

Your browser opens a Fish Audio page.

  1. Sign in to your Fish Audio account and choose the team the connection can access.
  2. Press **Allow**.
  3. If Fish Audio asks you to verify it’s you, enter the 6-digit code, usually sent to your account email.

Finish within a few minutes. If the sign-in times out, start it again from the same place.

## Paste the code

After you approve access, the browser shows an authorization code. Copy it and paste it into the CLI. This is not the code that verifies it’s you, which you enter in the browser.

## Ask Antigravity

  * “Which Fish Audio team are you connected to?”
  * “Transcribe meeting.mp3 with Fish Audio and list the action items.”
  * “Find a calm English narration voice, read intro.md aloud, and give me the audio link.”

The [tools reference](https://docs.fish.audio/overview/mcp/tools) lists everything Antigravity can do. [Credits](https://docs.fish.audio/overview/mcp#credits) covers which balance pays and what common tools cost. To have Antigravity write code that calls Fish Audio, see [Skills for coding agents](https://docs.fish.audio/developer-guide/resources/coding-agents).

## If it doesn’t work

What happens| What to do  
---|---  
`/mcp` shows `Unauthorized` and `[Auth Needed]`| You haven’t signed in yet. Select `fish-audio`, press Enter, and choose **Authenticate**.  
Antigravity is connected to the wrong team| In `/mcp`, select `fish-audio`, choose **Sign Out** , and confirm with `y`. Then authenticate again and choose the other team.  
  
Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/overview/ai-agents/antigravity-cli.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/overview/ai-agents/antigravity-cli)

[ChatGPT (and Codex)](https://docs.fish.audio/overview/ai-agents/chatgpt)[OpenClaw](https://docs.fish.audio/developer-guide/integrations/openclaw)
