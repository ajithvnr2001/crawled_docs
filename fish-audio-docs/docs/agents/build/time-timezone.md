---
url: https://docs.fish.audio/agents/build/time-timezone/
title: Time & Timezone for Voice Agents - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-02T04:48:04.486815+00:00
---

# Time & Timezone for Voice Agents - Fish Audio

> Source: https://docs.fish.audio/agents/build/time-timezone/

## On this page

Back to top

  * What the agent knows
  * Which timezone a session uses
  * Turn it on or off
  * Going further



Build

# Time & Timezone for Voice Agents

Copy pageCopy page

Let your agent know the current date and time: the switch, how the timezone is chosen, and per-session overrides

Copy pageCopy page

An agent can know today’s date and the current time in the session’s timezone without you adding anything to the prompt. The switch is `context.current_time` in the agent’s [configuration](https://docs.fish.audio/agents/build/configuration#current-date-and-time), the **Current date & time** toggle under the time zone in the Builder. With it on, “tomorrow morning” and “next Tuesday” ground correctly from the first turn, on every channel (voice, text, and phone).

The default timezone is **UTC**. Change it for the agent in its [configuration](https://docs.fish.audio/agents/build/configuration#timezone), and override it for a single session with `timezone` in the creation request. See Which timezone a session uses.

## What the agent knows

With the switch on, Fish Audio injects two lines server-side:

When| What| Example  
---|---|---  
At session start| Today’s date and the session timezone| `Today is Thursday, July 23, 2026. Session timezone: Asia/Tokyo (UTC+9).`  
Before every reply| The current time, minute precision| `Current date and time: Thursday, July 23, 2026 at 13:00 (Asia/Tokyo).`  
  
The time is refreshed on every turn, so it stays accurate through long conversations and past midnight.

Injection happens outside your configuration, so it never counts toward the system prompt’s character limit.

Both facts also exist as [system variables](https://docs.fish.audio/agents/build/dynamic-variables#system-variables), available whether the switch is on or off, for the cases where you want to template them yourself, for example into a webhook tool’s URL: `{{system.today}}` is the date at session creation as ISO `YYYY-MM-DD`, and `{{system.timezone}}` is the resolved IANA name (`UTC` when nothing resolves). There is no `{{system.now}}`: variables render once, when the session is created, so a templated clock would freeze at the opening. The per-turn time above is the one to rely on.

## Which timezone a session uses

The timezone is resolved once, when the session is created, taking the first that applies:

  1. **`timezone`** in the creation request: your explicit per-session choice, as an IANA name like `Asia/Tokyo`. An invalid name rejects the request with `422`.
  2. **The agent’s configured timezone** : set on the agent in the Builder (**Configuration → Timezone**) or via the [agent config API](https://docs.fish.audio/agents/build/configuration). Pin one when your agent serves a single region regardless of who calls.
  3. **`client_timezone`** : a hint with the end user’s browser timezone, sent automatically by the [Web SDK](https://docs.fish.audio/agents/deploy/web-sdk) in public-agent mode. Used only when neither of the above is set; an invalid hint is ignored rather than failing the session.
  4. **The caller’s phone number** : inbound calls infer the timezone from the caller’s country when that country has a single timezone.
  5. **UTC** otherwise.

In the browser, this means zero configuration: the SDK detects the visitor’s real timezone and the agent talks about “today” in the user’s local terms, not yours. With [authenticated sessions](https://docs.fish.audio/agents/deploy/authenticated-sessions), the SDK’s automatic hint doesn’t apply. Your backend creates the session, so set `timezone` (or forward the browser’s value as `client_timezone`) in the creation request:

API (curl)
    
    
    curl --request POST https://api.fish.audio/v1/agent/sessions \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "agent_id": "YOUR_AGENT_ID",
        "timezone": "Asia/Tokyo"
      }'
    

Phone-number inference is country-level only. Countries that span several timezones (the US, Canada, Australia, Russia, Brazil) are skipped. Set the agent’s timezone for those. Calls that resolve nothing run in UTC.

## Turn it on or off

**For the whole agent** , switch **Current date & time** in the Builder (**Configuration** , under the time zone) or set `context.current_time` through the [config API](https://docs.fish.audio/agents/build/configuration#current-date-and-time). This is the default for every session of the agent on every channel, and the only switch for phone calls, which the platform creates without a session request. Publish the agent for the change to reach live traffic. New agents start with it on. Turn it off when the agent must not know the real date and time: a role-play agent set on a fictional date, a prompt that states its own date, or a test that must be reproducible. With it off:

  * The platform does not give the agent the date or the time.
  * The agent can still learn today’s date from: 
    * a date or time written in the agent’s own prompt
    * a tool the agent calls during the session, for example a webhook tool that returns today’s date
    * the caller, when they say what day it is
  * The agent is told to ignore any other date. Some models know the real date from their provider even when the prompt has none, and this keeps them from saying it.
  * With none of these, the agent does not say, guess, or hint at the date, the day of the week, the year, or the time. When a caller asks, it says it doesn’t know.



[Single Turn](https://docs.fish.audio/agents/test/agent-tests#single-turn-tests) and [Tool](https://docs.fish.audio/agents/test/agent-tests#tool-tests) tests never give the agent the date or the time. They always run as if the switch is off. Simulation tests follow their own [Current date and time](https://docs.fish.audio/agents/test/agent-tests#current-date-and-time) setting.

**For one session** , send `context.current_time` when creating it. An explicit value overrides the agent’s setting in either direction: `false` withholds the date and time from an agent that has them on, `true` injects them for one session of an agent that has them off. The older `world_context` field (`worldContext` in the SDK) is still accepted as an alias.

API (curl)

JavaScript SDK
    
    
    curl --request POST https://api.fish.audio/v1/agent/sessions \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "agent_id": "YOUR_AGENT_ID",
        "context": { "current_time": false }
      }'
    
    
    
    import { AgentSession } from "@fishaudio/agent-client";
    
    // Public agent: the SDK forwards the override in its creation request.
    const session = await AgentSession.start({
      agentId: "YOUR_AGENT_ID",
      context: { currentTime: false },
    });
    

## Going further

## Authenticated sessions

All session-creation parameters, including `timezone` and `context`.

## Dynamic variables

Personalize the rest of the prompt at session creation.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/agents/build/time-timezone.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agents/build/time-timezone)

[Background Sound & Voice Effect](https://docs.fish.audio/agents/build/background-sound-voice-effect)[Knowledge Base](https://docs.fish.audio/agents/build/knowledge-base)
