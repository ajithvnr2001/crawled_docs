---
url: https://docs.comfy.org/de/built-in-nodes/SAM3_TrackPreview/
title: SAM3-Tracking-Vorschau - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:06.560046+00:00
---

# SAM3-Tracking-Vorschau - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SAM3_TrackPreview/

Detection

# SAM3-Tracking-Vorschau - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erstellt eine Videovorschau verfolgter Objekte

Seite kopierenSeite kopieren

## Übersicht

Dieser Node erstellt eine Videovorschau verfolgter Objekte, wobei jedes verfolgte Objekt mit einer eigenen Farbüberlagerung und einer Nummernbeschriftung gezeichnet wird. Er gibt keine Bild- oder Video-Tensoren aus – stattdessen speichert er das resultierende Vorschauvideo direkt in einer temporären Datei.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`track_data`| Die Tracking-Daten, die gepackte Masken und Objektinformationen von einem SAM3-Tracking-Node enthalten.| TRACK_DATA| Ja| -  
`images`| Optionale Eingabebilder, die als Hintergrund für die Vorschau verwendet werden. Wenn nicht angegeben, wird ein schwarzer Hintergrund verwendet.| IMAGE| Nein| -  
`opacity`| Die Deckkraft der Farbüberlagerung, die auf verfolgte Objekte angewendet wird (Standard: 0.5).| FLOAT| Nein| 0.0 bis 1.0 (Schritt: 0.05)  
`fps`| Die Bildrate des Ausgabevideos (Standard: 24.0).| FLOAT| Nein| 1.0 bis 120.0 (Schritt: 1.0)  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`ui`| Ein UI-Element, das das generierte Vorschauvideo anzeigt. Es werden keine Tensordaten zurückgegeben.| PREVIEW_VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SAM3_TrackPreview/de.md)

* * *

**Source fingerprint (SHA-256):** `76389f354c8acdf249137d966765069d530034a0f8eeb39d769bde3c0f7a1bd0`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SAM3_TrackPreview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SAM3_TrackPreview)

[SAM3 Erkennung](https://docs.comfy.org/de/built-in-nodes/SAM3_Detect)[SAM3-Tracking zu Maske](https://docs.comfy.org/de/built-in-nodes/SAM3_TrackToMask)
