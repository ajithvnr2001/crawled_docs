---
url: https://docs.fish.audio/developer-guide/core-features/emotions/
title: Emotion Control - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:58:14.206360+00:00
---

# Emotion Control - Fish Audio

> Source: https://docs.fish.audio/developer-guide/core-features/emotions/

## On this page

Back to top

  * Send a cue
  * Place a cue
  * Choose cues
    * Set the intensity
    * Combine cues
    * Write a passage
  * Check the result
  * Cue list
    * Basic emotions (24)
    * Advanced emotions (25)
    * Tones (6)
    * Human sounds (11)
    * Atmosphere and pauses (5)
  * S1 (legacy) syntax
  * See also



Text to Speech

# Emotion Control

Copy pageCopy page

Add natural emotions and expressions to your AI-generated speech

Copy pageCopy page

Write a cue in `[square brackets]` where the delivery should change. The model reads it as a direction and doesn’t speak it. Use one of the 64+ cues in the cue list, or your own words, such as `[whispering nervously]`. Each line was sent on its own to `s3-pro` with the Voice Library voice Hannah.

S3 Pro, Drama 3 and the S2 models read `[bracket]` cues. S3 Pro and Drama 3 also accept paired scoped tags that change only the words they wrap, such as `<whisper>Go on without me.</whisper>`: see [S3 Pro control](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro#control). Tags in `(parentheses)` are the old S1 syntax: change each `(happy)` to `[happy]`. The old tags are listed under S1 (legacy) syntax.

## Send a cue

The cue is part of the text. Install the SDK first: `pip install fish-audio-sdk` or `npm install fish-audio`.

Python

JavaScript

API (curl)
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    audio = client.tts.convert(
        text="[excited] Your order shipped today!",
        reference_id="933563129e564b19a115bedd57b7406a",  # a Voice Library voice
        model="s3-pro",
    )
    
    with open("cue.mp3", "wb") as f:
        f.write(audio)
    
    
    
    // Save as cue.mjs: top-level await needs an ES module
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "fs/promises";
    
    const client = new FishAudioClient({ apiKey: process.env.FISH_API_KEY });
    
    const audio = await client.textToSpeech.convert(
      {
        text: "[excited] Your order shipped today!",
        reference_id: "933563129e564b19a115bedd57b7406a", // a Voice Library voice
      },
      "s3-pro"
    );
    
    await writeFile("cue.mp3", Buffer.from(await new Response(audio).arrayBuffer()));
    
    
    
    curl --fail --request POST https://api.fish.audio/v1/tts \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: s3-pro" \
      --data '{
        "text": "[excited] Your order shipped today!",
        "reference_id": "933563129e564b19a115bedd57b7406a"
      }' \
      --output cue.mp3
    

## Try it live in the API playground

Put text with cues in the `text` field and send a real request to hear them.

## Place a cue

Cue| Where it goes  
---|---  
An emotion for a whole sentence| Usually works best at the start of that sentence  
A tone, a sound or an effect| Anywhere in the text, where it should be heard  
`[emphasis]`| Right before the word or phrase you want to stress  
      
    
    [happy] What a wonderful day!
    What a [warm and happy] wonderful day!
    This is [emphasis] really important.
    No one answered. [sighing] Phew.
    Everyone was having fun [background laughter]
    

After a sound, add text that goes with it, such as “Ha ha” after `[laughing]`. For laughter you can also write “Ha,ha,ha” with no cue.

## Choose cues

  * **Match the words.** A cue works with the sentence, so don’t ask for `[excited]` on bad news.
  * **Use one main emotion per sentence** , and leave plain sentences without a cue.
  * **Keep your own descriptions short** , so that the text stays readable.
  * **Space out emotional changes** to keep the speech realistic.



### Set the intensity

Add a modifier, such as `[slightly sad]`, `[very excited]` or `[extremely angry]`, or pick a stronger or weaker emotion:

