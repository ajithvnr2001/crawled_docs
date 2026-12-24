---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-video-to-motion/
title: Meshy Video to Motion: Ein 2- bis 60-Sekunden-Video als wiederverwendbare 3D-Animation in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:42.577773+00:00
---

# Meshy Video to Motion: Ein 2- bis 60-Sekunden-Video als wiederverwendbare 3D-Animation in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-video-to-motion/

## Auf dieser Seite

Nach oben

  * Was Meshy Video to Motion gut kann
  * Meshy Video to Motion Workflow
  * Wichtige Hinweise



Meshy

# Meshy Video to Motion: Ein 2- bis 60-Sekunden-Video als wiederverwendbare 3D-Animation in ComfyUI

Seite kopierenSeite kopieren

Mit Meshy: Video to Motion in ComfyUI wird die Bewegung einer Person aus einem 2- bis 60-Sekunden-Video zum wiederverwendbaren Motion-Clip für 3D-Charaktere.

Seite kopierenSeite kopieren

Meshy: Video to Motion erfasst die Bewegung einer einzelnen Person in einem Video und gibt einen Motion Clip zurück, den `Meshy: Animate Model` auf einem geriggten Charakter abspielen kann. Der Clip ist vom Charakter getrennt, sodass dieselbe Bewegung über mehrere Modelle hinweg wiederverwendet werden kann, und der Node gibt zusätzlich den Clip selbst als GLB zurück.

## Was Meshy Video to Motion gut kann

  * **Bewegung aus echtem Filmmaterial** : Nehmen Sie eine Person auf und übertragen Sie die Bewegung auf eine Figur, ohne Keyframes zu setzen
  * **Ein Clip, den Sie behalten** : Der Node gibt `motion_task_id` für `Meshy: Animate Model` und den aufgezeichneten Clip als GLB aus
  * **Ganzkörperaufnahme** : Filmen Sie eine Person mit dem ganzen Körper im Bild und ruhiger Kamera, sodass die Pose an der Figur klar erkennbar ist
  * **Anstelle der Animationsbibliothek** : `motion_task_id` ersetzt `action_id` bei `Meshy: Animate Model`, sodass eine Aufzeichnung Bewegungen abdeckt, die die Standardbibliothek nicht enthält
  * **Jede Biped-Figur** : Der Clip läuft auf jeder Figur, die als `biped` geriggt ist, nicht nur auf dem Foto, von dem die Vorlage ausgeht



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

## Meshy Video to Motion Workflow

Ein Foto und ein Tanzvideo. Die Vorlage verwandelt das Foto in ein texturiertes Mesh, erstellt für die Figur ein Biped-Rig und animiert sie mit dem aus dem Video aufgezeichneten Clip. Was gespeichert wird, ist die animierte Figur; verbinden Sie deshalb den `GLB`-Ausgang des Nodes mit einem Speicher-Node, wenn Sie den Clip zusätzlich separat benötigen. ![Meshy Video to Motion Workflow: links eine Straßentänzerin und rechts die animierte Figur im Kapuzenpullover, die die Pose nachahmt](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_video_to_motion-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Meshy: Video to Motion“ suchen

**Eingabematerialien**

## streetwear.png

In den Node `Load Image` laden. Die Figur, auf die die Bewegung übertragen wird

## street_dancer.mp4

In den Node `Load Video` laden. Die aufzuzeichnende Bewegung

Wenn Sie die Vorlage über die Vorlagenbibliothek öffnen, werden beide Dateien für Sie geladen. Beim Importieren der heruntergeladenen JSON-Datei ist das nicht der Fall, laden Sie die Dateien daher herunter und wählen Sie jede in ihrem jeweiligen Loader aus.

## Wichtige Hinweise

  * **Videogrenzen** : Ein Clip muss 2 bis 60 Sekunden Video mit 300 bis 4096 Pixeln pro Seite enthalten, und der Node lehnt alles außerhalb dieses Bereichs ab.
  * **Clip innerhalb von 3 Tagen verwenden** : Ein aufgezeichneter Clip ist nach seiner Erstellung drei Tage lang gültig. Animieren Sie den Charakter daher, solange er gültig ist.
  * **Nur Biped-Rigs** : Der Charakter, der den Clip abspielt, benötigt ein `biped`-Rig in `Meshy: Rig Model`; die andere Option ist `quadruped`.
  * **Abrechnung** : Der Lauf wird sekundengenau abgerechnet, daher kostet ein längeres Video mehr.
  * **Rechte** : Zeichnen Sie nur Videos auf, für die Sie Nutzungsrechte besitzen.
  * **Version** : Der Workflow benötigt ComfyUI 0.49.0 oder später.

Um die Form eines Modells vor dem Animieren zu ändern, lesen Sie [Meshy: Edit Model](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-edit-model). Für die Nodes zur Generierung und die übrigen Meshy-Optionen lesen Sie [Meshy 7.5](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7-5).

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meshy/meshy-video-to-motion.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meshy/meshy-video-to-motion)

[Hy3D 3.0 (Alt)](https://docs.comfy.org/de/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)[Edit Model](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-edit-model)
