---
url: https://docs.comfy.org/de/built-in-nodes/SeedNode/
title: Seed - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:11.231816+00:00
---

# Seed - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SeedNode/

Utilities

# Seed - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Seed-Node stellt einen Ganzzahlwert bereit, der als Seed verwendet werden kann

Seite kopierenSeite kopieren

Der Seed-Node stellt einen Ganzzahlwert bereit, der als Seed verwendet werden kann, um die Reproduzierbarkeit von Zufallsoperationen in anderen Nodes zu steuern. Durch die Bereitstellung eines konstanten Startwerts trägt er dazu bei, generierte Ergebnisse bei Bedarf wiederholbar zu halten.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`seed`| Der zu verwendende Seed-Wert. Die Option zur Steuerung nach dem Generieren bestimmt, ob der Wert fest bleibt oder sich nach jeder Generierung ändert; in diesem Node ist sie auf fixed gesetzt.| INT| Ja| 0 bis 9223372036854775807  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`seed`| Der generierte Seed-Wert.| INT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeedNode/de.md)

* * *

**Source fingerprint (SHA-256):** `19f9b22945bb152ff5066195067f1b6b4c006589f26c7533fad905044ac3b7fa`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SeedNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SeedNode)

[Auflösungsauswahl](https://docs.comfy.org/de/built-in-nodes/ResolutionSelector)[MarkdownNote](https://docs.comfy.org/de/built-in-nodes/MarkdownNote)