Base emotion| Mild| Moderate| Intense  
---|---|---|---  
Happy| satisfied| happy| delighted  
Sad| disappointed| sad| depressed  
Angry| frustrated| angry| furious  
Scared| nervous| scared| terrified  
Excited| interested| excited| ecstatic  
  
### Combine cues

Put cues that fit together side by side. We recommend at most three per sentence:

Scenario| Cues| Example  
---|---|---  
Whispered secret| `[mysterious][whispering]`| ”I have something to tell you…”  
Angry shout| `[angry][shouting]`| ”Stop right there!”  
Sad sigh| `[sad][sighing]`| ”I wish things were different. Sigh.”  
Excited laugh| `[excited][laughing]`| ”We did it! Ha ha!”  
Nervous question| `[nervous][uncertain]`| ”Are you sure about this?”  
  
### Write a passage

Give each sentence its own cue when the emotion moves:

Emotional change

Customer service

Storytelling

Education

Marketing
    
    
    [happy] I got the promotion!
    [uncertain] But... it means relocating.
    [sad] I'll miss everyone here.
    [hopeful] Though it's a great opportunity.
    [determined] I'm going to make it work!
    
    
    
    [friendly] Hello! How can I help you today?
    [empathetic] I understand your frustration.
    [confident] I'll resolve this for you right away.
    [grateful] Thank you for your patience!
    
    
    
    [narrator] Once upon a time...
    [mysterious][whispering] The old house stood silent.
    [scared] "Is anyone there?" she called out.
    [relieved][sighing] No one answered. Phew.
    
    
    
    [enthusiastic] Welcome to today's lesson!
    [curious] Have you ever wondered why?
    [encouraging] That's a great question!
    [proud] Excellent work!
    
    
    
    [excited] Introducing our newest product!
    [confident] You won't find better quality anywhere.
    [urgent] Limited time offer!
    [satisfied] Join thousands of happy customers!
    

## Check the result

Generate the same text with the same voice, once with the cue and once without, and compare.

Problem| What to do  
---|---  
You hear no difference| Check that the cue is in square brackets and starts where the change should. Then try another cue or voice  
The speech is unnatural| Remove cues, starting with those in short sentences. Lower the intensity, or try another voice  
  
Cues add no latency and are available on all pricing tiers.

## Cue list

