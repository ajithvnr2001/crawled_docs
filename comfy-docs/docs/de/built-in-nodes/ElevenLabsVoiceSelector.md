---
url: https://docs.comfy.org/de/built-in-nodes/ElevenLabsVoiceSelector/
title: ElevenLabs-Stimmenauswahl - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:14.588166+00:00
---

# ElevenLabs-Stimmenauswahl - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ElevenLabsVoiceSelector/

Elevenlabs

# ElevenLabs-Stimmenauswahl - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der ElevenLabs Voice Selector-Node ermöglicht es Ihnen, eine bestimmte Stimme aus einer vordefinierten Liste von ElevenLabs-Text-to-Speech-Stimmen auszuwählen.

Seite kopierenSeite kopieren

Der ElevenLabs Voice Selector-Node ermöglicht es Ihnen, eine bestimmte Stimme aus einer vordefinierten Liste von ElevenLabs-Text-to-Speech-Stimmen auszuwählen. Er nimmt einen Stimmennamen als Eingabe entgegen und gibt die entsprechende Stimmenkennung aus, die für die Audiogenerierung benötigt wird. Dieser Node vereinfacht den Prozess der Auswahl einer kompatiblen Stimme für die Verwendung mit anderen ElevenLabs-Audio-Nodes.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`voice`| Wählen Sie eine Stimme aus den vordefinierten ElevenLabs-Stimmen.| STRING| Ja| `"Adam (male, american)"`  
`"Antoni (male, british)"`  
`"Arnold (male, american)"`  
`"Bella (female, american)"`  
`"Domi (female, american)"`  
`"Elli (female, american)"`  
`"Josh (male, american)"`  
`"Rachel (female, american)"`  
`"Sam (male, american)"`  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`voice`| Die eindeutige Kennung für die ausgewählte ElevenLabs-Stimme, die an andere Nodes für die Text-to-Speech-Generierung übergeben werden kann.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ElevenLabsVoiceSelector/de.md)

* * *

**Source fingerprint (SHA-256):** `72e2239bb0da15a88cd346ede2051b4fb717f3bf49faaf5d63c0622b03ccd80d`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ElevenLabsVoiceSelector.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ElevenLabsVoiceSelector)

[ElevenLabs Text-zu-Sprache](https://docs.comfy.org/de/built-in-nodes/ElevenLabsTextToSpeech)[Fish Audio Sofortiges Voice-Cloning](https://docs.comfy.org/de/built-in-nodes/FishAudioInstantVoiceClone)
