---
url: https://docs.comfy.org/de/built-in-nodes/ConditioningSetArea/
title: Konditionierung (Bereich festlegen) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:09.104071+00:00
---

# Konditionierung (Bereich festlegen) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ConditioningSetArea/

Transform

# Konditionierung (Bereich festlegen) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node dient dazu, die Konditionierungsinformationen zu ändern, indem bestimmte Bereiche innerhalb des Konditionierungskontexts festgelegt werden.

Seite kopierenSeite kopieren

Dieser Node dient dazu, die Konditionierungsinformationen zu ändern, indem bestimmte Bereiche innerhalb des Konditionierungskontexts festgelegt werden. Er ermöglicht die präzise räumliche Manipulation von Konditionierungselementen, wodurch gezielte Anpassungen und Verbesserungen basierend auf angegebenen Dimensionen und Stärke möglich sind.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Die zu ändernden Konditionierungsdaten. Sie dienen als Basis für die Anwendung räumlicher Anpassungen.| CONDITIONING  
`Breite`| Gibt die Breite des festzulegenden Bereichs innerhalb des Konditionierungskontexts an und beeinflusst den horizontalen Umfang der Anpassung.| `INT`  
`Höhe`| Bestimmt die Höhe des festzulegenden Bereichs und wirkt sich auf die vertikale Ausdehnung der Konditionierungsänderung aus.| `INT`  
`x`| Der horizontale Startpunkt des festzulegenden Bereichs, der die Anpassung innerhalb des Konditionierungskontexts positioniert.| `INT`  
`y`| Der vertikale Startpunkt für die Bereichsanpassung, der ihre Position innerhalb des Konditionierungskontexts festlegt.| `INT`  
`Stärke`| Definiert die Intensität der Konditionierungsänderung innerhalb des angegebenen Bereichs und ermöglicht eine fein abgestufte Steuerung der Auswirkung der Anpassung.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Die geänderten Konditionierungsdaten, die die angegebenen Bereichseinstellungen und Anpassungen widerspiegeln.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningSetArea/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ConditioningSetArea.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ConditioningSetArea)

[Konditionierung (Multiplizieren)](https://docs.comfy.org/de/built-in-nodes/ConditioningMultiply)[Konditionierung (Bereich mit Prozentsatz festlegen)](https://docs.comfy.org/de/built-in-nodes/ConditioningSetAreaPercentage)
