---
url: https://docs.comfy.org/de/built-in-nodes/HeyGenTextToSpeechNode/
title: HeyGen Text-zu-Sprache - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:26.215187+00:00
---

# HeyGen Text-zu-Sprache - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/HeyGenTextToSpeechNode/

Heygen

# HeyGen Text-zu-Sprache - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erzeugt Sprach-Audio aus Text mithilfe von HeyGens Starfish-TTS-Engine.

Seite kopierenSeite kopieren

Erzeugt Sprach-Audio aus Text mithilfe von HeyGens Starfish-TTS-Engine. Dieser Node enthält HeyGens beliebteste Stimmen in 17 Sprachen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Text`| Text, der synthetisiert werden soll (bis zu 5000 Zeichen). Die erzeugte Sprachausgabe muss mindestens 1 Sekunde lang sein.| STRING| Ja| 1 bis 5000 Zeichen  
`Stimme`| Zu verwendende Stimme (ausgewählt aus HeyGens beliebtesten Starfish-kompatiblen Stimmen).| STRING| Ja| Mehrere Optionen verfügbar  
`custom_voice_id`| Optionale HeyGen-Stimmen-ID. Wenn festgelegt, überschreibt sie die oben ausgewählte Stimme. Die Stimme muss die Starfish-Engine unterstützen (Standard: leer).| STRING| Nein| Jede gültige HeyGen-Stimmen-ID  
`Geschwindigkeit`| Geschwindigkeitsmultiplikator für die Sprachausgabe (Standard: 1.0).| FLOAT| Nein| 0.5 bis 2.0 (Schritt: 0.05)  
`ssml`| Text als SSML-Markup behandeln (für Pausen, Betonung und Aussprachesteuerung) (Standard: False).| BOOLEAN| Nein| True / False  
`Seed`| Wird nicht an HeyGen gesendet; ändern Sie ihn, um eine erneute Ausführung zu erzwingen (Standard: 42).| INT| Nein| 0 bis 2147483647  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`AUDIO`| Das aus dem eingegebenen Text erzeugte synthetisierte Sprach-Audio.| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HeyGenTextToSpeechNode/de.md)

* * *

**Source fingerprint (SHA-256):** `82300626657db8ab16e96ae96b7dfe3291b77bf75efec35971dc772e5123cce7`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/HeyGenTextToSpeechNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/HeyGenTextToSpeechNode)

[Fish Audio Stimmenauswahl](https://docs.comfy.org/de/built-in-nodes/FishAudioVoiceSelector)[Sonilo Text zu Musik](https://docs.comfy.org/de/built-in-nodes/SoniloTextToMusic)
