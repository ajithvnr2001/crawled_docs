---
url: https://docs.comfy.org/de/tutorials/partner-nodes/rodin/polygen/
title: Rodin 3D Smart Low-Poly in ComfyUI: Low-Poly-Meshes mit 2.000 Dreiecken aus 5 Fotos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.862906+00:00
---

# Rodin 3D Smart Low-Poly in ComfyUI: Low-Poly-Meshes mit 2.000 Dreiecken aus 5 Fotos - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/rodin/polygen/

## Auf dieser Seite

Nach oben

  * Wofür Rodin 3D Smart Low-Poly sich eignet
  * Rodin 3D Smart Low-Poly Workflow
  * Wichtige Hinweise



Rodin

# Rodin 3D Smart Low-Poly in ComfyUI: Low-Poly-Meshes mit 2.000 Dreiecken aus 5 Fotos

Seite kopierenSeite kopieren

Mit Rodin 3D Smart Low-Poly erstellen Sie in ComfyUI ein Low-Poly-Mesh aus 1 bis 5 Fotos, einem Prompt oder Modell mit PBR-Texturen und Dreiecksbudget.

Seite kopierenSeite kopieren

Rodin 3D Smart Low-Poly baut ein detailliertes Objekt zu einem sauberen Low-Poly-Mesh um. Sie geben ein bis fünf Fotos, einen Text-Prompt, die Task-ID eines Rodin Gen-2.5-Laufs oder ein Modell ein, das Sie bereits besitzen, und erhalten eine GLB-, FBX-, OBJ- oder STL-Datei mit frischen Texturen. Das Dreiecksbudget ist eine Zahl, die Sie festlegen, sodass das Ergebnis innerhalb eines Echtzeit- oder Game-Engine-Limits bleibt, statt dem zu entsprechen, was der Remesher gewählt hat.

## Wofür Rodin 3D Smart Low-Poly sich eignet

  * **Vier Eingabewege** : ein bis fünf Fotos desselben Objekts, ein Text-Prompt, eine Rodin Gen-2.5 Task-ID oder eine GLB-, FBX-, OBJ-, STL- oder USDZ-Datei, die Sie bereitstellen
  * **Ein von Ihnen festgelegtes Dreiecksbudget** : `face_count` reicht von 200 bis 10.000 Dreiecken und ist standardmäßig 4.000; ein Quad zählt als zwei
  * **Drei Topologie-Stile** : `Quad` für gleichmäßige Schleifen, die sich gut verformen lassen, `Triangle` für das rohe triangulierte Mesh und `NGon` für flache Oberflächen aus weniger Flächen
  * **Frische Texturen** : `PBR`\- oder `Shaded`-Materialien mit fünf Texturbudgets von `extreme-low` bis `extreme-high`, mit 2K bei `Basic`-Auflösung und 4K bei `High`
  * **Die Originaltextur, sofern vorhanden** : mit `source` auf `3D model` überträgt `transfer_texture` die eigenen Maps des Modells, anstatt neue zu backen
  * **Formate, die die Topologie beibehalten** : `fbx` und `obj` behalten Quads und N-Gons, während `glb` und `stl` immer Dreiecke speichern. `obj` und `stl` kommen ohne Texturen aus



Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

  * Lokale Nutzer

  * Cloud-Nutzer




Stellen Sie sicher, dass Ihr ComfyUI aktualisiert ist.

  * [ComfyUI herunterladen](https://www.comfy.org/download)
  * [Aktualisierungsleitfaden](https://docs.comfy.org/de/installation/update_comfyui)

Die Workflows in dieser Anleitung finden Sie in den [Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template). Wenn Sie sie nicht in den Vorlagen finden, ist Ihr ComfyUI möglicherweise veraltet.Wenn beim Laden eines Workflows Nodes fehlen, kommen folgende Ursachen infrage:

  1. Sie verwenden nicht die neueste ComfyUI-Version (Nightly-Version)
  2. Einige Nodes konnten beim Start nicht importiert werden



  * [Cloud](https://cloud.comfy.org) wird nach der Veröffentlichung der stabilen ComfyUI-Version aktualisiert.

Wenn Sie also in diesem Dokument einen fehlenden Core-Node finden, kann das daran liegen, dass die neuen Core-Nodes noch nicht in der neuesten stabilen Version veröffentlicht wurden. Bitte warten Sie auf die nächste stabile Version.

## Rodin 3D Smart Low-Poly Workflow

Fotos hinein, Low-Poly-Mesh heraus. Die Vorlage lädt ein Foto einer alten Messsucherkamera und fordert 2.000 Dreiecke an, sodass das Ergebnis ein facettiertes Mesh mit einer frischen PBR-Textur ist. Wechseln Sie den Viewport in einem 3D-Editor auf Drahtgitter, um die Topologie zu prüfen. ![Rodin 3D Smart Low-Poly Workflow: eine Messsucherkamera, auf der einen Seite als texturierter Render und auf der anderen als facettiertes Low-Poly-Drahtgitter dargestellt](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_polygen-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Rodin 3D: Smart Low-Poly“ suchen

**Eingabematerial**

## rangefinder.png

In den Node `Load Image` laden. Das Objekt, das neu aufgebaut werden soll

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, wird das Bild für Sie geladen. Beim Importieren der heruntergeladenen JSON ist das nicht der Fall; laden Sie daher `rangefinder.png` herunter und wählen Sie es im Node `Load Image` aus.

## Wichtige Hinweise

  * **`source`** : `images` akzeptiert 1 bis 5 Ansichten desselben Objekts, und mehr Ansichten halten die Silhouette näher am Original. `text` akzeptiert einen Prompt mit bis zu 1.024 Zeichen, `Rodin task` übernimmt die Task-ID von einem Rodin Gen-2.5 Node und erzeugt die Texturen erneut aus den Bildern oder dem Prompt dieses Tasks, und `3D model` akzeptiert eine Datei, die +Y nach oben ausgerichtet ist, oder +Z nach oben bei STL
  * **Nur Geometrie** : `material` auf `None` gesetzt gibt nur das Mesh zurück und ignoriert die Texture-Einstellungen
  * **Hinweis zur Texturübertragung** : Ein mit dem Material `Shaded` erstelltes Modell wird schwarz, wenn `transfer_texture` seine Textur überträgt. Verwenden Sie für solche Fälle `source` `Rodin task`
  * **Texturgröße** : `texture_mode` auf `extreme-high` erhöht die 2K- und 4K-Größen auf 6K und 12K. `uhd_texture` schärft feine Details und verdoppelt die Grundfarbtextur, außer bei `extreme-high`; deaktivieren Sie es, wenn das Ergebnis Artefakte zeigt
  * **NGon liefert weniger** : Ein `NGon`-Mesh liegt üblicherweise unter der von Ihnen angeforderten `face_count`
  * **Seed** : wird nicht an Rodin gesendet. Ändern Sie ihn, um den Node mit denselben Eingängen erneut auszuführen
  * **Version** : Der Workflow erfordert ComfyUI 0.49.3 oder später

Um das Low-Poly-Ergebnis mit einem Skelett und einer Standardanimation zu versehen, siehe [Rodin 3D Rigging](https://docs.comfy.org/de/tutorials/partner-nodes/rodin/rigging). Für die Generierungs-Nodes, die ein Modell von Grund auf erstellen, siehe [Rodin-Modellgenerierung](https://docs.comfy.org/de/tutorials/partner-nodes/rodin/model-generation).

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/rodin/polygen.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/rodin/polygen)

[Texture-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/patina/material-generation)[Rigging](https://docs.comfy.org/de/tutorials/partner-nodes/rodin/rigging)
