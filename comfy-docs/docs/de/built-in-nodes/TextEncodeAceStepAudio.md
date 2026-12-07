---
url: https://docs.comfy.org/de/built-in-nodes/TextEncodeAceStepAudio/
title: TextEncodeAceStepAudio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:16.835286+00:00
---

# TextEncodeAceStepAudio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/TextEncodeAceStepAudio/

Ace

# TextEncodeAceStepAudio - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node TextEncodeAceStepAudio verarbeitet Texteingaben für die Audio-Konditionierung

Seite kopierenSeite kopieren

Der Node TextEncodeAceStepAudio verarbeitet Texteingaben für die Audio-Konditionierung, indem er Tags und Lyrics zu Tokens kombiniert und diese anschließend mit einstellbarer Lyrics-Stärke kodiert. Er nimmt ein CLIP-Modell zusammen mit Textbeschreibungen und Lyrics entgegen, tokenisiert sie gemeinsam und erzeugt Konditionierungsdaten, die für Audio-Generierungsaufgaben geeignet sind. Der Node ermöglicht die Feinabstimmung des Einflusses der Lyrics über einen Stärkeparameter, der ihre Auswirkung auf die endgültige Ausgabe steuert.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip`| Das CLIP-Modell, das für Tokenisierung und Kodierung verwendet wird| CLIP| Ja| -  
`Tags`| Text-Tags oder Beschreibungen für die Audio-Konditionierung (unterstützt mehrzeilige Eingabe und dynamische Prompts)| STRING| Ja| -  
`Liedtext`| Lyrics-Text für die Audio-Konditionierung (unterstützt mehrzeilige Eingabe und dynamische Prompts)| STRING| Ja| -  
`Liedtextstärke`| Steuert die Stärke des Einflusses der Lyrics auf die Konditionierungsausgabe (Standard: 1.0, Schritt: 0.01)| FLOAT| Ja| 0.0 - 10.0  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`conditioning`| Die kodierten Konditionierungsdaten, die verarbeitete Text-Tokens mit angewendeter Lyrics-Stärke enthalten| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TextEncodeAceStepAudio/de.md)

* * *

**Source fingerprint (SHA-256):** `2226c9f25dd26bf454bcce2e298d6d261dace5a9bbed164a2fcf0e1204d7c3f4`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/TextEncodeAceStepAudio.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/TextEncodeAceStepAudio)

[ControlNet-Modell laden](https://docs.comfy.org/de/built-in-nodes/ControlNetLoader)[TextEncodeAceStepAudio1.5](https://docs.comfy.org/de/built-in-nodes/TextEncodeAceStepAudio1.5)
