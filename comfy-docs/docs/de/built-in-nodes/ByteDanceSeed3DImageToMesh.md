---
url: https://docs.comfy.org/de/built-in-nodes/ByteDanceSeed3DImageToMesh/
title: ByteDance Seed3D 3.0: Bild(er) zu Mesh - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:30.682041+00:00
---

# ByteDance Seed3D 3.0: Bild(er) zu Mesh - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ByteDanceSeed3DImageToMesh/

3d

# ByteDance Seed3D 3.0: Bild(er) zu Mesh - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Verwandeln Sie Fotos eines Objekts mit ByteDance Seed3D 3.0 in ein untexturiertes 3D-Mesh, für den 3D-Druck oder als Basismodell.

Seite kopierenSeite kopieren

Verwandeln Sie Fotos eines Objekts mit ByteDance Seed3D 3.0 in ein untexturiertes 3D-Mesh, für den 3D-Druck oder als Basismodell. Die Vorderansicht ist erforderlich; eine Rückansicht legt die Seite fest, die die Vorderansicht nicht zeigen kann.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image_front`| Vorderansicht des Objekts. Erforderlich.| IMAGE| Ja| —  
`image_back`| Optionale Rückansicht des Objekts. Eine Rückansicht legt die Seite fest, die die Vorderansicht nicht zeigen kann.| IMAGE| Nein| —  
`image_left`| Optionale linke Ansicht des Objekts.| IMAGE| Nein| —  
`image_right`| Optionale rechte Ansicht des Objekts.| IMAGE| Nein| —  
`image_top`| Optionale Draufsicht des Objekts.| IMAGE| Nein| —  
`image_bottom`| Optionale Untersicht des Objekts.| IMAGE| Nein| —  
`geometry_quality`| Mesh-Detailgrad. Feine Oberflächenreliefs beginnen bei `high`; `low`\- und `medium`-Modelle sind etwa 2 Einheiten breit, `high` und höher etwa 1. Durch Auswahl einer Stufe werden `face_count` und für `high` und höher auch `geometry_detail` eingeblendet. (Standard: `"low"`)| DYNAMIC_COMBO| Ja| `"low"`  
`"medium"`  
`"high"`  
`"xhigh"`  
`"ultra"`  
`file_format`| Ausgabe-Mesh-Format. `glb` liefert ein GLB-Mesh; `stl` und `3mf` liefern eine druckfertige Datei, skaliert auf `size_mm`. (Standard: `"glb"`)| DYNAMIC_COMBO| Ja| `"glb"`  
`"stl"`  
`"3mf"`  
`seed`| Der Seed bestimmt, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. (Standard: 42)| INT| Ja| 0 bis 2147483647  
  
### Eingaben zur Geometriequalität

Diese Eingaben erscheinen unterhalb von `geometry_quality`; `geometry_detail` wird nur für `high`, `xhigh` und `ultra` angezeigt.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`face_count`| Anzahl der zu erzeugenden Flächen. Die Grenzen hängen von `geometry_quality` ab: low 10.000 bis 500.000 (Standard 300.000), medium 30.000 bis 1.000.000 (Standard 500.000), high 30.000 bis 2.000.000 (Standard 1.500.000), xhigh 1.500.000 bis 2.500.000 (Standard 2.000.000), ultra 2.000.000 bis 3.500.000 (Standard 2.500.000). Schrittweite 1000.| INT| Ja| Hängt von `geometry_quality` ab  
`geometry_detail`| `micro` behält feine Oberflächendetails bei; `smooth` bevorzugt glattere Oberflächen. (Standard: `"micro"`)| COMBO| Ja| `"micro"`  
`"smooth"`  
  
### Eingaben zum Dateiformat

Diese Eingaben erscheinen, wenn `file_format` auf `stl` oder `3mf` gesetzt ist.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`size_mm`| Länge der längsten Seite des Modells in Millimetern. (Standard: 100)| INT| Ja| 1 bis 1000  
  
**Hinweis:** Jedes Bild wird vor dem Hochladen mit Weiß auf ein Seitenverhältnis von höchstens 2,5:1 aufgefüllt und hochskaliert, wenn seine kurze Seite unter 300 Pixeln liegt. Bei einem Bildstapel zählt nur das erste Bild.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`model_3d`| Das generierte 3D-Mesh im ausgewählten Dateiformat.| FILE3DANY  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDanceSeed3DImageToMesh/de.md)

* * *

**Source fingerprint (SHA-256):** `a712e922acbb26b117e690864d947995ad7a4e9750194223d77591a1917fb4c1`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ByteDanceSeed3DImageToMesh.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ByteDanceSeed3DImageToMesh)

[Hy3D 3.6: Text zu Modell](https://docs.comfy.org/de/built-in-nodes/TencentHunyuan3D36TextToModelNode)[ByteDance Seed3D 3.0: Bild(er) zu Modell](https://docs.comfy.org/de/built-in-nodes/ByteDanceSeed3DImageToModel)
