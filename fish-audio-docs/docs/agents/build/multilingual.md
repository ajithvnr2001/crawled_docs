---
url: https://docs.fish.audio/agents/build/multilingual/
title: Multilingual Agents - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:54:26.241456+00:00
---

# Multilingual Agents - Fish Audio

> Source: https://docs.fish.audio/agents/build/multilingual/

## On this page

Back to top

  * Choose a setup
  * One language
  * Additional languages
    * Set the languages
    * What the caller hears
    * Languages and voices you can use
  * Without additional languages
    * Answer in any language with one voice
  * Language per session
    * What each field does
    * Where the session starts
  * Text you write
  * Going further



Voice & Audio

# Multilingual Agents

Copy pageCopy page

Run an agent in one language or in several, each language in a voice of its own

Copy pageCopy page

Every agent has a speaking language, the language it opens each conversation in. To have it speak more than one, give it additional languages, each with a voice recorded in that language.

## Choose a setup

You want| Setup| Voices  
---|---|---  
Every call in one language| One language| One, in that language  
Several languages, each in a voice recorded in it| Additional languages| One per language  
Languages you cannot list in advance, where an accent is acceptable| Without additional languages| One for every language, with an accent outside the language it was recorded in  
A language your backend picks before the conversation starts| Language per session| Set with the language  
  
## One language

Set the speaking language, then fit the voice, the speech model, and the first message to it.

