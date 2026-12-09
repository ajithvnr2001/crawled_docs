---
url: https://docs.fish.audio/agents/sdk-quickstart/
title: Voice Agents Quickstart with the SDKs - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:38:12.861922+00:00
---

# Voice Agents Quickstart with the SDKs - Fish Audio

> Source: https://docs.fish.audio/agents/sdk-quickstart/

## On this page

Back to top

  * Next steps



Get Started

# Voice Agents Quickstart with the SDKs

Copy pageCopy page

Create, publish, and run a voice agent from your server with the Python or JavaScript SDK, then read its conversations

Copy pageCopy page

Create an agent, put it live, start a conversation, and read what was said, from your own server with the Python or JavaScript SDK. The SDKs call the same [Agents API](https://docs.fish.audio/api-reference/endpoint/agent/create-agent) as the [API quickstart](https://docs.fish.audio/agents/quickstart), with typed requests and responses, and they retry failed reads for you. **Prerequisites**

  * A Fish Audio account and an API key from the [API keys](https://fish.audio/app/agents/api-keys?new=1) page. Keep the key on your server and out of browsers and apps. A key limited to [scopes](https://docs.fish.audio/developer-guide/getting-started/api-keys-and-scopes) needs `agents:read`, `agents:write` and `agents:session` for this page.
  * Python 3.9 or later, or Node.js 20 or later.



1

Install the SDK and set your key

Python

JavaScript
    
    
    pip install --upgrade "fish-audio-sdk>=1.13.0"
    
    
    
    npm install "fish-audio@>=0.11.0"
    

Both SDKs read the key from `FISH_API_KEY`:
    
    
    export FISH_API_KEY="your_api_key"
    

2

Create an agent

The `config` has the same fields as the API. See [Configuration](https://docs.fish.audio/agents/build/configuration) for the voice, the speaking language, and the other settings.

Python

JavaScript
    
    
    from fishaudio import FishAudio
    
    agents = FishAudio().agents
    
    system_prompt = (
        "You are a friendly support agent for Acme. "
        "Keep answers short and conversational."
    )
    prompt = {
        "system_prompt": system_prompt,
        "first_message_mode": "fixed",
        "first_message": "Hi, this is Acme. How can I help?",
    }
    voice = {"voice_id": "802e3bc2b27e49c2995d23ef70e6ac89"}
    agent = agents.create(
        name="Support agent",
        config={"prompt": prompt, "voice": voice},
    )
    print(agent.agent_id)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    const { agents } = new FishAudioClient();
    
    const agent = await agents.create({
      name: "Support agent",
      config: {
        prompt: {
          system_prompt:
            "You are a friendly support agent for Acme. " +
            "Keep answers short and conversational.",
          first_message_mode: "fixed",
          first_message: "Hi, this is Acme. How can I help?",
        },
        voice: { voice_id: "802e3bc2b27e49c2995d23ef70e6ac89" },
      },
    });
    console.log(agent.agent_id);
    

Later changes go to a draft with `agents.config.update`, and reach conversations when you publish again.

3

Publish it

Only a published agent takes conversations. Publishing a changed draft makes a new, immutable version.

Python

JavaScript
    
    
    version = agents.publish(agent.agent_id)
    print(version.version_number)
    
    
    
    const version = await agents.publish(agent.agent_id);
    console.log(version.version_number);
    

4

Start a conversation

A conversation is a session. Create one for each conversation on your server, and pass it to the browser as it is: the [web SDK](https://docs.fish.audio/agents/deploy/web-sdk) and the [widget](https://docs.fish.audio/agents/deploy/widget) join with it.

Python

JavaScript
    
    
    session = agents.sessions.create(agent_id=agent.agent_id)
    print(session.session_id)
    body = session.to_dict()  # your route returns this
    
    
    
    const session = await agents.sessions.create({
      agent_id: agent.agent_id,
    });
    console.log(session.session_id);
    // return session from your route as JSON
    

In your app, this code runs in a route of your server that the browser calls when a user starts a call. Conversations are billed to you, so check who is asking first, and pass your own user id as `end_user_id` to find that user’s conversations later. To talk to the agent now, run the one-file demo in the **API → Your own page** tab of the [quickstart](https://docs.fish.audio/agents/quickstart#build-it-step-by-step) with `AGENT_ID` set to this agent’s id: its route creates a session the same way when you start a call. End a session nobody joins with `sessions.end`.

5

Read the conversation

After a call, read each session of the agent with its transcript. A loop over a list goes through every page.

Python

JavaScript
    
    
    for row in agents.sessions.list(agent_id=agent.agent_id):
        detail = agents.sessions.get(row.session_id)
        print(detail.session_id, detail.status)
        for item in detail.items or []:
            if item.type == "message":
                print(f"  {item.role}: {item.content}")
    
    
    
    const sessions = agents.sessions.list({
      agent_id: agent.agent_id,
    });
    for await (const { session_id } of sessions) {
      const detail = await agents.sessions.get(session_id);
      console.log(session_id, detail.status);
      for (const item of detail.items ?? []) {
        if (item.type === "message") {
          console.log(`  ${item.role}: ${item.content}`);
        }
      }
    }
    

When the [post-call analysis](https://docs.fish.audio/agents/monitor/post-call-analysis) has run and summaries are on, an ended session has a summary in `analysis`. When the call was recorded, `sessions.get_recording` in Python or `sessions.getRecording` in JavaScript returns its audio. To be told when a call ends instead of asking, use [webhooks](https://docs.fish.audio/agents/monitor/webhooks).

6

Clean up

Delete the agent when you no longer need it. Its conversations stay.

Python

JavaScript
    
    
    agents.delete(agent.agent_id)
    
    
    
    await agents.delete(agent.agent_id);
    

## Next steps

## Python SDK

Tests, versions and rollback, knowledge sources, tools, recordings, and phone calls.

## JavaScript SDK

The same in JavaScript and TypeScript.

## Webhooks

Get the transcript and analysis of every call on your server.

## Web SDK

Join a session from the browser.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/agents/sdk-quickstart.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agents/sdk-quickstart)

[Quickstart](https://docs.fish.audio/agents/quickstart)[Concepts](https://docs.fish.audio/agents/concepts)
