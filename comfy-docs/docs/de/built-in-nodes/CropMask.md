---
url: https://docs.comfy.org/de/built-in-nodes/CropMask/
title: Maske zuschneiden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:12.980106+00:00
---

# Maske zuschneiden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CropMask/

Mask

# Maske zuschneiden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der CropMask-Node dient zum Zuschneiden eines angegebenen Bereichs aus einer gegebenen Maske.

Seite kopierenSeite kopieren

Der CropMask-Node dient zum Zuschneiden eines angegebenen Bereichs aus einer gegebenen Maske. Er ermöglicht es Benutzern, den gewünschten Bereich durch Angabe von Koordinaten und Abmessungen zu definieren und so einen Teil der Maske für die weitere Verarbeitung oder Analyse zu extrahieren.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Maske`| Die Maskeingabe stellt das zuzuschneidende Maskenbild dar. Sie ist erforderlich, um den zu extrahierenden Bereich anhand der angegebenen Koordinaten und Abmessungen festzulegen.| MASK  
`x`| Die x-Koordinate gibt den Startpunkt auf der horizontalen Achse an, an dem das Zuschneiden beginnen soll.| INT  
`y`| Die y-Koordinate bestimmt den Startpunkt auf der vertikalen Achse für den Zuschneidevorgang.| INT  
`Breite`| Die Breite definiert die horizontale Ausdehnung des Zuschneidebereichs ab dem Startpunkt.| INT  
`Höhe`| Die Höhe gibt die vertikale Ausdehnung des Zuschneidebereichs ab dem Startpunkt an.| INT  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`mask`| Die Ausgabe ist eine zugeschnittene Maske, also ein Teil der ursprünglichen Maske, der durch die angegebenen Koordinaten und Abmessungen definiert ist.| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CropMask/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CropMask.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CropMask)

[Masken bündeln](https://docs.comfy.org/de/built-in-nodes/BatchMasksNode)[Maske weichzeichnen](https://docs.comfy.org/de/built-in-nodes/FeatherMask)
