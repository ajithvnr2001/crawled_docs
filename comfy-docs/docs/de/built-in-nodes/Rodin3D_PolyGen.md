---
url: https://docs.comfy.org/de/built-in-nodes/Rodin3D_PolyGen/
title: Rodin 3D Smart Low-Poly - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:18.872151+00:00
---

# Rodin 3D Smart Low-Poly - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Rodin3D_PolyGen/

Rodin

# Rodin 3D Smart Low-Poly - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Rodin 3D Smart Low-Poly erstellt mithilfe der Rodin API ein sauberes Low-Poly-Modell aus Bildern, einem Text-Prompt

Seite kopierenSeite kopieren

Der Node Rodin 3D Smart Low-Poly erstellt mithilfe der Rodin API ein sauberes Low-Poly-Modell aus Bildern, einem Text-Prompt, einer Rodin-Aufgabe oder einem vorhandenen 3D-Modell. Sie wählen die Anzahl der Flächen und den Mesh-Modus; das Ergebnis kann im selben Aufruf texturiert werden.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Quelle`| Woraus das Low-Poly-Modell erstellt wird.| DYNAMIC_COMBO| Ja| `"images"`  
`"text"`  
`"Rodin task"`  
`"3D model"`  
`seed`| Wird nicht an Rodin gesendet. Ändern Sie ihn, um mit denselben Eingaben erneut auszuführen (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
Jede Quelloption zeigt ihre eigenen Quelleingaben sowie die unten aufgeführten Low-Poly-Einstellungen für diese Quelle.

### images Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`images`| 1–5 Ansichten desselben Objekts. Erweiterbarer Slot: Verbinden Sie Bilder mit `image_1` bis `image_5`.| AUTOGROW| Ja| 1 bis 5 Bilder  
`face_count`| Ungefähre Anzahl der Dreiecke; ein Quad zählt als zwei. NGon liefert in der Regel weniger (Standard: 4000).| INT| Ja| 200 bis 10000  
`mesh_mode`| glb- und stl-Dateien speichern immer Dreiecke; verwenden Sie fbx oder obj, um Quads und N-Gons zu erhalten (Standard: `"Quad"`).| COMBO| Ja| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj und stl werden ohne Texturen geliefert (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None gibt nur die Geometrie zurück und ignoriert die Textureinstellungen (Standard: `"PBR"`).| COMBO| Ja| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Detaillierungsgrad der Textur (Standard: `"medium"`).| COMBO| Ja| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Texturgröße: 2K bei Basic und 4K bei High, bzw. 6K und 12K bei texture_mode extreme-high (Standard: `"Basic"`).| COMBO| Ja| `"Basic"`  
`"High"`  
`uhd_texture`| Schärft feine Texturdetails und verdoppelt die Größe der Basisfarbtextur, außer bei texture_mode extreme-high. Deaktivieren Sie die Option, wenn das Ergebnis Artefakte aufweist (Standard: False).| BOOLEAN| Ja| False  
True  
  
### text Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`prompt`| Textbeschreibung des Modells (Standard: leer).| STRING| Ja| 1 bis 1024 Zeichen  
`face_count`| Ungefähre Anzahl der Dreiecke; ein Quad zählt als zwei. NGon liefert in der Regel weniger (Standard: 4000).| INT| Ja| 200 bis 10000  
`mesh_mode`| glb- und stl-Dateien speichern immer Dreiecke; verwenden Sie fbx oder obj, um Quads und N-Gons zu erhalten (Standard: `"Quad"`).| COMBO| Ja| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj und stl werden ohne Texturen geliefert (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None gibt nur die Geometrie zurück und ignoriert die Textureinstellungen (Standard: `"PBR"`).| COMBO| Ja| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Detaillierungsgrad der Textur (Standard: `"medium"`).| COMBO| Ja| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Texturgröße: 2K bei Basic und 4K bei High, bzw. 6K und 12K bei texture_mode extreme-high (Standard: `"Basic"`).| COMBO| Ja| `"Basic"`  
`"High"`  
`uhd_texture`| Schärft feine Texturdetails und verdoppelt die Größe der Basisfarbtextur, außer bei texture_mode extreme-high. Deaktivieren Sie die Option, wenn das Ergebnis Artefakte aufweist (Standard: False).| BOOLEAN| Ja| False  
True  
  
### Rodin task Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`rodin_task_id`| Task-ID aus einem Rodin Gen-2.5-Node. Die Texturen werden aus den Bildern oder dem Prompt dieser Aufgabe neu erstellt.| RODIN_TASK_ID, STRING| Ja| N/A  
`face_count`| Ungefähre Anzahl der Dreiecke; ein Quad zählt als zwei. NGon liefert in der Regel weniger (Standard: 4000).| INT| Ja| 200 bis 10000  
`mesh_mode`| glb- und stl-Dateien speichern immer Dreiecke; verwenden Sie fbx oder obj, um Quads und N-Gons zu erhalten (Standard: `"Quad"`).| COMBO| Ja| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj und stl werden ohne Texturen geliefert (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None gibt nur die Geometrie zurück und ignoriert die Textureinstellungen (Standard: `"PBR"`).| COMBO| Ja| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Detaillierungsgrad der Textur (Standard: `"medium"`).| COMBO| Ja| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Texturgröße: 2K bei Basic und 4K bei High, bzw. 6K und 12K bei texture_mode extreme-high (Standard: `"Basic"`).| COMBO| Ja| `"Basic"`  
`"High"`  
`uhd_texture`| Schärft feine Texturdetails und verdoppelt die Größe der Basisfarbtextur, außer bei texture_mode extreme-high. Deaktivieren Sie die Option, wenn das Ergebnis Artefakte aufweist (Standard: False).| BOOLEAN| Ja| False  
True  
  
### 3D model Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model_3d`| Eine GLB-, FBX-, OBJ-, STL- oder USDZ-Datei; +Y nach oben, bei STL +Z nach oben.| FILE3DGLB, FILE3DFBX, FILE3DOBJ, FILE3DSTL, FILE3DUSDZ, FILE3DANY| Ja| N/A  
`face_count`| Ungefähre Anzahl der Dreiecke; ein Quad zählt als zwei. NGon liefert in der Regel weniger (Standard: 4000).| INT| Ja| 200 bis 10000  
`mesh_mode`| glb- und stl-Dateien speichern immer Dreiecke; verwenden Sie fbx oder obj, um Quads und N-Gons zu erhalten (Standard: `"Quad"`).| COMBO| Ja| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj und stl werden ohne Texturen geliefert (Standard: `"glb"`).| COMBO| Ja| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`transfer_texture`| Übernimmt die eigenen Texturen des Modells auf das Low-Poly-Mesh. Ein mit material Shaded erstelltes Modell wird schwarz; verwenden Sie dafür die Option source Rodin task (Standard: True).| BOOLEAN| Ja| False  
True  
`resolution`| Texturgröße: 2K bei Basic, 4K bei High (Standard: `"Basic"`).| COMBO| Ja| `"Basic"`  
`"High"`  
  
**Hinweis:** Die Option images akzeptiert höchstens 5 Bilder; ein gebatchtes Bild zählt einmal pro Frame. Der Text-Prompt muss 1 bis 1024 Zeichen lang sein. `uhd_texture` ist eine erweiterte Eingabe.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model_file`| Das generierte Low-Poly-3D-Modell im ausgewählten Dateiformat.| FILE3DANY  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_PolyGen/de.md)

* * *

**Source fingerprint (SHA-256):** `0b1e11a35fc2ba7cb390d9280c362ad54b2761ae4e51cab782544e76a7c1e9f0`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Rodin3D_PolyGen.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Rodin3D_PolyGen)

[Rodin 3D Gen-2.5 – Text zu 3D](https://docs.comfy.org/de/built-in-nodes/Rodin3D_Gen25_Text)[Rodin 3D-Generierung – Reguläre Generierung](https://docs.comfy.org/de/built-in-nodes/Rodin3D_Regular)
