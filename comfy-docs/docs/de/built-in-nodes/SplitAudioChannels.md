---
url: https://docs.comfy.org/de/built-in-nodes/SplitAudioChannels/
title: Audiokan\u00e4le aufteilen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:14.107684+00:00
---

# Audiokanäle aufteilen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SplitAudioChannels/

Audio

# Audiokanäle aufteilen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node SplitAudioChannels trennt Stereo-Audio in einzelne linke und rechte Kanäle.

Seite kopierenSeite kopieren

Der Node SplitAudioChannels trennt Stereo-Audio in einzelne linke und rechte Kanäle. Er nimmt einen Stereo-Audio-Eingang mit zwei Kanälen entgegen und gibt zwei separate Audio-Streams aus, einen für den linken Kanal und einen für den rechten Kanal.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`audio`| Der Stereo-Audio-Eingang, der in Kanäle aufgeteilt werden soll| AUDIO| Ja| -  
  
**Hinweis:** Das Eingabe-Audio muss genau zwei Kanäle (Stereo) haben. Der Node löst einen Fehler aus, wenn das Eingabe-Audio nur einen Kanal hat.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`left`| Das separierte Audio des linken Kanals| AUDIO  
`right`| Das separierte Audio des rechten Kanals| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplitAudioChannels/de.md)

* * *

**Source fingerprint (SHA-256):** `c6e6ecb219e0cb47b003ec9c28fdc060ef83bf1c8bd77d9fb29a088d55a9ab3f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SplitAudioChannels.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SplitAudioChannels)

[Audio speichern (Opus) (VERALTET)](https://docs.comfy.org/de/built-in-nodes/SaveAudioOpus)[Audiodauer kürzen](https://docs.comfy.org/de/built-in-nodes/TrimAudioDuration)