Setting| What to choose  
---|---  
Speaking language| Any of the [52 supported languages](https://docs.fish.audio/agents/build/voice-language#speaking-language), in `voice.speaking_language`.  
Voice| A voice recorded in that language, in `voice.voice_id`. A voice can speak other languages too, but with an accent.  
Speech model| [Live 3](https://docs.fish.audio/agents/build/voice-language#live-3-full-duplex) speaks English, Japanese, Chinese, Korean, Spanish, French, German, and Portuguese, and the voices that come with it speak English only. For any other language, use Drama 3, S3 Pro, or S2.1 Pro.  
First message| Write a fixed first message in the speaking language. When you change the speaking language in the Builder, a fixed first message is translated for you.  
  
What the agent does when a caller speaks another language depends on its speech model. See Without additional languages. To stop it from understanding other languages at all, turn on [strict language](https://docs.fish.audio/agents/build/voice-language#strict-language).

## Additional languages

Additional languages are the languages the agent may switch to during a call, each with the voice it speaks that language in. The agent starts in its speaking language with its own voice. When the caller starts speaking one of the additional languages, or asks for it, the agent switches to that language and its voice. Give each language a voice recorded in it, so the agent sounds native in every one.

### Set the languages

  * Console

  * API




The languages are in the **Languages & voices** list, in the voice section of your agent’s **Configuration** page. Its first row is the speaking language.

1

Add a language

Select **Add language** and choose the language.

2

Choose its voice

The new row comes with a voice for that language. To use another one, change the voice on that row.

3

Publish

The list is saved to the draft. **Publish** to roll it out.

List each language with its voice in `voice.additional_voices`. The agent below starts in English and can switch to Spanish and Japanese, each in a voice recorded in that language.

API (curl)
    
    
    curl --request PATCH "https://api.fish.audio/v1/agent/agents/$AGENT_ID/config" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "voice": {
          "speaking_language": "en",
          "voice_id": "802e3bc2b27e49c2995d23ef70e6ac89",
          "additional_voices": [
            {
              "language": "es",
              "voice_id": "ba2789ed32474fab820ceaf3266171a6"
            },
            {
              "language": "ja",
              "voice_id": "b2d9d8db057042688a5e318b8f405bc2"
            }
          ]
        }
      }'
    

  * **Entries** : Each entry needs a `language` and a `voice_id`. `voice_id` takes the same values as `voice.voice_id`.
  * **Updates** : The list is replaced as a whole, and `[]` clears it.
  * **Speaking language** : It is never on the list. When you set `voice.speaking_language` to a listed language, that entry is removed and the agent speaks the language in `voice.voice_id`, so send the voice for it in the same request.



[Multilingual recognition](https://docs.fish.audio/agents/build/voice-language#multilingual-recognition) stays on while the agent has additional languages.

### What the caller hears

The caller| The agent  
---|---  
Starts speaking a listed language, or asks for it| Switches to that language and speaks in its voice  
Goes back to an earlier language, or asks for it| Switches back, voice included  
Speaks or asks for a language that is not listed| Stays in the language it is speaking and says which languages it speaks  
  
Each switch appears in the [conversation history](https://docs.fish.audio/agents/monitor/conversation-history) as a `change_language` tool call.

### Languages and voices you can use

Which languages an agent can combine, and which voices they can use, depends on its speech model. The speaking language counts as one of them.

Speech model| Languages| Voices  
---|---|---  
Live 3| English, Japanese, Chinese, Korean, Spanish, French, German, and Portuguese| A Voice Library voice or one of your clones. The voices that come with Live 3, such as `clara`, speak English only.  
Drama 3, S3 Pro, S2.1 Pro| The languages your [speech recognition model](https://docs.fish.audio/agents/build/voice-language#speech-recognition-model) can switch between. Deepgram Nova-3 switches between ten languages, Fish Transcribe Stream 1 and 2 between the eight Live 3 languages.| Any Voice Library voice or clone  
[Realtime mode](https://docs.fish.audio/agents/build/realtime-mode)| Any of the 52 languages| Any Voice Library voice or clone  
  
An agent whose languages or voices do not fit its speech model cannot be published. [Publish](https://docs.fish.audio/api-reference/endpoint/agent/publish-agent) returns `422` with the reason `incompatible_languages` and names each language and what stands in its way.

## Without additional languages

An agent that has no additional languages still meets callers who speak another language. What it does then depends on its speech model.

Speech model| When the caller speaks another language  
---|---  
Live 3| The agent keeps answering in its speaking language.  
Drama 3, S3 Pro, S2.1 Pro| The agent answers in the caller’s language, in the one voice it has. That voice has an accent outside the language it was recorded in.  
  
### Answer in any language with one voice

Use this for languages you cannot list in advance, where an accent is acceptable. For the languages you know, additional languages give each one a voice of its own.

  * Console

  * API




These settings are in the voice section of your agent’s **Configuration** page.

1

Pick a text-to-speech model

In the **Speech model** selector, pick Drama 3, S3 Pro, or S2.1 Pro.

2

Turn on multilingual recognition

Turn on the **Multilingual recognition** switch, so the agent understands the caller after they change language.

3

Choose a speech recognition model

Under **Speech recognition** , choose a model that covers the languages your callers speak.

API (curl)
    
    
    curl --request PATCH "https://api.fish.audio/v1/agent/agents/$AGENT_ID/config" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "voice": {
          "engine": "fish_tts"
        },
        "asr": {
          "model": "fish_audio:transcribe-stream-1",
          "multilingual": true
        }
      }'
    

Which languages a caller can switch between depends on the [speech recognition model](https://docs.fish.audio/agents/build/voice-language#speech-recognition-model).

## Language per session

When your backend knows the language before the conversation starts, set it on the session with [overrides](https://docs.fish.audio/agents/deploy/authenticated-sessions#overrides). The session below runs in Spanish, in a Spanish voice, with a Spanish first message.

JSON
    
    
    {
      "agent_id": "YOUR_AGENT_ID",
      "overrides": {
        "voice": {
          "speaking_language": "es",
          "voice_id": "ba2789ed32474fab820ceaf3266171a6"
        },
        "prompt": {
          "first_message": "Hola, ¿en qué puedo ayudarte?"
        }
      }
    }
    

### What each field does

`overrides.voice` carries| The session  
---|---  
`speaking_language`| Opens in that language, without the agent’s additional languages.  
`speaking_language` and `additional_voices`| Opens in that language and can switch to the listed ones.  
`additional_voices`| Opens in the agent’s speaking language. The list replaces the agent’s, and `[]` leaves the session without additional languages.  
`voice_id`| Speaks its opening language in that voice. The agent’s additional languages keep their voices.  
  
The languages and voices a session ends up with have to fit its speech model too, as in Languages and voices you can use. If they do not, the request returns the same `422`.

### Where the session starts

Session| How to set the language  
---|---  
Created by your backend| `overrides` on [Create session](https://docs.fish.audio/agents/deploy/authenticated-sessions#overrides).  
Outbound call| `overrides` on the [call request](https://docs.fish.audio/agents/telephony/outbound-calls).  
Inbound call| `overrides` in the [inbound call webhook](https://docs.fish.audio/agents/monitor/webhooks#response) response, for example by the caller’s number.  
[Public agent](https://docs.fish.audio/agents/deploy/public-agents)| The visitor’s client sends `voice.speaking_language` when the agent’s `overrides_allowed` includes `language`. It cannot send additional languages.  
  
`{{system.language}}` holds the language the session opened in, for use in your prompt and tools. See [System variables](https://docs.fish.audio/agents/build/dynamic-variables#system-variables).

## Text you write

The agent writes its replies in the language of the conversation. Text you wrote yourself is spoken exactly as written, whatever language the session is in.

Text| How to fit it to the language  
---|---  
[First message](https://docs.fish.audio/agents/build/configuration#first-message)| Use **Prompt** mode, so the agent writes its opening in the session’s language, or send the text for one session in `overrides.prompt.first_message`.  
[Disclosure](https://docs.fish.audio/agents/build/configuration#disclosure) and other fixed lines| Send the text for one session in `overrides`, or fill it with [dynamic variables](https://docs.fish.audio/agents/build/dynamic-variables).  
Call summary| Written in `analysis.summary.language`, English by default, whatever language the call was in. See [Post-call analysis](https://docs.fish.audio/agents/monitor/post-call-analysis#summary).  
  
## Going further

## Voice & language

Voices, speech models, and speech recognition settings.

## Session overrides

Change the agent’s configuration for one session.

## Dynamic variables

Fill fixed text with values for each session.

## Preview calls

Talk to your draft agent before you publish.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/agents/build/multilingual.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agents/build/multilingual)

[Voice & Language](https://docs.fish.audio/agents/build/voice-language)[Background Sound & Voice Effect](https://docs.fish.audio/agents/build/background-sound-voice-effect)
