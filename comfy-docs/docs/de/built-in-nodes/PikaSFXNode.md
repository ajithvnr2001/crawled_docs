---
url: https://docs.comfy.org/de/built-in-nodes/PikaSFXNode/
title: Pika SFX - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:57.501087+00:00
---

# Pika SFX - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/PikaSFXNode/

Audio

# Pika SFX - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erzeugt mit Pika einen Soundeffekt aus einer Textbeschreibung.

Seite kopierenSeite kopieren

Dieser Node erzeugt mit Pika einen Soundeffekt aus einer Textbeschreibung. Beschreiben Sie den Soundeffekt und wie lange er dauern soll, und der Node gibt einen Audioclip zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Prompt`| Welcher Soundeffekt erzeugt werden soll. Darf nicht leer sein. Standard: "" (leere Zeichenkette).| STRING| Ja| 1 bis 4000 Zeichen  
`Dauer`| Länge des Soundeffekts in Sekunden. Standard: 5.0.| FLOAT| Ja| 1.0 bis 20.0 (Schritt: 0.1)  
`Seed`| Seed für das Sampling. Standard: 42.| INT| Ja| 0 bis 2147483647  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`AUDIO`| Der erzeugte Soundeffekt.| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PikaSFXNode/de.md)

* * *

**Source fingerprint (SHA-256):** `a1dcd374d158009aceae2aecd87ed08f8105bff7db75160a99e8624be9459dfa`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/PikaSFXNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/PikaSFXNode)

[Pika Music](https://docs.comfy.org/de/built-in-nodes/PikaMusicNode)[Sonilo Music 1.5](https://docs.comfy.org/de/built-in-nodes/SoniloMusic15)
