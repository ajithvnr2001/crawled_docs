---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-t2-5/
title: Meshy T2.5 in ComfyUI: Spielfertige 3D-Modelle im Dreiecksbudget - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.127331+00:00
---

# Meshy T2.5 in ComfyUI: Spielfertige 3D-Modelle im Dreiecksbudget - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-t2-5/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Text-zu-Modell (Smart Topology)
    * Bild-zu-Modell (Smart Topology)
  * Node-Steuerung
  * Prompting-Tipps
  * Loslegen



Meshy

# Meshy T2.5 in ComfyUI: Spielfertige 3D-Modelle im Dreiecksbudget

Seite kopierenSeite kopieren

Erzeugen Sie mit Meshy T2.5 in ComfyUI spielfertige 3D-Meshes: Text zu Modell und Bild zu Modell im festgelegten Dreiecksbudget, optional mit PBR-Texturen.

Seite kopierenSeite kopieren

**Meshy T2.5** erstellt ein 3D-Mesh direkt mit der von Ihnen vorgegebenen Dreiecksanzahl. Ältere Pipelines erzeugen ein dichtes Mesh und retopologisieren es anschließend, wodurch Details verloren gehen und eine Nachbearbeitung nötig ist, bevor das Asset ausgeliefert werden kann. T2.5 arbeitet von Anfang an auf das Dreiecksbudget hin, sodass ein Prop mit 15000 Dreiecken mit ungefähr 15000 Dreiecken zurückkommt und direkt in eine Engine übernommen werden kann. ComfyUI stellt es über zwei Partner-Nodes bereit: **Meshy: Text to Model (Smart Topology)** und **Meshy: Image to Model (Smart Topology)**. Beide sind Cloud-API-Nodes, die ein Comfy-Konto mit Credits erfordern und keine Modelldateien lokal herunterladen. Jeder gibt eine GLB-Datei und eine FBX-Datei zurück, und die Vorlagen schreiben die GLB-Datei mit einem Save GLB-Node. T2.5 ist der Modus für Props, Umgebungsgestaltung und Low-Poly-Spiel-Assets, bei denen eine vorhersehbare Dreiecksanzahl wichtig ist. Für Rigging, Animation und die vollständige Asset-Pipeline verwenden Sie stattdessen [Meshy 7](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7).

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

## Verfügbare Workflows

### Text-zu-Modell (Smart Topology)

Beschreiben Sie das Objekt, und das Mesh wird mit dem von Ihnen festgelegten Budget erstellt. Es sind keine Eingabedateien erforderlich. ![Meshy T2.5: Text to Model Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_t2_5_smart_topology_t2m-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Meshy T2.5: Text to Model (Smart Topology)“

**Beispiel-Prompts**

  * `A weathered wooden treasure chest with iron banding, a rounded lid and a rusted lock plate, standing open with a few gold coins inside, standalone game prop, clean silhouette`
  * `Low-poly stone lantern covered in moss, chipped edges, wide base, neutral studio lighting`
  * `Sci-fi crate with recessed panel lines and a lit status strip, boxy silhouette, no text`



### Bild-zu-Modell (Smart Topology)

Verwandeln Sie ein einzelnes Bild in ein engine-taugliches Mesh. Die Texturierung ist optional und kann mit PBR-Maps in 2k, 4k oder 8k ausgeführt werden. ![Meshy T2.5: Image to Model Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_t2_5_smart_topology_i2m-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Meshy T2.5: Image to Model (Smart Topology)“

**Eingabematerial**

## abstract_3d_toy_van_game_asset.png

In den `LoadImage`-Node laden

`texture_prompt` und `texture_image` können nicht gemeinsam verwendet werden: Steuern Sie die Textur mit dem einen oder dem anderen, oder lassen Sie beide leer und überlassen Sie es dem Quellbild.

## Node-Steuerung

Steuerung| Werte| Gilt für| Wirkung  
---|---|---|---  
`model`| `meshy-t2.5`| beide Nodes| Das Release des Smart-Topology-Modells  
`prompt`| Text, bis zu 800 Zeichen| Text to Model| Beschreibung des Objekts, das erstellt werden soll  
`image`| ein Bild| Image to Model| Das Quellbild, aus dem das Mesh erstellt wird  
`target_polycount`| 100 bis 30000, Standard 15000| beide Nodes| Ungefähre Dreiecksanzahl des Ergebnisses  
`pose_mode`| leer, `A-pose`, `T-pose`| beide Nodes| Legt eine Körperhaltung für Charaktere fest. Für Requisiten leer lassen  
`should_texture`| `true`, `false`| Image to Model| Ob das Mesh nach der Generierung texturiert wird  
`enable_pbr`| standardmäßig aus| Image to Model, Texturierung aktiv| Fügt der Basisfarbe Metallic-, Rauheits- und Normal-Maps hinzu  
`texture_prompt`| Text, bis zu 800 Zeichen| Image to Model, Texturierung aktiv| Text-Guidance für die Textur. Kann nicht mit `texture_image` kombiniert werden  
`texture_image`| ein Bild| Image to Model, Texturierung aktiv| Bild-Guidance für die Textur. Kann nicht mit `texture_prompt` kombiniert werden  
`texture_resolution`| `2k`, `4k`, `8k`| Image to Model, Texturierung aktiv| Auflösung der generierten Texturen  
`seed`| Ganzzahl| beide Nodes| Steuert, ob der Node erneut ausgeführt wird. Die Ausgabe von Meshy ist unabhängig vom Seed nicht deterministisch  
  
Der Node gibt `meshy_task_id`, `GLB` und `FBX` aus. Save GLB schreibt die Datei aus dem Ausgang `GLB`, nicht aus der Task-ID oder dem FBX-Ausgang.

## Prompting-Tipps

  * **Benennen Sie das Objekt und die Silhouette.** `Standalone game prop, clean silhouette, no text` hält das Modell davon ab, eine Szene, eine Basis oder einen Schriftzug hinzuzufügen, sodass Sie diese anschließend entfernen müssen.
  * **Legen Sie das Budget vor dem Generieren fest.** Eine nachträgliche Änderung von `target_polycount` bedeutet eine neue Generierung. Entscheiden Sie daher zuerst, ob das Asset ein Hero-Prop oder Hintergrunddekoration ist.
  * **Beschreiben Sie Material, nicht Licht-Setups.** Oberflächenbegriffe wie `weathered wood, iron banding, rusted lock plate` bleiben im Mesh und in der Textur erhalten. Wörter zur Studio-Beleuchtung beeinflussen nur, wie die Vorschau wirkt.
  * **Verwenden Sie`pose_mode` nur für Charaktere.** A-Pose oder T-Pose ergeben eine rig-freundliche Haltung. Bei Props lassen Sie den Wert besser leer.
  * **Texturieren Sie erst, wenn die Form stimmt.** Führen Sie den Node einmal ohne Texturierung aus, prüfen Sie die Silhouette und aktivieren Sie dann `should_texture` für den letzten Durchlauf.
  * **Erwarten Sie nicht zweimal dasselbe Mesh.** Der Seed entscheidet nur, ob der Node erneut ausgeführt wird. Ein erneuter Lauf liefert daher ein neues Ergebnis.



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Zur Vorlagenbibliothek gehen und nach `Meshy T2.5` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meshy/meshy-t2-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meshy/meshy-t2-5)

[Image to Relief](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-image-to-relief)[Meshy 7](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7)
