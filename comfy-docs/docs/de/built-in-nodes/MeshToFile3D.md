---
url: https://docs.comfy.org/de/built-in-nodes/MeshToFile3D/
title: 3D-Datei erstellen (aus Mesh) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:47.098820+00:00
---

# 3D-Datei erstellen (aus Mesh) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MeshToFile3D/

3d

# 3D-Datei erstellen (aus Mesh) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node serialisiert ein Mesh in ein GLB-Dateiobjekt, das an Save 3D- oder Preview 3D-Nodes übergeben werden kann.

Seite kopierenSeite kopieren

Dieser Node serialisiert ein Mesh in ein GLB-Dateiobjekt, das an Save 3D- oder Preview 3D-Nodes übergeben werden kann. Es führt alle Mesh-Daten mit, einschließlich UVs, Farben, Normalen, Textur, Normal-/Occlusion-/Emissive-Maps und Materialeinstellungen. Es wird nur das erste Element eines Batches mit mehreren Elementen verwendet.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`mesh`| Das Mesh, das in eine GLB-Datei konvertiert werden soll, einschließlich UVs, Farben, Normalen, Textur, Normal-/Occlusion-/Emissive-Maps und Material. Es wird nur ein Element pro Batch unterstützt; wenn ein Batch mehrere Elemente enthält, wird das erste verwendet.| MESH| Ja| Einzelnes Mesh  
  
Hinweis: Der Node unterstützt nur ein Element pro Batch. Wenn das eingegebene Mesh mehr als ein Element in seinem Batch enthält, wird eine Warnung protokolliert und das erste Element verwendet. Das Mesh muss mindestens einen Vertex und eine Fläche enthalten; ein leeres Mesh führt zu einem Fehler.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model_3d`| Ein GLB-(glTF-Binary-)Dateiobjekt, das das serialisierte Mesh enthält und bereit ist, von anderen 3D-Nodes gespeichert oder in der Vorschau angezeigt zu werden.| FILE3D  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshToFile3D/de.md)

* * *

**Source fingerprint (SHA-256):** `f004c2907c0df2e0127e49b4767d1624bf89c72665fc7028347a0b8a63a5772e`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MeshToFile3D.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MeshToFile3D)

[3D laden (Erweitert)](https://docs.comfy.org/de/built-in-nodes/Load3DAdvanced)[3D & Animation Vorschau (VERALTET)](https://docs.comfy.org/de/built-in-nodes/Preview3D)