For the languages each model supports, see [S3 Pro languages](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro#supported-languages) and [S2 languages](https://docs.fish.audio/developer-guide/models-pricing/models/legacy#supported-languages).

### Basic emotions (24)

Emotion| Tag| Description| Example Context  
---|---|---|---  
Happy| `[happy]`| Cheerful, upbeat tone| Good news, greetings  
Sad| `[sad]`| Melancholic, downcast| Sympathy, bad news  
Angry| `[angry]`| Frustrated, aggressive| Complaints, warnings  
Excited| `[excited]`| Energetic, enthusiastic| Announcements, celebrations  
Calm| `[calm]`| Peaceful, relaxed| Instructions, meditation  
Nervous| `[nervous]`| Anxious, uncertain| Disclaimers, apologies  
Confident| `[confident]`| Assertive, self-assured| Presentations, sales  
Surprised| `[surprised]`| Shocked, amazed| Reactions, discoveries  
Satisfied| `[satisfied]`| Content, pleased| Confirmations, reviews  
Delighted| `[delighted]`| Very pleased, joyful| Celebrations, compliments  
Scared| `[scared]`| Frightened, fearful| Warnings, horror stories  
Worried| `[worried]`| Concerned, troubled| Concerns, questions  
Upset| `[upset]`| Disturbed, distressed| Complaints, problems  
Frustrated| `[frustrated]`| Annoyed, exasperated| Technical issues, delays  
Depressed| `[depressed]`| Very sad, hopeless| Serious topics  
Empathetic| `[empathetic]`| Understanding, caring| Support, counseling  
Embarrassed| `[embarrassed]`| Ashamed, awkward| Apologies, mistakes  
Disgusted| `[disgusted]`| Repelled, revolted| Negative reviews  
Moved| `[moved]`| Emotionally touched| Heartfelt moments  
Proud| `[proud]`| Accomplished, satisfied| Achievements, praise  
Relaxed| `[relaxed]`| At ease, casual| Casual conversation  
Grateful| `[grateful]`| Thankful, appreciative| Thanks, appreciation  
Curious| `[curious]`| Inquisitive, interested| Questions, exploration  
Sarcastic| `[sarcastic]`| Ironic, mocking| Humor, criticism  
  
### Advanced emotions (25)

Emotion| Tag| Description| Example Context  
---|---|---|---  
Disdainful| `[disdainful]`| Contemptuous, scornful| Criticism, rejection  
Unhappy| `[unhappy]`| Discontent, dissatisfied| Complaints, feedback  
Anxious| `[anxious]`| Very worried, uneasy| Urgent matters  
Hysterical| `[hysterical]`| Uncontrollably emotional| Extreme reactions  
Indifferent| `[indifferent]`| Uncaring, neutral| Neutral responses  
Uncertain| `[uncertain]`| Doubtful, unsure| Speculation, questions  
Doubtful| `[doubtful]`| Skeptical, questioning| Disbelief, questioning  
Confused| `[confused]`| Puzzled, perplexed| Clarification requests  
Disappointed| `[disappointed]`| Let down, dissatisfied| Unmet expectations  
Regretful| `[regretful]`| Sorry, remorseful| Apologies, mistakes  
Guilty| `[guilty]`| Culpable, responsible| Confessions, apologies  
Ashamed| `[ashamed]`| Deeply embarrassed| Serious mistakes  
Jealous| `[jealous]`| Envious, resentful| Comparisons  
Envious| `[envious]`| Wanting what others have| Admiration with desire  
Hopeful| `[hopeful]`| Optimistic about future| Future plans  
Optimistic| `[optimistic]`| Positive outlook| Encouragement  
Pessimistic| `[pessimistic]`| Negative outlook| Warnings, doubts  
Nostalgic| `[nostalgic]`| Longing for the past| Memories, stories  
Lonely| `[lonely]`| Isolated, alone| Emotional content  
Bored| `[bored]`| Uninterested, weary| Disinterest  
Contemptuous| `[contemptuous]`| Showing contempt| Strong criticism  
Sympathetic| `[sympathetic]`| Showing sympathy| Condolences  
Compassionate| `[compassionate]`| Showing deep care| Support, help  
Determined| `[determined]`| Resolved, decided| Goals, commitments  
Resigned| `[resigned]`| Accepting defeat| Giving up, acceptance  
  
### Tones (6)

These control volume, intensity and emphasis.

Tone| Tag| Description| When to Use  
---|---|---|---  
Hurried| `[in a hurry tone]`| Rushed, urgent| Time-sensitive information  
Shouting| `[shouting]`| Loud, calling out| Getting attention  
Screaming| `[screaming]`| Very loud, panicked| Emergencies, fear  
Whispering| `[whispering]`| Very soft, secretive| Secrets, quiet scenes  
Soft| `[soft tone]`| Gentle, quiet| Comfort, lullabies  
Emphasis| `[emphasis]`| Stress a word/phrase| Highlighting key words  
  
### Human sounds (11)

Effect| Tag| Description| Suggested Text  
---|---|---|---  
Laughing| `[laughing]`| Full laughter| Ha, ha, ha  
Chuckling| `[chuckling]`| Light laugh| Heh, heh  
Sobbing| `[sobbing]`| Crying heavily| Optional text  
Crying Loudly| `[crying loudly]`| Intense crying| Optional text  
Sighing| `[sighing]`| Exhale of relief/frustration| sigh  
Groaning| `[groaning]`| Sound of frustration| ugh  
Panting| `[panting]`| Out of breath| huff, puff  
Gasping| `[gasping]`| Sharp intake of breath| gasp  
Yawning| `[yawning]`| Tired sound| yawn  
Snoring| `[snoring]`| Sleep sound| zzz  
Clear Throat| `[clear throat]`| Throat-clearing sound| ahem  
  
### Atmosphere and pauses (5)

Effect| Tag| Description  
---|---|---  
Audience Laughter| `[audience laughing]`| Crowd laughing sound  
Background Laughter| `[background laughter]`| Ambient laughter  
Crowd Laughter| `[crowd laughing]`| Large group laughing  
Short Pause| `[break]`| Brief pause in speech  
Long Pause| `[long-break]`| Extended pause in speech  
  
## S1 (legacy) syntax

S1 is deprecated and will be retired on December 31, 2026. After that date, requests that specify `s1` are served by `s3-pro`. The API does not convert `(parenthesis)` tags to `[bracket]` cues, so rewrite them in S2 syntax. See [Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1).

The **S2-Pro** and **S2.1-Pro** family models use `[bracket]` cues with free-form natural language. The previous-generation **S1** model uses the same emotion names but requires `(parentheses)` and a fixed tag set:
    
    
    (happy) What a beautiful day!
    (sad)(whispering) I'll miss you so much.
    

Basic emotions (S1)

Emotion| Tag| Description| Example Context  
---|---|---|---  
Happy| `(happy)`| Cheerful, upbeat tone| Good news, greetings  
Sad| `(sad)`| Melancholic, downcast| Sympathy, bad news  
Angry| `(angry)`| Frustrated, aggressive| Complaints, warnings  
Excited| `(excited)`| Energetic, enthusiastic| Announcements, celebrations  
Calm| `(calm)`| Peaceful, relaxed| Instructions, meditation  
Nervous| `(nervous)`| Anxious, uncertain| Disclaimers, apologies  
Confident| `(confident)`| Assertive, self-assured| Presentations, sales  
Surprised| `(surprised)`| Shocked, amazed| Reactions, discoveries  
Satisfied| `(satisfied)`| Content, pleased| Confirmations, reviews  
Delighted| `(delighted)`| Very pleased, joyful| Celebrations, compliments  
Scared| `(scared)`| Frightened, fearful| Warnings, horror stories  
Worried| `(worried)`| Concerned, troubled| Concerns, questions  
Upset| `(upset)`| Disturbed, distressed| Complaints, problems  
Frustrated| `(frustrated)`| Annoyed, exasperated| Technical issues, delays  
Depressed| `(depressed)`| Very sad, hopeless| Serious topics  
Empathetic| `(empathetic)`| Understanding, caring| Support, counseling  
Embarrassed| `(embarrassed)`| Ashamed, awkward| Apologies, mistakes  
Disgusted| `(disgusted)`| Repelled, revolted| Negative reviews  
Moved| `(moved)`| Emotionally touched| Heartfelt moments  
Proud| `(proud)`| Accomplished, satisfied| Achievements, praise  
Relaxed| `(relaxed)`| At ease, casual| Casual conversation  
Grateful| `(grateful)`| Thankful, appreciative| Thanks, appreciation  
Curious| `(curious)`| Inquisitive, interested| Questions, exploration  
Sarcastic| `(sarcastic)`| Ironic, mocking| Humor, criticism  
  
Advanced emotions (S1)

Emotion| Tag| Description| Example Context  
---|---|---|---  
Disdainful| `(disdainful)`| Contemptuous, scornful| Criticism, rejection  
Unhappy| `(unhappy)`| Discontent, dissatisfied| Complaints, feedback  
Anxious| `(anxious)`| Very worried, uneasy| Urgent matters  
Hysterical| `(hysterical)`| Uncontrollably emotional| Extreme reactions  
Indifferent| `(indifferent)`| Uncaring, neutral| Neutral responses  
Uncertain| `(uncertain)`| Doubtful, unsure| Speculation, questions  
Doubtful| `(doubtful)`| Skeptical, questioning| Disbelief, questioning  
Confused| `(confused)`| Puzzled, perplexed| Clarification requests  
Disappointed| `(disappointed)`| Let down, dissatisfied| Unmet expectations  
Regretful| `(regretful)`| Sorry, remorseful| Apologies, mistakes  
Guilty| `(guilty)`| Culpable, responsible| Confessions, apologies  
Ashamed| `(ashamed)`| Deeply embarrassed| Serious mistakes  
Jealous| `(jealous)`| Envious, resentful| Comparisons  
Envious| `(envious)`| Wanting what others have| Admiration with desire  
Hopeful| `(hopeful)`| Optimistic about future| Future plans  
Optimistic| `(optimistic)`| Positive outlook| Encouragement  
Pessimistic| `(pessimistic)`| Negative outlook| Warnings, doubts  
Nostalgic| `(nostalgic)`| Longing for the past| Memories, stories  
Lonely| `(lonely)`| Isolated, alone| Emotional content  
Bored| `(bored)`| Uninterested, weary| Disinterest  
Contemptuous| `(contemptuous)`| Showing contempt| Strong criticism  
Sympathetic| `(sympathetic)`| Showing sympathy| Condolences  
Compassionate| `(compassionate)`| Showing deep care| Support, help  
Determined| `(determined)`| Resolved, decided| Goals, commitments  
Resigned| `(resigned)`| Accepting defeat| Giving up, acceptance  
  
Tone markers (S1)

Tone| Tag| Description| When to Use  
---|---|---|---  
Hurried| `(in a hurry tone)`| Rushed, urgent| Time-sensitive information  
Shouting| `(shouting)`| Loud, calling out| Getting attention  
Screaming| `(screaming)`| Very loud, panicked| Emergencies, fear  
Whispering| `(whispering)`| Very soft, secretive| Secrets, quiet scenes  
Soft| `(soft tone)`| Gentle, quiet| Comfort, lullabies  
  
Audio effects (S1)

Effect| Tag| Description| Suggested Text  
---|---|---|---  
Laughing| `(laughing)`| Full laughter| Ha, ha, ha  
Chuckling| `(chuckling)`| Light laugh| Heh, heh  
Sobbing| `(sobbing)`| Crying heavily| (optional)  
Crying Loudly| `(crying loudly)`| Intense crying| (optional)  
Sighing| `(sighing)`| Exhale of relief/frustration| sigh  
Groaning| `(groaning)`| Sound of frustration| ugh  
Panting| `(panting)`| Out of breath| huff, puff  
Gasping| `(gasping)`| Sharp intake of breath| gasp  
Yawning| `(yawning)`| Tired sound| yawn  
Snoring| `(snoring)`| Sleep sound| zzz  
  
Special effects (S1)

Effect| Tag| Description  
---|---|---  
Audience Laughter| `(audience laughing)`| Crowd laughing sound  
Background Laughter| `(background laughter)`| Ambient laughter  
Crowd Laughter| `(crowd laughing)`| Large group laughing  
Short Pause| `(break)`| Brief pause in speech  
Long Pause| `(long-break)`| Extended pause in speech  
  
## See also

  * [Text to Speech Guide](https://docs.fish.audio/features/text-to-speech)
  * [S2 natural language control](https://docs.fish.audio/developer-guide/models-pricing/models/legacy#natural-language-control)
  * [Text to Speech API reference](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech)
  * [Get help](https://docs.fish.audio/resources/overview)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/core-features/emotions.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/core-features/emotions)

[Audio Infill](https://docs.fish.audio/features/text-to-speech/audio-infill)[Overview](https://docs.fish.audio/developer-guide/core-features/fine-grained-control)
