---
url: https://docs.comfy.org/de/built-in-nodes/SoniloVideoToMusic/
title: Sonilo Video zu Musik - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:13.753613+00:00
---

# Sonilo Video zu Musik - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SoniloVideoToMusic/

Sonilo

# Sonilo Video zu Musik - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erzeugen Sie Musik aus einem Video mit dem KI-Modell von Sonilo.

Seite kopierenSeite kopieren

Erzeugen Sie Musik aus einem Video mit dem KI-Modell von Sonilo. Dieser Node analysiert den Inhalt eines Eingabevideos und erstellt ein dazu passendes Musikstück. Er verwendet einen externen KI-Dienst, um das Video zu verarbeiten und das Audio zu generieren.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Video`| Eingabevideo, aus dem Musik generiert werden soll. Maximale Dauer: 6 Minuten.| VIDEO| Ja| -  
`Prompt`| Optionaler Text-Prompt zur Steuerung der Musikgenerierung. Für beste Qualität leer lassen – das Modell analysiert dann den Videoinhalt vollständig. (Standard: leerer String)| STRING| Nein| -  
`Seed`| Seed für Reproduzierbarkeit. Wird derzeit vom Sonilo-Dienst ignoriert, aber zur Konsistenz des Graphen beibehalten. (Standard: 0)| INT| Nein| 0 bis 18446744073709551615  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`audio`| Die generierte Musik als Audiodatei.| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SoniloVideoToMusic/de.md)

* * *

**Source fingerprint (SHA-256):** `ed118d346add099f41a99635638ecb9aa4026b2210b17628c34cdad6bb919767`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SoniloVideoToMusic.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SoniloVideoToMusic)

[Sonilo Text zu Musik](https://docs.comfy.org/de/built-in-nodes/SoniloTextToMusic)[Breeze Text to Speech](https://docs.comfy.org/de/built-in-nodes/BreezeTextToSpeech)
