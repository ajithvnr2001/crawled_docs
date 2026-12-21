---
url: https://docs.comfy.org/de/built-in-nodes/Hi3DTextureModelMultiViewNode/
title: Hi3D: Modell texturieren (Mehransicht) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:26.983145+00:00
---

# Hi3D: Modell texturieren (Mehransicht) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Hi3DTextureModelMultiViewNode/

3d

# Hi3D: Modell texturieren (Mehransicht) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Bemalt ein vorhandenes GLB-Modell mit Hi3D anhand einer Vorderansicht sowie optionaler Rück-, Links- und Rechtsansichten.

Seite kopierenSeite kopieren

Bemalt ein vorhandenes GLB-Modell mit Hi3D anhand einer Vorderansicht sowie optionaler Rück-, Links- und Rechtsansichten. Die Geometrie bleibt erhalten; die Ansichten dienen nur als Vorlage für die Textur.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model_3d`| Beliebiges GLB-Modell, texturiert oder nicht. Die Geometrie bleibt erhalten.| FILE3D| Ja| GLB  
`Vorderansicht`| Vorderansicht des Modells, die die neuen Farben liefert. Erforderlich.| IMAGE| Ja| Einzelbild  
`Rückansicht`| Optionale Rückansicht des Modells.| IMAGE| Nein| Einzelbild  
`Linke Ansicht`| Optionale Ansicht der linken Seite des Modells.| IMAGE| Nein| Einzelbild  
`Rechte Ansicht`| Optionale Ansicht der rechten Seite des Modells.| IMAGE| Nein| Einzelbild  
`pbr`| Fügt eine Metallic-Roughness-Map hinzu (Standard: True).| BOOLEAN| Ja| True oder False  
`seed`| Seed, der steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
**Hinweis:** Die Eingabe muss eine GLB-Datei sein. Der Node prüft das Format vor dem Upload und lehnt alles andere ab. Nur `front` ist erforderlich; verbinden Sie eine beliebige Kombination aus `back`, `left` und `right`.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`GLB`| Das neu bemalte Modell im GLB-Format.| FILE3DGLB  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DTextureModelMultiViewNode/de.md)

* * *

**Source fingerprint (SHA-256):** `6de4c671c100724b5c7a46483f559133adef1543045c37bff7d83f607ad8fb47`

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Hi3DTextureModelMultiViewNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Hi3DTextureModelMultiViewNode)

[Hi3D: Modell teilen](https://docs.comfy.org/de/built-in-nodes/Hi3DSplitModelNode)[Hi3D: Modell texturieren](https://docs.comfy.org/de/built-in-nodes/Hi3DTextureModelNode)
