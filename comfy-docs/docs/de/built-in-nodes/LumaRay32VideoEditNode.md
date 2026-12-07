---
url: https://docs.comfy.org/de/built-in-nodes/LumaRay32VideoEditNode/
title: Luma Ray 3.2 Videobearbeitung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:44.510896+00:00
---

# Luma Ray 3.2 Videobearbeitung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LumaRay32VideoEditNode/

Luma

# Luma Ray 3.2 Videobearbeitung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node rendert ein vorhandenes Video mit einem neuen Prompt unter Verwendung von Luma Ray 3.2 neu, sodass Sie Elemente umstylen, neu beleuchten

Seite kopierenSeite kopieren

## Übersicht

Dieser Node rendert ein vorhandenes Video mit einem neuen Prompt unter Verwendung von Luma Ray 3.2 neu, sodass Sie Elemente umstylen, neu beleuchten, hinzufügen oder entfernen können, während die ursprüngliche Bewegung erhalten bleibt. Das Quellvideo kann bis zu 18 Sekunden lang sein, und das bearbeitete Video behält die ursprüngliche Länge der Quelle bei.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Video`| Quellvideo zum Bearbeiten. Bis zu 18 Sekunden.| VIDEO| Ja| -  
`Prompt`| Beschreibt die gewünschte Bearbeitung.| STRING| Ja| -  
`Auflösung`| Die Ausgabeauflösung für das bearbeitete Video. (Standard: “720p”)| COMBO| Ja| `"360p"`  
`"540p"`  
`"720p"`  
`"1080p"`  
`Stärke`| Wie stark die Quelle bewahrt werden soll, anstatt sie neu zu interpretieren. “auto” lässt Ray 3.2 wählen; adhere_* bewahrt am meisten, flex_* ist ausgewogen, reimagine_* ändert am meisten. (Standard: “auto”)| COMBO| Ja| `"auto"`  
`"adhere_1"`  
`"adhere_2"`  
`"adhere_3"`  
`"flex_1"`  
`"flex_2"`  
`"flex_3"`  
`"reimagine_1"`  
`"reimagine_2"`  
`"reimagine_3"`  
`Seed`| Seed für Reproduzierbarkeit.| INT| Ja| -  
  
**Hinweis:** Der `prompt` muss zwischen 1 und 6000 Zeichen lang sein. Das Quellvideo darf eine Dauer von 18 Sekunden nicht überschreiten.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`VIDEO`| Die bearbeitete Videoausgabe.| VIDEO  
`generation_id`| Die eindeutige Kennung für die Generierungsanfrage.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaRay32VideoEditNode/de.md)

* * *

**Source fingerprint (SHA-256):** `936d9d7da3fdee9b0b468781fd470751db01f772f3c5c20582da7fb1ff85e6e6`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LumaRay32VideoEditNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LumaRay32VideoEditNode)

[Luma Ray 3.2 Text zu Video](https://docs.comfy.org/de/built-in-nodes/LumaRay32TextToVideoNode)[Luma Ray 3.2 Video neu einrahmen](https://docs.comfy.org/de/built-in-nodes/LumaRay32VideoReframeNode)
