---
url: https://docs.comfy.org/de/built-in-nodes/LoadImageMask/
title: Bild laden (als mask) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:40.846991+00:00
---

# Bild laden (als mask) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LoadImageMask/

Bild

# Bild laden (als mask) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der LoadImageMask-Node dient zum Laden von Bildern und den zugehörigen Masken von einem angegebenen Pfad.

Seite kopierenSeite kopieren

Der LoadImageMask-Node dient zum Laden von Bildern und den zugehörigen Masken von einem angegebenen Pfad. Er verarbeitet sie, um die Kompatibilität mit weiteren Bildbearbeitungs- oder Analyseaufgaben sicherzustellen. Der Schwerpunkt liegt auf der Handhabung verschiedener Bildformate und Bedingungen, wie z. B. dem Vorhandensein eines Alphakanals für Masken, und er bereitet die Bilder und Masken für die nachgelagerte Verarbeitung vor, indem er sie in ein standardisiertes Format konvertiert.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Bild`| Der Parameter `image` gibt die zu ladende und zu verarbeitende Bilddatei an. Er ist entscheidend für die Ausgabe, da er das Quellbild für die Maskenextraktion und Formatkonvertierung bereitstellt.| COMBO[STRING]  
`Kanal`| Der Parameter `channel` gibt den Farbkanal des Bildes an, der zur Erzeugung der Maske verwendet wird. Dies ermöglicht Flexibilität bei der Maskenerstellung basierend auf verschiedenen Farbkanälen und erhöht den Nutzen des Nodes in verschiedenen Bildverarbeitungsszenarien.| COMBO[STRING]  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`mask`| Dieser Node gibt die aus dem angegebenen Bild und Kanal erzeugte Maske aus, aufbereitet in einem standardisierten Format, das für die weitere Verarbeitung in Bildbearbeitungsaufgaben geeignet ist.| `MASK`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadImageMask/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LoadImageMask.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LoadImageMask)

[Bild laden (aus Ordner)](https://docs.comfy.org/de/built-in-nodes/LoadImageDataSetFromFolder)[Bild laden (aus Ausgaben)](https://docs.comfy.org/de/built-in-nodes/LoadImageOutput)
