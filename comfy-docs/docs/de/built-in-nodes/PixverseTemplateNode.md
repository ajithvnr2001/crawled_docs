---
url: https://docs.comfy.org/de/built-in-nodes/PixverseTemplateNode/
title: PixVerse-Vorlage - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:59.184437+00:00
---

# PixVerse-Vorlage - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/PixverseTemplateNode/

Pixverse

# PixVerse-Vorlage - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node PixVerse Template ermöglicht die Auswahl aus verfügbaren Vorlagen für die PixVerse-Videogenerierung.

Seite kopierenSeite kopieren

Der Node PixVerse Template ermöglicht die Auswahl aus verfügbaren Vorlagen für die PixVerse-Videogenerierung. Er wandelt den ausgewählten Vorlagennamen in die entsprechende Vorlagen-ID um, die die PixVerse-API für die Videoerstellung benötigt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`template`| Die Vorlage, die für die PixVerse-Videogenerierung verwendet werden soll. Die verfügbaren Optionen entsprechen den vordefinierten Vorlagen im PixVerse-System.| STRING| Ja| Mehrere Optionen verfügbar  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`pixverse_template`| Die Vorlagen-ID, die dem ausgewählten Vorlagennamen entspricht und von anderen PixVerse-Nodes für die Videogenerierung verwendet werden kann.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PixverseTemplateNode/de.md)

* * *

**Source fingerprint (SHA-256):** `618f9203127c55e8b65802fe3711c6d7c7dc6b631e9050f9685419c1b23bc138`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/PixverseTemplateNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/PixverseTemplateNode)

[PixVerse Image to Video](https://docs.comfy.org/de/built-in-nodes/PixverseImageToVideoNode)[PixVerse Text zu Video](https://docs.comfy.org/de/built-in-nodes/PixverseTextToVideoNode)
