---
url: https://docs.fish.audio/agents/sdk-quickstart/
title: Voice Agents Quickstart with the SDKs - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:59:30.390612+00:00
---

# Voice Agents Quickstart with the SDKs - Fish Audio

> Source: https://docs.fish.audio/agents/sdk-quickstart/

## On this page

Back to top

  * Next steps



Get Started

# Voice Agents Quickstart with the SDKs

Copy pageCopy page

Create, publish, and run a voice agent from your server with the Python, JavaScript or Go SDK, then read its conversations

Copy pageCopy page

Create an agent, put it live, start a conversation, and read what was said, from your own server with the Python, JavaScript or Go SDK. The SDKs call the same [Agents API](https://docs.fish.audio/api-reference/endpoint/agent/create-agent) as the [API quickstart](https://docs.fish.audio/agents/quickstart), with typed requests and responses, and they retry failed reads for you. **Prerequisites**

  * A Fish Audio account and an API key from the [API keys](https://fish.ai/app/api-keys?new=1) page. Keep the key on your server and out of browsers and apps. A key limited to [scopes](https://docs.fish.audio/developer-guide/getting-started/api-keys-and-scopes) needs `agents:read`, `agents:write` and `agents:session` for this page.
  * Python 3.9 or later, Node.js 20 or later, or Go 1.22 or later.



1

Install the SDK and set your key

Python

JavaScript

Go
    
    
    pip install --upgrade "fish-audio-sdk>=1.13.0"
    
    
    
    npm install "fish-audio@>=0.11.0"
    
    
    
    go mod init first-agent
    go get github.com/fishaudio/fish-audio-go
    

In an existing Go module, skip `go mod init`. In Go, agents need v1.8.0 or later. The SDKs read the key from `FISH_API_KEY`:
    
    
    export FISH_API_KEY="your_api_key"
    

2

Create an agent

The `config` has the same fields as the API. See [Configuration](https://docs.fish.audio/agents/build/configuration) for the voice, the speaking language, and the other settings.

Python

JavaScript

Go
    
    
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
    
    
    
    package main
    
    import (
        "context"
        "fmt"
        "log"
    
        fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
        ctx := context.Background()
        client := fishaudio.NewClient() // reads FISH_API_KEY
    
        agent, err := client.Agents.Create(ctx, &fishaudio.AgentCreatePayload{
            Name: "Support agent",
            Config: fishaudio.Value(fishaudio.AgentConfigPatch{
                Prompt: fishaudio.Value(fishaudio.AgentPromptPatch{
                    SystemPrompt: fishaudio.Value("You are a friendly support agent for Acme. " +
                        "Keep answers short and conversational."),
                    FirstMessageMode: fishaudio.Value(fishaudio.AgentPromptPatchFirstMessageModeFixed),
                    FirstMessage:     fishaudio.Value("Hi, this is Acme. How can I help?"),
                }),
                Voice: fishaudio.Value(fishaudio.AgentVoicePatch{
                    VoiceID: fishaudio.Value("802e3bc2b27e49c2995d23ef70e6ac89"),
                }),
            }),
        })
        if err != nil {
            log.Fatal(err)
        }
        fmt.Println(agent.AgentID)
    
        // the next steps go here
    }
    

Later changes go to a draft with `agents.config.update`, and reach conversations when you publish again.

3

Publish it

Only a published agent takes conversations. Publishing a changed draft makes a new, immutable version.

Python

JavaScript

Go
    
    
    version = agents.publish(agent.agent_id)
    print(version.version_number)
    
    
    
    const version = await agents.publish(agent.agent_id);
    console.log(version.version_number);
    
    
    
    version, err := client.Agents.Publish(ctx, agent.AgentID, nil)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(version.VersionNumber)
    

4

Start a conversation

A conversation is a session. Create one for each conversation on your server, and pass it to the browser as it is: the [web SDK](https://docs.fish.audio/agents/deploy/web-sdk) and the [widget](https://docs.fish.audio/agents/deploy/widget) join with it.

Python

JavaScript

Go
    
    
    session = agents.sessions.create(agent_id=agent.agent_id)
    print(session.session_id)
    body = session.to_dict()  # your route returns this
    
    
    
    const session = await agents.sessions.create({
      agent_id: agent.agent_id,
    });
    console.log(session.session_id);
    // return session from your route as JSON
    
    
    
    session, err := client.Agents.Sessions.Create(ctx, &fishaudio.AgentSessionCreatePayload{
        AgentID: agent.AgentID,
    })
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(session.SessionID)
    // your route returns session as JSON
    

In your app, this code runs in a route of your server that the browser calls when a user starts a call. Conversations are billed to you, so check who is asking first, and pass your own user id as `end_user_id` to find that user’s conversations later. To talk to the agent now, run the one-file demo in the **API → Your own page** tab of the [quickstart](https://docs.fish.audio/agents/quickstart#build-it-step-by-step) with `AGENT_ID` set to this agent’s id: its route creates a session the same way when you start a call. End a session nobody joins with `sessions.end`.

5

Read the conversation

After a call, read each session of the agent with its transcript. A loop over a list goes through every page.

Python

JavaScript

Go
    
    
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
    
    
    
    page, err := client.Agents.Sessions.List(ctx, &fishaudio.SessionsListParams{
        AgentID: fishaudio.Value(agent.AgentID),
    })
    if err != nil {
        log.Fatal(err)
    }
    for it := page.Iter(); it.Next(); {
        detail, err := client.Agents.Sessions.Get(ctx, it.Current().SessionID, nil)
        if err != nil {
            log.Fatal(err)
        }
        fmt.Println(detail.SessionID, detail.Status)
        for _, item := range detail.Items.Or(nil) {
            if m := item.OfMessage; m != nil {
                fmt.Printf("  %s: %s\n", m.Role, m.Content)
            }
        }
    }
    

When [post-call analysis](https://docs.fish.audio/agents/monitor/post-call-analysis) has run, an ended session carries its summary, any extracted `data` fields, and `criteria_results` in `analysis`. When the call was recorded, `sessions.get_recording` in Python, `sessions.getRecording` in JavaScript or `Sessions.GetRecording` in Go returns its audio. To be told when a call ends instead of asking, use [webhooks](https://docs.fish.audio/agents/monitor/webhooks).

6

Clean up

Delete the agent when you no longer need it. Its conversations stay.

Python

JavaScript

Go
    
    
    agents.delete(agent.agent_id)
    
    
    
    await agents.delete(agent.agent_id);
    
    
    
    if err := client.Agents.Delete(ctx, agent.AgentID); err != nil {
        log.Fatal(err)
    }
    

## Next steps

## Python SDK

Tests, versions and rollback, knowledge sources, tools, recordings, and phone calls.

## JavaScript SDK

The same in JavaScript and TypeScript.

## Go SDK

The same in Go.

## Webhooks

Get the transcript and analysis of every call on your server.

## Web SDK

Join a session from the browser.

## Post-call analysis & data extraction

Configure summaries, structured data fields, and evaluation criteria.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/agents/sdk-quickstart.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agents/sdk-quickstart)

[Quickstart](https://docs.fish.audio/agents/quickstart)[Concepts](https://docs.fish.audio/agents/concepts)
