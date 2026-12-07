---
url: https://docs.comfy.org/de/built-in-nodes/ModelMergeAdd/
title: ModelMergeAdd - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:51.156724+00:00
---

# ModelMergeAdd - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ModelMergeAdd/

Merging

# ModelMergeAdd - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ModelMergeAdd ist dafür ausgelegt, zwei Modelle zusammenzuführen, indem Schlüssel-Patches von einem Modell zu einem anderen hinzugefügt werden.

Seite kopierenSeite kopieren

Der Node ModelMergeAdd ist dafür ausgelegt, zwei Modelle zusammenzuführen, indem Schlüssel-Patches von einem Modell zu einem anderen hinzugefügt werden. Dieser Prozess umfasst das Klonen des ersten Modells und anschließend das Anwenden von Patches aus dem zweiten Modell, wodurch Merkmale oder Verhaltensweisen beider Modelle kombiniert werden können.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model1`| Das erste Modell, das geklont wird und zu dem Patches aus dem zweiten Modell hinzugefügt werden. Es dient als Basismodell für den Zusammenführungsprozess.| `MODEL`  
`model2`| Das zweite Modell, aus dem Schlüssel-Patches extrahiert und zum ersten Modell hinzugefügt werden. Es trägt zusätzliche Merkmale oder Verhaltensweisen zum zusammengeführten Modell bei.| `MODEL`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model`| Das Ergebnis der Zusammenführung zweier Modelle durch Hinzufügen von Schlüssel-Patches aus dem zweiten Modell zum ersten. Dieses zusammengeführte Modell kombiniert Merkmale oder Verhaltensweisen beider Modelle.| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelMergeAdd/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ModelMergeAdd.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ModelMergeAdd)

[ImageOnlyCheckpointSave](https://docs.comfy.org/de/built-in-nodes/ImageOnlyCheckpointSave)[ModelMergeBlocks](https://docs.comfy.org/de/built-in-nodes/ModelMergeBlocks)
