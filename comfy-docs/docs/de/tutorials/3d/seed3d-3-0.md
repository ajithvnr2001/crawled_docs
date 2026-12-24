---
url: https://docs.comfy.org/de/tutorials/3d/seed3d-3-0/
title: Seed3D 3.0: KI-Bild zu 3D-Meshes und 8K-PBR-Texturen in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:42.304256+00:00
---

# Seed3D 3.0: KI-Bild zu 3D-Meshes und 8K-PBR-Texturen in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/3d/seed3d-3-0/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
    * Seed3D 3.0: Bild zu Mesh
    * Seed3D 3.0: Bild zu 3D



3D

# Seed3D 3.0: KI-Bild zu 3D-Meshes und 8K-PBR-Texturen in ComfyUI

Seite kopierenSeite kopieren

ByteDance Seed3D 3.0 in ComfyUI erzeugt aus Fotos eines Objekts ein 3D-Asset: untexturiertes Mesh für 3D-Druck oder Modell mit 4K- und 8K-PBR-Maps.

Seite kopierenSeite kopieren

**ByteDance Seed3D 3.0** verwandelt Fotografien eines Objekts in ein 3D-Asset. Zwei Vorlagen decken die beiden Aufgaben ab: ein untexturiertes Basis-Mesh für 3D-Druck oder Retopologie und ein texturiertes Modell mit PBR-Maps für Renderings und Spiele. Beide Vorlagen rufen das gehostete Modell Seed3D 3.0 über Comfy-API-Partner-Nodes auf, daher müssen keine Gewichte heruntergeladen werden und die Generierung läuft über die API. Jeder Lauf wird nach der gewählten Geometriestufe in Credits abgerechnet; die Stufen sind auf der [API-Preisseite](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) aufgeführt.

## Modell-Highlights

  * **Bis zu sechs Ansichten eines Objekts** : Die Vorderansicht ist erforderlich; optionale Ansichten von hinten, links, rechts, oben und unten legen die Flächen fest, die die Vorderansicht nicht zeigen kann
  * **Fünf Geometriestufen** : `low`, `medium`, `high`, `xhigh` und `ultra`, jede mit einer eigenen einstellbaren Zielanzahl an Flächen, von 10.000 Flächen bis zu 3,5 Millionen
  * **Zwei Ausgabepfade aus einem Foto** : ein untexturiertes Mesh oder ein texturiertes Modell, das Grundfarbe sowie Metallic- und Roughness-Maps liefert
  * **Texturen in 4K oder 8K** : Der texturierte Pfad erzeugt standardmäßig 4K-Texturen und verdoppelt bei 8K die Textur-Tokens
  * **Druckfertige Dateien** : STL- und 3MF-Exporte werden so skaliert, dass die längste Seite der von Ihnen festgelegten Größe in Millimetern entspricht
  * **Feine Reliefsteuerung** : Ab `high` aufwärts legt eine Auswahl für `geometry_detail` fest, ob feines Oberflächenrelief erhalten bleibt oder glattere Oberflächen bevorzugt werden



### Seed3D 3.0: Bild zu Mesh

Ein Foto als Eingabe, ein untexturiertes Mesh als Ausgabe. Dies ist der Pfad für 3D-Druck und Basis-Meshes: Texturen und PBR-Maps werden nicht generiert.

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

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Template Library nach „Seed3D 3.0: Image to Mesh“.

**Eingabedateien** Laden Sie diese Datei in den Node `LoadImage` hoch:

## Eingabebild: 3d_seed3d_3_0_image_to_mesh_input_image.png

Vorderansicht des Objekts, hier ein Bogenschütze mit Geweih auf einem schlichten hellen Hintergrund. Wenn Sie die Vorlage aus der Template Library öffnen, wird die Datei für Sie geladen; wenn Sie die heruntergeladene JSON-Datei importieren, laden Sie die Bilddatei herunter und wählen Sie sie im Node Load Image aus.

**So führen Sie es aus** : Wählen Sie die benötigte Stufe für `geometry_quality` und dann `glb` für DCC-Arbeit oder `stl` / `3mf` mit einem Wert für `size_mm` für den Druck, wobei das Mesh so skaliert wird, dass seine längste Seite dieser Größe entspricht. Das Mesh wird unter `ComfyUI/output/3d/` mit dem Präfix `seed3d_3_0_mesh` geschrieben. Benötigt ComfyUI **0.48.3** oder neuer.

### Seed3D 3.0: Bild zu 3D

Aus demselben Foto entsteht ein texturiertes Modell samt den zugehörigen Farb- und Material-Maps.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Template Library nach „Seed3D 3.0: Image to 3D“.

**Eingabedateien** Laden Sie diese Datei in den Node `LoadImage` hoch:

## Eingabebild: 3d_seed3d_3_0_image_to_model_input_image.png

Vorderansicht des Objekts, hier eine geschuppte Kreatur auf einem schlichten dunklen Hintergrund. Wenn Sie die Vorlage aus der Template Library öffnen, wird die Datei für Sie geladen; wenn Sie die heruntergeladene JSON-Datei importieren, laden Sie die Bilddatei herunter und wählen Sie sie im Node Load Image aus.

**So führen Sie es aus** : Feines Oberflächenrelief beginnt bei `high`; `low` und `medium` sind für schnelle Entwürfe gedacht. `texture_resolution` ist standardmäßig 4k, und das Modell wird als `glb` oder `usdz` zusammen mit den PNGs für Grundfarbe, Metallic und Roughness exportiert. Das Modell wird unter `ComfyUI/output/3d/` mit dem Präfix `seed3d_3_0` geschrieben. Benötigt ComfyUI **0.49.0** oder neuer.

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/3d/seed3d-3-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/3d/seed3d-3-0)

[Comfy Tatami](https://docs.comfy.org/de/tutorials/3d/comfy-tatami)[Idol](https://docs.comfy.org/de/tutorials/3d/idol)
